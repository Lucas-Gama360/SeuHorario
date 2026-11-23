# ADR 006 – Stack Frontend

## Status

Definido

## Contexto

O frontend deve ser:
- **Completo e funcional**: Dashboard admin + Página pública de agendamento + Fluxo de cliente autenticado.
- **Integrado ao backend**: Consumo de API REST, autenticação JWT, estado sincronizado.
- **Boa identidade visual**: Design system consistente, responsivo, acessível.
- **Simples de manter**: Poucas dependências, estrutura clara, curva de aprendizado baixa.
- **Foco no aprendizado backend**: Frontend não deve consumir tempo excessivo em configuração.

## Decisão

| Componente | Tecnologia | Versão | Justificativa |
|------------|------------|--------|---------------|
| **Framework** | React | 18+ | Ecossistema maduro, hooks, concorrência, vasto material de estudo |
| **Build Tool** | Vite | 5+ | HMR instantâneo, configuração mínima, TypeScript nativo |
| **Linguagem** | TypeScript | 5+ | Tipagem estática, autocompletion, contratos API compartilhados |
| **Estilização** | Tailwind CSS | 3.4+ | Utility-first, design system consistente, bundle pequeno, responsivo nativo |
| **Componentes UI** | shadcn/ui (Radix + Tailwind) | Latest | Componentes acessíveis, copiados para o projeto (sem dependência runtime), customizáveis |
| **HTTP Client** | Axios | 1.7+ | Interceptors (auth, erro), request/response transform, amplamente usado |
| **Server State** | TanStack Query (React Query) | 5+ | Cache, dedup, retry, invalidação, mutations otimistas — substitui Redux para server state |
| **Formulários** | React Hook Form + Zod | 7+ / 3+ | Validação performática, schema compartilhável com backend (Pydantic ↔ Zod) |
| **Roteamento** | React Router | 6+ | Padrão da indústria, nested routes, loaders/actions |
| **Ícones** | Lucide React | Latest | Leve, consistente, tree-shakable |
| **Datas** | date-fns | 3+ | Modular, imutável, timezone-aware |
| **Notificações** | Sonner (toast) | Latest | Simples, acessível, bonito |

### O que NÃO será usado (simplificação deliberada)

| Biblioteca | Motivo |
|------------|--------|
| Redux / Zustand / Jotai | TanStack Query cobre server state; client state mínimo (auth, UI) usa Context + useState |
| Next.js / Remix | SSR desnecessário para dashboard SPA + página pública; Vite + React Router é mais simples |
| Material UI / Chakra / Ant Design | Pesados, opiniões fortes, customização trabalhosa; shadcn/ui = controle total |
| Styled Components / Emotion | CSS-in-JS desnecessário com Tailwind |
| Storybook | Overhead para MVP; documentação visual via componente playground simples se necessário |
| Cypress / Playwright (E2E) | Adiar para pós-MVP; testes unit/integration + manual QA primeiro |

### Estrutura de Pastas (frontend/src)

