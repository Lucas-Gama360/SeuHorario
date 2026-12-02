# ADR 002 – Stack Tecnológica Backend

## Status

Definido

## Contexto

O projeto precisa de uma stack backend moderna, performática, com boa tipagem e ecossistema maduro para construir uma API REST assíncrona multi-tenant. O desenvolvedor é estudante de TI retornando à prática, então a curva de aprendizado deve ser equilibrada com qualidade profissional.

## Decisão

| Componente | Tecnologia | Versão Mínima | Justificativa |
|------------|------------|---------------|---------------|
| Linguagem | Python | 3.11+ | Tipagem nativa, performance, suporte async/await maduro |
| Framework Web | FastAPI | 0.115+ | Assíncrono nativo, validação automática Pydantic, OpenAPI automático, DI integrado |
| ORM | SQLAlchemy | 2.0+ | Async support completo, type-safe queries (select()), migrações Alembic |
| Validação/Serialização | Pydantic | v2+ | Performance (Rust), integração nativa FastAPI, validação declarativa |
| Driver DB | asyncpg | - | Driver PostgreSQL assíncrono de alta performance |
| Senhas | bcrypt (passlib) | - | Hash seguro, padrão da indústria |
| Tokens | PyJWT | - | JWT encoding/decoding simples e auditado |
| Settings | Pydantic Settings | - | Validação de config via type hints, .env support |

## Consequências

### Positivas
- Stack 100% assíncrona end-to-end (request → DB)
- Tipagem estática forte em todo o backend (Python 3.11 + Pydantic v2 + SQLAlchemy 2.0)
- Documentação OpenAPI/Swagger automática e sempre sincronizada
- Ecossistema maduro: vasto material de estudo, comunidade ativa
- Migrações versionadas com Alembic (padrão SQLAlchemy)
- Fácil testabilidade com pytest + httpx (async client)

### Negativas/Riscos
- Curva de aprendizado: async/await, SQLAlchemy 2.0 patterns, Pydantic v2
- FastAPI menos opinionado que Django — exige mais decisões de arquitetura
- Debugging assíncrono pode ser menos intuitivo inicialmente

### Mitigação
- ADR 003 define Clean Architecture simplificada para guiar estrutura
- ADR 004 detalha modelos, RLS e migrações
- ADR 008 define ferramentas de qualidade (Ruff, mypy, pytest) para catch early

## Alternativas Consideradas

| Alternativa | Por que não |
|-------------|-------------|
| Django + DRF | Síncrono por padrão, ORM acoplado, mais "mágica", menos controle |
| Flask + SQLAlchemy | Mais boilerplate, sem validação automática, sem OpenAPI nativo |
| NestJS (Node/TS) | Fora do escopo de aprendizado Python/backend |
| Go (Gin/Fiber) | Curva mais íngreme, ecossistema ORM menos maduro |

## Referências

- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [SQLAlchemy 2.0 Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/)
- [Pydantic v2 Migration](https://docs.pydantic.dev/latest/migration/)