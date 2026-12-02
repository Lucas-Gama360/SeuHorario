# ADR 009 – Configuração e Secrets

## Status

Definido

## Contexto

A aplicação precisa de configuração que varia entre ambientes (local, staging, produção) e secrets sensíveis (chaves JWT, senhas DB, chaves API). A gestão deve ser:
- **Segura**: Secrets nunca em código, nem em logs, nem em imagens Docker.
- **Tipada**: Validação em startup, autocomplete no IDE.
- **Simples**: Uma fonte de verdade, fácil de sobrescrever por ambiente.
- **12-factor compliant**: Config via environment variables.

## Decisão

### Backend: Pydantic Settings (pydantic-settings)

**Arquivo:** `backend/src/infrastructure/config.py`

```python
from pydantic_settings import BaseSettings, SettingsConfigDict
from pydantic import PostgresDsn, SecretStr
from typing import Literal

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore",
    )

    # App
    APP_NAME: str = "SeuHorario"
    ENVIRONMENT: Literal["development", "staging", "production"] = "development"
    DEBUG: bool = True
    API_PREFIX: str = "/api/v1"

    # Security
    SECRET_KEY: SecretStr  # obrigatório, sem default
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 15
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    # Database
    DATABASE_URL: PostgresDsn  # obrigatório, valida formato
    DB_POOL_SIZE: int = 10
    DB_MAX_OVERFLOW: int = 20
    DB_POOL_TIMEOUT: int = 30

    # CORS
    CORS_ORIGINS: list[str] = ["http://localhost:5173", "http://127.0.0.1:5173"]

    # External APIs (futuro)
    # STRIPE_SECRET_KEY: SecretStr | None = None
    # ASAAS_API_KEY: SecretStr | None = None
    # CLOUDFLARE_R2_ACCESS_KEY: SecretStr | None = None
    # CLOUDFLARE_R2_SECRET_KEY: SecretStr | None = None
    # CLOUDFLARE_R2_BUCKET: str | None = None
    # CLOUDFLARE_R2_ENDPOINT: str | None = None

    # Observability
    SENTRY_DSN: str | None = None

    @property
    def is_development(self) -> bool:
        return self.ENVIRONMENT == "development"

    @property
    def is_production(self) -> bool:
        return self.ENVIRONMENT == "production"

# Instância global (singleton)
settings = Settings()
```

**Uso na aplicação:**

```python
# src/main.py
from src.infrastructure.config import settings
from src.infrastructure.database import create_engine, create_session_maker

engine = create_engine(settings.DATABASE_URL, pool_size=settings.DB_POOL_SIZE, ...)
session_maker = create_session_maker(engine)

app = FastAPI(title=settings.APP_NAME, debug=settings.DEBUG)
```

### Frontend: Vite + import.meta.env

**Arquivos:**
- `.env` (comum, commitado) — valores não-sensíveis.
- `.env.local` (local, **não commitado**) — overrides do desenvolvedor.
- `.env.staging` / `.env.production` (CI/CD) — injetados no build.

**`.env` (exemplo commitado):**
```env
VITE_API_URL=http://localhost:8000
VITE_APP_NAME=SeuHorario
```

**`.env.local` (exemplo, não commitado):**
```env
VITE_API_URL=http://192.168.1.50:8000  # IP da máquina no LAN para testar mobile
```

**Acesso no código:**
```typescript
// src/utils/config.ts
export const config = {
  apiUrl: import.meta.env.VITE_API_URL,
  appName: import.meta.env.VITE_APP_NAME,
} as const
```

> **Nota:** Apenas variáveis prefixadas com `VITE_` são expostas ao cliente. Secrets **nunca** no frontend.

### Secrets por Ambiente

| Ambiente | Onde ficam | Como injetar |
|----------|------------|--------------|
| **Local (dev)** | `backend/.env`, `frontend/.env.local` | Arquivos locais (gitignored), `docker-compose.override.yml` |
| **CI (GitHub Actions)** | GitHub Actions Secrets | `env:` no job, ou `actions/checkout` + `dotenv` action |
| **Staging** | Provedor (Render/Fly.io/Neon) + GitHub Secrets | Build args / Runtime env vars do provedor |
| **Produção** | Gerenciador dedicado (1Password/Infisical/Vault) + Provedor | Injeção no runtime, rotação automática |

