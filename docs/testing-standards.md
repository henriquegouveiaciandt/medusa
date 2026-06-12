# Testing Standards

**Last updated:** 2026-06-11

## Testing Frameworks

| Framework | Used For | Location |
|-----------|----------|----------|
| **Jest 29.7** | Backend unit and module integration tests | All packages under `packages/` |
| **Vitest 3.0.5** | Admin dashboard (frontend) tests | `packages/admin/dashboard/` |
| **Supertest 7.1** | HTTP endpoint integration tests | `integration-tests/http/` |
| `@swc/jest` | Fast Jest transform (SWC compiler) | All Jest configs |

## Test Organization

```
# Per-package unit tests
packages/<name>/src/**/__tests__/*.spec.ts

# Per-package integration tests (need DB)
packages/<name>/integration-tests/__tests__/*.spec.ts

# Full-stack HTTP tests (running Medusa server)
integration-tests/http/__tests__/<domain>/<feature>.spec.ts

# Full-stack module tests
integration-tests/modules/__tests__/*.spec.ts
```

## Test Runners

### Module Integration Tests

Use `moduleIntegrationTestRunner` from `@medusajs/test-utils`. It spins up a real database and the target module:

```typescript
import { IStoreModuleService } from "@medusajs/framework/types"
import { Modules } from "@medusajs/framework/utils"
import { moduleIntegrationTestRunner } from "@medusajs/test-utils"

jest.setTimeout(100000)

moduleIntegrationTestRunner<IStoreModuleService>({
  moduleName: Modules.STORE,
  testSuite: ({ service }) => {
    describe("Store Module Service", () => {
      it("should create a store", async () => {
        const store = await service.createStores({ name: "Test" })
        expect(store).toMatchObject({ name: "Test" })
      })
    })
  },
})
```

### HTTP Integration Tests

Use `medusaIntegrationTestRunner` from `@medusajs/test-utils`. It boots a full Medusa application:

```typescript
import { medusaIntegrationTestRunner } from "@medusajs/test-utils"
import { createAdminUser, adminHeaders } from "../../../helpers/create-admin-user"

jest.setTimeout(60000)

medusaIntegrationTestRunner({
  testSuite: ({ dbConnection, getContainer, api }) => {
    beforeEach(async () => {
      const container = getContainer()
      await createAdminUser(dbConnection, adminHeaders, container)
    })

    it("should list orders", async () => {
      const { data } = await api.get("/admin/orders", adminHeaders)
      expect(data.orders).toBeDefined()
      expect(data.count).toBeGreaterThanOrEqual(0)
    })
  },
})
```

## Test File Naming

- **Unit tests:** `*.spec.ts` inside `src/**/__tests__/`
- **Module integration tests:** `*.spec.ts` inside `integration-tests/__tests__/`
- **HTTP integration tests:** `*.spec.ts` inside `integration-tests/http/__tests__/<domain>/`
- **Fixture files:** placed in `__fixtures__/` next to `__tests__/`
- Test filenames mirror the module/feature they test (e.g., `order-module-service.spec.ts`)

## Test Structure (AAA Pattern)

```typescript
describe("Order creation", () => {
  it("should create an order successfully", async () => {
    // Arrange
    const orderData = { currency_code: "usd", /* ... */ }

    // Act
    const order = await service.createOrders(orderData)

    // Assert
    expect(order).toMatchObject({
      currency_code: "usd",
      status: "pending",
    })
  })
})
```

## Timeout Conventions

| Test Type | `jest.setTimeout` |
|-----------|-------------------|
| HTTP integration | `60000` (60s) |
| Module integration | `100000` (100s) |
| Unit tests | Default (5s) |

Always set `jest.setTimeout` at the top of integration test files.

## Mocking Strategy

### Unit Tests — Mock External Dependencies

```typescript
import { jest } from "@jest/globals"

const mockRepository = {
  find: jest.fn().mockResolvedValue([]),
  save: jest.fn().mockResolvedValue({ id: "order_01" }),
}

const service = new OrderService({ orderRepository: mockRepository })
```

### Integration Tests — Use Real Dependencies

Module integration tests use real PostgreSQL via the test runner. HTTP tests run the full Medusa stack with a test database.

Test database is controlled by `integration-tests/.env.test`:
```
DB_URL=postgres://...
```

## Test Utilities

`packages/medusa-test-utils/src/` exports:

- `moduleIntegrationTestRunner` — sets up module with real DB
- `medusaIntegrationTestRunner` — boots full Medusa app
- `createAdminUser` / `adminHeaders` — helpers for auth in HTTP tests
- `generatePublishableKey` / `generateStoreHeaders` — store API auth helpers
- Database fixture and cleanup utilities

## Test Data

- **Fixtures:** Static test data in `__fixtures__/` directories (e.g., `createStoreFixture`)
- **Factories:** Dynamic builders in `integration-tests/factories/`
- **Cleanup:** Each test suite uses `beforeEach` with `createAdminUser` and relies on the test runner to reset DB state between test files

## Running Tests

```bash
# All unit tests (all packages)
yarn test

# Unit tests for a single package
yarn workspace @medusajs/order test

# Module integration tests (need DB)
yarn test:integration:packages

# HTTP integration tests (boots full server, needs DB + env)
yarn test:integration:http

# API integration tests
yarn test:integration:api

# Module-level integration tests
yarn test:integration:modules

# Admin dashboard tests (Vitest)
yarn workspace @medusajs/dashboard test
```

## Jest Configuration

Each package has its own `jest.config.js` that extends `define_jest_config.js` at the root. Key settings:

```javascript
// packages/<name>/jest.config.js
const { defineJestConfig } = require("../../define_jest_config")
module.exports = defineJestConfig({ testEnvironment: "node" })
```

Transform is `@swc/jest` by default for speed. Path aliases from `tsconfig.json` are resolved by `tsc-alias` in CI and by `tsconfig-paths` in Jest.

## CI Integration

Tests run via GitHub Actions (`.github/workflows/`). Each PR runs:
1. Lint + type check
2. Unit tests (`yarn test`)
3. HTTP integration tests
4. Module integration tests

## Best Practices

- Set `jest.setTimeout` at the file top for all integration test files
- Use `expect.objectContaining({})` for partial matching; avoid over-asserting on IDs
- Use `expect.arrayContaining([])` for unordered list assertions
- Prefer `beforeEach` for test data setup over `beforeAll` (isolation over speed)
- Avoid `console.log` in tests — use `jest.spyOn(console, 'error')` when testing error paths
- Always clean up side effects; the test runner resets the DB between files, not between individual tests within a file
