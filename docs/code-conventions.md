# Code Conventions

**Last updated:** 2026-06-11

## Naming Conventions

### Files and Directories

- **All files:** `kebab-case` — `order-module-service.ts`, `create-order.ts`, `use-data-table.tsx`
- **Test files:** `<name>.spec.ts` — `order-module-service.spec.ts`
- **Directories:** `kebab-case/` always
- Never `PascalCase` or `camelCase` for filenames

### Code Identifiers

| Kind | Convention | Example |
|------|-----------|---------|
| Classes | `PascalCase` | `OrderModuleService` |
| Interfaces / Types | `PascalCase` | `OrderDTO`, `IOrderModuleService` |
| Functions | `camelCase` | `createOrder`, `calculateTotals` |
| Variables | `camelCase` | `orderId`, `sharedContext` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_LIMIT` |
| DB/model fields | `snake_case` | `currency_code`, `created_at` |
| React components | `PascalCase` function | `OrderListTable` |
| React hooks | `use` prefix + `camelCase` | `useOrders`, `useDataTable` |

### Enum Values

Enums use `PascalCase` for the enum name and `SCREAMING_SNAKE_CASE` for values:

```typescript
export enum OrderStatus {
  PENDING = "pending",
  COMPLETED = "completed",
  CANCELLED = "cancelled",
}
```

### Interface Naming

Service interfaces are prefixed with `I`:
```typescript
export interface IOrderModuleService { ... }
```

DTO interfaces use the `DTO` suffix:
```typescript
export interface OrderDTO { id: string; status: OrderStatus; ... }
```

## Code Formatting

Configuration lives in `.prettierrc` and `.eslintrc.js`.

| Rule | Value |
|------|-------|
| Semicolons | **None** (`"semi": false`) |
| Quotes | **Double quotes** (`"`) |
| Indentation | **2 spaces** |
| Trailing commas | **ES5** (objects and arrays, not function params) |
| Arrow function parens | **Always** (`(x) => x`, never `x => x`) |
| Line length | **80 characters** (enforced by ESLint, ignores strings/URLs/comments) |
| End of file | **Newline required** |
| Object brace spacing | **Spaces inside braces** (`{ key: value }`) |

## TypeScript Conventions

### Type Annotations

- Always annotate function return types on exported/public functions
- Use `import type { ... }` for type-only imports
- Prefer interfaces over `type` aliases for object shapes
- Use `const` assertions for literal types: `as const`

```typescript
// Preferred
import type { OrderDTO, Context } from "@medusajs/framework/types"

export async function createOrder(
  data: CreateOrderDTO,
  sharedContext: Context = {}
): Promise<OrderDTO> { ... }
```

### Strict Settings

- `strictNullChecks: true` — handle `null` and `undefined` explicitly
- `noImplicitThis: true` — always annotate `this` type when needed
- `noImplicitReturns: true` — all code paths must return
- `noImplicitAny: false` — `any` is allowed but should be avoided

### Generics

Use descriptive generic names, not single letters:

```typescript
// Preferred
export class MedusaService<TEntity extends object> { ... }

// Acceptable for simple cases
function identity<T>(value: T): T { return value }
```

## Module / Service Pattern

### Service Class

Services extend `MedusaService` with a typed model map:

```typescript
import { MedusaService } from "@medusajs/framework/utils"
import { OrderDTO } from "@medusajs/framework/types"

export class OrderModuleService
  extends MedusaService<{ Order: { dto: OrderDTO } }>({ Order })
  implements IOrderModuleService
{
  // Public methods use @InjectManager — creates a fresh manager, strips txManager
  @InjectManager()
  @EmitEvents()
  async createOrders(
    data: CreateOrderDTO | CreateOrderDTO[],
    @MedusaContext() sharedContext: Context = {}
  ): Promise<OrderDTO | OrderDTO[]> {
    return await this.createOrders_(data, sharedContext)
  }

  // Protected implementation methods use @InjectTransactionManager
  @InjectTransactionManager()
  protected async createOrders_(
    data: CreateOrderDTO | CreateOrderDTO[],
    @MedusaContext() sharedContext: Context = {}
  ): Promise<OrderDTO | OrderDTO[]> { ... }
}
```

Convention: public method delegates to a `_`-suffixed protected method. The public method handles the manager lifecycle; the private method does the work.

### Decorator Usage

| Decorator | Where | Purpose |
|-----------|-------|---------|
| `@InjectManager()` | Public service methods | Injects a fresh entity manager (no transaction) |
| `@InjectTransactionManager()` | Protected `_`-suffixed methods | Injects/propagates a transaction manager |
| `@MedusaContext()` | Last parameter of service methods | Marks the shared context parameter |
| `@EmitEvents()` | Public methods that emit domain events | Triggers event emission after method completes |

## Workflow / Step Pattern

### Steps

