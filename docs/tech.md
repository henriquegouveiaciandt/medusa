# Technology Stack

**Last updated:** 2026-06-11

## Summary

Medusa is an open-source TypeScript commerce platform — a Node.js monorepo with 30+ modular commerce packages built on Express, MikroORM, and PostgreSQL.

## Languages

- **Primary Language:** TypeScript 5.6+
- **Secondary Languages:** JavaScript (config files, legacy scripts)

## Frameworks

### Backend

- **HTTP Server:** Express 4.21+
- **ORM:** MikroORM 6.6.14 (PostgreSQL driver via `@mikro-orm/postgresql`)
- **DI Container:** Awilix 8.0+
- **Build Orchestration:** Turborepo 1.6+

### Frontend (Admin Dashboard)

- **Main Framework:** React 18.3+
- **Router:** React Router DOM 6.30+
- **State / Data Fetching:** TanStack Query 5.64+
- **Tables:** TanStack Table 8.20+
- **Forms:** React Hook Form 7.49 + Zod 4.2 + `@hookform/resolvers`
- **UI Primitives:** Radix UI (via `radix-ui` 1.1.2 + individual `@radix-ui/*` packages)
- **Styling:** Tailwind CSS 3.4 + PostCSS + Autoprefixer
- **Internationalisation:** i18next 23 + react-i18next 13
- **Bundler:** Vite 5.4 / tsup 8.4

## Core Internal Packages

| Package | Version | Purpose |
|---------|---------|---------|
| `@medusajs/framework` | 2.15.5 | Core runtime — HTTP, DI, DB, workflows, config |
| `@medusajs/core-flows` | 2.15.5 | Pre-built commerce workflows |
| `@medusajs/workflows-sdk` | 2.15.5 | Workflow composition DSL |
| `@medusajs/modules-sdk` | 2.15.5 | Module scaffolding helpers |
| `@medusajs/types` | 2.15.5 | Shared TypeScript DTO/interface definitions |
| `@medusajs/utils` | 2.15.5 | Common utilities, decorators, error types |
| `@medusajs/deps` | 2.15.5 | Pinned re-exports of third-party deps (MikroORM, Zod, Awilix, pg, OpenTelemetry) |

## Major Runtime Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| `pg` | 8.16.3 | PostgreSQL client (pinned via resolution) |
| `zod` | 4.2.0 | Schema validation (pinned globally) |
| `jsonwebtoken` | 9.0+ | JWT auth token signing/verification |
| `ioredis` | 5.4+ | Redis client (caching, event bus, workflow engine) |
| `bignumber.js` | 9.1+ | Arbitrary-precision arithmetic for monetary values |
| `graphql` | 16.9+ | GraphQL schema for module linking queries |
| `ulid` | 2.3+ | ID generation |
| `express-session` | 1.17+ | Session management |
| `morgan` | 1.9+ | HTTP request logging |

## Development Dependencies

| Tool | Version | Purpose |
|------|---------|---------|
| Jest | 29.7 | Unit and package integration testing (backend) |
| Vitest | 3.0.5 | Unit testing (admin/frontend) |
| `@swc/jest` | 0.2.36 | Fast Jest transformer |
| Supertest | 7.1+ | HTTP integration testing |
| `@faker-js/faker` | 9.2+ | Test data generation |
| ESLint | 8.40 | Linting (`google` + `prettier` configs) |
| Prettier | 2.8.8 | Code formatting |
| `@typescript-eslint` | 6.19 | TypeScript-aware lint rules |
| `tsc-alias` | 1.8+ | Path alias resolution post-build |
| Rollup | 4.28+ | Module bundling for library packages |
| Storybook | 8.3 | UI component development (design system) |
| Chromatic | 6.20 | Visual regression testing |

## Build Tools

- **Package Manager:** Yarn 3.2.1 (node-modules linker)
- **Task Runner / Build Orchestrator:** Turborepo 1.6 (`turbo.json`)
- **Compiler:** TypeScript (`tsc`) with `_tsconfig.base.json` as base
- **Package Bundler (libraries):** Rollup + `rollup-plugin-esbuild`; tsup for dashboard
- **Changesets:** `@changesets/cli` for versioning and changelogs

## Runtime Environment

- **Node.js:** ≥20 (enforced via `engines` in all package.json files)
- **Database:** PostgreSQL 15+ (required)
- **Cache / Event Bus (optional):** Redis 7+
- **Observability:** OpenTelemetry SDK (`@opentelemetry/sdk-node` 0.218+, `instrumentation-pg`)

## External Services (Optional Providers)

| Category | Providers |
|----------|-----------|
| File storage | Local (`@medusajs/file-local`), S3 (`@medusajs/file-s3`) |
| Notifications | Local, SendGrid (`@medusajs/notification-sendgrid`) |
| Payment | Stripe (`@medusajs/payment-stripe`) |
| Auth | Email/password, GitHub, Google |
| Analytics | PostHog (`@medusajs/analytics-posthog`), Local |
| Workflow Engine | In-memory, Redis-backed |
| Locking | In-memory, PostgreSQL, Redis |
| Caching | In-memory, Redis |

## Constraints

- Node.js ≥20 is required in all packages.
- `zod` is pinned to `4.2.0` globally via root `resolutions` — do not use a different version.
- `pg` is pinned to `8.16.3` via root `resolutions`.
- `axios` is pinned to `^1.13.1` via root `resolutions` (security).
- The `@medusajs/deps` package is the single source of truth for MikroORM, Zod, Awilix, pg, and OpenTelemetry versions — import from it rather than directly from upstream packages.
