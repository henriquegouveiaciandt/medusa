# Code Conventions

**Last updated:** 2026-06-11

## Naming Conventions

### Classes

PascalCase, descriptive of role. Suffixes are systematically used per layer:

| Suffix / pattern | Layer | Example |
|-----------------|-------|---------|
| `<Domain>ModuleService` | Module service | `OrderModuleService`, `CartModuleService`, `TaxModuleService` |
| `MikroOrmBaseRepository` | Base repository | `packages/core/utils/src/dal/mikro-orm/mikro-orm-repository.ts:90` |
| `<Domain>Service` | Internal sub-service | `TaxRateService`, `TaxProviderService` |
| `<Provider>EventBusService` | Event bus provider | `RedisEventBusService` (`packages/modules/event-bus-redis/src/services/event-bus-redis.ts:50`) |
| `DashboardApp` | Admin app class | `packages/admin/dashboard/src/dashboard-app/dashboard-app.tsx:53` |
| `RemoteQuery` | Cross-module query class | `packages/core/modules-sdk/src/remote-query/remote-query.ts:23` |
| `FlagRouter` | Feature flag class | `packages/core/framework/src/feature-flags/flag-router.ts:4` |
| `MiddlewareFileLoader` | Loader class | `packages/core/framework/src/http/middleware-file-loader.ts:25` |
| `MikroORMEntity` | Dynamically constructed entity | `packages/core/utils/src/dml/helpers/create-mikro-orm-entity.ts:52` |
| `ManyToMany`, `BelongsTo` | DML relation types | `packages/core/utils/src/dml/relations/many-to-many.ts:14` |
| `LocalWorkflow` | Workflow runner | `packages/core/orchestration/src/workflow/local-workflow.ts:33` |

### Interfaces

PascalCase, often prefixed with `I` for module service interfaces:

| Pattern | Example |
|---------|---------|
| `I<Domain>ModuleService` | `IOrderModuleService`, `ITaxModuleService` (`packages/core/types/src/`) |
| `IModuleService` | Base module service interface (`packages/core/types/src/modules-sdk/index.ts:322`) |
| No prefix for general interfaces | `Logger` (`packages/core/types/src/logger/index.ts:1`), `AuthContext` (`packages/core/framework/src/http/types.ts:209`) |
| `RemoteQueryEntryPoints` | Entry point map interfaces (`packages/core/types/src/modules-sdk/remote-query-entry-points.ts:4`) |

### Type Aliases

PascalCase, descriptive nouns or compound noun phrases:

| Pattern | Example |
|---------|---------|
| DTO suffix for data transfer objects | `OrderDTO`, `TaxRateDTO`, `FileDTO` |
| `*Props` for filterable/query params | `FilterableTaxRateProps`, `FilterableProductProps` |
| `*Options` for configuration | `RelationshipOptions`, `ServeOptions` |
| `*Config` for config shapes | `MiddlewaresConfig`, `ConfigModule` |
| `*Handler` for function types | `MedusaRequestHandler`, `MedusaErrorHandlerFunction` |
| `*Input` / `*Output` for workflow I/O | `UseQueryGraphStepInput`, `CreateServiceZonesWorkflowOutput` |
| `InjectedDependencies` | Constructor injection bag in each module service |

### Functions

camelCase, verb-first:

| Pattern | Example |
|---------|---------|
| `create<Resource>` | `createWorkflow`, `createStep`, `createMedusaMikroOrmEventSubscriber` |
| `register<Resource>` | `registerMedusaModule`, `registerDevServerResource` |
| `load<Resource>` | `loadConfig`, `featureFlagsLoader`, `moduleLoader` |
| `get<Resource>` | `getAuthContextFromSession`, `getApiKeyInfo`, `getCachedLoadedModules` |
| `format<X>` | `formatException` |
| `is<Predicate>` | `isString`, `isPresent`, `isMedusaError`, `isManyToMany` |
| Step functions | Prefixed with verb matching action: `deletePromotionsStep`, `useQueryGraphStep` |
| Workflow functions | `deletePromotionsWorkflow`, `createOrderWorkflow` |

### Variables and Constants

