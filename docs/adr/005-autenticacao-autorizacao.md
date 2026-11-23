# ADR 005 – Autenticação e Autorização

## Status

Definido

## Contexto

O sistema multi-tenant exige:
- Identificação segura de usuários (login, registro).
- **Conta global**: um usuário (email único) pode acessar múltiplos estabelecimentos (tenants) via memberships.
- Membership por tenant: tabela `user_tenants` (N:M) com `role` por estabelecimento.
- Acesso a rotas protegidas via token stateless (escalável, sem session server-side).
- Refresh token rotation para segurança.
- Autorização baseada em roles (RBAC) **por tenant**, com permissões explícitas por endpoint (sem hierarquia implícita).
- Isolamento de dados via RLS: `app.current_user_id` para `user_tenants`, `app.current_tenant_id` para tabelas de dados.

## Decisão

### JWT (JSON Web Tokens)

| Token | Tempo de Vida | Armazenamento | Uso |
|-------|---------------|---------------|-----|
| **Access Token** | 15 minutos | Memória (React state) | Header `Authorization: Bearer <token>` em cada request |
| **Refresh Token** | 7 dias | httpOnly Secure Cookie (SameSite=Lax, path=/) | Rota `POST /auth/refresh` para obter novo access token |

**Por que cookies para refresh token?**
- Protege contra XSS (JavaScript não lê httpOnly).
- CSRF mitigado com `SameSite=Lax` + **double-submit cookie pattern** (`X-CSRF-Token` header) para operações state-changing.
- Access token em memória (React) evita exposição em localStorage.

### Estrutura do Access Token (Payload) — **Global, sem tenant_id**

```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "type": "access",
  "iat": 1700000000,
  "exp": 1700000900,
  "jti": "unique-token-id"
}
```

> **Nota:** `tenant_id` e `role` **NÃO** estão no token. O tenant é resolvido pela **URL da requisição** (`/api/v1/tenants/{slug}/...`) e a role validada via `user_tenants` no middleware de autorização.

### Estrutura do Refresh Token (Payload) — **Global, sem tenant_id**

```json
{
  "sub": "user-uuid",
  "type": "refresh",
  "jti": "unique-token-id",
  "iat": 1700000000,
  "exp": 1700600000
}
```

> **Nota:** O refresh token é **opaco** (random bytes). O backend armazena **`token_id` público + `token_hash = SHA-256(token_secret)`** na tabela `refresh_tokens`. Busca por `token_id` único (O(1)). Rotação: novo par `token_id:token_secret` → revoga anterior via `substituido_por_id`.

### Roles (RBAC por Tenant) — Armazenadas em `user_tenants.role`

| Role | Descrição | Permissões Principais |
|------|-----------|----------------------|
| **OWNER** | Dono do estabelecimento | Tudo no tenant: gerenciar tenant, usuários (ADMIN/PROFESSIONAL), serviços, profissionais, agendamentos, relatórios, configurações |
| **ADMIN** | Gerente/Administrador | Gestão operacional: serviços, profissionais, horários, agendamentos (todos), relatórios |
| **PROFESSIONAL** | Profissional (barbeiro, médico, instrutor) | Ver própria agenda, confirmar/cancelar **próprios** agendamentos, definir **própria** disponibilidade |
| **CLIENT** | Cliente final (público) | Visualizar landing page pública, criar **próprio** agendamento, cancelar **próprio** agendamento, editar **próprio** perfil global |

> **Regra fundamental:** **Não existe hierarquia implícita** entre roles. `OWNER` não herda permissões de `PROFESSIONAL`. Cada endpoint declara **explicitamente** quais roles são permitidas via `require_roles(*allowed_roles)`.

### Tabela `user_tenants` — Membership N:M com RLS

```sql
CREATE TABLE user_tenants (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL CHECK (role IN ('OWNER','ADMIN','PROFESSIONAL','CLIENT')),
    ativo BOOLEAN DEFAULT TRUE,
    criado_em TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (user_id, tenant_id)
);

CREATE INDEX idx_user_tenants_user_id ON user_tenants(user_id);
CREATE INDEX idx_user_tenants_tenant_id ON user_tenants(tenant_id);

ALTER TABLE user_tenants ENABLE ROW LEVEL SECURITY;

-- Usuário só vê SUAS memberships (app.current_user_id setado ANTES da consulta)
CREATE POLICY user_tenants_by_user ON user_tenants
    FOR SELECT
    USING (user_id = current_setting('app.current_user_id')::UUID);
```

