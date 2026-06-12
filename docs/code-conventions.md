# code-conventions.md — Code Conventions

All statements below are derived from direct repository evidence unless noted.

---

## Formatting

Observed in `CLAUDE.md` (Prettier configuration):
- No semicolons
- Double quotes
- 2-space indentation
- ES5 trailing commas
- Arrow functions always use parentheses

---

## Naming Conventions

| Target | Convention | Example |
|---|---|---|
| Files | kebab-case | `define-config.ts`, `validate-handle.ts` |
| Types / Interfaces / Classes | PascalCase | `MedusaError`, `OrderModuleService`, `AuthContext` |
| Functions / Variables | camelCase | `createStep`, `filterableFields` |
| Constants | SCREAMING_SNAKE_CASE | `ADMIN_ACTOR_TYPE`, `API_ERROR` |
| Database fields | snake_case | `actor_id`, `auth_identity_id` |
| Route directories | kebab-case or bracket notation | `api-keys/`, `[id]/` |

---

## TypeScript Configuration

Observed in `CLAUDE.md`:
- Target: ES2021
- Module: Node16
- Strict null checks enabled
- Experimental decorators enabled

---

## Export Patterns

- Barrel exports use `export * from` (observed across `index.ts` files)
- Named re-exports for specific items

---

## Path Aliases (within modules)

Observed in `CLAUDE.md` (tsconfig aliases used within module packages):
- `@models` — entity models
- `@types` — DTO and type definitions
- `@services` — service dependencies
- `@repositories` — data access layer
- `@utils` — utility functions

Example observed in `packages/modules/order/integration-tests/__tests__/index.spec.ts`:
```typescript
import { OrderModuleService } from "@services"
```

---

## Module Service Pattern

Module services extend `MedusaService<T>` from `@medusajs/framework/utils`. Services implement a typed interface (e.g. `IOrderModuleService`).

**Decorator conventions** (observed across order and api-key module services):

| Decorator | Usage |
|---|---|
| `@InjectManager()` | Applied to public methods to inject the entity manager |
| `@InjectTransactionManager()` | Applied to protected methods to inject the transaction manager |
| `@MedusaContext()` | Applied to the last parameter (typed `Context`) of service methods |
| `@EmitEvents()` | Applied alongside `@InjectManager()` on methods that emit domain events |

**Public vs protected method convention**:
- Public methods (e.g. `deleteOrders`) are decorated with `@InjectManager()` and delegate to a protected `_` suffixed method
- Protected methods (e.g. `deleteOrders_`) are decorated with `@InjectTransactionManager()` and perform the actual database operations

---

## API Route Pattern

Route files (`route.ts`) export named async functions for each HTTP method:

```typescript
export const GET = async (
  req: AuthenticatedMedusaRequest<QueryType>,
  res: MedusaResponse<ResponseType>
) => { … }

export const POST = async (
  req: AuthenticatedMedusaRequest<BodyType>,
  res: MedusaResponse<ResponseType>
) => { … }
```

Observed imports in route handlers:
- Workflows from `@medusajs/core-flows`
- Request/response types from `@medusajs/framework/http`
- Container keys from `@medusajs/framework/utils`
- `refetchEntity` / `refetchEntities` from `@medusajs/framework/http`

Services are resolved from `req.scope` (the Awilix container):
```typescript
const service = req.scope.resolve(ContainerRegistrationKeys.QUERY)
```

---

## Middleware Registration Pattern

Each resource's `middlewares.ts` exports a named `MiddlewareRoute[]` array, aggregated in `packages/medusa/src/api/middlewares.ts`:

```typescript
export const adminProductRoutesMiddlewares: MiddlewareRoute[] = [
  {
    method: ["GET"],
    matcher: "/admin/products",
    middlewares: [
      validateAndTransformQuery(AdminGetProductsParams, QueryConfig.listProductQueryConfig),
    ],
    policies: [{ resource: Entities.product, operation: PolicyOperation.read }],
  },
  …
]
```

