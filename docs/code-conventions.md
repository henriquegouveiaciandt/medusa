# Code Conventions

**Last updated:** 2026-06-11

## Naming Conventions

### Variables and Functions

- `camelCase` for variables, function names, and method names.
- `camelCase` for TypeScript file-scope constants that are values: `const deletePromotionsStepId = "delete-promotions"`
- `SCREAMING_SNAKE_CASE` for true constants / enums when used as string values in config or events.

### Classes and Interfaces

- `PascalCase` for all class, interface, and type alias names.
- Interface names do **not** use an `I` prefix in module internals; the `I` prefix is reserved for public module service interfaces (e.g., `IOrderModuleService`, `IPromotionModuleService`).

### Files

- `kebab-case.ts` for all TypeScript source files: `order-module-service.ts`, `delete-promotions.ts`, `validate-body.ts`
- `kebab-case.tsx` for React component files: `product-list.tsx`
- Test files mirror the source file name: `delete-promotions.spec.ts`
- React components, models, and services are each one class/definition per file.

### Database Columns

- All database column names use `snake_case`: `display_id`, `created_at`, `sales_channel_id`.
- Model property names in TypeScript also use `snake_case` to match the database (MikroORM convention).

## Code Formatting

Configured in `.prettierrc` and enforced by ESLint (`plugin:prettier/recommended`):

| Rule | Value |
|------|-------|
| Indentation | 2 spaces |
| Semicolons | None (`semi: false`) |
| Quotes | Double quotes (`"`) |
| Trailing commas | ES5 (arrays, objects, imports, exports — not function params) |
| Arrow function parens | Always: `(x) => x` not `x => x` |
| Max line length | 80 characters (strings, URLs, comments, template literals excluded) |
| End of file | Newline required |

## TypeScript Conventions

Compiler options from `_tsconfig.base.json`:

- Target: `ES2021`
- Module system: `Node16` / `moduleResolution: Node16`
- `strictNullChecks: true` — null/undefined must be handled explicitly.
- `strictFunctionTypes: true`
- `noImplicitReturns: true` — all code paths must return.
- `noUnusedLocals: true` — unused variables cause compile errors.
- `experimentalDecorators: true` + `emitDecoratorMetadata: true` — required for service decorators.
- `noImplicitAny: false` — `any` is allowed but should be avoided in new code.

### Type Annotations

Always annotate function parameter and return types for exported functions:

```typescript
export async function deleteOrders(
  ids: string[],
  sharedContext: Context = {}
): Promise<void> { ... }
```

Use `type` imports when only the type is needed:

```typescript
import type { Context, DAL, IOrderModuleService } from "@medusajs/framework/types"
```

## Module / Service Pattern

### MedusaService Base Class

All commerce module services extend `MedusaService`:

```typescript
export class OrderModuleService
  extends MedusaService<{
    Order: { dto: OrderDTO }
  }>({ Order })
  implements IOrderModuleService
{
  constructor({ baseRepository, orderService }: InjectedDependencies, ...) {
    // @ts-ignore
    super(...arguments)
  }
}
```

### Decorator Usage on Service Methods

| Decorator | Where | Purpose |
|-----------|-------|---------|
| `@InjectManager()` | Public methods | Injects entity manager; creates DB transaction if none exists |
| `@InjectTransactionManager()` | Protected `_`-suffix methods | Joins existing transaction or creates one |
| `@MedusaContext()` | Last parameter | Marks the shared context parameter for injection |
| `@EmitEvents()` | Public methods that modify data | Emits domain events after the method completes |

Convention: public method delegates to a protected `_`-suffixed method that does the actual work:

```typescript
@InjectManager()
@EmitEvents()
async deleteOrders(
  ids: string[],
  @MedusaContext() sharedContext: Context = {}
) {
  return await this.deleteOrders_(ids, sharedContext)
}

@InjectTransactionManager()
protected async deleteOrders_(
  ids: string[],
  @MedusaContext() sharedContext: Context = {}
) {
  await this.orderService_.softDelete(ids, sharedContext)
}
```

## Workflow Patterns

### Step Definition

```typescript
export const deletePromotionsStepId = "delete-promotions"

export const deletePromotionsStep = createStep(
  deletePromotionsStepId,
  async (ids: string[], { container }) => {
    const module = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await module.softDeletePromotions(ids)
    return new StepResponse(void 0, ids)  // (result, compensationData)
  },
  async (idsToRestore, { container }) => {
    if (!idsToRestore?.length) return
    const module = container.resolve<IPromotionModuleService>(Modules.PROMOTION)
    await module.restorePromotions(idsToRestore)
  }
)
```

