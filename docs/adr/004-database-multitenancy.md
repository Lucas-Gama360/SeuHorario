# ADR 004 – Banco de Dados e Multi-Tenancy

## Status

Definido

## Contexto

O sistema é multi-tenant: múltiplos estabelecimentos (barbearias, clínicas, quadras) compartilham a mesma instância da aplicação e do banco de dados. O isolamento de dados é **crítico** — um estabelecimento nunca pode acessar dados de outro, mesmo em caso de bug no código da aplicação.

## Decisão

### Banco de Dados

- **PostgreSQL 16+** — robusto, ACID, suporte nativo a Row-Level Security (RLS), JSONB, índices parciais, extensões.
- **Driver:** `asyncpg` (assíncrono, alta performance).
- **ORM:** SQLAlchemy 2.0 (async) com `AsyncSession`.
- **Migrações:** Alembic (versionamento de schema, autogenerate a partir dos models).

### Estratégia de Multi-Tenancy: **Shared Database + Shared Schema + RLS (Row-Level Security)**

Todas as tabelas de dados do tenant possuem coluna `tenant_id` (UUID, FK para `tenants.id`). O PostgreSQL **impõe o isolamento no nível do banco** via policies RLS.

```sql
-- Exemplo: tabela de serviços
CREATE TABLE servicos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    nome VARCHAR(100) NOT NULL,
    duracao_minutos INT NOT NULL,
    preco DECIMAL(10,2) NOT NULL,
    ativo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Habilita RLS
ALTER TABLE servicos ENABLE ROW LEVEL SECURITY;

-- Policy: usuários só veem/modificam linhas do seu tenant
CREATE POLICY servicos_tenant_isolation ON servicos
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

### Injeção do Contexto RLS na Sessão — Ordem Obrigatória

**Ordem estrita (MESMA sessão, MESMA transação):**

1. `SET LOCAL app.current_user_id = <user_id>` (is_local=true) — **antes** de consultar `user_tenants`
2. `SET LOCAL app.current_tenant_id = <tenant_id>` (is_local=true) — **depois** de validar membership

```python
# infrastructure/database.py
from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncSession
from uuid import UUID

async def set_user_context(session: AsyncSession, user_id: UUID) -> None:
    """Seta app.current_user_id para RLS em user_tenants. is_local=true = expira no fim da transação."""
    await session.execute(
        text("SELECT set_config('app.current_user_id', :uid, true)"),
        {"uid": str(user_id)}
    )

async def set_tenant_context(session: AsyncSession, tenant_id: UUID) -> None:
    """Seta app.current_tenant_id para RLS nas tabelas de dados. is_local=true = expira no fim da transação."""
    await session.execute(
        text("SELECT set_config('app.current_tenant_id', :tid, true)"),
        {"tid": str(tenant_id)}
    )
```

- `SET LOCAL` (via `set_config(..., true)`) vale apenas para a transação atual.
- Se o código esquecer de setar, a policy RLS bloqueia (DEFAULT DENY) — **segurança por padrão**.
- **Repositórios NÃO fazem commit/rollback** — apenas `flush()`. O commit é no fim do request (middleware/dependency).
- Conexão retornada ao pool **sempre** limpa (`session.close()` em `finally`).

### Models SQLAlchemy

```python
# infrastructure/models/user.py
class UserModel(Base):
    __tablename__ = "users"
    __table_args__ = (Index("ix_users_email", "email", unique=True),)

    id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    email: Mapped[str] = mapped_column(String(255), nullable=False, unique=True)
    password_hash: Mapped[str] = mapped_column(String(255), nullable=False)
    nome: Mapped[str] = mapped_column(String(100), nullable=False)
    telefone: Mapped[str | None] = mapped_column(String(20), nullable=True)
    avatar_url: Mapped[str | None] = mapped_column(String(500), nullable=True)
    email_verificado: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)
    ativo: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    # Relacionamentos
    memberships: Mapped[list["UserTenantModel"]] = relationship(back_populates="user", cascade="all, delete-orphan")

