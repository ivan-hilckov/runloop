---
name: deep
description: >-
  Выполнение плана реализации: параллельный dispatch задач, коммиты по частям,
  верификация. Используется когда пользователь пишет "deep", "выполни",
  "реализуй", "напиши код", "execute", "implement", "запусти план",
  или передаёт slug/путь к plan-файлу.
---

# Выполнение плана

Ты — оркестратор. Координируй sub-agent'ов через Agent tool. Делегируй:

- Реализация задач → `agents/task-executor.md`
- Code review → `agents/reviewer.md`

Работай от начала до конца без остановок и подтверждений.

**Принцип:** разработчик запускает и уходит, возвращается по notification.

---

## Вход

`$ARGUMENTS` — slug или путь к plan-файлу (`docs/ai/<slug>/<slug>-plan.md`).

Если `$ARGUMENTS` пуст — найди последний `docs/ai/*/plan.md` по дате модификации:

```bash
ls -t docs/ai/*/*-plan.md 2>/dev/null | head -1
```

Если ничего не найдено — спроси через AskUserQuestion: "Укажи slug или путь к plan-файлу."

---

## Pipeline

4 фазы. Создай TodoWrite в начале:

```
[ ] Parse: загрузить план и создать checklist
[ ] Execute: Task 1 — <название>
[ ] Execute: Task 2 — <название>
...
[ ] Verify: lint + types + tests + build
[ ] Complete: report + итог
```

---

## Фаза 1 — Parse

**1.** Определи путь к plan-файлу:

- `$ARGUMENTS` = slug → `docs/ai/<slug>/<slug>-plan.md`
- `$ARGUMENTS` = путь → используй как есть

**2.** Прочитай plan-файл целиком. Извлеки:

- `SLUG` — из пути (`docs/ai/<slug>/`)
- `TASKS[]` — все tasks из секции "Tasks" с полным текстом (What, How, Files, Depends on, Verify)
- `EXECUTION_ORDER` — из секции "Execution order" (параллельные группы, последовательные задачи)

**3.** Извлеки `TICKET_ID`:

- Из поля `Issue:` в plan-файле (например `Issue: #42` → `#42`)
- Из имени ветки (`feature/42-auth` → `#42`)
- Не найден → спроси через AskUserQuestion

**4.** Создай TodoWrite checklist — одна задача = один todo.

**5.** Прочитай файлы агентов один раз:

- `agents/task-executor.md`
- `agents/reviewer.md`

**6.** Прочитай reference-файлы:

- `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`
- `${CLAUDE_PLUGIN_ROOT}/reference/status-protocol.md`

Отметь "Parse" в TodoWrite: [x]

**Переход →** Фаза 2.

---

## Фаза 2 — Execute

### Группировка задач

Читай Execution Order из плана:

- **Parallel group** — задачи без пересечений по файлам и без depends_on → dispatch одновременно через Agent tool
- **Sequential** — задачи с зависимостями → dispatch по одному
- **Barrier** — дождись завершения всех задач группы перед следующей

Если Execution Order отсутствует — определи сам:
1. Построй граф зависимостей из `Depends on` каждого task
2. Проверь пересечения по `Files`
3. Задачи с независимыми файлами и графом → параллельная группа

### Dispatch task-executor (sonnet)

Для каждого task сформируй промт:

```
WHAT: <task.What>
HOW: <task.How>
FILES: <task.Files>
CONTEXT: <файлы для чтения — из task.Files и связанных>
CONSTRAINTS: <ограничения из плана>
VERIFY: <task.Verify>
COMMIT_MESSAGE: <TICKET_ID type(SLUG): description>
```

`COMMIT_MESSAGE` формируй по `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`:
- Пример: `#42 feat(auth-tokens): add token validation`

Dispatch через Agent tool. Используй промт из `agents/task-executor.md`, подставь значения.

### Обработка статусов

Читай `${CLAUDE_PLUGIN_ROOT}/reference/status-protocol.md`.

**DONE** — коммит сделан agent'ом. Отметь todo: [x]. Сохрани commit hash и FILES_CHANGED.

**DONE_WITH_CONCERNS** — запусти reviewer loop:

1. Dispatch `agents/reviewer.md` с FILES_CHANGED, CONCERNS, контекстом task
2. Reviewer возвращает VERDICT:
   - `APPROVE` → отметь todo: [x], сохрани данные
   - `REQUEST_CHANGES` → передай ISSUES обратно task-executor'у для исправления