```
src/
├── pages/                    # Páginas roteadas (route-level components)
│   ├── public/               # Acesso sem autenticação
│   │   ├── LandingPage.tsx   # /:slug — landing page pública do tenant (serviços, profissionais públicos)
│   │   ├── AgendamentoPublico.tsx   # /tenants/:slug/agendar/novo — fluxo de agendamento (requer login)
│   │   └── Auth/
│   │       ├── Login.tsx     # /auth/login?tenant_slug=...&redirect=...
│   │       └── Cadastro.tsx  # /auth/register?tenant_slug=...&redirect=...
│   ├── client/               # Cliente autenticado (role CLIENT)
│   │   ├── MeusAgendamentos.tsx        # /tenants/:slug/agendamentos/meus
│   │   ├── DetalheAgendamento.tsx      # /tenants/:slug/agendamentos/:id
│   │   └── PerfilGlobal.tsx            # /perfil (fora de tenant)
│   ├── professional/         # Profissional autenticado (role PROFESSIONAL)
│   │   ├── MinhaAgenda.tsx             # /tenants/:slug/profissionais/minha-agenda
│   │   └── MinhaDisponibilidade.tsx    # /tenants/:slug/profissionais/minha-disponibilidade
│   ├── admin/                # Admin/Owner (roles ADMIN, OWNER)
│   │   ├── DashboardHome.tsx           # /tenants/:slug/dashboard
│   │   ├── Agendamentos.tsx            # /tenants/:slug/agendamentos (todos)
│   │   ├── Servicos.tsx
│   │   ├── Profissionais.tsx
│   │   ├── Disponibilidade.tsx
│   │   ├── Usuarios.tsx                # FORA DO MVP
│   │   └── Configuracoes.tsx
│   └── NotFound.tsx
├── components/               # Componentes reutilizáveis (UI + compostos)
│   ├── ui/                   # shadcn/ui components (Button, Input, Dialog, Table, Calendar, etc.)
│   ├── layout/               # Sidebar, Header, Footer, PageContainer, TenantHeader
│   ├── forms/                # FormField, SelectServico, ProfissionalPicker, DateTimePicker...
│   └── charts/               # (futuro) gráficos simples
├── services/                 # Camada de API (Axios + TanStack Query)
│   ├── api.ts                # Instância Axios configurada (baseURL, interceptors)
│   ├── auth.ts               # login, register, refresh, logout, me, updateProfile
│   ├── agendamentos.ts       # hooks: useAgendamentos, useCriarAgendamento, useCancelar...
│   ├── servicos.ts
│   ├── profissionais.ts
│   ├── tenants.ts            # getPublicBySlug, getServicosPublicos, getProfissionaisPublicos
│   └── disponibilidade.ts
├── hooks/                    # Custom hooks (lógica de apresentação)
│   ├── useAuth.ts            # Contexto de autenticação (user global, tokens)
│   ├── useTenant.ts          # Contexto do tenant atual (slug, tenantId, role)
│   ├── useCsrfToken.ts       # Lê csrf_token do cookie, injeta no header
│   ├── useDebounce.ts
│   └── useLocalStorage.ts
├── contexts/                 # React Context providers
│   ├── AuthProvider.tsx      # User global, access_token (memória), login/logout/refresh
│   ├── TenantProvider.tsx    # Resolve slug da URL → tenant_id + role via API
│   └── CsrfProvider.tsx      # Inicializa CSRF token no mount
├── types/                    # TypeScript interfaces (espelham Pydantic schemas)
│   ├── api.ts                # Request/Response types
│   ├── domain.ts             # Entidades: User, Tenant, Servico, Agendamento, Role...
│   └── enums.ts              # Role, AgendamentoStatus, etc.
├── utils/                    # Helpers puros
│   ├── formatters.ts         # formatCurrency, formatDateTime, slugify
│   ├── validators.ts         # Zod schemas (compartilhados com forms)
│   ├── constants.ts          # enums, config
│   └── csrf.ts               # getCsrfTokenFromCookie, setCsrfCookie
├── routes/                   # Configuração de rotas (React Router v6)
│   ├── publicRoutes.tsx      # Login, cadastro, landing page, agendamento público
│   ├── clientRoutes.tsx      # Rotas CLIENT (requer auth + role CLIENT)
│   ├── professionalRoutes.tsx # Rotas PROFESSIONAL (requer auth + role PROFESSIONAL)
│   ├── adminRoutes.tsx       # Rotas ADMIN/OWNER (requer auth + role ADMIN/OWNER)
│   ├── globalRoutes.tsx      # Rotas globais (perfil, fora de tenant)
│   └── index.tsx             # Router principal com layout aninhado
├── App.tsx                   # Providers (Auth, Tenant, CSRF, QueryClient) + Router
├── main.tsx                  # Entry point
└── index.css                 # Tailwind directives + globals
```

### Fluxo de Autenticação e Autorização no Frontend

```
1. Usuário acessa /tenants/barbearia-joao/agendar/novo
   → TenantProvider lê slug "barbearia-joao" da URL
   → Chama GET /api/v1/tenants/by-slug/barbearia-joao (público)
   → Se não autenticado → redirect para /auth/login?tenant_slug=barbearia-joao&redirect=...
   
2. Página Login (/auth/login)
   → useSearchParams lê tenant_slug + redirect
   → Form submit → POST /api/v1/auth/login?tenant_slug=...&redirect=...
   → Backend retorna {access_token, redirect}
   → AuthProvider salva access_token em memória (state)
   → CsrfProvider lê csrf_token do cookie (setado pelo backend)
   → Redirect para URL válida (validada: caminho interno permitido)

3. Requests autenticados (Axios Interceptor)
   → Request: injeta Authorization: Bearer <access_token> (do AuthContext)
   → Se método mutante (POST/PATCH/DELETE) + cookie refresh_token presente:
        injeta X-CSRF-Token: <csrf_token do cookie>
   → Response 401: chama POST /api/v1/auth/refresh (com cookie + X-CSRF-Token)
        → Se sucesso: atualiza access_token no AuthContext, repete request original
        → Se falha: logout, redirect login

4. Logout
   → POST /api/v1/auth/logout (X-CSRF-Token)
   → Limpa AuthContext, cookies, redirect home
```

### Integração Backend ↔ Frontend

1. **Contratos compartilhados**: Pydantic schemas (backend) → exportar OpenAPI JSON → gerar tipos TypeScript via `openapi-typescript` ou `orval` (futuro). MVP: tipos manuais espelhados.
2. **Axios Interceptors** (`services/api.ts`):
   - Request: injeta `Authorization: Bearer <token>` do AuthContext.
   - Request mutante: injeta `X-CSRF-Token` lido do cookie `csrf_token` (via `useCsrfToken`).
   - Response 401: tenta `/auth/refresh` uma vez (com cookie + CSRF), repete request original.
