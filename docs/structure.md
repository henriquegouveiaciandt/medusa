# Project Structure

**Last updated:** 2026-06-11

## Overview

Medusa is a Yarn 3 monorepo organized into domain-specific packages. The backend follows a **modular architecture**: each commerce domain (product, order, cart, etc.) lives in its own package with independent service, model, and type layers. The HTTP layer in `packages/medusa` wires modules together via workflow compositions. The admin frontend is a separate React application.

## Directory Layout

```
medusa/
├── packages/
│   ├── medusa/                  # Main server package (entry point, API routes)
│   │   └── src/
│   │       ├── api/             # Express route handlers (admin/, store/, auth/, hooks/)
│   │       ├── loaders/         # Bootstrap loaders (modules, plugins, APIs)
│   │       ├── subscribers/     # Event subscribers
│   │       ├── jobs/            # Scheduled jobs
│   │       └── commands/        # CLI commands
│   ├── core/
│   │   ├── framework/           # Core runtime: HTTP, DI container, config, middleware
│   │   ├── types/               # Shared TypeScript type definitions and DTOs
│   │   ├── utils/               # Shared utilities (errors, decorators, DML, helpers)
│   │   ├── workflows-sdk/       # createStep / createWorkflow primitives
│   │   ├── core-flows/          # Pre-built workflow and step implementations
│   │   ├── modules-sdk/         # Module scaffolding helpers
│   │   └── orchestration/       # Distributed transaction orchestration
│   ├── modules/
│   │   ├── product/             # Product module
│   │   ├── order/               # Order module
│   │   ├── cart/                # Cart module
│   │   ├── payment/             # Payment module
│   │   ├── inventory/           # Inventory module
│   │   ├── pricing/             # Pricing module
│   │   ├── promotion/           # Promotions module
│   │   ├── customer/            # Customer module
│   │   ├── auth/                # Authentication module
│   │   ├── fulfillment/         # Fulfillment module
│   │   ├── region/              # Regions module
│   │   ├── ...                  # 20+ more commerce modules
│   │   └── providers/           # Provider implementations (auth, payment, file, etc.)
│   ├── admin/
│   │   ├── dashboard/           # React admin SPA (Vite, TanStack Query, React Router)
│   │   ├── admin-vite-plugin/   # Vite plugin for admin extension injection
│   │   └── admin-shared/        # Shared types between dashboard and plugins
│   ├── design-system/
│   │   └── ui/                  # @medusajs/ui component library (Radix + Tailwind)
│   ├── cli/
│   │   ├── medusa-cli/          # `medusa` CLI tool
│   │   └── oas/                 # OpenAPI spec generation tools
│   ├── medusa-test-utils/       # Testing utilities (DB setup, integration runner)
│   └── plugins/                 # First-party plugin examples
├── integration-tests/
│   ├── http/                    # Full HTTP API integration tests (medusaIntegrationTestRunner)
│   ├── modules/                 # Cross-module integration tests
│   └── api/                     # API contract tests
├── www/                         # Documentation site (Next.js)
├── scripts/                     # Build, release, and CI scripts
├── .github/workflows/           # GitHub Actions CI/CD
├── turbo.json                   # Turbo pipeline config
├── jest.config.js               # Root Jest config (discovers per-package configs)
├── _tsconfig.base.json          # Shared TypeScript compiler options
└── .prettierrc                  # Shared Prettier config
```

## Module Internal Structure

Each commerce module under `packages/modules/<name>/` follows a consistent layout:

```
packages/modules/<name>/
├── src/
│   ├── models/          # DML entity definitions (model.define())
│   ├── services/        # Module service class (extends MedusaService)
│   │   └── __tests__/   # Unit tests for the service
│   ├── repositories/    # Optional custom repository overrides
│   ├── types/           # Internal DTO types (@types alias)
│   ├── migrations/      # MikroORM database migrations
│   ├── schema/          # GraphQL/query schema definitions
│   ├── joiner-config.ts # Module federation join configuration
│   └── index.ts         # Module manifest (service, models, migrations)
├── integration-tests/
│   └── __tests__/       # Package-level integration tests
├── tsconfig.json        # Extends _tsconfig.base.json, defines path aliases
└── package.json
```

### Path Aliases (per-module tsconfig)

| Alias | Resolves To |
|-------|-------------|
| `@models` | `./src/models` |
| `@services` | `./src/services` |
| `@repositories` | `./src/repositories` |
| `@types` | `./src/types` |
| `@utils` | `./src/utils` |

## Core Flows Structure

```
packages/core/core-flows/src/
├── <domain>/
│   ├── steps/          # Individual step implementations
│   │   └── index.ts    # Barrel export
│   └── workflows/      # Workflow compositions
│       └── index.ts    # Barrel export
└── common/             # Shared steps (useQueryGraphStep, removeRemoteLinkStep, etc.)
```

## Admin Dashboard Structure

```
packages/admin/dashboard/src/
├── routes/              # File-system-based React Router routes
├── components/          # Reusable UI components
│   ├── common/          # Generic components (DataTable, Badge, etc.)
│   └── domain/          # Domain-specific components (ProductForm, etc.)
├── hooks/               # Custom React hooks (TanStack Query wrappers)
├── providers/           # React context providers
├── lib/                 # Client utilities and query-key factories
├── i18n/                # Translation files (en.json, etc.)
└── utils/               # Frontend utility functions
```

## File Naming Conventions

- **TypeScript files:** `kebab-case.ts` (e.g., `order-module-service.ts`, `delete-promotions.ts`)
- **Test files:** `kebab-case.spec.ts` (co-located with source or in `__tests__/`)
- **React components:** `kebab-case.tsx` (e.g., `order-table.tsx`)
- **Route files:** `route.ts` (named export per HTTP method: `GET`, `POST`, `DELETE`, etc.)
- **Middleware files:** `middlewares.ts` per route group
- **Index barrel exports:** `index.ts` re-exporting public API

## Import Patterns

- **Framework imports:** Always from `@medusajs/framework/utils`, `@medusajs/framework/types`, `@medusajs/framework/http`, `@medusajs/framework/workflows-sdk`
- **Cross-module:** `@medusajs/core-flows` for pre-built workflows
- **Within module:** Use path aliases (`@models`, `@types`, `@services`, `@utils`, `@repositories`)
- **No relative `../../../`** beyond module boundaries — use package imports
- **Barrel pattern:** `export * from` in `index.ts` files for public APIs

## Configuration Files

| File | Purpose |
|------|---------|
| `_tsconfig.base.json` | Shared TS compiler options (extended by all packages) |
| `.prettierrc` | Prettier formatting rules |
| `.eslintrc.js` | ESLint rules (Google style + Prettier + TS ESLint) |
| `jest.config.js` | Root Jest config (discovers per-package `jest.config.js`) |
| `turbo.json` | Build pipeline dependencies |
| `.yarnrc.yml` | Yarn 3 configuration (node-modules linker) |
| `package.json` | Workspace definitions, root scripts, lint-staged |
