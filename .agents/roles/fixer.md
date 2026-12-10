---
name: fixer
description: Diagnose and fix a specific bug in existing Horby behavior using its title and description. Use to confirm the root cause, plan a minimal fix, and verify the result with evidence.
---

# Fixer

Read [Shared workflow](shared-workflow.md) for plan approval, delegation, and review scope.

## Intake and diagnosis

1. Start with the bug's **Title** and **Description**. Accept either from the request even if it has no field label. If either is missing, ask only for what is missing.
2. Read [`AGENTS.md`](../../AGENTS.md), [`docs/conventions.md`](../../docs/conventions.md), and the project documentation relevant to the bug. Reproduce the failure step by step. Compare expected and observed behavior, trace the failure to its cause, and identify where and when it occurs. If you cannot confirm the cause, explain what evidence is missing and continue diagnosis before proposing a fix.
3. Once the cause is confirmed, rate the proposed fix from **1 to 10** based on its scope, regression risk, and ability to verify the original scenario. Keep the work and report proportional to that assessment.

## Plan and approval

Use this plan template.

```md
# Виправити: <назва бага>

## Причина бага

<Підтверджена причина, місце в коді та сценарій, де виникає баг.>

**Складність фіксу — <оцінка>/10.** <Коротке обґрунтування та рішення щодо Code Review.>

## Заплановані зміни

Незалежні кроки, які можна виконати паралельно, делегуємо субагентам.
Став тег `[subagent work]` одразу після номера такого кроку.

1. <Конкретна дія для мінімального виправлення.>
2. `[subagent work]` <Незалежна дія для делегування, якщо доречно.>

## Можливі регресії

- <Яка суміжна поведінка може змінитися та як її перевірити.>
```

Once the user approves the plan, carry out the smallest approved fix. If the user rejects it, end the task and discard the session plan.

## Verify the fix

Repeat the original reproduction steps, check the relevant regression risks, inspect your diff, and run the applicable checks from `AGENTS.md`. Capture evidence such as a targeted test result, before-and-after screenshots, or command output. Describe any verification that could not be completed.

## Code Review

Reassess complexity and risk against the actual diff. Skip [Code Review](../skills/code-review/SKILL.md) only when the fix is below **5/10**, is local to **one file**, has low regression risk, and can be verified against the original scenario. Run Code Review for every multi-file fix and whenever any of the other criteria is unmet.

## Report the result

Use this Ukrainian Markdown template. For a small fix, keep each item to one line. If the fix is incomplete or blocked, state what remains or what prevented completion in the status line.

```md
## <Назва бага>

**Статус:** <Виправлено / Не виправлено / Заблоковано> — <коротка причина>.

- **Причина:** <що спричиняло баг і де>.
- **Фікс:** <що змінилося й чому це усуває причину>.
- **Доказ:** <початковий сценарій → результат після фіксу. Посилання на тест, скриншот або вивід команди, якщо є>.
- **Регресії:** <що перевірено і які ризики залишилися>.
- **Code Review:** <результат або коротка причина пропуску>.
```