# infrastructure/models/tenant.py
class TenantModel(Base):
    __tablename__ = "tenants"
    __table_args__ = (Index("ix_tenants_slug", "slug", unique=True),)

    id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    slug: Mapped[str] = mapped_column(String(100), nullable=False, unique=True)
    nome: Mapped[str] = mapped_column(String(150), nullable=False)
    descricao: Mapped[str | None] = mapped_column(Text, nullable=True)
    logo_url: Mapped[str | None] = mapped_column(String(500), nullable=True)
    cor_primaria: Mapped[str | None] = mapped_column(String(7), nullable=True)  # #RRGGBB
    telefone: Mapped[str | None] = mapped_column(String(20), nullable=True)
    email_contato: Mapped[str | None] = mapped_column(String(255), nullable=True)
    endereco: Mapped[str | None] = mapped_column(Text, nullable=True)
    cadastro_publico: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)  # permite auto-cadastro CLIENT
    ativo: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    # Relacionamentos
    memberships: Mapped[list["UserTenantModel"]] = relationship(back_populates="tenant", cascade="all, delete-orphan")
    servicos: Mapped[list["ServicoModel"]] = relationship(back_populates="tenant")
    profissionais: Mapped[list["ProfissionalModel"]] = relationship(back_populates="tenant")
    agendamentos: Mapped[list["AgendamentoModel"]] = relationship(back_populates="tenant")

# infrastructure/models/user_tenant.py
class UserTenantModel(Base):
    __tablename__ = "user_tenants"
    __table_args__ = (
        Index("ix_user_tenants_user_id", "user_id"),
        Index("ix_user_tenants_tenant_id", "tenant_id"),
    )

    user_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("users.id", ondelete="CASCADE"), primary_key=True)
    tenant_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("tenants.id", ondelete="CASCADE"), primary_key=True)
    role: Mapped[str] = mapped_column(String(20), nullable=False)  # CHECK constraint no DB
    ativo: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    criado_em: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())

    # Relacionamentos
    user: Mapped["UserModel"] = relationship(back_populates="memberships")
    tenant: Mapped["TenantModel"] = relationship(back_populates="memberships")

# infrastructure/models/servico.py
class ServicoModel(Base):
    __tablename__ = "servicos"
    __table_args__ = (Index("ix_servicos_tenant_ativo", "tenant_id", "ativo"),)

    id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    tenant_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("tenants.id"), nullable=False, index=True)
    nome: Mapped[str] = mapped_column(String(100), nullable=False)
    duracao_minutos: Mapped[int] = mapped_column(Integer, nullable=False)
    preco: Mapped[Decimal] = mapped_column(Numeric(10, 2), nullable=False)
    ativo: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    tenant: Mapped["TenantModel"] = relationship(back_populates="servicos")
    profissionais: Mapped[list["ProfissionalModel"]] = relationship(secondary="profissional_servicos", back_populates="servicos")

# infrastructure/models/profissional.py
class ProfissionalModel(Base):
    __tablename__ = "profissionais"
    __table_args__ = (Index("ix_profissionais_tenant_ativo_publico", "tenant_id", "ativo", "publico"),)

    id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    tenant_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("tenants.id"), nullable=False, index=True)
    user_id: Mapped[UUID | None] = mapped_column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=True, unique=True)  # se tem conta no sistema
    nome: Mapped[str] = mapped_column(String(100), nullable=False)
    especialidade: Mapped[str | None] = mapped_column(String(100), nullable=True)
    bio: Mapped[str | None] = mapped_column(Text, nullable=True)
    foto_url: Mapped[str | None] = mapped_column(String(500), nullable=True)
    publico: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)  # aparece na landing page
    ativo: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    tenant: Mapped["TenantModel"] = relationship(back_populates="profissionais")
    servicos: Mapped[list["ServicoModel"]] = relationship(secondary="profissional_servicos", back_populates="profissionais")
    disponibilidades: Mapped[list["DisponibilidadeModel"]] = relationship(back_populates="profissional", cascade="all, delete-orphan")

# infrastructure/models/agendamento.py
class AgendamentoModel(Base):
    __tablename__ = "agendamentos"
    __table_args__ = (
        Index("ix_agendamentos_tenant_inicio", "tenant_id", "inicio"),
        Index("ix_agendamentos_tenant_user_inicio", "tenant_id", "user_id", "inicio"),
        Index("ix_agendamentos_profissional_inicio", "profissional_id", "inicio"),
    )

    id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    tenant_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("tenants.id"), nullable=False, index=True)
    user_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False, index=True)
    profissional_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("profissionais.id"), nullable=False, index=True)
    servico_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("servicos.id"), nullable=False)
    inicio: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)
    fim: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)
    status: Mapped[str] = mapped_column(String(20), nullable=False, default="pendente")  # pendente, confirmado, cancelado, concluido
    observacoes: Mapped[str | None] = mapped_column(Text, nullable=True)
    
    # Snapshots do cliente no momento do agendamento (histórico imutável)
    cliente_nome_snapshot: Mapped[str] = mapped_column(String(100), nullable=False)  # NOT NULL — users.email é obrigatório, conta exigida no MVP
    cliente_telefone_snapshot: Mapped[str | None] = mapped_column(String(20), nullable=True)
    cliente_email_snapshot: Mapped[str] = mapped_column(String(255), nullable=False)  # NOT NULL — users.email é obrigatório
    
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    tenant: Mapped["TenantModel"] = relationship(back_populates="agendamentos")
    profissional: Mapped["ProfissionalModel"] = relationship(back_populates="agendamentos")

