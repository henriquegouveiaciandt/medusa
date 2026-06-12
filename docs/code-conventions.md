# Code Conventions

## Formatting (Prettier)

The repository uses Prettier with the following observed configuration (from `CLAUDE.md`):

- No semicolons
- Double quotes
- 2-space indentation
- ES5 trailing commas
- Arrow functions always use parentheses

## TypeScript Configuration

- Target: `ES2021`
- Module: `Node16`
- Strict null checks: enabled
- Experimental decorators: enabled
- Path aliases per package:
  - `@models` → entity model files
  - `@types` → DTO and type definitions
  - `@services` → service dependencies
  - `@repositories` → data access layer
  - `@utils` → utility functions

## Naming Conventions

| Context | Convention |
|---|---|
| Files | `kebab-case` (e.g., `define-config.ts`, `order-module-service.ts`) |
| Types, Interfaces, Classes | `PascalCase` |
| Functions, Variables | `camelCase` |
| Constants | `SCREAMING_SNAKE_CASE` |
| Database fields | `snake_case` |

## Module Pattern

### Service Definition

Module services extend the `MedusaService` factory from `@medusajs/framework/utils`. The factory generates CRUD methods (`retrieve`, `create`, `update`, `list`, `listAndCount`, `delete`, `softDelete`, `restore`) for each registered entity.

```typescript
export class ProductModuleService extends MedusaService({ Product }) { ... }
```

### Decorator Usage

Four decorators are used on service methods, imported from `@medusajs/framework/utils`:

- `@InjectManager()` — applied to public methods; injects a fresh entity manager into the context, stripping any existing `transactionManager`. Requires `@MedusaContext` on a parameter. Default manager property is `baseRepository_`.
- `@InjectTransactionManager()` — applied to protected/private methods; wraps the method in a database transaction. If a `transactionManager` already exists in the context, passes through without wrapping.
- `@MedusaContext()` — marks a parameter as the context injection point. The annotated parameter receives the populated `Context` object at runtime.
- `@EmitEvents()` — applied to public methods; after execution, flushes accumulated events from a `MessageAggregator` by calling the service's `emitEvents_` method.

The required decorator composition for a public service method that participates in event emission:
1. `@InjectManager()` (outermost)
2. `@EmitEvents()` (inner)
3. Method body delegates to a protected method decorated with `@InjectTransactionManager()`

### Module Registration

Each module exposes a default export using `Module()` from `@medusajs/framework/utils`:

```typescript
// packages/modules/product/src/index.ts
export default Module(Modules.PRODUCT, { service: ProductModuleService })
```

### Joiner Configuration

Modules that participate in cross-module queries define a `joiner-config.ts` using `defineJoinerConfig` from `@medusajs/framework/utils`. The joiner config declares `schema`, `models`, `linkableKeys`, `primaryKeys`, and `alias` entries.

## Data Model Layer (DML)

Entities are defined using the `model` DSL from `@medusajs/framework/utils`:

```typescript
const Product = model.define("Product", {
  id: model.id({ prefix: "prod" }).primaryKey(),
  title: model.text().searchable().translatable(),
  status: model.enum(ProductUtils.ProductStatus).default(ProductUtils.ProductStatus.DRAFT),
  thumbnail: model.text().nullable(),
  variants: model.hasMany(() => ProductVariant),
})
```

Field modifiers observed: `.primaryKey()`, `.nullable()`, `.default()`, `.searchable()`, `.translatable()`. Relation types: `model.hasMany()`, `model.belongsTo()`, `model.manyToMany()`. The DML layer generates MikroORM entities at runtime via `createEntity` in `packages/core/utils/src/dml/helpers/create-mikro-orm-entity.ts`.

## Workflow Pattern

### Step Definition

Steps are created with `createStep(id, invokeFn, compensateFn?)` from `@medusajs/framework/workflows-sdk`:

```typescript
export const deletePromotionsStep = createStep(
  "delete-promotions",
  async (ids: string[], { container }) => {
    const promotionModule = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await promotionModule.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)
  },
  async (idsToRestore, { container }) => {
    if (!idsToRestore?.length) return
    const promotionModule = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await promotionModule.restorePromotions(idsToRestore)
  }
)
```

- The invoke function returns `new StepResponse(result, compensationData)`.
- The compensation function receives the `compensationData` and reverses the operation.

