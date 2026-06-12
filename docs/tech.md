# Technology Stack

**Last updated:** 2026-06-11

## Summary

Medusa is an open-source headless commerce platform built in TypeScript as a Node.js monorepo. It exposes a REST API via Express, orchestrates business logic through a composable workflow engine, and provides a React-based admin dashboard.

## Languages

- **Primary Language:** TypeScript 5.6+
- **Target Runtime:** Node.js ≥20 (uses native APIs, ESM, top-level await)
- **JavaScript:** Allowed (`allowJs: true`), used in legacy config files

## Frameworks

### Backend

- **HTTP Server:** Express 4.21+
- **ORM:** MikroORM 6+ (PostgreSQL adapter via `@mikro-orm/postgresql`)
- **Validation:** Zod 4 (`@medusajs/deps/zod` — vendored for version pinning)
- **Dependency Injection:** Awilix 8+ (IoC container per request scope)
- **Workflow Engine:** Custom orchestration engine (`@medusajs/orchestration`, `@medusajs/workflows-sdk`)
- **API Documentation:** OpenAPI/Swagger generated via `@medusajs/cli/oas`

### Frontend (Admin Dashboard)

- **Build Tool:** Vite 5.4+
- **Framework:** React 18.3+
- **Router:** react-router-dom 6.30+
- **Data Fetching:** TanStack Query (React Query) 5.64+
- **Tables:** TanStack Table 8.20+
- **Styling:** Tailwind CSS 3.4+ with `prettier-plugin-tailwindcss`
- **UI Components:** `@medusajs/ui` 4.1+ (internal design system)
- **Internationalization:** i18next 23.7+
- **Form Handling:** React Hook Form with `@hookform/resolvers` 3.4+

## Major Runtime Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `express` | ^4.21.0 | HTTP server |
| `@mikro-orm/core` | 6+ (via `@medusajs/deps`) | ORM |
| `@mikro-orm/postgresql` | 6+ | PostgreSQL driver |
| `jsonwebtoken` | ^9.0.2 | JWT auth tokens |
| `ioredis` | ^5.4.1 | Redis client (caching, events, locking) |
| `zod` | 4.2.0 | Schema validation |
| `zod-validation-error` | 5.0.0 | Zod error formatting |
| `awilix` | ^8.0.1 | Dependency injection container |
| `ulid` | — | Unique ID generation |
| `lodash.*` | various | Utility functions (memoize, debounce, etc.) |
| `morgan` | ^1.9.1 | HTTP request logging |
| `cors` | ^2.8.5 | CORS middleware |
| `express-session` | ^1.17.3 | Session-based auth |
| `connect-redis` | 5.2.0 | Redis session store |
| `multer` | ^2.0.2 | Multipart file uploads |
| `node-schedule` | ^2.1.1 | Scheduled jobs |
| `pg` | 8.16.3 | PostgreSQL client (direct) |

## Development Dependencies

| Tool | Version | Purpose |
|------|---------|---------|
| `typescript` | ^5.6.2 | Type checking and compilation |
| `jest` | ^29.7.0 | Backend/module unit & integration tests |
| `vitest` | ^3.0.5 | Frontend (admin dashboard) tests |
| `@swc/jest` | ^0.2.36 | Fast Jest transformer (SWC) |
| `ts-jest` | ^29.1.0 | Fallback Jest TypeScript transformer |
| `eslint` | ^8.40.0 | Linting |
| `prettier` | ^2.8.8 | Code formatting |
| `turbo` | ^1.6.3 | Monorepo task runner / build caching |
| `supertest` | ^7.1.4 | HTTP integration test client |
| `@faker-js/faker` | ^9.2.0 | Test data generation |
| `rollup` | ^4.28.1 | Package bundler (non-dashboard packages) |
| `tsup` | ^8.4.0 | Admin dashboard bundler |
| `tsc-alias` | ^1.8.7 | Path alias resolution post-compile |
| `rimraf` | ^5.0.1 | Cross-platform dist cleanup |

## Build Tools

- **Package Manager:** Yarn 3.2.1 (node-modules linker, not PnP)
- **Task Runner/Orchestrator:** Turborepo 1.6.3 (`turbo.json`)
- **Backend Build:** `tsc --build` (project references)
- **Frontend Build:** Vite (dev server) + tsup (production bundle)
- **Rollup:** Used for core and module packages

## Development Tools

- **Linter:** ESLint 8 with `@typescript-eslint`, `eslint-config-google`, `eslint-plugin-prettier`
- **Formatter:** Prettier 2.8 (no semicolons, double quotes, 2-space indent)
- **Type Checker:** TypeScript compiler (`tsc`) + `@typescript/native-preview` for dashboard
- **Pre-commit Hooks:** `lint-staged` (runs ESLint on `.js/.ts/.tsx`, Prettier on `.md/.yaml/.yml`)
- **Changeset Management:** `@changesets/cli` for versioning and changelogs

## Runtime Environment

- **Database:** PostgreSQL 15+ (required)
- **Cache / Session:** Redis 7+ (optional, falls back to in-memory)
- **File Storage:** Local filesystem (default) or AWS S3 (`@medusajs/file-s3`)
- **Notifications:** Local (log) or SendGrid (`@medusajs/notification-sendgrid`)
- **Payment:** Stripe (`@medusajs/payment-stripe`) or manual
- **Auth Providers:** Email/password, GitHub OAuth, Google OAuth

## External Services (Optional)

- **Redis:** Event bus, cache, workflow engine, locking, sessions
- **AWS S3 / compatible:** File storage
- **Stripe:** Payment processing
- **SendGrid:** Email notifications
- **PostHog:** Telemetry and analytics

## Constraints

- Node.js ≥20 required (uses native `fetch`, `crypto`, etc.)
- PostgreSQL required for persistence (no SQLite/MySQL support)
- Yarn 3 required; `npm` and `pnpm` are not supported in the monorepo
- TypeScript `noImplicitAny: false` — not fully strict, but `strictNullChecks` is on
- `emitDecoratorMetadata: true` — requires `@swc/core` or `ts-node` with decorator support
