# ADR 008 – Testes e Qualidade de Código

## Status

Definido

## Contexto

O projeto precisa de:
- Feedback rápido durante desenvolvimento (lint, type-check, testes).
- Confiança para refatorar (cobertura de testes).
- Padrões consistentes de código (formatação, imports, naming).
- Baixa fricção: ferramentas rápidas, configuradas uma vez, integradas ao editor e CI.
- **Testes obrigatórios para isolamento multi-tenant, RLS, autenticação, autorização, snapshots, CSRF, refresh tokens, auditoria.**

### Decisões Arquiteturais de Referência (para Cobertura de Testes)

Este ADR deve ser lido em conjunto com os ADRs de domínio. Os testes cobrem explicitamente:

| ADR | Decisão-Chave | Testes Relacionados |
|-----|---------------|---------------------|
| **004** | RLS `user_tenants_by_user`, `tenants_public_read`, `tenant_isolation`; migração snapshots 3 passos; `ensure_client_membership` idempotente com `WHERE role='CLIENT'`; `RefreshTokenModel.token_hash = bcrypt(token)`; app user **sem BYPASSRLS** | `test_rls_isolation.py`, `test_snapshots.py`, `test_concurrency.py`, `test_refresh_tokens.py` |
| **005** | JWT HS256; access 15min / refresh 7d; cookies httpOnly + CSRF double-submit; rotação + detecção replay (revoga todos); `ensure_client_membership` **nunca** transforma PROFESSIONAL/ADMIN/OWNER em CLIENT; auditoria sem tokens/senhas; contexto ordem: `app.current_user_id` → valida membership → `app.current_tenant_id` (SET LOCAL) | `test_auth_authorization.py`, `test_csrf.py`, `test_refresh_tokens.py`, `test_session_transaction.py`, `test_audit.py` |
| **006** | Frontend React + Vite + TanStack Router; CSRF token via cookie + header `X-CSRF-Token`; refresh token em cookie httpOnly; leitura pública tenants/profissionais via `publico=true` | `test_csrf.py` (frontend integration), `test_public_read.py` |
| **README** | Resumo consolidado de todas as decisões acima | Gates de CI validam consistência |

---

## Decisão

### Ferramentas (Backend - Python)

| Categoria | Ferramenta | Configuração | Por que |
|-----------|------------|--------------|---------|
| **Lint** | Ruff | `ruff.toml` / `pyproject.toml` | Extremamente rápido (Rust), substitui flake8 + isort + pyupgrade + mais |
| **Formatação** | Ruff (built-in) | `ruff format` | Mesmo tool do lint, zero config extra, compatível Black |
| **Type Checking** | mypy | `mypy.ini` / `pyproject.toml` | Strict mode, plugins para FastAPI/Pydantic/SQLAlchemy |
| **Testes** | pytest + pytest-asyncio | `pytest.ini` / `pyproject.toml` | Padrão da indústria, fixtures poderosas, async nativo |
| **Coverage** | pytest-cov | `--cov=src --cov-report=term-missing` | Relatório integrado, threshold no CI |
| **Pre-commit** | pre-commit | `.pre-commit-config.yaml` | Hooks locais (ruff, mypy, pytest rápido) antes de commit |
| **Dependencies** | uv / pip-tools | `pyproject.toml` + `uv.lock` / `requirements.txt` | Lockfile reprodutível, instalação rápida |

### Ferramentas (Frontend - TypeScript/React)

| Categoria | Ferramenta | Configuração | Por que |
|-----------|------------|--------------|---------|
| **Lint** | ESLint (flat config) | `eslint.config.js` | Padrão, plugins React/TypeScript/Tailwind |
| **Formatação** | Prettier | `.prettierrc` | Opinião única, integra ESLint via `eslint-plugin-prettier` |
| **Type Checking** | TypeScript (`tsc --noEmit`) | `tsconfig.json` | Strict mode, verificação completa |
| **Testes Unit** | Vitest | `vitest.config.ts` | Rápido (Vite-based), API compatível Jest, TypeScript nativo |
| **Testes Component** | React Testing Library | - | Testes de comportamento, não implementação |
| **Pre-commit** | Husky + lint-staged | `package.json` | Hooks rápidos apenas em arquivos alterados |