### Workflow Definition

Workflows are created with `createWorkflow(nameOrConfig, composerFn)`:

```typescript
export const deletePromotionsWorkflow = createWorkflow(
  "delete-promotions",
  (input: WorkflowData<{ ids: string[] }>) => {
    const result = deletePromotionsStep(input.ids)
    const hook = createHook("promotionsDeleted", { ids: input.ids })
    return new WorkflowResponse(result, { hooks: [hook] })
  }
)
```

- The composer function is a regular (non-arrow, non-async) function.
- Data manipulation inside the composer must use `transform()` — direct mutation is not permitted.
- Conditional branching uses `when()`.
- Parallel execution uses `parallelize()`.
- Cross-module data fetching uses `useQueryGraphStep()`.
- Extensibility hooks are declared with `createHook()`.

### ESLint Rules Enforced on Workflows

The custom ESLint plugin enforces the following constraints on workflow constructors and steps:
- No async workflow constructor
- No conditional expressions in workflow bodies
- No console.log calls
- No `Date` instantiation without arguments (`new Date()`) in workflows
- No non-serializable step return values
- No spread operators in workflow bodies
- No throw in `transform` callbacks
- No loops in workflow bodies
- No direct variable mutation in workflow bodies

## API Route Pattern

Route files export named HTTP method handlers. The pattern observed across `packages/medusa/src/api/`:

```typescript
export const DELETE = async (
  req: AuthenticatedMedusaRequest,
  res: MedusaResponse<HttpTypes.AdminApiKeyDeleteResponse>
) => {
  const id = req.params.id
  await deleteApiKeysWorkflow(req.scope).run({ input: { ids: [id] } })
  res.status(200).json({ id, object: "api_key", deleted: true })
}
```

Key conventions:
- Route handlers are always async.
- Services are resolved from `req.scope`, not imported directly.
- Workflows from `@medusajs/core-flows` are the standard invocation mechanism.
- `MedusaError` is thrown for domain errors, not plain `Error`.

## Error Handling

Errors are thrown using `MedusaError` from `@medusajs/framework/utils`:

```typescript
throw new MedusaError(MedusaError.Types.NOT_FOUND, `API Key with id: ${id} was not found`)
```

Observed error types: `NOT_FOUND`, `INVALID_DATA`, `NOT_ALLOWED`.

## Export Patterns

- Barrel exports: `export * from "./submodule"` patterns are used throughout.
- Named re-exports for specific items.
- Each package's `src/index.ts` aggregates public exports.

## Import Patterns

### Framework Imports

```typescript
// Utils and decorators
import { InjectManager, InjectTransactionManager, MedusaContext, MedusaError,
         MedusaService, EmitEvents, Modules } from "@medusajs/framework/utils"

// Types
import type { Context, DAL, IOrderModuleService } from "@medusajs/framework/types"

// Workflows SDK
import { WorkflowData, WorkflowResponse, createStep, createWorkflow,
         transform } from "@medusajs/framework/workflows-sdk"

// Core flows
import { deleteOrderWorkflow } from "@medusajs/core-flows"

// HTTP
import { AuthenticatedMedusaRequest, MedusaResponse } from "@medusajs/framework/http"
```

### Intra-Module Imports

Within a module, path aliases (`@models`, `@services`, `@repositories`, `@types`) are used instead of relative paths.

## Admin Dashboard Conventions

### Routing

The dashboard uses `createBrowserRouter` from `react-router-dom`. Routes are composed by the `DashboardApp` class from `src/dashboard-app/dashboard-app.tsx`. Extension routes are loaded at build time through Vite virtual modules (`virtual:medusa/routes`).

### Data Fetching

TanStack Query (`@tanstack/react-query`) is used for server-state management and caching in the dashboard.

### Component Patterns

The design system (`packages/design-system/ui/`) uses a `clx()` utility combining `clsx` and `tailwind-merge` for class composition. Button and icon components observed in the dashboard follow this pattern.

### Plugin/Extension System

The dashboard supports runtime extension through the `DashboardPlugin` interface. Extensions are registered for widgets, forms, displays, menu items, and routes. Virtual modules provide the extension points resolved at Vite build time.

## Versioning

All core packages share the same version (`2.15.5`) managed as a monorepo. The `packageManager` field locks Yarn to `3.2.1`.
