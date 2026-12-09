---
name: code-review
description: >-
  Review committed changes on the current Horby branch for violations of
  docs/conventions.md and give non-blocking YAGNI recommendations. Use when
  asked to review a Horby branch, check coding conventions, or look for
  unnecessary complexity in its committed diff.
---

# Code Review

## Pin the comparison

Use the base and head supplied by the calling workflow. For standalone review, use the current branch tip and the base named by the user or `main`, preferring its remote-tracking ref to the local ref. Resolve both to commit SHAs and use `git merge-base <base> <head>` to resolve their common ancestor. Inspect the three-dot comparison as `git diff <merge-base> <head>` so the diff and any removed line locations use the same ancestor. If resolution or comparison fails, report `Code review unavailable` with the reason and stop. If the diff is empty, report `No committed changes to review` and stop.

## Choose the conventions

Use [Horby Coding Conventions](../../../docs/conventions.md) from the pinned base by default. If the committed diff shows any change to `docs/conventions.md`, ask the user to select one of these choices:

- **Використати оновлені правила** — read the file from the pinned head.
- **Використати попередні правила** — read the file from the pinned base.

Use an interactive single-select when available and offer the same two choices in chat otherwise. Wait for an explicit answer. Read the selected file with `git show <sha>:docs/conventions.md`. If the selected file is unavailable, report `Code review unavailable` with the reason and stop.

## Review and report

Review the committed diff and surrounding code from the pinned revisions. Leave the files untouched.

- **Convention violations.** Check changed code and file layout against the selected rules. For each violation, cite the specific rule and explain the correction. Briefly quote the relevant code when the finding has a source line.
- **YAGNI recommendations.** Flag features, options, or abstractions added for a hypothetical future need. Look for simpler ways to meet the current requirement with existing code or project patterns. Explain the unnecessary complexity and suggest the smallest alternative that preserves required behavior. These recommendations are always advisory. [Microsoft's YAGNI skill](https://github.com/microsoft/agentic-loops/blob/master/skills/yagni/SKILL.md)

Use the same report for standalone and called reviews. Its first line is exactly one of `Code review passed`, `Convention violations`, `No committed changes to review`, or `Code review unavailable`. Use `Convention violations` when any rule is violated and `Code review passed` when the review completes with zero violations. Give the base, head, and merge-base SHAs when resolved, and state that the scope is committed changes only. For completed reviews, include the selected rules revision and separate **Convention violations** and **YAGNI recommendations** lists. Mark empty lists as `None`. If a finding belongs to both lists, report it once under conventions.

Locate each finding at the pinned head, or at the merge base for removed content. Cite the exact path and line for source findings. For file-level findings such as misplaced binary assets, cite the path. Add an absolute Markdown file link when the local file matches that revision. Otherwise, use a commit permalink when available or cite `path:line @ SHA` or `path @ SHA` as applicable.
