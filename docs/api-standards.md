# API Standards

**Last updated:** 2026-06-11

## Overview

The Medusa API is a REST API served by Express. It has two surfaces: **Admin API** (`/admin/*`) for back-office operations and **Store API** (`/store/*`) for storefront interactions. Both share the same request/response conventions.

## REST Conventions

### HTTP Methods

- **GET** — Retrieve resource(s). Idempotent. No request body.
- **POST** — Create a resource or trigger an action (e.g., capture payment). Non-idempotent.
- **DELETE** — Remove a resource. Returns `{ id, object, deleted: true }`.
- No `PUT` — partial updates use `POST` on the resource's `[id]` route.

### URL Patterns

```
GET    /admin/orders              # List collection with filters/pagination
GET    /admin/orders/:id          # Retrieve single resource
POST   /admin/orders              # Create resource (rare; most creation via cart/checkout)
POST   /admin/orders/:id          # Update resource (Medusa uses POST not PATCH/PUT)
DELETE /admin/orders/:id          # Soft-delete resource

# Nested actions / sub-resources:
POST   /admin/orders/:id/cancel
POST   /admin/orders/:id/fulfillments
GET    /admin/orders/:id/changes
```

### Route Handler Signature

```typescript
import { AuthenticatedMedusaRequest, MedusaResponse } from "@medusajs/framework/http"
import { HttpTypes } from "@medusajs/framework/types"

export const GET = async (
  req: AuthenticatedMedusaRequest<QueryParamsType>,
  res: MedusaResponse<HttpTypes.AdminOrderListResponse>
) => {
  // ...
}

export const POST = async (
  req: AuthenticatedMedusaRequest<BodyType, QueryParamsType>,
  res: MedusaResponse<HttpTypes.AdminOrderResponse>
) => {
  // ...
}
```

Named exports (`GET`, `POST`, `DELETE`, etc.) are the HTTP handlers. No default export on route files.

## Request Format

### Headers (Admin API)

```
Authorization: Bearer <jwt-token>         # JWT (login flow)
x-medusa-access-token: <secret-api-key>   # Secret API key (server-to-server)
Content-Type: application/json
```

### Headers (Store API)

```
x-publishable-api-key: <pub-key>          # Required for store endpoints
Authorization: Bearer <customer-jwt>      # Optional: authenticated customer
```

### Query Parameters (List Endpoints)

All list endpoints support:

| Parameter | Description |
|-----------|-------------|
| `offset` | Skip N records (default: 0) |
| `limit` | Return N records (default: 15–20, max varies) |
| `fields` | Comma-separated list of fields to return (e.g., `id,status,*items`) |
| `order` | Sort field with optional `-` prefix for descending (e.g., `-created_at`) |
| Filter fields | Resource-specific filters (`status`, `id[]`, etc.) |

Fields notation:
- `field` — include scalar field
- `*relation` — include full relation object
- `relation.field` — include nested field

### Filter Operators (via Zod `createOperatorMap`)

For filterable fields, the following operators are available:

```
?status=pending                      # equality
?id[]=ord_1&id[]=ord_2               # array (IN)
?created_at[$gte]=2024-01-01         # greater than or equal
?created_at[$lte]=2024-12-31         # less than or equal
?title[$ilike]=%medusa%              # case-insensitive LIKE
```

Supported operators: `$eq`, `$ne`, `$in`, `$nin`, `$like`, `$ilike`, `$re`, `$contains`, `$gt`, `$gte`, `$lt`, `$lte`.

### Request Body Validation

All request bodies are validated with Zod schemas defined in `validators.ts` alongside each route. Validation runs as middleware before the handler. Access the validated body via `req.validatedBody` and validated query via `req.validatedQuery`.

```typescript
// validators.ts
import { z } from "@medusajs/framework/zod"
import { createFindParams, WithAdditionalData } from "../../utils/validators"

export const AdminUpdateOrder = WithAdditionalData(
  z.object({
    email: z.string().email().optional(),
    metadata: z.record(z.string(), z.unknown()).nullish(),
  })
)
```

