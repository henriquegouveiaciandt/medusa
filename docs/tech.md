# Technology Stack

**Last updated:** 2026-06-11

## Summary

Medusa is an open-source TypeScript commerce platform built as a Yarn monorepo with 30+ modular commerce packages, an Express-based HTTP server, and a React admin dashboard.

## Languages

- **Primary Language:** TypeScript 5.6+
- **Secondary Languages:** JavaScript (build scripts, config files)
- **Target Runtime:** Node.js 20+

## Frameworks

### Backend

- **HTTP Server:** Express 4.21+
- **Core Framework:** `@medusajs/framework` 2.15.5 — DI container, HTTP routing, config management
- **Workflow Engine:** `@medusajs/workflows-sdk` — saga/compensation workflow composition
- **ORM:** MikroORM (via `@medusajs/deps`) with PostgreSQL
- **DML (Data Modeling Layer):** `model.define()` DSL from `@medusajs/framework/utils`
- **Validation:** Zod 4.2.0
- **Authentication:** JWT (`jsonwebtoken` 9.0+), Session (`express-session`), API Key

### Frontend (Admin Dashboard)

- **Framework:** React 18.3+
- **Build Tool:** Vite 5.4+
- **Routing:** React Router DOM 6.30+
- **State / Data Fetching:** TanStack Query 5.64+
- **Forms:** React Hook Form 7.49 + `@hookform/resolvers` 3.4.2 + Zod
- **UI Component Library:** `@medusajs/ui` 4.1.15, Radix UI 1.1+, Ariakit 0.4+
- **Styling:** Tailwind CSS 3.4+
- **Tables:** TanStack Table 8.20+
- **Internationalization:** i18next 23.7, react-i18next 13.5
- **HTTP Client:** `@medusajs/js-sdk` 2.15.5

## Major Dependencies

### Runtime Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| express | ^4.21.0 | HTTP server |
| jsonwebtoken | ^9.0.2 | JWT auth tokens |
| zod | 4.2.0 | Schema validation |
| multer | ^2.0.2 | File upload handling |
| qs | ^6.12.1 | Query string parsing |
| node-schedule | ^2.1.1 | Scheduled jobs |
| ioredis | ^5.4.1 | Redis client (caching, events, sessions) |
| awilix | ^8.0.1 | Dependency injection container |
| @tanstack/react-query | 5.64.2 | Server state management (dashboard) |
| react-hook-form | 7.49.1 | Form state (dashboard) |
| i18next | 23.7.11 | Internationalization (dashboard) |

### Development Dependencies

| Tool | Version | Purpose |
|------|---------|---------|
| TypeScript | ^5.6.2 | Type checking |
| Jest | ^29.7.0 | Backend unit / integration testing |
| Vitest | ^3.0.5 | Frontend unit testing |
| @swc/jest | ^0.2.36 | Fast TypeScript transform for Jest |
| ESLint | ^8.40.0 | Linting |
| Prettier | ^2.8.8 | Code formatting |
| Turbo | ^1.6.3 | Monorepo build orchestration |
| Rollup | ^4.28.1 | Package bundling |
| tsup | ^8.4.0 | CLI / library bundling |
| tsc-alias | ^1.8.7 | Path alias resolution in dist |
| supertest | ^7.1.4 | HTTP integration testing |
| @faker-js/faker | ^9.2.0 | Test data generation |

## Build Tools

- **Package Manager:** Yarn 3.2.1 (node-modules linker, `.yarnrc.yml`)
- **Monorepo Orchestrator:** Turbo 1.6.3 (`turbo.json` pipeline)
- **Backend Compiler:** `tsc` with `Node16` module resolution
- **Frontend Bundler:** Vite 5.4
- **Library Bundler:** Rollup 4 / tsup 8

## Development Tools

- **Linter:** ESLint 8.40 (Google style + Prettier + TypeScript ESLint)
- **Formatter:** Prettier 2.8 (no semicolons, double quotes, 2-space indent)
- **Type Checker:** TypeScript compiler (strict null checks, decorators enabled)
- **Pre-commit:** `lint-staged` (ESLint on JS/TS, Prettier on MD/YAML)
- **Changesets:** `@changesets/cli` for versioning and changelogs

## Runtime Environment

- **Container:** Docker (for local dev with PostgreSQL + Redis)
- **CI/CD:** GitHub Actions (`.github/workflows/`)
- **Remote Cache:** Turbo remote caching (optional)

## External Services

- **Database:** PostgreSQL 15+ (primary datastore via MikroORM)
- **Cache:** Redis 7+ (optional; `@medusajs/cache-redis`)
- **Event Bus:** Redis or in-memory (`@medusajs/event-bus-redis`, `@medusajs/event-bus-local`)
- **Session Store:** Redis or DynamoDB (`connect-redis`, `connect-dynamodb`)
- **File Storage:** Local or S3 (`@medusajs/file-local`, `@medusajs/file-s3`)
- **Payments:** Stripe (`@medusajs/payment-stripe`)
- **Notifications:** SendGrid (`@medusajs/notification-sendgrid`)
- **Auth Providers:** Email/Password, GitHub, Google (`@medusajs/auth-*`)
- **Analytics:** PostHog (`posthog-node`)

## Constraints

- Node.js 20+ required (declared in `engines` field of `@medusajs/medusa`)
- TypeScript decorators (`experimentalDecorators`, `emitDecoratorMetadata`) required
- PostgreSQL required for production; in-memory adapters available for testing
- Module system: Node16 — `.js` extension required in relative imports within compiled output
