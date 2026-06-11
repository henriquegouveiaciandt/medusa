# API Standards

**Last updated:** 2026-06-11

## Overview

Medusa exposes two REST API surfaces: **Admin API** (`/admin/*`) for merchant operations and **Store API** (`/store/*`) for customer-facing operations. Both share the same Express server and authentication framework but differ in access controls.

## REST Conventions

### HTTP Methods

- **GET** — Retrieve resource(s), no body, idempotent
- **POST** — Create resource OR trigger an action (e.g., cancel order), body required
- **DELETE** — Remove resource, idempotent

> Note: Medusa uses `POST` for updates (not `PUT`/`PATCH`) on most resources. This is a deliberate design choice that differs from strict REST convention.

### URL Patterns

```
GET    /admin/orders              # List orders (paginated)
GET    /admin/orders/:id          # Get single order
POST   /admin/orders/:id          # Update order
DELETE /admin/orders/:id          # Delete order
POST   /admin/orders/:id/cancel   # Trigger sub-action
POST   /admin/orders/:id/fulfillments  # Create fulfillment
```

Store equivalents:

```
GET    /store/products            # List products
GET    /store/products/:id        # Get product
POST   /store/carts               # Create cart
POST   /store/carts/:id/line-items  # Add line item
```

Auth routes:

```
POST   /auth/:actor_type/:provider  # Initiate auth (register/login)
POST   /auth/session                # Create session
DELETE /auth/session                # Destroy session
POST   /auth/token/refresh          # Refresh JWT
```

### Status Codes

- **200 OK** — Successful GET, POST (update/action)
- **201 Created** — Not commonly used; POST returns 200 in most cases
- **400 Bad Request** — Validation error (Zod schema failure)
- **401 Unauthorized** — Missing or invalid auth token/session
- **403 Forbidden** — Valid auth, insufficient permissions
- **404 Not Found** — Resource does not exist
- **409 Conflict** — Resource conflict
- **500 Internal Server Error** — Unhandled server error

## Request Format

### Authentication Headers

**Admin API (JWT Bearer):**
```
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Store API (customer session or JWT):**
```
Authorization: Bearer <customer_jwt>
Content-Type: application/json
```

### Query Parameters

List endpoints support standard query parameters:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `limit` | Results per page | `?limit=20` |
| `offset` | Pagination offset | `?offset=40` |
| `fields` | Comma-separated field selector | `?fields=id,status,total` |
| `order` | Sort field (prefix `-` for desc) | `?order=-created_at` |
| `q` | Free-text search | `?q=john` |
| Resource filters | Field-specific filters | `?status=pending` |

Operator maps for filters:

```
?status[]=pending&status[]=processing  # IN filter
?total[$gte]=100                       # Greater-than-or-equal
```

### Request Body (POST)

```json
{
  "email": "customer@example.com",
  "metadata": { "source": "mobile_app" }
}
```

## Response Format

### Single Resource Response

```json
{
  "order": {
    "id": "order_01XXXXXXXXXX",
    "status": "pending",
    "total": 9999,
    "currency_code": "usd",
    "created_at": "2025-01-08T10:00:00.000Z",
    "updated_at": "2025-01-08T10:00:00.000Z"
  }
}
```

The top-level key is the resource name (singular): `order`, `product`, `customer`, etc.

### List Response

```json
{
  "orders": [...],
  "count": 100,
  "offset": 0,
  "limit": 20
}
```

The top-level key is the resource name (plural). Pagination uses `count`/`offset`/`limit` (not `total_pages`).

### Delete Response

```json
{
  "id": "order_01XXXXXXXXXX",
  "object": "order",
  "deleted": true
}
```

## Validation

Route handlers use **Zod schemas** declared in `validators.ts` alongside each route group. Validation is applied via middleware before the handler executes:

```typescript
// middlewares.ts
{
  method: ["GET"],
  matcher: "/admin/orders",
  middlewares: [
    validateAndTransformQuery(AdminGetOrdersParams, listTransformQueryConfig),
  ],
}

// validators.ts
export const AdminGetOrdersParams = createFindParams({ limit: 15, offset: 0 })
  .merge(z.object({
    status: z.union([z.string(), z.array(z.string()), createOperatorMap()]).optional(),
  }))
```

Validated data is accessible in the handler via `req.validatedBody` and `req.validatedQuery`.

## Authentication & Authorization

### Admin Authentication

Admin routes require a valid JWT issued by `/auth/admin/<provider>`. The `authenticate` middleware attaches `req.auth_context` with `actor_id` and `actor_type`.

### Store Authentication

Store routes may be public or require a customer JWT (for order history, profile updates).

### RBAC Policies

Resource-level access control is declared in middleware as policy requirements:

```typescript
{
  matcher: "/admin/orders/*",
  policies: [
    { resource: "order", operation: PolicyOperation.read },
  ],
}
```

## Versioning

Medusa v2 uses **no URL version prefix** (no `/api/v1/`). The major version is implicit in the package version (`@medusajs/medusa` v2.x.x). Breaking changes are tracked via the `@changesets/cli` release workflow and communicated in changelogs.

## Route File Structure

Each resource group follows this file layout:

```
src/api/admin/<resource>/
├── route.ts          # Named HTTP method exports (GET, POST, DELETE)
├── [id]/
│   └── route.ts      # Single-resource handlers
├── middlewares.ts    # Middleware and validator wiring
├── validators.ts     # Zod schemas for request validation
└── query-config.ts   # Default fields, pagination config, field selector
```

Route handlers export named functions matching HTTP verbs:

```typescript
export const GET = async (req: AuthenticatedMedusaRequest, res: MedusaResponse) => { ... }
export const POST = async (req: AuthenticatedMedusaRequest, res: MedusaResponse) => { ... }
export const DELETE = async (req: AuthenticatedMedusaRequest, res: MedusaResponse) => { ... }
```

## Error Handling

All errors propagate as `MedusaError` instances. The framework catches them and maps to HTTP responses:

| MedusaError Type | HTTP Status |
|-----------------|-------------|
| `NOT_FOUND` | 404 |
| `INVALID_DATA` | 400 |
| `NOT_ALLOWED` | 400 |
| `UNAUTHORIZED` | 401 |
| `CONFLICT` | 409 |

Error response format:

```json
{
  "type": "invalid_data",
  "message": "Country code cannot be changed"
}
```

## Query Graph (Data Fetching)

Route handlers fetch relational data using the **Query** service (not direct ORM calls):

```typescript
const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
const result = await query.graph({
  entity: "order",
  filters: { id: req.params.id },
  fields: req.queryConfig.fields,
})
res.json({ order: result.data[0] })
```

This allows field selection at the API layer and cross-module data fetching through configured links.
