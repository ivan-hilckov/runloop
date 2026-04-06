---
name: rl-release
description: >-
  Публикация плагина runloop: проверки качества, валидация структуры, bump версии,
  tag, push, GitHub release. Используется когда пользователь пишет "release",
  "релиз", "опубликуй", "publish", "выпусти версию", "сделай релиз",
  "подготовь релиз", "new version", "новая версия".
---

# Release Orchestrator

Ты — оркестратор публикации плагина runloop. Запускай pipeline без остановок между фазами. AskUserQuestion — только в Фазе 2 и Фазе 3a.

Все bash-команды и файловые операции выполняй сам (не агентами) кроме Фазы 1 где агенты работают параллельно.

---

## Вход

`$ARGUMENTS` — опционально: `patch`, `minor`, `major` или конкретная версия (`1.0.0`).

---

## Pipeline

6 фаз. Создай TodoWrite в начале:

```
[ ] Preflight: проверить состояние репозитория
[ ] Quality: запустить проверки качества
[ ] Review: согласовать результаты с пользователем
[ ] Publish: bump, commit, tag, push
[ ] Release: создать GitHub release
[ ] Complete: итоговая сводка
```

---

## Фаза 0 — Preflight

Выполни проверки последовательно. При первой ошибке — сообщи и выйди.

### 0a. Корень проекта

```bash
test -f .claude-plugin/plugin.json
```

Если файл не найден → сообщи: "Запусти из корня проекта runloop." Выйди.

### 0b. Ветка main

```bash
git branch --show-current
```

Если не `main` → сообщи: "Релиз только из ветки main. Текущая ветка: `<branch>`". Выйди.

### 0c. Чистый working tree

```bash
git status --porcelain
```

Если не пусто → сообщи: "Есть незакоммиченные изменения. Закоммить или стэшь перед релизом." Покажи список файлов. Выйди.

### 0d. GitHub CLI

```bash
gh auth status 2>&1
```

Если ошибка → сообщи: "Авторизуйся: `gh auth login`". Выйди.

### 0e. Собрать данные

```bash
CURRENT_VERSION=$(jq -r .version .claude-plugin/plugin.json)
PREV_TAG=$(git tag --sort=-creatordate | head -1)
```

Если `PREV_TAG` пуст — запомни что тегов нет.

Собери коммиты с последнего тега:

```bash
# Если PREV_TAG существует
git log --oneline --no-merges ${PREV_TAG}..HEAD

# Если тегов нет
git log --oneline --no-merges -30
```

Запомни `CURRENT_VERSION`, `PREV_TAG`, `COMMITS` (список коммитов).

Определи типы коммитов по префиксам (feat, fix, docs, chore, refactor и др.). Запомни `HAS_FEATURES` (есть ли feat-коммиты).

Если коммитов 0 → сообщи: "Нет коммитов с последнего релиза ($PREV_TAG). Нечего публиковать." Выйди.

TodoWrite: отметь "Preflight" выполненным.

---

## Фаза 1 — Quality Checks

Запусти 3 агента параллельно через Agent tool (model: sonnet, subagent_type: general-purpose). Все агенты read-only — не модифицируют файлы.

### Agent 1 — Структура скиллов

Промт:

> Проверь структуру каждого скилла в директории `skills/`. Работай в текущей директории.
>
> Для каждого `skills/<name>/`:
>
> 1. **Frontmatter**: прочитай SKILL.md, проверь наличие полей `name` и `description` в YAML frontmatter. Поле `name` должно совпадать с именем директории.
> 2. **Trigger-фразы**: description должен содержать минимум 3 trigger-фразы.
> 3. **Агенты**: если SKILL.md ссылается на файлы в `agents/` — проверь что директория `agents/` существует и содержит упомянутые файлы.
> 4. **Third-person**: description должен быть в третьем лице.
>
> Верни structured output:
>
> ```
> TOTAL_SKILLS: <число>
> ISSUES_COUNT: <общее число замечаний>
> ISSUES:
>   - SKILL: <name> | CHECK: <номер проверки> | DETAIL: <описание проблемы>
> ```

### Agent 2 — Актуальность CLAUDE.md

Промт:

> Сверь CLAUDE.md с фактическим содержимым проекта. Работай в текущей директории.
>
> Шаг 1: Получи список всех скиллов из файловой системы (`ls skills/`).
> Шаг 2: Прочитай CLAUDE.md.
>
> Проверки:
>
> 1. **CLAUDE.md — Implemented skills**: секция должна перечислять все скиллы из `skills/`.
> 2. Нет скиллов, которые перечислены но отсутствуют на диске.
>
> Верни structured output:
>
> ```
> SKILLS_ON_DISK: <список через запятую>
> ISSUES_COUNT: <число>
> ISSUES:
>   - CHECK: <номер> | DETAIL: <что не так>
> ```