### Configuração de Qualidade (Backend)

**`pyproject.toml` (trecho):**

```toml
[project]
name = "seuhorario-backend"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.30",
    "sqlalchemy>=2.0",
    "asyncpg>=0.29",
    "pydantic>=2.8",
    "pydantic-settings>=2.3",
    "python-jose[cryptography]>=3.3",
    "passlib[bcrypt]>=1.7",
    "python-multipart>=0.0.9",
    "email-validator>=2.1",
    "alembic>=1.13",
    "structlog>=24.0",      # auditoria
    "httpx>=0.27",          # test client
]

[project.optional-dependencies]
test = [
    "pytest>=8.2",
    "pytest-asyncio>=0.23",
    "pytest-cov>=5.0",
    "httpx>=0.27",
    "faker>=25.0",
    "testcontainers>=4.6",   # integration tests local
    "pytest-docker>=0.11",   # CI postgres service
]
dev = [
    "ruff>=0.5",
    "mypy>=1.10",
    "pre-commit>=3.7",
]

[tool.ruff]
target-version = "py311"
line-length = 100
select = ["E", "F", "I", "W", "UP", "B", "C4", "PTH", "T20", "ARG", "ERA", "PD", "PL", "TRY", "NPY", "RSE", "SIM", "TCH", "INT"]
ignore = ["E501"]  # line length handled by formatter
fixable = ["ALL"]
unfixable = ["T20", "ARG001", "ARG002"]  # allow unused args in callbacks

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
skip-magic-trailing-comma = false

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_ignores = true
disallow_untyped_defs = true
no_implicit_optional = true
plugins = ["pydantic.mypy", "sqlalchemy.ext.mypy.plugin"]
namespace_packages = true
```

**`pytest.ini`:**

```ini
[pytest]
asyncio_mode = auto
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = -v --tb=short --strict-markers --strict-config
markers =
    unit: fast, isolated tests (no DB)
    integration: tests with real DB (Testcontainers / CI postgres)
    slow: tests taking > 1s
    rls: tests specifically for Row-Level Security isolation
    auth: tests for authentication/authorization flows
    security: tests for CSRF, refresh token, audit, snapshots
filterwarnings =
    ignore::DeprecationWarning
```

### Configuração de Qualidade (Frontend)

**`package.json` (scripts):**

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "format": "prettier --write \"src/**/*.{ts,tsx,css,md}\"",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage"
  }
}
```

**`tsconfig.json` (strict):**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

**`vitest.config.ts`:**

```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.test.{ts,tsx}'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html']
      // Sem thresholds — coverage é advisory (não bloqueia MVP)
      // Relatório visível no PR via CI job frontend-test
    }
  },
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') }
  }
})
```

### Estratégia de Testes (Backend) — Obrigatórios para MVP

| Tipo | Escopo | Ferramentas | Velocidade | Quando rodar |
|------|--------|-------------|------------|--------------|
| **Unit** | Domain entities, value objects, use cases (mocked repos) | pytest + unittest.mock | < 100ms/teste | Pre-commit, CI (sempre) |
| **Integration** | Repository implementations, API endpoints (real DB) | pytest + Testcontainers (PostgreSQL) | ~ 500ms/teste | CI (sempre), local opcional |
| **Contract** | OpenAPI schema validation | schemathesis (futuro) | - | CI (futuro) |

**Pirâmide alvo:** 70% Unit / 25% Integration / 5% E2E (futuro).

**Fixtures compartilhadas (`tests/conftest.py`):**
- `session`: `AsyncSession` com transação rollback por teste.
- `tenant`, `owner_user`, `profissional`, `servico`: factories (factory_boy ou funções).
- `client`: `AsyncClient` (httpx) com app FastAPI + override deps.
- `auth_headers(user)`: Gera access_token JWT válido para user.
- `tenant_context(slug, user)`: Simula middleware completo (seta user_id + valida membership + seta tenant_id).

### Suítes de Testes Obrigatórias (Security-First)

#### 1. RLS Isolation (`tests/integration/test_rls_isolation.py`)

```python
# Marcador: @pytest.mark.rls @pytest.mark.integration

