# Code Conventions

**Last updated:** 2026-06-11

## Naming Conventions

### Variables and Functions

- **camelCase** for all variables and functions: `sharedContext`, `createOrder`, `filterableFields`
- Async functions do not use an `async` prefix — name by what they do: `createOrder`, not `asyncCreateOrder`
- Private/protected methods use trailing underscore: `createOrder_`, `deleteOrders_`

### Classes and Interfaces

- **PascalCase**: `OrderModuleService`, `ApiKeyModuleService`, `MedusaError`
- Interfaces and type aliases also **PascalCase**: `IOrderModuleService`, `OrderDTO`, `CreateOrderDTO`
- Service interfaces prefixed with `I`: `IOrderModuleService`, `IPromotionModuleService`

### Constants

- **SCREAMING_SNAKE_CASE**: `MAX_RETRIES`, `ADMIN_ACTOR_TYPE`, `deletePromotionsWorkflowId` — note: exported workflow/step IDs use camelCase constants despite being conceptual constants (e.g., `deletePromotionsWorkflowId = "delete-promotions"`)

### Files

- **kebab-case** for all TypeScript files: `order-module-service.ts`, `delete-promotions.ts`
- Route files always named `route.ts`
- Middleware configuration files always named `middlewares.ts`
- Test files: `<subject>.spec.ts`
- Barrel exports: `index.ts`

### Database Fields

- **snake_case** for all database column names: `customer_id`, `created_at`, `unit_price`
- IDs use prefixed format: `order_01J...`, `ordaddr_01J...` — prefix defined in `model.id({ prefix: "..." })`

## Code Formatting

Enforced by Prettier 2.8 + ESLint. Run `yarn lint` to check.

| Rule | Value |
|------|-------|
| Semicolons | None (`"semi": false`) |
| Quotes | Double (`"singleQuote": false`) |
| Indentation | 2 spaces |
| Trailing commas | ES5 (arrays, objects, imports — not function params) |
| Arrow function parens | Always: `(x) => x`, not `x => x` |
| Max line length | 80 characters (strings, URLs, comments are exempt) |
| End of file | Newline required |

## TypeScript Conventions

### Compiler Settings (from `_tsconfig.base.json`)

- `target: ES2021`, `module: Node16`, `moduleResolution: Node16`
- `strictNullChecks: true`, `strictFunctionTypes: true`, `noImplicitReturns: true`
- `experimentalDecorators: true`, `emitDecoratorMetadata: true` (required for DI decorators)
- `noImplicitAny: false` — explicit `any` discouraged but not blocked

### Type Annotations

- Always type function parameters and return values in service/route code
- Use `import type` for type-only imports
- DTOs live in `@medusajs/framework/types` — do not redeclare them locally
- Prefer interfaces for public API shapes, type aliases for unions/intersections

```typescript
// Good
import type { Context, OrderDTO } from "@medusajs/framework/types"

async function retrieveOrder(
  id: string,
  config: FindConfig<OrderDTO> = {},
  sharedContext: Context = {}
): Promise<OrderDTO> { ... }

// Avoid
async function retrieveOrder(id, config, sharedContext) { ... }
```

## Module Service Pattern

All commerce module services extend `MedusaService<T>` and follow this pattern:

```typescript
export class OrderModuleService
  extends MedusaService<{ Order: { dto: OrderDTO } }>({ Order })
  implements IOrderModuleService
{
  // Public method — uses @InjectManager to get a fresh entity manager
  @InjectManager()
  @EmitEvents()
  async deleteOrders(
    ids: string[],
    @MedusaContext() sharedContext: Context = {}
  ) {
    return await this.deleteOrders_(ids, sharedContext)
  }

  // Protected implementation — uses @InjectTransactionManager to participate in transactions
  @InjectTransactionManager()
  protected async deleteOrders_(
    ids: string[],
    @MedusaContext() sharedContext: Context = {}
  ) {
    await this.orderService_.softDelete(ids, sharedContext)
  }
}
```

**Key decorator rules:**
- `@InjectManager()` on public-facing methods (creates a new manager)
- `@InjectTransactionManager()` on protected `_`-suffixed methods (joins existing transaction)
- `@MedusaContext()` always on the last parameter, typed as `Context = {}`
- `@EmitEvents()` on methods that should emit domain events after completion

## Workflow & Step Pattern

### Steps

```typescript
export const deletePromotionsStep = createStep(
  "delete-promotions",                              // unique step ID (kebab-case string)
  async (ids: string[], { container }) => {         // main action
    const module = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await module.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)            // (result, compensationData)
  },
  async (idsToRestore, { container }) => {          // compensation (rollback) action
    if (!idsToRestore?.length) return
    const module = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await module.restorePromotions(idsToRestore)
  }
)
```

### Workflows

