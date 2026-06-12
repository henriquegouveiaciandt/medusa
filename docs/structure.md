# Repository Structure

## Top-Level Layout

```
/packages/          Core platform packages (framework, modules, admin, CLI, design system)
/integration-tests/ Full-stack tests (API, HTTP, module-level)
/www/               Documentation site and related tooling
/scripts/           Repository maintenance scripts
/.github/           CI/CD workflows and issue templates
```

## packages/

### packages/core/

Core runtime libraries that all other packages depend on.

| Package | Responsibility |
|---|---|
| `framework/` | Express HTTP wrappers (`MedusaRequest`, `MedusaResponse`), middleware registration (`defineMiddlewares`), authentication middleware, route sorting, DI container types |
| `utils/` | `MedusaService` factory, decorators (`InjectManager`, `InjectTransactionManager`, `EmitEvents`, `MedusaContext`), `MedusaError`, math/BigNumber utilities, event bus primitives |
| `workflows-sdk/` | `createWorkflow`, `createStep`, `WorkflowResponse`, `StepResponse`, `WorkflowData`, `transform`, `parallelize`, `when`, `createHook` |
| `core-flows/` | Pre-built workflow and step implementations for all commerce domains |
| `types/` | Shared TypeScript interfaces and DTOs; `RemoteQueryEntryPoints`, `HttpTypes`, `Context`, `DAL` |
| `modules-sdk/` | Module loader, registration helpers |
| `js-sdk/` | Typed HTTP client classes (`Product`, `ProductVariant`, etc.) for consuming admin and store REST APIs |
| `orchestration/` | Low-level transaction orchestration primitives used by workflows-sdk |

### packages/modules/

30+ self-contained commerce domain modules. Each is an independent package with its own service, models, and integration tests.

| Module | Domain |
|---|---|
| `product/` | Product catalog, variants, options, categories |
| `order/` | Orders, line items, order changes, returns, claims, exchanges |
| `cart/` | Shopping cart, line items, promotions |
| `payment/` | Payment collections, sessions, captures |
| `pricing/` | Price sets, rules, calculations |
| `inventory/` | Inventory items, levels, reservations |
| `fulfillment/` | Fulfillment sets, service zones, shipping options |
| `customer/` | Customer accounts |
| `auth/` | Authentication providers and identity |
| `promotion/` | Discounts and campaign management |
| `region/` | Regions and currencies |
| `sales-channel/` | Sales channel management |
| `tax/` | Tax rates and providers |
| `stock-location/` | Physical stock locations |
| `api-key/` | API key management and authentication |
| `user/` | Admin user management |
| `notification/` | Notification dispatch |
| `file/` | File storage abstraction |
| `currency/` | Currency definitions |
| `store/` | Store configuration |
| `settings/` | Application settings |
| `index/` | Search/index engine |
| `locking/` | Distributed locking |
| `rbac/` | Role-based access control |
| `analytics/` | Analytics events |
| `translation/` | Content translation |
| `link-modules/` | Cross-module entity linking |
| `caching/` | Cache abstraction |
| `cache-inmemory/`, `cache-redis/` | Cache backends |
| `event-bus-local/`, `event-bus-redis/` | Event bus backends |
| `workflow-engine-inmemory/`, `workflow-engine-redis/` | Workflow execution backends |
| `providers/` | 15+ provider implementations (payment, fulfillment, auth, file, notification, tax) |

### packages/medusa/

The main application package. Contains:
- `src/api/admin/` — Admin REST API route handlers and middleware registrations, one subdirectory per resource (e.g., `orders/`, `products/`, `api-keys/`)
- `src/api/store/` — Storefront REST API route handlers
- Each resource directory contains: `route.ts` (handlers), `middlewares.ts` (middleware config), `validators.ts` (Zod schemas), `query-config.ts` (field/filter config)

### packages/admin/

| Package | Responsibility |
|---|---|
| `dashboard/` | React SPA; `DashboardApp` class orchestrates routes, widgets, forms, menus, i18n |
| `admin-bundler/` | Vite build commands and config (`getViteConfig`) |
| `admin-vite-plugin/` | Code generation for routes, widgets, custom field displays, menus at build time |
| `admin-sdk/` | Public SDK for extending the admin dashboard |
| `admin-shared/` | Shared types and utilities for admin packages |

### packages/design-system/

| Package | Responsibility |
|---|---|
| `ui/` | Shared React UI components; `clx` utility (`clsx` + `tailwind-merge`) |
| `icons/` | Icon components |
| `ui-preset/` | Tailwind CSS preset |
| `toolbox/` | Additional design utilities |

### packages/cli/

| Package | Responsibility |
|---|---|
| `create-medusa-app/` | Application scaffolding CLI |
| `medusa-cli/` | Main `medusa` CLI |
| `medusa-dev-cli/` | Development utilities |
| `http-types-generator/` | Generates TypeScript types from OpenAPI specs |
| `oas/` | OpenAPI spec generation |

### packages/plugins/

Optional first-party plugins (`draft-order/`, `loyalty/`) following the same module/workflow patterns.

## integration-tests/

Full-stack test suites requiring a running database and server.

| Directory | Scope |
|---|---|
| `api/` | End-to-end API tests |
| `http/` | HTTP integration tests; fixtures in `__fixtures__/`, tests in `__tests__/` |
| `modules/` | Module-level integration tests |
| `environment-helpers/` | Server bootstrap, test server setup, API helpers (`use-api.js`) |
| `helpers/` | Shared test helpers: `create-admin-user.ts`, `seed-storefront-defaults.ts`, `wait-for-index.ts` |

## www/

Documentation site. Independent Yarn workspace. Contains Next.js/Docusaurus apps under `apps/`, shared documentation packages under `packages/`.

## Architectural Boundaries

- **Framework** (`packages/core/framework/`, `packages/core/utils/`) — no domain knowledge; consumed by everything.
- **Domain modules** (`packages/modules/`) — isolated; communicate through the DI container and remote query, not direct imports.
- **Core flows** (`packages/core/core-flows/`) — orchestration layer sitting above modules; the only place that composes cross-module workflows.
- **API layer** (`packages/medusa/src/api/`) — thin HTTP handlers; delegates all logic to core-flows workflows.
- **Admin UI** (`packages/admin/`) — separate Yarn workspace; consumes `@medusajs/js-sdk` to reach the API.
