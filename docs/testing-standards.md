# Testing Standards

**Last updated:** 2026-06-11

## Testing Frameworks

| Scope | Framework | Notes |
|-------|-----------|-------|
| Backend unit tests | Jest 29.7 + `@swc/jest` | All packages under `packages/` |
| Backend integration tests (module) | Jest 29.7 + `moduleIntegrationTestRunner` | Real DB, per-module |
| Backend integration tests (HTTP) | Jest 29.7 + `medusaIntegrationTestRunner` | Real server + real DB |
| Frontend unit tests | Vitest 3.0.5 | Admin dashboard + vite-plugin packages |
| Test utilities | `@medusajs/test-utils` / `@medusajs/medusa-test-utils` | Shared runners, DB helpers |

## Test Organisation

```
packages/<name>/
└── src/
    └── <module>/
        └── __tests__/           # Unit tests alongside source code

packages/<name>/integration-tests/
└── __tests__/                   # Package-level integration tests (real DB)
    └── __fixtures__/            # Test data setup functions

integration-tests/
├── http/
│   ├── __tests__/               # HTTP API tests (real Express server + DB)
│   │   └── <resource>/
│   └── __fixtures__/
├── api/
│   └── __tests__/               # API-level integration tests
└── modules/
    └── __tests__/               # Cross-module integration tests
```

## Test File Naming

- Unit tests: `<name>.spec.ts` or `<name>.test.ts`
- Integration tests: `<name>.spec.ts`
- Fixture files live in `__fixtures__/` directories

## Unit Test Structure (Jest)

Follow the AAA (Arrange / Act / Assert) pattern:

```typescript
describe("OrderModuleService", () => {
  describe("deleteOrders", () => {
    it("should soft-delete orders by id", async () => {
      // Arrange
      const mockRepository = jest.fn()
      const service = new OrderModuleService({ baseRepository: mockRepository })

      // Act
      await service.deleteOrders(["order_123"])

      // Assert
      expect(mockRepository.softDelete).toHaveBeenCalledWith(["order_123"])
    })
  })
})
```

## Module Integration Tests

Use `moduleIntegrationTestRunner` from `@medusajs/test-utils`. It sets up a real PostgreSQL database, runs migrations, and provides the module service:

```typescript
import { moduleIntegrationTestRunner } from "@medusajs/test-utils"
import { IStoreModuleService } from "@medusajs/framework/types"
import { Modules } from "@medusajs/framework/utils"

jest.setTimeout(100000)

moduleIntegrationTestRunner<IStoreModuleService>({
  moduleName: Modules.STORE,
  testSuite: ({ service }) => {
    describe("Store Module Service", () => {
      it("should create a store", async () => {
        const store = await service.createStores({ name: "Test store" })
        expect(store.name).toBe("Test store")
      })
    })
  },
})
```

## HTTP Integration Tests

Use `medusaIntegrationTestRunner` from `@medusajs/test-utils`. It boots a full Medusa server with a real database:

```typescript
import { medusaIntegrationTestRunner } from "@medusajs/test-utils"
import { createAdminUser, adminHeaders } from "../../helpers/create-admin-user"

jest.setTimeout(60000)

medusaIntegrationTestRunner({
  testSuite: ({ dbConnection, getContainer, api }) => {
    beforeEach(async () => {
      await createAdminUser(dbConnection, adminHeaders, getContainer())
    })

    it("should list orders", async () => {
      const response = await api.get("/admin/orders", adminHeaders)

      expect(response.status).toBe(200)
      expect(response.data.orders).toBeInstanceOf(Array)
      expect(response.data.count).toBeDefined()
    })
  },
})
```

## Frontend Unit Tests (Vitest)

Import from `vitest` explicitly:

```typescript
import { describe, expect, it } from "vitest"
import { sortMenuItemsByRank } from "../utils/sort-menu-items-by-rank"

describe("sortMenuItemsByRank", () => {
  it("should sort items by rank in ascending order", () => {
    const items = [
      { label: "Third", to: "/third", rank: 3 },
      { label: "First", to: "/first", rank: 1 },
    ]
    const sorted = sortMenuItemsByRank(items)
    expect(sorted[0].label).toBe("First")
  })
})
```

## Test Runner Commands

```bash
# All unit tests (via Turborepo)
yarn test

# All tests in a specific package
yarn workspace @medusajs/medusa test

# Package integration tests (requires PostgreSQL)
yarn test:integration:packages

# HTTP integration tests
yarn test:integration:http

# API integration tests
yarn test:integration:api

# Module integration tests
yarn test:integration:modules
```

## Jest Configuration

Per-package `jest.config.js` files are generated using `define_jest_config.js` at the root. Each package config:
- Transforms TypeScript via `@swc/jest`
- Resolves `@models`, `@services`, `@types`, `@utils` path aliases
- Ignores `dist/`, `node_modules/`, and `__fixtures__/` directories

The root `jest.config.js` discovers per-package configs via `projects` glob patterns.

## Test Data

- **Fixtures:** Test setup data is in `__fixtures__/` directories and exported as plain objects or factory functions.
- **Factories:** `@faker-js/faker` is used for generating realistic test data.
- **Database isolation:** Each integration test suite runs in its own isolated database or uses transactions that are rolled back after each test.
- **Admin user creation:** HTTP tests use the shared `createAdminUser` helper from `integration-tests/helpers/create-admin-user.ts`.

## Timeout Conventions

- Module integration tests: `jest.setTimeout(100000)` (100 seconds)
- HTTP integration tests: `jest.setTimeout(60000)` (60 seconds)
- Unit tests: default Jest timeout (5 seconds)

## CI/CD Integration

Tests are run in CI via GitHub Actions (`.github/workflows/`). The integration test suite is split into chunks using `scripts/run-workspace-unit-tests-in-chunks.sh` to parallelize across CI workers.

```
yarn test:chunk              # Chunked unit tests for CI
yarn test:integration:packages:fast   # Faster integration subset
yarn test:integration:packages:slow   # Slower integration subset (product, order, cart)
```

## Best Practices

- Set `jest.setTimeout` explicitly for integration tests — they require database setup.
- Use `moduleIntegrationTestRunner` / `medusaIntegrationTestRunner` — never set up DB connections manually in tests.
- Use `describe` / `it` nesting to group related assertions.
- Mirror the source directory structure in `__tests__/` so tests are easy to locate.
- Don't import from `dist/` — always import from `src/` in test files.
- Use `expect.objectContaining(...)` when asserting on partial shapes (e.g., objects with auto-generated IDs).
