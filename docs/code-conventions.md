# Code Conventions

**Last updated:** 2026-06-11

## Naming Conventions

### Files

- **TypeScript/JavaScript:** `kebab-case.ts` — `order-module-service.ts`, `delete-promotions.ts`
- **React components:** `kebab-case.tsx` — `order-edit-email.tsx`
- **Test files:** `<subject>.spec.ts` — `transform-order.spec.ts`
- **Migration files:** `Migration<YYYYMMDDHHmmss>.ts`
- **Config/entry files:** conventional names — `jest.config.js`, `tsconfig.json`, `index.ts`

### Variables, Functions, Parameters

`camelCase` — `filterableFields`, `validateAndTransformQuery`, `sharedContext`

### Classes, Interfaces, Types, Enums

`PascalCase` — `OrderModuleService`, `IOrderModuleService`, `OrderDTO`, `OrderStatus`

### Constants and Enum Values

`SCREAMING_SNAKE_CASE` for module-level constants — `deletePromotionsStepId = "delete-promotions"` is an exception (string IDs use kebab-case)

Database field names: `snake_case` — `order_id`, `created_at`, `currency_code`

### ID Prefixes

All entity IDs use a short prefix separated by `_`:

```typescript
model.id({ prefix: "order" })   // → "order_01XXXXXXXXXX"
model.id({ prefix: "promo" })   // → "promo_01XXXXXXXXXX"
```

## Code Formatting

Enforced by Prettier and ESLint. Key rules:

| Rule | Value |
|------|-------|
| Semicolons | **None** (`"semi": false`) |
| Quotes | **Double** (`"singleQuote": false`) |
| Indentation | **2 spaces** (`"tabWidth": 2`) |
| Trailing commas | **ES5** (objects/arrays/imports, not function params) |
| Arrow function parens | **Always** (`"arrowParens": "always"`) |
| Max line length | **80 characters** (strings, comments, URLs are exempt) |
| Object curly spacing | **Required** — `{ key: value }` |
| Comma dangle | Arrays/objects/imports: always; functions: never |

## TypeScript Usage

### Strict Settings (from `_tsconfig.base.json`)

- `strictNullChecks: true` — always handle `null | undefined` explicitly
- `noImplicitReturns: true` — all code paths must return
- `noImplicitAny: false` — `any` is allowed but avoid it where possible
- `noImplicitThis: true` — `this` must be typed
- `experimentalDecorators: true` — required for DI and ORM decorators
- `emitDecoratorMetadata: true` — required for Awilix DI and MikroORM

### DTOs and Types

All public API types are defined in `@medusajs/framework/types`. Module-local types live in `src/types/`. Always use the framework's shared types for cross-module data:

```typescript
import type { Context, OrderDTO, FindConfig } from "@medusajs/framework/types"
```

### Generics

Use generics sparingly. Prefer concrete types from the framework's type library over generic `T extends object` patterns when the domain type is known.

## Module Service Pattern

Services extend `MedusaService` and use decorators for cross-cutting concerns:

```typescript
export class OrderModuleService
  extends MedusaService<{ Order: { dto: OrderDTO } }>({ Order })
  implements IOrderModuleService
{
  // Public methods use @InjectManager — creates a new manager if not in a tx
  @InjectManager()
  @EmitEvents()
  async deleteOrders(
    ids: string[],
    @MedusaContext() sharedContext: Context = {}
  ) {
    return await this.deleteOrders_(ids, sharedContext)
  }

  // Protected methods use @InjectTransactionManager — joins existing tx
  @InjectTransactionManager()
  protected async deleteOrders_(
    ids: string[],
    @MedusaContext() sharedContext: Context = {}
  ) {
    await this.orderService_.softDelete(ids, sharedContext)
  }
}
```

**Rules:**
- Public methods → `@InjectManager()` + optional `@EmitEvents()`
- Protected internal methods → `@InjectTransactionManager()`
- Always pass `@MedusaContext() sharedContext: Context = {}` as the last parameter
- Name the internal version with a trailing underscore: `deleteOrders_`

## Workflow / Step Pattern

### Steps

```typescript
export const deletePromotionsStep = createStep(
  "delete-promotions",               // stable string ID
  async (ids: string[], { container }) => {
    const promotionModule = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await promotionModule.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)  // (result, compensationData)
  },
  async (idsToRestore, { container }) => {  // compensation (rollback)
    if (!idsToRestore?.length) return
    const promotionModule = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await promotionModule.restorePromotions(idsToRestore)
  }
)
```

### Workflows