### Fluxo de Autenticação e Autorização

```
1. POST /auth/register?tenant_slug=barbearia-joao&redirect=/agendar/barbearia-joao/novo
   Body: {email, password, nome, telefone}
   → Valida tenant_slug: tenant ativo + cadastro_publico=true
   → Cria user global (email UNIQUE)
   → ensure_client_membership(user_id, tenant_id) → cria user_tenants (CLIENT, ativo=true) [idempotente]
   → Gera access_token (15min, memória) + refresh_token (opaque, 7d, httpOnly cookie) + csrf_token (cookie)
   → Retorna {access_token, redirect}

2. POST /auth/login?tenant_slug=clinica-vida&redirect=/agendar/clinica-vida/novo
   Body: {email, password}
   → Valida credenciais (bcrypt)
   → Se tenant_slug fornecido:
        Valida tenant ativo + cadastro_publico=true
        ensure_client_membership(user_id, tenant_id):
          - Se não existe → cria (CLIENT, ativo=true)
          - Se existe + ativo=true → ok
          - Se existe + ativo=false → 403 "Acesso desativado. Contate o estabelecimento."
   → Gera tokens + csrf_token
   → Retorna {access_token, redirect}

3. Request autenticado → POST /api/v1/tenants/barbearia-joao/agendamentos
   Header: Authorization: Bearer <access_token> | X-CSRF-Token: <csrf>
   
   Middleware/Dependencies (cadeia, MESMA sessão DB):
   a) get_user_id → decodifica JWT → user_id
   b) get_session_without_context → session SEM RLS context
   c) get_tenant_context(slug, user_id, session):
        i)   SET LOCAL app.current_user_id = user_id  (is_local=true)
        ii)  tenant = get_public_by_slug(slug) → policy pública tenants
        iii) membership = user_tenants WHERE user_id=$1 AND tenant_id=$2 → RLS user_tenants_by_user
        iv)  Se não existe/inativo → 403
        v)   SET LOCAL app.current_tenant_id = tenant.id  (is_local=true)
        vi)  Retorna TenantContext(tenant_id, role, slug, session)
   d) require_roles(Role.CLIENT) → valida role ∈ {CLIENT}
   e) Route handler usa MESMA session:
        - Use Case cria agendamento com user_id do token, tenant_id do context
        - Snapshots: nome, telefone, email do user_entity
        - session.flush() — NÃO commit
   f) Fim request → commit → SET LOCAL expiram → conexão limpa ao pool

4. Access Token expira → Frontend chama POST /auth/refresh (cookie enviado automaticamente + X-CSRF-Token)
   → Backend valida refresh token (separa token_id:token_secret do cookie → busca por token_id → SHA-256(token_secret) == token_hash, não revogado, não expirado)
   → Rotaciona: revoga token atual (revogado_em=NOW, substituido_por_id=novo_token_id), emite novo par token_id:token_secret + novo access token
   → Retorna novo access_token (cookie httpOnly atualizado) + novo csrf_token

5. Logout → POST /auth/logout (X-CSRF-Token)
   → Revoga refresh token (revogado_em=NOW)
   → Limpa cookies (expires=0)
```

### Perfil Global (Fora de Contexto de Tenant)

| Endpoint | Auth | Permissão | Descrição |
|----------|------|-----------|-----------|
| `GET /api/v1/auth/me` | Access Token | Qualquer autenticado | Retorna dados globais: `{id, email, nome, telefone, avatar_url, email_verificado, created_at}` |
| `PATCH /api/v1/users/me` | Access Token | Qualquer autenticado | Edita `nome`, `telefone`, `avatar_url` do próprio perfil global |
| `GET /api/v1/users/me/memberships` | Access Token | **Fora do MVP** | Não implementado |

### Matriz de Permissões por Endpoint (MVP)

