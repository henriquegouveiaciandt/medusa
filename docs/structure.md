# Project Structure

**Last updated:** 2026-06-11

## Overview

Medusa uses a **modular monorepo** architecture. Each commerce capability (product, order, cart, payment, etc.) lives in an independent package (`packages/modules/`). The core runtime (`packages/core/framework/`) wires modules together through a dependency injection container and a link-graph system. API routes (`packages/medusa/src/api/`) delegate to composable workflows (`packages/core/core-flows/`), not directly to services.

## Top-Level Directory Layout

```
medusa/
├── packages/
│   ├── medusa/              # Main server — HTTP entry point, routes, loaders
│   ├── core/                # Framework packages (runtime, types, utils, workflows)
│   │   ├── framework/       # IoC container, HTTP layer, DB connection, config
│   │   ├── types/           # Shared TypeScript type definitions and DTOs
│   │   ├── utils/           # Shared utility functions and decorators
│   │   ├── workflows-sdk/   # Workflow/step composition primitives
│   │   ├── core-flows/      # Pre-built workflow implementations
│   │   ├── modules-sdk/     # Module development helpers
│   │   ├── orchestration/   # Workflow orchestration engine
│   │   └── js-sdk/          # Typed HTTP client for storefronts/frontends
│   ├── modules/             # 30+ independent commerce modules
│   │   ├── order/, cart/, product/, payment/, customer/, ...
│   │   └── providers/       # Payment, notification, file, auth providers
│   ├── admin/
│   │   ├── dashboard/       # React admin SPA (Vite + Tailwind)
│   │   └── ...              # Admin bundler and shared admin packages
│   ├── cli/                 # CLI tools and OAS generation
│   ├── design-system/       # Shared UI component library (@medusajs/ui)
│   ├── plugins/             # First-party plugins
│   └── medusa-test-utils/   # Shared test runners and fixtures
├── integration-tests/
│   ├── http/                # Full-stack HTTP endpoint tests
│   ├── modules/             # Cross-module integration tests
│   ├── api/                 # API-level integration tests
│   ├── helpers/             # Shared test setup utilities
│   └── factories/           # Test data factories
├── www/                     # Documentation site (not shipped in npm)
├── scripts/                 # Build and CI utility scripts
├── .github/                 # GitHub Actions CI workflows
└── .changeset/              # Changeset files for versioning
```

## Module Structure (packages/modules/\<name\>/)

Each module follows this internal layout:

```
packages/modules/<name>/
├── src/
│   ├── models/              # DML entity definitions (model.define())
│   ├── services/            # Module service (extends MedusaService)
│   ├── migrations/          # MikroORM database migrations
│   ├── repositories/        # Data access layer (optional, auto-generated)
│   ├── types/               # Module-local DTO and type overrides
│   ├── utils/               # Module-local helpers
│   ├── joiner-config.ts     # Module link/join configuration
│   └── index.ts             # Module registration entry point
├── integration-tests/
│   └── __tests__/           # Module integration tests (Jest)
├── package.json
└── tsconfig.json
```

## Core Flows Structure (packages/core/core-flows/src/)

```
core-flows/src/
├── <domain>/                # One directory per domain (order, product, cart, …)
│   ├── steps/               # Atomic createStep() definitions
│   ├── workflows/           # createWorkflow() compositions
│   └── utils/               # Validation helpers, shared transforms
└── common/                  # Cross-cutting steps (useQueryGraphStep, emitEventStep)
```

## API Routes Structure (packages/medusa/src/api/)

```
api/
├── admin/                   # Admin API (/admin/*)
│   └── <resource>/          # e.g. orders/, products/, customers/
│       ├── route.ts         # GET/POST handlers (top-level collection)
│       ├── [id]/            # Dynamic segment routes
│       │   └── route.ts     # GET/POST/DELETE on single resource
│       ├── validators.ts    # Zod schemas for request bodies/params
│       ├── query-config.ts  # Default fields, pagination defaults
│       └── middlewares.ts   # Per-resource middleware declarations
├── store/                   # Store API (/store/*)
├── auth/                    # Auth routes (/auth/*)
├── hooks/                   # Webhook routes
├── utils/                   # Shared validators (createFindParams, etc.)
└── middlewares.ts            # Global middleware registration
```

## Admin Dashboard Structure (packages/admin/dashboard/src/)

```
src/
├── routes/                  # Page components (mirrors URL structure)
│   └── <domain>/            # e.g. orders/, products/
│       └── <page>/          # e.g. order-list/, order-detail/
│           └── components/  # Page-local components
├── hooks/
│   ├── api/                 # TanStack Query hooks per domain
│   └── table/               # Table filter/column/query hooks
├── components/              # Shared reusable UI components
├── providers/               # React context providers
├── lib/                     # SDK client, query client, utilities
├── i18n/                    # Translation files (locales/)
└── utils/                   # Frontend utility functions
```

## File Naming Conventions

- **All TypeScript/JavaScript files:** `kebab-case.ts` (e.g., `order-module-service.ts`, `create-order.ts`)
- **React components:** `kebab-case.tsx` (e.g., `order-list-table.tsx`)
- **Test files:** `*.spec.ts` (unit and integration); `*.test.ts` (rare)
- **Model files:** singular noun in kebab-case (e.g., `order.ts`, `line-item.ts`)
- **Directories:** `kebab-case/` always

## Path Aliases (per-module tsconfig.json)

Inside module packages, these aliases are common:

| Alias | Resolves to |
|-------|-------------|
| `@models` | `src/models/` |
| `@services` | `src/services/` |
| `@repositories` | `src/repositories/` |
| `@types` | `src/types/` |
| `@utils` | `src/utils/` |

Framework packages are imported by package name, never by relative path across packages:
- `@medusajs/framework/utils` — decorators, MedusaError, Modules enum
- `@medusajs/framework/types` — shared DTOs and interfaces
- `@medusajs/framework/workflows-sdk` — createStep, createWorkflow, transform
- `@medusajs/framework/http` — request/response types, AuthenticatedMedusaRequest
- `@medusajs/core-flows` — pre-built workflow functions

## Configuration Files

| File | Purpose |
|------|---------|
| `package.json` (root) | Workspace definition, root dev dependencies |
| `turbo.json` | Turborepo pipeline task definitions |
| `_tsconfig.base.json` | Shared TypeScript compiler options (extended by all packages) |
| `.prettierrc` | Prettier code formatting config |
| `.eslintrc.js` | ESLint config (extends Google + TS + Prettier) |
| `.yarnrc.yml` | Yarn 3 configuration (node-modules linker) |
| `jest.config.js` | Root Jest project configuration |
| `define_jest_config.js` | Helper for per-package Jest config |
| `http-types.config.json` | HTTP types generation config |

## Architectural Invariants

- **No direct cross-module service calls** — modules communicate only through the workflow layer or the link/query graph
- **Workflows as the seam** — all business operations triggered from API routes run through a named `createWorkflow()`
- **Module isolation** — each module owns its DB schema; cross-module data is joined via `useQueryGraphStep()`
- **DI container per request** — `req.scope` is an Awilix scope; services are resolved at request time, never imported directly in routes
