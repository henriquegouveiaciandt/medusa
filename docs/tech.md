# tech.md — Technical Overview

## Application Purpose

Medusa is an open-source commerce platform. The repository provides a backend HTTP server, a suite of commerce modules, a workflow orchestration engine, a React admin dashboard, a JavaScript SDK, CLI tooling, and a documentation site.

## Primary Languages and Runtimes

- **TypeScript** — all backend packages, modules, and workflows
- **TypeScript + React** — admin dashboard (`packages/admin/dashboard`)
- **JavaScript** — build scripts, Jest configuration, CLI tooling

Runtime: **Node.js** (Express-based HTTP server).

## Monorepo Organization

The repository is a Yarn 3 monorepo (`yarn 3.2.1`, node-modules linker) organized under `packages/` with the following top-level groups:

| Group | Path | Role |
|---|---|---|
| Main server | `packages/medusa` | Express application, API routes, loaders, CLI commands |
| Core framework | `packages/core/framework` | HTTP layer, router, middleware, config, migrations |
| Workflow SDK | `packages/core/workflows-sdk` | `createStep` / `createWorkflow` composer |
| Core flows | `packages/core/core-flows` | Pre-built step and workflow definitions |
| Types | `packages/core/types` | Shared TypeScript types and DTOs |
| Utils | `packages/core/utils` | Shared utilities, `MedusaError`, math, DML |
| Modules SDK | `packages/core/modules-sdk` | Module loading infrastructure |
| Orchestration | `packages/core/orchestration` | Transaction and workflow-engine primitives |
| Commerce modules | `packages/modules/` | 30+ domain modules (order, product, cart, payment, …) |
| Admin UI | `packages/admin/dashboard` | React + Vite admin interface |
| JS SDK | `packages/core/js-sdk` | Client SDK for API access |
| CLI | `packages/cli/medusa-cli` | `medusa` CLI entry point |
| Test utilities | `packages/medusa-test-utils` | Test runners, DB utilities |
| Design system | `packages/design-system` | UI component library |
| Documentation | `www/` | Docusaurus documentation site |
| Integration tests | `integration-tests/` | HTTP and module integration test suites |

## Runtime Architecture

The server is an **Express** application bootstrapped by `packages/core/framework/src/http/express-loader.ts`. On startup:

1. Dependencies are loaded into an **Awilix** IoC container (`packages/core/framework/src/container.ts`).
2. Commerce modules are initialized via `MedusaAppLoader` (`packages/core/framework/src/medusa-app-loader.ts`).
3. Routes are discovered from the filesystem by `RoutesLoader` and registered onto the Express app by `ApiLoader` (`packages/core/framework/src/http/router.ts`).
4. Middlewares are loaded from middleware descriptor files (`MiddlewareFileLoader`).

**Session storage** is configured in `express-loader.ts` and supports:
- In-memory (default for development)
- Redis (`connect-redis`) when `projectConfig.redisUrl` is set
- DynamoDB (`connect-dynamodb`) when `sessionOptions.dynamodbOptions` is set

**Database**: PostgreSQL, accessed via MikroORM. Migrations are applied by `Migrator` (`packages/core/framework/src/migrations/migrator.ts`).

**Workflow engine**: Workflows run through a transaction orchestration engine in `packages/core/orchestration`. In-memory and Redis-backed engines are available as separate modules (`packages/modules/workflow-engine-inmemory`, `packages/modules/workflow-engine-redis`).

**Event bus**: Local and Redis-backed implementations (`packages/modules/event-bus-local`, `packages/modules/event-bus-redis`).

**Caching**: In-memory and Redis-backed implementations (`packages/modules/cache-inmemory`, `packages/modules/cache-redis`).

## Major Technical Dependencies (observed in source)

| Dependency | Role |
|---|---|
| Express | HTTP server |
| Awilix | IoC container |
| MikroORM | ORM / database access |
| Zod | Request validation |
| jsonwebtoken | JWT verification |
| express-session | Session management |
| connect-redis / ioredis | Redis session store |
| multer | File upload handling |
| cors | CORS middleware |
| morgan | HTTP request logging |
| node-schedule | Cron job scheduling |
| ulid | ID generation |
| Vite | Admin dashboard build tool |
| Vitest | Admin dashboard testing |
| Jest | Backend testing |
