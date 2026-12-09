# Coding Conventions

- Use TypeScript and React. Use two-space indentation, double quotes, and LF line endings as configured by Oxfmt. [Oxfmt configuration](../.oxfmtrc.json)
- Use PascalCase for React component names and follow Next.js file conventions such as `page.tsx` and `layout.tsx`.
- Style components with Tailwind utilities and keep shared theme variables in `app/globals.css`.
- Put static assets in `public/` and reference them from the site root.

The Oxlint configuration extends Next.js Core Web Vitals and the TypeScript recommended preset from `oxlint-config-presets`. Local overrides set severity for selected rules, scope `no-array-constructor` to TypeScript files, and require promises to be handled. [Oxlint configuration](../.oxlintrc.json)

## Commit messages

Use `type(scope): summary` for new commits. The scope is optional. Examples include `fix(cart): preserve quantities` and `docs: update setup instructions`.

Run `npm ci` in your local clone to install the `commit-msg` hook. Git runs Commitlint on each new commit message using the Conventional Commits rules. Run `npm run commitlint -- --from HEAD~1 --to HEAD` to check the latest commit separately.
