# Rules

## Next.js

This is NOT the Next.js you know.

This version has breaking changes: APIs, conventions, and file structure may differ from training data.
Before changing Next.js code, read only the relevant guide in `node_modules/next/dist/docs/`.
Heed deprecation notices.

## Framework

1. Use TypeScript everywhere.
2. Prefer Server Components by default.
3. Add `'use client'` only when interactivity requires it.
4. Keep SEO-critical pages server-rendered when possible.
5. Avoid unnecessary client-side data fetching.
6. Use `next/image` for optimized product and content images.
7. Split Client Components carefully to avoid large bundles.

## State and Data Rules

1. Firestore is the source of truth for catalog data.
2. Data that must outlive the browser session belongs to Firestore/server state.
3. Data that only drives current UI interaction belongs to local client state.
4. Store cart, wishlist, compare, and recently viewed state in Zustand with persistence when needed.
5. Store cart/wishlist/compare as IDs and minimal metadata.
6. Do not store full product objects in Zustand.
7. Keep selected product options in local component state.
8. Keep catalog filters, sorting, pagination, and search query in URL search params.
9. Use `nuqs` for URL state parsing and updates.
10. Do not introduce Redux, MobX, TanStack Query, or SWR in MVP unless explicitly requested.
11. Add TanStack Query later only for profile data, orders, wishlist sync, admin mutations, optimistic updates, or complex client-side server state.
12. Do not add Algolia, Meilisearch, a custom backend, a custom admin panel, or real payment integration in MVP unless explicitly requested.

## Validation and Forms

1. Use Zod for forms and critical data validation.
2. Use React Hook Form for non-trivial forms.
3. Show accessible validation messages.

## UI

1. Use MUI components with a custom theme.
2. Avoid default Material Design appearance.
3. Keep reusable business logic in `features/*` or `lib/*`.
4. Keep UI-only components in `components/*`.
5. Keep components small and feature-oriented.
6. Keep all user-facing labels in locale message files.
7. Use semantic HTML: `header`, `main`, `nav`, `section`, `article`, `footer`.
8. Provide keyboard navigation, visible focus states, correct button/link semantics, alt text, aria-labels, and accessible dialogs/drawers.
9. Use lazy loading for below-the-fold sections.

## Agentic Engineering Best Practices

1. State assumptions explicitly when requirements are incomplete.
2. Read the smallest useful set of files first, then expand only when needed.
3. Search with `rg` before broad file reads.
4. Prefer typed APIs and structured parsers over ad hoc string manipulation.
5. Keep changes scoped to the requested behavior.
6. Avoid drive-by refactors.
7. Reuse existing utilities, components, styles, and domain language.
8. Add abstractions only when they reduce real duplication or clarify ownership.
9. Update nearby docs when behavior or workflow changes.
10. Run the most relevant verification command after edits.
11. Report verification evidence and any unverified risk.
12. Do not claim success without fresh verification.
13. Never overwrite or revert unrelated work.
14. Keep final implementation notes short and actionable.
15. Do not leave implementation half-finished when the next concrete step is available locally.
16. Prefer focused tests over broad test runs unless the change touches shared contracts.
17. When a command fails, read the actual error before changing code.
18. If verification cannot be run, state the blocker and the residual risk.

## File Hygiene

1. Do not create duplicate docs when an existing doc can be updated.
2. Keep docs short and routing-oriented.
3. If docs routing changes, update `ai/docs/routing.md`, the root `README.md`, and `AGENTS.md` together.
4. If a new repeatable workflow appears, place it in `ai/skills/` as a focused skill instead of expanding general docs.
