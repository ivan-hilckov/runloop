# Формат артефактов

Все артефакты живут в целевом проекте: `docs/ai/<slug>/`.

## Slug

- Формат: kebab-case, английский, до 40 символов.
- Без префикса скила (не `dive-auth`, а `auth-tokens`).
- Генерируется в dive (Phase 3), переиспользуется в deep и done.

## Файлы

| Файл | Скил | Описание |
|------|------|----------|
| `<slug>-exploration.md` | dive | Полный Q&A лог исследования |
| `<slug>-task.md` | dive | Тело issue + ссылка на GitHub Issue |
| `<slug>-plan.md` | dive | План реализации (flat или DAG) |
| `<slug>-report.md` | deep | Отчёт о выполнении (статусы, файлы, коммиты) |
| `<slug>-review.md` | done | Результат code review (issues, fixes) |

## Обнаружение

Скилы находят артефакты в порядке:

1. `$ARGUMENTS` — slug или путь к файлу
2. Последний `docs/ai/*/` по дате модификации

## Структура exploration log

```markdown
# Exploration: <тема>

Date: <YYYY-MM-DD>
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

## Структура plan

```markdown
# Plan: <название>

Issue: #<номер>
Complexity: simple | complex
Tasks: <N>

## Задачи

### Task 1: <название>
- **What**: что сделать
- **How**: как сделать
- **Files**: список файлов
- **Depends on**: (если есть)
- **Verify**: как проверить

### Task 2: ...

## Execution order
<порядок выполнения, группы для параллельного запуска>
```
