# SeuHorario

Plataforma SaaS de agendamento online multi-tenant para barbearias, clínicas e quadras esportivas.

## Visão Geral

O **SeuHorario** é um sistema de agendamento online que permite que múltiplos negócios (tenants) gerenciem seus serviços, profissionais, disponibilidade e agendamentos de forma isolada e segura. Cada estabelecimento possui sua própria página pública para que clientes realizem agendamentos.

**MVP Foco:** Backend robusto, arquitetura limpa, banco de dados bem modelado, APIs seguras e frontend funcional e integrado.

---

## Stack Tecnológica

| Camada | Tecnologia | Justificativa |
|--------|------------|---------------|
| **Backend** | Python 3.11+ | Linguagem madura, tipagem forte, ecossistema rico |
| **Framework** | FastAPI | Assíncrono nativo, validação automática (Pydantic), OpenAPI automático |
| **ORM** | SQLAlchemy 2.0 | Async support, type-safe queries, migrações com Alembic |
| **Validação** | Pydantic v2 | Serialização/validação performática, integração nativa FastAPI |
| **Banco** | PostgreSQL | Relacional, ACID, Row-Level Security (RLS) para multi-tenancy |
| **Auth** | JWT (PyJWT) + bcrypt | Stateless, escalável, padrão da indústria |
| **Frontend** | React 18 + Vite | Ecossistema maduro, HMR rápido, TypeScript ready |
| **Estilização** | Tailwind CSS | Utility-first, design system consistente, bundle pequeno |
| **HTTP Client** | Axios | Interceptors, request/response transformation, amplamente usado |
| **Containerização** | Docker + Docker Compose | Ambiente reprodutível, isolado, produção-paridade |
| **CI/CD** | GitHub Actions | Integrado ao repositório, gratuito para privados |
| **Qualidade** | Ruff + Black + mypy + pytest | Lint/format/type-check/testes modernos e rápidos |

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Páginas   │  │ Componentes │  │   Services (Axios)      │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
└─────────┼────────────────┼─────────────────────┼────────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                        BACKEND (FastAPI)                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Routes    │  │  Schemas    │  │   Dependencies          │  │
│  │ (Presentation)│  │ (Pydantic)  │  │ (Auth, DB, Tenant)     │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│         │                │                     │                │
│         ▼                ▼                     ▼                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              APPLICATION LAYER (Use Cases)               │   │
│  │  • AgendamentoUseCase  • ServicoUseCase  • TenantUseCase │   │
│  └────────────────────────────┬────────────────────────────┘   │
│                               │                                │
│         ┌─────────────────────┼─────────────────────┐          │
│         ▼                     ▼                     ▼          │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐   │
│  │   DOMAIN    │      │ REPOSITORY  │      │  INFRA      │   │
│  │  (Entities) │◄────►│ (Interfaces)│◄────►│ (PostgreSQL)│   │
│  └─────────────┘      └─────────────┘      └─────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Princípios

- **Clean Architecture simplificada**: Camadas com dependências apontando para dentro (Domain → Application → Infrastructure → Presentation)
- **Multi-tenancy via RLS**: Row-Level Security no PostgreSQL garante isolamento no nível do banco
- **Dependency Injection**: FastAPI `Depends` para injetar repositórios, sessão DB, tenant atual
- **Async-first**: Todo o stack é assíncrono (FastAPI, SQLAlchemy async, asyncpg)
- **Uma transação por request**: Sessão DB única, contextos RLS via `SET LOCAL` (is_local=true), commit/rollback automático no fim

---

## Funcionalidades do MVP

### Autenticação e Autorização (ADR 005)

- **Conta global**: Um usuário (email único) acessa múltiplos estabelecimentos via memberships
- **Registro contextualizado**: `POST /auth/register?tenant_slug=...` cria usuário + membership CLIENT (idempotente)
- **Login com auto-vínculo**: `POST /auth/login?tenant_slug=...` garante membership CLIENT no tenant
- **JWT HS256**: Access Token 15min (memória React) + Refresh Token 7d (httpOnly cookie, rotação + detecção de replay)
- **Roles por tenant**: `OWNER`, `ADMIN`, `PROFESSIONAL`, `CLIENT` — **sem hierarquia implícita**, permissões explícitas por endpoint
- **CSRF**: Double-submit cookie pattern (`csrf_token` cookie + `X-CSRF-Token` header) para operações state-changing
- **Perfil global**: `GET /auth/me`, `PATCH /users/me` (fora de contexto de tenant)
- **Logout**: Revoga refresh token, limpa cookies

