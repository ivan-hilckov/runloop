# Протокол статусов агентов

Каждый рабочий агент (task-executor, issue-fixer) возвращает STATUS в structured output.

## Статусы

### DONE

Задача выполнена полностью. Все VERIFY-шаги пройдены.

Оркестратор: коммит по commit-convention, отметить todo.

### DONE_WITH_CONCERNS

Задача выполнена, но агент обнаружил потенциальные проблемы.

Оркестратор: dispatch reviewer для проверки. Максимум 2 итерации. После — коммит.

### BLOCKED

Агент не может продолжить. Причины: отсутствующая зависимость, неясное требование, конфликт с существующим кодом.

Оркестратор: пропустить зависимые задачи (depends_on), продолжить независимые. Записать в report.

### NEEDS_CONTEXT

Агенту не хватает информации для выполнения.

Оркестратор: 1 retry с расширенным контекстом + эскалация модели (sonnet → opus). Если повторный NEEDS_CONTEXT — обработать как BLOCKED.

## Формат ответа агента

```
STATUS: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
FILES_CHANGED:
  - path/to/file.ts
COMMITS:
  - hash: abc1234
    message: "#1 feat(slug): description"
CONCERNS: (только при DONE_WITH_CONCERNS)
  - описание проблемы
BLOCK_REASON: (только при BLOCKED)
  - причина блокировки
CONTEXT_NEEDED: (только при NEEDS_CONTEXT)
  - что нужно узнать
```
