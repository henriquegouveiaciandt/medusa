# Testing Standards

## Testing Frameworks

| Scope | Framework | Version |
|---|---|---|
| Backend / core packages | Jest | 29.7.0 |
| Admin / frontend | Vitest | 3.0.5 |

## Test File Naming

Test files use `.spec.ts` or `.test.ts` extensions and are located in `__tests__/` directories alongside the source they cover.

## Test Structure

Tests use `describe`/`it` blocks throughout. No `test()` alias is used in production test files (a `test()` export in `packages/core/framework/src/migrations/__fixtures__/project/migration-scripts/test.ts` is a fixture, not a test).

## Test Categories

### Unit Tests

- Location: `__tests__/` directories within each package, alongside source files
- Run with: `yarn test` from repository root or `yarn workspace <package> test`
- Test individual functions, classes, and service methods in isolation

### Package Integration Tests

- Location: `packages/*/integration-tests/__tests__/`
- Run with: `yarn test:integration:packages`
- Test a module's service against a real database

### HTTP Integration Tests

- Location: `integration-tests/http/__tests__/`
- Config: `integration-tests/http/jest.config.js`, `integration-tests/http/medusa-config.js`
- Fixtures: `integration-tests/http/__fixtures__/`
- Run with: `yarn test:integration:http`
- Test full HTTP request/response cycles against a running Medusa server

### API Integration Tests

- Location: `integration-tests/api/`
- Config: `integration-tests/api/jest.config.js`, `integration-tests/api/medusa-config.js`
- Run with: `yarn test:integration:api`

### Module Integration Tests

- Location: `integration-tests/modules/__tests__/`
- Config: `integration-tests/modules/jest.config.js`, `integration-tests/modules/medusa-config.ts`
- Run with: `yarn test:integration:modules`

## Integration Test Infrastructure

`integration-tests/environment-helpers/` provides the server lifecycle helpers:

| File | Purpose |
|---|---|
| `bootstrap-app.js` | Starts the Medusa application process |
| `setup-server.js` | Initializes server for a test run |
| `start-server-with-environment.js` | Starts server with a specific environment config |
| `test-server.js` | Server lifecycle wrapper for Jest |
| `use-api.js` | HTTP request helper for making calls against the running server |
| `use-container.js` | Access the DI container from tests |
| `use-server.js` | Server start/stop lifecycle hooks |

`integration-tests/helpers/` provides test data helpers:

| File | Purpose |
|---|---|
| `create-admin-user.ts` | Seeds an admin user for authenticated test calls |
| `seed-storefront-defaults.ts` | Seeds default storefront entities (region, sales channel, etc.) |
| `fixtures.ts` | Common fixture data |
| `retry.ts` | Retry utility for eventually-consistent assertions |
| `wait-for-index.ts` | Waits for the index module to catch up |

## Jest Configuration

Root-level `jest.config.js` sets shared defaults. Each package and integration test directory provides its own `jest.config.js` that extends or customizes these defaults. The root `define_jest_config.js` provides a shared config factory.

Test setup files are in `setupTests.js` per package (e.g., `packages/medusa/setupTests.js`) and `integration-tests/setup-env.js` / `integration-tests/setup.js` for integration suites.

## Medusa Test Utils Package

`packages/medusa-test-utils/` provides shared testing utilities for module and integration tests. Used by importing from `@medusajs/test-utils`.

## Frontend Tests (Vitest)

The admin dashboard (`packages/admin/dashboard/`) uses Vitest. The shared Vitest setup file is `www/vitest.setup.ts`. Tests in the admin package use the same `describe`/`it` structure.

## API Testing Types

`www/packages/types/src/api-testing.ts` defines `ApiTestingOptions` with `method`, `url`, `authType`, `authValue`, `pathData`, `queryData`, and `bodyData` — used by documentation test tooling.