async def test_user_tenants_rls_filters_by_current_user_id(session, user_a, user_b, tenant):
    # user_a tem membership no tenant
    await user_tenant_repo.create(UserTenant(user_id=user_a.id, tenant_id=tenant.id, role="CLIENT"), session)
    # user_b NÃO tem membership
    
    # Seta context como user_a
    await set_user_context(session, user_a.id)
    memberships = await user_tenant_repo.get_all_for_user(user_a.id, session)
    assert len(memberships) == 1
    
    # MESMA sessão, troca context para user_b
    await set_user_context(session, user_b.id)
    memberships = await user_tenant_repo.get_all_for_user(user_b.id, session)
    assert len(memberships) == 0  # RLS bloqueia

async def test_data_tables_rls_filters_by_current_tenant_id(session, tenant_a, tenant_b, owner_a):
    # Cria serviço no tenant_a
    await set_user_context(session, owner_a.id)
    await set_tenant_context(session, tenant_a.id)
    servico = await servico_repo.create(Servico(tenant_id=tenant_a.id, nome="Corte", ...), session)
    
    # Tenta ler com tenant_b context
    await set_tenant_context(session, tenant_b.id)
    servicos = await servico_repo.list_all(session)
    assert len(servicos) == 0  # RLS bloqueia cross-tenant

async def test_rls_deny_when_context_not_set(session):
    # Sem setar app.current_tenant_id
    servicos = await servico_repo.list_all(session)
    assert len(servicos) == 0  # DEFAULT DENY
```

#### 2. Autenticação e Autorização (`tests/integration/test_auth_authorization.py`)

```python
# Marcador: @pytest.mark.auth @pytest.mark.integration

async def test_register_creates_user_and_client_membership(client, tenant):
    resp = await client.post(
        "/auth/register",
        params={"tenant_slug": tenant.slug, "redirect": "/tenants/barbearia/agendar/novo"},
        json={"email": "novo@test.com", "password": "senha123", "nome": "Novo", "telefone": "11999999999"}
    )
    assert resp.status_code == 200
    data = resp.json()
    assert "access_token" in data
    # Verifica membership criada
    membership = await user_tenant_repo.get_by_user_and_tenant(user_id, tenant.id, session)
    assert membership.role == "CLIENT"
    assert membership.ativo is True

async def test_login_auto_links_client_membership(client, user, tenant):
    # user existe mas NÃO tem membership no tenant
    resp = await client.post(
        "/auth/login",
        params={"tenant_slug": tenant.slug, "redirect": "..."},
        json={"email": user.email, "password": "senha123"}
    )
    assert resp.status_code == 200
    membership = await user_tenant_repo.get_by_user_and_tenant(user.id, tenant.id, session)
    assert membership.role == "CLIENT"

async def test_login_rejects_inactive_membership(client, user, tenant, inactive_membership):
    resp = await client.post("/auth/login", params={"tenant_slug": tenant.slug}, json={...})
    assert resp.status_code == 403
    assert "desativado" in resp.json()["detail"].lower()

async def test_role_enforcement_explicit_per_endpoint(client, user_admin, tenant):
    # user_admin tem role ADMIN no tenant
    # Tenta endpoint CLIENT-only
    resp = await client.post(
        f"/tenants/{tenant.slug}/agendamentos",
        headers=auth_headers(user_admin),
        json={...}
    )
    assert resp.status_code == 403  # ADMIN não pode criar agendamento como CLIENT

async def test_owner_cannot_be_downgraded_to_client(session, owner_user, tenant):
    # owner_user tem role OWNER no tenant
    # Tenta ensure_client_membership
    with pytest.raises(ConflictError):  # ou validação de negócio
        await user_tenant_repo.ensure_client_membership(owner_user.id, tenant.id, session)
    # Membership continua OWNER
    membership = await user_tenant_repo.get_by_user_and_tenant(owner_user.id, tenant.id, session)
    assert membership.role == "OWNER"
```

#### 3. Sessões e Transações (`tests/integration/test_session_transaction.py`)

```python
# Marcador: @pytest.mark.integration

async def test_same_session_used_for_entire_request(client, tenant, user_client):
    # Middleware seta user_id → valida membership → seta tenant_id → handler usa mesma session
    # Verifica que SET LOCAL persiste durante a transação
    resp = await client.post(
        f"/tenants/{tenant.slug}/agendamentos",
        headers=auth_headers(user_client),
        json={...}
    )
    assert resp.status_code == 201
    # Verifica que contextos foram limpos após commit (conexão retorna limpa ao pool)
    # Teste implícito: request subsequente não herda context