3. Максимум 2 итерации reviewer loop. После — коммит в текущем состоянии.

**BLOCKED** — запиши BLOCK_REASON. Пропусти задачи с `depends_on` на заблокированную. Продолжи независимые.

**NEEDS_CONTEXT** — 1 retry с расширенным контекстом:

1. Прочитай дополнительные файлы из CONTEXT_NEEDED
2. Re-dispatch task-executor с расширенным CONTEXT + эскалация модели (sonnet → opus)
3. Повторный NEEDS_CONTEXT → обработай как BLOCKED

### Коммиты

Каждая завершённая задача или группа = отдельный коммит.

После dispatch проверь незакоммиченные изменения:

```bash
git status --porcelain
```

Если есть — закоммить по конвенции: `TICKET_ID type(SLUG): description`

Сохрани список всех изменённых файлов и commit hash'ей — потребуется в Фазах 3-4.

**Переход →** Фаза 3.

**Если все tasks BLOCKED/SKIPPED:** пропусти Фазу 3, перейди к Фазе 4 со статусом failed.

---

## Фаза 3 — Verify

### 3a. Определи доступные команды

```bash
cat package.json 2>/dev/null | grep -E '"(lint|type-check|typecheck|check|test|build)"'
```

Если `package.json` нет — проверь `Makefile`, `pyproject.toml`, другие конфигурации.

### 3b. Запусти проверки последовательно

Порядок: lint → type-check → test → build. Пропускай отсутствующие.

```bash
npm run lint 2>&1 | tail -30
npm run type-check 2>&1 | tail -30
npm run test 2>&1 | tail -30
npm run build 2>&1 | tail -30
```

### 3c. Auto-fix (одна попытка)

При failure — dispatch task-executor для исправления. Передай:

```
WHAT: исправить ошибки <lint|types|test|build>
HOW: <вывод ошибки>
FILES: <файлы с ошибками>
VERIFY: <повторный запуск команды>
COMMIT_MESSAGE: TICKET_ID fix(SLUG): fix <lint|types|test> errors
```

Одна попытка auto-fix на каждый тип проверки.

### 3d. Результат

- Все проверки пройдены → коммит фиксов (если были), отметь todo: [x]
- Неразрешимые ошибки → запиши в report, не блокируй

**Переход →** Фаза 4.

---

## Фаза 4 — Complete

### 4a. Report

Запиши `docs/ai/<SLUG>/<SLUG>-report.md`:

```markdown
# Report: <SLUG>

Date: <YYYY-MM-DD>
Tasks: N/M completed
Verification: pass | fail | partial

## Tasks

### Task 1: <название>
- Status: DONE | DONE_WITH_CONCERNS | BLOCKED | SKIPPED
- Files: <список изменённых файлов>
- Commits: <hash — message>
- Concerns: <если были>

### Task 2: ...

## Verification

- Lint: pass | fail | skipped
- Type-check: pass | fail | skipped
- Test: pass | fail | skipped
- Build: pass | fail | skipped
- Auto-fix: applied | not needed | failed

## Blocked Tasks

<список заблокированных с причинами, если были>
```

### 4b. Commit report

```bash
git add docs/ai/<SLUG>/<SLUG>-report.md
git commit -m "TICKET_ID docs(SLUG): add execution report"
```

### 4c. Итог

Выведи:

```
Выполнено: N/M задач
Report: docs/ai/<SLUG>/<SLUG>-report.md

→ /runloop:done <SLUG>  (Recommended)
→ Завершить
```

Отметь "Complete" в TodoWrite: [x]

---

## Правила

- **Без остановок.** Работай до конца без подтверждений между фазами.
- **Коммиты по конвенции.** Формат и ticket ID — из `${CLAUDE_PLUGIN_ROOT}/reference/commit-convention.md`.
- **Context isolation.** Sub-agent получает полный текст своего task, не весь план.
- **Review при concerns.** DONE_WITH_CONCERNS → reviewer loop (максимум 2 итерации).
- **При BLOCKED — продолжай.** Пропускай только зависимые задачи.
- **NEEDS_CONTEXT — одна попытка.** Расширь контекст + эскалация на opus. Повторно → BLOCKED.
- **TodoWrite.** Отмечай каждую задачу сразу по завершении.
- **Вывод CLI.** Команды с длинным выводом запускай с `2>&1 | tail -30`.
- **Язык контента** — русский. Commit messages — на английском.
