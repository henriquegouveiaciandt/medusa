# Code Conventions

## Formatting (Prettier)

Config at `.prettierrc` (root):

```json
{
  "endOfLine": "auto",
  "semi": false,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "es5",
  "arrowParens": "always",
  "overrides": [
    {
      "files": "./packages/admin/dashboard/src/**/*.{ts,tsx}",
      "options": { "plugins": ["prettier-plugin-tailwindcss"] }
    },
    {
      "files": "./packages/design-system/ui/src/**/*.{ts,tsx}",
      "options": { "plugins": ["prettier-plugin-tailwindcss"] }
    }
  ]
}
```

Key rules: no semicolons, double quotes, 2-space indent, ES5 trailing commas, always parentheses in arrow functions.

## Naming Conventions

| Entity | Convention | Example |
|--------|-----------|---------|
| Files | kebab-case | `order-module-service.ts`, `define-config.ts` |
| Classes | PascalCase | `OrderModuleService`, `MedusaError` |
| Interfaces | PascalCase | `IOrderModuleService`, `MedusaRequest` |
| Type aliases | PascalCase | `AuthContext`, `MedusaResponse` |
| Functions | camelCase | `createStep`, `defineMiddlewares` |
| Variables | camelCase | `analyticsProviderService_` |
| Constants | SCREAMING_SNAKE_CASE | `ADMIN_ACTOR_TYPE`, `AnalyticsProviderRegistrationPrefix` |
| DB / entity fields | snake_case | `actor_id`, `auth_identity_id`, `created_at` |
| Private service fields | camelCase with trailing `_` | `analyticsProviderService_`, `logger_`, `config_` |

## TypeScript Patterns

**Strict null checks enabled.** Experimental decorators enabled.

**Import style**: named imports preferred; barrel exports via `export * from` in index files.

**Path aliases** (configured in per-package `tsconfig.json`):
- `@models` — MikroORM entity models
- `@types` — DTO and type definitions
- `@services` — service dependencies
- `@repositories` — data access layer
- `@utils` — utility functions

**Framework import paths:**

```typescript
import { InjectManager, MedusaContext, MedusaError, MedusaService, EmitEvents, Modules } from "@medusajs/framework/utils"
import type { Context, DAL, IOrderModuleService } from "@medusajs/framework/types"
import { WorkflowData, WorkflowResponse, createStep, createWorkflow, transform } from "@medusajs/framework/workflows-sdk"
import { AuthenticatedMedusaRequest, MedusaResponse } from "@medusajs/framework/http"
import { HttpTypes } from "@medusajs/framework/types"
```

## Module Service Pattern

Services extend `MedusaService` and use decorators for cross-cutting concerns. Public methods use `@InjectManager()`, protected transaction methods use `@InjectTransactionManager()`. Every method that uses the shared context must annotate it with `@MedusaContext()`.

```typescript
export class OrderModuleService
  extends MedusaService<{ Order: { dto: OrderDTO } }>({ Order })
  implements IOrderModuleService
{
  @InjectManager()
  @EmitEvents()
  async deleteOrders(ids: string[], @MedusaContext() sharedContext: Context = {}) {
    return await this.deleteOrders_(ids, sharedContext)
  }

  @InjectTransactionManager()
  protected async deleteOrders_(ids: string[], @MedusaContext() sharedContext: Context = {}) {
    await this.orderService_.softDelete(ids, sharedContext)
  }
}
```

**Reference**: `packages/modules/order/src/services/order-module-service.ts`, `packages/modules/api-key/src/services/api-key-module-service.ts`

## Decorators in Use

| Decorator | Purpose | Source |
|-----------|---------|--------|
| `@InjectManager()` | Inject ORM entity manager on public methods | `packages/core/utils/src/modules-sdk/decorators/inject-manager.ts` |
| `@InjectTransactionManager()` | Inject transaction manager on protected methods | `packages/core/utils/src/modules-sdk/decorators/` |
| `@MedusaContext()` | Mark parameter as shared context receiver | `packages/core/utils/src/modules-sdk/` |
| `@EmitEvents()` | Emit domain events after operation completes | `packages/core/utils/src/modules-sdk/` |
| `@BeforeCreate`, `@OnInit` | MikroORM lifecycle hooks on entities | `@medusajs/framework/mikro-orm/core` |

