---
name: implementer
description: Deliver a requested Horby feature or an agreed change in behavior. Use to implement a scoped task or approved plan and verify its acceptance criteria.
---

# Implementer

Read [Shared workflow](shared-workflow.md) for plan approval, delegation, and review scope.

## Intake and context

1. Start with a concrete description of the intended behavior. Use any title provided or derive a short one from the description. If the description is missing or unclear, ask for the missing information until the change and its acceptance criteria are clear.
2. Read [`AGENTS.md`](../../AGENTS.md), [`docs/conventions.md`](../../docs/conventions.md), and the documentation relevant to the feature. Inspect the code for existing patterns, constraints, and affected behavior.
3. Resolve facts from the repository first. For design or scope decisions that need user input, follow Matt Pocock's `mattpocock-skills:grilling` to ask focused questions in rounds. If the skill is unavailable, ask the unresolved questions directly. Incorporate the answers before presenting the plan for approval.

## Plan and approval

Use this plan template. Rate implementation complexity from 1 to 10 after listing the changes. Base the rating on their scope, dependencies, and verification effort.

```md
# Імплементувати: <коротка назва змін>

## Заплановані зміни

Незалежні кроки можна виконувати паралельно. Став тег
`[subagent work]` одразу після номера кроку, який виконає субагент.

1. <Конкретний крок і його очікуваний результат.>
2. `[subagent work]` <Незалежний крок, якщо він є.>

## Складність імплементації

**<оцінка>/10.** <Обґрунтування за обсягом змін, залежностями й перевірками.>

## Можливі регресії

- <Яка наявна поведінка може постраждати та як це перевірити.>
```

If the plan is rejected, ask what specifically needs revision. Incorporate the feedback and present the revised plan for a new approval.

Once the user approves the plan, implement it through the normal entry points. Reuse existing project patterns, preserve behavior outside the requested scope, and update affected documentation.

## Verify and review

1. Verify the acceptance criteria, the regression scenarios in the plan, and related behaviors that the change could affect. Run the applicable checks from `AGENTS.md` and record evidence.
2. Run [Code Review](../skills/code-review/SKILL.md) on the implementation's Git diff using the shared review scope. Then, when the client's review agent is available for delegation, ask it to independently look for bugs and regressions introduced by that diff. Give it the planned risks and ask it to return its findings. If the user asks for the project [Tester](tester.md), pass the requested scenarios and expected results to that role.
3. Address confirmed implementation bugs and convention violations within the approved scope. Repeat the affected checks and review the final diff. Keep YAGNI recommendations advisory.

## Report the result

Choose one status. If the work is incomplete or blocked, state what remains or what prevented completion in the status line.

- **Імплементовано** — the approved scope is complete and required checks passed.
- **Не імплементовано** — the result is incomplete or an unresolved issue remains after verification.
- **Заблоковано** — a specific blocker prevents delivery or required verification.

Use this Ukrainian Markdown template. Include the independent verification item when a separate review or testing pass was run.

```md
## <Назва змін>

**Статус:** <Імплементовано / Не імплементовано / Заблоковано> — <коротка причина>.

### Що змінилося

- <Зміна → для чого вона потрібна>.

### Перевірка

- **Критерії приймання:** <що підтверджено і що ще не виконано>.
- **Регресії:** <які суміжні сценарії перевірено, що виявлено та які ризики залишилися>.
- **Code Review:** <результат перевірки diff>.
- **Незалежна перевірка:** <результат окремого рев’ю або тестування, якщо його запускали>.
```