| Endpoint | Método | Roles Permitidas | Regra de Negócio |
|----------|--------|------------------|------------------|
| `/auth/register` | POST | PÚBLICO | Cria user + membership CLIENT se tenant_slug válido |
| `/auth/login` | POST | PÚBLICO | Auto-vínculo CLIENT se tenant_slug válido |
| `/auth/refresh` | POST | PÚBLICO (cookie) | Rotaciona refresh token |
| `/auth/logout` | POST | PÚBLICO (cookie) | Revoga refresh token |
| `/auth/me` | GET | Qualquer autenticado | Dados globais do user |
| `/users/me` | PATCH | Qualquer autenticado | Edita perfil global |
| `/tenants/by-slug/{slug}` | GET | PÚBLICO | Tenant ativo (campos públicos) |
| `/tenants/{slug}/servicos` | GET | PÚBLICO | Serviços ativos do tenant |
| `/tenants/{slug}/profissionais` | GET | PÚBLICO | Profissionais com `publico=true` |
| `/tenants/{slug}/disponibilidade` | GET | PÚBLICO | Slots disponíveis (leitura) |
| `/tenants/{slug}/agendamentos` | POST | `CLIENT` | Cria agendamento **para si** (user_id = autenticado) |
| `/tenants/{slug}/agendamentos/meus` | GET | `CLIENT` | Lista **próprios** agendamentos no tenant |
| `/tenants/{slug}/agendamentos/{id}` | GET | `CLIENT` | Detalha **próprio** agendamento |
| `/tenants/{slug}/agendamentos/{id}/cancelar` | PATCH | `CLIENT` | Cancela **próprio** agendamento |
| `/tenants/{slug}/profissionais/minha-agenda` | GET | `PROFESSIONAL` | Agendamentos onde é o profissional |
| `/tenants/{slug}/profissionais/{id}/confirmar` | PATCH | `PROFESSIONAL` | Confirma **próprio** agendamento |
| `/tenants/{slug}/profissionais/minha-disponibilidade` | GET/PATCH | `PROFESSIONAL` | Gerencia **própria** disponibilidade |
| `/tenants/{slug}/servicos` | GET/POST/PATCH/DELETE | `OWNER`, `ADMIN` | CRUD completo de serviços |
| `/tenants/{slug}/profissionais` | GET/POST/PATCH/DELETE | `OWNER`, `ADMIN` | CRUD completo de profissionais |
| `/tenants/{slug}/agendamentos` (admin) | GET | `OWNER`, `ADMIN` | Lista **todos** agendamentos do tenant |
| `/tenants/{slug}/agendamentos/{id}` (admin) | PATCH | `OWNER`, `ADMIN` | Altera qualquer agendamento |
| `/tenants/{slug}/usuarios` | GET/POST | `OWNER`, `ADMIN` | Convidar/gerenciar usuários (FORA DO MVP) |
| `/tenant/config` | GET/PATCH | `OWNER` | Configurações do estabelecimento |
| `/tenant` | DELETE | `OWNER` | Excluir estabelecimento |

> **Nota:** `PROFESSIONAL`, `ADMIN`, `OWNER` **NÃO** podem criar agendamentos como `CLIENT` no próprio estabelecimento. Se quiserem agendar, usam outra conta. Decisão de produto: papéis são ortogonais.

### Autorização em Rotas (FastAPI Dependencies)

