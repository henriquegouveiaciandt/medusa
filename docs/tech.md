# Technology Stack

**Last updated:** 2026-06-11

## Summary

Medusa is an open-source TypeScript commerce platform monorepo. The backend is a Node.js/Express server with a modular architecture; the admin is a React SPA built with Vite.

## Languages

- **Primary Language:** TypeScript 5.6+
- **Secondary Languages:** JavaScript (config files, legacy scripts)

## Frameworks

### Backend

- **HTTP Server:** Express 4.21+
- **ORM:** MikroORM 6.6.14 (PostgreSQL driver)
- **DI Container:** Awilix 8.0+
- **Schema Validation:** Zod 4.2.0
- **Workflow Engine:** Custom (`@medusajs/workflows-sdk`)

### Frontend (Admin Dashboard)

- **Framework:** React 18.3+
- **Router:** react-router-dom 6.30+
- **Data Fetching:** TanStack Query 5.64+
- **Tables:** TanStack Table 8.20+
- **Forms:** react-hook-form 7.49+
- **Internationalization:** react-i18next 13.5+
- **Styling:** Tailwind CSS 3.4+ (via `@medusajs/ui-preset`)
- **Component Library:** `@medusajs/ui` (Medusa Design System)

## Major Dependencies

### Runtime Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| `@mikro-orm/core` | 6.6.14 | ORM and entity management |
| `@mikro-orm/postgresql` | 6.6.14 | PostgreSQL adapter |
| `express` | ^4.21.0 | HTTP server |
| `jsonwebtoken` | ^9.0.2 | JWT auth tokens |
| `zod` | 4.2.0 | Request/response validation |
| `awilix` | ^8.0.1 | Dependency injection |
| `ioredis` | ^5.4.1 | Redis client (optional) |
| `bignumber.js` | ^9.1.2 | Currency arithmetic |
| `express-session` | ^1.17.3 | Session management |
| `multer` | ^2.0.2 | File upload handling |
| `node-schedule` | ^2.1.1 | Scheduled jobs |
| `@opentelemetry/api` | ^1.9.0 | Observability/tracing |

### Development Dependencies

| Tool | Version | Purpose |
|------|---------|---------|
| `typescript` | ^5.6.2 | Type checking and compilation |
| `jest` | ^29.7.0 | Backend/unit testing |
| `vitest` | ^3.0.5 | Frontend/component testing |
| `@swc/jest` | ^0.2.36 | Fast TS transpilation for Jest |
| `eslint` | ^8.40.0 | Linting |
| `prettier` | ^2.8.8 | Code formatting |
| `ts-jest` | ^29.1.0 | TypeScript Jest transformer |
| `rollup` | ^4.28.1 | Package bundling |
| `tsup` | ^8.4.0 | Package build tool |
| `turbo` | ^1.6.3 | Monorepo task runner |
| `esbuild` | ^0.25.0 | Fast JS bundler |
| `vite` | ^5.4.21 | Admin dashboard dev server |
| `supertest` | ^7.1.4 | HTTP integration test client |
| `@faker-js/faker` | ^9.2.0 | Test data generation |

## Build Tools

- **Package Manager:** Yarn 3.2.1 (node-modules linker)
- **Task Runner:** Turbo 1.6.3 (build pipeline caching and orchestration)
- **Backend Bundler:** `tsc` (TypeScript compiler) with `tsc-alias`
- **Frontend Bundler:** Vite 5.4+
- **Package Bundler:** Rollup 4.28+ (for publishable packages)

## Development Tools

- **Linter:** ESLint 8.40+ (Google config + Prettier plugin)
- **Formatter:** Prettier 2.8+ (no semis, double quotes, 2-space indent)
- **Type Checker:** TypeScript compiler (`tsc --build`)
- **Pre-commit Hooks:** lint-staged (JS/TS → ESLint; MD/YAML → Prettier)
- **Changesets:** `@changesets/cli` 2.26+ (versioning and changelogs)

## Runtime Environment

- **Node.js:** >=20 (required by all packages)
- **Container:** Docker (for local development with DB/Redis)
- **CI/CD:** GitHub Actions (sharded matrix for unit and integration tests)

## External Services

- **Database:** PostgreSQL (primary datastore, accessed via MikroORM)
- **Cache:** Redis 7+ (optional; in-memory fallback available)
- **Event Bus:** Redis (optional; local in-process fallback available)
- **File Storage:** S3-compatible or local filesystem (`@medusajs/file-s3`, `@medusajs/file-local`)
- **Notifications:** SendGrid or local (`@medusajs/notification-sendgrid`, `@medusajs/notification-local`)

## Constraints

- Node.js 20+ required (native fetch, ES2021 target)
- Yarn 3.2.1 required (workspace protocol and patch capabilities)
- MikroORM decorator metadata requires `emitDecoratorMetadata: true` and `experimentalDecorators: true`
- PostgreSQL required for integration tests (no SQLite support)
- `noImplicitAny: false` — TypeScript does not enforce implicit `any` globally
