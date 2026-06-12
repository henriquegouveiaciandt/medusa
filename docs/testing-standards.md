# Testing Standards

## Testing Frameworks

- **Jest 29.7.0** — used for all backend and core package tests.
- **Vitest 3.0.5** — used for the admin dashboard (`packages/admin/dashboard`) and the `www/` workspace.

## Test File Conventions

- Extension: `.spec.ts` or `.test.ts`
- Location: `__tests__/` directories alongside source code within each package.

## Jest Configuration

### Root Configuration

The root `jest.config.js` discovers all per-package `jest.config.js` files using `glob.sync` across:
- `packages/*/jest.config.js`
- `packages/cli/*/jest.config.js`
- `packages/core/*/jest.config.js`
- `packages/modules/*/jest.config.js`
- `packages/modules/providers/*/jest.config.js`

Each package manages its own Jest project configuration. The root config aggregates them via the `projects` array.

### Per-Package Configuration

Each package that has tests contains its own `jest.config.js`. The `define_jest_config.js` utility at the repository root is used by packages to generate consistent configurations.

## Integration Test Suites

Integration tests are located at `integration-tests/` and organized into three directories:

### HTTP Integration Tests (`integration-tests/http/`)

Tests the full HTTP request/response cycle against a running Medusa server. Each resource domain has its own test directory under `integration-tests/http/__tests__/` (observed: `api-key`, `auth`, `campaigns`, `cart`, `claims`, and more). Uses a shared `globalSetup.js` / `globalTeardown.js` and a `medusa-config.ts` fixture for server configuration.

### Module Integration Tests (`integration-tests/modules/`)

Tests individual modules with real database connections. Observed structure (e.g., `cart/` module test):

```
integration-tests/modules/<module>/
├── __tests__/
├── helpers/
├── src/
├── jest.config.js
└── medusa-config.ts
```

### API Integration Tests (`integration-tests/api/`)

Additional API-level integration tests distinct from the HTTP suite.

## Test Utilities (`packages/medusa-test-utils/`)

The `@medusajs/test-utils` package provides shared testing infrastructure. Observed exports:

### `ModuleTestRunner`

Used to run isolated module integration tests. Accepts:
```typescript
interface ModuleTestRunnerConfig<TService> {
  moduleName: string
  moduleModels?: any[]
  moduleOptions?: Record<string, any>
  moduleDependencies?: string[]
  joinerConfig?: any[]
  schema?: string
  dbName?: string
  injectedDependencies?: Record<string, any>
  resolve?: string
  debug?: boolean
  hooks?: {
    beforeModuleInit?: () => Promise<void>
    afterModuleInit?: (medusaApp, service: TService) => Promise<void>
  }
}
```

It creates a `TestDatabase` / `MikroOrmWrapper` and initializes the module against it. Each test suite receives a `SuiteOptions` object with `MikroOrmWrapper`, `medusaApp`, `service`, and `dbConfig`.

### `MedusaTestRunner`

Full application test runner for end-to-end scenarios.

### `TestDatabase` / `TestDatabaseUtils`

Database lifecycle helpers for setting up and tearing down test schemas. Exported as the `TestDatabaseUtils` namespace.

### `MockEventBusService`

A mock implementation of the event bus service for unit tests that need to assert on emitted events without a real bus.

### `JestUtils`

Jest-specific utilities exported as the `JestUtils` namespace.

### `TestEventUtils`

Event assertion utilities exported as the `TestEventUtils` namespace.

### `initModules` / `InitModulesOptions`

Function to initialize one or more modules in a test environment.

## Dashboard Testing

The admin dashboard uses **Vitest** invoked via the `test` script in `packages/admin/dashboard/package.json`:
```
vitest --run
```

A shared `www/vitest.setup.ts` provides global setup for the `www/` workspace.

## Unit Test Structure

Observed unit test pattern in `packages/core/utils/src/common/__tests__/deep-copy.spec.ts`:
- Standard `describe` / `it` blocks
- Test file co-located in a `__tests__/` directory alongside the source file

## Fixtures

Test fixtures are co-located with their respective packages in `__fixtures__/` directories (observed in `packages/core/modules-sdk/src/loaders/utils/__fixtures__/` and `packages/core/framework/src/http/__fixtures__/`). Fixtures provide mock module definitions and middleware configurations for testing framework internals.

## Mocks

Mocks are placed in `__mocks__/` directories (observed in `packages/medusa-test-utils/src/`). The `MockEventBusService` is the main shared mock for the event bus.

## ESLint Rules for Test Quality

The custom ESLint plugin (`packages/eslint-plugin/`) enforces patterns relevant to workflow code that also applies in test contexts. The `no-console-log-in-workflow` and `no-throw-in-transform` rules help enforce correct code that is also more testable.
