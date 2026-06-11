# API Standards

## Route File Convention

Routes live at `packages/medusa/src/api/admin/<resource>/` and `packages/medusa/src/api/store/<resource>/`. Each route file exports named async functions matching HTTP method names. There are no decorators — routes are discovered by the framework's file-system loader.

**Collection route** (`route.ts` at resource root):
- `GET` — list resources
- `POST` — create resource

**Single-resource route** (`[id]/route.ts`):
- `GET` — retrieve by id
- `POST` — update by id (not `PATCH` or `PUT`)
- `DELETE` — delete by id

```typescript
// packages/medusa/src/api/admin/api-keys/[id]/route.ts
export const GET = async (
  req: AuthenticatedMedusaRequest<HttpTypes.AdminGetApiKeyParams>,
  res: MedusaResponse<HttpTypes.AdminApiKeyResponse>
) => { ... }

export const POST = async (
  req: AuthenticatedMedusaRequest<HttpTypes.AdminUpdateApiKey>,
  res: MedusaResponse<HttpTypes.AdminApiKeyResponse>
) => { ... }

export const DELETE = async (
  req: AuthenticatedMedusaRequest,
  res: MedusaResponse<HttpTypes.AdminApiKeyDeleteResponse>
) => { ... }
```

## Request Types

Defined in `packages/core/framework/src/http/types.ts`.

| Type | When to use |
|------|------------|
| `AuthenticatedMedusaRequest<Body, QueryFields>` | Admin routes requiring authentication |
| `MedusaRequest<Body, QueryFields>` | Public or unauthenticated routes |
| `MedusaStoreRequest<Body, QueryFields>` | Store routes (requires `publishable_key_context`) |

`MedusaRequest` extends Express `Request` with:
- `req.validatedBody` — Zod-validated request body
- `req.validatedQuery` — Zod-validated query parameters
- `req.queryConfig.fields` — field selection array
- `req.queryConfig.pagination` — `{ skip, take, order? }`
- `req.filterableFields` — filter key/value map
- `req.scope` — Awilix DI container (used to resolve services and workflows)
- `req.listConfig` / `req.retrieveConfig` — legacy MedusaService-style configs
- `req.locale` — resolved locale string (from `?locale=`, `x-medusa-locale` header, or store default)

`AuthenticatedMedusaRequest` adds:
- `req.auth_context` — `{ actor_id, actor_type, auth_identity_id, auth_provider, app_metadata, user_metadata }`
- `req.publishable_key_context` — `{ key, sales_channel_ids }` (optional)
- `req.secret_key_context` — `{ created_by }` (optional, for API key auth)
- `req.policies` — RBAC policy actions (optional)

## Response Type

```typescript
export type MedusaResponse<Body = unknown> = Response<Body>
```

All response types come from `HttpTypes` in `@medusajs/framework/types`. Response bodies use `res.status(200).json({ <resource_key>: data })`.

**Standard response shapes:**

Single resource:
```json
{ "api_key": { ... } }
{ "campaign": { ... } }
{ "order": { ... } }
```

Delete response:
```json
{ "id": "...", "object": "api_key", "deleted": true }
```

Delete with parent (nested resources):
```json
{ "id": "...", "object": "customer_address", "deleted": true, "parent": { ... } }
```

## Status Codes in Use

- `200` — all successful responses (GET, POST/update, DELETE)
- `401` — unauthorized (`{ "message": "Unauthorized" }` from authenticate middleware)

## Authentication

Implemented in `packages/core/framework/src/http/middlewares/authenticate-middleware.ts`.

**Auth types:**
- `bearer` — JWT token in `Authorization: Bearer <token>` header
- `session` — Express session with `auth_context`
- `api-key` — Secret API key in `Authorization: Basic <base64(sk_...)>` header

JWT secrets: `http.jwtSecret` / `http.jwtPublicKey` from config module. JWT verify options: `http.jwtVerifyOptions ?? http.jwtOptions`.

```typescript
// Used in middleware definitions
authenticate("user", ["bearer", "session", "api-key"])
authenticate("customer", ["bearer", "session"], { allowUnauthenticated: true })
```

## Middleware

Defined via `defineMiddlewares()` from `@medusajs/framework/http`.

```typescript
// packages/core/framework/src/http/utils/define-middlewares.ts
export function defineMiddlewares(config: Route[] | { routes?: Route[], errorHandler? })
```

Each route entry accepts:
- `matcher` — string or RegExp path pattern
- `methods` — array of HTTP methods (e.g. `["GET", "POST"]`)
- `middlewares` — array of `MedusaRequestHandler` functions
- `bodyParser` — `{ sizeLimit?, preserveRawBody? }` or `false` to disable
- `additionalDataValidator` — Zod raw shape for validating `additional_data`

Example:
```typescript
// packages/medusa/src/api/admin/middlewares.ts style
defineMiddlewares([
  { matcher: "/admin/*", middlewares: [authenticate("user", ["bearer", "session", "api-key"])] },
  { matcher: "/webhooks/*", method: "POST", bodyParser: false, middlewares: [raw({ type: "application/json" })] },
])
```

## Request Validation

- **Body**: `validateAndTransformBody()` from `packages/core/framework/src/http/utils/validate-body.ts`
- **Query**: `validateAndTransformQuery()` from `packages/core/framework/src/http/utils/validate-query.ts`
- Both use Zod schemas defined in per-resource `validators.ts` files

## Accessing Dependencies in Routes

All services are resolved from the DI container:

```typescript
// Resolve a service
const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
const remoteQuery = req.scope.resolve(ContainerRegistrationKeys.REMOTE_QUERY)

// Run a workflow
await deleteApiKeysWorkflow(req.scope).run({ input: { ids: [id] } })

// Use query graph
const result = await query.graph({ entity: "order", filters: { id }, fields: req.queryConfig.fields })
```

## Error Handling in Routes

Routes throw `MedusaError` for domain errors. The framework catches these at the Express error handler level:

```typescript
if (!entity) {
  throw new MedusaError(
    MedusaError.Types.NOT_FOUND,
    `API Key with id: ${req.params.id} was not found`
  )
}
```

Custom error handlers can be provided via `defineMiddlewares({ errorHandler: fn })`.

## URL Structure

- Admin API: `/admin/<resource>` and `/admin/<resource>/:id`
- Store API: `/store/<resource>` and `/store/<resource>/:id`
- Dynamic segments use bracket notation in filenames: `[id]/route.ts` → `/:id`
- Nested resources: `[id]/addresses/[address_id]/route.ts` → `/:id/addresses/:address_id`

## RBAC / Policies

`AuthenticatedMedusaRequest` has optional `policies?: PolicyAction[]`. RBAC module is at `packages/modules/rbac/`.

## Utility: refetch helpers

Each resource directory has a `helpers.ts` exporting `refetch<Resource>()` — used to re-query an entity after create/update to return the full object with the requested fields:

```typescript
const apiKey = await refetchApiKey(req.params.id, req.scope, req.queryConfig.fields)
```
