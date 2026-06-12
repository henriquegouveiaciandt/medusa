# Technical Overview

## Purpose

Medusa is an open-source headless commerce platform. It exposes REST APIs for both admin operations and storefront use, and is designed to be extended via modular commerce features and custom plugins.

## Languages and Frameworks

- **TypeScript** — primary language across all packages (target: ES2021, module: Node16, strict null checks enabled)
- **Node.js** — server runtime
- **Express** — HTTP server underlying `MedusaRequest`/`MedusaResponse`/`MedusaNextFunction` (`packages/core/framework/src/http/types.ts`)
- **MikroORM** — ORM for persistence; entities use decorators; repositories exposed via `baseRepository_` on module services
- **React** — admin dashboard (`packages/admin/dashboard/`)
- **Vite** — admin dashboard bundler (`packages/admin/admin-bundler/`, `packages/admin/admin-vite-plugin/`)
- **Zod** — request body and query validation (vendored in `@medusajs/deps/zod`)
- **Jest 29.7.0** — backend/core test runner
- **Vitest 3.0.5** — admin/frontend test runner
- **Yarn 3.2.1** — package manager (node-modules linker)

## Runtime Architecture

The server is a Node.js/Express application whose request lifecycle is handled through typed wrappers defined in `packages/core/framework/src/http/`. Business logic is decomposed into **modules** (30+), each a self-contained service package under `packages/modules/`. Modules expose service interfaces and are resolved from a dependency-injection container (`MedusaContainer`) available on every request via `req.scope`.

Cross-cutting operations are composed as **workflows** (`packages/core/workflows-sdk/`) — saga-style transaction chains with compensation (rollback) functions. A workflow engine runs them, available in in-memory (`packages/modules/workflow-engine-inmemory/`) or Redis-backed (`packages/modules/workflow-engine-redis/`) flavors.

The admin UI is a React SPA built with Vite. It is served from `.medusa/client/` and communicates with the backend through `@medusajs/js-sdk`.

## Major Technical Components

| Component | Location | Role |
|---|---|---|
| Framework / HTTP | `packages/core/framework/` | Request types, middleware registration, authentication, route sorting |
| Core Utils | `packages/core/utils/` | Decorators (`InjectManager`, `InjectTransactionManager`, `EmitEvents`, `MedusaContext`), `MedusaService` factory, math utilities |
| Workflows SDK | `packages/core/workflows-sdk/` | `createWorkflow`, `createStep`, `WorkflowResponse`, `StepResponse`, `transform`, `parallelize` |
| Core Flows | `packages/core/core-flows/` | Pre-built workflows for all commerce domains |
| Types | `packages/core/types/` | Shared TypeScript types; `RemoteQueryEntryPoints`, `HttpTypes`, DTOs |
| JS SDK | `packages/core/js-sdk/` | Typed HTTP client for admin and store APIs |
| Modules SDK | `packages/core/modules-sdk/` | Module loader and registration utilities |
| Commerce Modules | `packages/modules/` | 30+ domain modules: `product`, `order`, `cart`, `payment`, `pricing`, `inventory`, etc. |
| Workflow Engines | `packages/modules/workflow-engine-*` | In-memory and Redis workflow execution backends |
| Admin Dashboard | `packages/admin/dashboard/` | React SPA; `DashboardApp` class wires routes, widgets, forms, menus |
| Admin Vite Plugin | `packages/admin/admin-vite-plugin/` | Code generation for routes, widgets, custom fields at build time |
| Design System | `packages/design-system/ui/` | Shared React UI components; `clx` utility wraps `clsx` + `tailwind-merge` |
| Medusa Package | `packages/medusa/` | API route handlers, route middleware registration, main application entry |

## Deployment / Runtime Patterns

- Two workflow engine variants allow deployment with or without Redis.
- Cache modules (`packages/modules/cache-inmemory/`, `packages/modules/cache-redis/`) follow the same in-memory/Redis duality.
- Event bus modules (`packages/modules/event-bus-local/`, `packages/modules/event-bus-redis/`) provide local and Redis-backed event routing.
- Telemetry is handled by `packages/medusa-telemetry/`.
- CLI tooling lives in `packages/cli/` (app scaffolding, OAS generation, HTTP type generation).