**GitHub Actions Secrets (exemplos):**
```
SECRET_KEY                    # 32+ bytes, base64 ou hex
POSTGRES_PASSWORD             # Senha do banco staging
DATABASE_URL_STAGING          # postgresql://user:pass@host:5432/db
SENTRY_DSN_STAGING            # DSN do Sentry staging
```

### Geração de Secrets

```bash
# SECRET_KEY (32 bytes = 256 bits)
python -c "import secrets; print(secrets.token_urlsafe(32))"

# Ou via OpenSSL
openssl rand -base64 32
```

### Validação em Startup

Backend falha rápido se config inválida:

```python
# src/main.py
from src.infrastructure.config import settings

# Pydantic valida ao instanciar `settings`
# Se SECRET_KEY não definido → ValidationError na importação
# Se DATABASE_URL inválido → ValidationError

# Log sanitizado (sem secrets)
import structlog
logger = structlog.get_logger()
logger.info("starting_app", environment=settings.ENVIRONMENT, debug=settings.DEBUG)
```

### Docker: Build-time vs Runtime

| Tipo | Exemplo | Como passar |
|------|---------|-------------|
| **Build-time** (não sensível) | `VITE_API_URL` no frontend | `ARG VITE_API_URL` no Dockerfile, `--build-arg` no compose |
| **Runtime** (sensível) | `SECRET_KEY`, `DATABASE_URL` | `ENV` no Dockerfile + `environment:` no compose / provedor |

**Backend Dockerfile (runtime secrets):**
```dockerfile
# Não use ARG/ENV para secrets no build!
# Secrets injetados via `environment:` no docker-compose ou provedor
ENV PYTHONUNBUFFERED=1
# ...
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Frontend Dockerfile (build-time public config):**
```dockerfile
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
# Build usa a variável
RUN npm run build
```

### .gitignore (essenciais)

```gitignore
# Backend
backend/.env
backend/.env.*
backend/*.db
backend/__pycache__/
backend/.pytest_cache/
backend/.mypy_cache/
backend/.ruff_cache/
backend/uv.lock  # se usar uv, commit ou não? Recomendo commit para reprodutibilidade

# Frontend
frontend/.env.local
frontend/.env.*.local
frontend/node_modules/
frontend/dist/
frontend/build/
frontend/.vite/

# Docker
docker-compose.override.yml

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

## Consequências

### Positivas
- **Validação automática**: Pydantic falha no import se config inválida (fail fast).
- **Type safety**: `settings.DATABASE_URL` é `PostgresDsn`, não `str` — autocomplete + erro em tempo de compilação.
- **Separação clara**: Secrets sensíveis vs config pública; frontend nunca vê secrets backend.
- **12-factor**: Tudo via env vars, nenhuma config hardcoded.
- **Troca de ambiente trivial**: Mudar `ENVIRONMENT` + secrets → comportamento diferente.

### Negativas/Riscos
- **Pydantic Settings v2**: Sintaxe mudou (`model_config` vs `class Config`); documentar no onboarding.
- **Secrets no Docker build**: Risco de vazamento se usar `ARG`/`ENV` errado; mitigado: code review + `docker history` check.
- **Frontend build-time**: `VITE_API_URL` embutido no bundle; staging/prod precisam builds separados. Correto para SPA.

## Alternativas Consideradas

| Alternativa | Por que não |
|-------------|-------------|
| **python-dotenv + os.getenv** | Sem validação, sem tipagem, erro silencioso se variável faltar |
| **Dynaconf** | Mais features, mas complexidade extra; Pydantic Settings é nativo do ecossistema |
| **Arquivos YAML/JSON por ambiente** | Não segue 12-factor, difícil de injetar em container, secrets em arquivo |
| **HashiCorp Vault / AWS Secrets Manager** | Overkill para MVP; adicionar quando múltiplos serviços/ambientes |
| **dotenv-cli / cross-env** | Frontend: Vite já faz nativamente |

## Referências

- [Pydantic Settings Docs](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- [12-Factor App - Config](https://12factor.net/config)
- [Vite Environment Variables](https://vitejs.dev/guide/env-and-mode.html)
- [Docker Secrets Best Practices](https://docs.docker.com/build/building/secrets/)