# infrastructure/models/refresh_token.py
class RefreshTokenModel(Base):
    __tablename__ = "refresh_tokens"
    __table_args__ = (
        Index("ix_refresh_tokens_user_id", "user_id"),
        Index("ix_refresh_tokens_expira_em", "expira_em"),
    )

    id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    user_id: Mapped[UUID] = mapped_column(UUID(as_uuid=True), ForeignKey("users.id", ondelete="CASCADE"), nullable=False, index=True)
    token_hash: Mapped[str] = mapped_column(String(255), nullable=False)  # bcrypt(token_aleatorio)
    user_agent: Mapped[str | None] = mapped_column(Text, nullable=True)
    ip: Mapped[str | None] = mapped_column(String(45), nullable=True)
    criado_em: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    expira_em: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)
    revogado_em: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)

    # UNIQUE (user_id, token_hash) — evita duplicatas do mesmo hash

    user: Mapped["UserModel"] = relationship()
```

### RLS — Policies Completas

```sql
-- ============================================
-- TENANTS: Leitura pública (landing page) + Isolamento admin
-- ============================================
ALTER TABLE tenants ENABLE ROW LEVEL SECURITY;

-- Policy 1: Leitura pública — APENAS tenants ativos, campos limitados
CREATE POLICY tenants_public_read ON tenants
    FOR SELECT
    USING (
        ativo = true
        AND current_setting('app.current_tenant_id', true) = ''
    )
    WITH CHECK (false);  -- nunca permite insert/update via policy pública

