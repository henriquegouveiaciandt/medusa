# Codebase Structure

**Last updated:** 2026-06-11

## Architectural Pattern

Medusa follows a **modular monolith** pattern organized as a Yarn 3 workspace monorepo. The architecture has two distinct layers:

1. **Commerce modules** — 30+ self-contained, independently-loadable domain packages (product, order, cart, payment, fulfillment, etc.), each owning its own database entities, service, and joiner config. Modules communicate through a `RemoteQuery` / `RemoteJoiner` graph rather than direct imports, making cross-module coupling explicit and swappable.

2. **Framework layer** — a shared runtime (`@medusajs/framework`) that provides HTTP routing, IoC container (Awilix), middleware, authentication, configuration, feature flags, and the workflow/orchestration engine that coordinates multi-module operations.

The pattern is closer to a **hexagonal (ports-and-adapters)** design within each module: the module service is the application core; MikroORM repositories are the persistence adapter; provider modules (payment-stripe, file-s3, etc.) are external service adapters; and route handlers in `packages/medusa/src/api/` are the HTTP entrypoint adapters.

---

## Directory Layout

```
/
├── packages/
│   ├── medusa/                    # Main deployable server package (@medusajs/medusa)
│   │   └── src/
│   │       ├── api/               # HTTP route handlers (admin/* and store/*)
│   │       ├── loaders/           # Bootstrap: modules, jobs, subscribers, plugins
│   │       ├── commands/          # CLI commands (start, migrations, etc.)
│   │       ├── subscribers/       # Event subscribers (side-effects on domain events)
│   │       └── jobs/              # Scheduled job definitions
│   │
│   ├── core/
│   │   ├── framework/             # Runtime (@medusajs/framework)
│   │   │   └── src/
│   │   │       ├── http/          # Router, middleware, authenticate, error-handler
│   │   │       ├── config/        # ConfigModule loading and validation
│   │   │       ├── database/      # MikroORM connection setup
│   │   │       ├── jobs/          # Cron/scheduled job loader
│   │   │       ├── links/         # Link module definitions
│   │   │       ├── feature-flags/ # FlagRouter, feature flag loader
│   │   │       └── types/         # MedusaContainer interface
│   │   ├── types/                 # Shared TypeScript interfaces/DTOs (@medusajs/types)
│   │   ├── utils/                 # Shared utilities, DML helpers, MikroORM base (@medusajs/utils)
│   │   │   └── src/
│   │   │       ├── common/        # MedusaError, isString, isPresent, deep-copy, etc.
│   │   │       ├── dal/           # MikroOrmBaseRepository, MikroOrmBase
│   │   │       ├── dml/           # DML entity builder, MikroORMEntity factory, relations
│   │   │       └── modules-sdk/   # InjectManager, InjectTransactionManager, MedusaContext, MedusaService
│   │   ├── workflows-sdk/         # createWorkflow, createStep, StepResponse (@medusajs/workflows-sdk)
│   │   ├── core-flows/            # Pre-built workflow compositions per domain (@medusajs/core-flows)
│   │   │   └── src/
│   │   │       ├── cart/          # Cart workflows and steps
│   │   │       ├── order/         # Order workflows and steps
│   │   │       ├── product/       # Product workflows and steps
│   │   │       ├── promotion/     # Promotion workflows and steps
│   │   │       ├── fulfillment/   # Fulfillment workflows and steps
│   │   │       └── common/        # Shared steps (useQueryGraphStep, etc.)
│   │   ├── modules-sdk/           # Module loader, registry, RemoteQuery (@medusajs/modules-sdk)
│   │   ├── orchestration/         # Saga/distributed transaction engine (@medusajs/orchestration)
│   │   └── js-sdk/                # Browser/Node JS client SDK (@medusajs/js-sdk)
│   │
│   ├── modules/                   # 30+ commerce domain modules
│   │   ├── product/               # @medusajs/product
│   │   ├── order/                 # @medusajs/order
│   │   ├── cart/                  # @medusajs/cart
│   │   ├── payment/               # @medusajs/payment
│   │   ├── fulfillment/           # @medusajs/fulfillment
│   │   ├── inventory/             # @medusajs/inventory
│   │   ├── pricing/               # @medusajs/pricing
│   │   ├── promotion/             # @medusajs/promotion
│   │   ├── customer/              # @medusajs/customer
│   │   ├── auth/                  # @medusajs/auth
│   │   ├── api-key/               # @medusajs/api-key
│   │   ├── user/                  # @medusajs/user
│   │   ├── region/                # @medusajs/region
│   │   ├── currency/              # @medusajs/currency
│   │   ├── sales-channel/         # @medusajs/sales-channel
│   │   ├── stock-location/        # @medusajs/stock-location
│   │   ├── tax/                   # @medusajs/tax
│   │   ├── store/                 # @medusajs/store
│   │   ├── notification/          # @medusajs/notification
│   │   ├── file/                  # @medusajs/file
│   │   ├── index/                 # @medusajs/index (search index)
│   │   ├── link-modules/          # @medusajs/link-modules (cross-module joins)
│   │   ├── locking/               # @medusajs/locking (distributed locks)
│   │   ├── caching/               # @medusajs/caching
│   │   ├── cache-inmemory/        # @medusajs/cache-inmemory
│   │   ├── cache-redis/           # @medusajs/cache-redis
│   │   ├── event-bus-local/       # @medusajs/event-bus-local
│   │   ├── event-bus-redis/       # @medusajs/event-bus-redis (BullMQ)
│   │   ├── workflow-engine-inmemory/ # @medusajs/workflow-engine-inmemory
│   │   ├── workflow-engine-redis/ # @medusajs/workflow-engine-redis
│   │   ├── settings/              # @medusajs/settings
│   │   ├── rbac/                  # @medusajs/rbac
│   │   ├── analytics/             # @medusajs/analytics
│   │   └── providers/             # 15+ provider implementations
│   │       ├── auth-emailpass/    # @medusajs/auth-emailpass
│   │       ├── auth-github/       # @medusajs/auth-github
│   │       ├── auth-google/       # @medusajs/auth-google
│   │       ├── file-local/        # @medusajs/file-local
│   │       ├── file-s3/           # @medusajs/file-s3
│   │       ├── notification-local/# @medusajs/notification-local
│   │       ├── notification-sendgrid/ # @medusajs/notification-sendgrid
│   │       ├── payment-stripe/    # @medusajs/payment-stripe
│   │       ├── fulfillment-manual/# @medusajs/fulfillment-manual
│   │       ├── locking-postgres/  # @medusajs/locking-postgres
│   │       └── locking-redis/     # @medusajs/locking-redis
│   │
│   ├── admin/
│   │   ├── dashboard/             # React admin SPA (@medusajs/dashboard)
│   │   │   └── src/
│   │   │       ├── components/    # Reusable UI components
│   │   │       ├── routes/        # Page-level route components
│   │   │       ├── hooks/         # Custom React hooks
│   │   │       ├── providers/     # React context providers
│   │   │       └── dashboard-app/ # DashboardApp class, plugin system
│   │   ├── admin-bundler/         # Vite/Express admin serving (@medusajs/admin-bundler)
│   │   ├── admin-sdk/             # Admin extension SDK (@medusajs/admin-sdk)
│   │   ├── admin-shared/          # Shared admin types
│   │   └── admin-vite-plugin/     # Vite plugin for admin builds
│   │
│   ├── cli/
│   │   ├── medusa-cli/            # Main `medusa` CLI
│   │   ├── create-medusa-app/     # `create-medusa-app` scaffolding CLI
│   │   ├── medusa-dev-cli/        # Dev CLI with local npm registry (Verdaccio)
│   │   ├── http-types-generator/  # Generates HTTP type definitions from validators
│   │   └── oas/                   # OpenAPI specification generation tooling
│   │
│   ├── deps/                      # Vendored/re-exported heavy deps (MikroORM, Awilix, Zod, pg)
│   ├── design-system/
│   │   ├── ui/                    # @medusajs/ui component library
│   │   ├── icons/                 # @medusajs/icons
│   │   ├── toolbox/               # Design token tooling
│   │   └── ui-preset/             # Tailwind CSS preset
│   ├── medusa-test-utils/         # Test helpers (server bootstrap, event utils)
│   └── plugins/
│       ├── draft-order/           # Draft order plugin
│       └── loyalty/               # Loyalty plugin
│
├── integration-tests/
│   ├── api/                       # Full API integration tests
│   ├── http/                      # HTTP-level integration tests
│   ├── modules/                   # Module integration tests
│   ├── helpers/                   # Shared test helpers (seed, auth, retry)
│   └── environment-helpers/       # Server bootstrap for tests
│
└── www/                           # Documentation site (Next.js / mdx)
```