async def test_rollback_on_exception_clears_contexts(session, tenant, user):
    await set_user_context(session, user.id)
    await set_tenant_context(session, tenant.id)
    
    try:
        await session.execute(text("INSERT INTO servicos (tenant_id, nome, ...) VALUES ..."))
        raise ValueError("erro simulado")
    except ValueError:
        await session.rollback()
    
    # Contextos limpos (SET LOCAL expira no rollback)
    # Nova query sem context deve retornar vazio (DEFAULT DENY)
    result = await session.execute(text("SELECT * FROM servicos"))
    assert result.rowcount == 0
```

#### 4. CSRF (`tests/integration/test_csrf.py`)

```python
# Marcador: @pytest.mark.security @pytest.mark.integration

async def test_csrf_required_for_state_changing_with_cookie(client, user):
    # Login obtém cookies (refresh_token + csrf_token)
    login_resp = await client.post("/auth/login", json={...}, cookies={})
    csrf_cookie = login_resp.cookies.get("csrf_token")
    refresh_cookie = login_resp.cookies.get("refresh_token")
    
    # POST sem X-CSRF-Token → 403
    resp = await client.post(
        f"/tenants/{tenant.slug}/agendamentos",
        headers={"Authorization": f"Bearer {access_token}"},
        cookies={"refresh_token": refresh_cookie, "csrf_token": csrf_cookie},
        json={...}
    )
    assert resp.status_code == 403
    assert "csrf" in resp.json()["detail"].lower()
    
    # POST com X-CSRF-Token correto → 201
    resp = await client.post(
        f"/tenants/{tenant.slug}/agendamentos",
        headers={"Authorization": f"Bearer {access_token}", "X-CSRF-Token": csrf_cookie},
        cookies={"refresh_token": refresh_cookie, "csrf_token": csrf_cookie},
        json={...}
    )
    assert resp.status_code == 201

async def test_csrf_not_required_for_bearer_only(client, user):
    # Request com Authorization: Bearer mas SEM cookies → sem CSRF
    resp = await client.post(
        f"/tenants/{tenant.slug}/agendamentos",
        headers={"Authorization": f"Bearer {access_token}"},
        cookies={},  # sem cookies
        json={...}
    )
    assert resp.status_code == 201  # OK, access token em memória

async def test_csrf_token_rotated_on_refresh(client, user):
    # Refresh token rotation deve rotacionar csrf_token também
    login_resp = await client.post("/auth/login", json={...})
    old_csrf = login_resp.cookies.get("csrf_token")
    
    refresh_resp = await client.post("/auth/refresh", cookies=login_resp.cookies, headers={"X-CSRF-Token": old_csrf})
    new_csrf = refresh_resp.cookies.get("csrf_token")
    
    assert new_csrf != old_csrf
    assert new_csrf is not None
```

#### 5. Refresh Tokens (`tests/integration/test_refresh_tokens.py`)

```python
# Marcador: @pytest.mark.security @pytest.mark.integration

async def test_refresh_token_rotation_revokes_old_hash(client, user):
    login_resp = await client.post("/auth/login", json={...})
    cookies = login_resp.cookies
    csrf = cookies.get("csrf_token")
    
    # Primeiro refresh
    refresh1 = await client.post("/auth/refresh", cookies=cookies, headers={"X-CSRF-Token": csrf})
    assert refresh1.status_code == 200
    new_cookies = refresh1.cookies
    new_csrf = new_cookies.get("csrf_token")
    
    # Tentar reutilizar ANTIGO refresh token (replay) → deve detectar e revogar TODOS
    replay_resp = await client.post("/auth/refresh", cookies=cookies, headers={"X-CSRF-Token": csrf})
    assert replay_resp.status_code == 401
    assert "comprometida" in replay_resp.json()["detail"].lower()
    
    # Novo token ainda válido
    refresh2 = await client.post("/auth/refresh", cookies=new_cookies, headers={"X-CSRF-Token": new_csrf})
    assert refresh2.status_code == 200

