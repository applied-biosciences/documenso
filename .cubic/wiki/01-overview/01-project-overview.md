---
title: "Project Overview"
wiki_page_id: "project-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
- [CODE_STYLE.md](CODE_STYLE.md)
- [WRITING_STYLE.md](WRITING_STYLE.md)
</details>

# Project Overview

Documenso is an open-source document signing platform designed as a trusted alternative to proprietary signing tools. It enables users to create, send, and sign documents electronically while maintaining full control over their infrastructure through self-hosting capabilities. The project is built as a TypeScript monorepo using npm workspaces and Turborepo.

The system architecture prioritizes modularity and extensibility through a strategy pattern for core services such as storage, email, and PDF signing. This allows developers to switch between local development providers and production-grade cloud services like AWS S3 or Google Cloud KMS via environment variables.

Sources: [README.md:32-38](README.md#L32-L38), [ARCHITECTURE.md:5-9](ARCHITECTURE.md#L5-L9), [ARCHITECTURE.md:124-126](ARCHITECTURE.md#L124-L126)

## System Architecture

Documenso follows a layered monorepo structure where the main application logic resides in `apps/remix`, supported by specialized packages in `packages/`. The application uses a Hono server to host a React Router UI alongside multiple API layers.

```mermaid
graph TD
    User[User Browser] --> Hono[Hono Server /apps/remix]
    Hono --> API_V1[REST API V1 /packages/api]
    Hono --> API_V2[tRPC API V2 /packages/trpc]
    Hono --> UI[React Router UI]
    
    API_V1 --> Core[@documenso/lib]
    API_V2 --> Core
    UI --> Core
    
    Core --> Prisma[@documenso/prisma]
    Prisma --> DB[(PostgreSQL)]
```

The diagram above illustrates the request flow from the browser through the Hono server to the respective API and UI layers.

Sources: [ARCHITECTURE.md:11-30](ARCHITECTURE.md#L11-L30), [ARCHITECTURE.md:161-177](ARCHITECTURE.md#L161-L177)

### Core Components

| Package | Purpose | Technology |
| :--- | :--- | :--- |
| `@documenso/remix` | Main web application and server | React Router v7, Hono |
| `@documenso/lib` | Core business logic and job definitions | TypeScript |
| `@documenso/trpc` | tRPC API layer (API V2) | tRPC, OpenAPI |
| `@documenso/api` | Legacy REST API layer (API V1) | ts-rest |
| `@documenso/prisma` | Database ORM and schema | Prisma, Kysely |
| `@documenso/signing` | Cryptographic PDF signing | @libpdf/core |
| `@documenso/ui` | Shared component library | Tailwind CSS, Radix UI |

Sources: [ARCHITECTURE.md:43-57](ARCHITECTURE.md#L43-L57), [ARCHITECTURE.md:76-90](ARCHITECTURE.md#L76-L90)

## Swappable Infrastructure Providers

The project uses a strategy pattern to support different infrastructure backends. You configure these by setting specific environment variables.

### Provider Categories

1.  **Storage**: Manages PDF file storage.
  *  `database`: Stores files as Base64 strings directly in PostgreSQL.
  *  `s3`: Uses S3-compatible storage.
2.  **PDF Signing**: Handles cryptographic signatures.
  *  `local`: Uses a local P12 certificate file.
  *  `gcloud-hsm`: Utilizes Google Cloud KMS.
3.  **Background Jobs**: Processes asynchronous tasks like email and document sealing.
  *  `local`: Database-backed queue for simple setups.
  *  `inngest`: Managed cloud service for scale.

Sources: [ARCHITECTURE.md:124-159](ARCHITECTURE.md#L124-L159)

## Document Signing Workflow

The signing process involves multiple stages, from initial upload to final cryptographic sealing. Background jobs manage the transitions between these states to ensure a responsive user experience.

```mermaid
sequenceDiagram
    participant U as User
    participant S as Storage Provider
    participant J as Job Provider
    participant P as Signing Provider

    U->>S: Upload PDF
    U->>U: Add Recipients & Fields
    U->>J: Trigger "Send Document"
    J-->>U: Email Signers
    Note over U: Signer Completes Fields
    U->>J: Trigger "Seal Document"
    J->>P: Request Cryptographic Sign
    P->>S: Update Signed PDF
    S-->>U: Final Document Available
```

This sequence shows how the system coordinates between storage, job queues, and signing providers to finalize a document.

Sources: [ARCHITECTURE.md:179-204](ARCHITECTURE.md#L179-L204)

## Development and Contribution

Documenso enforces strict coding standards to maintain consistency across the monorepo. It utilizes AI-assisted development tools like OpenCode to streamline workflows.

### Coding Standards
*  **Language**: TypeScript is required for all code.
*  **Patterns**: Prefer functional components and hooks over classes.
*  **Exports**: Components must use named exports.
*  **Validation**: Use Zod for schema validation and form handling.
*  **Error Handling**: Use the custom `AppError` class for application-level errors.

Sources: [AGENTS.md:15-28](AGENTS.md#L15-L28), [CODE_STYLE.md:13-18](CODE_STYLE.md#L13-L18)

### Contribution Policy
Documenso remains open source under the AGPLv3 license. However, the project has paused the acceptance of external pull requests for security reasons. Contributors are encouraged to participate by opening detailed issues that act as technical specifications.

Sources: [CONTRIBUTING.md:3-15](CONTRIBUTING.md#L3-L15), [README.md:124-128](README.md#L124-L128)

### Local Setup
To begin development, you must have Node.js (v24+) and PostgreSQL. The project provides a "Developer Quickstart" using Docker to spin up necessary services.

1.  Clone the repository.
2.  Configure the `.env` file using `.env.example`.
3.  Run `npm run dx` to start the database and mail server (Inbucket).
4.  Run `npm run dev` to start the web application on `localhost:3000`.

Sources: [README.md:154-175](README.md#L154-L175)

## Summary

Documenso provides a comprehensive infrastructure for electronic document signing. By leveraging a modern TypeScript stack and a modular architecture with swappable providers, it offers both ease of use for end-users and deep flexibility for developers and self-hosters. The project maintains high standards for code quality and security, ensuring it serves as a reliable open-source alternative in the digital trust space.
