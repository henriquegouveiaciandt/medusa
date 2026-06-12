# API Standards

**Last updated:** 2026-06-11

## Overview

Medusa exposes a REST HTTP API built on Express. All API routes live under `packages/medusa/src/api/`. There are two main namespaces: `/admin` (authenticated staff) and `/store` (customer-facing). Routes follow a file-system-based convention where each file exports named HTTP-method handlers.

## REST Conventions

### HTTP Methods

| Method | Usage |
|--------|-------|
| `GET` | Retrieve resource(s); no request body |
| `POST` | Create resource or trigger actions (e.g., create fulfillment, complete order) |
| `DELETE` | Remove resource; no request body |

Note: Medusa uses `POST` for both create and partial update operations. `PUT` and `PATCH` are not used in the current convention.

### URL Patterns

```
GET    /admin/<resource>             # List resources
GET    /admin/<resource>/:id         # Get specific resource
POST   /admin/<resource>             # Create resource
POST   /admin/<resource>/:id         # Update resource
DELETE /admin/<resource>/:id         # Delete resource
POST   /admin/<resource>/:id/<action> # Trigger action (e.g., /admin/orders/:id/cancel)
```

File-system routing: a directory `[id]` maps to the dynamic segment `:id` in Express.

### Status Codes Used

| Code | Situation |
|------|-----------|
| 200 | Successful GET or POST (retrieve/update/action) |
| 202 | Accepted — long-running async operation started (e.g., export) |
| 400 | Validation error (Zod schema failure) |
| 401 | Missing or invalid auth token |
| 403 | Insufficient permissions (policy check failed) |
| 404 | Resource not found (`MedusaError.Types.NOT_FOUND`) |
| 409 | Conflict / invalid state (`MedusaError.Types.NOT_ALLOWED`) |
| 500 | Unhandled server error |

## Route Handler Convention

Each route file exports async functions named after the HTTP method:

```typescript
import { someWorkflow } from "@medusajs/core-flows"
import { HttpTypes } from "@medusajs/framework/types"
import {
  AuthenticatedMedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"

export const GET = async (
  req: AuthenticatedMedusaRequest<HttpTypes.AdminGetOrderDetailsParams>,
  res: MedusaResponse<HttpTypes.AdminOrderResponse>
) => {
  const { result } = await someWorkflow(req.scope).run({
    input: { id: req.params.id },
  })
  res.status(200).json({ order: result })
}
```

- Use `AuthenticatedMedusaRequest<TBody, TQuery>` for admin routes.
- Use `MedusaRequest<TBody>` for unauthenticated/store routes.
- Always delegate business logic to a workflow — never implement business logic directly in route handlers.
- Resolve services/queries via `req.scope` (the Awilix DI scope for the request).

## Request Validation

All validation is declared in `middlewares.ts` and applied before the route handler executes:

```typescript
import {
  validateAndTransformBody,
  validateAndTransformQuery,
} from "@medusajs/framework"
import { MiddlewareRoute } from "@medusajs/framework/http"
import { AdminUpdateOrder } from "./validators"

export const adminOrderRoutesMiddlewares: MiddlewareRoute[] = [
  {
    method: ["POST"],
    matcher: "/admin/orders/:id",
    middlewares: [
      validateAndTransformBody(AdminUpdateOrder),
      validateAndTransformQuery(AdminGetOrderDetailsParams, queryConfig),
    ],
  },
]
```

- Validators are Zod schemas defined in `validators.ts` in the route directory.
- After validation, `req.validatedBody` and `req.validatedQuery` contain parsed/typed values.
- Use `createFindParams()`, `createSelectParams()`, and `createOperatorMap()` utilities from `api/utils/validators.ts` for standard list/filter schemas.

## Pagination

List endpoints use offset-based pagination via `req.queryConfig.pagination`:

```typescript
const variables = {
  filters: req.filterableFields,
  ...req.queryConfig.pagination,  // { skip, take }
}
```

Response shape for list endpoints:

```json
{
  "orders": [...],
  "count": 100,
  "offset": 0,
  "limit": 20
}
```

## Field Selection

Clients can request specific fields via `fields` query param. The allowed fields are configured in `query-config.ts` per resource. Access via `req.queryConfig.fields` inside route handlers.

## Response Shape Conventions

### Single resource

```json
{ "<entity>": { "id": "...", ... } }
```

### List resources

```json
{
  "<entities>": [...],
  "count": 100,
  "offset": 0,
  "limit": 20
}
```

### Delete response

```json
{
  "id": "<entity_id>",
  "object": "<entity_name>",
  "deleted": true
}
```

### Async operation response

```json
{ "transaction_id": "<workflow_transaction_id>" }
```

## Error Handling

Errors are thrown using `MedusaError` from `@medusajs/framework/utils`. The framework's error middleware converts them into HTTP responses automatically.

```typescript
import { MedusaError } from "@medusajs/framework/utils"

// Resource not found
throw new MedusaError(
  MedusaError.Types.NOT_FOUND,
  `Order with id: ${id} was not found`
)

// Invalid state or input
throw new MedusaError(
  MedusaError.Types.INVALID_DATA,
  "Cannot update a cancelled order"
)

// Permission denied
throw new MedusaError(
  MedusaError.Types.NOT_ALLOWED,
  "Can only delete payment collections where status is not_paid"
)
```

Common error types:

| Type | Typical HTTP Status |
|------|-------------------|
| `NOT_FOUND` | 404 |
| `INVALID_DATA` | 400 |
| `NOT_ALLOWED` | 409 |
| `UNAUTHORIZED` | 401 |
| `FORBIDDEN` | 403 |

## Authentication

- **Type:** JWT (Bearer token)
- **Header:** `Authorization: Bearer <token>`
- **Token Issuance:** `POST /auth/<actor_type>/<provider>` (e.g., `/auth/user/emailpass`)
- **Token Refresh:** `POST /auth/token/refresh`
- **Secret:** Configured via `http.jwtSecret` in project config
- **Expiry:** Configurable via `http.jwtExpiresIn` / `http.jwtOptions`

Admin routes are protected by the `authenticate` middleware which validates the JWT and populates `req.auth_context`.

## Authorization (Policies)

Access control is declared in `middlewares.ts` via the `policies` key:

```typescript
{
  matcher: "/admin/orders/*",
  policies: [
    { resource: "order", operation: PolicyOperation.read },
  ],
}
```

Policies are evaluated by the RBAC module.

## API Versioning

Medusa 2.x does not use URL-based versioning for its public API (`/api/v1/`). The API surface is the current version of the application. Breaking changes are introduced with major version releases of the `@medusajs/medusa` package.

## Connecting to Workflows

All route handlers orchestrate logic by running a workflow:

```typescript
const { result } = await deleteOrderWorkflow(req.scope).run({
  input: { id: req.params.id },
})
```

For data queries (without side effects), use `ContainerRegistrationKeys.QUERY`:

```typescript
const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
const result = await query.graph({
  entity: "order",
  filters: { id: req.params.id },
  fields: req.queryConfig.fields,
})
```
