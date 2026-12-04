---
title: "Getting Started"
wiki_page_id: "getting-started"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
- [WRITING_STYLE.md](WRITING_STYLE.md)
- [CODE_STYLE.md](CODE_STYLE.md)
</details>

# Getting Started

Documenso is an open-source document signing platform designed to provide a trusted alternative to proprietary signing tools. This guide describes the initial steps for setting up the development environment, understanding the system architecture, and interacting with the codebase. The project uses a monorepo structure managed with npm workspaces and Turborepo.

Sources: [README.md:27-31](README.md#L27-L31), [ARCHITECTURE.md:6-7](ARCHITECTURE.md#L6-L7)

## Development Environment Setup

To develop Documenso locally, you must install Node.js (v24 or above) and a PostgreSQL database. The project supports Docker for managing local infrastructure, such as databases and mail servers.

### Quickstart Procedure

1. Fork and clone the repository to your local machine.
2. Create a `.env` file by copying the template: `cp .env.example .env`.
3. Spin up the infrastructure (PostgreSQL and Inbucket mail server) using `npm run dx`.
4. Start the development server with `npm run dev`.

Sources: [README.md:104-122](README.md#L104-L122)

### Local Infrastructure Access

| Service | URL / Port | Description |
| :--- | :--- | :--- |
| **Web Application** | `http://localhost:3000` | Main Remix/Hono application |
| **Inbucket Mail UI** | `http://localhost:9000` | Interface for viewing outgoing emails |
| **SMTP Port** | `2500` | Local SMTP port for the mail server |
| **PostgreSQL Port** | `54320` | Database connection port |

Sources: [README.md:124-131](README.md#L124-L131), [README.md:162-164](README.md#L162-L164)

---

## System Architecture

Documenso operates as a monorepo where the main application (`apps/remix`) interacts with various core packages. It utilizes Hono as the server framework and React Router (Remix) for the frontend.

### Architecture Overview Diagram

The following diagram illustrates the relationship between the web application, API layers, and swappable providers.

```mermaid
flowchart TD
    subgraph Apps
        RA[Remix App - apps/remix]
    end
    subgraph API_Layers
        V1[API V1 - ts-rest]
        V2[API V2 - tRPC]
    end
    subgraph Core_Packages
        LIB[lib - business logic]
        PR[prisma - database]
        SI[signing - PDF logic]
    end
    subgraph External
        DB[(PostgreSQL)]
        S3[S3 Storage]
    end

    RA --> V1
    RA --> V2
    V1 --> LIB
    V2 --> LIB
    LIB --> PR
    PR --> DB
    LIB --> SI
    SI -.-> S3
```

Sources: [ARCHITECTURE.md:9-36](ARCHITECTURE.md#L9-L36)

### Core Components

*  **API V2 (`@documenso/trpc`):** The current action-based API pattern using tRPC with OpenAPI support.
*  **Storage Providers:** Supports both database-backed (Base64) and S3-compatible storage.
*  **Signing Providers:** Handles cryptographic PDF signing via local P12 files or Google Cloud KMS.
*  **Background Jobs:** Processes asynchronous tasks like email delivery and document sealing using Ingest or local database queues.

Sources: [ARCHITECTURE.md:46-56](ARCHITECTURE.md#L46-L56), [ARCHITECTURE.md:123-145](ARCHITECTURE.md#L123-L145)

---

## Development Workflow

Contributors must follow specific command patterns and code standards to maintain consistency.

### Common Commands

| Command | Action |
| :--- | :--- |
| `npm run build` | Builds all packages in the monorepo |
| `npm run lint:fix` | Automatically fixes linting issues |
| `npm run typecheck -w @documenso/remix` | Runs type checking for the main app |
| `npm run test:e2e` | Executes Playwright end-to-end tests |
| `npm run prisma:studio` | Opens the Prisma database GUI |

Sources: [AGENTS.md:5-13](AGENTS.md#L5-L13), [ARCHITECTURE.md:213-219](ARCHITECTURE.md#L213-L219)

### Code Conventions

The project prioritizes functional programming and explicit type definitions.

*  **TypeScript:** Always prefer `type` over `interface`.
*  **Components:** Use functional components with arrow function syntax (`const Component = () => {}`).
*  **Error Handling:** Use the custom `AppError` class for all application errors.
*  **Formatting:** The project uses Biome for linting and formatting.

Sources: [AGENTS.md:18-24](AGENTS.md#L18-L24), [CODE_STYLE.md:16-25](CODE_STYLE.md#L16-L25)

### AI-Assisted Development

Documenso integrates with [OpenCode](https://opencode.ai) for automated workflows. Developers can use commands like `/implement` to execute specs from `.agents/plans/` or `/commit` to generate conventional commits.

Sources: [CONTRIBUTING.md:73-89](CONTRIBUTING.md#L73-L89)

---

## Contribution Guidelines

Documenso is currently pausing external pull requests from non-trusted contributors to ensure security. The preferred method of contribution for the general community is opening detailed issues or participating in GitHub Discussions.

Sources: [CONTRIBUTING.md:3-10](CONTRIBUTING.md#L3-L10), [README.md:48-51](README.md#L48-L51)

*  **Language:** All issues, PRs, and comments must be in English.
*  **Issues:** Treat issues as technical specifications, including problem descriptions, expected behavior, and edge cases.
*  **Branching:** The development branch is `main`. Feature branches should follow the format `feat/doc-{issue_id}-{slug}`.

Sources: [CONTRIBUTING.md:16-19](CONTRIBUTING.md#L16-L19), [CONTRIBUTING.md:45-56](CONTRIBUTING.md#L45-L56)

### Summary

Getting started with Documenso involves configuring a local environment with Docker-backed services, adhering to a functional TypeScript coding style, and utilizing the monorepo architecture. Developers should focus on high-value E2E tests and follow the action-oriented API V2 patterns for new features.

Sources: [AGENTS.md:58-60](AGENTS.md#L58-L60), [ARCHITECTURE.md:89-95](ARCHITECTURE.md#L89-L95)
