# Testing Standards

**Last updated:** 2026-06-11

## Testing Frameworks

| Scope | Framework | Runner |
|-------|-----------|--------|
| Backend unit tests | Jest 29.7 + @swc/jest | `jest` |
| Backend integration tests (per-package) | Jest 29.7 + @swc/jest | `jest` |
| Full HTTP integration tests | Jest 29.7 + supertest 7.1 | `medusaIntegrationTestRunner` |
| Frontend (admin) unit tests | Vitest 3.0 | `vitest` |
| Frontend component tests | Vitest + @testing-library/react 14 | `vitest` |

## Test Organization

```
# Per-package unit tests (co-located with source)
packages/modules/<name>/src/services/__tests__/*.spec.ts
packages/modules/<name>/src/utils/__tests__/*.spec.ts
packages/cli/<name>/src/__tests__/*.spec.ts

# Per-package integration tests
packages/modules/<name>/integration-tests/__tests__/*.spec.ts

# Full-stack HTTP integration tests
integration-tests/http/__tests__/<domain>/*.spec.ts

# Cross-module integration tests
integration-tests/modules/__tests__/*.spec.ts

# Test helpers and fixtures
integration-tests/helpers/
integration-tests/factories/
```

## Test File Naming

- **Pattern:** `<subject>.spec.ts` (`.spec.ts` for all test types)
- **Unit tests:** Located in `__tests__/` alongside source, or `src/__tests__/`
- **Integration tests:** Located in `integration-tests/__tests__/`

## Test Commands

```bash
# Run all unit tests across the monorepo
yarn test

# Run per-package integration tests (fast subset)
yarn test:integration:packages:fast

# Run per-package integration tests (slow modules: product, order, cart, index)
yarn test:integration:packages:slow

# Run all per-package integration tests
yarn test:integration:packages

# Run full HTTP API integration tests
yarn test:integration:http

# Run full module integration tests
yarn test:integration:modules

# Run tests for a specific package
yarn workspace @medusajs/order test
yarn workspace @medusajs/medusa test
```

## Unit Test Structure (AAA Pattern)

```typescript
// packages/modules/order/src/services/__tests__/order-service.spec.ts
describe("OrderService", () => {
  describe("createOrder", () => {
    it("should create an order successfully", async () => {
      // Arrange
      const mockRepository = {
        create: jest.fn().mockResolvedValue({ id: "order_123" }),
      }
      const service = new OrderService({ repository: mockRepository })

      // Act
      const result = await service.create({ customer_id: "cust_123" })

      // Assert
      expect(result.id).toBe("order_123")
      expect(mockRepository.create).toHaveBeenCalledOnce()
    })

    it("should throw NOT_FOUND when order does not exist", async () => {
      // Arrange
      const service = new OrderService({ repository: mockRepository })

      // Act & Assert
      await expect(service.retrieve("nonexistent_id")).rejects.toThrow(
        MedusaError
      )
    })
  })
})
```

## HTTP Integration Test Structure

Full HTTP tests use `medusaIntegrationTestRunner` from `@medusajs/test-utils`. This boots a complete Medusa server with a test PostgreSQL database:

```typescript
// integration-tests/http/__tests__/orders/orders.spec.ts
import { medusaIntegrationTestRunner } from "@medusajs/test-utils"
import { adminHeaders, createAdminUser } from "../../../helpers/create-admin-user"

jest.setTimeout(60000)  // Integration tests need longer timeouts

medusaIntegrationTestRunner({
  testSuite: ({ dbConnection, getContainer, api }) => {
    let orderId: string

    beforeEach(async () => {
      const container = getContainer()
      await createAdminUser(dbConnection, adminHeaders, container)
      // Seed test data via API calls
    })

    it("should list orders", async () => {
      const response = await api.get("/admin/orders", adminHeaders)
      expect(response.status).toBe(200)
      expect(response.data.orders).toBeInstanceOf(Array)
      expect(response.data).toHaveProperty("count")
      expect(response.data).toHaveProperty("offset")
      expect(response.data).toHaveProperty("limit")
    })

    it("should return 401 for unauthenticated requests", async () => {
      const response = await api.get("/admin/orders").catch((e) => e.response)
      expect(response.status).toBe(401)
    })
  },
})
```

