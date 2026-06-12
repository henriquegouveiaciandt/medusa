# Project Structure

**Last updated:** 2026-06-11

## Overview

Medusa is a **feature-module monorepo**. Business capabilities are isolated into independently versioned packages ("modules"). A thin core framework wires them together via a dependency-injection container and a workflow orchestration engine. The admin dashboard is a separate React SPA package.

## Top-Level Layout

```
medusa/
├── packages/
│   ├── medusa/              # Main application package — HTTP server, API routes, loaders
│   ├── core/                # Core runtime packages
│   │   ├── framework/       # HTTP, DI, DB, workflow & module runtime
│   │   ├── types/           # Shared TypeScript DTOs and interfaces
│   │   ├── utils/           # Common utilities, decorators, error types
│   │   ├── workflows-sdk/   # Workflow composition DSL (createWorkflow/createStep)
│   │   ├── core-flows/      # Pre-built commerce workflows and steps
│   │   ├── modules-sdk/     # Module scaffolding helpers
│   │   ├── orchestration/   # Long-running transaction orchestration
│   │   └── js-sdk/          # Client-side JS SDK
│   ├── modules/             # 30+ commerce feature modules
│   │   ├── product/
│   │   ├── order/
│   │   ├── cart/
│   │   ├── payment/
│   │   ├── ... (25+ more)
│   │   └── providers/       # Provider implementations (Stripe, S3, SendGrid, etc.)
│   ├── admin/               # Admin UI packages
│   │   ├── dashboard/       # React admin SPA
│   │   ├── admin-bundler/   # Vite plugin for bundling admin extensions
│   │   └── admin-vite-plugin/ # Vite plugin for route/widget injection
│   ├── design-system/       # Shared UI component library (Storybook)
│   ├── cli/                 # CLI tools
│   │   ├── medusa-cli/      # Main `medusa` CLI
│   │   ├── create-medusa-app/ # Project scaffolding
│   │   └── oas/             # OpenAPI spec generator
│   ├── deps/                # Pinned re-exports of third-party deps
│   ├── eslint-plugin/       # Custom ESLint rules
│   └── medusa-test-utils/   # Shared test utilities
├── integration-tests/       # Full-stack integration tests
│   ├── http/                # HTTP endpoint tests (real server + DB)
│   ├── api/                 # API-level tests
│   └── modules/             # Cross-module integration tests
├── www/                     # Documentation site source
└── scripts/                 # Build and release automation scripts
```

## Module Internal Structure

Every commerce module under `packages/modules/<name>/src/` follows the same layout:

```
src/
├── models/         # DML entity definitions (model.define(...))
├── services/       # Module service class extending MedusaService
├── repositories/   # Data access layer (MikroORM repositories)
├── migrations/     # Database migration files
├── types/          # Module-local DTO and type definitions
├── schema/         # GraphQL schema for module entity linking
├── utils/          # Module-internal utilities
├── joiner-config.ts  # Module link/join configuration
└── index.ts          # Module export entry point
```

## API Route Structure

Routes live under `packages/medusa/src/api/`:

```
api/
├── admin/           # Admin API (authenticated staff routes)
│   ├── <resource>/
│   │   ├── route.ts         # GET/POST handlers for /admin/<resource>
│   │   ├── [id]/
│   │   │   └── route.ts     # GET/POST/DELETE handlers for /admin/<resource>/:id
│   │   ├── middlewares.ts   # Zod validators + policy middleware declarations
│   │   ├── query-config.ts  # Allowed fields and pagination defaults
│   │   └── validators.ts    # Zod schemas for request bodies and query params
├── store/           # Store API (customer-facing routes)
├── auth/            # Authentication routes (JWT issuance, refresh)
├── hooks/           # Webhook routes
└── middlewares.ts   # Global middleware registration
```

## Core Flows Structure

Workflows under `packages/core/core-flows/src/` are organised by domain:

```
src/
├── <domain>/        # e.g., order/, product/, cart/, payment/
│   ├── steps/       # Individual createStep() definitions
│   └── workflows/   # createWorkflow() compositions
└── common/          # Shared steps (useQueryGraphStep, removeRemoteLinkStep, etc.)
```

## Admin Dashboard Structure

`packages/admin/dashboard/src/`:

```
src/
├── components/      # Shared UI components
├── routes/          # Page-level route components (feature-first)
├── hooks/           # Custom React hooks (data fetching, forms)
├── providers/       # React context providers
├── lib/             # Client utilities (SDK wrappers, formatters)
├── i18n/            # i18next configuration and translation files
└── assets/          # Static assets (icons, images)
```

## File Naming Conventions

- **TypeScript source files:** `kebab-case.ts` (`order-module-service.ts`, `delete-promotions.ts`)
- **Test files:** `<name>.spec.ts` (Jest) or `<name>.test.ts` (Jest/Vitest)
- **React components:** `kebab-case.tsx` (`product-list.tsx`)
- **Model files:** `kebab-case.ts` matching the entity name (`product-category.ts`)
- **Test directories:** `__tests__/` alongside the source directory they test
- **Fixture directories:** `__fixtures__/` for test setup data

## Import Patterns

Each package uses TypeScript path aliases configured in its `tsconfig.json`:

| Alias | Resolves to |
|-------|-------------|
| `@models` | `src/models/` |
| `@services` | `src/services/` |
| `@repositories` | `src/repositories/` |
| `@types` | `src/types/` |
| `@utils` | `src/utils/` |

Cross-package imports always use the published package name (e.g., `@medusajs/framework/utils`), never relative paths across package boundaries.

## Configuration Files

| File | Purpose |
|------|---------|
| `package.json` (root) | Workspace definition, global devDependencies, yarn resolutions |
| `_tsconfig.base.json` | Shared TypeScript compiler options (ES2021, Node16, decorators) |
| `jest.config.js` (root) | Jest project discovery across all packages |
| `turbo.json` | Turborepo pipeline config (build/test task graph) |
| `.prettierrc` | Code formatting rules |
| `.eslintrc.js` | ESLint rules (google + prettier + typescript-eslint) |
| `.yarnrc.yml` | Yarn 3 configuration (node-modules linker) |
| `define_jest_config.js` | Helper to generate per-package jest.config.js |