---

## Workflow Step Pattern

Steps are defined with `createStep(nameOrConfig, invokeFn, compensateFn?)` from `@medusajs/framework/workflows-sdk`:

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

Key observations:
- `createStep` must be called outside a workflow composer (it registers itself in a global context when invoked inside `createWorkflow`)
- The second argument to `StepResponse(result, compensationData)` sets what is passed to the compensation function
- Compensation functions receive `idsToRestore` (the second `StepResponse` argument) or `result` if no second argument is provided

---

## Workflow Composition Pattern

Workflows are defined with `createWorkflow(nameOrConfig, composer)` from `@medusajs/framework/workflows-sdk`:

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

Key observations:
- The composer function cannot be an arrow function or async function (enforced by the SDK)
- `transform()` is used when direct data manipulation is needed inside the composer
- `when()` supports conditional step execution
- `parallelize()` supports parallel step execution
- `createHook()` declares extensibility points
- `useQueryGraphStep()` is available for querying data within workflows

The composer runs in a special global context set by `createWorkflow`. Calling step functions inside the composer binds them to the workflow's `CreateWorkflowComposerContext` via `stepBinder`.

---

## Error Handling Pattern

The repository uses `MedusaError` from `@medusajs/framework/utils` for all application errors:

```typescript
throw new MedusaError(
  MedusaError.Types.NOT_FOUND,
  `Order with id: ${id} was not found`
)
```

Observed `MedusaError.Types` values:
- `DB_ERROR` → `"database_error"`
- `DUPLICATE_ERROR` → `"duplicate_error"`
- `INVALID_ARGUMENT` → `"invalid_argument"`
- `INVALID_DATA` → `"invalid_data"`
- `UNAUTHORIZED` → `"unauthorized"`
- `FORBIDDEN` → `"forbidden"`
- `NOT_FOUND` → `"not_found"`
- `NOT_ALLOWED` → `"not_allowed"`
- `UNEXPECTED_STATE` → `"unexpected_state"`
- `CONFLICT` → `"conflict"`
- `PAYMENT_AUTHORIZATION_ERROR` → `"payment_authorization_error"`

Observed `MedusaError.Codes` values:
- `INSUFFICIENT_INVENTORY` → `"insufficient_inventory"`
- `CART_INCOMPATIBLE_STATE` → `"cart_incompatible_state"`

---

## Common Framework Imports

Observed across production source files:

```typescript
// Decorators and utilities
import {
  InjectManager,
  InjectTransactionManager,
  MedusaContext,
  MedusaError,
  MedusaService,
  EmitEvents,
  Modules,
  ContainerRegistrationKeys,
} from "@medusajs/framework/utils"

// Types
import type { Context, DAL, IOrderModuleService } from "@medusajs/framework/types"

// HTTP
import {
  AuthenticatedMedusaRequest,
  MedusaResponse,
  refetchEntity,
  refetchEntities,
} from "@medusajs/framework/http"

// Workflows
import {
  WorkflowData,
  WorkflowResponse,
  createStep,
  createWorkflow,
  StepResponse,
  transform,
} from "@medusajs/framework/workflows-sdk"

// Core flows
import { deleteOrderWorkflow } from "@medusajs/core-flows"
```

---

## Feature Flag Pattern

Feature flags are checked in production route handlers using `FeatureFlag.isFeatureEnabled(flagKey)`. Example observed in `packages/medusa/src/api/admin/products/route.ts`:

```typescript
if (FeatureFlag.isFeatureEnabled(IndexEngineFeatureFlag.key)) {
  // alternate code path
}
```

Feature flag definitions are in `packages/medusa/src/feature-flags/`. Environment variable activation is observed in tests via `env: { MEDUSA_FF_VIEW_CONFIGURATIONS: true }`.
