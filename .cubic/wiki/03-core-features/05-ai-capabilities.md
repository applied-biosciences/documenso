---
title: "AI Capabilities"
wiki_page_id: "ai-capabilities"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts)
</details>

# AI Capabilities

AI capabilities in Documenso facilitate the automation of document preparation by detecting form fields and assisting in the development process. These features reduce manual effort for users during the envelope creation phase and provide developers with automated tools for implementation and documentation.

Sources: [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:107-111](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L107-L111), [CONTRIBUTING.md:65-75](CONTRIBUTING.md#L65-L75)

## Automated Field Detection

The AI Field Detection system scans uploaded documents to identify potential form fields such as signatures, initials, names, and checkboxes. Users initiate this process via a specialized dialog that provides context to the AI for better field-to-recipient mapping.

### Detection Workflow

The workflow involves a multi-state process:
1.  **Prompt:** The user provides optional context (e.g., "David is the Employee").
2.  **Processing:** The system reads the document, analyzes page layout, and maps detected fields.
3.  **Review:** The user reviews a summary of detected field counts by type.
4.  **Completion:** Detected fields are added to the document envelope.

```mermaid
flowchart TD
    Start[User Opens Dialog] --> Prompt[Provide Context]
    Prompt --> Detect[Initiate AI Detection]
    Detect --> Processing[AI Analyzes Layout]
    Processing --> Review[Summary of Fields]
    Review --> Success[Add Fields to Envelope]
    Review --> Empty[No Fields Found]
    Processing --> Error[Error/Rate Limit]
    Error --> Retry[Try Again]
```

The diagram above shows the user-facing states of the AI field detection process.
Sources: [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:32-35](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L32-L35), [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:142-205](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L142-L205)

### Detected Field Types

The AI identifies various field categories to populate the document metadata.

| Field Type | Label | Description |
| :--- | :--- | :--- |
| `SIGNATURE` | Signature | Designated area for legal signing |
| `INITIALS` | Initials | Area for recipient initials |
| `NAME` | Name | Full name input field |
| `EMAIL` | Email | Email address input field |
| `CHECKBOX` | Checkbox | Binary selection field |
| `TEXT` | Text | General purpose text input |

Sources: [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:43-53](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L43-L53)

## AI-Assisted Development

Documenso integrates AI tools into the development workflow using OpenCode to maintain code consistency and automate routine tasks.

### OpenCode Integration
Developers use the `opencode` tool to interact with various AI providers (Anthropic, OpenAI, Google) or optimized coding models like Zen. The tool utilizes specific commands to implement features or generate documentation autonomously.

| Command | Action | Description |
| :--- | :--- | :--- |
| `/implement` | Autonomous Coding | Implements a specification from `.agents/plans/` |
| `/document` | Documentation | Generates MDX documentation for a module |
| `/interview` | Design Deep-dive | Refines requirements and specs through interaction |
| `/commit` | Git Automation | Creates conventional commits for staged changes |

Sources: [CONTRIBUTING.md:65-92](CONTRIBUTING.md#L65-L92)

### Agent Artifacts
AI-generated content is stored in the `.agents/` directory to prevent conflicts and provide technical justifications for changes:
*  **Plans:** Feature specifications and implementation strategies.
*  **Scratches:** Temporary explorations and developer notes.
*  **Justifications:** Rationales for architectural or technical decisions.

Sources: [CONTRIBUTING.md:95-103](CONTRIBUTING.md#L95-L103)

## Data Security and Rate Limiting

The project implements specific safeguards for AI interactions to protect user data and maintain system stability.

### Data Retention and Privacy
During field detection, documents are processed using AI services that do not retain user data. This is communicated to the user via a secure processing alert in the UI.
Sources: [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:147-152](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L147-L152)

### Rate Limiting
To prevent abuse, the AI endpoints include rate limiting. When a limit is reached, the UI transitions to a `RATE_LIMITED` state, advising the user to wait before attempting further detections.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant API as AI API
    UI->>API: POST /api/ai/detect-fields
    alt Success
        API-->>UI: 200 OK (Fields Data)
    else Rate Limited
        API--xUI: 429 Too Many Requests
        Note over UI: Show "Too many requests" dialog
    end
```

The sequence above illustrates the error handling flow when AI API rate limits are exceeded.
Sources: [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:82-85](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L82-L85), [apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx:243-264](apps/remix/app/components/dialogs/ai-field-detection-dialog.tsx#L243-L264)

AI Capabilities in Documenso bridge the gap between complex document structures and automated workflows, providing both end-users and developers with intelligent tools to accelerate document signing and software development.
