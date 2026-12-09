---
name: commit
description: >-
  Use this skill when asked to suggest or write a Conventional Commit message
  for Horby changes, or to create a local Git commit, including requests to
  commit only staged changes or specific files.
---

# Commit

Follow Horby's [commit message conventions](../../../docs/conventions.md#commit-messages). Validate the exact text of every new or revised message by piping it to `npm run --silent commitlint` from the repository root. Correct any reported message violations and validate again.

## Write a commit message

Inspect the changes the user wants described. Draft a message for those changes and return only the validated message.

## Create a commit

Before asking about scope, check for an active merge, rebase, cherry-pick, revert, or `git am`. Resolve state paths with `git rev-parse --git-path` and check `MERGE_HEAD`, `rebase-merge`, `rebase-apply`, `CHERRY_PICK_HEAD`, `REVERT_HEAD`, and `sequencer`. Check for unmerged index entries with `git ls-files --unmerged`. If an operation is active or unmerged entries remain, report the state and stop the ordinary commit flow. Check the operation state again before staging or committing, including when retrying a rejected message.

1. Before deciding the scope, record `HEAD` and copy the real index. Record the staged tree from that copy and the full tree by previewing `git add -A` from the repository root in a separate temporary copy, including non-ignored untracked files. Use `GIT_INDEX_FILE` only for Git commands that need a temporary index. Compare `HEAD` with the staged tree for staged changes and the staged tree with the full tree for unstaged changes. Honor any explicit scope. For a general commit request, use these defaults.
   - **Only unstaged changes** — use **Staged and unstaged** automatically.
   - **Only staged changes** — use **Staged only** automatically.
   - **Both staged and unstaged changes** — summarize both sets and offer **Staged only**, **Staged and unstaged**, and **Custom scope**. In Codex, use the interactive user-input tool with the first two choices and its built-in free-text option for custom scope. Offer the same choices in chat if a select is unavailable. Wait for the user's selection or custom instructions.
   - **No changes** — tell the user and stop before running lint or changing the real index.
2. Once the scope is known, compare the recorded parent and candidate with the current inputs for that scope:
   - **Staged only** — compare only the staged trees.
   - **Staged and unstaged** — compare the full trees using the same temporary-index preview.
   - **Custom scope** — build the candidate in a temporary index starting at the recorded `HEAD`. Take each selected file or hunk from the recorded staged or full tree as instructed. If the source is ambiguous, ask which version to use. Compare the same selected content with its current version. See **Preserve unrelated staging**.
   - If the parent or selected contents changed, or a selected path or hunk cannot be matched to the snapshot, take a new snapshot. Show the changes and wait for a new selection if the user selected the earlier candidate. For an automatic scope, apply step 1 to the new snapshot. If the verified candidate diff is empty, tell the user and stop before running lint or changing the real index. After a match, record the verified current index for the final check and any custom staging reconciliation.
3. Use the current checkout only when the lint inputs match the candidate tree, including configuration and dependency manifests, with no extra files that Oxlint would check. Otherwise, materialize the candidate with `git checkout-index --all --prefix=<directory>/` from its index and install dependencies from its lockfile as needed. Run `npm run --silent lint -- --format=json` once from the candidate's root. Capture stdout and stderr separately and record the exit code. Continue on exit code 0, including a warnings-only run. On a nonzero exit, stop and parse Oxlint's JSON from stdout. Count the entries in `diagnostics` whose `severity` is `error` and report that exact count if it is positive. If stdout has no usable JSON or the count is zero, report the command failure.
4. Draft and validate a message for the checked diff. Resolve the active hook with `git rev-parse --git-path hooks/commit-msg`. Verify it points to Horby's installed hook and Husky is enabled. Use the repository's hook setup from the [commit message conventions](../../../docs/conventions.md#commit-messages) if installation is needed.
5. Before staging or committing, confirm `HEAD`, the real index, and the selected contents still match the recorded inputs. If any recorded input differs, apply step 2 and rerun lint for the verified candidate. For **Staged and unstaged**, run `git add -A` in the real index and confirm its tree still matches the checked tree and `HEAD` still matches the recorded parent. Commit only when the tree and parent match. Keep hooks enabled and use the real index for the two standard scopes or the verified candidate index for **Custom scope**.
6. If the `commit-msg` hook rejects the message, correct it using the hook output, validate the revised text again, and retry with hooks enabled after confirming the same checked tree and parent. If the run fails, report the cause. For **Staged and unstaged**, after `git add -A` succeeds, leave the real index in place on failure. Inspect it and report whether the approved changes remain staged. If `HEAD` or the index differs from what the workflow expected, report the observed state.
7. Verify the new commit's tree and complete any custom staging reconciliation. On success, return only the commit subject followed by ✅, for example `fix(cart): preserve quantities ✅`.

### Preserve unrelated staging

Before a custom commit, prepare a second temporary index containing the candidate tree plus the staged changes outside the selection. Verify the staged remainder against the approved scope. Generate a patch with `git diff --binary --full-index` from the original index tree to this reconciled tree, limited to the selected paths. Check a nonempty patch against the real index with `git apply --cached --check`. If the selection and the staged remainder cannot be separated reliably, report the overlap before committing.

After the candidate commit succeeds, apply the checked patch if it is nonempty to the real index with `git apply --cached` so the remaining changes stay staged and working files stay in place. If the real index changed or reconciliation fails after a commit, report the commit and the staging problem. Retry reconciliation only after verifying the new index state.
