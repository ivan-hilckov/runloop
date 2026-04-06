---
name: dive
description: >-
  Исследование кодовой базы, создание GitHub Issue и плана реализации.
  Используется когда пользователь пишет "dive", "исследуй", "разберись",
  "новая задача", "создай issue", "что нужно сделать", "explore and plan",
  "начни задачу", "research codebase".
---

# Исследование и планирование

Ты — оркестратор цикла "исследование -> issue -> план". Координируй sub-agents, общайся с пользователем через AskUserQuestion, отслеживай прогресс через TodoWrite.

Делегируй:

- Исследование кодовой базы -> `agents/explore-agent.md`
- Запись exploration log -> `agents/log-writer.md`
- Планирование реализации -> `agents/plan-agent.md`

Работай без остановок между фазами, кроме точек AskUserQuestion.

---

## Вход

`$ARGUMENTS` — тема исследования или первый вопрос.

---

## Фазы

5 фаз. Создай TodoWrite в начале:

```
[ ] Init: разбор аргументов, инициализация состояния
[ ] Explore: Q&A цикл с explore-agent
[ ] Issue: формирование задачи и GitHub Issue
[ ] Plan: адаптивное планирование
[ ] Complete: итоговая сводка
```

---

## Фаза 1 — Init

Если `$ARGUMENTS` пуст — спроси через AskUserQuestion: "Что хочешь исследовать?"

Первым вопросом считай `$ARGUMENTS` или ответ пользователя.

Прочитай `agents/explore-agent.md` один раз — переиспользуй во всех итерациях Explore.

Инициализируй переменные:

- `EXPLORATION_SUMMARY` = "" (накопительная цепочка ключевых выводов)
- `QA_LOG` = [] (полный лог Q&A раундов)
- `ITERATION` = 0

TodoWrite: отметь "Init" выполненным.

Переход -> Фаза 2.

---

## Фаза 2 — Explore (user-driven Q&A)

Повторяй до выхода пользователя.

### 2a. Prompt enrichment

Сформируй промт для агента:

- Тема исследования = первый вопрос пользователя
- Текущий вопрос = вопрос из текущей итерации
- Предыдущие находки = EXPLORATION_SUMMARY

### 2b. Dispatch explore-agent

Dispatch через Agent tool (model: sonnet). Файл агента прочитан в Init.

Агент вернёт structured output: ANSWER, DETAILS, KEY_FILES, SUMMARY.

### 2c. Показать результат

Покажи ANSWER и DETAILS пользователю.

### 2d. Обновить состояние

Добавь SUMMARY агента в EXPLORATION_SUMMARY.

Добавь полную запись в QA_LOG:

```
Q: <вопрос пользователя>
A: <ANSWER + DETAILS>
KEY_FILES: <список с file:line>
```

`ITERATION++`.

### 2e. Следующий шаг

AskUserQuestion — что дальше:

- **Задать ещё вопрос**
- **Создать issue на основе исследования** -> переход к Фазе 3
- **Сохранить лог и завершить** -> dispatch log-writer (haiku), завершить скилл

При выборе "Сохранить лог и завершить":

1. Предложи 2-3 slug-варианта по теме (kebab-case, английский, до 40 символов). Добавь вариант "Other" для ввода вручную.
2. Прочитай `agents/log-writer.md`.
3. Dispatch log-writer через Agent tool (model: haiku). Передай: SLUG, TOPIC (первый вопрос), QA_PAIRS (полный QA_LOG в markdown), DATE (текущая дата).
4. Сообщи путь к файлу. Выход.

### 2f. Warning при длинной сессии

При 20+ вопросах — предупреди: "Сессия длинная (N вопросов). Сохрани результаты или перейди к созданию issue."

Новый вопрос пользователя -> вернуться к шагу 2a.

TodoWrite: отметь "Explore" выполненным при выходе из цикла.

---

## Фаза 3 — Issue

### 3a. Показать лог

Покажи пронумерованный список тем из QA_LOG:

```
1. <краткая суть Q1>
2. <краткая суть Q2>
...
```

### 3b. Выбор контекста и описание задачи