### Multi-Tenancy e Banco de Dados (ADR 004)

- **Estratégia**: Shared Database + Shared Schema + RLS
- **Tabelas com `tenant_id`**: `servicos`, `profissionais`, `disponibilidades`, `agendamentos`
- **RLS policies**:
  - `tenants_public_read`: Leitura pública apenas tenants ativos (campos seguros)
  - `tenants_tenant_isolation`: Isolamento admin por `app.current_tenant_id`
  - `user_tenants_by_user`: Usuário vê apenas SUAS memberships (via `app.current_user_id`)
  - Demais tabelas: Isolamento por `app.current_tenant_id`
- **Ordem de contextos**: 1) `SET LOCAL app.current_user_id` → 2) Valida `user_tenants` → 3) `SET LOCAL app.current_tenant_id`
- **Snapshots em agendamentos**: `cliente_nome_snapshot`, `cliente_telefone_snapshot`, `cliente_email_snapshot` (imutáveis)
- **Migração segura de snapshots**: 3 passos (add nullable → backfill → NOT NULL)

### Gestão de Estabelecimentos (Tenant)

- CRUD de estabelecimentos (apenas OWNER)
- Configurações: nome, slug público, telefone, email, endereço, cor primária, logo
- `cadastro_publico`: Permite auto-cadastro CLIENT via landing page
- Página pública acessível via `/{slug}` (landing) e `/tenants/{slug}/agendar/novo` (agendamento)

### Gestão de Serviços

- CRUD de serviços por estabelecimento (OWNER, ADMIN)
- Duração, preço, descrição, ativo/inativo
- Leitura pública: `GET /tenants/{slug}/servicos` (apenas ativos)

### Gestão de Profissionais

- CRUD de profissionais por estabelecimento (OWNER, ADMIN)
- Vinculação a serviços que executam (N:M)
- `publico`: Aparece na landing page pública
- Leitura pública: `GET /tenants/{slug}/profissionais` (apenas `publico=true`)
- Disponibilidade própria: `GET/PATCH /tenants/{slug}/profissionais/minha-disponibilidade` (PROFESSIONAL)

### Disponibilidade e Horários

- Configuração de dias/horários de trabalho por profissional
- Exceções (feriados, férias, bloqueios)
- Geração de slots disponíveis para agendamento
- Leitura pública: `GET /tenants/{slug}/disponibilidade`

### Agendamentos

- **Cliente (CLIENT)**: Cria agendamento **para si** (`POST /tenants/{slug}/agendamentos`), lista próprios (`GET .../meus`), cancela próprios
- **Profissional (PROFESSIONAL)**: Vê própria agenda (`GET .../minha-agenda`), confirma próprios agendamentos
- **Admin/Owner**: CRUD completo, vê todos agendamentos do tenant
- **Snapshots**: Nome, telefone, email do cliente no momento do agendamento (imutável)
- Status: `pendente`, `confirmado`, `cancelado`, `concluido`

### Área Administrativa (Dashboard)

- Visão geral: agendamentos do dia/semana/mês
- Calendário visual (semana/dia)
- Gestão de serviços, profissionais, horários
- Configurações do estabelecimento (OWNER)

### Página Pública de Agendamento

- Fluxo: Seleção serviço → profissional → data/horário → **login/registro obrigatório** → confirmação
- Validação de disponibilidade em tempo real
- `tenant_slug` + `redirect` na URL de login/registro

---

## Estrutura de Projetos (Conforme ADRs)