```python
# presentation/dependencies.py
from uuid import UUID
from sqlalchemy.ext.asyncio import AsyncSession
from fastapi import Depends, HTTPException, Request
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer(auto_error=False)

async def get_user_id(
    credentials: HTTPAuthorizationCredentials = Depends(security),
) -> UUID:
    if not credentials:
        raise HTTPException(401, "Token de acesso ausente")
    payload = decode_jwt(credentials.credentials, token_type="access")
    return UUID(payload["sub"])

async def get_session_without_context(
    session_maker: async_sessionmaker[AsyncSession] = Depends(get_session_maker),
) -> AsyncGenerator[AsyncSession, None]:
    """Sessão SEM contexto RLS — para queries públicas (tenants) e set inicial de user_id."""
    async with session_maker() as session:
        try:
            yield session
        finally:
            await session.close()

async def get_tenant_context(
    slug: str = Path(...),
    user_id: UUID = Depends(get_user_id),
    session: AsyncSession = Depends(get_session_without_context),
) -> TenantContext:
    """
    Resolve tenant do slug, valida membership, seta AMBOS contexts RLS na MESMA sessão.
    Ordem: 1) app.current_user_id → 2) valida user_tenants → 3) app.current_tenant_id
    """
    # 1. Seta user_id para RLS em user_tenants
    await session.execute(
        text("SELECT set_config('app.current_user_id', :uid, true)"),
        {"uid": str(user_id)}
    )
    
    # 2. Resolve tenant (policy pública tenants_public_read)
    tenant = await tenant_repo.get_public_by_slug(slug, session)
    if not tenant:
        raise HTTPException(404, "Estabelecimento não encontrado")
    
    # 3. Valida membership (RLS user_tenants_by_user usa app.current_user_id)
    membership = await user_tenant_repo.get_by_user_and_tenant(user_id, tenant.id, session)
    if not membership or not membership.ativo:
        raise HTTPException(403, "Sem acesso a este estabelecimento")
    
    # 4. Seta tenant_id para RLS nas tabelas de dados
    await session.execute(
        text("SELECT set_config('app.current_tenant_id', :tid, true)"),
        {"tid": str(tenant.id)}
    )
    
    return TenantContext(
        tenant_id=tenant.id,
        role=membership.role,
        slug=tenant.slug,
        session=session  # reusa a MESMA sessão
    )

async def get_db_session(
    tenant_ctx: TenantContext = Depends(get_tenant_context),
) -> AsyncGenerator[AsyncSession, None]:
    """Yields a mesma sessão já configurada com user_id e tenant_id."""
    try:
        yield tenant_ctx.session
        await tenant_ctx.session.commit()
    except Exception:
        await tenant_ctx.session.rollback()
        raise
    finally:
        await tenant_ctx.session.close()

def require_roles(*allowed_roles: Role):
    async def _checker(
        tenant_ctx: TenantContext = Depends(get_tenant_context),
    ) -> TenantContext:
        if tenant_ctx.role not in allowed_roles:
            raise HTTPException(403, "Permissão insuficiente para este papel")
        return tenant_ctx
    return _checker

# Uso nas routes
@router.post("/tenants/{slug}/agendamentos")
async def criar_agendamento(
    slug: str,
    data: AgendamentoCreateDTO,
    tenant_ctx: TenantContext = Depends(require_roles(Role.CLIENT)),
    use_case: CriarAgendamentoUseCase = Depends(...),
):
    # tenant_ctx.user_id vem do token (via get_user_id)
    # tenant_ctx.tenant_id vem do slug validado
    await use_case.execute(data, tenant_ctx)
```

### Senhas

- **bcrypt** via `passlib[bcrypt]` (cost factor 12).
- Mínimo 8 caracteres, validação no Pydantic schema.
- Nunca logadas, nunca em response.

### Registro e Login de Usuário (MVP)

- **Cadastro contextualizado**: `POST /auth/register?tenant_slug=...` cria user global + membership CLIENT no tenant (idempotente).
- **Login com auto-vínculo**: `POST /auth/login?tenant_slug=...` valida credenciais + garante membership CLIENT no tenant (se não existe, cria; se inativa, 403).
- **Login sem tenant_slug**: apenas autentica, não cria/reativa membership.
- **OWNER inicial**: primeiro usuário do tenant criado via script de seed/onboarding (fora do fluxo de API público).
- **Convites ADMIN/PROFESSIONAL**: **FORA DO MVP**.
- **Nunca transforma automaticamente uma associação PROFESSIONAL, ADMIN ou OWNER em CLIENT**. O `ensure_client_membership` só cria/atualiza se a role atual já for CLIENT ou não existir. Se o usuário já tem role administrativa/profissional no tenant, o fluxo de agendamento como cliente **não é permitido** — deve usar outra conta.

### Refresh Tokens — Armazenamento, Rotação, Revogação e Detecção de Reutilização

```sql
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_id VARCHAR(64) NOT NULL UNIQUE,        -- identificador público (base64url 16 bytes) — índice único para busca O(1)
    token_hash VARCHAR(64) NOT NULL,             -- SHA-256(token_secret) hex — NÃO bcrypt
    user_agent TEXT,
    ip VARCHAR(45),
    criado_em TIMESTAMPTZ DEFAULT NOW(),
    expira_em TIMESTAMPTZ NOT NULL,
    revogado_em TIMESTAMPTZ,
    substituido_por_id VARCHAR(64)               -- token_id do próximo na rotação (cadeia)
);

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_expira_em ON refresh_tokens(expira_em);
```

