---
name: pr
description: >-
  Check a Horby branch, prepare its pull request description, and open the pull
  request after approval. Use when asked to prepare or open a Horby pull request.
---

# Pull Request

## Prerequisites

The PR description uses the `pr` skill from the Matt Pocock Skills plugin. Each teammate running this workflow needs `mattpocock-skills:pr` available in Codex. Use GitHub access for the destination repository and a Git remote for the source branch.

## Identify the branch and base

Use the current branch as the PR head. Target `main` unless the user specifies another base branch. Resolve the source remote and the GitHub destination, then fetch the destination's base ref. Record the local branch tip SHA and the remote base SHA. If HEAD is detached, the head is the same branch as the base in the destination repository, or there are no changes to propose, report the issue and stop.

## Run the checks

Run the checks in order against the recorded head. If working-tree changes or existing build output could affect a check, use a clean checkout of the recorded commit and preserve the user's working tree. From the checkout root, run `npm ci` if dependencies for its lockfile are missing, then run the checks below.

1. Run `npm run --silent lint -- --format=json` once and capture stdout and stderr separately. On success, continue even if Oxlint reported warnings. On a nonzero exit, stop. If stdout contains usable JSON, count entries in `diagnostics` whose `severity` is `error`. Report the exact count if it is positive. If there are no counted errors or the JSON is unusable, report the command failure using its output.
2. Run `npm run build`. If it fails, stop and report that the build failed, with the relevant errors and file locations shown in its output.
3. Read and follow [Code Review](../code-review/SKILL.md) using the recorded base and head. Show its review result, including any YAGNI recommendations. If it reports convention violations, show them with line links and stop before drafting the PR. If the review cannot run or reports no committed changes, report that result and stop. After a completed review with zero convention violations, continue to the description even when there are YAGNI recommendations.

## Write the description

After all three checks pass, locate the installed `mattpocock-skills:pr` skill in the available skills and follow its `SKILL.md` to draft the PR body. If the skill is unavailable, report the missing dependency and stop.

Use the reviewed diff and actual verification evidence. Follow [Horby's pull request guidelines](../../../AGENTS.md#commits-and-pull-requests) for the summary, issue link when available, checks run, and before-and-after screenshots for visible UI changes. Include a concise PR title.

## Get approval and publish

1. Look up any open PR for the exact source repository and head branch against the destination repository and base branch. Record its title and body if updating. Show the planned action (**Create draft PR** by default, **Create ready-for-review PR** if requested, or **Update PR #number** with its link). Show the repositories, branches, reviewed head SHA, title, and exact proposed Markdown body. Ask for approval using an interactive single-select with two choices, **Схвалено** and **Не схвалено**. Use the same choices in chat if select is unavailable. Wait for an explicit answer.
2. On **Не схвалено**, end the run with the local preview. If the user asks for edits, make them and present the revised draft for approval.
3. On **Схвалено**, verify the local branch tip and refresh the remote base to check both against the recorded SHAs. If either changed, repeat the checks and request approval again. Recheck the matching PR before publishing. Ask again if the action, PR number, destination, proposed title or body, or recorded contents of the PR to update have changed.
4. Push the exact reviewed SHA to the remote source branch with a normal non-force push. Verify the remote source ref points to that SHA. Then use the GitHub connector or `gh` to perform the approved create or update. Verify the PR's head SHA, base branch, title, and body. For a new PR, verify its draft or ready-for-review status as well. Return its URL.
5. If the push succeeded but the PR action failed, report the pushed branch and SHA along with the GitHub error. Before retrying, look up the matching open PR and verify the remote head again. Reuse the existing approval only for the same verified commit, PR action, and content. When GitHub already has the approved result, return its URL instead of creating a duplicate.