---

## Module Responsibilities

| Module / Package | Owns | Depends on | Depended on by |
|------------------|------|-----------|----------------|
| `@medusajs/medusa` | HTTP entrypoint, API routes, loaders, CLI commands | All modules (via container), `@medusajs/framework` | Nothing (top of stack) |
| `@medusajs/framework` | HTTP router, middleware, auth, config, database connection, IoC container | `@medusajs/utils`, `@medusajs/modules-sdk`, `@medusajs/deps` | `@medusajs/medusa`, all modules |
| `@medusajs/core-flows` | Pre-composed multi-module workflows (order, cart, product, etc.) | `@medusajs/workflows-sdk`, all domain modules | `@medusajs/medusa` API routes |
| `@medusajs/workflows-sdk` | `createWorkflow`, `createStep`, `StepResponse`, `transform` | `@medusajs/orchestration`, `@medusajs/utils` | `@medusajs/core-flows`, all step files |
| `@medusajs/orchestration` | Saga distributed transaction engine, `LocalWorkflow` | `@medusajs/utils` | `@medusajs/workflows-sdk` |
| `@medusajs/modules-sdk` | Module loader, registry, `RemoteQuery`, `RemoteJoiner` | `@medusajs/utils`, `@medusajs/types` | `@medusajs/framework`, `@medusajs/medusa` |
| `@medusajs/utils` | `MedusaError`, decorators (`InjectManager`, `MedusaContext`, `EmitEvents`), `MedusaService`, DML entity builder, MikroORM base repository | `@medusajs/deps` | All other packages |
| `@medusajs/types` | Shared TypeScript interfaces and DTOs (no runtime code) | Nothing | All packages |
| `@medusajs/deps` | Re-exports MikroORM 6, Awilix, pg, Zod 4 as stable dep anchors | External packages only | `@medusajs/utils`, `@medusajs/framework` |
| Domain modules (`product`, `order`, `cart`, etc.) | Domain entities, service, repository, joiner config | `@medusajs/utils`, `@medusajs/types` | `@medusajs/core-flows`, `@medusajs/medusa` |
| Provider modules (`payment-stripe`, `file-s3`, etc.) | External service integration, implements provider interface | Domain module provider interface | Domain module at runtime (via config) |
| `@medusajs/dashboard` | Admin React SPA, all UI components and routes | `@medusajs/js-sdk`, `@medusajs/ui`, Radix UI, React Router | Served by `@medusajs/medusa` via `@medusajs/admin-bundler` |

