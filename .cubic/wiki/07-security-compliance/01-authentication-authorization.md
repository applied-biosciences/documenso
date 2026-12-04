---
title: "Authentication & Identity"
wiki_page_id: "authentication-authorization"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/fixtures/authentication.ts](packages/app-tests/e2e/fixtures/authentication.ts)
- [packages/app-tests/e2e/document-auth/action-auth.spec.ts](packages/app-tests/e2e/document-auth/action-auth.spec.ts)
- [SECURITY.md](SECURITY.md)
- [AGENTS.md](AGENTS.md)
- [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-file-upload.spec.ts](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-file-upload.spec.ts)
- [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts)
</details>

# Authentication & Identity

The Authentication & Identity system manages user verification, session state, and programmatic access across the Documenso platform. It ensures that only authorized actors perform specific actions on documents, templates, and administrative settings. The system spans multiple layers, including web-based session management, API token validation, and specialized document-level authentication for recipients.

Sources: [ARCHITECTURE.md:46-56](ARCHITECTURE.md#L46-L56), [packages/app-tests/e2e/document-auth/action-auth.spec.ts](packages/app-tests/e2e/document-auth/action-auth.spec.ts)

## Authentication Methods

Documenso supports several authentication strategies tailored to the user's context, ranging from standard web sessions to cryptographically secure hardware-backed keys.

### User Authentication Types

*  **OAuth via Arctic**: Provides third-party identity verification.
*  **WebAuthn/Passkeys**: Supports biometric and hardware-based passwordless login.
*  **Session-based**: Manages web interface access via cookies for the React Router UI.
*  **API Tokens**: Enables programmatic access for integrations and external services.

Sources: [ARCHITECTURE.md:46-56](ARCHITECTURE.md#L46-L56), [ARCHITECTURE.md:143-146](ARCHITECTURE.md#L143-L146)

### Programmatic Authentication (API Tokens)

Programmatic access is granted through API tokens, which are passed in the `Authorization` header as a Bearer token. These tokens can be scoped to specific users and teams. For file uploads, the system uses a specialized `EmbeddingPresignToken` derived from a standard API token to authorize PDF uploads.

Sources: [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts:25-32](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts#L25-L32), [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-file-upload.spec.ts:20-30](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-file-upload.spec.ts#L20-L30)

| Token Type | Usage | Header Format |
| :--- | :--- | :--- |
| API Token | General REST/tRPC API access | `Authorization: Bearer <token>` |
| Presign Token | Authorized file uploads | `Authorization: Bearer <presign_token>` |
| Session Cookie | Web UI authentication | `Cookie: ...` |

Sources: [ARCHITECTURE.md:115-120](ARCHITECTURE.md#L115-L120), [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-file-upload.spec.ts:51-53](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-file-upload.spec.ts#L51-L53)

## Document and Recipient Identity

The system enforces authentication requirements at the document level. This ensures that recipients verify their identity before viewing or signing sensitive materials.

### Document Access Auth Options

Authentication requirements are defined in `authOptions` at both the global document level and the individual recipient level.

*  **Global Access/Action Auth**: Applies to all participants in the document flow.
*  **Recipient-Specific Auth**: Overrides or adds to global requirements for a specific signer.
*  **ACCOUNT Requirement**: Forces the recipient to be signed into a Documenso account that matches their assigned email.

Sources: [packages/app-tests/e2e/document-auth/action-auth.spec.ts:60-70](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L60-L70), [packages/app-tests/e2e/document-auth/action-auth.spec.ts:140-150](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L140-L150)

### Reauthentication Flow

When a document or field requires authentication, the system blocks the action and prompts for reauthentication if the current session does not satisfy the requirements.

```mermaid
flowchart TD
    A[Recipient Opens Sign Link] --> B{Auth Required?}
    B -- No --> C[Allow Access]
    B -- Yes --> D{User Authenticated?}
    D -- No --> E[Prompt for Login]
    D -- Yes --> F{Email Matches Recipient?}
    F -- No --> E
    F -- Yes --> C
    E --> G[Authenticate]
    G --> D
```

The diagram shows the logic used to gate access to document signing based on recipient authentication settings.
Sources: [packages/app-tests/e2e/document-auth/action-auth.spec.ts:98-105](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L98-L105), [packages/app-tests/e2e/document-auth/action-auth.spec.ts:165-175](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L165-L175)

## Architecture and Data Flow

Authentication is integrated into the core request flow of the Remix application.

### Request Middleware and Routing

The Hono server mounts different API versions and the main UI, applying relevant authentication checks at each entry point.

*  **/api/v1/\***: Validates API Tokens (Bearer).
*  **/api/v2/\***: Validates API Tokens or Session Cookies.
*  **/api/trpc/\***: Uses session-based authentication for the frontend.
*  **_authenticated+**: Protected routes in the web app that require a valid session.

Sources: [ARCHITECTURE.md:179-191](ARCHITECTURE.md#L179-L191), [ARCHITECTURE.md:200-205](ARCHITECTURE.md#L200-L205)

### Identity Management in tRPC

tRPC routers deconstruct context (`ctx`) to access the authenticated user and team. This context is used to verify ownership and permissions for operations like `getTemplateById` or `findDocuments`.

Sources: [CODE_STYLE.md:275-290](CODE_STYLE.md#L275-L290), [packages/app-tests/e2e/api/trpc/test-unauthorized-analytics-access.spec.ts:160-170](packages/app-tests/e2e/api/trpc/test-unauthorized-analytics-access.spec.ts#L160-L170)

## Security Controls

Documenso implements various security measures to protect identities and sensitive data.

*  **Rate Limiting**: Applied to sensitive actions like auth redemption and embedding flows.
*  **Audit Logging**: Every authentication-related event (e.g., recipient creation, document sent) is recorded in a document audit log.
*  **Team Isolation**: The `x-team-id` header is used to scope requests, and the system rejects attempts to manipulate this header to access data outside the user's authorized teams.

Sources: [AGENTS.md:144-153](AGENTS.md#L144-L153), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:630-645](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L630-L645), [packages/app-tests/e2e/api/trpc/test-unauthorized-analytics-access.spec.ts:250-265](packages/app-tests/e2e/api/trpc/test-unauthorized-analytics-access.spec.ts#L250-L265)

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Hono Server
    participant T as tRPC Router
    participant D as Database

    C->>H: GET /api/v2/document
    Note over H: Check Authorization Header
    H->>T: Forward with Context (User, Team)
    T->>D: SELECT * FROM documents WHERE teamId = ctx.teamId
    D-->>T: Results
    T-->>H: JSON Response
    H-->>C: 200 OK
```

The sequence diagram illustrates how authentication context is passed from the server middleware to the underlying database queries.
Sources: [ARCHITECTURE.md:179-191](ARCHITECTURE.md#L179-L191), [CODE_STYLE.md:275-290](CODE_STYLE.md#L275-L290)

## Summary

Documenso utilizes a multi-layered identity system that supports modern web standards like Passkeys and OAuth alongside traditional API tokens and session cookies. By integrating authentication into the document lifecycle through recipient-specific requirements, the platform ensures that legally binding actions are performed by verified individuals. The architecture maintains strict isolation through team-scoped queries and middleware-level authorization checks.
