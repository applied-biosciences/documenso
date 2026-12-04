---
title: "Public API"
wiki_page_id: "public-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/api/v1/openapi.ts](packages/api/v1/openapi.ts)
- [packages/trpc/server/open-api.ts](packages/trpc/server/open-api.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts)
- [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts)
- [packages/api/package.json](packages/api/package.json)
</details>

# Public API

The Public API provides external programmatic access to Documenso for integrating applications, automating workflows, and building custom tools. It exists in two primary versions: API V1, which is a deprecated RESTful interface, and API V2, the current active version built on tRPC with OpenAPI support.

Sources: [ARCHITECTURE.md:65-98](ARCHITECTURE.md#L65-L98), [packages/trpc/server/open-api.ts:8-11](packages/trpc/server/open-api.ts#L8-L11)

## API Architecture and Versions

Documenso maintains two distinct API layers to support legacy integrations and modern development.

### API V1 (Deprecated)
API V1 uses the `ts-rest` framework for contract-based REST interactions. It is mounted at `/api/v1/*` and requires an API Token provided via a Bearer header for authentication. This version follows a standard RESTful pattern, organizing resources such as documents and templates with nested recipients and fields.

Sources: [ARCHITECTURE.md:67-78](ARCHITECTURE.md#L67-L78), [packages/api/v1/openapi.ts:7-16](packages/api/v1/openapi.ts#L7-L16)

### API V2 (Current)
API V2 is the active development version. It leverages `tRPC` combined with `trpc-to-openapi` to generate OpenAPI-compliant endpoints. It is mounted at `/api/v2/*` (stable) and `/api/v2-beta/*` (experimental). This version shifts toward an action-based pattern, providing high-level operations for documents, templates, envelopes, and folders.

Sources: [ARCHITECTURE.md:80-92](ARCHITECTURE.md#L80-L92), [packages/trpc/server/open-api.ts:5-17](packages/trpc/server/open-api.ts#L5-L17)

### Version Comparison Table

| Feature | API V1 | API V2 |
| :--- | :--- | :--- |
| **Framework** | ts-rest | tRPC + trpc-to-openapi |
| **Path** | `/api/v1/` | `/api/v2/` / `/api/v2-beta/` |
| **Auth** | API Token (Bearer) | API Token or Session Cookie |
| **Pattern** | RESTful (Resource-based) | Action-based |
| **Status** | Deprecated (Maintained) | Active |

Sources: [ARCHITECTURE.md:65-98](ARCHITECTURE.md#L65-L98)

## Request and Authentication Flow

All public API requests must include valid credentials. API V1 specifically utilizes `apiKey` security in the header, while API V2 supports both API Tokens and session-based authentication for versatility.

```mermaid
sequenceDiagram
    participant Client as External Client
    participant Hono as Hono Server (app/remix)
    participant Auth as Auth Middleware
    participant V2 as API V2 (tRPC/OpenAPI)
    participant V1 as API V1 (ts-rest)

    Client->>Hono: HTTP Request (Authorization: Bearer <token>)
    Hono->>Auth: Validate Token
    Auth-->>Hono: Token Validated

    alt Path starts with /api/v2
        Hono->>V2: Process via tRPC Router
        V2-->>Client: JSON Response
    else Path starts with /api/v1
        Hono->>V1: Process via ts-rest Contract
        V1-->>Client: JSON Response
    end
```

*The diagram shows how a request is routed through the Hono server based on the versioned URL path after authentication.*
Sources: [ARCHITECTURE.md:162-177](ARCHITECTURE.md#L162-L177), [packages/trpc/server/open-api.ts:13-28](packages/trpc/server/open-api.ts#L13-L28), [packages/api/v1/openapi.ts:27-36](packages/api/v1/openapi.ts#L27-L36)

## Key Resource Operations

The APIs facilitate several core actions across the document signing lifecycle.

### Document and Envelope Management
API V2 introduces the concept of **Envelopes**, which can contain multiple documents (envelope items). The API allows for creating, duplicating, distributing, and deleting these envelopes.
*  **Creation**: Uploads PDF files and associated metadata to create a new envelope.
*  **Distribution**: Triggers the sending process to recipients.
*  **Validation**: Rejects invalid attachment URLs (non-HTTP/HTTPS) and ensures recipients have required fields before sending.

Sources: [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:132-260](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L132-L260), [packages/app-tests/e2e/envelope-editor-v2/attachment-url-validation.spec.ts:31-48](packages/app-tests/e2e/envelope-editor-v2/attachment-url-validation.spec.ts#L31-L48)

### Recipient and Field Operations
Both API versions allow managing signers and their interaction points on documents.
*  **Recipients**: Add, update, or remove signers from a document or template.
*  **Fields**: Place signature, text, or checkbox fields. API V2 supports "create-many" and "update-many" operations for bulk field management.
*  **Prefilling**: Allows developers to instantiate a document from a template while pre-populating specific fields with data.

Sources: [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts:250-410](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts#L250-L410), [packages/app-tests/e2e/api/v2/template-field-prefill.spec.ts:160-200](packages/app-tests/e2e/api/v2/template-field-prefill.spec.ts#L160-L200)

## Security and Authorization

The API enforces strict ownership and team-level access controls. 

1.  **Ownership Check**: A user cannot access or delete documents owned by another user via the API; such requests return a `404 Not Found` or `401 Unauthorized` status.
2.  **Team Isolation**: Requests using the `x-team-id` header are validated against the user's team membership to prevent data leakage between teams.
3.  **Visibility Levels**: The API respects document visibility settings (e.g., `ADMIN`, `MANAGER_AND_ABOVE`, `EVERYONE`), showing only authorized envelopes in list endpoints.

Sources: [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts:25-50](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts#L25-L50), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:1034-1060](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L1034-L1060), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:1140-1180](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L1140-L1180)

```mermaid
flowchart TD
    Req[Incoming API Request] --> AuthCheck{Valid Token?}
    AuthCheck -- No --> FailAuth[401 Unauthorized]
    AuthCheck -- Yes --> Ownership{Owns Resource OR Team Admin?}
    Ownership -- No --> FailAccess[404/401 Access Denied]
    Ownership -- Yes --> LimitCheck{Rate Limit/Input Valid?}
    LimitCheck -- Pass --> Execution[Execute Operation]
    Execution --> Success[200 OK Response]
```

*Standard authorization logic applied to Public API requests to ensure data isolation.*
Sources: [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts:22-100](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts#L22-L100), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:75-120](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L75-L120)

## Summary

The Documenso Public API provides a robust interface for document automation. While API V1 remains available for backward compatibility, API V2 is the recommended path for new integrations, offering a more powerful tRPC-backed architecture with full OpenAPI documentation and advanced envelope management capabilities.

Sources: [ARCHITECTURE.md:65-98](ARCHITECTURE.md#L65-L98), [packages/api/v1/openapi.ts:7-13](packages/api/v1/openapi.ts#L7-L13)
