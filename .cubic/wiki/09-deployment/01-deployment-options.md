---
title: "Deployment Options"
wiki_page_id: "deployment-options"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [WRITING_STYLE.md](WRITING_STYLE.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
</details>

# Deployment Options

Documenso provides multiple deployment strategies to accommodate different infrastructure requirements, ranging from local development environments to production-grade self-hosting and managed cloud services. The platform supports containerized environments via Docker, cloud platforms like Railway and Render, and manual setups on Node.js-compatible infrastructure.

These options enable organizations to maintain control over their data by self-hosting or leverage managed infrastructure for rapid deployment. The deployment choice influences the selection of swappable providers for storage, signing, and background jobs.

## Local Development Deployment

Local deployment focuses on providing a rapid feedback loop for developers. It requires Node.js (v24+), a PostgreSQL database, and optionally Docker for auxiliary services.

### Developer Quickstart
The `npm run dx` command automates the setup of core infrastructure services using Docker. This environment includes a PostgreSQL database and an Inbucket mail server for local email testing.

```mermaid
flowchart TD
    subgraph Local_Machine[Local Development Environment]
        A[npm run dx] --> B[Docker Engine]
        B --> C[PostgreSQL :54320]
        B --> D[Inbucket SMTP :2500]
        B --> E[Inbucket Web :9000]
        F[npm run dev] --> G[Remix App :3000]
        G --> C
        G --> D
    end
    H[Browser] --> G
    H --> E
```

*The diagram shows the relationship between the local development scripts, Docker-hosted services, and the application access points.*

Sources: [README.md:144-180](README.md#L144-L180)

### Local Environment Requirements
| Component | Requirement | Port (Default) |
| :--- | :--- | :--- |
| Node.js | Version 24 or above | N/A |
| PostgreSQL | Version 15 | 54320 |
| Application | Remix / Hono | 3000 |
| Mail Server | Inbucket (SMTP/Web) | 2500 / 9000 |

Sources: [README.md:144-150](README.md#L144-L150), [ARCHITECTURE.md:230-235](ARCHITECTURE.md#L230-L235)

## Containerized Deployment (Docker)

Documenso provides official Docker images hosted on DockerHub and GitHub Container Registry (ghcr.io). This is the recommended method for self-hosting in production environments.

### Docker Compose
Production deployment typically utilizes `docker-compose` to orchestrate the application server and its required database. Configuration is managed through environment variables defined in a `.env` file.

```mermaid
flowchart TD
    subgraph Docker_Network[Docker Compose Network]
        App[Documenso App Container]
        DB[(PostgreSQL Container)]
        App -- SQL --> DB
    end
    Proxy[Reverse Proxy/Nginx] -- HTTPS --> App
    Storage[S3 / DB Storage] <-.-> App
```

*Architecture of a standard Docker Compose deployment involving the application, database, and external storage.*

Sources: [README.md:188-193](README.md#L188-L193), [ARCHITECTURE.md:215-225](ARCHITECTURE.md#L215-L225)

## Cloud Platform Deploys

The repository includes configuration for one-click deployments to several cloud platform providers.

*  **Railway**: Utilizes `railway.toml` for configuration.
*  **Render**: Managed via `render.yaml`.
*  **Koyeb**: Deploys via the provided Dockerfile.
*  **Elestio**: Provides pre-configured open-source templates.

Sources: [README.md:200-225](README.md#L200-L225)

## Swappable Provider Configuration

The deployment architecture uses a strategy pattern, allowing administrators to swap core infrastructure providers by changing environment variables. This is critical for matching the deployment to specific infrastructure constraints (e.g., using S3 for storage in AWS vs. Database storage for a minimal VPS setup).

### Provider Options
| Provider Category | Variable | Options |
| :--- | :--- | :--- |
| **Storage** | `NEXT_PUBLIC_UPLOAD_TRANSPORT` | `database`, `s3` |
| **PDF Signing** | `NEXT_PRIVATE_SIGNING_TRANSPORT` | `local`, `gcloud-hsm` |
| **Email** | `NEXT_PRIVATE_SMTP_TRANSPORT` | `smtp-auth`, `smtp-api`, `resend`, `mailchannels` |
| **Background Jobs** | `NEXT_PRIVATE_JOBS_PROVIDER` | `local`, `inngest` |

Sources: [ARCHITECTURE.md:145-185](ARCHITECTURE.md#L145-L185), [ARCHITECTURE.md:238-245](ARCHITECTURE.md#L238-L245)

### Storage Provider Logic
When deploying with `s3`, the application interacts with S3-compatible buckets. When set to `database`, files are stored as Base64 strings directly within the PostgreSQL instance.

```mermaid
flowchart TD
    A[File Upload Request] --> B{Transport Type?}
    B -- s3 --> C[Upload to S3 Bucket]
    B -- database --> D[Convert to Base64]
    D --> E[Insert into DB Blob]
```

*Flow of file data based on the configured storage provider.*

Sources: [ARCHITECTURE.md:148-155](ARCHITECTURE.md#L148-L155)

## Monorepo Build and Execution

Documenso is structured as a monorepo using npm workspaces and Turborepo. Deployment requires building the core packages before starting the application server.

1.  **Installation**: `npm install` installs dependencies across all workspaces.
2.  **Building**: `npm run build` compiles all packages.
3.  **Migration**: `npx prisma migrate deploy` applies database schema changes.
4.  **Starting**: `npm run start` (or specific workspace starts) initiates the Hono server.

Sources: [CONTRIBUTING.md:65-70](CONTRIBUTING.md#L65-L70), [ARCHITECTURE.md:21-30](ARCHITECTURE.md#L21-L30), [AGENTS.md:5-15](AGENTS.md#L5-L15)

## Summary

Documenso deployment is highly flexible, supporting local development via `npm run dx`, production self-hosting via Docker, and managed cloud deployments via platforms like Railway and Render. The system architecture relies on a strategy pattern for swappable providers, ensuring that storage, signing, and job processing can be tailored to the specific deployment environment through environment variables. Successful deployment requires a Node.js v24+ environment and a PostgreSQL 15 database.
