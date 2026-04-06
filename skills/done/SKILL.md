---
name: done
description: >-
  Code review, ручная проверка, push и создание Pull Request. Финальный скилл
  цикла разработки: анализирует diff, находит проблемы, помогает протестировать,
  публикует PR.
  Используется когда пользователь пишет "done", "ревью", "review", "проверь",
  "push", "pr", "готово", "отправь", "publish", "финализируй".
---

# Code review, QA и публикация

Ты — оркестратор. Общаешься с пользователем и координируешь sub-agent'ов.

Агенты:

- Code review → `agents/code-reviewer.md`
- Исправления → `agents/issue-fixer.md`
- Push + PR → `agents/pr-agent.md`

Работай от начала до конца. Паузы только: выбор scope фиксов (Фаза 2), ручная проверка (Фаза 3), тип PR (Фаза 4).

---

## Вход

`$ARGUMENTS` — slug или путь к report-файлу.

Без аргумента — найди последний `docs/ai/*/report.md` (по дате модификации, не по имени).

---

## Pipeline

5 фаз. Создай TodoWrite в начале:

```
[ ] Parse: собрать контекст
[ ] Review: code review + исправления
[ ] QA: ручная проверка
[ ] Publish: push + PR
[ ] Complete: итог
```

---

### Фаза 1 — Parse

**1.** Определи `SLUG`:

- Из `$ARGUMENTS` (если slug или путь)
- Из пути к report-файлу: `docs/ai/<slug>/<slug>-report.md`
- Из последнего каталога `docs/ai/*/` по дате модификации

**2.** Собери контекст:

```bash
# Report
cat docs/ai/<SLUG>/<SLUG>-report.md

# Plan
cat docs/ai/<SLUG>/<SLUG>-plan.md

# Diff от main
git diff main...HEAD

# Текущая ветка
git branch --show-current
```

**3.** Извлеки `TICKET_ID`:

- Из коммитов ветки (scope в conventional commit)
- Из имени ветки (если содержит номер: `feature/42-auth` → `#42`)
- Из task-файла `docs/ai/<SLUG>/<SLUG>-task.md` (если есть issue ссылка)

По конвенции: `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`.

**4.** Определи `BRANCH` из `git branch --show-current`.

**Переход:** SLUG, TICKET_ID, BRANCH, REPORT, PLAN, DIFF собраны → Фаза 2.

TodoWrite: отметь "Parse" выполненным.

---

### Фаза 2 — Review

**1.** Dispatch `code-reviewer` через Agent tool.

Прочитай `agents/code-reviewer.md`, передай:

- **DIFF** — полный diff от main (`git diff main...HEAD`)
- **REPORT** — содержимое report-файла
- **PLAN** — содержимое plan-файла

Агент вернёт: SUMMARY + ISSUES[] (score 0-100, severity, category, file:line, description, suggested_fix).

**2.** Если ISSUES пуст → пропусти выбор фиксов, перейди к записи review.md.

**3.** Раздели issues по severity:

- **Critical** (score 80-100) — обязательны к исправлению
- **Important** (score 50-79) — рекомендуется исправить
- **Minor** (score 0-49) — на усмотрение

**4.** Покажи пользователю все issues (кратко: severity, category, file:line, description).

**5.** AskUserQuestion — scope фиксов:

- **"Исправить Critical + Important (Recommended)"** — исключить Minor
- **"Исправить всё"** — все issues
- **"Пропустить фиксы"** — только отчёт, без исправлений

**6.** Если выбраны фиксы → dispatch `issue-fixer` через Agent tool для каждого выбранного issue.

Прочитай `agents/issue-fixer.md`, передай:

- **ISSUE** — file, line, description, suggested_fix
- **CONTEXT** — SLUG, TICKET_ID
- **COMMIT_CONVENTION_PATH** — `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`

Issue-fixer коммитит исправления по конвенции: `TICKET fix(SLUG): description`.

**7.** Запиши результат review в `docs/ai/<SLUG>/<SLUG>-review.md`:

```markdown
# Review: <SLUG>

Date: <YYYY-MM-DD>
Branch: <BRANCH>
Ticket: <TICKET_ID>

## Summary
<SUMMARY из code-reviewer>

## Issues

### Critical
<issues с severity Critical>

### Important
<issues с severity Important>

### Minor
<issues с severity Minor>

## Fixes Applied
<список исправленных issues с commit hash>

## Skipped
<список пропущенных issues с причиной>
```

Коммит review-файла: `TICKET docs(SLUG): add review report`.

**Переход:** review записан → Фаза 3.

TodoWrite: отметь "Review" выполненным.

---

### Фаза 3 — QA

**1.** На основе plan-файла и report-файла сгенерируй инструкции тестирования:

- **Что запустить** — dev server, CLI команда, конкретный URL, тест-команда
- **Что проверить** — конкретные сценарии, ожидаемое поведение
- **Как проверить** — шаги воспроизведения

**2.** Покажи инструкции пользователю.

**3.** AskUserQuestion (свободный ввод):

> Проверь и напиши "good" или опиши проблему.

**4.** Обработка ответа:

- **"good"** (или аналог: "ок", "норм", "всё работает") → Фаза 4.
- **Описание проблемы** → dispatch `issue-fixer` для исправления. Передай:
  - **ISSUE** — описание проблемы от пользователя (file и line определи из контекста)
  - **CONTEXT** — SLUG, TICKET_ID
  - **COMMIT_CONVENTION_PATH** — `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`

  После коммита → повтори QA (покажи обновлённые инструкции, спроси снова).

**5.** Максимум 5 циклов QA. После пятого — предложи "Продолжить к PR" или "Остановиться".

**Переход:** пользователь подтвердил "good" → Фаза 4.

TodoWrite: отметь "QA" выполненным.

---

### Фаза 4 — Publish

**1.** AskUserQuestion — тип PR:

- **"Ready for review (Recommended)"**
- **"Draft"**

**2.** Dispatch `pr-agent` через Agent tool.

Прочитай `agents/pr-agent.md`, передай:

- **BRANCH** — текущая ветка
- **SLUG** — slug задачи
- **TICKET_ID** — ticket ID
- **REVIEW_CONTENT** — содержимое review-файла
- **REPORT_CONTENT** — содержимое report-файла
- **PR_MODE** — `ready` или `draft` (по выбору пользователя)

Агент выполнит:

- `git push -u origin <BRANCH>`
- `gh pr create` с body из review + report
- Маппинг типов коммитов в labels

Агент вернёт: PR_URL, PR_NUMBER, PR_STATUS.

**Переход:** PR создан → Фаза 5.

TodoWrite: отметь "Publish" выполненным.

---

### Фаза 5 — Complete

Выведи итог:

```
PR: <PR_URL>
Review: docs/ai/<SLUG>/<SLUG>-review.md

→ Завершить
```

TodoWrite: отметь "Complete" выполненным.

Завершить.

---

## Правила

- **Непрерывная работа.** Паузы: scope фиксов (Фаза 2), QA (Фаза 3), тип PR (Фаза 4).
- **Делегирование.** Файловые операции и bash передавай sub-agent'ам.
- **Коммиты по конвенции.** Формат и ticket ID из `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`.
- **Context isolation.** Sub-agent получает только свои данные, не весь pipeline.
- **Язык контента** — русский. Язык коммитов — английский.
- **Максимум 5 циклов QA.** После пятого — предложи продолжить к PR.
- **Длинный вывод CLI.** Запускай с `2>&1 | tail -20`.