- Step IDs are `kebab-case` string constants exported alongside the step.
- The compensation function (third argument) handles rollback — always restore what the main function deleted/modified.
- Use `new StepResponse(result, compensationData)` — the second arg is passed to the compensation function.

### Workflow Definition

```typescript
export const deletePromotionsWorkflowId = "delete-promotions"

export const deletePromotionsWorkflow = createWorkflow(
  deletePromotionsWorkflowId,
  (input: WorkflowData<{ ids: string[] }>) => {
    const result = deletePromotionsStep(input.ids)
    const hook = createHook("promotionsDeleted", { ids: input.ids })
    return new WorkflowResponse(result, { hooks: [hook] })
  }
)
```

- Workflow functions must be **pure/serialisable** — no `async/await`, no side effects, no direct service calls.
- Use `transform()` for data manipulation between steps.
- Use `when()` for conditional step execution.
- Use `parallelize()` for concurrent steps.
- Use `useQueryGraphStep()` for data fetching within workflows.

## Data Model (DML) Pattern

```typescript
const ProductCategory = model
  .define("ProductCategory", {
    id: model.id({ prefix: "pcat" }).primaryKey(),
    name: model.text().searchable().translatable(),
    is_active: model.boolean().default(false),
    metadata: model.json().nullable(),
    parent_category: model
      .belongsTo(() => ProductCategory, { mappedBy: "category_children" })
      .nullable(),
    products: model.manyToMany(() => Product, { mappedBy: "categories" }),
  })
  .indexes([
    { name: "IDX_category_handle_unique", on: ["handle"], unique: true, where: "deleted_at IS NULL" },
  ])
```

- Always define a `model.id({ prefix: "<3-4 char prefix>" }).primaryKey()` for the primary key.
- Soft-delete columns (`deleted_at`) are added automatically by the framework.
- Use `.nullable()` for optional fields; non-nullable fields are required on create.

## Error Handling

Always use `MedusaError` — never throw plain `Error` objects in services or workflow steps:

```typescript
import { MedusaError } from "@medusajs/framework/utils"

if (!entity) {
  throw new MedusaError(
    MedusaError.Types.NOT_FOUND,
    `Order with id: ${id} was not found`
  )
}

if (order.status === "cancelled") {
  throw new MedusaError(
    MedusaError.Types.NOT_ALLOWED,
    "Cannot update a cancelled order"
  )
}
```

Input validation uses `validateEmail` and similar framework utilities before throwing errors:

```typescript
import { validateEmail } from "@medusajs/framework/utils"
if (input.email) validateEmail(input.email)
```

## Imports

### Import Order Convention

1. Framework imports (`@medusajs/framework/*`)
2. Internal package imports (path aliases: `@models`, `@services`, `@types`, `@utils`)
3. Relative imports

### Common Framework Import Paths

```typescript
// Decorators and service base
import {
  EmitEvents,
  InjectManager,
  InjectTransactionManager,
  MedusaContext,
  MedusaError,
  MedusaService,
  Modules,
} from "@medusajs/framework/utils"

// Types
import type { Context, DAL, IOrderModuleService } from "@medusajs/framework/types"

// Workflow SDK
import {
  WorkflowData,
  WorkflowResponse,
  createStep,
  createWorkflow,
  createHook,
  transform,
  when,
  parallelize,
  StepResponse,
  useQueryGraphStep,
} from "@medusajs/framework/workflows-sdk"

// HTTP
import {
  AuthenticatedMedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"

// Zod (always from framework alias, never directly)
import { z } from "@medusajs/framework/zod"
```

## Comments

Write comments only when the **why** is not obvious from the code:

- Hidden constraints (e.g., "DynamoDB session store requires this format")
- Workarounds for external bugs (include a link to the issue)
- Subtle invariants that would surprise a reader

Do **not** write comments explaining what the code does — well-named identifiers make that clear.

TSDoc-style comments (`/** ... */`) are used on exported workflow and step functions to generate documentation. These follow a specific format (`@example`, `@summary`) — match the style in `packages/core/core-flows/`.

## Anti-Patterns to Avoid

- **Business logic in route handlers** — all logic must go through a workflow.
- **Direct database access in route handlers** — use workflows or `query.graph()`.
- **Importing from `dist/`** — always import from `src/` within the repo.
- **Cross-package relative imports** — use package names (`@medusajs/framework/utils`), not `../../packages/core/...`.
- **Plain `Error` in services** — use `MedusaError` with an appropriate type.
- **`async` workflow functions** — workflow composer functions cannot use `async/await`; all async work must be in steps.
- **Multiple database calls outside a transaction** — use `@InjectTransactionManager()` on the inner method to ensure atomicity.
- **Magic strings for module names** — always use the `Modules` enum from `@medusajs/framework/utils`.
