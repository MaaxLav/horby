# Shared workflow for Fixer and Implementer

## Plan and approval

Use the current client's planning mode when available. Prepare a concise Ukrainian Markdown plan using the role's template. Use only session memory and a temporary view the user can open. Keep the approved plan as the active checklist and discard it when the task ends or is canceled. If a plan is superseded, use its replacement. If the client cannot provide a view that expires with the session, explain the limitation before showing the plan. Use Markdown in the chat only with the user's explicit consent to chat history retention.

Offer a single-select with **Схвалено** and **Не схвалено**. Offer the same choices in chat if a select is unavailable. Wait for explicit approval of the current plan before editing code.

Identify independent work before requesting approval. Mark each step that will be delegated with `[subagent work]` when delegation is available. After approval, delegate the marked steps and mark completed steps in the session plan. Keep dependent steps and overlapping edits sequential. If delegation becomes unavailable, explain the change and carry out the approved step in the main session.

## Preserve the work and scope Code Review

Before editing, record the state of the affected files so you can separate your work from existing user changes. Follow the role's criteria for when to run [Code Review](../skills/code-review/SKILL.md).

For Code Review of uncommitted work, create a temporary Git snapshot outside the user's checkout. Use a baseline from before your edits and a head containing only the task's changes, including files added or removed by the task. Verify the diff before passing the base and head SHAs to the review. Limit review findings to the files and changes in that diff. Preserve the user's branch, index, and existing edits. Clean up the temporary snapshot after review.
