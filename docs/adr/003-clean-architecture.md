# ADR 003 – Arquitetura Backend (Clean Architecture Simplificada)

## Status

Definido

## Contexto

O backend precisa separar claramente: regras de negócio (domain/application), detalhes técnicos (infraestrutura) e interface (presentation). Isso facilita testes, manutenção e aprendizado de princípios arquiteturais. A complexidade deve ser proporcional ao MVP — sem over-engineering.

## Decisão

Adotar **Clean Architecture com 4 camadas**, dependências apontando para dentro:

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                            │
│  FastAPI Routes + Pydantic Schemas + Dependencies               │
│  • HTTP concerns: status codes, serialization, validation       │
│  • Thin: delega para Use Cases                                  │
└────────────────────────────┬────────────────────────────────────┘
                             │ depends on (interfaces)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                             │
│  Use Cases (Casos de Uso) + DTOs + Repository Interfaces        │
│  • Orquestração de regras de negócio                            │
│  • Sem dependência de frameworks (puro Python)                  │
│  • Testável com mocks simples                                   │
└────────────────────────────┬────────────────────────────────────┘
                             │ depends on (interfaces)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DOMAIN LAYER                                │
│  Entities + Value Objects + Domain Exceptions + Domain Events   │
│  • Regras de negócio puras, invariantes                         │
│  • Zero dependências externas                                   │
│  • Coração do sistema                                           │
└────────────────────────────┬────────────────────────────────────┘
                             │ implements (interfaces)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   INFRASTRUCTURE LAYER                           │
│  Repository Implementations + Database + Auth + External APIs   │
│  • SQLAlchemy models, repositórios concretos                    │
│  • JWT encoding, bcrypt, email sender (mock no MVP)             │
│  • Configuração, migrações                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Regras Práticas

1. **Domain** não importa nada de fora. Apenas `typing`, `dataclasses`, `datetime`, `uuid`, `enum`.
2. **Application** importa apenas `Domain` e define `Protocol`s (interfaces) para repositórios/serviços externos.
3. **Infrastructure** implementa as interfaces de `Application` usando SQLAlchemy, PyJWT, etc.
4. **Presentation** (FastAPI) importa `Application` (Use Cases) e `Domain` (exceptions), usa `Depends` para injetar implementações concretas da `Infrastructure`.

### Injeção de Dependência (FastAPI)

```python
# infrastructure/database.py
async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_maker() as session:
        yield session

# infrastructure/repositories.py
def get_agendamento_repo(session: AsyncSession = Depends(get_session)) -> AgendamentoRepository:
    return SQLAlchemyAgendamentoRepository(session)

# presentation/routes/agendamentos.py
@router.post("/", response_model=AgendamentoRead)
async def criar_agendamento(
    data: AgendamentoCreate,
    use_case: CriarAgendamentoUseCase = Depends(get_criar_agendamento_use_case),
    current_user: User = Depends(get_current_user),
):
    return await use_case.execute(data, current_user)
```

### Use Case Pattern

```python
# application/use_cases/agendamento/criar.py
class CriarAgendamentoUseCase:
    def __init__(
        self,
        repo: AgendamentoRepository,
        profissional_repo: ProfissionalRepository,
        servico_repo: ServicoRepository,
    ):
        self.repo = repo
        self.profissional_repo = profissional_repo
        self.servico_repo = servico_repo

    async def execute(self, data: AgendamentoCreateDTO, user: User) -> Agendamento:
        # 1. Validações de negócio (domain)
        # 2. Verifica disponibilidade (domain service ou repo)
        # 3. Cria entidade (domain)
        # 4. Persiste (repo interface)
        # 5. Retorna DTO
```

## Consequências

### Positivas
- Separação clara: negócio ≠ framework ≠ banco
- Use Cases testáveis sem DB real (mocks das interfaces)
- Fácil trocar implementação (ex: PostgreSQL → SQLite para testes)
- Aprendizado direto de princípios SOLID, DDD tático, Clean Arch
- Estrutura previsível: fácil localizar código

### Negativas/Riscos
- Mais arquivos/boilerplate inicial vs. "tudo no route"
- Curva para entender `Protocol` + `Depends` + DI
- Tentação de vazar SQLAlchemy models para Application/Domain

### Mitigação
- Templates/scripts para criar Use Cases (futuro)
- mypy + ruff configurados para flag imports errados entre camadas
- Code review focado em boundaries

## Alternativas Consideradas

| Alternativa | Por que não |
|-------------|-------------|
| **Layered (Controller-Service-Repository)** | Service vira "god class", regras de negócio misturadas com infra, difícil testar isolado |
| **FastAPI "flat" (tudo no route)** | Funciona para micro, mas não escala; regras de negócio duplicadas, acoplamento forte |
| **DDD completo (Aggregates, Domain Events, Sagas)** | Over-engineering para MVP; complexidade conceitual alta |

## Referências

- [Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [FastAPI Dependency Injection](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [Python Protocol (PEP 544)](https://docs.python.org/3/library/typing.html#typing.Protocol)