| Operação | Implementação |
|----------|---------------|
| **Formato do token** | Token opaco aleatório: `token_id:token_secret` (concatenado com `:`). `token_id = secrets.token_urlsafe(16)` — público, único. `token_secret = secrets.token_urlsafe(32)` — segredo para validação. |
| **Emissão** | Gera `token_id` + `token_secret` → `token_hash = SHA-256(token_secret)` (hex) → salva `token_id`, `token_hash` na tabela → cookie `HttpOnly` com `token_id:token_secret`. |
| **Validação** | Separa `token_id` e `token_secret` do cookie → `SELECT * FROM refresh_tokens WHERE token_id = ? AND expira_em > NOW() AND revogado_em IS NULL` → `SHA-256(token_secret) == token_hash` → válido. Busca O(1) por `token_id` único. |
| **Rotação** | Valida token atual → `UPDATE refresh_tokens SET revogado_em = NOW(), substituido_por_id = $novo_token_id WHERE token_id = ?` → emite novo par (`token_id:token_secret`) → novo cookie. |
| **Revogação (logout)** | `UPDATE refresh_tokens SET revogado_em = NOW() WHERE token_id = ?` (logout single) ou `WHERE user_id = ?` (logout all devices). |
| **Detecção de replay** | Se `token_id` apresentado já tem `revogado_em` preenchido → **comprometido** → `UPDATE refresh_tokens SET revogado_em = NOW() WHERE user_id = ? AND revogado_em IS NULL` (revoga família inteira) → 401 "Sessão comprometida". |
| **Expiração** | Refresh: 7 dias (rolling com rotação). Access: 15 minutos. |

> **Por que SHA-256 + token_id público?** Busca O(1) por índice único (`token_id`), sem iterar linhas e sem comparar bcrypt. Token opaco (não JWT). Rotação encadeada via `substituido_por_id`. Detecção de replay por família (revoga todos se token revogado reaparece).

### CSRF — Double-Submit Cookie Pattern

- **Cookie**: `csrf_token` (httpOnly=false — precisa ser lido pelo JS, Secure, SameSite=Lax, path=/, 7 dias)
- **Header**: `X-CSRF-Token` enviado pelo frontend em **todas** requisições state-changing (POST, PATCH, DELETE, PUT) que usam cookies.
- **Validação no backend**: Middleware compara `cookie_token` vs `header_token` com `hmac.compare_digest`.
- **Exceção**: Rotas com `Authorization: Bearer` header (access token em memória) **não exigem** CSRF — o token não está em cookie.

```python
# middleware/csrf.py
CSRF_COOKIE_NAME = "csrf_token"
CSRF_HEADER_NAME = "X-CSRF-Token"

async def validate_csrf_token(request: Request) -> None:
    if request.method in ("GET", "HEAD", "OPTIONS"):
        return
    auth = request.headers.get("Authorization", "")
    if auth.startswith("Bearer "):
        return  # access token em memória — sem cookie → sem CSRF
    cookie_token = request.cookies.get(CSRF_COOKIE_NAME)
    header_token = request.headers.get(CSRF_HEADER_NAME)
    if not cookie_token or not header_token:
        raise HTTPException(403, "CSRF token ausente")
    if not hmac.compare_digest(cookie_token, header_token):
        raise HTTPException(403, "CSRF token inválido")
```

### Auditoria — Log Estruturado (Não Dependente de RLS)

```python
# middleware/audit.py
import structlog
import time

logger = structlog.get_logger("audit")

AUDIT_ACTIONS = {
    "POST": "create",
    "PATCH": "update",
    "DELETE": "delete",
    "POST:/auth/login": "login",
    "POST:/auth/register": "register",
    "POST:/auth/refresh": "token_refresh",
    "POST:/auth/logout": "logout",
}

async def audit_middleware(request: Request, call_next):
    start = time.time()
    user_id = None
    tenant_id = None
    
    # Extrai user_id do token (se houver)
    auth = request.headers.get("Authorization")
    if auth and auth.startswith("Bearer "):
        try:
            payload = decode_access_token(auth.split()[1])
            user_id = payload.get("sub")
        except:
            pass
    
    # Extrai tenant_id do path (se já resolvido)
    tenant_id = getattr(request.state, "tenant_id", None)
    
    response = await call_next(request)
    
    action_key = f"{request.method}:{request.url.path}"
    action = AUDIT_ACTIONS.get(action_key, AUDIT_ACTIONS.get(request.method))
    
    if action:
        logger.info(
            "audit_event",
            user_id=user_id,
            tenant_id=tenant_id,
            method=request.method,
            path=request.url.path,
            action=action,
            status_code=response.status_code,
            duration_ms=int((time.time() - start) * 1000),
            ip=request.client.host if request.client else None,
            user_agent=request.headers.get("user-agent"),
        )
    
    return response
```

> **Não registra:** tokens, senhas, hashes, dados sensíveis. `current_setting` **não** é usado para auditoria (pode não estar setado no momento do log).

