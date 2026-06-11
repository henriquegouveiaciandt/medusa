# API Standards

**Last updated:** 2026-06-11

## Overview

Medusa exposes two REST API surfaces: **Admin API** (`/admin/*`) and **Store API** (`/store/*`). Both are Express-based with file-system routing. Route files export named functions matching HTTP methods. All request/response types are defined in `@medusajs/framework/types` under the `HttpTypes` namespace.

## REST Conventions

### HTTP Methods

- **GET** — List or retrieve resources; idempotent; no request body
- **POST** — Create a resource or trigger an action; non-idempotent
- **DELETE** — Soft-delete a resource; idempotent; no request body
- **PATCH** — Partial update (not used as a standard; POST to `[id]` is the update pattern in Medusa)

### URL Patterns

```
GET    /admin/orders              # List orders (paginated)
GET    /admin/orders/:id          # Get specific order
POST   /admin/orders              # (not typical for orders; varies by resource)
POST   /admin/orders/:id          # Update order (Medusa uses POST for updates on existing resources)
DELETE /admin/orders/:id          # Soft-delete order

GET    /store/products            # List products (public)
GET    /store/products/:id        # Get product (public)
POST   /store/carts               # Create cart
POST   /store/carts/:id/line-items # Add item to cart
DELETE /store/carts/:id/line-items/:line_id  # Remove cart item
```

### URL Naming Rules

- Plural nouns for collections: `/admin/orders`, `/admin/products`
- Sub-resources via path segments: `/admin/orders/:id/fulfillments`
- Actions via descriptive sub-paths: `/admin/orders/:id/cancel`, `/admin/orders/:id/archive`
- IDs are path parameters: `:id`

### Status Codes

| Code | Usage |
|------|-------|
| 200 OK | Successful GET, POST update, POST action |
| 201 Created | Not standard in Medusa — POST returns 200 with the created object |
| 204 No Content | Not used — DELETE returns 200 with `{id, object, deleted: true}` |
| 400 Bad Request | Validation error (`MedusaError.Types.INVALID_DATA`, `NOT_ALLOWED`) |
| 401 Unauthorized | Missing or invalid authentication (`MedusaError.Types.UNAUTHORIZED`) |
| 403 Forbidden | Insufficient permissions (`MedusaError.Types.FORBIDDEN`) |
| 404 Not Found | Resource not found (`MedusaError.Types.NOT_FOUND`) |
| 409 Conflict | State conflict / duplicate (`MedusaError.Types.CONFLICT`, `DUPLICATE_ERROR`) |
| 422 Unprocessable Entity | Payment authorization error, duplicate data |
| 500 Internal Server Error | Unhandled exceptions, DB errors |

## Route Handler Structure

Route files live under `packages/medusa/src/api/` with named exports per HTTP method:

```typescript
import { someWorkflow } from "@medusajs/core-flows"
import { HttpTypes } from "@medusajs/framework/types"
import {
  AuthenticatedMedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"

// GET handler — list resources
export const GET = async (
  req: AuthenticatedMedusaRequest<HttpTypes.AdminOrderFilters>,
  res: MedusaResponse<HttpTypes.AdminOrderListResponse>
) => {
  const { result } = await someWorkflow(req.scope).run({
    input: {
      fields: req.queryConfig.fields,
      filters: req.filterableFields,
      ...req.queryConfig.pagination,
    },
  })
  res.json({ orders: result.rows, count: result.metadata.count, offset: result.metadata.skip, limit: result.metadata.take })
}

// POST handler — update existing resource
export const POST = async (
  req: AuthenticatedMedusaRequest<HttpTypes.AdminUpdateOrder>,
  res: MedusaResponse<HttpTypes.AdminOrderResponse>
) => {
  await updateOrderWorkflow(req.scope).run({
    input: { ...req.validatedBody, id: req.params.id },
  })
  // Re-fetch via Query for consistent field selection
  const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
  const result = await query.graph({ entity: "order", filters: { id: req.params.id }, fields: req.queryConfig.fields })
  res.status(200).json({ order: result.data[0] })
}

// DELETE handler
export const DELETE = async (
  req: AuthenticatedMedusaRequest,
  res: MedusaResponse<HttpTypes.AdminOrderDeleteResponse>
) => {
  const { id } = req.params
  await deleteOrderWorkflow(req.scope).run({ input: { id } })
  res.status(200).json({ id, object: "order", deleted: true })
}
```

