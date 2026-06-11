# Tech Stack

## Language & Runtime

- **TypeScript** — target ES2021, module Node16, strict null checks, experimental decorators enabled
- **Node.js** — runtime for all backend packages
- **Package manager**: Yarn 3.2.1 (node-modules linker)

## Backend Framework

- **Express** `^4.21.0` — HTTP server in `packages/core/framework/`
- **express-session** `^1.17.3` — session management
- **Awilix** `^8.0.1` — IoC/DI container (`packages/deps/package.json`)
- **MikroORM** `6.6.14` — ORM for all modules (`@mikro-orm/core`, `@mikro-orm/postgresql`, `@mikro-orm/knex`, `@mikro-orm/migrations`)
- **PostgreSQL** client: `pg ^8.16.3`

## Frontend (Admin Dashboard)

- **React** `^18.3.1`
- **React Router DOM** `^6.30.4`
- **TanStack Query** `5.64.2` (`@tanstack/react-query`)
- **TanStack Table** `8.20.5` (`@tanstack/react-table`)
- **TanStack Virtual** `^3.8.3`
- **React Hook Form** `7.49.1`
- **Radix UI** `1.1.2` (primitives), `@radix-ui/react-dialog 1.1.4`, etc.
- **Tailwind CSS** (via `prettier-plugin-tailwindcss` in `packages/admin/dashboard/src/` and `packages/design-system/ui/src/`)
- **i18next** `23.7.11` + `i18next-browser-languagedetector 7.2.0` + `react-i18next` (via `initReactI18next`)

## Validation

- **Zod** `4.2.0` — request validation in routes and middleware (`packages/deps/package.json`, `packages/admin/dashboard/package.json`)
- **zod-validation-error** `5.0.0` — error formatting in framework

## Messaging / Queuing

- **BullMQ** `5.13.0` — job queues for event bus and workflow engine Redis modules
- **ioredis** `^5.4.1` — Redis client for cache, event bus, and workflow engine modules

## Build Tools

- **SWC** (`@swc/core ^1.7.28`, `@swc/jest ^0.2.36`) — TypeScript transpilation in tests
- **Vite** — bundler for admin dashboard (via `@medusajs/admin-vite-plugin 2.15.5`)
- **Rollup** (via `@rollup/plugin-node-resolve ^15.1.0`, `@rollup/plugin-replace ^5.0.2`) — package builds

## Testing

- **Jest** `29.7.0` — backend/core unit and integration tests
- **Vitest** — admin dashboard tests (`import { describe, expect, it } from "vitest"`)
- **@testing-library/react** `^14.0.0`, **@testing-library/dom** `^9.3.1`, **@testing-library/user-event** `^14.4.3`
- **@faker-js/faker** `^9.2.0` — test data generation

## Observability

- **OpenTelemetry** — `@opentelemetry/api ^1.9.0`, `@opentelemetry/sdk-node ^0.218.0`, `@opentelemetry/instrumentation-pg ^0.52.0`

## Monorepo Tooling

- **Yarn workspaces** — multi-package monorepo
- **Storybook** `^8.3.5` — component development for design system

## Medusa Version

- Main package `@medusajs/medusa`: `2.15.5`
- All internal packages use the same `2.15.5` version