- **Local variables / parameters:** camelCase — `actorType`, `authTypes`, `sharedContext`
- **Class private fields (ES private):** `#fieldName` — `#errorHandler`, `#middleware`, `#loadHttpResources` (`packages/core/framework/src/http/middleware-file-loader.ts`)
- **Protected class members:** `fieldName_` (trailing underscore convention) — `baseRepository_`, `taxRateService_`, `container_`, `logger_`
- **Module-level constants:** SCREAMING_SNAKE_CASE — `QUERY_RUNNER_RELEASED`, `TRANSACTION_STARTED`, `API_ERROR`, `INVALID_REQUEST_ERROR`, `SESSION_AUTH`, `ADMIN_ACTOR_TYPE`
- **Enum members:** SCREAMING_SNAKE_CASE — `PostgresError.DUPLICATE_ERROR`, `MedusaError.Types.NOT_FOUND`

### Files

kebab-case everywhere:

- `order-module-service.ts`, `create-mikro-orm-entity.ts`, `inject-manager.ts`
- `authenticate-middleware.ts`, `exception-formatter.ts`, `error-handler.ts`
- Route files are always named `route.ts`; validator files `validators.ts`; step files `<verb>-<noun>.ts`

### Database fields

snake_case — `actor_id`, `actor_type`, `auth_identity_id`, `tax_rate_id`, `created_at`, `updated_at`, `deleted_at`.

---

## Formatting Rules

From `.prettierrc` (root):

| Rule | Value |
|------|-------|
| `semi` | `false` — no semicolons |
| `singleQuote` | `false` — double quotes |
| `tabWidth` | `2` — 2-space indentation |
| `trailingComma` | `"es5"` — trailing commas where valid in ES5 |
| `arrowParens` | `"always"` — always parenthesize arrow function args |
| `endOfLine` | `"auto"` |
| Tailwind class sorting | `prettier-plugin-tailwindcss` for `packages/admin/dashboard/src/**` and `packages/design-system/ui/src/**` |

**No explicit line length limit** is configured in `.prettierrc`. Prettier's default of 80 applies.

ESLint version: `^8.40.0`. Config: `.eslintrc.js` (root). A custom `@medusajs/eslint-plugin` is maintained at `packages/eslint-plugin/`.

---

## Type System Usage

### TypeScript compiler options (from `_tsconfig.base.json`)

| Option | Value |
|--------|-------|
| `target` | `ES2021` |
| `module` | `Node16` |
| `moduleResolution` | `Node16` |
| `strictNullChecks` | `true` |
| `strictFunctionTypes` | `true` |
| `noImplicitReturns` | `true` |
| `noImplicitThis` | `true` |
| `noImplicitAny` | `false` — implicit `any` is allowed |
| `emitDecoratorMetadata` | `true` |
| `experimentalDecorators` | `true` |
| `allowJs` | `true` |
| `noUnusedLocals` | `true` |

### Interface vs type alias preference

Both are used; the distinction follows a clear pattern:
- **`interface`** for extendable shapes: DTO definitions, module service contracts (`IOrderModuleService`), request/response shapes (`MedusaRequest`), config shapes (`ConfigModule`), logger contract (`Logger`).
- **`type`** for unions, intersections, computed types, and utility shapes: `MedusaResponse<Body>`, `MedusaRequestHandler`, `InjectedDependencies`, `AuthType`, `WorkflowDataProperties`.

### Generics

Generics are used extensively:
- `MedusaRequest<Body, QueryFields>` — typed request body and query
- `MedusaResponse<Body>` — typed response body
- `MikroOrmBaseRepository<T extends object>` — typed entity repository
- `createStep<TInvokeInput, TInvokeResultOutput, TInvokeResultCompensateInput>` — fully typed step pipeline
- `createWorkflow<TData, TResult, THooks>` — typed workflow I/O and hooks
- `UseQueryGraphStepInput<TEntry, TIsList>` — typed remote query input

### DML (Data Modeling Language)

The project uses a custom declarative entity builder (`packages/core/utils/src/dml/entity-builder.ts:EntityBuilder`) to define models. Entities are defined programmatically with type inference via `InferEntityType`. Relation helpers (`ManyToMany`, `BelongsTo`, `hasMany`) are classes found in `packages/core/utils/src/dml/relations/`. The DML builder generates MikroORM entity classes at runtime via `createEntity` (`packages/core/utils/src/dml/helpers/create-mikro-orm-entity.ts:51`) — no static `@Entity()`/`@Column()` decorators on model files.

