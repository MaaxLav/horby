# Docs Routing

Read only the file needed for the task.

## Reading Order

1. Read `AGENTS.md`.
2. Read `ai/docs/rules.md` before implementation.
3. Read only the task-specific docs below.

If a required fact is already loaded in the current turn, do not reread the same file unless it changed.
Use `rg` for targeted searches before opening broad files.

## Routing

| Task | Read |
|---|---|
| Product scope, stack, MVP acceptance | `ai/docs/project.md` |
| Component boundaries, state ownership | `ai/docs/architecture.md` |
| Routes, folders, milestones | `ai/docs/structure.md` |
| Catalog data concepts, admin domain, security model | `ai/docs/data.md` |
| Catalog behavior, product page behavior, cart/wishlist/compare | `ai/docs/ecommerce.md` |
| Design, i18n, SEO, accessibility, performance | `ai/docs/ui.md` |
| Project-local skills | `ai/docs/skills.md`, then only the matching file under `ai/skills/` |

## Examples

- Catalog filters: read `rules.md`, `ecommerce.md`, then inspect code.
- Product data shape: read `rules.md`, `data.md`, then inspect code.
- New page route: read `rules.md`, `structure.md`, and relevant UI/ecommerce doc if needed.
- Styling work: read `rules.md`, `ui.md`, then inspect existing theme/components.
- Dependency install: read `rules.md`, then inspect `package.json`.
