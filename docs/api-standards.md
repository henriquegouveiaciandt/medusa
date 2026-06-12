# API Standards

## HTTP Framework

Routes are Express handlers wrapped with Medusa-typed interfaces defined in `packages/core/framework/src/http/types.ts`. The framework does not use a routing framework like NestJS; individual route files export named HTTP method functions directly.

## Route Organization

Each API resource lives in its own directory under `packages/medusa/src/api/admin/<resource>/` or `packages/medusa/src/api/store/<resource>/`. A resource directory contains four files:

| File | Purpose |
|---|---|
| `route.ts` | Named exports for HTTP handlers (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`) |
| `middlewares.ts` | Exports a `MiddlewareRoute[]` array registering per-route middleware, validators, and RBAC policies |
| `validators.ts` | Zod schemas for request body and query parameters |
| `query-config.ts` | `Entities` enum + field/filter configuration for remote query |

Example resource: `packages/medusa/src/api/admin/api-keys/`

## Request and Response Types

Route handlers use typed request and response parameters:

```typescript
// Unauthenticated request
MedusaRequest<Body, QueryFields>

// Authenticated request — adds req.auth_context
AuthenticatedMedusaRequest<Body, QueryFields>

// Response — typed wrapper around Express Response
MedusaResponse<Body>
```

Source: `packages/core/framework/src/http/types.ts:130`

Key fields on `MedusaRequest`:
- `req.scope` — `MedusaContainer` for resolving services and modules
- `req.validatedBody` — Zod-validated request body
- `req.validatedQuery` — Zod-validated query parameters
- `req.filterableFields` — filterable fields extracted from query
- `req.queryConfig` — `{ fields, pagination: { order, skip, take }, withDeleted }` for remote query
- `req.queryConfig.pagination` — pagination config
- `req.queryConfig.fields` — selected fields for response
- `req.locale` — resolved from `?locale=` query param, `x-medusa-locale` header, or store default

## Middleware Registration

Middleware is registered with `defineMiddlewares` from `@medusajs/framework/http` (re-exported from `packages/medusa/src/utils/define-middlewares.ts`):

```typescript
export const adminApiKeyRoutesMiddlewares: MiddlewareRoute[] = [
  {
    matcher: "/admin/api-keys/*",
    policies: [{ resource: Entities.api_key, operation: PolicyOperation.read }],
  },
  {
    method: ["GET"],
    matcher: "/admin/api-keys",
    middlewares: [
      validateAndTransformQuery(AdminGetApiKeysParams, QueryConfig.listTransformQueryConfig),
    ],
  },
]
```

`MiddlewareRoute` fields (`packages/core/framework/src/http/types.ts:61`):
- `matcher` — string or RegExp path pattern
- `methods` — array of HTTP verbs (replaces deprecated `method`)
- `middlewares` — array of `MedusaRequestHandler` functions
- `bodyParser` — `false` to disable, or `{ sizeLimit, preserveRawBody }` to configure
- `additionalDataValidator` — Zod shape merged into body validation
- `policies` — RBAC policy assertions `{ resource, operation }`

## Validation

Request validation uses `validateAndTransformBody` and `validateAndTransformQuery` (from `@medusajs/framework`) applied as middleware in the resource's `middlewares.ts`. Schemas are Zod objects defined in `validators.ts`. Validated values are placed on `req.validatedBody` and `req.validatedQuery`.

Example:
```typescript
// middlewares.ts
middlewares: [
  validateAndTransformBody(AdminCreateApiKey),
  validateAndTransformQuery(AdminGetApiKeyParams, QueryConfig.retrieveTransformQueryConfig),
]
```

Additional per-request Zod validators can be injected via `additionalDataValidator` on `MiddlewareRoute` and are available on `req.additionalDataValidator`.

## Authentication

Authentication is enforced via the `authenticate` middleware from `packages/core/framework/src/http/middlewares/authenticate-middleware.ts`.

It supports three auth types (`AuthType`): `SESSION_AUTH`, `BEARER_AUTH`, `API_KEY_AUTH`.

Resolution order:
1. API key (`sk_*` prefix in `Authorization: Basic` header) — resolves to `actor_type: "api-key"`
2. Session cookie (`req.session.auth_context`)
3. JWT Bearer token — verified with `jwtSecret` / `jwtPublicKey` from project config

On success, `req.auth_context` is set with `{ actor_id, actor_type, auth_identity_id, app_metadata, user_metadata }`.

Unauthorized requests receive `401 { message: "Unauthorized" }`.

Options:
- `allowUnauthenticated: true` — passes through unauthenticated requests (public endpoints)
- `allowUnregistered: true` — allows authenticated but unregistered actors (e.g. invite flows)

## Authorization (RBAC)

`MiddlewareRoute.policies` declares required resource/operation pairs. The `PolicyOperation` enum values include `read`, `create`, `update`, `delete`.

Example:
```typescript
policies: [{ resource: Entities.api_key, operation: PolicyOperation.create }]
```

## Route Handler Pattern

Handlers import workflows from `@medusajs/core-flows`, invoke them via `workflow(req.scope).run({ input })`, and return a typed JSON response:

```typescript
export const DELETE = async (
  req: AuthenticatedMedusaRequest,
  res: MedusaResponse<HttpTypes.AdminOrderDeleteResponse>
) => {
  const { id } = req.params
  await deleteOrderWorkflow(req.scope).run({ input: { id } })
  res.status(200).json({ id, object: "order", deleted: true })
}
```

Source: `packages/medusa/src/api/admin/orders/route.ts`

## Error Handling

Errors are thrown as `MedusaError` instances from `@medusajs/framework/utils`:

```typescript
throw new MedusaError(MedusaError.Types.NOT_FOUND, `Order with id: ${id} was not found`)
throw new MedusaError(MedusaError.Types.INVALID_DATA, "...")
throw new MedusaError(MedusaError.Types.NOT_ALLOWED, "Cannot update a cancelled order")
```

A custom `errorHandler` can be registered on `MiddlewaresConfig`:

```typescript
defineMiddlewares({ routes: [...], errorHandler: myHandler })
```

## Serialization

Responses are plain JSON objects. Field selection is driven by `req.queryConfig.fields` and resolved via the remote query mechanism (`ContainerRegistrationKeys.QUERY` from `req.scope`). DTOs are defined in `packages/core/types/`.