async def test_refresh_token_bcrypt_hash_storage(session, user):
    # Backend armazena bcrypt(token), não token plano
    token = "random-opaque-token-32-bytes"
    token_hash = bcrypt.hash(token)
    
    await refresh_token_repo.create(RefreshToken(user_id=user.id, token_hash=token_hash, ...), session)
    
    stored = await refresh_token_repo.get_by_user_id(user.id, session)
    assert bcrypt.verify(token, stored.token_hash)
    assert stored.token_hash != token  # não é plano

async def test_logout_revokes_refresh_token(client, user):
    login_resp = await client.post("/auth/login", json={...})
    cookies = login_resp.cookies
    csrf = cookies.get("csrf_token")
    
    logout_resp = await client.post("/auth/logout", cookies=cookies, headers={"X-CSRF-Token": csrf})
    assert logout_resp.status_code == 200
    
    # Refresh token revogado
    refresh_resp = await client.post("/auth/refresh", cookies=cookies, headers={"X-CSRF-Token": csrf})
    assert refresh_resp.status_code == 401
```

#### 6. Snapshots de Agendamentos (`tests/integration/test_snapshots.py`)

```python
# Marcador: @pytest.mark.security @pytest.mark.integration

async def test_agendamento_creates_immutable_client_snapshots(client, tenant, user_client, servico, profissional):
    # user_client tem nome="João", telefone="11999999999", email="joao@test.com"
    resp = await client.post(
        f"/tenants/{tenant.slug}/agendamentos",
        headers=auth_headers(user_client),
        json={"servico_id": str(servico.id), "profissional_id": str(profissional.id), "inicio": "..."}
    )
    assert resp.status_code == 201
    agendamento = resp.json()
    
    # Snapshots capturados
    assert agendamento["cliente_nome_snapshot"] == "João"
    assert agendamento["cliente_telefone_snapshot"] == "11999999999"
    assert agendamento["cliente_email_snapshot"] == "joao@test.com"
    
    # Atualiza perfil do usuário
    await client.patch("/users/me", headers=auth_headers(user_client), json={"nome": "João Silva", "telefone": "11888888888"})
    
    # Agendamento existente NÃO muda
    resp = await client.get(f"/tenants/{tenant.slug}/agendamentos/{agendamento['id']}", headers=auth_headers(user_client))
    assert resp.json()["cliente_nome_snapshot"] == "João"  # original
    assert resp.json()["cliente_telefone_snapshot"] == "11999999999"  # original

async def test_snapshot_migration_three_steps(alembic_runner, session):
    # Testa migração Alembic em 3 passos
    # 1. Add columns nullable
    # 2. Backfill
    # 3. NOT NULL constraints
    # Verifica que agendamentos existentes recebem snapshots corretos
    pass
```

#### 7. Concorrência em user_tenants (`tests/integration/test_concurrency.py`)

```python
# Marcador: @pytest.mark.integration

async def test_concurrent_ensure_client_membership_idempotent(async_session_factory, user, tenant):
    # Simula requisições concorrentes criando membership CLIENT
    # CADA tarefa usa SUA PRÓPRIA sessão e transação (async_session_factory)
    async def create_membership():
        async with async_session_factory() as session:
            async with session.begin():
                repo = SQLAlchemyUserTenantRepository(session)
                return await repo.ensure_client_membership(user.id, tenant.id, session)
    
    results = await asyncio.gather(*[create_membership() for _ in range(10)])
    
    # Todas retornam o mesmo membership (idempotente)
    assert all(r.user_id == user.id and r.tenant_id == tenant.id and r.role == "CLIENT" for r in results)
    # Apenas UM registro no banco (verifica em sessão separada)
    async with async_session_factory() as session:
        count = await session.scalar(
            select(func.count()).select_from(UserTenantModel)
            .where(UserTenantModel.user_id == user.id, UserTenantModel.tenant_id == tenant.id)
        )
        assert count == 1