3. **TanStack Query**: `queryKey` padronizado (`['agendamentos', tenantId, filters]`), `staleTime: 30s`, `cacheTime: 5min`. Invalidação por `queryClient.invalidateQueries({ queryKey: ['agendamentos', tenantId] })`.
4. **Formulários**: React Hook Form + Zod schema (validação client-side idêntica à server-side).

### Identity Visual (Design Tokens)

- **Cores**: Definidas em `tailwind.config.js` (primary, secondary, success, warning, danger, neutral).
- **Tipografia**: Inter (sans) — variável CSS `--font-sans`.
- **Espaçamento**: Escala Tailwind padrão (4px base).
- **Border Radius**: `rounded-lg` (8px) padrão, `rounded-full` para badges/avators.
- **Sombras**: `shadow-sm`/`shadow`/`shadow-lg` — consistentes.
- **Modo Escuro**: `class` strategy no Tailwind — preparar estrutura, implementar toggle futuro.

### Página Pública vs. Área Autenticada

| Área | Autenticação | Tenant Context | Exemplos |
|------|--------------|----------------|----------|
| **Landing Page** (`/:slug`) | Não | Slug da URL → tenant público (RLS policy `tenants_public_read`) | Serviços ativos, profissionais `publico=true`, horários |
| **Agendamento Público** (`/tenants/:slug/agendar/novo`) | **Sim** (redirect login) | Slug validado no backend + membership CLIENT | Seleção serviço/profissional/horário → confirmação |
| **Cliente Autenticado** (`/tenants/:slug/agendamentos/meus`) | Sim (CLIENT) | Slug + membership validada | Lista próprios, cancelar |
| **Profissional** (`/tenants/:slug/profissionais/minha-agenda`) | Sim (PROFESSIONAL) | Slug + membership validada | Própria agenda, confirmar, disponibilidade |
| **Admin/Owner** (`/tenants/:slug/dashboard`) | Sim (ADMIN/OWNER) | Slug + membership validada | CRUD completo, relatórios |
| **Perfil Global** (`/perfil`) | Sim (qualquer) | **Sem tenant** | Edita nome, telefone, avatar |

> **Nota:** `redirect` na URL de login é **caminho interno válido** (validado no backend), não URL externa. `tenant_slug` é parâmetro separado.

## Consequências

### Positivas

- **Poucas dependências core** (~15 runtime deps) — bundle leve, menos vulnerabilidades.
- **TypeScript end-to-end** — contratos API tipados, refactoring seguro.
- **TanStack Query** — elimina boilerplate de loading/error/cache/manual fetch.
- **shadcn/ui** — componentes acessíveis (Radix), copiados para `components/ui/` — **zero dependência runtime**, total controle.
- **Vite** — dev server rápido, build otimizado, TypeScript sem config extra.
- **Curva de aprendizado focada** — React + TypeScript + Tailwind = skills transferíveis.
- **Rotas por role** — separação clara de responsabilidades, fácil manutenção.
- **Tenant na URL** — shareable links, SEO-friendly para landing pages, contexto explícito.
- **CSRF double-submit** — frontend lê cookie, injeta header; backend valida.

### Negativas/Riscos

- **Tailwind**: classes verbosas no JSX; mitigado com `@apply` em componentes repetidos.
- **shadcn/ui manual**: copiar componentes = manutenção própria; mitigado: só copiar o que usar.
- **TypeScript strict**: erros de tipo iniciais; mitigado: `strict: true` desde o início.
- **TanStack Query learning curve**: hooks `useQuery`/`useMutation` + invalidação; mitigado: padrões documentados no projeto.
- **Multi-context providers** (Auth, Tenant, CSRF) — complexidade inicial; mitigado: composição clara em `App.tsx`.

## Alternativas Consideradas

| Alternativa | Por que não |
|-------------|-------------|
| **Next.js (App Router)** | SSR/RSC desnecessário para dashboard autenticado; complexidade de server/client components |
| **Remix** | Ótimo, mas curva + ecossistema menor; Vite + React Router atende MVP |
| **Vue 3 + Nuxt** | Fora do escopo de aprendizado (React pedido) |
| **SvelteKit** | Ecossistema menor, menos material de estudo |
| **Plain CSS / CSS Modules** | Design system inconsistente, mais trabalho manual |
| **Material UI (MUI)** | Bundle grande, theming complexo, "look MUI" difícil de escapar |
| **Tenant em subdomínio** | Complexidade DNS/SSL, cookies cross-subdomain; path-based é mais simples para MVP |

## Referências

- [React 18 Docs](https://react.dev/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS](https://tailwindcss.com/docs/installation)
- [shadcn/ui](https://ui.shadcn.com/)
- [TanStack Query](https://tanstack.com/query/latest)
- [React Hook Form + Zod](https://react-hook-form.com/get-started#Zodschema)
- [Axios Interceptors](https://axios-http.com/docs/interceptors)
- [Double-Submit Cookie Pattern](https://owasp.org/www-community/attacks/csrf#double-submit-cookie)