## Request Object Conventions

| Property | Type | Description |
|----------|------|-------------|
| `req.params` | `Record<string, string>` | URL path parameters (`:id`, `:line_id`) |
| `req.validatedBody` | `T` (generic) | Zod-validated request body |
| `req.validatedQuery` | `object` | Validated query string params |
| `req.filterableFields` | `object` | Extracted filter fields for list queries |
| `req.queryConfig.fields` | `string[]` | Fields to include in the response (field selection) |
| `req.queryConfig.pagination` | `{skip, take}` | Pagination parameters |
| `req.scope` | `MedusaContainer` | DI container for resolving services/workflows |
| `req.auth_context` | `AuthContext` | Authenticated user/actor context |

## Response Format

### Single Resource

```json
{
  "order": {
    "id": "order_01J...",
    "status": "pending",
    "created_at": "2025-01-08T10:00:00.000Z"
  }
}
```

### List Response (with pagination)

```json
{
  "orders": [...],
  "count": 100,
  "offset": 0,
  "limit": 20
}
```

### Delete Response

```json
{
  "id": "order_01J...",
  "object": "order",
  "deleted": true
}
```

### Error Response

```json
{
  "type": "not_found",
  "message": "Order with id: order_01J... was not found",
  "code": "some_error_code"
}
```

Error shape is determined by `packages/core/framework/src/http/middlewares/error-handler.ts`. The `type` field maps to `MedusaError.Types.*`.

## Authentication

Three authentication mechanisms are supported, configured per-route via the `authenticate` middleware:

| Type | Mechanism | Usage |
|------|-----------|-------|
| `bearer` | JWT token in `Authorization: Bearer <token>` header | Standard admin/store user auth |
| `session` | Express session cookie | Browser-based sessions |
| `api-key` | Secret API key in `x-medusa-access-token` header | Admin server-to-server access |

The `authenticate` middleware sets `req.auth_context` with `{actor_id, actor_type, auth_identity_id, app_metadata}`.

Admin routes require `actor_type: "user"`. Store customer routes use `actor_type: "customer"`. Routes that allow unauthenticated access pass `{ allowUnauthenticated: true }`.

## Middleware Pattern

Route-specific middleware is defined in `middlewares.ts` files per route group, imported in the global `packages/medusa/src/api/middlewares.ts`:

```typescript
// packages/medusa/src/api/admin/orders/middlewares.ts
import { authenticate } from "@medusajs/framework/http"
import { validateAndTransformBody, validateAndTransformQuery } from "@medusajs/framework"

export const adminOrderRoutesMiddlewares = [
  {
    method: ["GET"],
    matcher: "/admin/orders",
    middlewares: [
      authenticate("user", ["session", "bearer", "api-key"]),
      validateAndTransformQuery(AdminGetOrdersParamsSchema, queryConfig),
    ],
  },
  {
    method: ["POST"],
    matcher: "/admin/orders/:id",
    middlewares: [
      authenticate("user", ["session", "bearer", "api-key"]),
      validateAndTransformBody(AdminUpdateOrderSchema),
    ],
  },
]
```

## Query & Filtering

List endpoints support field selection, filtering, and pagination via query parameters. The `validateAndTransformQuery` middleware parses and validates these:

- **Field selection:** `?fields=id,status,items.id,items.quantity`
- **Filtering:** `?status[]=pending&status[]=processing`
- **Pagination:** `?offset=0&limit=20`
- **Ordering:** `?order=created_at` (prefix with `-` for descending: `?order=-created_at`)

## Versioning

- No URL versioning prefix (no `/v1/`, `/v2/`)
- Breaking changes are handled via new routes or backwards-compatible extensions
- Semantic versioning of the `@medusajs/medusa` package tracks API versions

## API Documentation

OpenAPI specs are generated via `yarn openapi:generate` using `@medusajs/medusa-oas-cli`. Specs are committed under `packages/cli/oas/`.
