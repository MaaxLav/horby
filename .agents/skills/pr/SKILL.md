---
name: pr
description: >-
  Check a Horby branch and draft a Markdown pull request description. Use when
  asked to write a Horby PR description or to open a PR after approval.
---

# Pull Request

Use **Publish** when the user asks to create a pull request. Use **Prepare Markdown** when the user asks for a description or leaves publication unspecified.

## Prepare Markdown

Use the recorded base and head from **Publish** when called from that workflow. For a standalone run, use the current branch as head and the user-specified base or `main`. Prefer the base's remote-tracking ref when available. Resolve the commits to SHAs. If the branch or base cannot be resolved, report the problem and stop.

### Run the checks

Run the checks in order against the recorded head. If working-tree changes or existing build output could affect a check, use a clean checkout of the recorded commit and preserve the user's working tree. From the checkout root, run `npm ci` if dependencies for its lockfile are missing, then run the checks below.

1. Run `npm run --silent lint -- --format=json` once and capture stdout and stderr separately. On success, continue even if Oxlint reported warnings. On a nonzero exit, stop. If stdout contains usable JSON, count entries in `diagnostics` whose `severity` is `error`. Report the exact count if it is positive. If there are no counted errors or the JSON is unusable, report the command failure using its output.
2. Run `npm run build`. If it fails, stop and report that the build failed, with the relevant errors and file locations shown in its output.
3. Read and follow [Code Review](../code-review/SKILL.md) using the recorded base and head. Let the user choose the rules when Code Review asks. Handle its verdict as follows.
   - `Code review passed` — show the result and any YAGNI recommendations, then continue.
   - `Convention violations` — show the violations with their line links and stop.
   - `No committed changes to review` — report that there are no changes to propose and stop.
   - `Code review unavailable` — report why the review could not run and stop.

### Write the description

After all three checks pass, locate the installed `mattpocock-skills:pr` skill in the available skills and follow its `SKILL.md` to draft the PR body. If the skill is unavailable, report the missing dependency and stop.

Use the reviewed diff and actual verification evidence. Follow [Horby's pull request guidelines](../../../AGENTS.md#commits-and-pull-requests) for the summary, issue link when available, checks run, and before-and-after screenshots for visible UI changes. Include a concise PR title.

For a standalone run, return the title and exact Markdown body to the user and end the workflow. For publication, use them in the approval step.

## Publish

1. Resolve the Git remote and GitHub repository. Both branches must belong to that repository. Use the current branch as head and target `main` unless the user specifies another base. If HEAD is detached, the branches are identical, or the repository cannot be resolved, report the problem and stop.
2. Before preparing Markdown, use the GitHub connector or `gh` to find an open PR, including a draft, with this exact repository, head branch and base branch. With `gh pr list`, filter by repository, state, head and base, and require `isCrossRepository` to be false. If a matching PR exists, return its URL and stop. If lookup fails, report the error and stop. Continue only after a successful lookup confirms there is no match.
3. Fetch the base and record the local head and remote base SHAs. Run **Prepare Markdown** with those SHAs. When it produces a draft, show the repository, branches, reviewed head SHA, proposed title, exact Markdown body and publication status. Use draft by default or ready for review if requested. Ask for approval with an interactive single-select offering **Схвалено** and **Не схвалено**, or offer the same choices in chat if a select is unavailable. Wait for an explicit answer.
4. On **Не схвалено**, end with the local preview. If the user requests edits, present the revised draft for approval. On **Схвалено**, verify the named local head branch and refresh the remote base. If either SHA changed, restart the publish workflow and request approval for any new draft. Repeat the open-PR lookup before pushing, with the same stop conditions.
5. Push the exact reviewed SHA to the source branch with a normal non-force push and verify the remote ref. Create the approved PR with the GitHub connector or `gh`.
6. When creation succeeds, record the new PR's URL immediately. If creation returns a PR number, use it with the resolved repository to form the URL. Read that PR separately and verify its head SHA, base branch, title, body and draft status. If the read fails, retry only the read once. If the PR remains unreadable or any field differs, return the URL with the read error or the differing fields and stop. If verification passes, return the URL.
7. If the push succeeds but the creation call fails, look up the matching open PR again. Return its URL if found. Otherwise, report the pushed branch, SHA and GitHub error. Reuse approval for a retry only for the same verified commit, action and content.
