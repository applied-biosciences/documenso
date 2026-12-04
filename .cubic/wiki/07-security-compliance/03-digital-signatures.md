---
title: "Digital Signatures (TSP/CSC)"
wiki_page_id: "digital-signatures"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/ee/server-only/signing/csc/execute-tsp-sign.ts](packages/ee/server-only/signing/csc/execute-tsp-sign.ts)
- [packages/signing/helpers/tsa.ts](packages/signing/helpers/tsa.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts](packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts)
- [packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts](packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts)
</details>

# Digital Signatures (TSP/CSC)

Digital Signatures within Documenso provide Advanced Electronic Signatures (AES) and Qualified Electronic Signatures (QES) by integrating with Trust Service Providers (TSP) and the Cloud Signature Consortium (CSC) standard. This system ensures document integrity and non-repudiation by applying cryptographic seals and timestamps to PDF documents during the distribution and signing phases.

The architecture utilizes a strategy pattern to handle different signing transports, such as local P12 certificates or hardware-backed keys via Google Cloud KMS. When an envelope is sent, the system materializes TSP signature anchors directly onto the rendered PDF bytes, ensuring that all subsequent signatures are linked to a trusted authority.

Sources: [ARCHITECTURE.md:129-140](ARCHITECTURE.md#L129-L140), [packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts:24-29](packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts#L24-L29)

## Core Architecture and Components

The digital signature system is organized into swappable providers and helper utilities that manage the lifecycle of a cryptographic signature.

### Signing Providers
The system supports multiple signing transports configured via the `NEXT_PRIVATE_SIGNING_TRANSPORT` environment variable.

| Provider | Description | Env Value |
| :--- | :--- | :--- |
| **Local** | Uses a local P12 certificate file for signing. | `local` |
| **Google Cloud HSM** | Utilizes Google Cloud KMS for hardware-backed security. | `gcloud-hsm` |

Sources: [ARCHITECTURE.md:129-140](ARCHITECTURE.md#L129-L140)

### Key Functions and Logic
The implementation relies on specialized functions to prepare and execute the signing process:

*  **`executeTspSign`**: Coordinates the signing process with a Trust Service Provider.
*  **`buildTspAnchorName`**: Generates a unique identifier for the signature anchor based on the recipient ID and envelope item ID.
*  **`buildTspStampName`**: Creates a unique name for the visual page stamp associated with the TSP signature.
*  **`timestampData`**: Communicates with a Time Stamping Authority (TSA) to obtain a cryptographic timestamp for a data hash.

Sources: [packages/ee/server-only/signing/csc/execute-tsp-sign.ts](packages/ee/server-only/signing/csc/execute-tsp-sign.ts), [packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts:1-10](packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts#L1-L10), [packages/signing/helpers/tsa.ts:8](packages/signing/helpers/tsa.ts#L8)

## Document Preparation and Anchor Materialization

When an AES or QES envelope is distributed, the system performs a "flattening" render of the PDF. Because this process modifies the PDF bytes, the system must add TSP signature anchors to the finalized rendered bytes before any recipient signs the document.

### Materialization Flow

```mermaid
flowchart TD
    A[Distribute Envelope] --> B{Check Signature Level}
    B -- AES/QES --> C[Render PDF Contents]
    C --> D[Materialize TSP Anchors]
    D --> E[Apply Page Stamps]
    E --> F[Update Envelope Status to PENDING]
    F --> G[Store Flattened PDF]
    B -- Standard --> G
```

The diagram shows the conditional flow where AES/QES envelopes undergo additional cryptographic preparation during distribution.

Sources: [packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts:24-29](packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts#L24-L29), [packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts:98-105](packages/app-tests/e2e/envelopes/envelope-contents-tsp-anchors-on-send.spec.ts#L98-L105)

## Signature Execution and TSA Integration

The signature process involves hashing document data and sending it to an external Time Stamping Authority (TSA). This ensures that the time of signing is verified by a trusted third party, rather than relying on the local system clock.

### TSA Sequence Diagram

```mermaid
sequenceDiagram
    participant App as "Documenso Server"
    participant TSA as "Time Stamping Authority"
    App->>App: Hash Document Data (SHA-256)
    App->>TSA: Request Timestamp (ASN.1 Encoded)
    Note right of TSA: Verify Request & Sign
    TSA-->>App: Timestamp Token
    App->>App: Embed Token into PDF Signature
```

This diagram illustrates the interaction between the Documenso server and a TSA to secure a cryptographic timestamp.

Sources: [packages/signing/helpers/tsa.ts:8-50](packages/signing/helpers/tsa.ts#L8-L50)

### TSA Request Configuration
The `timestampData` function accepts several parameters to define the interaction with the TSA:

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `tsaUrl` | `string` | The URL endpoint of the Time Stamping Authority. |
| `data` | `Buffer` | The raw data or hash to be timestamped. |
| `username` | `string` (Optional) | Credentials for TSA authentication. |
| `password` | `string` (Optional) | Credentials for TSA authentication. |

Sources: [packages/signing/helpers/tsa.ts:8-15](packages/signing/helpers/tsa.ts#L8-L15)

## Document Sealing and Integrity

The "seal-document" job is the final step in the signing flow. Once a recipient completes their action, the signing provider applies the final cryptographic seal to the document. This process links the visual signature fields to the digital anchors created during the distribution phase.

### Signing Flow Summary

```mermaid
sequenceDiagram
    participant Recipient as "Recipient UI"
    participant Job as "Seal-Document Job"
    participant Provider as "Signing Provider"
    participant Storage as "Storage Provider"
    
    Recipient->>Job: Complete Signing
    Job->>Provider: Request Cryptographic Seal
    Provider->>Provider: Apply Certificate/HSM Key
    Provider-->>Job: Signed PDF Bytes
    Job->>Storage: Store Final Signed PDF
```

The diagram represents the asynchronous sealing process that occurs after a user interacts with the signing interface.

Sources: [ARCHITECTURE.md:175-188](ARCHITECTURE.md#L175-L188), [packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts:36-65](packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts#L36-L65)

## Summary

Digital Signatures (TSP/CSC) in Documenso provide high-assurance signing capabilities by integrating external trust services with internal PDF manipulation. By materializing anchors during distribution and utilizing TSA-backed timestamps, the system ensures that documents remain tamper-evident and legally robust across different signature levels (AES/QES).
