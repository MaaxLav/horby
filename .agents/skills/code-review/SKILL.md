---
name: code-review
description: >-
  Review committed changes on the current Horby branch for violations of
  docs/conventions.md and give non-blocking YAGNI recommendations. Use when
  asked to review a Horby branch, check coding conventions, or look for
  unnecessary complexity in its committed diff.
---

# Code Review

1. Identify [Horby Coding Conventions](../../../docs/conventions.md) as the review standard.
2. Use the base and head commits supplied by the calling workflow. For standalone review, use the current branch tip and the base named by the user or `main`, preferring its remote-tracking ref to the local ref. Resolve both SHAs and inspect `git diff <base>...<head>`. If the comparison fails, report why the review could not run. If it succeeds with an empty diff, report `No committed changes to review` and stop.
3. Read `docs/conventions.md` and any surrounding code from the reviewed head. Review the same diff against both sets of criteria. Leave the files untouched.
   - **Convention violations.** Check the changed code and file layout against the applicable rules in `docs/conventions.md`. For each violation, quote the relevant code briefly, cite the specific rule, and explain the correction.
   - **YAGNI recommendations.** Flag features, options, or abstractions added for a hypothetical future need. Look for simpler ways to meet the current requirement with existing code or established project patterns. For each recommendation, explain what makes the complexity unnecessary and suggest the smallest alternative that preserves required behavior. Apply these criteria within this review. [Microsoft's YAGNI skill](https://github.com/microsoft/agentic-loops/blob/master/skills/yagni/SKILL.md)
4. Use the same report for standalone reviews and when another skill calls this one. Start with `Code review failed` if there is a convention violation, or `Code review passed` if the review completed with zero convention violations. For every resolved comparison, including an empty one, give the base and head SHAs and state that the scope is committed changes only. For a completed review, give separate **Convention violations** and **YAGNI recommendations** lists. Mark an empty list as `None`. If a finding belongs to both lists, report it once under **Convention violations**. YAGNI recommendations have no effect on the review status.
5. Link each item to its exact line using an absolute Markdown file link such as `[app/page.tsx:42](/absolute/path/app/page.tsx:42)`. Include the line range when needed. For a removed line with no current location, link to that line in the base revision when available and cite its path and line in the diff.
