# Horby Storefront Stack

The table lists Horby's approved storefront technologies and development tools. The status column reflects the current project setup. Package versions are tracked in [package.json](../package.json).

| Technology | Project status | Purpose in Horby |
| --- | --- | --- |
| Next.js App Router | Declared in `package.json` | Defines storefront routes and layouts. Use server rendering for request-specific pages, static generation for stable pages, and incremental static regeneration for public pages that need periodic updates. |
| React | Declared in `package.json` | Builds storefront components and manages local interaction state, such as an open product gallery or a selected product variant. |
| TypeScript | Declared in `package.json` | Checks types for component props, product and variant data, filter values, and API contracts during development. |
| Oxlint | Declared in `package.json` | Runs type-aware linting with `oxlint-tsgolint` via `npm run lint`. Horby replaced ESLint with Oxlint because the standard Next.js ESLint setup still needs the TypeScript 6 compiler API when the project uses TypeScript 7. [Oxlint configuration](../.oxlintrc.json) · [Next.js ESLint compatibility](https://nextjs.org/docs/app/api-reference/config/eslint#with-typescript-7) |
| Tailwind CSS 4 | Declared in `package.json` | Builds responsive layouts and applies shared color, typography, and spacing tokens from `app/globals.css`. |
| shadcn/ui | Setup pending | Provides component source for controls such as dialogs, menus, tabs, and form fields. Customize these components to match Horby's design system. |
| `next-themes` | Setup pending | Applies the light, dark, or system theme and remembers the shopper's choice across visits. |
| `next-i18next` | Setup pending | Loads Ukrainian and English interface messages for server and client components in the `app/[locale]/` route tree. Use it for navigation labels, form messages, and other interface text. |
| `nuqs` | Setup pending | Stores search terms, catalog filters, and sorting in shareable URLs. Typed parsers restore the selected view and apply defaults such as All seasons when a parameter is absent or invalid. |
| Zustand | Setup pending | Shares the guest cart, guest favourites, and product comparison across storefront routes. Use `persist` to restore selected product and variant IDs and cart quantities from browser storage after hydration. |
| TanStack Query (`@tanstack/react-query`) | Setup pending | Manages browser requests to the API, including cached results, loading and error states, pagination, and data refreshes after successful mutations. |
| React Hook Form | Setup pending | Manages input values, field errors, and submission state in shopper forms, including product reviews, questions, and profile edits. |
| Zod | Setup pending | Defines runtime schemas for shopper input and selected API responses. Reuse form schemas for client feedback and server-side validation. |
| `@hookform/resolvers` | Setup pending | Connects Zod schemas to React Hook Form through `zodResolver` so validation issues appear on the relevant fields. |

## URL and Shopper State

Opening `/uk/catalog?season=winter` restores the winter filter from the URL. When the server renders the listing from those parameters, use the same `nuqs` parsers on the server and in the browser and set `shallow: false` so filter updates request a new server render. [nuqs options](https://nuqs.dev/docs/options#shallow)

Put the Zustand provider in the layout shared by the storefront routes so the header and cart page read the same guest cart during navigation. Sharing a filtered catalog URL shares the catalog view, while each browser keeps its own guest selections. [Zustand setup for Next.js](https://zustand.docs.pmnd.rs/learn/guides/nextjs)

## API Requests

Load the initial catalog and product page data in Next.js Server Components. Use TanStack Query with `fetch` for browser-driven requests such as search suggestions and loading more product reviews. After a successful review submission, invalidate the affected review query so the review list can refresh. [TanStack Query overview](https://tanstack.com/query/latest/docs/framework/react/overview)
