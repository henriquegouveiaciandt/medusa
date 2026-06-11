# Testing Standards

## Test Frameworks

| Context | Framework | Config |
|---------|-----------|--------|
| Backend packages / modules | Jest 29.7.0 | Per-package `jest.config.js` |
| Admin dashboard frontend | Vitest | `import { describe, expect, it } from "vitest"` |
| Integration tests | Jest 29.7.0 | `integration-tests/*/jest.config.js` |

## Transpiler

Jest tests use `@swc/jest ^0.2.36` as the transform:

```javascript
// packages/medusa/jest.config.js
transform: { "^.+\\.[jt]s?$": "@swc/jest" }
```

Test environment: `node` for all backend Jest configs.

## Test File Locations and Naming

| Type | Location | Extension |
|------|----------|-----------|
| Unit tests (backend) | `<package>/src/__tests__/` alongside source | `.spec.ts` |
| Unit tests (dashboard) | `<component-dir>/__tests__/` alongside component | `.spec.ts` |
| Package integration tests | `packages/*/integration-tests/__tests__/` | `.spec.ts` |
| HTTP integration tests | `integration-tests/http/__tests__/` | `.spec.ts` |
| API integration tests | `integration-tests/api/src/` | varies |
| Module integration tests | `integration-tests/modules/__tests__/` | `.spec.ts` |
| Test fixtures | `__fixtures__/` directories (excluded from test runs) | — |

**Ignored in Jest**: `__fixtures__`, `node_modules`, `dist`, `examples/`.

## Test Suite Structure

Tests use `describe/it` blocks:

```typescript
// packages/admin/dashboard/src/dashboard-app/__tests__/sort-menu-items-by-rank.spec.ts
import { describe, expect, it } from "vitest"

describe("sortMenuItemsByRank", () => {
  it("should sort items by rank in ascending order", () => {
    // ...
  })
})
```

Backend unit tests follow the same `describe/it` structure with Jest globals.

## Test Utilities

Shared backend test utilities live in `packages/medusa-test-utils/src/`:
- Test server bootstrapping
- Database setup helpers

Integration test helpers at `integration-tests/helpers/`:
- `create-admin-user.ts` — creates admin user for test auth
- `fixtures.ts` — shared test fixtures
- `retry.ts` — retry utility
- `seed-storefront-defaults.ts` — seeds baseline data
- `wait-for-index.ts` — waits for search index sync

Integration test environment helpers at `integration-tests/environment-helpers/`:
- `bootstrap-app.js` — full app bootstrap
- `setup-server.js` — server setup
- `test-server.js` — test server management
- `use-api.js` — API request helper
- `use-container.js` — DI container access
- `use-server.js` — server access

## Mock Patterns

Framework-level fixtures demonstrate mock patterns:

```typescript
// packages/core/framework/src/jobs/__fixtures__/mock-scheduler-storage.ts
export class MockSchedulerStorage implements IDistributedSchedulerStorage {
  async schedule(jobDefinition, schedulerOptions): Promise<void> {
    return await Promise.resolve()
  }
  async remove(jobId: string): Promise<void> {
    return await Promise.resolve()
  }
  async removeAll(): Promise<void> {
    return await Promise.resolve()
  }
}
```

Module test fixtures (e.g., analytics provider):

```typescript
// packages/modules/analytics/integration-tests/__fixtures__/providers/default-provider.ts
export class AnalyticsProviderServiceFixtures extends AbstractAnalyticsProviderService {
  static identifier = "fixtures-analytics-provider"
  async track(data): Promise<void> { return Promise.resolve() }
  async identify(data): Promise<void> { return Promise.resolve() }
  async shutdown(): Promise<void> { return Promise.resolve() }
}
```

Middleware mock pattern (from HTTP fixtures):

```typescript
// packages/core/framework/src/http/__fixtures__/mocks.ts
export const customersGlobalMiddlewareMock = jest.fn()
export const storeGlobalMiddlewareMock = jest.fn()
```

## Integration Test Configuration

Each integration test suite has its own `medusa-config.js` or `medusa-config.ts` that configures modules for the test environment. Example:

- `integration-tests/http/medusa-config.js` — 12 configured symbols
- `integration-tests/modules/medusa-config.ts` — 11 configured symbols

## Root Jest Configuration

`jest.config.js` at root discovers all packages via glob and delegates to per-package `jest.config.js` files:

```javascript
projects: [
  "<rootDir>/packages/*/jest.config.js",
  "<rootDir>/packages/cli/*/jest.config.js",
  "<rootDir>/packages/core/*/jest.config.js",
  "<rootDir>/packages/modules/*/jest.config.js",
  "<rootDir>/packages/modules/providers/*/jest.config.js",
]
```

## Running Tests

```bash
# All unit tests
yarn test

# Package integration tests
yarn test:integration:packages

# HTTP integration tests
yarn test:integration:http

# API integration tests
yarn test:integration:api

# Module integration tests
yarn test:integration:modules
```

## Coverage

Coverage collection is enabled via `GENERATE_JEST_REPORT` environment variable. No explicit coverage threshold is configured in the root Jest config.

## Dashboard Test Setup

Dashboard test files use Vitest's `describe/expect/it` directly (no separate config file found). Test files co-located with source in `__tests__/` subdirectories:
- `packages/admin/dashboard/src/dashboard-app/__tests__/`
- `packages/admin/dashboard/src/i18n/translations/__tests__/`
- `packages/admin/dashboard/src/routes/locations/common/utils/__tests__/`