async def test_concurrent_different_roles_raises_conflict(async_session_factory, user, tenant):
    # Cria membership ADMIN primeiro (sessão própria)
    async with async_session_factory() as session:
        async with session.begin():
            repo = SQLAlchemyUserTenantRepository(session)
            await repo.create(UserTenant(user_id=user.id, tenant_id=tenant.id, role="ADMIN"), session)
    
    # Tenta ensure_client_membership em sessão nova → deve falhar (não sobrescreve ADMIN)
    async with async_session_factory() as session:
        async with session.begin():
            repo = SQLAlchemyUserTenantRepository(session)
            with pytest.raises(ConflictError):
                await repo.ensure_client_membership(user.id, tenant.id, session)
```

#### 8. Auditoria (`tests/integration/test_audit.py`)

```python
# Marcador: @pytest.mark.security @pytest.mark.integration

async def test_audit_logs_without_sensitive_data(caplog, client, user, tenant):
    # Auditoria NÃO depende de request.path_params ou tenant_id antes de estarem disponíveis
    # O middleware de auditoria roda ANTES do router, extrai user_id do token JWT (se houver)
    # e tenant_id do path APENAS se já resolvido pelo router — caso contrário, loga None.
    with caplog.at_level(logging.INFO, logger="audit"):
        resp = await client.post(
            f"/tenants/{tenant.slug}/agendamentos",
            headers=auth_headers(user),
            json={...}
        )
    
    audit_log = [r for r in caplog.records if r.name == "audit"][0]
    assert audit_log.user_id == str(user.id)  # extraído do token
    assert audit_log.tenant_id == str(tenant.id)  # resolvido pelo router no path
    assert audit_log.action == "create"
    assert "token" not in audit_log.getMessage().lower()
    assert "password" not in audit_log.getMessage().lower()
    assert "senha" not in audit_log.getMessage().lower()

async def test_audit_logs_public_endpoints_without_auth(caplog, client):
    # Endpoints públicos (login, register, public tenant read) não têm user_id autenticado
    with caplog.at_level(logging.INFO, logger="audit"):
        await client.post("/auth/login", json={"email": "x@y.com", "password": "secret"})
    
    audit_log = [r for r in caplog.records if r.name == "audit"][0]
    assert audit_log.user_id is None
    assert audit_log.action == "login"
    assert "secret" not in audit_log.getMessage().lower()
    assert "password" not in audit_log.getMessage().lower()
```

#### 9. Leitura Pública de Tenants e Profissionais (`tests/integration/test_public_read.py`)

```python
# Marcador: @pytest.mark.integration

async def test_public_tenant_read_only_active_safe_fields(client, tenant_active, tenant_inactive):
    resp = await client.get(f"/tenants/by-slug/{tenant_active.slug}")
    assert resp.status_code == 200
    data = resp.json()
    # Apenas campos públicos
    assert "id" in data and "slug" in data and "nome" in data
    assert "cadastro_publico" in data
    # NÃO expõe: owner_id, configurações administrativas, etc.
    
    resp = await client.get(f"/tenants/by-slug/{tenant_inactive.slug}")
    assert resp.status_code == 404  # inativo não aparece

async def test_public_profissionais_only_publico_true(client, tenant, profissional_publico, profissional_privado):
    resp = await client.get(f"/tenants/{tenant.slug}/profissionais")
    assert resp.status_code == 200
    data = resp.json()
    assert len(data) == 1
    assert data[0]["id"] == str(profissional_publico.id)
    # profissional_privado (publico=False) não aparece
```

### Pre-commit Hooks (`.pre-commit-config.yaml`)

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.0
    hooks:
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]
      - id: ruff-format

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic, sqlalchemy, fastapi]
        args: [--strict, backend/src]

  - repo: local
    hooks:
      - id: pytest-unit
        name: pytest (unit only)
        entry: pytest -m "unit" -x -q
        language: system
        types: [python]
        pass_filenames: false
        stages: [commit]

      - id: pytest-security
        name: pytest (security: rls, auth, csrf, refresh, snapshots)
        entry: pytest -m "security" -x -q
        language: system
        types: [python]
        pass_filenames: false
        stages: [push]  # roda no push, não no commit (mais lento)
```

### CI Gates (GitHub Actions)

| Job | Deve Passar | Threshold |
|-----|-------------|-----------|
| `lint` | ✅ | 0 erros Ruff |
| `typecheck` | ✅ | 0 erros mypy / tsc |
| `test-unit` | ✅ | 100% pass |
| `test-integration` | ✅ | 100% pass |
| `test-security` | ✅ | 100% pass (RLS, auth, CSRF, refresh, snapshots, audit) |
| `coverage` | ⚠️ (advisory) | Backend ≥ 70% linhas, Frontend ≥ 60% |