---

## Async Patterns

All application code uses `async/await` throughout. No Promise chaining (`.then()/.catch()`) or RxJS/Observable patterns were found in backend source. Key observations:

- **Module service public methods:** `async` with `@InjectManager()` decorator
- **Module service internal methods:** `async` with `@InjectTransactionManager()` decorator
- **Workflow steps:** `async` invocation function passed to `createStep`
- **Route handlers:** `async (req, res) =>` pattern
- **Parallel operations:** `Promise.all()` is used in module services for parallel async tasks (e.g., `FileModuleService.createFiles` uses `Promise.all(input.map(...))` at `packages/modules/file/src/services/file-module-service.ts:48`)

---

## Error Handling Style

### Custom exception class

`MedusaError extends Error` — defined in `packages/core/utils/src/common/errors.ts:32`.

Constructor: `new MedusaError(type: string, message: string, code?: string)`

**Error type constants** (`MedusaError.Types` / `MedusaErrorTypes`):

| Constant | String value |
|----------|-------------|
| `DB_ERROR` | `"database_error"` |
| `DUPLICATE_ERROR` | `"duplicate_error"` |
| `INVALID_ARGUMENT` | `"invalid_argument"` |
| `INVALID_DATA` | `"invalid_data"` |
| `UNAUTHORIZED` | `"unauthorized"` |
| `FORBIDDEN` | `"forbidden"` |
| `NOT_FOUND` | `"not_found"` |
| `NOT_ALLOWED` | `"not_allowed"` |
| `UNEXPECTED_STATE` | `"unexpected_state"` |
| `CONFLICT` | `"conflict"` |
| `UNKNOWN_MODULES` | `"unknown_modules"` |
| `PAYMENT_AUTHORIZATION_ERROR` | `"payment_authorization_error"` |
| `PAYMENT_REQUIRES_MORE_ERROR` | `"payment_requires_more_error"` |

**Error code constants** (`MedusaError.Codes`):

| Constant | String value |
|----------|-------------|
| `INSUFFICIENT_INVENTORY` | `"insufficient_inventory"` |
| `CART_INCOMPATIBLE_STATE` | `"cart_incompatible_state"` |
| `UNKNOWN_MODULES` | `"unknown_modules"` |

### Usage pattern

```typescript
// In a module service or workflow step
throw new MedusaError(
  MedusaError.Types.NOT_FOUND,
  `Order with id: ${id} was not found`
)

throw new MedusaError(
  MedusaError.Types.NOT_ALLOWED,
  "Cannot update a cancelled order"
)
```

### Error propagation

- No `try/catch` in route handlers; errors bubble up to the global `coreErrorHandler` middleware.
- Workflow steps may catch errors internally; uncaught errors trigger the workflow compensation chain.
- PostgreSQL-level errors are translated to `MedusaError` instances by `formatException` (`packages/core/framework/src/http/middlewares/exception-formatter.ts:10`).
- `isMedusaError(error)` static method is available for type-guarding: `packages/core/utils/src/common/errors.ts:65`.

---

## Logging Patterns

### Logger interface

Defined in `packages/core/types/src/logger/index.ts:1`:

```typescript
interface Logger {
  panic(data: unknown): void
  shouldLog(level: string): boolean
  setLogLevel(level: string): void
  unsetLogLevel(): void
  activity(message: string, config?: unknown): string
  progress(activityId: string, message: string): void
  error(messageOrError: string | Error, error?: Error): void
  failure(activityId: string, message: string): unknown
  success(activityId: string, message: string): Record<string, unknown>
  silly(message: string): void
  debug(message: string): void
  verbose(message: string): void
  http(message: string): void
  info(message: string): void
  warn(message: string): void
  log(...args: unknown[]): void
}
```

### Instantiation pattern