### Segurança do PostgreSQL — Usuário da Aplicação

- O role de conexão da aplicação (`seuhorario_app`) **NÃO** tem `BYPASSRLS` nem `SUPERUSER`.
- Policies RLS continuam protegendo dados quando `app.current_user_id` ou `app.current_tenant_id` **não estão configurados** (DEFAULT DENY).
- `SET LOCAL` com `is_local=true` garante que o contexto expira no fim da transação (commit/rollback).
- Conexão retornada ao pool **sempre** limpa (middleware usa `try/finally` com `session.close()`).

## Consequências

### Positivas

- **Conta global real**: um login, múltiplos estabelecimentos.
- **Stateless**: escala horizontalmente, sem session store.
- **Refresh token rotation com replay detection**: segurança robusta.
- **RBAC explícito por endpoint**: sem surpresas de herança de permissões.
- **RLS em todas tabelas sensíveis**: `user_tenants` (por user_id) + dados (por tenant_id) — defense in depth.
- **Defesa em profundidade**: bug no Python não vaza memberships (RLS user_tenants) nem dados cross-tenant (RLS dados).
- **Ordem correta de contextos**: user_id → valida membership → tenant_id → queries de negócio.
- **Uma transação por request**: `SET LOCAL` is_local, cleanup garantido, sem vazamento no pool.
- **CSRF protegido**: double-submit para operações com cookie.
- **Auditoria confiável**: extrai do request, não de variáveis de sessão.
- **HS256 mantido**: simétrico, simples, adequado para MVP single-service.

### Negativas/Riscos

- **Duplo SET LOCAL por request** (user_id + tenant_id) — overhead negligenciável.
- **user_tenants sem policy INSERT/UPDATE/DELETE** — apenas SELECT via RLS; mutações via repositório controlado.
- **Refresh token lookup por `token_id` + SHA-256 verify** — O(1) por índice único, sem bcrypt, seguro e simples.
- **CSRF token em cookie não-httpOnly** — necessário para JS ler; mitigado: SameSite=Lax, Secure, rotação no refresh.
- **Migração de snapshots** — requer script Alembic em 3 passos (ver ADR 004).
- **Complexidade inicial de middleware** — compensada por segurança e clareza.

### Mitigação

- `SECRET_KEY` forte (32+ bytes), rotacionável via env var.
- `ALGORITHM=HS256` (simétrico, simples).
- Testes de integração **obrigatórios**: isolamento cross-tenant, cross-user, membership inativa, auto-vínculo, RLS user_id + tenant_id, snapshots, CSRF, auditoria.
- Middleware que **sempre** seta contextos na ordem correta ou levanta erro.
- Repositórios **nunca** fazem commit/rollback — apenas `flush()`.

## Alternativas Consideradas

| Alternativa | Por que não |
|-------------|-------------|
| **Session + Cookie (server-side)** | Requer store (Redis/DB), não escala tão bem, CSRF mais complexo |
| **OAuth2 / OIDC (Keycloak, Auth0)** | Overhead operacional, custo, complexidade para MVP solo |
| **API Keys** | Não adequado para usuários finais, sem expiração granular |
| **Magic Link / Passwordless** | UX boa, mas adiciona complexidade de email delivery no MVP |
| **Token com tenant_id fixo** | Complexidade de múltiplos tokens, troca de tenant = re-login; URL define contexto |
| **Hierarquia de roles (OWNER > ADMIN > PROFESSIONAL > CLIENT)** | Papéis são ortogonais, não hierárquicos; `PROFESSIONAL` não herda permissões de `CLIENT` |
| **user_tenants sem RLS** | Usuário preferiu defesa em profundidade; ordem user_id→tenant_id resolve chicken-and-egg |
| **Função SECURITY DEFINER para membership** | Lógica no banco (PL/pgSQL), difícil testar/versionar, acoplamento schema↔code |
| **Reativação automática de membership inativa** | Segurança: só admin reativa |
| **RS256** | Overhead de chaves assimétricas desnecessário para single-service MVP |

## Referências

- [RFC 7519 - JWT](https://datatracker.ietf.org/doc/html/rfc7519)
- [OWASP JWT Best Practices](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html)
- [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/)
- [Refresh Token Rotation](https://auth0.com/blog/refresh-token-rotation/)
- [PostgreSQL Row-Level Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Double-Submit Cookie Pattern](https://owasp.org/www-community/attacks/csrf#double-submit-cookie)
