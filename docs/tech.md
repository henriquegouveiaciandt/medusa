# Technical Overview

## Repository Purpose

This repository is the Medusa open-source commerce platform. The repository implements a modular, headless commerce backend alongside an admin React dashboard. The platform is designed so commerce domains (product, order, cart, payment, etc.) are each encapsulated in standalone modules that communicate through a shared framework layer.

## Version

All packages are versioned at `2.15.5` at the time of indexing. The main package is published as `@medusajs/medusa`.

## Languages and Runtimes

- **TypeScript** is the primary language (7,247 files indexed).
- **TSX** is used for the React admin dashboard (3,093 files).
- **JavaScript** is used for configuration files and scripts (677 files).
- **YAML** is used for CI/CD workflow definitions and configuration (1,582 files).

## Frameworks and Major Libraries

### Backend

- **Express 4.x** (`express@^4.21.0`) — HTTP server and routing layer, used in `packages/core/framework`.
- **MikroORM** (via `packages/core/framework`) — ORM for database access, configured for PostgreSQL via `@mikro-orm/postgresql`.
- **PostgreSQL** — relational persistence layer accessed through MikroORM.
- **Redis** (`ioredis@^5.4.1`, `connect-redis@5.2.0`) — used for session management, event bus, workflow engine, and caching.
- **Zod** — schema validation, consumed via `@medusajs/framework/zod` re-export.
- **express-session** — session management on the HTTP layer.

### Frontend (Admin Dashboard)

- **React 18.3.x** — UI rendering.
- **React Router DOM 6.x** (`react-router-dom@^6.30.4`) — client-side routing via `createBrowserRouter`.
- **TanStack Query 5.x** (`@tanstack/react-query@5.64.2`) — server-state data fetching.
- **TanStack Table 8.x** (`@tanstack/react-table@8.20.5`) — table rendering.
- **TanStack Virtual 3.x** (`@tanstack/react-virtual@^3.8.3`) — list virtualization.
- **Vite** — build tooling, via `packages/admin/admin-vite-plugin`.

### Testing

- **Jest 29.7.0** — used across backend and core packages.
- **Vitest 3.0.5** — used in the admin dashboard.

## Runtime Architecture

The backend runs as a Node.js HTTP server. The main entry point (`@medusajs/medusa`) starts an Express application. The framework layer (`@medusajs/framework`) provides the container, HTTP pipeline, database access, and module loader. Commerce features are implemented as independently loadable modules, registered via the dependency injection container at startup.

Two workflow engine implementations exist: an in-memory engine (`packages/modules/workflow-engine-inmemory`) and a Redis-backed engine (`packages/modules/workflow-engine-redis`). Two event bus implementations also exist: local (`packages/modules/event-bus-local`) and Redis-backed (`packages/modules/event-bus-redis`). Both are selectable at runtime configuration.

## Major Technical Components

| Component | Package | Responsibility |
|---|---|---|
| HTTP framework | `@medusajs/framework` | Express app, routing, middleware, DI container |
| Workflow SDK | `@medusajs/workflows-sdk` | Step and workflow composition primitives |
| Core flows | `@medusajs/core-flows` | Predefined workflow implementations for all commerce domains |
| Types | `@medusajs/types` | Shared TypeScript interface and DTO definitions |
| Utils | `@medusajs/utils` | Decorators, DML helpers, error utilities, service factory |
| Modules SDK | `@medusajs/modules-sdk` | Module loader, remote query, joiner |
| Commerce modules | `packages/modules/*` | 30+ domain modules (product, order, cart, payment, etc.) |
| Admin dashboard | `@medusajs/dashboard` | React admin UI |
| Admin Vite plugin | `packages/admin/admin-vite-plugin` | Build-time route generation for the dashboard |
| JS SDK | `@medusajs/js-sdk` | Client-side SDK for calling Medusa API routes |
| Test utils | `@medusajs/test-utils` | Jest/Vitest utilities, database wrappers, module test runner |

## Deployment / Runtime Model

The repository does not contain infrastructure-as-code or deployment configuration in the inspected areas. The runtime model is a Node.js process serving an Express HTTP API, backed by PostgreSQL and optionally Redis. The admin dashboard is a static Single-Page Application served separately (built by Vite).

## Monorepo Organization

The repository uses **Yarn 3.2.1** (`packageManager: yarn@3.2.1`) with the `node-modules` linker and standard workspace definitions. All packages reside under `packages/`. Integration tests live at the repository root under `integration-tests/`.