- **CLI tools:** `winston.createLogger(options)` directly — `packages/cli/create-medusa-app/src/utils/logger.ts:10`.
- **Runtime (framework):** Logger is registered in the Awilix container under `ContainerRegistrationKeys.LOGGER` and resolved via `req.scope.resolve(ContainerRegistrationKeys.LOGGER)` in the error handler.
- **In module services / decorators:** `this.__container__.logger` (if available) with fallback to `console` — observed in `EmitEvents` decorator (`packages/core/utils/src/modules-sdk/decorators/emit-events.ts`).

### Log levels used in error handler

- `logger.error(err)` — for HTTP 500+ errors
- `logger.info(err.message)` — for HTTP 4xx errors (`packages/core/framework/src/http/middlewares/error-handler.ts:88-91`)
- `logger.warn(...)` — in middleware loaders for configuration warnings

Logging is unstructured string-based (not JSON) at the call sites in source; the CLI uses Winston which can be configured externally.

---

## Decorator Usage

All decorators are TypeScript experimental decorators (`experimentalDecorators: true`). They are **method-level** and **parameter-level** only — no class-level decorators except on dynamically-constructed MikroORM entities.

### Method decorators (applied to module service methods)

| Decorator | Applies to | Source | Purpose |
|-----------|-----------|--------|---------|
| `@InjectManager()` | Public module service methods | `packages/core/utils/src/modules-sdk/decorators/inject-manager.ts:5` | Forks a fresh MikroORM entity manager; injects it into the shared context |
| `@InjectTransactionManager()` | Protected internal methods | `packages/core/utils/src/modules-sdk/decorators/inject-transaction-manager.ts:4` | Wraps the method in a MikroORM transaction; injects transaction manager into context |
| `@EmitEvents()` | Public module service methods that mutate state | `packages/core/utils/src/modules-sdk/decorators/emit-events.ts:11` | After method completion, flushes buffered domain events from the `MessageAggregator` |

### Parameter decorator

| Decorator | Applies to | Source | Purpose |
|-----------|-----------|--------|---------|
| `@MedusaContext()` | Last parameter of methods decorated with `@InjectManager` or `@InjectTransactionManager` | `packages/core/utils/src/modules-sdk/decorators/context-parameter.ts` | Marks the parameter index where the shared context object is injected at runtime |

### Typical stacking pattern

```typescript
@InjectManager()
@EmitEvents()
async createTaxRates(
  data: CreateTaxRateDTO[],
  @MedusaContext() sharedContext: Context = {}
): Promise<TaxRateDTO[]> { ... }

@InjectTransactionManager()
protected async createTaxRates_(
  data: CreateTaxRateDTO[],
  @MedusaContext() sharedContext: Context = {}
) { ... }
```

Source: `packages/modules/tax/src/services/tax-module-service.ts:96-117`

### MikroORM entity decorators (dynamic)

Entity-level decorators (`@Entity`, `@Property`, `@ManyToOne`, etc.) are applied **programmatically** at runtime by the DML helper `createEntity` using `Object.defineProperty` and reflection APIs. They are not written statically in model files. Source: `packages/core/utils/src/dml/helpers/create-mikro-orm-entity.ts:51`.

---

## Anti-patterns Observed

The following were noted during codegraph traversal. They are documented neutrally as observations.

1. **`@ts-ignore` and `@ts-expect-error` in module services:** Multiple module service methods use `// @ts-ignore` on `super(...arguments)` calls and `// @ts-expect-error` on overloaded method signatures. This is a recurring pattern across all modules that extend `MedusaService`. Example: `packages/modules/tax/src/services/tax-module-service.ts:73, 84, 91`.

2. **`// @ts-ignore` in constructor super calls:** The pattern `// @ts-ignore\nsuper(...arguments)` appears in every module service constructor due to how `MedusaService` is structured with dynamic base class generation.

3. **Commented-out code with TODO references:** Several sections have commented-out blocks referencing specific GitHub issue numbers (e.g., `// TODO: Comment temporarely and we will re enable it in the near future #14478` in `packages/modules/event-bus-redis/src/services/event-bus-redis.ts`). These are tracked technical deferrals, not abandoned code.

4. **`noImplicitAny: false`:** The TypeScript config permits implicit `any`, meaning type-unsafe code can pass compilation. This is a deliberate trade-off given the dynamic nature of the module registration and IoC container system.
