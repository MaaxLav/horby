# Repository Guidelines

## Project Documentation

Horby is a bilingual outdoor gear storefront built with Next.js.

- **Storefront requirements** — Read the [website specification](docs/site_spec.md) before changing navigation, catalog, cart, order requests, or other shopper-facing behavior.
- **Architecture** — Read the [architecture](docs/architecture.md) before changing app structure, styling, localization, Sanity, or email integration.

## Documentation Updates

For each code change, include a documentation update plan with the work. Identify the affected documents and what each needs to change. If the change has no documentation impact, record why. Before completing the work, apply the relevant updates and check that the documentation matches the final code.

## Development Commands

Run commands from the repository root.

- `npm ci` installs dependencies from the lockfile.
- `npm run dev` starts the development server at `http://localhost:3000`.
- `npm start` serves the production build after `npm run build`.

## Coding Conventions

Follow the [coding conventions](docs/conventions.md) when editing application code.

## Verification

- For application changes, run `npm run lint` and `npm run build`. Open affected routes locally and exercise changed interactions.
- For layout or styling changes, check narrow and wide viewports and verify dark mode where relevant.
- For shopper-facing copy or route changes, verify the affected pages in Ukrainian and English.
- For order-request email changes, verify delivery to a test inbox on success and verify that the cart and form entries remain available after a send failure.

## Commits and Pull Requests

Use [Conventional Commits](docs/conventions.md#commit-messages) with concise, action-oriented subjects. In pull requests, summarize what changed and why, link the relevant issue when available, and list the checks you ran. Include before-and-after screenshots for visible UI changes.
