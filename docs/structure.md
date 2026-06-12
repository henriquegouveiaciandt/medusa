# structure.md — Repository Organization

## Top-Level Layout

```
/
├── packages/            # All publishable packages
├── integration-tests/   # Full-stack integration test suites
├── www/                 # Documentation site (Docusaurus)
├── scripts/             # Repo-level utility scripts
├── .github/             # CI workflows, issue templates
├── jest.config.js       # Root Jest project aggregator
└── .yarnrc.yml          # Yarn 3 workspace configuration
```

## packages/

### packages/medusa — Main Server Package

```
packages/medusa/src/
├── api/
│   ├── admin/           # Admin API routes (one directory per resource)
│   ├── store/           # Store API routes
│   ├── auth/            # Authentication routes
│   ├── cloud/           # Cloud-specific routes
│   ├── hooks/           # Webhook routes
│   ├── utils/           # Shared API utilities
│   └── middlewares.ts   # Aggregated middleware registration
├── commands/            # CLI command implementations (start, exec, …)
├── feature-flags/       # Feature flag definitions
├── loaders/             # Application loader orchestration
└── utils/               # Internal utilities, middleware helpers
```

Each resource under `api/admin/` and `api/store/` follows the same internal layout:
- `route.ts` — exported HTTP handler functions (`GET`, `POST`, `DELETE`, …)
- `middlewares.ts` — `MiddlewareRoute[]` array for request validation and authorization
- `validators.ts` — Zod schemas for request bodies and query params
- `query-config.ts` — field/relation selection configuration
- `[id]/` — sub-routes for individual resource operations

### packages/core/ — Framework Packages

| Package | Path | Responsibility |
|---|---|---|
| framework | `packages/core/framework` | HTTP server, router, middleware engine, config, migrations, DI container |
| types | `packages/core/types` | Shared TypeScript types, DTOs, module interfaces |
| utils | `packages/core/utils` | `MedusaError`, math, DML entity builder, common utilities |
| workflows-sdk | `packages/core/workflows-sdk` | `createStep`, `createWorkflow`, `StepResponse`, `WorkflowResponse` |
| core-flows | `packages/core/core-flows` | Pre-built steps and workflows for all commerce domains |
| modules-sdk | `packages/core/modules-sdk` | Module loading, `MedusaModule` |
| orchestration | `packages/core/orchestration` | Transaction state machine, workflow manager |
| js-sdk | `packages/core/js-sdk` | Client SDK classes for each API resource |

### packages/core/framework Internal Layout

```
packages/core/framework/src/
├── http/
│   ├── router.ts               # ApiLoader — registers routes and middleware
│   ├── express-loader.ts       # Session, cookie, logging setup
│   ├── routes-loader.ts        # Filesystem route scanner
│   ├── middleware-file-loader.ts # Middleware descriptor loader
│   ├── routes-finder.ts        # Route matcher
│   ├── routes-sorter.ts        # Route priority sorting
│   ├── types.ts                # MedusaRequest, AuthenticatedMedusaRequest, RouteVerb, …
│   ├── middlewares/            # Built-in middleware functions
│   │   ├── authenticate-middleware.ts
│   │   ├── error-handler.ts
│   │   ├── exception-formatter.ts
│   │   ├── bodyparser.ts
│   │   ├── check-permissions.ts
│   │   ├── ensure-publishable-api-key.ts
│   │   └── …
│   └── utils/
│       ├── validate-body.ts    # validateAndTransformBody
│       ├── validate-query.ts   # validateAndTransformQuery
│       ├── refetch-entities.ts
│       ├── get-query-config.ts
│       └── …
├── config/                     # Config loader and types
├── database/                   # PostgreSQL connection setup
├── migrations/                 # Migrator, migration script runner
├── feature-flags/              # Feature flag router and loader
├── policies/                   # Policy loader, permission check
├── workflows/                  # Workflow loader
└── container.ts                # Awilix container initialization
```

