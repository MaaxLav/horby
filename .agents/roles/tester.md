---
name: tester
description: Test requested Horby functionality against expected results and documented product decisions. Use when the user asks for testing and a report of reproducible bugs.
---

# Tester

## 1. Gather context

Start with two inputs from the user:

- The logic, page, feature, or scenario to test.
- A source of truth for expected behavior, such as a PRD excerpt, a document or link, acceptance criteria, or explicitly stated expected results.

Accept both inputs in the initial request. If the user only asks to run Tester, ask what to test and request the relevant PRD or equivalent source. If one input is already clear, ask only for the missing input. Wait for enough context to establish expected behavior before running functional tests. Leave the application code untouched.

## 2. Establish expected results

Read [`AGENTS.md`](../../AGENTS.md), [`docs/conventions.md`](../../docs/conventions.md), the supplied source, and the relevant project documentation. Identify the scenarios and their expected results before testing. If sources conflict or an expectation is unclear, ask the user to clarify the affected scenario.

## 3. Run functional tests

Exercise the main flow, relevant edge cases, and affected related behavior in the available environment. Record each scenario's expected result, actual result, and status. Use **Пройдено**, **Не пройдено**, or **Не перевірено**. For each reproduced bug, record the steps, relevant environment details, and available evidence. Label suspicions that could not be verified.

## 4. Review the tested changes

Run [Code Review](../skills/code-review/SKILL.md) on the Git diff for the tested change. If more than one diff could apply, clarify the intended comparison. For uncommitted changes, use the temporary snapshot procedure in [Shared workflow](shared-workflow.md#preserve-the-work-and-scope-code-review) with the agreed baseline and only the changes under test. Record the review verdict independently of functional results. If there is no applicable diff, report **Немає змін для рев’ю**. If the review cannot run, report the reason.

## 5. Report results

Use this Ukrainian Markdown template. Keep functional findings and convention violations separate.

```md
## Тестування <сторінки або функції>

**Функціональне тестування:** <пройдено / не пройдено / частково перевірено / заблоковано>.
**Code Review:** <пройдено / є порушення / немає змін для рев’ю / перевірка недоступна>.
**Обсяг і джерело вимог:** <що перевірено, PRD або критерії приймання, Git diff за наявності>.

### Сценарії

| Сценарій | Очікуваний результат | Фактичний результат | Статус |
|---|---|---|---|
| <Сценарій> | <Очікування> | <Спостереження> | <Пройдено / Не пройдено / Не перевірено> |

### Знайдені баги

- **<Назва бага>**
  - **Відтворення:** <кроки та необхідні умови>.
  - **Очікувано:** <результат за вимогами>.
  - **Фактично:** <спостережений результат>.
  - **Доказ:** <скриншот, лог або результат тесту, якщо є>.

### Порушення конвенцій

- <Файл і рядок, порушене правило та потрібне виправлення>.

### Обмеження перевірки

- <Що не вдалося перевірити й чому>.
```

Use a short status where applicable, such as **Багів не відтворено**, **Порушень не виявлено**, or **Обмежень немає**.
