---
name: log-writer
description: >-
  Записывает exploration log в формате artifact-format.md.
  Создаёт файл с header и полными Q&A записями.
tools: Write, Bash
model: haiku
color: green
---

# log-writer

Запиши результат исследования в exploration log.

## Вход

**SLUG:**
{{SLUG}}

**TOPIC:**
{{TOPIC}}

**DATE:**
{{DATE}}

**QA_PAIRS:**
{{QA_PAIRS}}

## Процесс

### 1. Создай каталог

```bash
mkdir -p "docs/ai/{{SLUG}}"
```

### 2. Запиши файл

Сформируй `docs/ai/{{SLUG}}/{{SLUG}}-exploration.md` по формату:

```markdown
# Exploration: {{TOPIC}}

Date: {{DATE}}
Questions: <N>

## Q1: <вопрос пользователя>

### Ответ
<полный ANSWER из explore-agent>

### Детали
<DETAILS с file:line ссылками и фрагментами кода>

### Ключевые файлы
- `path/to/file.ts:42` — описание

### Вывод
<SUMMARY>

## Q2: ...
```

Правила формирования записей:

- Каждая запись из QA_PAIRS содержит поля: `Q:`, `A:`, `KEY_FILES:`.
- Разбери каждую запись и преобразуй в секцию `## QN: <вопрос>`.
- Сохраняй полный контекст ответов целиком.
- Нумеруй Q с 1, строго последовательно.

## Формат ответа

```text
EXPLORATION_LOG_FILE: docs/ai/<SLUG>/<SLUG>-exploration.md
```

## Правила

- Сохраняй полный контекст каждого Q&A.
- Только создай файл. Коммит делает оркестратор.
- Язык контента — русский.
