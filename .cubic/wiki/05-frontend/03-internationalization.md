---
title: "Internationalization (i18n)"
wiki_page_id: "internationalization"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [AGENTS.md](AGENTS.md)
- [CODE_STYLE.md](CODE_STYLE.md)
- [README.md](README.md)
- [apps/remix/app/routes/_authenticated+/settings+/organisations.tsx](apps/remix/app/routes/_authenticated+/settings+/organisations.tsx)
- [apps/remix/app/components/tables/templates-table.tsx](apps/remix/app/components/tables/templates-table.tsx)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/settings.webhooks.%24id._index.tsx)
</details>

# Internationalization (i18n)

Internationalization (i18n) in Documenso provides the infrastructure to support multiple languages and localized data formats across the application. The system ensures that UI strings, dates, and numbers adapt to the user's locale while maintaining a consistent developer experience through macro-based translations.

The project uses **Lingui** as the primary internationalization framework. This choice enables high-performance translations by compiling message catalogs and providing React-specific macros for both JSX and TypeScript contexts.

Sources: [README.md:104](README.md#L104), [ARCHITECTURE.md:47](ARCHITECTURE.md#L47)

## Architecture and Framework

Documenso implements i18n using a combination of the Lingui library and React-specific hooks. The architecture centers on providing translation capabilities at both the component level (JSX) and the logic level (TypeScript).

### Core Components

| Component | Description |
| :--- | :--- |
| **Lingui** | The core i18n engine used for message extraction and compilation. |
| **Macros** | Specialized functions like `<Trans>` and `t` for marking strings for translation. |
| **useLingui Hook** | Provides the `i18n` instance and the translation function `_` to functional components. |

Sources: [ARCHITECTURE.md:47](ARCHITECTURE.md#L47), [AGENTS.md:55](AGENTS.md#L55), [CODE_STYLE.md:154-155](CODE_STYLE.md#L154-L155)

### Translation Data Flow

The following diagram illustrates how strings move from source code to the rendered UI using Lingui macros.

```mermaid
flowchart TD
    A[Source Code] --> B{Macro Type}
    B -- JSX --> C["&lt;Trans&gt;String&lt;/Trans&gt;"]
    B -- TypeScript --> D["t\`String\`"]
    B -- Hook --> E["_(msg\`String\`)"]
    C --> F[Lingui Compiler]
    D --> F
    E --> F
    F --> G[Message Catalogs]
    G --> H[Localized UI]
```

The diagram shows the extraction of strings via macros into message catalogs, which are then used to render the localized user interface.
Sources: [AGENTS.md:55-57](AGENTS.md#L55-L57), [apps/remix/app/routes/_authenticated+/settings+/organisations.tsx:16-17](apps/remix/app/routes/_authenticated+/settings+/organisations.tsx#L16-L17)

## Implementation Patterns

Documenso enforces specific coding patterns for i18n to ensure strings are correctly extracted and localized.

### JSX Translations
For strings within React components, developers must use the `<Trans>` component. This macro handles complex translations, including those with nested JSX elements.

```typescript
// Example from templates-table.tsx
<Trans>Public</Trans>
```

Sources: [AGENTS.md:55](AGENTS.md#L55), [apps/remix/app/components/tables/templates-table.tsx:109](apps/remix/app/components/tables/templates-table.tsx#L109)

### TypeScript and Logic Translations
When translating strings outside of JSX (e.g., in variables or functions), the `t` macro or the `msg` macro combined with the `_` function is used. The `useLingui` hook provides access to these utilities.

```typescript
// Accessing i18n utilities in a component
const { _, i18n } = useLingui();

// Translating a dynamic property
title={_(msg`Organisations`)}
```

Sources: [AGENTS.md:56](AGENTS.md#L56), [apps/remix/app/routes/_authenticated+/settings+/organisations.tsx:10, 16](apps/remix/app/routes/_authenticated+/settings+/organisations.tsx#L10), [apps/remix/app/components/tables/templates-table.tsx:44](apps/remix/app/components/tables/templates-table.tsx#L44)

### Date and Number Localization
The `i18n` object provided by `useLingui` contains methods for localizing non-string data types according to the active locale's standards.

*  **Dates**: `i18n.date(value)` formats dates according to local conventions.
*  **Numbers**: Standard localization methods are used for currency and numeric values.

Sources: [apps/remix/app/components/tables/templates-table.tsx:44, 91](apps/remix/app/components/tables/templates-table.tsx#L44), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx:119-122](apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx#L119-L122)

## Integration with React Router

In the Remix/React Router application (`apps/remix`), i18n is integrated into the routing and component lifecycle.

```mermaid
sequenceDiagram
    participant R as Route Component
    participant H as useLingui Hook
    participant I as i18n Instance
    participant U as UI
    R->>H: Initialize hook
    H-->>R: Return { _, i18n }
    R->>I: i18n.date(createdAt)
    I-->>R: Formatted Date String
    R->>R: _(msg`Title`)
    R->>U: Render localized content
```

This sequence demonstrates how a route component consumes the `useLingui` hook to produce localized date strings and UI text.
Sources: [apps/remix/app/components/tables/templates-table.tsx:44, 91](apps/remix/app/components/tables/templates-table.tsx#L44), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx:55, 119](apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx#L55)

## Developer Guidelines

The project guidelines specify strict requirements for handling translations to maintain consistency:

1.  **Prefer Macros**: Always use Lingui macros (`<Trans>`, `t`, `msg`) instead of raw strings for user-facing text.
2.  **Hook Usage**: Use the `useLingui` hook to access the current translation context.
3.  **Variable Naming**: When destructuring `useLingui`, name the translation function `_` (underscore).
4.  **No Classes**: Translations must be implemented within functional components as classes are prohibited in the codebase.

Sources: [AGENTS.md:18, 55-57](AGENTS.md#L18), [CODE_STYLE.md:154-155](CODE_STYLE.md#L154-L155)

## Conclusion

The internationalization system in Documenso relies on Lingui to provide a robust, type-safe, and performant localization layer. By leveraging macros and standardized formatting functions, the project ensures that both UI text and data formats like dates are accessible and correct for a global audience. This infrastructure is central to Documenso's architecture as an open-source alternative for worldwide document signing.

Sources: [README.md:1-10](README.md#L1-L10), [ARCHITECTURE.md:47](ARCHITECTURE.md#L47)