```typescript
export const deletePromotionsWorkflow = createWorkflow(
  "delete-promotions",                              // unique workflow ID
  (input: WorkflowData<{ ids: string[] }>) => {    // always use WorkflowData<T>
    const result = deletePromotionsStep(input.ids)
    const hook = createHook("promotionsDeleted", { ids: input.ids })
    return new WorkflowResponse(result, { hooks: [hook] })
  }
)
```

- Workflow IDs and step IDs are kebab-case strings; exported as named constants (`deletePromotionsWorkflowId`)
- Use `useQueryGraphStep` to fetch data inside workflows instead of direct service calls
- Use `transform()` for in-workflow data transformations (no async)
- Use `when()` for conditional step execution
- Use `parallelize()` for concurrent independent steps

## Data Modeling (DML)

Models are defined using the `model` DSL from `@medusajs/framework/utils`:

```typescript
import { model } from "@medusajs/framework/utils"

export const OrderAddress = model
  .define("OrderAddress", {
    id: model.id({ prefix: "ordaddr" }).primaryKey(),
    customer_id: model.text().nullable(),
    first_name: model.text().searchable().nullable(),
    metadata: model.json().nullable(),
  })
  .indexes([
    { name: "IDX_order_address_customer_id", on: ["customer_id"], unique: false },
  ])
```

- `model.id({ prefix: "..." })` for primary keys with readable prefixes
- `.nullable()` explicit on optional fields
- `.searchable()` on fields that participate in free-text search
- Indexes defined via `.indexes([...])` array

## Error Handling

Always use `MedusaError` for domain errors. Never throw raw `Error` from service or workflow code:

```typescript
import { MedusaError } from "@medusajs/framework/utils"

// Resource not found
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

// Input validation
if (!email || !validateEmail(email)) {
  throw new MedusaError(
    MedusaError.Types.INVALID_DATA,
    "A valid email is required"
  )
}
```

### MedusaError Types

| Type | HTTP Status | Use Case |
|------|-------------|----------|
| `NOT_FOUND` | 404 | Entity doesn't exist |
| `INVALID_DATA` | 400 | Bad input data |
| `NOT_ALLOWED` | 400 | Operation not permitted in current state |
| `UNAUTHORIZED` | 401 | Missing/invalid authentication |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `CONFLICT` | 409 | State conflict |
| `DUPLICATE_ERROR` | 422 | Duplicate unique value |
| `DB_ERROR` | 500 | Database error |
| `UNEXPECTED_STATE` | 500 | Unexpected internal state |

## Async Patterns

- All I/O operations (DB, HTTP, file) must be `async`/`await` — no callbacks or raw Promises
- Use `promiseAll` (from `@medusajs/framework/utils`) instead of `Promise.all` for arrays — it provides better error aggregation
- Do not fire-and-forget; always `await` async operations

```typescript
// Good
const results = await promiseAll(ids.map((id) => service.retrieve(id)))

// Avoid
const results = await Promise.all(ids.map((id) => service.retrieve(id)))
```

## Import Organization

Imports are ordered (enforced by ESLint `unused-imports` plugin):

1. External framework imports (`@medusajs/framework/...`)
2. Internal framework types (`@medusajs/framework/types`)
3. Module path-alias imports (`@models`, `@types`, `@services`, `@utils`)
4. Relative imports (avoided for cross-module, used within same directory)

```typescript
import { createStep, StepResponse } from "@medusajs/framework/workflows-sdk"
import type { IPromotionModuleService } from "@medusajs/framework/types"
import { Modules, MedusaError } from "@medusajs/framework/utils"
import { Promotion } from "@models"
import type { CreatePromotionDTO } from "@types"
```

## Comments

Default to **no comments**. Add a comment only when the WHY is non-obvious:

- Hidden constraint or invariant
- Workaround for a specific bug (reference issue number)
- Non-obvious performance optimization
- MikroORM/decorator quirk requiring `// @ts-ignore`

```typescript
// @ts-ignore — MedusaService requires spread arguments for DI container wiring
super(...arguments)
```

Do not comment what the code does — well-named identifiers already communicate that.

## Anti-Patterns to Avoid

- **Direct DB access in route handlers** — use workflows and services
- **Business logic in route handlers** — logic belongs in services/workflows; routes should only orchestrate
- **Resolving modules by string in routes** — use typed `container.resolve<IService>(Modules.NAME)`
- **Bypassing `@InjectManager`/`@InjectTransactionManager`** — always use decorators for transaction management
- **Mutable module-level state** — modules are singletons; avoid instance-level mutable state outside constructor
- **`noImplicitAny` suppression with broad `any`** — use specific types or `unknown`
- **Relative imports across package boundaries** — import from the package, not the file path
- **Hardcoded IDs or secrets** — use config or environment variables
