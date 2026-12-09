# Architecture, Stack, and Integrations

See the [website specification](site_spec.md) for storefront requirements.

- **Application** — Next.js App Router, React, and TypeScript.
- **Styling** — Tailwind CSS 4 with shared tokens in `app/globals.css`.
- **UI components** — Use shadcn/ui with Tailwind CSS 4 to build the storefront interface. See the [design system](design_system.md) for visual guidelines.
- **Localization** — Use `next-i18next` for UI messages and a single `app/[locale]/` route tree for Ukrainian and English. Store translated catalog and editorial content in the CMS.
- **CMS** — Use Sanity Free as the headless CMS. Administrators manage products, categories, blog articles, and projects in Sanity Studio. Next.js fetches published content in Ukrainian and English through the Sanity API.
- **Order requests** — A Next.js Server Action validates the submission and sends a summary to the shopper by email. The email provider is pending. Payment processing, order storage, and order management are deferred.

The optional prototype gallery and Figma importer live under `.mockups/`, with the importer in `.mockups/.horby-figma-import/`. Git, TypeScript, Oxlint, and Oxfmt exclude the local tools. The [design system](design_system.md#sources-and-coverage) documents the design rules and frame coverage. The storefront keeps its logo assets in `public/logo/`.
