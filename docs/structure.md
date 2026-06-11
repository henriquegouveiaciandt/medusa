# Project Structure

**Last updated:** 2026-06-11

## Overview

Medusa is a **modular monorepo** using a domain-driven, module-first architecture. Commerce functionality is split into isolated modules (`packages/modules/`), each with its own service, models, and repository layers. Business logic flows are composed using the Workflow SDK (`packages/core/workflows-sdk`). The framework package provides the runtime container, HTTP layer, and dependency injection.

## Directory Layout

```
medusa/
├── packages/
│   ├── medusa/               # Main application package (HTTP entry point)
│   │   └── src/
│   │       ├── api/          # Route handlers, middlewares, validators
│   │       │   ├── admin/    # Admin API routes (/admin/*)
│   │       │   ├── store/    # Store API routes (/store/*)
│   │       │   └── auth/     # Auth routes (/auth/*)
│   │       ├── subscribers/  # Domain event subscribers
│   │       ├── jobs/         # Scheduled jobs
│   │       └── loaders/      # App bootstrap loaders
│   │
│   ├── core/
│   │   ├── framework/        # Core runtime, HTTP, DI container, DB connection
│   │   ├── types/            # Shared TypeScript interfaces and DTOs
│   │   ├── utils/            # Shared utility functions and decorators
│   │   ├── workflows-sdk/    # Workflow/step composition primitives
│   │   ├── core-flows/       # Predefined business workflows and steps
│   │   ├── modules-sdk/      # Module development utilities
│   │   ├── orchestration/    # Workflow execution engine
│   │   └── js-sdk/           # JavaScript SDK for API consumers
│   │
│   ├── modules/              # 30+ standalone commerce modules
│   │   ├── order/            # Order management
│   │   ├── cart/             # Cart management
│   │   ├── product/          # Product catalog
│   │   ├── payment/          # Payment processing
│   │   ├── inventory/        # Inventory management
│   │   ├── pricing/          # Price lists and rules
│   │   ├── promotion/        # Discounts and promotions
│   │   ├── customer/         # Customer accounts
│   │   ├── fulfillment/      # Order fulfillment
│   │   ├── auth/             # Authentication
│   │   ├── ...               # 20+ additional modules
│   │   └── providers/        # Provider implementations (Stripe, S3, etc.)
│   │
│   ├── admin/
│   │   └── dashboard/        # React admin SPA
│   │       └── src/
│   │           ├── routes/   # Page-level route components (feature-first)
│   │           ├── components/  # Shared UI components
│   │           ├── hooks/    # API and utility hooks
│   │           ├── providers/ # React context providers
│   │           ├── lib/      # Utility libraries
│   │           └── i18n/     # Translations
│   │
│   ├── cli/                  # CLI tools and OAS generation
│   ├── design-system/        # @medusajs/ui component library
│   ├── deps/                 # Vendored dependencies (MikroORM, OpenTelemetry)
│   └── plugins/              # Official plugins
│
├── integration-tests/        # Full-stack integration tests
│   ├── http/                 # HTTP API integration tests
│   ├── modules/              # Module-level integration tests
│   ├── api/                  # API-focused tests
│   ├── helpers/              # Shared test helpers
│   ├── factories/            # Test data factories
│   └── environment-helpers/  # DB/server setup
│
├── www/                      # Documentation website source
├── scripts/                  # Build and CI scripts
├── .github/workflows/        # GitHub Actions CI pipelines
└── .changeset/               # Changeset files for versioning
```

## Module Organization

Each commerce module follows a consistent internal structure:

```
packages/modules/<module-name>/
├── src/
│   ├── models/         # MikroORM entity definitions (using model.define())
│   ├── services/       # Module service (extends MedusaService)
│   ├── repositories/   # Data access layer
│   ├── types/          # Module-specific DTOs and type aliases
│   ├── migrations/     # MikroORM migration files
│   ├── schema/         # GraphQL schema (for Query graph linking)
│   ├── utils/          # Module-specific utility functions
│   ├── joiner-config.ts  # Module link configuration
│   └── index.ts        # Module entry point
├── integration-tests/  # Module-level integration tests
├── jest.config.js      # Jest configuration with path aliases
└── package.json
```

## Core Flows Organization

Predefined business workflows are organized by domain under `packages/core/core-flows/src/`:

```
core-flows/src/
├── <domain>/
│   ├── steps/          # Individual workflow steps
│   ├── workflows/      # Composed workflows using steps
│   └── index.ts
├── common/             # Cross-domain shared steps (useQueryGraphStep, emitEventStep)
└── index.ts            # Barrel exports
```

## Admin Dashboard Organization

The admin uses a **feature-first** (route-first) structure:

```
dashboard/src/
├── routes/
│   └── <feature>/               # e.g., orders/, products/
│       ├── <feature>-list/      # List page
│       ├── <feature>-detail/    # Detail/show page
│       └── <feature>-<action>/  # Action drawer/modal
├── components/
│   ├── common/                  # Generic reusable components
│   ├── forms/                   # Shared form components
│   ├── layout/                  # Layout components
│   ├── modals/                  # Modal/drawer wrappers
│   └── table/                   # Data table primitives
└── hooks/
    ├── api/                     # TanStack Query hooks per resource
    └── table/                   # Table state hooks
```

## File Naming Conventions

- **TypeScript source files:** `kebab-case.ts` (`order-module-service.ts`)
- **React components:** `kebab-case.tsx` (`order-edit-email.tsx`)
- **Test files:** `kebab-case.spec.ts` or `kebab-case.test.ts`
- **Model files:** singular noun (`order.ts`, `line-item.ts`)
- **Migration files:** `Migration<timestamp>.ts`
- **Config files:** `jest.config.js`, `tsconfig.json` (conventional names)

## Import Patterns

**Path aliases** (configured per module in `jest.config.js` and `tsconfig.json`):

```typescript
import { Order } from "@models"          // → src/models/
import { OrderService } from "@services" // → src/services/
import { OrderRepository } from "@repositories"
import type { OrderTypes } from "@types"
import { formatOrder } from "@utils"
```

**Framework imports** always use package paths, not relative:

```typescript
import { MedusaService, InjectManager } from "@medusajs/framework/utils"
import type { Context, IOrderModuleService } from "@medusajs/framework/types"
import { createWorkflow, WorkflowData } from "@medusajs/framework/workflows-sdk"
```

## Configuration Files

| File | Purpose |
|------|---------|
| `package.json` | Root workspace config, shared devDependencies |
| `_tsconfig.base.json` | Base TypeScript compiler options inherited by all packages |
| `jest.config.js` | Root Jest project discovery config |
| `define_jest_config.js` | Shared Jest config factory for all packages |
| `turbo.json` | Turbo pipeline task definitions |
| `.yarnrc.yml` | Yarn 3 configuration (nodeLinker, plugins) |
| `.eslintrc.js` | ESLint rules (Google config + Prettier) |
| `.prettierrc` | Prettier formatting rules |
| `http-types.config.json` | OpenAPI/HTTP types generation config |