```
SeuHorario/
├── backend/
│   ├── src/
│   │   ├── domain/           # Entidades, value objects, exceções de domínio
│   │   ├── application/      # Use cases, DTOs, interfaces de repositório
│   │   ├── infrastructure/   # Implementações: DB, repositórios, auth, email
│   │   ├── presentation/     # FastAPI routes, schemas, dependencies
│   │   └── main.py           # App factory, lifespan, middlewares
│   ├── tests/
│   │   ├── unit/             # Testes de domínio/application (mockados)
│   │   ├── integration/      # Testes com DB real (Testcontainers PostgreSQL — **obrigatório para RLS**)
│   │   └── conftest.py       # Fixtures compartilhadas
│   ├── alembic/              # Migrações de banco
│   ├── pyproject.toml        # Dependências, configurações ferramentas
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/                    # Páginas roteadas
│   │   │   ├── public/               # Landing, Agendamento, Auth
│   │   │   ├── client/               # CLIENT (meus agendamentos, perfil)
│   │   │   ├── professional/         # PROFESSIONAL (agenda, disponibilidade)
│   │   │   ├── admin/                # ADMIN/OWNER (dashboard, CRUD)
│   │   │   └── NotFound.tsx
│   │   ├── components/               # UI (shadcn), layout, forms
│   │   ├── services/                 # Axios + TanStack Query hooks
│   │   ├── hooks/                    # useAuth, useTenant, useCsrfToken...
│   │   ├── contexts/                 # AuthProvider, TenantProvider, CsrfProvider
│   │   ├── types/                    # TypeScript interfaces (espelham Pydantic)
│   │   └── utils/                    # formatters, validators, csrf, constants
│   │   ├── routes/                   # React Router config por role
│   │   ├── App.tsx                   # Providers + Router
│   │   ├── main.tsx                  # Entry point
│   │   └── index.css                 # Tailwind directives
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── Dockerfile
│   └── .env.example
├── docker-compose.yml
├── docker-compose.override.yml.example
├── .github/workflows/
├── docs/
│   ├── adr/                  # Architecture Decision Records
│   └── architecture/
├── README.md
└── .gitignore
```

---

## Como Rodar (Desenvolvimento)

> **Pré-requisitos:** Docker e Docker Compose instalados.

```bash
# 1. Clonar repositório
git clone <repo-url>
cd SeuHorario

# 2. Configurar variáveis de ambiente
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 3. Subir infraestrutura
docker compose up -d postgres

# 4. Rodar migrações (dentro do container backend)
docker compose run --rm backend alembic upgrade head

# 5. Subir aplicação completa
docker compose up -d

# Backend:  http://localhost:8000
# Frontend: http://localhost:5173
# API Docs: http://localhost:8000/docs (Swagger UI)
# ReDoc:    http://localhost:8000/redoc
```

---

## Variáveis de Ambiente Principais

### Backend (`.env`)

```env
DATABASE_URL=postgresql+asyncpg://user:pass@postgres:5432/seuhorario
SECRET_KEY=your-super-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
ENVIRONMENT=development
```

### Frontend (`.env`)

```env
VITE_API_URL=http://localhost:8000
```

---

## Documentação de Arquitetura (ADRs)

| ADR | Título | Status |
|-----|--------|--------|
| 001 | Padrão de Commit | Definido |
| 002 | Stack Tecnológica Backend | Definido |
| 003 | Estrutura de Pastas Backend | Definido |
| 004 | Banco de Dados e Multi-Tenancy | Definido |
| 005 | Autenticação e Autorização | Definido |
| 006 | Stack Frontend | Definido |
| 007 | Estrutura de Pastas Frontend | Definido |
| 008 | Testes e Qualidade | Definido |

---

## Convenções de Commit

Seguimos o padrão definido no [ADR 001](docs/adr/001-padrao-commit.md):

```
tipo(escopo): mensagem curta em inglês, lowercase

Exemplos:
feat(auth): add jwt login endpoint
fix(booking): prevent double booking same slot
refactor(repo): extract base repository class
docs(adr): add authentication decision record
test(unit): add service use case tests
chore(deps): update fastapi to 0.115
```

---

## Licença

MIT License — veja [LICENSE](LICENSE) para detalhes.
