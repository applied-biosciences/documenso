---
title: "Embedded Signing & Authoring"
wiki_page_id: "embedding"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx](apps/remix/app/routes/embed%2B/v1%2B/authoring%2B/document.create.tsx)
- [apps/remix/app/routes/embed+/v1+/authoring+/template.create.tsx](apps/remix/app/routes/embed%2B/v1%2B/authoring%2B/template.create.tsx)
- [apps/remix/app/routes/embed+/v1+/authoring+/template.edit.$id.tsx](apps/remix/app/routes/embed%2B/v1%2B/authoring%2B/template.edit.%24id.tsx)
- [apps/remix/app/routes/embed+/v1+/authoring_.completed.create.tsx](apps/remix/app/routes/embed%2B/v1%2B/authoring_.completed.create.tsx)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts)
</details>

# Embedded Signing & Authoring

Embedded Signing and Authoring allows developers to integrate Documenso document workflows directly into third-party applications. This feature enables users to create documents, design templates, and sign envelopes within an `<iframe>` or embedded view without leaving the host application. The system uses secure presign tokens and URL fragments to pass configuration parameters and communicate state changes back to the parent window.

Sources: [apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx:75-84](apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx#L75-L84), [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts:133-145](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts#L133-L145)

## Architecture and Data Flow

The embedded system operates through a specialized set of routes under the `/embed` path. Authentication relies on an API token exchanged for a short-lived presign token. Configuration data is passed via a Base64 encoded JSON string in the URL hash, which the application parses on initialization.

### Authentication and initialization
1. The host application requests a presign token using a standard API token.
2. The host navigates the embedded frame to a Documenso route (e.g., `/embed/v2/authoring/envelope/create?token=...#HASH`).
3. The embedded application parses the hash to extract UI features, external IDs, and white-label settings.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts:114-140](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts#L114-L140), [apps/remix/app/routes/embed+/v1+/authoring+/template.create.tsx:106-126](apps/remix/app/routes/embed+/v1+/authoring+/template.create.tsx#L106-L126)

### Communication Flow
The embedded application communicates with the host window using the `postMessage` API. This allows the host to react to events such as document creation or completion.

```mermaid
sequenceDiagram
    participant Host as "Host Application"
    participant Embed as "Documenso Embed"
    participant API as "Documenso API"

    Host->>API: POST /create-presign-token
    API-->>Host: presignToken
    Host->>Embed: Load URL with Token & Hash
    Embed->>Embed: Parse ZBaseEmbedAuthoringSchema from Hash
    Note over Embed: User interacts with Editor
    Embed->>API: Create Document/Template
    API-->>Embed: Success (ID, externalId)
    Embed->>Host: window.parent.postMessage({type: 'document-created', ...})
```

Sources: [apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx:93-102](apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx#L93-L102), [apps/remix/app/routes/embed+/v1+/authoring_.completed.create.tsx:18-28](apps/remix/app/routes/embed+/v1+/authoring_.completed.create.tsx#L18-L28)

## Embedded Authoring

Authoring enables users to configure document metadata, recipients, and fields within the embedded context.

### Configuration Schema
The embedded authoring views use `ZBaseEmbedAuthoringSchema` to define permitted features and external identifiers.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `token` | Query String | The presign token used for authentication. |
| `features` | Object | Toggles for specific UI elements or capabilities. |
| `externalId` | String | A custom identifier from the host system mapped to the envelope. |
| `onlyEditFields` | Boolean | If true, skips metadata steps and opens the field editor directly. |

Sources: [apps/remix/app/routes/embed+/v1+/authoring+/template.edit.$id.tsx:210-218](apps/remix/app/routes/embed+/v1+/authoring+/template.edit.$id.tsx#L210-L218), [apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx:109-122](apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx#L109-L122)

### Template and Document Creation
The embedded authoring process typically follows a multi-step stepper:
1. **Configure View**: Uploading the PDF and defining signers/roles.
2. **Fields View**: Placing signature, text, or other fields on the PDF canvas.
3. **Completion**: A redirect to a completion page that triggers the final `postMessage`.

Sources: [apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx:130-143](apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx#L130-L143), [apps/remix/app/routes/embed+/v1+/authoring+/template.create.tsx:32-41](apps/remix/app/routes/embed+/v1+/authoring+/template.create.tsx#L32-L41)

## White-Labeling and Customization

The embedded editor supports visual customization via CSS variables and raw CSS injection if the `embedAuthoringWhiteLabel` flag is enabled for the organization.

### CSS Injection Logic
If permitted, the system converts hex values to HSL format and injects them into the document root.

```mermaid
flowchart TD
    Start[Load Embed Page] --> CheckFlag{White Label Enabled?}
    CheckFlag -- No --> DefaultTheme[Apply Default Theme]
    CheckFlag -- Yes --> ParseCSS[Parse cssVars & css from Hash]
    ParseCSS --> InjectVars[Inject --primary, --background HSL]
    InjectVars --> InjectRaw[Inject Raw Style Tags]
    InjectRaw --> RenderEditor[Render Customized Editor]
```

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts:40-66](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts#L40-L66), [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts:316-339](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts#L316-L339)

### Custom CSS Variables
| Variable | Input Format | Native CSS Target |
| :--- | :--- | :--- |
| `background` | Hex (e.g. #ff0000) | `--background` (HSL values) |
| `primary` | Hex (e.g. #00ff00) | `--primary` (HSL values) |
| `radius` | String (e.g. 1rem) | `--radius` |

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts:18-35](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts#L18-L35)

## Content Management in Embedded Mode

Unlike the native editor, which often autosaves, the embedded editor typically persists all changes (fields, contents, and images) only when the final creation or update mutation is triggered.

*  **Image Handling**: Images placed in the embedded editor are held in browser memory and drawn on the canvas until the document is persisted.
*  **Data Content Sharing**: If an image is duplicated within the editor, both instances share the same `dataContentId` upon saving.
*  **External ID Mapping**: The `externalId` provided in the URL fragment is used to link Documenso envelopes back to host records.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:466-475](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L466-L475), [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:503-512](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L503-L512), [apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx:75-80](apps/remix/app/routes/embed+/v1+/authoring+/document.create.tsx#L75-L80)

## Implementation Summary

Embedded Signing & Authoring provides a secure way to host the Documenso experience within external platforms. By leveraging presign tokens for authentication and `postMessage` for event notification, the system maintains security while ensuring a seamless user experience. Developers can further refine the integration through granular feature flags and CSS customization.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts:114-130](packages/app-tests/e2e/envelope-editor-v2/envelope-editor-embedded.spec.ts#L114-L130), [apps/remix/app/routes/embed+/v1+/authoring_.completed.create.tsx:18-30](apps/remix/app/routes/embed+/v1+/authoring_.completed.create.tsx#L18-L30)
