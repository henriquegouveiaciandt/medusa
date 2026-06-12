# Code Conventions

## Formatting (Prettier)

- No semicolons
- Double quotes for strings
- 2-space indentation
- ES5 trailing commas
- Arrow functions always use parentheses around parameters

## TypeScript

- Target: ES2021, module: Node16
- Strict null checks enabled
- Experimental decorators enabled
- Path aliases in `tsconfig.json`: `@models`, `@types`, `@services`, `@repositories`, `@utils`

## Naming Conventions

| Kind | Convention | Example |
|---|---|---|
| Files | kebab-case | `define-middlewares.ts`, `order-module-service.ts` |
| Types, Interfaces, Classes | PascalCase | `MedusaRequest`, `OrderModuleService` |
| Functions, Variables | camelCase | `createWorkflow`, `filterableFields` |
| Constants | SCREAMING_SNAKE_CASE | `ADMIN_ACTOR_TYPE` |
| Database / entity fields | snake_case | `actor_id`, `auth_identity_id` |
| Service class names | `<Domain>Service` suffix | `ApiKeyModuleService`, `CartModuleService` |
| Workflow IDs | kebab-case string literal | `"delete-promotions"`, `"delete-orders"` |
| Step IDs | kebab-case string literal | `"delete-promotions"`, `"compensate-payment-if-needed"` |

## Export Patterns

- Barrel exports via `export * from` in `index.ts` files
- Named re-exports for specific items when a subset needs to be surfaced
- HTTP handler files export named functions matching HTTP verbs: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`

## Module Service Pattern

Module services extend `MedusaService<T>({ Model })` from `@medusajs/framework/utils`, which auto-generates `retrieve`, `create`, `update`, `list`, `listAndCount`, `delete`, `softDelete`, `restore` methods.

Public methods use `@InjectManager()` + `@EmitEvents()` + `@MedusaContext()`:

```typescript
@InjectManager()
@EmitEvents()
async deleteOrders(ids: string[], @MedusaContext() sharedContext: Context = {}) {
  return await this.deleteOrders_(ids, sharedContext)
}
```

Protected (internal) methods use `@InjectTransactionManager()` + `@MedusaContext()`:

```typescript
@InjectTransactionManager()
protected async deleteOrders_(ids: string[], @MedusaContext() sharedContext: Context = {}) {
  await this.orderService_.softDelete(ids, sharedContext)
}
```

Decorator semantics:
- `@InjectManager()` — injects a fresh entity manager into `sharedContext.manager`; used on public methods to avoid inheriting an outer transaction
- `@InjectTransactionManager()` — wraps the method in a database transaction; used on write operations; reuses existing transaction if one is already present in context
- `@MedusaContext()` — marks which parameter receives the shared context; required for the other decorators to work
- `@EmitEvents()` — injects a `MessageAggregator` into context and flushes collected domain events after the method completes

Source: `packages/core/utils/src/modules-sdk/decorators/`

## Workflow Pattern

Workflows are defined with `createWorkflow(id, composer)`. The composer receives a `WorkflowData<TInput>` placeholder and returns a `WorkflowResponse<TResult>`. Source: `packages/core/workflows-sdk/src/utils/composer/create-workflow.ts`.

Steps are defined with `createStep(id, invokeFn, compensateFn?)`. The invoke function returns `new StepResponse(result, compensationData)`. The compensation function receives `compensationData` and performs rollback.

```typescript
export const deletePromotionsStep = createStep(
  "delete-promotions",
  async (ids: string[], { container }) => {
    const module = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await module.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)
  },
  async (idsToRestore, { container }) => {
    if (!idsToRestore?.length) return
    const module = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await module.restorePromotions(idsToRestore)
  }
)
```

Workflows can use `transform()` for data manipulation, `when()` for conditional steps, `parallelize()` for concurrent steps, `useQueryGraphStep()` to fetch data, and `createHook()` to emit lifecycle events. Workflows can be run as steps with `.runAsStep()`.

## Error Handling Pattern

All errors thrown from services and workflow steps use `MedusaError`:

```typescript
import { MedusaError } from "@medusajs/framework/utils"

throw new MedusaError(MedusaError.Types.NOT_FOUND, `Order with id: ${id} was not found`)
throw new MedusaError(MedusaError.Types.INVALID_DATA, "Invalid input")
throw new MedusaError(MedusaError.Types.NOT_ALLOWED, "Cannot update a cancelled order")
```

Email validation uses `validateEmail` from `@medusajs/framework/utils`. Input validation is done early in the service or workflow step before any persistence.

## API Route Handler Pattern

Route handlers are thin: resolve the workflow, run it with `req.scope`, return a typed JSON response. No business logic lives in route handlers.

```typescript
export const DELETE = async (req: AuthenticatedMedusaRequest, res: MedusaResponse<...>) => {
  const { id } = req.params
  await deleteOrderWorkflow(req.scope).run({ input: { id } })
  res.status(200).json({ id, object: "order", deleted: true })
}
```

## Framework Import Paths

```typescript
// Decorators, service base, utilities, error types
import { InjectManager, InjectTransactionManager, MedusaContext, MedusaError,
         MedusaService, EmitEvents, Modules } from "@medusajs/framework/utils"

// Shared types
import type { Context, DAL, IOrderModuleService } from "@medusajs/framework/types"

// Workflow primitives
import { WorkflowData, WorkflowResponse, createStep, createWorkflow,
         transform } from "@medusajs/framework/workflows-sdk"

// Pre-built workflows
import { deleteOrderWorkflow } from "@medusajs/core-flows"

// HTTP types
import { AuthenticatedMedusaRequest, MedusaResponse } from "@medusajs/framework/http"

// Middleware registration
import { defineMiddlewares } from "@medusajs/framework/http"
```

## Admin Dashboard Conventions

- Component files use `.tsx` extension
- UI utility function `clx` from `packages/design-system/ui/src/utils/clx.ts` merges Tailwind classes: `clx(...args)` wraps `clsx` + `twMerge`
- Routes, widgets, and custom fields are discovered and code-generated by `@medusajs/admin-vite-plugin` at build time
- The `DashboardApp` class (`packages/admin/dashboard/src/dashboard-app/dashboard-app.tsx`) wires all plugin-contributed routes, widgets, menus, forms, and i18n at initialization

## ESLint

Custom ESLint plugin in `packages/eslint-plugin/` enforces Medusa-specific rules, including:
- Service scope rules (verifying decorator usage on `MedusaService` subclasses)
- `isServiceClass` predicate: a class is considered a service if it extends `MedusaService(...)` or its name ends with `Service`