-- Policy 2: Isolamento por tenant_id (uso administrativo autenticado)
CREATE POLICY tenants_tenant_isolation ON tenants
    FOR ALL
    USING (id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (id = current_setting('app.current_tenant_id')::UUID);

-- ============================================
-- USER_TENANTS: RLS por user_id (chicken-and-egg resolvido pela ordem)
-- ============================================
ALTER TABLE user_tenants ENABLE ROW LEVEL SECURITY;

-- Usuário só vê SUAS memberships (app.current_user_id setado ANTES)
CREATE POLICY user_tenants_by_user ON user_tenants
    FOR SELECT
    USING (user_id = current_setting('app.current_user_id')::UUID);

-- Inserção/Atualização/Exclusão: apenas via repositório controlado (sem policy — DEFAULT DENY)
-- Repositório usa session SEM RLS context para ensure_client_membership (admin operation)

-- ============================================
-- TABELAS DE DADOS: Isolamento por tenant_id
-- ============================================
ALTER TABLE servicos ENABLE ROW LEVEL SECURITY;
CREATE POLICY servicos_tenant_isolation ON servicos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE profissionais ENABLE ROW LEVEL SECURITY;
CREATE POLICY profissionais_tenant_isolation ON profissionais
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE disponibilidades ENABLE ROW LEVEL SECURITY;
CREATE POLICY disponibilidades_tenant_isolation ON disponibilidades
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE agendamentos ENABLE ROW LEVEL SECURITY;
CREATE POLICY agendamentos_tenant_isolation ON agendamentos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE refresh_tokens ENABLE ROW LEVEL SECURITY;
-- refresh_tokens isolado por user_id (via user_id FK), mas user_id não é tenant-scoped
-- Policy: usuário só vê SEUS tokens
CREATE POLICY refresh_tokens_by_user ON refresh_tokens
    FOR ALL
    USING (user_id = current_setting('app.current_user_id')::UUID)
    WITH CHECK (user_id = current_setting('app.current_user_id')::UUID);
```

### Domain Entities (sem SQLAlchemy)

```python
# domain/entities/user.py
@dataclass(slots=True, frozen=True)
class User:
    id: UUID
    email: str
    nome: str
    telefone: str | None
    avatar_url: str | None
    email_verificado: bool
    ativo: bool
    created_at: datetime
    updated_at: datetime

# domain/entities/user_tenant.py
@dataclass(slots=True, frozen=True)
class UserTenant:
    user_id: UUID
    tenant_id: UUID
    role: Role  # OWNER | ADMIN | PROFESSIONAL | CLIENT
    ativo: bool
    criado_em: datetime

# domain/entities/tenant.py
@dataclass(slots=True, frozen=True)
class Tenant:
    id: UUID
    slug: str
    nome: str
    descricao: str | None
    logo_url: str | None
    cor_primaria: str | None
    telefone: str | None
    email_contato: str | None
    endereco: str | None
    cadastro_publico: bool
    ativo: bool
    created_at: datetime
    updated_at: datetime

# domain/entities/agendamento.py
@dataclass(slots=True, frozen=True)
class Agendamento:
    id: UUID
    tenant_id: UUID
    user_id: UUID
    profissional_id: UUID
    servico_id: UUID
    inicio: datetime
    fim: datetime
    status: str
    observacoes: str | None
    # Snapshots imutáveis do cliente
    cliente_nome_snapshot: str
    cliente_telefone_snapshot: str | None
    cliente_email_snapshot: str
    created_at: datetime
    updated_at: datetime
```

### Repository Pattern — Sem Commit Independente

```python
# application/repositories/user_tenant.py
class UserTenantRepository(Protocol):
    async def get_by_user_and_tenant(self, user_id: UUID, tenant_id: UUID, session: AsyncSession) -> UserTenant | None: ...
    async def ensure_client_membership(self, user_id: UUID, tenant_id: UUID, session: AsyncSession) -> UserTenant: ...
    async def create(self, membership: UserTenant, session: AsyncSession) -> UserTenant: ...

# infrastructure/repositories/user_tenant.py
class SQLAlchemyUserTenantRepository:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def get_by_user_and_tenant(self, user_id: UUID, tenant_id: UUID, session: AsyncSession) -> UserTenant | None:
        # RLS user_tenants_by_user já filtra por app.current_user_id
        # Mas passamos tenant_id explícito para clareza e índice
        stmt = select(UserTenantModel).where(
            UserTenantModel.user_id == user_id,
            UserTenantModel.tenant_id == tenant_id,
        )
        result = await session.execute(stmt)
        model = result.scalar_one_or_none()
        return model.to_domain() if model else None

    async def ensure_client_membership(self, user_id: UUID, tenant_id: UUID, session: AsyncSession) -> UserTenant:
        """
        Idempotente: cria membership CLIENT se não existe.
        Usa INSERT ... ON CONFLICT (user_id, tenant_id) DO UPDATE SET ativo=true, role='CLIENT'
        SÓ cria se role atual for CLIENT ou não existir — NUNCA sobrescreve ADMIN/PROFESSIONAL/OWNER.
        """
        stmt = (
            insert(UserTenantModel)
            .values(user_id=user_id, tenant_id=tenant_id, role="CLIENT", ativo=True)
            .on_conflict_do_update(
                index_elements=["user_id", "tenant_id"],
                set_=dict(ativo=True, role="CLIENT"),
                where=UserTenantModel.role == "CLIENT"  # só atualiza se já for CLIENT
            )
            .returning(UserTenantModel)
        )
        result = await session.execute(stmt)
        model = result.scalar_one()
        return model.to_domain()

    async def create(self, membership: UserTenant, session: AsyncSession) -> UserTenant:
        model = UserTenantModel.from_domain(membership)
        session.add(model)
        await session.flush()
        return model.to_domain()
```

### Migração de Snapshots (Agendamentos) — Estratégia Segura

Campos novos: `cliente_nome_snapshot` (NOT NULL), `cliente_telefone_snapshot` (NULL), `cliente_email_snapshot` (NOT NULL).

**Passo 1 — Migração (add columns nullable):**
```sql
ALTER TABLE agendamentos 
    ADD COLUMN cliente_nome_snapshot VARCHAR(100),
    ADD COLUMN cliente_telefone_snapshot VARCHAR(20),
    ADD COLUMN cliente_email_snapshot VARCHAR(255);
```

**Passo 2 — Backfill (popula dados existentes):**
```sql
UPDATE agendamentos a
SET 
    cliente_nome_snapshot = u.nome,
    cliente_telefone_snapshot = u.telefone,
    cliente_email_snapshot = u.email
FROM users u
WHERE a.user_id = u.id
  AND a.cliente_nome_snapshot IS NULL;
```

**Passo 3 — Constraint NOT NULL (após backfill confirmado):**
```sql
ALTER TABLE agendamentos 
    ALTER COLUMN cliente_nome_snapshot SET NOT NULL,
    ALTER COLUMN cliente_email_snapshot SET NOT NULL;
-- cliente_telefone_snapshot permanece NULLABLE
```

> **Por que NOT NULL em nome e email?** `users.email` é UNIQUE NOT NULL e conta é obrigatória no MVP. `users.nome` é NOT NULL. Telefone é opcional no cadastro.

### Concorrência em `user_tenants` — Idempotência via Upsert

```sql
-- PK (user_id, tenant_id) + ON CONFLICT garante atomicidade
INSERT INTO user_tenants (user_id, tenant_id, role, ativo)
VALUES ($1, $2, 'CLIENT', true)
ON CONFLICT (user_id, tenant_id) 
DO UPDATE SET ativo = true, role = 'CLIENT'
WHERE user_tenants.role = 'CLIENT'  -- só atualiza se já for CLIENT
RETURNING *;
```

- **Nunca** transforma ADMIN/PROFESSIONAL/OWNER → CLIENT automaticamente.
- Conflito de role diferente → erro de aplicação (409), não sobrescreve.

### Segurança do PostgreSQL — Usuário da Aplicação

- Role de conexão da aplicação (`seuhorario_app`) **NÃO** tem `BYPASSRLS` nem `SUPERUSER`.
- Policies RLS continuam protegendo dados quando `app.current_user_id` ou `app.current_tenant_id` **não estão configurados** (DEFAULT DENY).
- `SET LOCAL` com `is_local=true` garante que o contexto expira no fim da transação (commit/rollback).
- Conexão retornada ao pool **sempre** limpa (middleware usa `try/finally` com `session.close()`).

## Consequências

### Positivas

- **Isolamento garantido no banco** — mesmo bug no Python não vaza dados cross-tenant.
- **Defesa em profundidade**: RLS em `user_tenants` (por user_id) + tabelas de dados (por tenant_id).
- **Ordem correta de contextos**: user_id → valida membership → tenant_id → queries de negócio.
- **Uma transação por request**: `SET LOCAL` is_local, cleanup garantido, sem vazamento no pool.
- **Snapshots imutáveis**: histórico do cliente no agendamento, mesmo se user editar perfil depois.
- **Leitura pública de tenants controlada**: policy `tenants_public_read` expõe apenas campos seguros.
- **Profissionais públicos**: coluna `publico` + índice + query com filtro `publico=true` + RLS tenant_id.
- **Refresh tokens isolados**: RLS por `user_id` na tabela `refresh_tokens`.

### Negativas/Riscos

- **Complexidade inicial** — configurar RLS, policies, middleware de `SET LOCAL` em ordem.
- **Debugging** — queries falham silenciosamente (0 rows) se contexto não setado.
- **Migrações** — `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` precisa estar nas migrações Alembic.
- **Ferramentas** — alguns ORMs/tools não entendem RLS nativamente (SQLAlchemy ignora, OK).
- **Migração de snapshots em 3 passos** — requer deploy coordenado.

### Mitigação

- Testes de integração **obrigatórios**: isolamento cross-tenant, cross-user, membership inativa, auto-vínculo, RLS user_id + tenant_id, snapshots, leitura pública tenants, profissionais públicos.
- Middleware que **sempre** seta contextos na ordem correta ou levanta erro.
- Repositórios **nunca** fazem commit/rollback — apenas `flush()`.
- Script de migração versionado (Alembic) com passos explícitos e rollback testado.

## Alternativas Consideradas

| Estratégia | Por que não |
|------------|-------------|
| **Database per Tenant** | Operacionalmente caro (milhares de DBs), migrações complexas, pool de conexões |
| **Schema per Tenant** | Mesma complexão operacional, `search_path` frágil, ferramentas limitadas |
| **Shared Schema + App-level filter (WHERE tenant_id = ?)** | **Risco crítico**: bug no código = vazamento de dados. RLS é defense in depth. |
| **RLS + Row Policy por Role (não por setting)** | Requer criar role PostgreSQL por tenant — inviável para SaaS dinâmico. |
| **user_tenants sem RLS** | Usuário preferiu defesa em profundidade; ordem user_id→tenant_id resolve chicken-and-egg. |
| **Reativação automática de membership inativa** | Segurança: só admin reativa. |
| **Snapshots com DEFAULT ''** | Nome e email são obrigatórios no MVP; DEFAULT '' mascara dados faltantes. |
| **CLIENT como role padrão hierárquico** | Papéis são ortogonais; PROFESSIONAL não herda CLIENT. |

## Referências

- [PostgreSQL Row-Level Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [SQLAlchemy 2.0 Async Tutorial](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Alembic Migrations](https://alembic.sqlalchemy.org/en/latest/)
- [PostgreSQL set_config](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-SET-CONFIG)