## Response Format

### Single Resource

```json
{ "order": { "id": "order_01J...", "status": "pending", ... } }
```

The wrapping key matches the resource name (singular).

### List Resource

```json
{
  "orders": [...],
  "count": 100,
  "offset": 0,
  "limit": 20
}
```

Pagination uses flat `count` / `offset` / `limit` fields — not a nested `pagination` object.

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
  "type": "invalid_data",
  "message": "email must be a valid email",
  "code": "invalid_request_error"
}
```

For Zod validation failures with multiple issues:

```json
{
  "type": "invalid_data",
  "message": "Validation error: email is invalid\nValidation error: status is required"
}
```

## HTTP Status Codes

| Status | When |
|--------|------|
| `200 OK` | Successful GET / POST (update or action) |
| `201 Created` | Rarely used — most creates return 200 |
| `400 Bad Request` | Validation error (Zod), `MedusaError.Types.INVALID_DATA` |
| `401 Unauthorized` | Missing/expired JWT or API key |
| `403 Forbidden` | Valid auth but insufficient permissions (`MedusaError.Types.FORBIDDEN`) |
| `404 Not Found` | Resource not found (`MedusaError.Types.NOT_FOUND`) |
| `409 Conflict` | Transaction conflict, duplicate resource |
| `422 Unprocessable Entity` | Payment authorization failure |
| `500 Internal Server Error` | Unexpected server error |

## Authentication

### Types

| Type | When Used |
|------|-----------|
| **JWT Bearer token** | Admin users and customers (short-lived, via `/auth/*` login) |
| **Secret API key** | Server-to-server admin access (`x-medusa-access-token` header) |
| **Publishable API key** | Store API — identifies the storefront (`x-publishable-api-key` header) |
| **Session cookie** | Alternative to Bearer for admin (express-session + Redis/DynamoDB) |

### Auth Context in Handlers

```typescript
// Available on AuthenticatedMedusaRequest
req.auth_context.actor_id      // User/customer ID
req.auth_context.actor_type    // "user" | "customer" | "api-key"
req.auth_context.auth_identity_id
req.auth_context.app_metadata
```

## Versioning

- **No URL versioning** — the API has no `/v1/`, `/v2/` prefix segments
- Breaking changes are managed via major version releases of the `@medusajs/medusa` package
- The admin API path is `/admin/*`, store API is `/store/*`

## Middleware Architecture

Middleware is declared via `defineMiddlewares()` in `src/api/middlewares.ts`. Each resource declares its own middleware array in a `middlewares.ts` file.

```typescript
// Example resource middlewares.ts
export const adminOrderRoutesMiddlewares: MiddlewareRoute[] = [
  {
    methods: ["GET"],
    matcher: "/admin/orders",
    middlewares: [
      authenticate("user", ["session", "bearer", "api-key"]),
      queryValidators(AdminGetOrdersParams),
    ],
  },
  {
    methods: ["POST"],
    matcher: "/admin/orders/:id",
    middlewares: [
      authenticate("user", ["session", "bearer", "api-key"]),
      validateAndTransformBody(AdminUpdateOrder()),
    ],
  },
]
```

## Pagination in Handlers

```typescript
// Access pagination from the middleware-normalized queryConfig
const { offset, limit } = req.queryConfig.pagination
const fields = req.queryConfig.fields

// Filter fields are normalized by applyParamsAsFilters middleware
const filters = req.filterableFields
```

## Calling Workflows from Routes

All business logic runs through a named workflow, never inline in the handler:

```typescript
export const POST = async (req, res) => {
  const { result } = await someWorkflow(req.scope).run({
    input: { ...req.validatedBody, id: req.params.id },
  })

  const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
  const { data: [entity] } = await query.graph({
    entity: "order",
    filters: { id: req.params.id },
    fields: req.queryConfig.fields,
  })

  res.status(200).json({ order: entity })
}
```

Use `req.scope.resolve(ContainerRegistrationKeys.QUERY)` to fetch fresh data after a workflow mutates it.
