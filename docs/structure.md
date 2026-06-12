# Repository Structure

## Top-Level Layout

```
/
├── .github/                  # CI/CD workflows and GitHub configuration
├── integration-tests/        # Full-stack integration tests
├── packages/                 # All publishable packages and applications
├── scripts/                  # Utility scripts (dependency analysis, Discord notifications)
└── www/                      # Documentation website
```

## packages/

### packages/core/

Core framework packages shared by all modules and the main server.

| Directory | Package Name | Responsibility |
|---|---|---|
| `framework/` | `@medusajs/framework` | Express HTTP server, DI container, MikroORM integration, middleware pipeline, body parsing, authentication middleware, route loading |
| `types/` | `@medusajs/types` | Shared TypeScript interfaces, DTOs, remote-query entry-point types |
| `utils/` | `@medusajs/utils` | `MedusaService` factory, decorators (`@InjectManager`, `@InjectTransactionManager`, `@MedusaContext`, `@EmitEvents`), DML entity helpers, error utilities (`MedusaError`) |
| `workflows-sdk/` | `@medusajs/workflows-sdk` | `createStep`, `createWorkflow`, `StepResponse`, `WorkflowResponse`, `transform`, `parallelize`, `when` primitives |
| `core-flows/` | `@medusajs/core-flows` | Predefined workflow and step implementations for all commerce domains |
| `modules-sdk/` | `@medusajs/modules-sdk` | Module loader, `RemoteQuery`, joiner configuration utilities |
| `orchestration/` | (orchestration primitives) | Internal workflow orchestration engine primitives consumed by workflows-sdk |
| `js-sdk/` | `@medusajs/js-sdk` | Client-side typed API SDK; exposes `admin.*`, `store.*`, and `auth.*` namespaces |

### packages/medusa/

The main server package (`@medusajs/medusa`, version `2.15.5`). Contains:

- `src/api/` — all HTTP route handlers, organized as:
  - `admin/` — Admin API routes (authentication required)
  - `store/` — Storefront API routes
  - `auth/` — Authentication routes
  - `hooks/` — Webhook routes
  - `middlewares.ts` — Top-level middleware registration
- `src/utils/` — Server utility functions

Route directories under `src/api/admin/` and `src/api/store/` follow a file-system routing convention where each subdirectory corresponds to a URL segment.

### packages/modules/

30+ independently loadable commerce modules. Each module follows a consistent internal structure:

```
<module>/
├── src/
│   ├── index.ts          # Module registration via Module()
│   ├── joiner-config.ts  # RemoteQuery joiner configuration
│   ├── models/           # DML entity definitions
│   ├── repositories/     # Data access layer
│   ├── services/         # Module service implementation
│   ├── migrations/       # MikroORM database migrations
│   ├── schema/           # GraphQL schema (for index module)
│   ├── types/            # Module-local type definitions
│   └── utils/            # Module-local utilities
```

Observed modules:

`analytics`, `api-key`, `auth`, `cache-inmemory`, `cache-redis`, `caching`, `cart`, `currency`, `customer`, `event-bus-local`, `event-bus-redis`, `file`, `fulfillment`, `index`, `inventory`, `link-modules`, `locking`, `notification`, `order`, `payment`, `pricing`, `product`, `promotion`, `rbac`, `region`, `sales-channel`, `settings`, `stock-location`, `store`, `tax`, `translation`, `user`, `workflow-engine-inmemory`, `workflow-engine-redis`

Infrastructure modules have alternate implementations selectable at runtime:
- Event bus: `event-bus-local` / `event-bus-redis`
- Workflow engine: `workflow-engine-inmemory` / `workflow-engine-redis`
- Caching: `cache-inmemory` / `cache-redis`

### packages/admin/

| Directory | Package Name | Responsibility |
|---|---|---|
| `dashboard/` | `@medusajs/dashboard` | React SPA admin UI; entry point `src/main.tsx`, router built in `DashboardApp` class using `react-router-dom` |
| `admin-sdk/` | `@medusajs/admin-sdk` | SDK types and utilities for dashboard plugin/extension authoring |
| `admin-shared/` | `@medusajs/admin-shared` | Shared types and constants between dashboard and vite plugin |
| `admin-vite-plugin/` | `@medusajs/admin-vite-plugin` | Vite plugin for build-time virtual module generation (`virtual:medusa/*`) |
| `admin-bundler/` | `@medusajs/admin-bundler` | Bundler integration utilities |

The dashboard loads extension points through Vite virtual modules: `virtual:medusa/routes`, `virtual:medusa/widgets`, `virtual:medusa/displays`, `virtual:medusa/forms`, `virtual:medusa/menu-items`, `virtual:medusa/i18n`.

### packages/design-system/

The `ui/` sub-package (`@medusajs/ui`) contains the shared React component library. Uses `clsx` + `tailwind-merge` via a `clx()` utility for class composition.

### packages/cli/

CLI tooling packages.

### packages/medusa-test-utils/

`@medusajs/test-utils` — Testing utilities including:
- `ModuleTestRunner` — wraps a module in a test database and DI container
- `MedusaTestRunner` — full-stack test runner
- `TestDatabase` / `MikroOrmWrapper` — database lifecycle helpers
- `MockEventBusService` — event bus mock
- Jest and database utilities exported as namespaces

### packages/medusa-telemetry/

Telemetry reporting package.

### packages/eslint-plugin/

Custom ESLint rules for enforcing Medusa-specific patterns. Observed rules include:
- `no-async-workflow-constructor`
- `no-conditional-expressions-in-workflow`
- `no-console-log-in-workflow`
- `no-loops-in-workflow`
- `no-new-date-in-workflow`
- `no-non-serializable-step-return`
- `no-spread-in-workflow`
- `no-throw-in-transform`
- `medusa-context-on-context-param`
- `module-name-snake-case`
- `link-create-keys-modules-enum`

### packages/plugins/

Extension packages including `draft-order` and `loyalty` plugins.

## integration-tests/

Organized into three suites:

| Directory | Purpose |
|---|---|
| `integration-tests/http/` | Full HTTP integration tests against a running Medusa server |
| `integration-tests/modules/` | Module-level integration tests with real database |
| `integration-tests/api/` | API-level integration tests |

Each suite has its own `jest.config.js`, `medusa-config.ts`, and database setup.

## www/

Documentation website. Contains `apps/`, `packages/`, and `utils/` sub-directories. Uses Vitest for tests in this workspace. Not part of the production backend or dashboard build.

## Architectural Boundaries

- **Framework layer** (`packages/core/framework`, `packages/core/utils`) provides infrastructure — Express, DI container, decorators, ORM.
- **Module layer** (`packages/modules/*`) provides domain logic. Modules are isolated and communicate through `RemoteQuery` (via `packages/core/modules-sdk`).
- **Flow layer** (`packages/core/core-flows`) provides composable workflows that orchestrate across modules.
- **API layer** (`packages/medusa/src/api`) is the HTTP surface. Route handlers invoke workflows from `core-flows` and return typed responses.
- **Dashboard** (`packages/admin/dashboard`) is a frontend SPA that consumes the admin API through `@medusajs/js-sdk`.
