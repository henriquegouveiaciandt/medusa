# API Standards

## Overview

The repository implements a REST HTTP API built on Express. Two API surfaces exist: `admin` (authenticated) and `store` (partially public). Authentication routes live under `auth/`. Webhook routes live under `hooks/`.

## Route File Convention

Route handlers are defined as named exports in `route.ts` files. The HTTP method name is the export name:

```typescript
// packages/medusa/src/api/admin/api-keys/[id]/route.ts
export const GET = async (req, res) => { ... }
export const POST = async (req, res) => { ... }
export const DELETE = async (req, res) => { ... }
```

Supported method exports observed in the codebase: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`.

## Request and Response Types

Route handlers use typed request and response objects from `@medusajs/framework/http`:

- `MedusaRequest<Body, QueryFields>` — base request extending Express `Request`. Carries `scope` (DI container), `validatedBody`, `validatedQuery`, `queryConfig`, `filterableFields`, `listConfig`, `retrieveConfig`, `errors`, `requestId`, `locale`, and `rawBody`.
- `AuthenticatedMedusaRequest<Body, QueryFields>` — extends `MedusaRequest`, adds `auth_context` (`actor_id`, `actor_type`, `auth_identity_id`, `auth_provider`, `app_metadata`, `user_metadata`), `publishable_key_context`, `secret_key_context`, and `policies`.
- `MedusaStoreRequest<Body, QueryFields>` — extends `MedusaRequest`, adds optional `auth_context` and required `publishable_key_context`.
- `MedusaResponse<Body>` — typed alias for Express `Response<Body>`.
- `MedusaNextFunction` — typed alias for Express `NextFunction`.

HTTP types (DTOs for request bodies and response shapes) are defined in `@medusajs/framework/types` under the `HttpTypes` namespace.

## Authentication

Authentication is handled by the `authenticate` middleware from `packages/core/framework/src/http/middlewares/authenticate-middleware.ts`.

The middleware supports three auth types, defined as:
- `SESSION_AUTH` — session-based authentication via `express-session`
- `BEARER_AUTH` — JWT token in the `Authorization: Bearer <token>` header; JWT is verified using the project's `jwtSecret` or `jwtPublicKey`
- `API_KEY_AUTH` — secret API key in the `Authorization: Basic <base64-encoded-key>` header (tokens prefixed with `sk_`)

The `authenticate(actorType, authType, options)` function returns an Express `RequestHandler`. On success it populates `req.auth_context`. On failure it returns HTTP 401 with `{ message: "Unauthorized" }`.

Admin routes use `actorType: "user"`. The `allowUnauthenticated` option enables public endpoints. The `allowUnregistered` option allows authenticated tokens with no registered actor (used for invite flows).

## Middleware Registration

Middleware is registered via `defineMiddlewares` from `packages/core/framework/src/http/utils/define-middlewares.ts`. Each route can specify:

```typescript
{
  matcher: string | RegExp,
  methods?: MiddlewareVerb[],
  bodyParser?: ParserConfigArgs | false,
  additionalDataValidator?: ZodRawShape,
  middlewares?: MiddlewareFunction[],
  policies?: { resource: string; operation: string } | Array<...>
}
```

The `bodyParser` field accepts JSON, text, and urlencoded parsers. Setting `bodyParser: false` disables parsing for that route. Setting `preserveRawBody: true` stores the raw buffer on `req.rawBody`.

Body parsers are implemented in `packages/core/framework/src/http/middlewares/bodyparser.ts` using Express `json()`, `text()`, and `urlencoded()` with memoized instances.

Module-specific middleware files are observed at `packages/medusa/src/api/admin/<resource>/middlewares.ts`, exporting a named constant (e.g., `adminApiKeyRoutesMiddlewares`, `adminCampaignRoutesMiddlewares`).

## Validation

Request validation uses Zod. The `additionalDataValidator` field on middleware routes accepts a `ZodRawShape`. Query and body validation use `validateAndTransformQuery` / `validateQuery` from `packages/core/framework/src/http/utils/validate-query.ts`.

## Dependency Resolution

Inside route handlers, services and utilities are resolved from the DI container via `req.scope.resolve(...)`. The container is a `MedusaContainer` instance. Key registration names are defined under `ContainerRegistrationKeys` from `@medusajs/framework/utils`.

Example observed in route files:
```typescript
const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
```

## Pagination and Fields

Request objects carry pagination and field selection through `req.queryConfig`:
```typescript
req.queryConfig = {
  fields: string[],
  pagination: { order?: Record<string, string>; skip: number; take?: number },
  withDeleted?: boolean
}
```

Filterable fields are available on `req.filterableFields`.

## Workflow Invocation Pattern

Route handlers invoke core-flows workflows rather than directly calling module services. Observed pattern:

```typescript
await deleteApiKeysWorkflow(req.scope).run({ input: { ids: [id] } })
```

The workflow function accepts the DI container (`req.scope`) and returns a runner with `.run({ input })`.

## Error Handling

Application errors are thrown as `MedusaError` instances from `@medusajs/framework/utils`. Observed error types used in route handlers and services:

- `MedusaError.Types.NOT_FOUND` — resource not found; example response observed: HTTP 404
- `MedusaError.Types.INVALID_DATA` — invalid input
- `MedusaError.Types.NOT_ALLOWED` — operation not permitted

The `defineMiddlewares` function also accepts an `errorHandler` to register a custom Express error-handling function.

## Response Shape Convention

Observed response shapes from route files follow these patterns:
- Single resource: `res.status(200).json({ <resource_name>: data })`
- Delete: `res.status(200).json({ id, object: "<resource_type>", deleted: true })`
- List: `res.status(200).json({ <resources>: data, count, limit, offset })`

## Store API

Store routes use `MedusaStoreRequest` which requires a `publishable_key_context` carrying `key` and `sales_channel_ids`.

## Admin API Observed Domains

The following resource directories are present under `packages/medusa/src/api/admin/`:

`api-keys`, `campaigns`, `claims`, `collections`, `currencies`, `customer-groups`, `customers`, `draft-orders`, `exchanges`, `feature-flags`, `fulfillment-providers`, `fulfillment-sets`, `fulfillments`, `index`, `inventory-items`, `invites`, `locales`, `notifications`, `order-changes`, `order-edits`, `orders`, `payment-collections`, `payments`, `plugins`, `price-lists`, `price-preferences`, `product-categories`, `product-tags`, `product-types`, `product-variants`, and additional resources not enumerated.

## JS SDK (Client-Side)

The `@medusajs/js-sdk` package provides typed client classes for consuming the API. Admin resources are accessed through the `sdk.admin.*` namespace (e.g., `sdk.admin.productVariant.list()`). Store resources through `sdk.store.*`. Authentication through `sdk.auth.*`. The SDK uses a `Client` instance that sends typed `fetch` requests.
