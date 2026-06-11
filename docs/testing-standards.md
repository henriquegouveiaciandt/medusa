# Testing Standards

**Last updated:** 2026-06-11

## Testing Frameworks

- **Unit Tests (backend):** Jest 29.7 + `@swc/jest` (fast TypeScript transpilation)
- **Integration Tests (backend):** Jest 29.7 + `medusaIntegrationTestRunner` helper
- **Frontend Tests:** Vitest 3.0+ (admin dashboard; currently minimal coverage)
- **HTTP Integration Tests:** Jest + Supertest via `medusaIntegrationTestRunner`

## Test Organization

```
packages/<module>/src/
└── <layer>/__tests__/        # Unit tests co-located with source
    ├── <feature>.spec.ts
    └── util/
        └── <util>.spec.ts

packages/<module>/integration-tests/
└── __tests__/                # Module-level integration tests (DB required)
    └── <feature>.spec.ts

integration-tests/
├── http/__tests__/           # Full HTTP API integration tests
│   ├── <resource>/
│   │   └── <resource>.spec.ts
│   └── ...
├── modules/__tests__/        # Cross-module integration tests
├── helpers/                  # Shared setup helpers (auth, admin user)
├── factories/                # Test data factories
└── environment-helpers/      # DB setup, server lifecycle
```

## Test Naming Conventions

**Files:** `<subject>.spec.ts` (unit) or `<subject>.test.ts` (alternative)

**Test hierarchy:**
```typescript
describe("formatOrder: item metadata resolution", function () {
  it("should fall back to order_line_item metadata when order_item metadata is null", function () {
    // ...
  })
})

describe("GET /admin/refund-reasons", () => {
  it("should list refund reasons and query count", async () => {
    // ...
  })
})
```

Naming convention: **describe** the module/function + condition being tested; **it** states the expected outcome.

## Test Structure (AAA Pattern)

All tests follow **Arrange → Act → Assert**:

```typescript
it("should fall back to order_line_item metadata when order_item metadata is null", function () {
  // Arrange
  const lineItemMetadata = { source: "line_item", key: "value" }
  const rawOrder = makeRawOrder({ orderItemMetadata: null, lineItemMetadata })

  // Act
  const result = formatOrder(rawOrder, orderEntity, ...)

  // Assert
  expect(result.items[0].metadata).toEqual(lineItemMetadata)
})
```

## Unit Tests

Unit tests live in `src/<layer>/__tests__/` alongside source files. They are fast, isolated, and do not require a database.

**Running unit tests:**
```bash
# All packages
yarn test

# Single package
yarn workspace @medusajs/order test

# Watch mode (within package dir)
jest --watch
```

**Conventions:**
- No real DB connections — mock repositories if needed
- Use `@swc/jest` for fast TypeScript compilation (configured in `define_jest_config.js`)
- Path aliases (`@models`, `@services`, etc.) are configured in `jest.config.js`

## Integration Tests

Integration tests spin up the full Medusa application with a real PostgreSQL database.

### HTTP Integration Tests (most common)

Use the `medusaIntegrationTestRunner` helper from `@medusajs/test-utils`:

```typescript
import { medusaIntegrationTestRunner } from "@medusajs/test-utils"
import { adminHeaders, createAdminUser } from "../../../helpers/create-admin-user"

jest.setTimeout(30000)

medusaIntegrationTestRunner({
  testSuite: ({ dbConnection, api, getContainer }) => {
    beforeEach(async () => {
      const appContainer = getContainer()
      await createAdminUser(dbConnection, adminHeaders, appContainer)
      // seed test data via API calls or direct module access
    })

    describe("GET /admin/refund-reasons", () => {
      it("should list refund reasons", async () => {
        const response = await api.get("/admin/refund-reasons", adminHeaders)
        expect(response.status).toEqual(200)
        expect(response.data.refund_reasons).toHaveLength(5)
      })
    })
  },
})
```

**Running integration tests:**
```bash
# HTTP integration tests
yarn test:integration:http

# Package integration tests
yarn test:integration:packages

# Module integration tests
yarn test:integration:modules
```

### Module Integration Tests

Module-level integration tests exercise the service layer directly against a real database, without starting the HTTP server.

## Test Data Management

- **`beforeEach`** — seed test data; `afterEach` cleanup is handled by the test runner (DB rollback or truncation)
- **`helpers/create-admin-user.ts`** — creates a seeded admin user and returns auth headers
- **`factories/`** — test data factory functions for complex entity graphs
- **Seeded data** — some tests rely on default seed data (e.g., default refund reasons, currencies)

## Mocking Strategy

### Unit Tests

Direct mocking is rare due to the service layer being tested in integration most of the time. When mocking is needed:

```typescript
const mockRepository = {
  find: jest.fn().mockResolvedValue([]),
  save: jest.fn().mockResolvedValue(entity),
}
```

**`__mocks__/` directories** are excluded from test runs and build output.

### Integration Tests

Integration tests use real dependencies — no mocking. If an external provider (Stripe, S3) is unavailable, use the local/in-memory provider variant configured for test environments.

## CI/CD Integration

### GitHub Actions Pipeline

Tests run in a sharded matrix on every push to `develop` and on all PRs:

```yaml
unit-tests-matrix:
  strategy:
    matrix:
      shard_index: [1, 2, 3, 4]   # 4 parallel shards
  steps:
    - run: yarn test:chunk ${{ matrix.shard_index }} 4

integration-tests-packages-matrix:
  services:
    redis:
      image: redis
    postgres:
      image: postgres:15
  strategy:
    matrix:
      group: ["slow", "fast"]
      shard_index: [1, 2, 3]
```

Turbo's remote cache (`TURBO_TOKEN`) is used to skip unchanged packages.

## Test Configuration

### SWC Transform (shared via `define_jest_config.js`)

```javascript
transform: {
  "^.+\\.[jt]s$": ["@swc/jest", {
    jsc: {
      parser: { syntax: "typescript", decorators: true },
      transform: {
        legacyDecorator: true,
        decoratorMetadata: true,  // required for DI decorators
      },
      target: "ES2021",
    },
  }],
}
```

### Path Aliases (per module `jest.config.js`)

```javascript
moduleNameMapper: {
  "^@models": "<rootDir>/src/models",
  "^@services": "<rootDir>/src/services",
  "^@repositories": "<rootDir>/src/repositories",
  "^@types": "<rootDir>/src/types",
  "^@utils": "<rootDir>/src/utils",
}
```

## Best Practices

- ✅ Set `jest.setTimeout(30000)` on integration tests (DB setup takes time)
- ✅ Always call `createAdminUser` in `beforeEach` for admin API tests
- ✅ Assert both `response.status` and response body shape
- ✅ Use `expect.objectContaining()` for partial body assertions
- ✅ Use `expect.arrayContaining()` for unordered list assertions
- ✅ Run tests with `--forceExit` to avoid hanging after DB teardown
- ❌ Don't share state between `it` blocks (use `beforeEach` for fresh setup)
- ❌ Don't call real external payment/email providers in tests (use local providers)
- ❌ Don't skip `jest.setTimeout` on tests that seed data