## Async Patterns

All service methods and route handlers are `async/await`. No raw Promise chains or callbacks in application code.

Default value for context parameters: `@MedusaContext() sharedContext: Context = {}`.

## Error Handling

**`MedusaError`** is the standard error class, used throughout services, workflows, and routes.

```typescript
// packages/core/utils/src/common/errors.ts
throw new MedusaError(MedusaError.Types.NOT_FOUND, `Order with id: ${id} was not found`)
throw new MedusaError(MedusaError.Types.INVALID_DATA, `Cannot update a cancelled order`)
throw new MedusaError(MedusaError.Types.NOT_ALLOWED, `Operation not permitted`)
throw new MedusaError(MedusaError.Types.UNEXPECTED_STATE, `Unexpected error: ${error.message}`)
```

**Full error types** (`MedusaError.Types`):
- `DB_ERROR` — database errors
- `DUPLICATE_ERROR`
- `INVALID_ARGUMENT`
- `INVALID_DATA` — invalid input or state
- `UNAUTHORIZED`
- `FORBIDDEN`
- `NOT_FOUND` — resource not found
- `NOT_ALLOWED` — operation not permitted
- `UNEXPECTED_STATE` — unexpected system state
- `CONFLICT`
- `UNKNOWN_MODULES`
- `PAYMENT_AUTHORIZATION_ERROR`
- `PAYMENT_REQUIRES_MORE_ERROR`

**Error codes** (`MedusaError.Codes`): `INSUFFICIENT_INVENTORY`, `CART_INCOMPATIBLE_STATE`, `UNKNOWN_MODULES`.

Validation errors are often extracted into helper functions:

```typescript
// packages/core/core-flows/src/order/utils/order-validation.ts
export function throwIfOrderIsCancelled({ order }: { order: OrderDTO }) {
  if (order.status === OrderStatus.CANCELED) {
    throw new MedusaError(MedusaError.Types.INVALID_DATA, `Order with id ${order.id} has been canceled.`)
  }
}
```

## Logging

**Logger interface** (`packages/core/types/src/logger/index.ts`):

```typescript
export interface Logger {
  panic(data: unknown): void
  error(messageOrError: string | Error, error?: Error): void
  warn(message: string): void
  info(message: string): void
  debug(message: string): void
  verbose(message: string): void
  http(message: string): void
  silly(message: string): void
  activity(message: string): string
  progress(activityId: string, message: string): void
  failure(activityId: string, message: string): unknown
  success(activityId: string, message: string): Record<string, unknown>
  log(...args: unknown[]): void
}
```

Logger is injected via DI: services declare `protected readonly logger_: Logger` and receive it through the constructor injection pattern.

Usage in module services:

```typescript
this.logger_.warn(`Invalid priority value: ${finalOptions.priority}`)
this.logger_.debug(`Tracking event: '${data.event}', actor_id: '${data.actor_id}'`)
```

## Workflow Pattern

Steps use `createStep(name, invokeFn, compensateFn?)`. Invoke function must return `new StepResponse(result, compensationData?)`. Compensation function handles rollback.

Workflows use `createWorkflow(name, composerFn)`. Composer must be a regular (non-arrow, non-async) function. Data manipulation inside the composer must use `transform()`.

```typescript
// Step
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

// Workflow
export const deletePromotionsWorkflow = createWorkflow(
  "delete-promotions",
  (input: WorkflowData<{ ids: string[] }>) => {
    const result = deletePromotionsStep(input.ids)
    const hook = createHook("promotionsDeleted", { ids: input.ids })
    return new WorkflowResponse(result, { hooks: [hook] })
  }
)
```

## Comments

No comments by default. Only add when a non-obvious constraint, invariant, workaround, or surprising behavior needs explanation. No docstrings on obvious methods. No `// Added for X` or `// Used by Y` comments.

## Export Patterns

- Barrel re-exports via `export * from` in `index.ts` files
- Named re-exports for specific public items
- Internal implementation files not re-exported from module index
