---
title: "UI Components"
wiki_page_id: "ui-components"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/ui/package.json](packages/ui/package.json)
- [apps/remix/app/components/general/envelope-editor/envelope-editor.tsx](apps/remix/app/components/general/envelope-editor/envelope-editor.tsx)
- [apps/remix/app/components/tables/templates-table.tsx](apps/remix/app/components/tables/templates-table.tsx)
- [apps/remix/app/components/general/app-nav-desktop.tsx](apps/remix/app/components/general/app-nav-desktop.tsx)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [CODE_STYLE.md](CODE_STYLE.md)
- [AGENTS.md](AGENTS.md)

</details>

# UI Components

UI Components provide the visual interface and interactive elements for the Documenso platform. These components are primarily housed in the `@documenso/ui` package and are utilized throughout the React Router-based application in `apps/remix`. The system follows a modular architecture using Tailwind CSS, Shadcn UI, and Radix UI primitives to ensure consistent styling and accessible interactions.

Sources: [ARCHITECTURE.md:46](ARCHITECTURE.md#L46), [ARCHITECTURE.md:65](ARCHITECTURE.md#L65), [packages/ui/package.json](packages/ui/package.json)

## Architecture and Styling

The UI layer is built on a modern stack centered around React 18. It uses a utility-first styling approach with Tailwind CSS and leverages Radix UI for accessible primitive components.

### Core Technologies
*  **Framework**: React 18 / React Router v7 (Remix).
*  **Styling**: Tailwind CSS with `tailwind-merge` and `clsx` for dynamic class manipulation.
*  **Primitives**: Radix UI for accessible UI patterns (Tabs, Dialogs, Tooltips).
*  **Icons**: Lucide React for consistent iconography.
*  **Animations**: Framer Motion for transitions and state-based animations.

Sources: [ARCHITECTURE.md:65-73](ARCHITECTURE.md#L65-L73), [packages/ui/package.json:34-60](packages/ui/package.json#L34-L60)

### Component Design Patterns
Documenso enforces specific code styles for UI development:
1.  **Functional Components**: All components use `const Component = () => {}` syntax.
2.  **Naming**: Boolean props use auxiliary verbs like `isLoading` or `hasError`.
3.  **Ref Management**: DOM element references are prefixed with `$`, such as `$inputRef`.
4.  **Icons**: Lucide icons use longhand names (e.g., `HomeIcon` instead of `Home`).

Sources: [AGENTS.md:20-29](AGENTS.md#L20-L29), [CODE_STYLE.md:214-220](CODE_STYLE.md#L214-L220)

```mermaid
graph TD
    subgraph UI_Package ["@documenso/ui"]
        Primitives[Radix/Shadcn Primitives]
        CustomComp[Custom Components]
        Hooks[UI Hooks]
    end
    
    subgraph App_Remix ["apps/remix"]
        Routes[Page Routes]
        GeneralComp[General UI Components]
        Dialogs[Functional Dialogs]
    end

    Routes --> GeneralComp
    GeneralComp --> CustomComp
    CustomComp --> Primitives
    Dialogs --> Primitives
    Routes --> Hooks
```

The diagram shows the hierarchical relationship between primitive libraries, the shared UI package, and the application-specific components.
Sources: [ARCHITECTURE.md:3-30](ARCHITECTURE.md#L3-L30), [packages/ui/package.json:7-13](packages/ui/package.json#L7-L13)

## Key Feature Components

### Envelope Editor
The `EnvelopeEditor` is a complex, stateful component that manages the document signing workflow. It uses a step-based navigation system to guide users through uploading, field placement, and previewing.

| Step ID | Title | Description |
| :--- | :--- | :--- |
| `upload` | Document & Recipients | Handles file uploads and recipient list management. |
| `addFields` | Add Fields | Provides the canvas for placing form fields. |
| `preview` | Preview | Displays the final document state before sending. |

Sources: [apps/remix/app/components/general/envelope-editor/envelope-editor.tsx:43-62](apps/remix/app/components/general/envelope-editor/envelope-editor.tsx#L43-L62)

The editor includes a responsive sidebar that can be minimized. It tracks progress through an SVG-based circular progress indicator or a horizontal progress bar depending on the sidebar state.

Sources: [apps/remix/app/components/general/envelope-editor/envelope-editor.tsx:142-185](apps/remix/app/components/general/envelope-editor/envelope-editor.tsx#L142-L185)

### Data Tables
Documenso uses a standardized `DataTable` component built on `@tanstack/react-table`. The `TemplatesTable` serves as a primary example, implementing features like:
*  **Status Badges**: Displaying template types (Public, Team Only, Organisation).
*  **Conditional Rendering**: Hiding edit actions for Organisation templates owned by other teams.
*  **Loading States**: Using `Skeleton` components for consistent layout during data fetching.
*  **Limit Notifications**: Alerting users when document limits are exceeded.

Sources: [apps/remix/app/components/tables/templates-table.tsx:82-166](apps/remix/app/components/tables/templates-table.tsx#L82-L166), [apps/remix/app/components/tables/templates-table.tsx:216-240](apps/remix/app/components/tables/templates-table.tsx#L216-L240)

## Component Organization

The UI package is structured to separate low-level primitives from reusable complex components.

| Directory | Purpose |
| :--- | :--- |
| `primitives/` | Low-level building blocks (Button, Input, Badge, DataTable). |
| `components/` | Higher-level reusable UI patterns. |
| `hooks/` | UI-specific logic (e.g., `use-is-mounted`). |
| `lib/` | Utility functions for styling and component logic. |

Sources: [packages/ui/package.json:7-11](packages/ui/package.json#L7-L11)

### Interaction Flow: Envelope Editor Steps
The `EnvelopeEditor` synchronizes its internal state with URL search parameters to allow for deep linking and browser history navigation.

```mermaid
sequenceDiagram
    participant User
    participant Editor as "EnvelopeEditor"
    participant Provider as "EnvelopeEditorProvider"
    participant URL as "URL SearchParams"

    User->>Editor: Click "Add Fields" Step
    Editor->>Provider: navigateToStep("addFields")
    Provider->>URL: Set ?step=addFields
    URL-->>Editor: useEffect detects change
    Editor->>Provider: flushAutosave()
    Provider-->>Editor: Save complete
    Editor->>Editor: setPageToRender("addFields")
```

This diagram represents how the editor manages transitions between workflow steps while ensuring data persistence.
Sources: [apps/remix/app/components/general/envelope-editor/envelope-editor.tsx:106-135](apps/remix/app/components/general/envelope-editor/envelope-editor.tsx#L106-L135)

## Navigation Components

### Desktop Navigation
The `AppNavDesktop` component manages the primary navigation links for the application. It dynamically adjusts links based on whether the user is viewing a personal account or a team context.

*  **Command Menu**: Includes a search button that triggers a command menu, showing platform-specific shortcuts (e.g., `⌘+K` on macOS, `Ctrl+K` on Windows).
*  **Context Awareness**: Filters links (Documents, Templates) based on the active `teamUrl`.

Sources: [apps/remix/app/components/general/app-nav-desktop.tsx:25-60](apps/remix/app/components/general/app-nav-desktop.tsx#L25-L60)

## Technical Implementation Details

### Styling Utilities
Components use a `cn` utility (combining `clsx` and `tailwind-merge`) to handle complex class merging, preventing style conflicts in the utility-first CSS environment.

```typescript
// Example from AppNavDesktop
className={cn(
  'rounded-md font-medium text-muted-foreground',
  { 'text-foreground': pathname?.startsWith(href) }
)}
```

Sources: [apps/remix/app/components/general/app-nav-desktop.tsx:75-80](apps/remix/app/components/general/app-nav-desktop.tsx#L75-L80)

### Internationalization (i18n)
All UI text is wrapped in translation macros from `@lingui/react/macro`. 
*  **JSX**: Uses `<Trans>` tags.
*  **Attributes**: Uses the `msg` or `t` macro for string-based translations.

Sources: [AGENTS.md:52-56](AGENTS.md#L52-L56), [apps/remix/app/components/general/envelope-editor/envelope-editor.tsx:44-50](apps/remix/app/components/general/envelope-editor/envelope-editor.tsx#L44-L50)

## Conclusion
The UI component system in Documenso is built for scalability and accessibility. By centralizing core elements in the `@documenso/ui` package and enforcing strict code styles, the project maintains visual consistency across the Remix application. The use of specialized components like the `EnvelopeEditor` and `DataTable` demonstrates the system's capability to handle complex document workflows and data-heavy interfaces.