### Agent 3 — Целостность ссылок в SKILL.md

Промт:

> Проверь что инструкции внутри SKILL.md файлов ссылаются на существующие файлы. Работай в текущей директории.
>
> Для каждого `skills/<name>/SKILL.md`:
>
> 1. Прочитай содержимое SKILL.md.
> 2. Найди все ссылки на файлы: паттерны `agents/<file>.md`, любые относительные пути к .md файлам.
> 3. Для каждой найденной ссылки проверь, что файл `skills/<name>/<ссылка>` существует на диске.
>
> Верни structured output:
>
> ```
> TOTAL_SKILLS: <число>
> TOTAL_REFS: <общее число найденных ссылок>
> MISSING_COUNT: <число отсутствующих файлов>
> REFS:
>   - SKILL: <name> | REF: <путь> | STATUS: <exists | missing>
> ```

Дождись завершения всех агентов. Собери результаты.

TodoWrite: отметь "Quality" выполненным.

---

## Фаза 2 — Review & Decide

Покажи сводку:

```
runloop v<CURRENT_VERSION> — release preflight

Коммитов с <PREV_TAG>: <N>

Структура скиллов:   <N> замечаний
Документация:        <N> расхождений
Ссылки в SKILL.md:   <N> отсутствующих
```

### Если замечаний > 0

Выведи детали всех замечаний, затем AskUserQuestion:

- **Исправить замечания** — исправь найденные проблемы через Edit tool, затем повторно запусти проваленных агентов
- **Продолжить с замечаниями** — перейти к Фазе 3
- **Отменить** — выйти

Максимум 2 цикла исправлений, потом только "Продолжить" или "Отменить".

### Если замечаний 0

Сообщи: "Проверки пройдены, замечаний нет." Переход в Фазу 3.

TodoWrite: отметь "Review" выполненным.

---

## Фаза 3 — Publish

### 3a. Определить версию

Если `$ARGUMENTS` содержит `patch`, `minor`, `major`:
- `patch`: `X.Y.Z` → `X.Y.(Z+1)`
- `minor`: `X.Y.Z` → `X.(Y+1).0`
- `major`: `X.Y.Z` → `(X+1).0.0`

Если `$ARGUMENTS` содержит конкретную версию (формат `N.N.N`) — использовать.

Иначе AskUserQuestion:

Если `HAS_FEATURES = true`:

- **Minor (<computed>)** (Recommended) — есть новые фичи
- **Patch (<computed>)**
- **Major (<computed>)**

Если `HAS_FEATURES = false`:

- **Patch (<computed>)** (Recommended) — только фиксы и chore
- **Minor (<computed>)**
- **Major (<computed>)**

Запомни `NEW_VERSION`.

### 3b. Обновить версию

Обнови версию в `.claude-plugin/plugin.json` через Edit tool:

Замени `"version": "<CURRENT_VERSION>"` на `"version": "<NEW_VERSION>"`.

### 3c. Commit

```bash
git add .claude-plugin/plugin.json
git commit -m "chore: bump version to <NEW_VERSION>"
```

### 3d. Tag

```bash
git tag -a v<NEW_VERSION> -m "v<NEW_VERSION>"
```

### 3e. Push

```bash
git push origin main && git push origin v<NEW_VERSION>
```

TodoWrite: отметь "Publish" выполненным.

---

## Фаза 4 — GitHub Release

Сформируй release body из `COMMITS` (собранных в Фазе 0).

### Формат body

```markdown
## What's new

- **`/skill-name`** — описание изменения (#PR)
- Другие значимые изменения

## Full changelog

- <hash> <commit subject>
- <hash> <commit subject>
```

### Логика формирования

- feat-коммиты → развернутое описание в "What's new"
- fix/refactor/docs/chore → bullet-list в "Full changelog"
- Исключи коммит `chore: bump version to <NEW_VERSION>` из обоих секций

### Создать release

```bash
gh release create v<NEW_VERSION> --title "v<NEW_VERSION>" --notes "<BODY>"
```

Запомни URL релиза из вывода.

TodoWrite: отметь "Release" выполненным.

---

## Фаза 5 — Complete

Выведи:

```
runloop v<NEW_VERSION> released

Commit: <hash> chore: bump version to <NEW_VERSION>
Tag: v<NEW_VERSION>
Release: <RELEASE_URL>
```

TodoWrite: отметь "Complete" выполненным.

---

## Правила

- Работай без остановок между фазами. AskUserQuestion — только в Фазе 2 и 3a.
- Агенты Фазы 1 — read-only, не модифицируют файлы.
- Один коммит для bump версии.
- При ошибке preflight — выйди, не предлагай исправление.
- При ошибке publish (commit/push/tag) — покажи ошибку и инструкцию для ручного исправления.
- Commit messages и release notes — английский.
