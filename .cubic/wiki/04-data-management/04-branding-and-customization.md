---
title: "Branding & Customization"
wiki_page_id: "branding-and-customization"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/remix/app/components/forms/branding-preferences-form.tsx](apps/remix/app/components/forms/branding-preferences-form.tsx)
- [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx](apps/remix/app/routes/_authenticated+/o.%24orgUrl.settings.branding.tsx)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.branding.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/settings.branding.tsx)
- [packages/app-tests/e2e/branding-logo-upload.spec.ts](packages/app-tests/e2e/branding-logo-upload.spec.ts)
- [packages/app-tests/e2e/signing-branding.spec.ts](packages/app-tests/e2e/signing-branding.spec.ts)
- [apps/remix/app/components/general/settings-upsell/branding-upsell.tsx](apps/remix/app/components/general/settings-upsell/branding-upsell.tsx)
- [packages/email/template-components/template-footer.tsx](packages/email/template-components/template-footer.tsx)
</details>

# Branding & Customization

The Branding & Customization system allows Organizations and Teams to modify the visual appearance of signing pages and email communications. It enables the application of custom logos, colors, and legal details to maintain brand consistency throughout the document signing lifecycle.

Branding is primarily controlled through Organization and Team settings. Teams inherit settings from their parent Organization by default but can override these preferences if necessary. Advanced features like custom CSS and whitelabel signing are typically restricted based on the subscription plan.

Sources: [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx), [apps/remix/app/components/forms/branding-preferences-form.tsx](apps/remix/app/components/forms/branding-preferences-form.tsx)

## Core Components and Architecture

The branding system consists of a central configuration form, dedicated API routes for asset management, and specialized providers that apply these styles to signing and email surfaces.

### Branding Preferences Form
The `BrandingPreferencesForm` component serves as the primary interface for managing customization. It handles state for colors, logos, URLs, and custom CSS.

```mermaid
flowchart TD
    User([User]) --> Form[BrandingPreferencesForm]
    Form --> Valid[Zod Validation]
    Valid --> Submit{Submit Type}
    Submit --> Logo[Update Branding Logo Route]
    Submit --> Settings[Update Settings Route]
    Logo --> DB[(Database)]
    Settings --> DB
    DB --> Refetch[Refetch Data]
    Refetch --> UI[Update UI Preview]
```