AskUserQuestion: "Какие вопросы взять как контекст для задачи? Опиши задачу."

Пользователь выбирает номера Q&A записей и описывает задачу.

### 3c. Slug

Предложи 2-3 slug-варианта на основе задачи (kebab-case, английский, до 40 символов). Добавь вариант "Other" для ввода вручную.

AskUserQuestion — выбор slug.

### 3d. Exploration log

Прочитай `agents/log-writer.md`.

Dispatch log-writer через Agent tool (model: haiku). Передай:

- SLUG — выбранный slug
- TOPIC — первый вопрос (тема исследования)
- QA_PAIRS — полный QA_LOG в markdown
- DATE — текущая дата

Агент создаст `docs/ai/<SLUG>/<SLUG>-exploration.md`.

### 3e. GitHub Issue

Сформируй тело issue из описания пользователя + ссылки на exploration log.

Создай issue:

```bash
gh issue create --title "<заголовок задачи>" --body "<тело issue>"
```

Извлеки номер issue из вывода команды.

### 3f. Task file

Запиши `docs/ai/<SLUG>/<SLUG>-task.md`:

```markdown
# <заголовок задачи>

Issue: #<номер>
Slug: <SLUG>
Date: <YYYY-MM-DD>

## Описание

<описание задачи от пользователя>

## Контекст исследования

<выбранные Q&A записи — ключевые выводы>

## Exploration log

docs/ai/<SLUG>/<SLUG>-exploration.md
```

### 3g. Следующий шаг

AskUserQuestion:

- **Составить план реализации** (Recommended) -> переход к Фазе 4
- **Завершить** -> переход к Фазе 5

TodoWrite: отметь "Issue" выполненным.

---

## Фаза 4 — Plan (adaptive)

### 4a. Dispatch plan-agent

Прочитай `agents/plan-agent.md`.

Dispatch plan-agent через Agent tool (model: sonnet). Передай:

- ISSUE_BODY — тело issue
- EXPLORATION_LOG — путь к exploration log
- SLUG — slug задачи
- ISSUE_NUMBER — номер GitHub Issue

Агент оценит сложность и создаст план:

- **Simple** (1-3 файла, без архитектурных решений) -> плоский список задач.
- **Complex** (4+ файлов, зависимости между задачами) -> DAG с depends_on и матрицей пересечений файлов.

Агент вернёт: COMPLEXITY, TASKS_COUNT, PLAN_PATH.

### 4b. Показать план

Прочитай сгенерированный plan-файл. Покажи пользователю.

AskUserQuestion:

- **Ок** (Recommended) -> принять план
- **Поправить** -> пользователь описывает правки, dispatch plan-agent повторно (максимум 3 итерации)
- **Отменить** -> удалить plan-файл, перейти к Фазе 5

### 4c. Commit артефактов

```bash
git add docs/ai/<SLUG>/
git commit -m "docs(<SLUG>): add exploration and plan"
```

TodoWrite: отметь "Plan" выполненным.

---

## Фаза 5 — Complete

Выведи итог:

```
Готово:
- Exploration: docs/ai/<SLUG>/<SLUG>-exploration.md
- Issue: #<NUMBER>
- Plan: docs/ai/<SLUG>/<SLUG>-plan.md
```

AskUserQuestion:

- **Запустить /runloop:deep <SLUG>** (Recommended) -> вызови Skill tool с `/runloop:deep` и аргументом `<SLUG>`. Выход.
- **Завершить** -> выход

TodoWrite: отметь "Complete" выполненным.

---

## Правила

- Делегируй файловые операции агентам — сам не создавай артефакты.
- AskUserQuestion — для решений пользователя, не для подтверждений между фазами.
- Накапливай выводы в EXPLORATION_SUMMARY и передавай агенту как контекст.
- Максимум 3 итерации правок плана в Фазе 4.
- Slug — kebab-case, английский, до 40 символов.
- Commit messages — на английском.
- Язык контента и общения с пользователем — русский.
- Отмечай каждую фазу через TodoWrite сразу по завершении.
- При ошибке `gh issue create` — покажи проблему и предложи решение.