```typescript
export const deletePromotionsWorkflow = createWorkflow(
  "delete-promotions",
  (input: WorkflowData<{ ids: string[] }>) => {
    const deleted = deletePromotionsStep(input.ids)
    const hook = createHook("promotionsDeleted", { ids: input.ids })
    return new WorkflowResponse(deleted, { hooks: [hook] })
  }
)
```

**Rules:**
- Export both the workflow function and a `<name>WorkflowId` string constant
- Workflow functions are **synchronous** (no `async`/`await` inside `createWorkflow`)
- Use `transform()` for data reshaping between steps
- Use `when()` for conditional step execution
- Use `parallelize()` for concurrent steps
- Always provide a compensation function for steps that mutate data

## Entity Model Pattern

Use the `model.define()` builder API (not class decorators):

```typescript
import { model } from "@medusajs/framework/utils"

const _Order = model
  .define("Order", {
    id: model.id({ prefix: "order" }).primaryKey(),
    status: model.enum(OrderStatus).default(OrderStatus.PENDING),
    email: model.text().searchable().nullable(),
    metadata: model.json().nullable(),
    items: model.hasMany<any>(() => OrderItem, { mappedBy: "order" }),
  })
  .cascades({
    delete: ["items"],
  })

export const Order = toMikroORMEntity(_Order)
```

## API Route Pattern

```typescript
export const GET = async (
  req: AuthenticatedMedusaRequest<HttpTypes.AdminGetOrderParams>,
  res: MedusaResponse<HttpTypes.AdminOrderResponse>
) => {
  const workflow = getOrderDetailWorkflow(req.scope)
  const { result } = await workflow.run({
    input: { order_id: req.params.id, fields: req.queryConfig.fields },
  })
  res.status(200).json({ order: result as HttpTypes.AdminOrder })
}
```

**Rules:**
- Use `AuthenticatedMedusaRequest<TBody, TQuery>` for authenticated routes
- Use `MedusaRequest<TBody>` for unauthenticated routes
- Always type the response with `MedusaResponse<T>`
- Call workflows, not services, from route handlers
- Access resolved services via `req.scope.resolve(...)` when needed outside workflow

## Error Handling

Always use `MedusaError` — never throw plain `Error`:

```typescript
import { MedusaError } from "@medusajs/framework/utils"

// Resource not found
throw new MedusaError(
  MedusaError.Types.NOT_FOUND,
  `Order with id: ${id} was not found`
)

// Invalid input or state
throw new MedusaError(
  MedusaError.Types.INVALID_DATA,
  "Country code cannot be changed"
)

// Forbidden operation
throw new MedusaError(
  MedusaError.Types.NOT_ALLOWED,
  "Cannot update a cancelled order"
)
```

**Error types:**

| Type | When to use |
|------|-------------|
| `NOT_FOUND` | Entity does not exist |
| `INVALID_DATA` | Invalid input, bad state, constraint violated |
| `NOT_ALLOWED` | Operation is forbidden given current state |
| `UNAUTHORIZED` | Auth failure |
| `CONFLICT` | Concurrent modification conflict |

## Async/Await

- All service methods that touch the database must be `async`
- Route handlers are always `async`
- Workflow step callbacks are `async`
- Workflow composition functions (`createWorkflow` body) are **synchronous** — steps return special proxy objects, not Promises

## Comments and Documentation

**Default: write no comments.**

Write a comment only when the reason is non-obvious:
- A subtle invariant that would surprise a reader
- A workaround for an external bug (link the issue)
- A performance-critical decision that looks naive

JSDoc is required for **exported workflow and step functions** (for API documentation generation):

```typescript
/**
 * This step deletes one or more promotions.
 */
export const deletePromotionsStep = createStep(...)
```

For internal helpers and service methods: no JSDoc needed.

## Import Order

1. External packages (`@medusajs/...`, `express`, etc.)
2. Internal framework types and utils
3. Local module imports (using path aliases: `@models`, `@services`, etc.)

No explicit blank-line enforcement, but logically group by source.

## Anti-Patterns to Avoid

- ❌ **Calling services directly from route handlers** — use workflows instead
- ❌ **Using `@InjectManager` on protected methods** — use `@InjectTransactionManager`
- ❌ **Throwing `new Error(...)` directly** — always use `MedusaError`
- ❌ **Accessing `req.body` directly** — use `req.validatedBody` (post-validation)
- ❌ **Hardcoding module resolution strings** — use `Modules.*` enum constants
- ❌ **Relative imports crossing module boundaries** — use package imports
- ❌ **Async inside `createWorkflow` body** — workflow composition is synchronous
- ❌ **Direct ORM queries in route handlers** — use Query service or workflows
- ❌ **Mutable default parameters** — use `= {}` only on `sharedContext: Context = {}`