The diagram shows the flow of branding data from the user interface to the database via dedicated tRPC routes.
Sources: [apps/remix/app/components/forms/branding-preferences-form.tsx:75-150](apps/remix/app/components/forms/branding-preferences-form.tsx#L75-L150), [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx:49-75](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx#L49-L75)

### Data Models and Configuration
Branding configurations are stored in `OrganisationGlobalSettings` and `TeamGlobalSettings`.

| Field | Type | Description |
| :--- | :--- | :--- |
| `brandingEnabled` | Boolean / Null | Controls if custom branding is active. Null indicates inheritance. |
| `brandingLogo` | JSON / File | Stores the optimized logo as Base64 data or S3 reference. |
| `brandingUrl` | String | The website URL associated with the brand. |
| `brandingCompanyDetails` | String | Legal or contact information displayed in email footers. |
| `brandingColors` | JSON (CSS Vars) | Custom hex codes for background, foreground, and primary actions. |
| `brandingCss` | String | Sanitized custom CSS rules for signing pages. |

Sources: [apps/remix/app/components/forms/branding-preferences-form.tsx:40-58](apps/remix/app/components/forms/branding-preferences-form.tsx#L40-L58), [packages/app-tests/e2e/branding-logo-upload.spec.ts:71-90](packages/app-tests/e2e/branding-logo-upload.spec.ts#L71-L90)

## Asset Management

### Logo Upload and Sanitization
Logos undergo strict server-side validation and sanitization. The system uses a dedicated multipart tRPC route (`updateBrandingLogo`) to process images.

1. **Validation**: Files must be under 5MB and use `.jpg`, `.png`, or `.webp` formats.
2. **Sanitization**: The server re-encodes images (using `sharp`) to remove malicious payloads.
3. **Storage**: Images are persisted as JSON objects containing the data type and payload.

Sources: [packages/app-tests/e2e/branding-logo-upload.spec.ts:145-165](packages/app-tests/e2e/branding-logo-upload.spec.ts#L145-L165), [apps/remix/app/components/forms/branding-preferences-form.tsx:42-49](apps/remix/app/components/forms/branding-preferences-form.tsx#L42-L49)

### Custom CSS Processing
Advanced branding allows users to input custom CSS. To prevent security vulnerabilities or layout breakage, the system applies a sanitization process.

*  **Scoping**: Selectors are automatically scoped to signing surfaces.
*  **Stripping**: Layout-breaking properties, remote URLs, and certain pseudo-elements are removed.
*  **Warnings**: Any rules dropped during sanitisation are returned to the user as warnings in the UI.

Sources: [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx:75-95](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx#L75-L95), [apps/remix/app/components/forms/branding-preferences-form.tsx:505-515](apps/remix/app/components/forms/branding-preferences-form.tsx#L505-L515)

## Inheritance Logic

Teams can inherit branding from an Organization. The inheritance is managed using a tri-state logic in the UI and database.

```mermaid
graph TD
    Org[Organization Settings] -->|Default| Team[Team Settings]
    Team -->|Inherit| UseOrg[Use Organization Values]
    Team -->|Override| UseTeam[Use Team Specific Values]
    
    subgraph UI_State
    Inherit[Select: Inherit from organization]
    Override[Select: Yes / No]
    end
```

The diagram illustrates the choice between inheriting parent settings or overriding them at the team level.
Sources: [apps/remix/app/components/forms/branding-preferences-form.tsx:180-210](apps/remix/app/components/forms/branding-preferences-form.tsx#L180-L210), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.branding.tsx:35-50](apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.branding.tsx#L35-L50)

## Display Surfaces

### Signing Pages
On signing surfaces, the custom logo replaces the default Documenso logo. If branding is enabled, the logo renders as a plain image. To maintain a focused signing experience, the custom logo is not wrapped in a link to the `brandingUrl`.

Sources: [packages/app-tests/e2e/signing-branding.spec.ts:40-50](packages/app-tests/e2e/signing-branding.spec.ts#L40-L50), [packages/app-tests/e2e/signing-branding.spec.ts:140-155](packages/app-tests/e2e/signing-branding.spec.ts#L140-L155)

### Email Communications
Custom branding modifies the email template through the `TemplateFooter` and branding providers.

*  **Logo**: Displayed at the top of the email.
*  **Company Details**: Injected into the footer.
*  **Brand Link**: Displayed as a text link in the footer if `brandingUrl` is provided.
*  **Powered By**: High-tier plans can hide the "Powered by Documenso" badge.

Sources: [packages/email/template-components/template-footer.tsx:38-65](packages/email/template-components/template-footer.tsx#L38-L65), [apps/remix/app/components/general/settings-upsell/branding-upsell.tsx:100-130](apps/remix/app/components/general/settings-upsell/branding-upsell.tsx#L100-L130)

## Security and Entitlements

Custom branding is gated by entitlements, especially when billing is enabled.

*  **Entitlement Check**: The server verifies the `allowCustomBranding` flag on the `OrganisationClaim`.
*  **Whitelabel Check**: Advanced features like hiding "Powered by Documenso" require the `embedSigningWhiteLabel` flag.
*  **Upsell**: If a user lacks the required plan, the interface displays a `BrandingUpsell` component instead of the configuration form.

Sources: [packages/app-tests/e2e/branding-logo-upload.spec.ts:182-205](packages/app-tests/e2e/branding-logo-upload.spec.ts#L182-L205), [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx:125-145](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.branding.tsx#L125-L145)

## Summary

The Branding & Customization module provides a robust framework for white-labeling the document signing experience. By leveraging inheritance, strict image sanitization, and CSS processing, Documenso ensures that organizations can project their identity securely. The system balances flexibility for teams with centralized control for organizations, all while enforcing plan-based feature restrictions.
