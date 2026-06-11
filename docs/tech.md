# Tech Stack

**Last updated:** 2026-06-11

## Summary

Medusa is a TypeScript monorepo (Yarn 3 workspaces) providing a modular, headless commerce platform. The backend is an Express 4 HTTP server with 30+ independent commerce modules (product, order, cart, payment, fulfillment, etc.), each backed by MikroORM 6 with PostgreSQL. Asynchronous workflows are orchestrated via a custom saga engine (`@medusajs/orchestration`). The admin frontend is a React 18 single-page application bundled with Vite 5, served by the same Express process in production. Redis and BullMQ power optional event-bus and caching layers; the system also ships in-memory variants for both so PostgreSQL is the only mandatory external dependency.

---

## Languages

| Language   | Detected files | Notes |
|------------|---------------|-------|
| TypeScript | 7,247         | All backend and frontend source; target ES2021, module Node16 |
| TSX        | 3,093         | React admin dashboard components |
| JavaScript | 677           | Config files, jest.config.js, legacy helpers |
| YAML       | 1,582         | GitHub Actions workflows, config stubs |

**TypeScript version:** `^5.6.2` (root `devDependencies`); admin dashboard pins `5.9.3`

---

## Frameworks

| Layer     | Framework / Library       | Version   | Evidence |
|-----------|--------------------------|-----------|----------|
| HTTP server | Express                | `^4.21.0` | `packages/medusa/package.json`, `packages/core/framework/package.json` |
| Admin UI  | React                    | `^18.3.1` | `packages/admin/dashboard/package.json` |
| Admin build | Vite                   | `^5.4.21` | `packages/admin/admin-vite-plugin/package.json` |
| Admin routing | React Router DOM     | `^6.30.4` | `packages/admin/dashboard/package.json` |
| Admin data fetching | TanStack Query | `5.64.2`  | `packages/admin/dashboard/package.json` |

---

## Runtime Dependencies

### Core backend (`@medusajs/medusa` + `@medusajs/framework`)

| Library | Version | Purpose | Where used |
|---------|---------|---------|-----------|
| `express` | `^4.21.0` | HTTP server | `packages/medusa/package.json`, `packages/core/framework/package.json` |
| `@mikro-orm/core` | `6.6.14` | ORM core | `packages/deps/package.json` |
| `@mikro-orm/postgresql` | `6.6.14` | PostgreSQL driver adapter | `packages/deps/package.json` |
| `@mikro-orm/knex` | `6.6.14` | Query builder layer | `packages/deps/package.json` |
| `@mikro-orm/migrations` | `6.6.14` | Schema migrations | `packages/deps/package.json` |
| `pg` | `^8.16.3` | Raw PostgreSQL client | `packages/deps/package.json` |
| `awilix` | `^8.0.1` | IoC container | `packages/deps/package.json` |
| `zod` | `4.2.0` | Request/schema validation | `packages/deps/package.json` |
| `zod-validation-error` | `5.0.0` | Zod error formatting | `packages/core/framework/package.json` |
| `jsonwebtoken` | `^9.0.2` | JWT authentication | `packages/medusa/package.json`, `packages/core/framework/package.json` |
| `express-session` | `^1.17.3` | Session-based auth | `packages/core/framework/package.json` |
| `connect-redis` | `5.2.0` | Redis session store | `packages/core/framework/package.json` |
| `ioredis` | `^5.4.1` | Redis client | `packages/core/framework/package.json`, `packages/modules/cache-redis/package.json` |
| `bullmq` | `5.13.0` | Redis-backed job queue (event bus) | `packages/modules/event-bus-redis/package.json` |
| `cors` | `^2.8.5` | CORS middleware | `packages/core/framework/package.json` |
| `cookie-parser` | `^1.4.6` | Cookie parsing | `packages/core/framework/package.json` |
| `morgan` | `^1.9.1` | HTTP request logging | `packages/core/framework/package.json` |
| `compression` | `^1.8.0` | Response compression | `packages/medusa/package.json` |
| `multer` | `^2.0.2` | File upload handling | `packages/medusa/package.json` |
| `express-session` | `^1.17.3` | Session management | `packages/core/framework/package.json` |
| `connect-dynamodb` | `^3.0.5` | DynamoDB session store | `packages/core/framework/package.json` |
| `path-to-regexp` | `^8.2.0` | Route pattern matching | `packages/core/framework/package.json` |
| `ulid` | `^2.3.0` | ULID ID generation | `packages/core/orchestration/package.json`, `packages/core/workflows-sdk/package.json` |
| `bignumber.js` | `^9.1.2` | Arbitrary-precision arithmetic | `packages/core/utils/package.json` |
| `dotenv` | `^16.4.5` | Environment variable loading | `packages/core/utils/package.json` |
| `dotenv-expand` | `^11.0.6` | `.env` variable expansion | `packages/core/utils/package.json` |
| `graphql` | `^16.9.0` | GraphQL schema (used by codegen) | `packages/core/utils/package.json` |
| `node-schedule` | `^2.1.1` | Cron job scheduling | `packages/medusa/package.json` |
| `slugify` | `^1.6.6` | Slug generation | `packages/medusa/package.json` |
| `winston` | (CLI only) | Logging (CLI utility) | `packages/cli/create-medusa-app/src/utils/logger.ts:10` |
| `chokidar` | `^4.0.3` | File watching (HMR dev server) | `packages/medusa/package.json` |