## Module Integration Test Structure

Per-package integration tests use `moduleIntegrationTestRunner`:

```typescript
import { moduleIntegrationTestRunner } from "@medusajs/test-utils"
import { Modules } from "@medusajs/framework/utils"

moduleIntegrationTestRunner({
  moduleName: Modules.ORDER,
  testSuite: ({ service }) => {
    it("should create and retrieve an order", async () => {
      const order = await service.createOrders({
        currency_code: "usd",
        items: [{ title: "Test", quantity: 1, unit_price: 1000 }],
      })

      const retrieved = await service.retrieveOrder(order.id)
      expect(retrieved.id).toBe(order.id)
    })
  },
})
```

## Mocking Strategy

### Unit Tests — Mock All External I/O

```typescript
// Mock service dependencies via constructor injection
const mockRepository = {
  find: jest.fn().mockResolvedValue([]),
  create: jest.fn().mockResolvedValue({ id: "test_id" }),
}

// Mock module services resolved from container
jest.mock("@medusajs/framework/utils", () => ({
  ...jest.requireActual("@medusajs/framework/utils"),
  MedusaError: jest.requireActual("@medusajs/framework/utils").MedusaError,
}))
```

### Integration Tests — Real Dependencies

- Use real PostgreSQL (spun up via `medusaIntegrationTestRunner`)
- Use real Redis when testing Redis-specific modules
- Seed data by making actual API calls or service method calls in `beforeEach`
- Cleanup handled automatically by test runner (transaction rollback or DB teardown)

## Test Timeout

- Default Jest timeout applies to unit tests
- Integration tests explicitly set `jest.setTimeout(60000)` (60 seconds)

## Test Helpers

Located in `integration-tests/helpers/` and `packages/medusa-test-utils/src/`:

```typescript
// Create admin user for authenticated requests
import { createAdminUser, adminHeaders } from "../../../helpers/create-admin-user"

// Generate publishable API key for store tests
import { generatePublishableKey, generateStoreHeaders } from "../../../helpers/create-admin-user"
```

`adminHeaders` is the standard header object `{ headers: { "x-medusa-access-token": "test_token" } }`.

## Test Data

- **Factories:** Use `@faker-js/faker` for generating realistic test data
- **Seeding:** Seed via API calls (`api.post(...)`) or service calls in `beforeEach`
- **Fixtures:** Static fixtures in `__fixtures__/` directories (ignored by test runner)

## CI Integration

GitHub Actions runs tests on every PR targeting `develop` or `v1.x`:

```yaml
# .github/workflows/action.yml (excerpt)
- name: Run unit tests
  run: yarn test

- name: Run integration tests
  run: yarn test:integration:packages
```

Tests are parallelized per package via Turbo. The `test:integration:http` and `test:integration:modules` suites run as separate jobs due to database requirements.

## Frontend Testing

Dashboard components use Vitest + Testing Library:

```typescript
// packages/admin/dashboard/src/components/__tests__/order-table.test.tsx
import { render, screen } from "@testing-library/react"
import { describe, it, expect } from "vitest"
import { OrderTable } from "../order-table"

describe("OrderTable", () => {
  it("renders empty state", () => {
    render(<OrderTable orders={[]} />)
    expect(screen.getByText("No orders found")).toBeInTheDocument()
  })
})
```

Frontend test config is in `packages/admin/admin-vite-plugin/vitest.config.ts`.

## Best Practices

- Unit tests must not hit the database, network, or filesystem
- Integration tests use `jest.setTimeout(60000)` explicitly
- Always test both the success path and expected error states
- For `MedusaError`, assert the `type` property, not just the message
- Use `beforeEach` (not `beforeAll`) to keep tests independent
- Avoid `any` casts in test assertions — use proper types
- Test the API contract (status code + response shape), not internal implementation