---

## Entry Points

| File | Role |
|------|------|
| `packages/medusa/src/commands/start.ts` | Main server startup command; bootstraps Express app, loads all modules, mounts API routes |
| `packages/core/framework/src/http/router.ts` | `#loadHttpResources` — scans filesystem for route files and middleware, registers them on the Express router |
| `packages/medusa/src/loaders/admin.ts` | `serveProductionBuild` — mounts the built admin SPA onto the Express app |
| `packages/core/modules-sdk/src/loaders/register-modules.ts` | `registerMedusaModule` — registers a module declaration into the IoC container |
| `packages/core/modules-sdk/src/loaders/module-loader.ts` | `moduleLoader` — loads all registered modules, initializes their services |
| `packages/core/framework/src/config/config.ts` | `loadConfig` (on `configManager`) — loads and validates `medusa-config.ts` |
| `packages/core/framework/src/feature-flags/feature-flag-loader.ts` | `featureFlagsLoader` — registers feature flags before HTTP layer starts |
| `packages/admin/dashboard/src/dashboard-app/dashboard-app.tsx` | `DashboardApp` class — bootstraps the React admin application with plugins |

---

## Import Conventions

- **Package imports** use `@medusajs/<package-name>` namespaced paths (e.g., `import { MedusaError } from "@medusajs/framework/utils"`).
- **Path aliases** are declared in `tsconfig.json` per-package: `@models`, `@types`, `@services`, `@repositories`, `@utils` (evidence: CLAUDE.md).
- **Barrel exports** via `export * from` in `src/index.ts` files; package entry is the `dist/index.js` compiled output.
- **Sub-path exports** are declared in each `package.json` `exports` field (e.g., `@medusajs/framework/http`, `@medusajs/framework/utils`, `@medusajs/framework/types`).
- **Relative imports** used within a module's own `src/` directory.
- **No cross-module direct imports** at runtime — modules communicate via the `RemoteQuery` service (`packages/core/modules-sdk/src/remote-query/remote-query.ts`) or the IoC container.