### OpenTelemetry (observability)

| Library | Version | Purpose |
|---------|---------|---------|
| `@opentelemetry/api` | `^1.9.0` | OTel API | `packages/deps/package.json` |
| `@opentelemetry/sdk-node` | `^0.218.0` | OTel Node SDK | `packages/deps/package.json` |
| `@opentelemetry/sdk-trace-node` | `^2.0.0` | Trace exporter | `packages/deps/package.json` |
| `@opentelemetry/instrumentation-pg` | `^0.52.0` | PostgreSQL tracing | `packages/deps/package.json` |

### Admin dashboard (`@medusajs/dashboard`)

| Library | Version | Purpose |
|---------|---------|---------|
| `react` | `^18.3.1` | UI framework | `packages/admin/dashboard/package.json` |
| `react-dom` | `^18.3.1` | DOM rendering | `packages/admin/dashboard/package.json` |
| `react-router-dom` | `^6.30.4` | Client routing | `packages/admin/dashboard/package.json` |
| `@tanstack/react-query` | `5.64.2` | Server state / data fetching | `packages/admin/dashboard/package.json` |
| `@tanstack/react-table` | `8.20.5` | Headless data tables | `packages/admin/dashboard/package.json` |
| `react-hook-form` | `7.49.1` | Form management | `packages/admin/dashboard/package.json` |
| `radix-ui` | `1.1.2` | Accessible UI primitives | `packages/admin/dashboard/package.json` |
| `react-i18next` | `13.5.0` | Internationalization | `packages/admin/dashboard/package.json` |

---

## Dev Dependencies

| Tool | Version | Purpose |
|------|---------|---------|
| `typescript` | `^5.6.2` | Type checking and compilation |
| `jest` | `^29.7.0` | Backend unit and integration testing |
| `vitest` | `^3.0.5` | Frontend (admin) unit testing |
| `@swc/jest` | `^0.2.36` | SWC-based fast Jest transformer |
| `eslint` | `^8.40.0` | Linting |
| `prettier` | (via root config) | Code formatting |
| `@faker-js/faker` | `^9.2.0` | Test data generation |
| `@testing-library/react` | `^14.0.0` | React component testing |
| `@testing-library/jest-dom` | `^5.16.5` | DOM assertion matchers |
| `@storybook/react` | `^8.3.5` | Component development (design system) |
| `changesets` | (via GitHub Actions) | Versioning and release management |

---

## Build & Tooling

| Category | Tool | Version | Config file |
|----------|------|---------|-------------|
| Package manager | Yarn | 3.2.1 | `.yarnrc.yml` → `.yarn/releases/yarn-3.2.1.cjs` |
| Workspace linker | node-modules | — | `.yarnrc.yml` (`nodeLinker: node-modules`) |
| TypeScript compiler | tsc | `^5.6.2` | `_tsconfig.base.json` (root), extended per package |
| Frontend bundler | Vite | `^5.4.21` | `packages/admin/admin-vite-plugin/package.json` |
| Backend bundler | tsc (no bundler) | — | Per-package `tsconfig.json` → `dist/` |
| Test runner (backend) | Jest | `^29.7.0` | `jest.config.js` (root), per-package `jest.config.js` |
| Test runner (frontend) | Vitest | `^3.0.5` | Root `package.json` |
| Linter | ESLint | `^8.40.0` | `.eslintrc.js` |
| Formatter | Prettier | (root config) | `.prettierrc` |
| Release management | Changesets | — | `.github/workflows/release.yml` |
| CI/CD | GitHub Actions | — | `.github/workflows/` (35+ workflow files) |

---

## Runtime Environment

- **Node.js:** `>=20` (enforced in `packages/medusa/package.json` `engines` field)
- **CI/CD:** GitHub Actions — workflows for release, test, OAS generation, docs, PR review automation (`.github/workflows/`)
- **No Dockerfile or Docker Compose detected** in the repository root. Docker setup is left to the deployer.
- **Session stores:** Redis (`connect-redis`) or DynamoDB (`connect-dynamodb`) for production; default in-memory for development.

---

## External Services

| Service | Usage | Modules/packages |
|---------|-------|-----------------|
| **PostgreSQL** | Primary data store (required) | All modules via `@mikro-orm/postgresql` + `pg` (`packages/deps/package.json`) |
| **Redis** | Optional: event bus queue, cache, session store, locking | `packages/modules/event-bus-redis/`, `packages/modules/cache-redis/`, `packages/core/framework/` (connect-redis) |
| **AWS S3** | Optional: file storage | `packages/modules/providers/file-s3/` (`@medusajs/file-s3 2.15.5`) |
| **AWS DynamoDB** | Optional: session store | `packages/core/framework/package.json` (connect-dynamodb) |
| **SendGrid** | Optional: notification / email | `packages/modules/providers/notification-sendgrid/` (`@medusajs/notification-sendgrid 2.15.5`) |
| **Stripe** | Optional: payment provider | `packages/modules/providers/payment-stripe/` (`@medusajs/payment-stripe 2.15.5`) |
| **GitHub OAuth** | Optional: auth provider | `packages/modules/providers/auth-github/` (`@medusajs/auth-github 2.15.5`) |
| **Google OAuth** | Optional: auth provider | `packages/modules/providers/auth-google/` (`@medusajs/auth-google 2.15.5`) |
| **OpenTelemetry collector** | Optional: distributed tracing | `packages/deps/package.json` (OTel SDK) |
