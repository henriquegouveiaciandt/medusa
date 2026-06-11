# Testing Standards

**Last updated:** 2026-06-11

## Test Framework

| Context | Framework | Version | Config |
|---------|-----------|---------|--------|
| Backend / all packages | Jest | `^29.7.0` | `jest.config.js` (root, per-package) |
| Frontend / admin dashboard | Vitest | `^3.0.5` | `www/vitest.setup.ts` |
| Jest transformer | `@swc/jest` | `^0.2.36` | Per-package Jest config |

The root `jest.config.js` (`/jest.config.js`) orchestrates Jest as a multi-project runner: it discovers every `packages/*/jest.config.js`, `packages/cli/*/jest.config.js`, `packages/core/*/jest.config.js`, `packages/modules/*/jest.config.js`, and `packages/modules/providers/*/jest.config.js` as separate Jest projects.

---

## Test File Location Pattern

Tests are **co-located** in `__tests__/` directories adjacent to the source files they cover.

| Pattern | Example |
|---------|---------|
| `src/<module>/__tests__/<name>.spec.ts` | `packages/core/utils/src/common/__tests__/deep-copy.spec.ts` |
| `src/__tests__/<name>.spec.ts` | Common within package `src/` trees |
| `integration-tests/http/__tests__/` | HTTP integration tests (full server) |
| `integration-tests/modules/__tests__/` | Module integration tests (DB-backed) |
| `integration-tests/api/src/` | API-level integration tests |
| `packages/*/integration-tests/__tests__/` | Per-package integration tests |

Fixture/helper files live in `__fixtures__/` subdirectories alongside `__tests__/`, for example:
- `packages/core/utils/src/dal/mikro-orm/__fixtures__/utils.ts`
- `integration-tests/http/__fixtures__/`

---

## Test Naming Convention

**File suffix:** `.spec.ts` (predominant) or `.test.ts`

**Describe/it naming:** Standard Jest `describe` → `it` / `test` block nesting. No project-specific naming enforcer was found — the standard Jest convention is used throughout.

Example observed:
```typescript
// packages/core/utils/src/common/__tests__/deep-copy.spec.ts
class TestA {
  prop1: any
  prop2: any
  constructor(prop1: any, prop2: any) { ... }
}
```

---

## Test Structure Pattern

Tests follow the **Arrange-Act-Assert (AAA)** pattern. No Gherkin/GWT-style wrappers were found. The pattern is implicit via standard Jest `describe`/`it` blocks.

---

## Mocking Strategy

### Backend unit tests

- **Jest built-ins:** `jest.mock()`, `jest.fn()`, `jest.spyOn()` — standard Jest mocking throughout.
- **`@faker-js/faker`** (`^9.2.0`, root `devDependencies`) — random test data generation in integration tests (e.g., `integration-tests/helpers/`).
- **In-memory module variants:** integration tests use `@medusajs/cache-inmemory`, `@medusajs/event-bus-local`, `@medusajs/workflow-engine-inmemory` as drop-in replacements for Redis-backed services, eliminating external service dependencies.
- **`@medusajs/medusa-test-utils`** package (`packages/medusa-test-utils/`) provides:
  - `EventBus` type with `eventEmitter_: EventEmitter` for introspecting emitted events in tests (`packages/medusa-test-utils/src/events.ts:3`).
  - `doWaitSubscribersExecution` helper for waiting on async event subscriber completion.
  - Server bootstrap utilities (`axios ^1.13.1` for HTTP calls, `get-port ^5.1.1` for dynamic port allocation).

### Frontend (admin) tests

- **Vitest** with `@testing-library/react` (`^14.0.0`) and `@testing-library/jest-dom` (`^5.16.5`).
- Setup file: `www/vitest.setup.ts:3`.

---

## Fixture & Factory Patterns

### Integration test helpers (`integration-tests/helpers/`)

| File | Purpose |
|------|---------|
| `create-admin-user.ts` | Creates an admin user + JWT token for authenticated test requests |
| `fixtures.ts` | Common fixture data (4 symbols) |
| `seed-storefront-defaults.ts` | Seeds regions, currencies, stores, sales channels for storefront tests |
| `wait-for-index.ts` | Polls until the search index reflects seeded data |
| `retry.ts` | Generic retry wrapper for flaky async assertions |

### Integration test environment (`integration-tests/environment-helpers/`)

| File | Purpose |
|------|---------|
| `bootstrap-app.js` | Starts a full Medusa server instance for tests |
| `setup-server.js` | Configures the test server |
| `start-server-with-environment.js` | Starts server with a specific environment config |
| `use-api.js` | HTTP client helper (`axios`) for making requests to test server |
| `use-container.js` | Provides access to the Awilix IoC container in tests |
| `use-server.js` | Server lifecycle management for test suites |

### Per-package fixtures

Fixture data for unit tests lives in `__fixtures__/` directories alongside tests. Example: `packages/core/utils/src/dal/mikro-orm/__fixtures__/utils.ts` defines test entities with `variants` and `options` relations.

---

## Coverage Configuration

Coverage is gated by the `GENERATE_JEST_REPORT` environment variable in the root `jest.config.js`:

```javascript
const useCoverage = !!process.env.GENERATE_JEST_REPORT
```

`collectCoverageFrom` targets `packages/*/src/**/*.js` (compiled JS). No numeric thresholds are configured in the root config. Per-package configs do not override this.

No `vitest` coverage config was found in `www/vitest.setup.ts`.

---

## Test Categories Found

| Category | Description | Location |
|----------|-------------|----------|
| **Unit tests** | Isolated tests for utilities, service logic, DML helpers, decorators | `packages/*/src/**/__tests__/*.spec.ts` |
| **Package integration tests** | Tests a single package with a real DB instance | `packages/*/integration-tests/__tests__/`, e.g., `packages/core/utils/src/dal/mikro-orm/integration-tests/__tests__/` |
| **Module integration tests** | Tests multiple modules together against a real DB | `integration-tests/modules/__tests__/` |
| **HTTP integration tests** | Full server stack tests via HTTP requests (uses `use-api.js`) | `integration-tests/http/__tests__/` |
| **API integration tests** | End-to-end API tests against a running server | `integration-tests/api/src/` |
| **Frontend component tests** | React component tests with Vitest + Testing Library | `packages/admin/dashboard/src/**/*.spec.tsx` (Vitest) |

**CI commands (from `CLAUDE.md`):**
- All unit tests: `yarn test`
- Package integration tests: `yarn test:integration:packages`
- HTTP integration tests: `yarn test:integration:http`
- API integration tests: `yarn test:integration:api`
- Module integration tests: `yarn test:integration:modules`