```typescript
import { createStep, StepResponse } from "@medusajs/framework/workflows-sdk"
import { Modules } from "@medusajs/framework/utils"

export const deletePromotionsStep = createStep(
  "delete-promotions",  // unique step ID (kebab-case)
  async (ids: string[], { container }) => {
    const promotionModule = container.resolve(Modules.PROMOTION)
    await promotionModule.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)  // (result, compensationData)
  },
  async (idsToRestore, { container }) => {  // compensation
    if (!idsToRestore?.length) { return }
    const promotionModule = container.resolve(Modules.PROMOTION)
    await promotionModule.restorePromotions(idsToRestore)
  }
)
```

### Workflows

```typescript
import {
  createWorkflow,
  WorkflowData,
  WorkflowResponse,
  transform,
  when,
  parallelize,
} from "@medusajs/framework/workflows-sdk"

export const deletePromotionsWorkflow = createWorkflow(
  "delete-promotions",  // unique workflow ID (kebab-case)
  (input: WorkflowData<{ ids: string[] }>) => {
    const result = deletePromotionsStep(input.ids)
    const hook = createHook("promotionsDeleted", { ids: input.ids })
    return new WorkflowResponse(result, { hooks: [hook] })
  }
)
```

Key workflow utilities:
- `transform()` — synchronous data transformation inside a workflow (no async allowed)
- `when(id, data, condition).then(fn)` — conditional step execution
- `parallelize(...steps)` — run steps concurrently

## Error Handling

Always use `MedusaError` for domain errors. Never `throw new Error(...)` in services or workflow steps.

```typescript
import { MedusaError } from "@medusajs/framework/utils"

// Not found
if (!order) {
  throw new MedusaError(
    MedusaError.Types.NOT_FOUND,
    `Order with id: ${id} was not found`
  )
}

// Invalid state
if (order.status === "cancelled") {
  throw new MedusaError(
    MedusaError.Types.NOT_ALLOWED,
    "Cannot update a cancelled order"
  )
}

// Invalid input
if (!email) {
  throw new MedusaError(
    MedusaError.Types.INVALID_DATA,
    "Email is required"
  )
}
```

Common error types:

| Type | HTTP Status | When |
|------|-------------|------|
| `NOT_FOUND` | 404 | Resource lookup returned nothing |
| `INVALID_DATA` | 400 | Bad input, validation failure |
| `NOT_ALLOWED` | 400 | Operation not permitted in current state |
| `UNAUTHORIZED` | 401 | Missing credentials |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `CONFLICT` | 409 | Duplicate or conflicting resource |

## DML Entity Definitions

Models are defined with the `model` DSL, not direct MikroORM entity classes:

```typescript
import { model } from "@medusajs/framework/utils"

const Order = model
  .define("Order", {
    id: model.id({ prefix: "order" }).primaryKey(),
    status: model.enum(OrderStatus).default(OrderStatus.PENDING),
    currency_code: model.text(),
    email: model.text().searchable().nullable(),
    metadata: model.json().nullable(),
    items: model.hasMany(() => OrderItem, { mappedBy: "order" }),
  })
  .cascades({ delete: ["items"] })
  .indexes([{ on: ["status"], where: "deleted_at IS NULL" }])
```

## Import Order Convention

1. Node.js built-ins
2. External packages (alphabetical)
3. `@medusajs/*` packages (alphabetical)
4. Internal path aliases (`@models`, `@services`, etc.)
5. Relative imports

```typescript
import { Modules, MedusaError } from "@medusajs/framework/utils"
import type { Context, OrderDTO } from "@medusajs/framework/types"
import { Order } from "@models"
import { buildOrderFilters } from "../utils/filters"
```

## Comments

Only write a comment when the **why** is non-obvious: a workaround for a specific external behavior, a subtle invariant, or a performance reason. Do not comment what the code does — well-named identifiers already do that.

```typescript
// MikroORM flush() must be called before the event is emitted to ensure
// the data is persisted before downstream subscribers read it.
await em.flush()
await emitEvent(...)
```

Never write:
- Block comments describing what a function does (that's what the name is for)
- `// TODO` left in committed code
- Commented-out code

## Anti-Patterns to Avoid

- **Cross-module direct imports** — never `import { ProductService } from "@medusajs/product"` inside another module's service; use the DI container
- **Logic in route handlers** — handlers must be thin; all business logic goes in a workflow
- **`any` casts to silence errors** — fix the type, use a proper type guard, or use `unknown`
- **Mutable module-level state** — services are long-lived; keep all state in the DB or in scoped container registrations
- **`Promise.all` without error handling** — use `promiseAll` from `@medusajs/framework/utils` which is the project's safe wrapper
- **Inline SQL / raw queries** — use MikroORM QueryBuilder or the DML query API; raw SQL bypasses migrations and type safety
- **Skipping the workflow** for multi-step mutations — compensations/rollbacks only work when steps are inside a workflow
