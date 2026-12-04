---
title: "tRPC API Layer"
wiki_page_id: "api-trpc-layer"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/trpc/server/trpc.ts](packages/trpc/server/trpc.ts)
- [apps/remix/server/router.ts](apps/remix/server/router.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [AGENTS.md](AGENTS.md)
- [CODE_STYLE.md](CODE_STYLE.md)
- [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts)
</details>

# tRPC API Layer

The tRPC API Layer provides a typesafe communication interface between the Documenso frontend and backend. It powers both the internal application logic and the public API V2. By using tRPC, the project ensures that changes in backend schemas immediately propagate to the frontend, preventing runtime type mismatches.

Sources: [ARCHITECTURE.md:41-45](ARCHITECTURE.md#L41-L45), [ARCHITECTURE.md:95-103](ARCHITECTURE.md#L95-L103)

## Architecture Overview

Documenso implements tRPC in two distinct capacities: an internal API for the web application and a public-facing API (V2) that supports OpenAPI. The layer integrates with the Hono server in `apps/remix` and utilizes middlewares for session management, API token validation, and rate limiting.

### API Mounting Points

The tRPC layer is exposed through three main URL patterns:
*  `/api/trpc/*`: Internal communication for the React Router UI.
*  `/api/v2/*`: Stable public API V2.
*  `/api/v2-beta/*`: Beta features of the public API V2.

Sources: [apps/remix/server/router.ts:133-157](apps/remix/server/router.ts#L133-L157), [ARCHITECTURE.md:110-113](ARCHITECTURE.md#L110-L113)

### Logical Structure

The server-side implementation is organized into modular routers. Each router handles a specific domain, such as documents, templates, or envelopes. Each route resides in its own file, accompanied by a corresponding `.types.ts` file for request and response schemas.

Sources: [AGENTS.md:46-49](AGENTS.md#L46-L49), [ARCHITECTURE.md:118-125](ARCHITECTURE.md#L118-L125)

```mermaid
flowchart TD
    subgraph Client
        UI[React Router UI]
        External[External Integrations]
    end

    subgraph Server_Hono[Hono Server]
        TRPC_Handler[tRPC Server Handler]
        OpenAPI_Handler[OpenAPI Server Handler]
    end

    subgraph Routers[Domain Routers]
        DocRouter[Document Router]
        TempRouter[Template Router]
        EnvRouter[Envelope Router]
    end

    UI -->|Internal Call| TRPC_Handler
    External -->|API V2| OpenAPI_Handler
    TRPC_Handler --> Routers
    OpenAPI_Handler --> Routers
```

The diagram shows how requests from different sources route through Hono handlers to domain-specific tRPC routers.
Sources: [apps/remix/server/router.ts:133-157](apps/remix/server/router.ts#L133-L157), [ARCHITECTURE.md:231-244](ARCHITECTURE.md#L231-L244)

## Security and Authentication

Authentication is handled via tRPC middlewares that verify either session cookies or API tokens.

### Middleware Procedures

| Procedure Name | Requirement | Description |
| :--- | :--- | :--- |
| `procedure` | None | Base procedure with basic logging. |
| `authenticatedProcedure` | Session or Token | Requires a valid session cookie or an `Authorization: Bearer` API token. |
| `maybeAuthenticatedProcedure` | Optional | Attaches user info if present; otherwise permits anonymous access. |
| `adminProcedure` | Admin Session | Requires the user to have the `isAdmin` flag set in their profile. |

Sources: [packages/trpc/server/trpc.ts:316-321](packages/trpc/server/trpc.ts#L316-L321), [packages/trpc/server/trpc.ts:246-270](packages/trpc/server/trpc.ts#L246-L270)

### Token and Session Validation

The `authenticatedMiddleware` extracts the token from the `Authorization` header. If a token is provided, it validates it using `getApiTokenByToken`. For session-based calls, it checks for a valid session and enforces restrictions on "Embed Sessions" (signer-only sessions) unless the route explicitly allows them via the `allowEmbedSession` metadata flag.

Sources: [packages/trpc/server/trpc.ts:100-117](packages/trpc/server/trpc.ts#L100-L117), [packages/trpc/server/trpc.ts:153-155](packages/trpc/server/trpc.ts#L153-L155)

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Auth Middleware
    participant R as tRPC Router
    participant DB as Database

    C->>M: Request with Header/Cookie
    alt Has Authorization Header
        M->>DB: getApiTokenByToken()
        DB-->>M: Token/User Data
    else Has Session Cookie
        M->>M: Validate session
    end
    
    M->>M: assertUserNotDisabled()
    
    alt Unauthorized
        M--xC: 401 Unauthorized
    else Authorized
        M->>R: Execute Procedure
        R-->>C: Data Result
    end
```

The sequence diagram illustrates the authentication flow within the tRPC middleware, covering both API tokens and sessions.
Sources: [packages/trpc/server/trpc.ts:93-165](packages/trpc/server/trpc.ts#L93-L165)

## OpenAPI Integration (API V2)

Documenso uses `trpc-to-openapi` to generate a RESTful REST-compliant layer over its tRPC procedures. This allows the same logic to serve both internal React components and external developers.

### Route Metadata

Procedures intended for the public API must include `openapi` metadata in their definition. This metadata includes the HTTP method, path, and tags used for documentation generation.

Sources: [packages/trpc/server/trpc.ts:15-32](packages/trpc/server/trpc.ts#L15-L32)

### Parameter and Response Schemas

To maintain technical consistency, the project follows strict naming conventions for schemas:
*  **Request Schema**: `Z[RouteName]RequestSchema` (Zod object).
*  **Response Schema**: `Z[RouteName]ResponseSchema` (Zod object).
*  **Nested Data**: Update routes must put the ID at the top level and modifications inside a `data` object.

Sources: [AGENTS.md:46-55](AGENTS.md#L46-L55), [CODE_STYLE.md:278-285](CODE_STYLE.md#L278-L285)

## Error Handling

The tRPC layer uses a custom `errorFormatter` to convert internal `AppError` instances into tRPC-compatible error shapes.

1.  **Detection**: The formatter checks if the error is an instance of `AppError`.
2.  **Header Propagation**: If the `AppError` contains specific headers (e.g., for rate limiting), they are appended to the response.
3.  **Status Mapping**: Error codes are mapped to HTTP status codes using `genericErrorCodeToTrpcErrorCodeMap`.
4.  **JSON Transformation**: The error is serialized via `AppError.toJSON()` for the client.

Sources: [packages/trpc/server/trpc.ts:41-70](packages/trpc/server/trpc.ts#L41-L70)

## Implementation Patterns

When creating new tRPC routes, developers must adhere to the following code styles:
*  **Deconstruction**: Deconstruct the `input` and `ctx` arguments on their own lines.
*  **Verb-based naming**: Prefer names like `get`, `getMany`, `create`, `update`, and `delete`.
*  **Parallelism**: Use `Promise.all` for independent database queries within a procedure to improve performance.

Sources: [AGENTS.md:52-54](AGENTS.md#L52-L54), [CODE_STYLE.md:267-275](CODE_STYLE.md#L267-L275), [CODE_STYLE.md:179-183](CODE_STYLE.md#L179-L183)

### Example Procedure Definition

```typescript
export const getDocument = authenticatedProcedure
  .meta({
    openapi: {
      method: 'GET',
      path: '/v2/document/{documentId}',
      summary: 'Get a document',
      tags: ['Document'],
    },
  })
  .input(ZGetDocumentRequestSchema)
  .query(async ({ input, ctx }) => {
    const { documentId } = input;
    const { user } = ctx;

    return await getDocumentById({
      documentId,
      userId: user.id,
    });
  });
```

*Note: This structure reflects the patterns defined in the project's coding standards and router organization.*
Sources: [packages/trpc/server/trpc.ts:15-32](packages/trpc/server/trpc.ts#L15-L32), [AGENTS.md:46-55](AGENTS.md#L46-L55), [CODE_STYLE.md:267-275](CODE_STYLE.md#L267-L275)

## Summary

The tRPC API Layer serves as the backbone for Documenso's data operations. By combining internal tRPC procedures with an OpenAPI-compatible public API V2, the system maintains strict typesafety across its various interfaces. The integration of robust middlewares ensures that security, logging, and performance optimizations are applied consistently to every request.

Sources: [ARCHITECTURE.md:95-103](ARCHITECTURE.md#L95-L103), [packages/trpc/server/trpc.ts:316-321](packages/trpc/server/trpc.ts#L316-L321)
