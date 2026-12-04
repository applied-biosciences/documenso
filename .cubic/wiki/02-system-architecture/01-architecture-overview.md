---
title: "Architecture Overview"
wiki_page_id: "architecture-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [CODE_STYLE.md](CODE_STYLE.md)
- [WRITING_STYLE.md](WRITING_STYLE.md)

</details>

# Architecture Overview

Documenso is an open-source document signing platform structured as a monorepo. It enables users to create, send, and cryptographically sign documents. The system uses a modular architecture built with TypeScript, React Router (formerly Remix), and Hono.

The project organizes its logic into distinct applications and shared packages, utilizing Turborepo for build management and npm workspaces for dependency handling. It follows a strategy pattern to support swappable providers for storage, email, background jobs, and PDF signing.

Sources: [ARCHITECTURE.md:3-8](ARCHITECTURE.md#L3-L8), [README.md:9-14](README.md#L9-L14)

## System Component Hierarchy

The following diagram illustrates the high-level relationship between the application layer, internal packages, and external service providers.

```mermaid
flowchart TD
    subgraph Apps
        RemixApp[Remix App - apps/remix]
        OpenPage[Analytics API - apps/openpage-api]
    end

    subgraph Internal_Packages
        Lib[@documenso/lib]
        TRPC[@documenso/trpc]
        API_V1[@documenso/api]
        Prisma[@documenso/prisma]
        Signing[@documenso/signing]
    end

    subgraph External_Providers
        DB[(PostgreSQL)]
        S3[S3 Storage]
        KMS[Google KMS / HSM]
        Inngest[Inngest / Jobs]
    end

    RemixApp --> TRPC
    RemixApp --> API_V1
    TRPC --> Lib
    API_V1 --> Lib
    Lib --> Prisma
    Lib --> Signing
    Prisma --> DB
    Lib --> S3
    Lib --> Inngest
    Signing --> KMS
```

The architecture separates the frontend/API server (Hono) from core business logic (`@documenso/lib`) and the database layer (`@documenso/prisma`).
Sources: [ARCHITECTURE.md:10-38](ARCHITECTURE.md#L10-L38)

## Monorepo Structure

### Core Applications
| Package | Description | Port |
| :--- | :--- | :--- |
| `@documenso/remix` | Main application using React Router v7 and Hono server. | 3000 |
| `@documenso/openpage-api` | Publicly accessible analytics API. | 3003 |
| `@documenso/docs` | Documentation site powered by Fumadocs. | 3004 |

### Core Packages
| Package | Description |
| :--- | :--- |
| `@documenso/lib` | Contains core server-only, client-only, and universal business logic. |
| `@documenso/trpc` | tRPC API layer (API V2) with OpenAPI support. |
| `@documenso/prisma` | Database layer using Prisma ORM and Kysely. |
| `@documenso/ui` | Shared component library using Shadcn, Radix, and Tailwind. |
| `@documenso/signing` | PDF cryptographic signing logic (Local P12 or Google Cloud KMS). |
| `@documenso/auth` | Authentication logic (OAuth via Arctic, Passkeys). |

Sources: [ARCHITECTURE.md:42-70](ARCHITECTURE.md#L42-L70), [README.md:120-135](README.md#L120-L135)

## API Architecture

Documenso maintains two versions of its API alongside an internal tRPC layer for frontend communication.

### API Versions and Routing
*  **API V1 (Deprecated):** A contract-based REST API built with `ts-rest`. It uses Bearer token authentication and follows standard RESTful patterns.
*  **API V2 (Current):** An action-based API built with tRPC and `trpc-to-openapi`. It supports both API tokens and session cookies.
*  **Internal tRPC:** Facilitates direct frontend-to-backend communication via session-based authentication.

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as Hono Server
    participant T as tRPC (V2/Internal)
    participant R as ts-rest (V1)
    participant L as Core Lib

    B->>H: Request to /api/v2/*
    H->>T: Route to tRPC Handler
    T->>L: Execute Business Logic
    L-->>T: Return Data
    T-->>H: Format Response
    H-->>B: JSON Response

    B->>H: Request to /api/v1/*
    H->>R: Route to ts-rest Handler
    R->>L: Execute Business Logic
    L-->>R: Return Data
    R-->>H: Format Response
    H-->>B: JSON Response
```

Sources: [ARCHITECTURE.md:90-128](ARCHITECTURE.md#L90-L128), [ARCHITECTURE.md:204-219](ARCHITECTURE.md#L204-L219)

## Strategy Pattern and Swappable Providers

The codebase utilizes a strategy pattern, often implemented with `ts-pattern`, to select infrastructure providers based on environment variables.

### Provider Configurations
| Category | Env Variable | Options |
| :--- | :--- | :--- |
| **Storage** | `NEXT_PUBLIC_UPLOAD_TRANSPORT` | `database`, `s3` |
| **PDF Signing** | `NEXT_PRIVATE_SIGNING_TRANSPORT` | `local`, `gcloud-hsm` |
| **Email** | `NEXT_PRIVATE_SMTP_TRANSPORT` | `smtp-auth`, `resend`, `mailchannels` |
| **Jobs** | `NEXT_PRIVATE_JOBS_PROVIDER` | `local`, `inngest`, `bullmq` |

Sources: [ARCHITECTURE.md:156-198](ARCHITECTURE.md#L156-L198), [ARCHITECTURE.md:244-255](ARCHITECTURE.md#L244-L255)

## Background Jobs Architecture

Async operations such as email delivery and document sealing are handled by a job provider system.

```mermaid
flowchart TD
    Trigger[triggerJob] --> Provider{Job Provider}
    Provider -- local --> DBQueue[Database Queue]
    Provider -- inngest --> InngestCloud[Inngest Cloud]
    Provider -- bullmq --> Redis[Redis/BullMQ]
    
    DBQueue --> Handler[Job Handler]
    InngestCloud --> Handler
    Redis --> Handler
    
    Handler --> Task[Email/Sealing/Webhook]
```

Jobs are defined in `packages/lib/jobs/definitions/` and implemented via specific clients in `packages/lib/jobs/client/`.
Sources: [ARCHITECTURE.md:135-154](ARCHITECTURE.md#L135-L154)

## Code and Development Patterns

### Architectural Constraints
*  **Functional Programming:** The project avoids classes in favor of functional components and declarative patterns.
*  **Validation:** Input validation is strictly enforced using Zod schemas.
*  **Error Handling:** A custom `AppError` class standardizes error reporting across the stack.
*  **Type Safety:** TypeScript is used exclusively, with a preference for `type` aliases over `interfaces`.

### Request Flow for Document Signing
1.  **Upload:** Document is stored via the configured Storage Provider (S3 or Database).
2.  **Preparation:** Recipients and fields are added via tRPC/API calls.
3.  **Distribution:** The `send.signing.requested.email` job triggers the Email Provider.
4.  **Signing:** Recipients sign the document.
5.  **Sealing:** The `internal.seal-document` job invokes the Signing Provider (Local or HSM) to finalize the PDF.

Sources: [AGENTS.md:21-48](AGENTS.md#L21-L48), [CODE_STYLE.md:15-30](CODE_STYLE.md#L15-L30), [ARCHITECTURE.md:221-240](ARCHITECTURE.md#L221-L240)

## Conclusion

Documenso's architecture emphasizes trust and flexibility through its open-source, modular design. By decoupling core business logic from infrastructure providers, the platform supports varied deployment environments ranging from local development with Docker to enterprise-scale cloud infrastructures using S3 and Hardware Security Modules (HSM).
