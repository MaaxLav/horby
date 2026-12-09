# Repository Guidelines

## Project Documentation

Horby is a bilingual outdoor gear storefront built with Next.js.

- **Storefront requirements** — Read the [website specification](docs/site_spec.md) before changing navigation, catalog, cart, order requests, or other shopper-facing behavior.
- **Design system** — Read the [design system](docs/design_system.md) before building or changing layouts, components, or UI states.
- **Architecture** — Read the [architecture](docs/architecture.md) before changing app structure, styling, localization, Sanity, or email integration.
- **Technology stack** — Read the [storefront stack](docs/stack.md) before choosing libraries or deciding where to handle rendering, state, validation, or API requests.

## Figma

- For tasks that involve a Figma file, use the connected Figma plugin and automatically load the plugin skills that match the task. For edits to a Figma Design file, load `figma:figma-use` and use the `use_figma` MCP tool. Also load `figma:figma-generate-design` for visible design changes.
- If the required Figma MCP tool is unavailable, explain the blocker and ask the user how to proceed. If Computer Use can make the requested edits in Figma on the user's computer, ask for explicit permission and wait for their approval before using it.

## Documentation Updates

For each code change, include a documentation update plan with the work. Identify the affected documents and what each needs to change. If the change has no documentation impact, record why. Before completing the work, apply the relevant updates and check that the documentation matches the final code.

## Development Commands

Run commands from the repository root.

- `npm ci` installs dependencies from the lockfile.
- `npm run dev` starts the development server at `http://localhost:3000`.
- `npm start` serves the production build after `npm run build`.
- `npm run lint` runs Oxlint with TypeScript 7 type-aware linting.
- `npm run format` applies Oxfmt to the configured files.
- `npm run format:check` checks formatting in read-only mode.

## Coding Conventions

Follow the [coding conventions](docs/conventions.md) when editing application code.

## Verification

- For application changes, run `npm run lint` and `npm run build`. Open affected routes locally and exercise changed interactions.
- For layout or styling changes, check narrow and wide viewports and verify dark mode where relevant.
- For shopper-facing copy or route changes, verify the affected pages in Ukrainian and English.
- For order-request email changes, verify delivery to a test inbox on success and verify that the cart and form entries remain available after a send failure.

## Commits and Pull Requests

Use [Conventional Commits](docs/conventions.md#commit-messages) with concise, action-oriented subjects. In pull requests, summarize what changed and why, link the relevant issue when available, and list the checks you ran. Include before-and-after screenshots for visible UI changes.