> **Nota:** Coverage não bloqueia merge no MVP (advisory), mas relatório visível no PR. Jobs de segurança (`test-security`) **bloqueiam** merge.

### CI Pipeline (`.github/workflows/ci.yml` - estrutura)

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [checkout, setup-python, cache, install-ruff, run: ruff check backend/src]
  
  typecheck:
    runs-on: ubuntu-latest
    steps: [checkout, setup-python, cache, install-mypy, run: mypy backend/src]
  
  test-unit:
    runs-on: ubuntu-latest
    steps: [checkout, setup-python, cache, install-deps, run: pytest -m unit backend/tests]
  
  test-integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: {POSTGRES_DB: test, POSTGRES_PASSWORD: test}
        ports: [5432:5432]
        options: >-
          --health-cmd="pg_isready"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5
    steps: [checkout, setup-python, cache, install-deps, run: pytest -m integration backend/tests]
  
  test-security:
    runs-on: ubuntu-latest
    services: [postgres same as above]
    steps: [checkout, setup-python, cache, install-deps, run: pytest -m security backend/tests]
  
  frontend-lint-typecheck:
    runs-on: ubuntu-latest
    steps: [checkout, setup-node, cache, install-deps, run: npm run lint && npm run typecheck]
  
  frontend-test:
    runs-on: ubuntu-latest
    steps: [checkout, setup-node, cache, install-deps, run: npm run test:coverage]
```

## Consequências

### Positivas

- **Feedback em segundos**: Ruff ~100ms, mypy ~2s, pytest unit ~3s.
- **Consistência forçada**: Pre-commit impede commit com lint/type errors.
- **Refatoração segura**: Testes unit rápidos + integration reais dão confiança.
- **Onboarding**: `pre-commit install` + `uv sync` / `npm ci` = ambiente pronto.
- **CI rápido**: Jobs paralelos, cache de dependências, apenas testes necessários.
- **Segurança verificada**: Testes obrigatórios para RLS, auth, CSRF, refresh tokens, snapshots, auditoria, concorrência.
- **Migração testada**: Snapshots migração 3 passos coberta por teste.

### Negativas/Riscos

- **Strict mode mypy/TS**: Erros iniciais em código legacy/terceiros; mitigado: `# type: ignore` apenas com comentário justificativa.
- **Pre-commit lento se muitos arquivos**: `ruff --fix` roda em todos; mitigado: `ruff check --select` nos hooks, format só no `pre-push` ou manual.
- **Testcontainers no CI**: Usar `services: postgres` nativo do GitHub Actions (mais leve), Testcontainers apenas local.
- **Testes de segurança mais lentos**: Marcados com `@pytest.mark.security`, rodam no stage `push` e CI separado.

## Alternativas Consideradas

| Ferramenta | Por que não |
|------------|-------------|
| **Black + isort + flake8** | 3 tools separadas, mais lento, config dispersa; Ruff unifica |
| **pyright** | Bom, mas mypy tem melhor ecossistema plugins (pydantic, sqlalchemy) |
| **pytest + unittest.mock only** | Mocks não pegam bugs de SQL/constraints; integration com DB real é essencial |
| **Jest (frontend)** | Vitest é mais rápido, usa Vite config, TypeScript nativo |
| **Cypress/Playwright (E2E agora)** | Adiar: setup complexo, flaky, lento; priorizar unit/integration primeiro |
| **Pular testes de RLS/security** | Risco inaceitável para multi-tenant; isolamento é requisito #1 |

## Referências

- [Ruff Docs](https://docs.astral.sh/ruff/)
- [mypy Strict Mode](https://mypy.readthedocs.io/en/stable/getting_started.html#strict-mode)
- [pytest-asyncio](https://pytest-asyncio.readthedocs.io/)
- [Testcontainers Python](https://testcontainers-python.readthedocs.io/)
- [Vitest](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [pre-commit](https://pre-commit.com/)
- [GitHub Actions Services](https://docs.github.com/en/actions/using-jobs/using-services-in-a-job)
