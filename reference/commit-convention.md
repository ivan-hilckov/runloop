# Конвенция коммитов

Формат: `TICKET type(SLUG): description`

## Ticket ID

Извлеки из контекста в порядке приоритета:

1. `$ARGUMENTS` (явно переданный)
2. Slug из docs/ai/ артефактов → найди связанный issue номер
3. Имя ветки (если содержит номер: `feature/42-auth` → `#42`)
4. Спроси пользователя

Формат: `#<номер>` (GitHub Issues).

## Типы коммитов

| Тип | Когда |
|-----|-------|
| feat | Новая функциональность |
| fix | Исправление бага |
| refactor | Рефакторинг без изменения поведения |
| docs | Документация, артефакты |
| test | Тесты |
| chore | Конфигурация, инфраструктура |
| style | Форматирование |
| perf | Оптимизация производительности |

## Правила

- Ticket ID первым, через пробел.
- SLUG обязателен, если есть контекст docs/ai/.
- Description на английском, lowercase, imperative mood.
- Артефактные коммиты: `TICKET docs(SLUG): description`.
- Без SLUG — опусти scope: `#42 fix: correct null check`.

## Примеры

```
#1 feat(dive-auth): add token validation
#1 docs(dive-auth): add exploration and plan
#2 fix(deep-cache): fix race condition in cache invalidation
#3 chore: update dependencies
```
