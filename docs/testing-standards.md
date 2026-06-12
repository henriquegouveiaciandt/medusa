# testing-standards.md — Testing Standards

All statements below are derived from direct repository evidence.

---

## Testing Frameworks

| Scope | Framework | Version |
|---|---|---|
| Backend / modules / integration | **Jest** | 29.7.0 (observed in `CLAUDE.md`) |
| Admin dashboard / frontend | **Vitest** | 3.0.5 (observed in `CLAUDE.md`) |

---

## Test File Naming

Observed conventions:
- `.spec.ts` — backend unit and integration tests (e.g. `is-valid-handle.spec.ts`, `view-configurations.spec.ts`)
- `.test.ts` — also used in some packages

---

## Test Locations

| Type | Location pattern |
|---|---|
| Unit tests | `packages/<pkg>/src/**/__tests__/*.spec.ts` |
| Module integration tests | `packages/modules/<module>/integration-tests/__tests__/*.spec.ts` |
| HTTP integration tests | `integration-tests/http/__tests__/**/*.spec.ts` |
| API integration tests | `integration-tests/api/` |
| Module-level integration tests | `integration-tests/modules/` |

---

## Root Jest Configuration

`jest.config.js` at the repository root aggregates all package-level Jest projects:

```javascript
module.exports = {
  projects: [
    "<rootDir>/packages/*/jest.config.js",
    "<rootDir>/packages/cli/*/jest.config.js",
    "<rootDir>/packages/core/*/jest.config.js",
    "<rootDir>/packages/modules/*/jest.config.js",
    "<rootDir>/packages/modules/providers/*/jest.config.js",
  ],
}
```

Each package provides its own `jest.config.js`.

---

## Test Utilities Package

`packages/medusa-test-utils` provides shared infrastructure for integration tests. It is imported as `@medusajs/test-utils`.

### Key Exports

**`medusaIntegrationTestRunner(config)`** — bootstraps a full Medusa application (Express server + database) for HTTP integration tests. Provides:
- `dbConnection` — Knex connection instance
- `getContainer()` — returns the Awilix `MedusaContainer`
- `api` — HTTP client proxy for making requests
- `dbUtils` — database lifecycle utilities (`create`, `teardown`, `shutdown`)
- `dbConfig` — `{ dbName, schema, clientUrl }`
- `getMedusaApp()` — returns the loaded `MedusaAppOutput`
- `utils.waitWorkflowExecutions()` — waits for all pending workflow executions

**`moduleIntegrationTestRunner<TService>(config)`** — bootstraps a single module with a test database. Provides:
- `MikroOrmWrapper` — `TestDatabase` instance
- `medusaApp` — loaded module application
- `service` — the module service instance
- `dbConfig` — `{ schema, clientUrl }`

**`MockEventBusService`** — mock implementation of the event bus for unit tests.

**`afterAllHookDropDatabase()`** — registers an `afterAll` hook that drops the test database using `pg-god`.

### Test Runner Configuration Options

`MedusaTestRunner` accepts:
- `moduleName` — used to derive the test database name
- `env` — environment variables to inject (e.g. feature flags)
- `dbName` — explicit database name override
- `medusaConfigFile` — path to medusa config
- `disableAutoTeardown` — skip automatic database teardown
- `schema` — PostgreSQL schema (default: `"public"`)
- `debug` — enable debug logging
- `inApp` — run in application mode
- `hooks.beforeServerStart` — async hook called before the server starts

---

## HTTP Integration Test Pattern

Observed in `integration-tests/http/__tests__/view-configurations.spec.ts`:

```typescript
import { medusaIntegrationTestRunner } from "@medusajs/test-utils"
import { adminHeaders, createAdminUser } from "../../helpers/create-admin-user"

jest.setTimeout(50000)

medusaIntegrationTestRunner({
  env,
  testSuite: ({ dbConnection, api, getContainer }) => {
    describe("Resource API", () => {
      beforeEach(async () => {
        // seed data, create users
      })

      describe("POST /admin/resource", () => {
        it("should perform action", async () => {
          const response = await api.post("/admin/resource", payload, { headers })
          expect(response.status).toBe(200)
          expect(response.data.entity).toMatchObject({ … })
        })
      })
    })
  },
})
```

Key observations:
- `jest.setTimeout` is used to extend timeout for integration tests (50000 ms observed)
- Test suites use `beforeEach` (not `beforeAll`) to seed per-test data
- `api.post` / `api.get` are used against the running server
- Assertions use `expect(response.status).toBe(...)` and `expect(response.data…).toMatchObject(...)`

---

## Module Integration Test Pattern

Observed in `packages/modules/order/integration-tests/__tests__/index.spec.ts`:

```typescript
import { moduleIntegrationTestRunner } from "@medusajs/test-utils"

moduleIntegrationTestRunner<IOrderModuleService>({
  moduleName: Modules.ORDER,
  testSuite: () => {
    describe("Order Module Service", () => {
      it("should export the appropriate linkable configuration", () => {
        // assertions on module linkable config
      })
    })
  },
})
```

---

## Unit Test Pattern

Observed in `packages/core/utils/src/common/__tests__/is-valid-handle.spec.ts`:

```typescript
import { isValidHandle } from "../validate-handle"

describe("isValidHandle", function () {
  it("should validate handles", function () {
    // direct function calls + expect assertions
  })
})
```

Unit tests import directly from the module under test with no test runner setup.

---

## Test Helpers

`integration-tests/helpers/` contains shared helpers for HTTP integration tests. The observed helper `createAdminUser` creates a user and returns auth headers for use in test requests.

---

## Database Management in Tests

`packages/medusa-test-utils/src/database.ts` and `medusa-test-runner-utils/use-db.ts` manage test database lifecycle:
- A unique database is created per test suite using the worker ID and module name
- Migrations are applied before tests run via `Migrator`
- Links are synchronized via `syncLinks`
- The database is torn down after the suite (configurable via `disableAutoTeardown`)

Database URL is resolved from `getDatabaseURL()` using `DB_HOST`, `DB_USERNAME`, `DB_PASSWORD`, `DB_TEMP_NAME` environment variables.

---

## Build Commands for Tests

Observed in `CLAUDE.md`:

```bash
yarn test                        # All unit tests
yarn test:integration:packages   # Package integration tests
yarn test:integration:http       # HTTP integration tests
yarn test:integration:api        # API integration tests
yarn test:integration:modules    # Module integration tests
```
