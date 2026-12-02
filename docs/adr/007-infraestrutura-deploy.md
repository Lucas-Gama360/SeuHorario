# ADR 007 – Infraestrutura e Deploy

## Status

Definido

## Contexto

O MVP precisa de:
- Ambiente de desenvolvimento reprodutível e isolado (mesmo stack local ≈ produção).
- CI/CD automatizado: lint, type-check, testes, build, deploy em staging.
- Baixo custo e complexidade operacional (solo developer).
- Base para evolução futura (produção real).

## Decisão

### Containerização: Docker + Docker Compose

**Arquivos:**
- `backend/Dockerfile` — multi-stage (builder → runtime), non-root user, Python 3.11-slim.
- `frontend/Dockerfile` — multi-stage (node builder → nginx static serve), non-root.
- `docker-compose.yml` — orquestração local (postgres, backend, frontend).
- `docker-compose.override.yml` — overrides locais (volumes para hot reload, portas expostas), **não commitado** (`.gitignore`).
- `.dockerignore` — exclui `.git`, `__pycache__`, `node_modules`, `.venv`, `*.pyc`, `.env`, `tests/`, `docs/`.

**Serviços no `docker-compose.yml`:**

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: seuhorario
      POSTGRES_USER: seuhorario
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U seuhorario -d seuhorario"]
      interval: 5s
      timeout: 3s
      retries: 10

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql+asyncpg://seuhorario:${POSTGRES_PASSWORD}@postgres:5432/seuhorario
      SECRET_KEY: ${SECRET_KEY}
      ALGORITHM: HS256
      ACCESS_TOKEN_EXPIRE_MINUTES: 15
      REFRESH_TOKEN_EXPIRE_DAYS: 7
      ENVIRONMENT: development
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "8000:8000"
    volumes:
      - ./backend/src:/app/src  # hot reload (override)

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    environment:
      VITE_API_URL: http://localhost:8000
    ports:
      - "5173:5173"
    volumes:
      - ./frontend/src:/app/src  # hot reload (override)
    depends_on:
      - backend

volumes:
  postgres_data:
```

**Override local (`docker-compose.override.yml.example`):**

```yaml
# Copie para docker-compose.override.yml e ajuste se necessário
services:
  backend:
    volumes:
      - ./backend:/app
      - /app/__pycache__
    command: uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload

  frontend:
    volumes:
      - ./frontend:/app
      - /app/node_modules
    command: npm run dev -- --host 0.0.0.0 --port 5173
```

### CI/CD: GitHub Actions

**Workflows (`.github/workflows/`):**

| Workflow | Trigger | Jobs |
|----------|---------|------|
| `ci.yml` | Push/PR para `main` | `lint`, `typecheck`, `test`, `build-backend`, `build-frontend` |
| `cd-staging.yml` | Push para `main` (após CI verde) | `deploy-staging` (Render/Railway/Fly.io gratuito) |

**`ci.yml` (resumo):**

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - name: Install Ruff
        run: pip install ruff
      - name: Lint Backend
        run: ruff check backend/src
      - name: Lint Frontend
        run: |
          cd frontend && npm ci && npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - name: Install mypy
        run: pip install mypy
      - name: Typecheck Backend
        run: mypy backend/src
      - name: Typecheck Frontend
        run: |
          cd frontend && npm ci && npm run typecheck

  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env: { POSTGRES_DB: test, POSTGRES_USER: test, POSTGRES_PASSWORD: test }
        ports: [5432:5432]
        options: >-
          --health-cmd "pg_isready -U test -d test"
          --health-interval 5s --health-timeout 3s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - name: Setup Python
        uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - name: Install deps
        run: |
          cd backend && pip install -e ".[test]"
      - name: Run tests
        run: |
          cd backend && pytest -v --cov=src --cov-report=xml
      - name: Upload coverage
        uses: codecov/codecov-action@v4

  build-backend:
    needs: [lint, typecheck, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t seuhorario-backend:${{ github.sha }} ./backend

  build-frontend:
    needs: [lint, typecheck]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t seuhorario-frontend:${{ github.sha }} ./frontend
```

### Ambientes

| Ambiente | URL | Banco | Deploy |
|----------|-----|-------|--------|
| **Local** | `localhost:5173` / `localhost:8000` | Docker Compose (postgres) | `docker compose up` |
| **Staging** | `staging.seuhorario.dev` | Managed PG (Neon/Supabase/Render) | GitHub Actions → Render/Fly.io |
| **Produção** | `app.seuhorario.com` | Managed PG + Backups | Manual/Tag release → Pipeline |

> **MVP:** Apenas Local + Staging. Produção decidida após validação.

### Secrets Management

- **Local:** `.env` files (não commitados), `docker-compose.override.yml` (não commitado).
- **CI/CD:** GitHub Actions Secrets (`SECRET_KEY`, `POSTGRES_PASSWORD`, `DATABASE_URL_STAGING`, etc.).
- **Produção:** Gerenciador de secrets do provedor (Render/Fly.io/Vercel) ou 1Password/Infisical.

### Observabilidade (Mínima no MVP)

| Ferramenta | Uso | Custo |
|------------|-----|-------|
| **Sentry** (gratuito 5k events/mês) | Error tracking backend + frontend | $0 |
| **Structured Logs** (stdout JSON) | `structlog` no backend, `pino` no frontend (futuro) | $0 |
| **Health Checks** | `/health` endpoint (DB connectivity, migrations applied) | $0 |

## Consequências

### Positivas
- **Dev/Prod parity**: Mesmo Dockerfile, mesmas variáveis, mesmo runtime.
- **Onboarding trivial**: `git clone && docker compose up` — funciona em qualquer máquina.
- **CI rápido**: Jobs paralelos, cache de layers Docker, cache `npm ci` / `pip cache`.
- **Deploy automático staging**: Feedback rápido, catch regressões cedo.
- **Custo $0**: GitHub Actions grátis (privado), Render/Fly.io free tier, Neon/Supabase free tier.

### Negativas/Riscos
- **Docker no Windows/WSL2**: Requer WSL2 backend + Docker Desktop ou Docker Engine no WSL. Documentar pré-requisitos.
- **Hot reload em container**: Volumes bind-mount podem ser lentos no Windows; mitigado com `docker-compose.override.yml` opcional.
- **GitHub Actions minutes**: Repo privado = 2000 min/mês grátis; suficiente para MVP.
- **Staging gratuito limitações**: Cold starts, sem SLA, recursos limitados. Aceitável para validação.

## Alternativas Consideradas

| Alternativa | Por que não |
|-------------|-------------|
| **Vagrant / VMs** | Pesado, lento, não é padrão de mercado |
| **Podman** | Compatível, mas Docker é padrão CI/CD; manter Dockerfile |
| **Kubernetes (k3s/kind)** | Overkill para MVP; complexidade operacional alta |
| **Vercel/Netlify (frontend) + Railway/Render (backend)** | Funciona, mas fragmenta deploy; Docker unifica |
| **GitLab CI / CircleCI** | GitHub Actions nativo do repositório, gratuito generoso |

## Referências

- [Docker Multi-stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Compose Spec](https://docs.docker.com/compose/compose-file/)
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Render Free Tier](https://render.com/free)
- [Neon Serverless Postgres](https://neon.tech/)