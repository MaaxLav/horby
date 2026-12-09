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

1. Inspect the staged and unstaged changes with `git status --short`. Summarize what is available and ask which changes to commit using a single-select prompt. Offer **Staged only**, **Staged and unstaged**, and **Custom scope**. In Codex, use the interactive user-input tool with the first two choices and its built-in free-text option for the custom scope. If a select is unavailable, offer the same choices in chat. Wait for the user's selection or custom instructions.
2. Record `HEAD` and the current index. Prepare and review the candidate tree for the selected scope. Use `GIT_INDEX_FILE` for any preview that requires staging, leaving the real index and working tree alone. Set it only for the Git commands that should use a temporary index:
   - **Staged only** — use the existing index tree as it is.
   - **Staged and unstaged** — preview `git add -A` from the repository root in a temporary copy of the index, including non-ignored untracked files.
   - **Custom scope** — start a temporary index at the recorded `HEAD`. Take each selected file or hunk from the staged or working-tree version chosen by the user. Prepare and verify how to preserve staged changes outside the selection before committing. See **Preserve unrelated staging**.
   - If the candidate diff is empty, tell the user and stop before running lint or changing the real index.
3. Use the current checkout only when the lint inputs match the candidate tree, including configuration and dependency manifests, with no extra files that Oxlint would check. Otherwise, materialize the candidate with `git checkout-index --all --prefix=<directory>/` from its index and install dependencies from its lockfile as needed. Run `npm run --silent lint -- --format=json` once from the candidate's root. Capture stdout and stderr separately and record the exit code. Continue on exit code 0, including a warnings-only run. On a nonzero exit, stop and parse Oxlint's JSON from stdout. Count the entries in `diagnostics` whose `severity` is `error` and report that exact count if it is positive. If stdout has no usable JSON or the count is zero, report the command failure.
4. Draft and validate a message for the checked diff. Resolve the active hook with `git rev-parse --git-path hooks/commit-msg`. Verify it points to Horby's installed hook and Husky is enabled. Use the repository's hook setup from the [commit message conventions](../../../docs/conventions.md#commit-messages) if installation is needed.
5. Confirm that `HEAD`, the real index, and the selected contents still match the recorded inputs. Recheck the candidate if they changed. For **Staged and unstaged**, run `git add -A` in the real index and confirm its tree matches the checked tree. Run `git commit` with hooks enabled, using the real index for the two standard scopes and the verified candidate index for **Custom scope**.
6. If the `commit-msg` hook rejects the message, correct it using the hook output, validate the revised text again, and retry with hooks enabled against the same checked tree. If the retry fails, report the cause.
7. Verify the new commit's tree and complete any custom staging reconciliation. On success, return only the commit subject followed by ✅, for example `fix(cart): preserve quantities ✅`.

### Preserve unrelated staging

Before a custom commit, prepare a second temporary index containing the candidate tree plus the staged changes outside the selection. Verify the staged remainder against the approved scope. Generate a patch with `git diff --binary --full-index` from the original index tree to this reconciled tree, limited to the selected paths. Check a nonempty patch against the real index with `git apply --cached --check`. If the selection and the staged remainder cannot be separated reliably, report the overlap before committing.

After the candidate commit succeeds, apply the checked patch if it is nonempty to the real index with `git apply --cached` so the remaining changes stay staged and working files stay in place. If the real index changed or reconciliation fails after a commit, report the commit and the staging problem. Retry reconciliation only after verifying the new index state.
