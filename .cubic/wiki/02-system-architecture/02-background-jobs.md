---
title: "Background Jobs System"
wiki_page_id: "background-jobs"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/lib/jobs/client/bullmq.ts](packages/lib/jobs/client/bullmq.ts)
- [packages/lib/jobs/client/inngest.ts](packages/lib/jobs/client/inngest.ts)
- [packages/lib/jobs/client/local.ts](packages/lib/jobs/client/local.ts)
- [packages/lib/jobs/client/_internal/job.ts](packages/lib/jobs/client/_internal/job.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [apps/remix/app/components/tables/admin-document-jobs-table.tsx](apps/remix/app/components/tables/admin-document-jobs-table.tsx)
</details>

# Background Jobs System

The Background Jobs System manages asynchronous operations within Documenso, such as email delivery, document sealing, and webhook execution. It offloads long-running tasks from the main request-response cycle to ensure high application performance and reliability.

The system uses a strategy pattern to support multiple job providers, allowing developers to switch between local database-backed queues, Redis-backed queues via BullMQ, or managed cloud services like Inngest. Sources: [ARCHITECTURE.md:126-135](ARCHITECTURE.md#L126-L135), [ARCHITECTURE.md:200-210](ARCHITECTURE.md#L200-L210)

## Architecture Overview

The system consists of job definitions, a job client that triggers tasks, and various provider implementations that execute those tasks.

```mermaid
flowchart TD
    App[Application Logic] -->|triggerJob| Client[Job Client]
    Client --> Strategy{Provider Strategy}
    Strategy -->|Local| DB_Queue[(Database Queue)]
    Strategy -->|BullMQ| Redis_Queue[(Redis Queue)]
    Strategy -->|Inngest| Inngest_Cloud[Inngest Cloud]
    
    DB_Queue --> Handler[Job Handler]
    Redis_Queue --> Handler
    Inngest_Cloud --> Handler
    
    Handler --> Task1[Send Email]
    Handler --> Task2[Seal Document]
    Handler --> Task3[Execute Webhook]
```

The diagram shows the flow from application logic through the provider strategy to specific background tasks. Sources: [ARCHITECTURE.md:128-144](ARCHITECTURE.md#L128-L144), [packages/lib/jobs/client/bullmq.ts:40-75](packages/lib/jobs/client/bullmq.ts#L40-L75)

### Job Providers

The core of the system is the `BaseJobProvider` which defines the contract for defining and triggering jobs. The specific provider is selected using the `NEXT_PRIVATE_JOBS_PROVIDER` environment variable.

| Provider | Purpose | Technology |
| :--- | :--- | :--- |
| **Local** | Default development/simple production | Prisma/PostgreSQL |
| **BullMQ** | High-performance Redis queue | Redis/BullMQ |
| **Inngest** | Managed event-driven workflows | Inngest Cloud |

Sources: [ARCHITECTURE.md:200-210](ARCHITECTURE.md#L200-L210), [packages/lib/jobs/client/bullmq.ts:31-40](packages/lib/jobs/client/bullmq.ts#L31-L40)

## Job Definitions and Structure

Every job in the system requires a definition that includes a unique ID, a versioning string, and a handler function.

### Core Components
*  **JobDefinition**: Contains the job metadata, execution logic (`handler`), and triggers.
*  **SimpleTriggerJobOptions**: Defines the name and payload required to initiate a job.
*  **JobRunIO**: Provides a set of utilities for handlers, including a logger and a `runTask` method for idempotent execution steps.

Sources: [packages/lib/jobs/client/_internal/job.ts:4-40](packages/lib/jobs/client/_internal/job.ts#L4-L40), [packages/lib/jobs/client/bullmq.ts:89-105](packages/lib/jobs/client/bullmq.ts#L89-L105)

### Idempotency with runTask
The `runTask` utility allows a job handler to wrap specific actions. The system records the successful completion of these sub-tasks in the `BackgroundJobTask` table. If a job retries, it skips tasks that are already marked as `COMPLETED`. Sources: [packages/lib/jobs/client/bullmq.ts:250-290](packages/lib/jobs/client/bullmq.ts#L250-L290)

## BullMQ Implementation

The BullMQ provider uses Redis for message brokering and provides a built-in monitoring board.

```mermaid
sequenceDiagram
    participant App as Application
    participant Queue as BullMQ Queue (Redis)
    participant Worker as BullMQ Worker
    participant DB as Prisma Database

    App->>DB: Create BackgroundJob (PENDING)
    App->>Queue: Add Job to Redis
    Queue->>Worker: Dispatch Job
    Worker->>DB: Update BackgroundJob (PROCESSING)
    Worker->>Worker: Execute Handler
    Worker->>DB: Update BackgroundJob (COMPLETED/FAILED)
```

This sequence illustrates the BullMQ provider's synchronization between Redis and the PostgreSQL tracking table. Sources: [packages/lib/jobs/client/bullmq.ts:133-157](packages/lib/jobs/client/bullmq.ts#L133-L157), [packages/lib/jobs/client/bullmq.ts:210-247](packages/lib/jobs/client/bullmq.ts#L210-L247)

### Configuration
The BullMQ provider requires several environment variables:
*  `NEXT_PRIVATE_REDIS_URL`: Connection string for Redis.
*  `NEXT_PRIVATE_REDIS_PREFIX`: Namespace for keys (default: "documenso").
*  `NEXT_PRIVATE_BULLMQ_CONCURRENCY`: Number of jobs processed simultaneously (default: 10).

Sources: [packages/lib/jobs/client/bullmq.ts:47-65](packages/lib/jobs/client/bullmq.ts#L47-L65)

## Job Monitoring and Management

Documenso provides visibility into background jobs through administrative interfaces.

### Admin Jobs Table
The application includes a specialized table (`AdminDocumentJobsTable`) to view background jobs associated with specific envelopes. It tracks:
*  **Status**: Current state (e.g., PENDING, PROCESSING, COMPLETED, FAILED).
*  **Attempts**: Number of times the job has been retried.
*  **Timestamps**: Submission, last retry, and completion times.

Sources: [apps/remix/app/components/tables/admin-document-jobs-table.tsx:45-75](apps/remix/app/components/tables/admin-document-jobs-table.tsx#L45-L75)

### Monitoring Board
When using the BullMQ provider, an administrative UI (Bull Board) is available at `/api/jobs/board`. In production environments, this endpoint is protected by an admin authentication check. Sources: [packages/lib/jobs/client/bullmq.ts:165-190](packages/lib/jobs/client/bullmq.ts#L165-L190)

## Execution Reliability

The system implements retry logic and status tracking to handle failures gracefully.

*  **Retries**: Jobs default to 3 max retries with exponential backoff. Sources: [packages/lib/jobs/client/bullmq.ts:26-28](packages/lib/jobs/client/bullmq.ts#L26-L28).
*  **Validation**: Job payloads are validated using Zod schemas defined in the `JobDefinition` before execution. Sources: [packages/lib/jobs/client/bullmq.ts:200-210](packages/lib/jobs/client/bullmq.ts#L200-L210).
*  **Persistence**: Regardless of the provider, jobs are typically shadowed in a PostgreSQL table (`BackgroundJob`) to provide a permanent audit trail. Sources: [packages/lib/jobs/client/bullmq.ts:135-145](packages/lib/jobs/client/bullmq.ts#L135-L145).

The Background Jobs System provides a flexible, modular foundation for Documenso's asynchronous needs, ensuring that critical workflows like document sealing and email invitations are handled reliably across different infrastructure targets.