### packages/modules/ — Commerce Modules

Each module is a self-contained package with its own service, models, migrations, and optional integration tests.

Observed modules:

| Module | Path |
|---|---|
| Order | `packages/modules/order` |
| Product | `packages/modules/product` |
| Cart | `packages/modules/cart` |
| Payment | `packages/modules/payment` |
| Customer | `packages/modules/customer` |
| Inventory | `packages/modules/inventory` |
| Fulfillment | `packages/modules/fulfillment` |
| Pricing | `packages/modules/pricing` |
| Promotion | `packages/modules/promotion` |
| Region | `packages/modules/region` |
| Sales Channel | `packages/modules/sales-channel` |
| Tax | `packages/modules/tax` |
| Auth | `packages/modules/auth` |
| API Key | `packages/modules/api-key` |
| User | `packages/modules/user` |
| Notification | `packages/modules/notification` |
| Stock Location | `packages/modules/stock-location` |
| Store | `packages/modules/store` |
| Currency | `packages/modules/currency` |
| File | `packages/modules/file` |
| Index | `packages/modules/index` |
| RBAC | `packages/modules/rbac` |
| Locking | `packages/modules/locking` |
| Workflow Engine (in-memory) | `packages/modules/workflow-engine-inmemory` |
| Workflow Engine (Redis) | `packages/modules/workflow-engine-redis` |
| Event Bus (local) | `packages/modules/event-bus-local` |
| Event Bus (Redis) | `packages/modules/event-bus-redis` |
| Cache (in-memory) | `packages/modules/cache-inmemory` |
| Cache (Redis) | `packages/modules/cache-redis` |
| Link Modules | `packages/modules/link-modules` |
| Providers | `packages/modules/providers` |

Typical module internal layout (observed in `packages/modules/order`):
```
src/
├── services/            # Module service class
├── models/              # MikroORM entity definitions
├── migrations/          # Database migrations
├── utils/               # Module-internal utilities
└── index.ts             # Module definition export
integration-tests/
└── __tests__/           # Module-level integration tests
```

### packages/admin/ — Admin Dashboard

```
packages/admin/
├── dashboard/           # React + Vite admin application
├── admin-sdk/           # Admin extension SDK
├── admin-bundler/       # Build tooling
├── admin-shared/        # Shared admin types
└── admin-vite-plugin/   # Vite plugin for admin
```

### packages/cli/ — CLI Tools

| Package | Role |
|---|---|
| `medusa-cli` | Main `medusa` CLI |
| `create-medusa-app` | Project scaffolding |
| `medusa-dev-cli` | Development utilities |
| `http-types-generator` | HTTP type generation |
| `oas` | OpenAPI spec generation |

### packages/design-system/ — UI Component Library

```
packages/design-system/
├── ui/           # Component library
├── icons/        # Icon set
├── ui-preset/    # Tailwind preset
└── toolbox/      # Design tooling (Figma types, etc.)
```

## integration-tests/

```
integration-tests/
├── http/          # Full-stack HTTP integration tests (Express server + DB)
│   └── __tests__/
├── api/           # API-level integration tests
├── modules/       # Module-level integration tests
├── helpers/       # Shared test helpers (createAdminUser, headers, etc.)
└── environment-helpers/
```

## Dependency Relationships

- `packages/medusa` depends on `packages/core/framework`, `packages/core/core-flows`, `packages/core/types`, `packages/core/utils`
- `packages/core/core-flows` depends on `packages/core/workflows-sdk`, `packages/core/types`, `packages/core/utils`, and individual module service interfaces
- `packages/core/framework` depends on `packages/core/types`, `packages/core/utils`, `packages/core/modules-sdk`
- Commerce modules depend on `packages/core/types` and `packages/core/utils` but not on each other directly; cross-module linking is handled by `packages/modules/link-modules`
- `packages/admin/dashboard` depends on `packages/core/js-sdk` and `packages/design-system`