---

## File Naming Conventions

| Layer / Context | Convention | Examples |
|----------------|-----------|---------|
| All source files | kebab-case | `order-module-service.ts`, `create-mikro-orm-entity.ts`, `inject-manager.ts` |
| Route files | `route.ts` in nested directory | `packages/medusa/src/api/admin/orders/route.ts` |
| Validator files | `validators.ts` alongside route | `packages/medusa/src/api/admin/orders/validators.ts` |
| Middleware files | `middlewares.ts` | `packages/medusa/src/api/middlewares.ts` |
| Step files | `<verb>-<noun>.ts` in `steps/` | `packages/core/core-flows/src/promotion/steps/delete-promotions.ts` |
| Workflow files | `<verb>-<noun>.ts` in `workflows/` | `packages/core/core-flows/src/promotion/workflows/delete-promotions.ts` |
| Test files | `*.spec.ts` or `*.test.ts` in `__tests__/` | `packages/core/utils/src/common/__tests__/deep-copy.spec.ts` |
| Model/entity files | `<entity-name>.ts` in `models/` | Modules' `src/models/` directories |
| Service files | `<module-name>-module-service.ts` | `packages/modules/order/src/services/order-module-service.ts` |
| React components (admin) | PascalCase `.tsx` | `packages/admin/dashboard/src/components/data-grid/` |

---

## Dependency Flow

```
External HTTP Request
        │
        ▼
packages/medusa/src/api/<admin|store>/<resource>/route.ts   ← HTTP adapter
        │  uses workflows from
        ▼
packages/core/core-flows/src/<domain>/workflows/            ← application layer
        │  composed of
        ▼
packages/core/core-flows/src/<domain>/steps/                ← step functions
        │  call
        ▼
packages/modules/<domain>/src/services/<module>-service.ts  ← domain service
        │  extends
        ▼
packages/core/utils/src/modules-sdk/medusa-service.ts       ← MedusaService base
        │  uses
        ▼
packages/core/utils/src/dal/mikro-orm/mikro-orm-repository.ts  ← persistence adapter
        │
        ▼
PostgreSQL (via @mikro-orm/postgresql)

Cross-module data access:
packages/medusa/src/api/  ──→  RemoteQuery (packages/core/modules-sdk/src/remote-query/)
                                      │
                               RemoteJoiner resolves across all loaded modules
```

**Rules:**
- Route handlers (`packages/medusa/src/api/`) import only from `@medusajs/core-flows` and `@medusajs/framework`; they do not import domain module services directly.
- Workflows import steps from the same domain's `steps/` directory; steps import the domain module service via the IoC container (`container.resolve`).
- Modules do not import from other modules directly; cross-module reads use `useQueryGraphStep` / `RemoteQuery`.
- `@medusajs/types` and `@medusajs/utils` are leaf dependencies — they do not import from domain modules.
- `@medusajs/deps` is a stable re-export shim — no application logic lives there.
