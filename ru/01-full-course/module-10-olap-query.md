# Модуль 10: OLAP, генерация запросов и Guardrails

## Метаданные модуля
- **Продолжительность:** 2 дня (Неделя 7)
- **Цель:** Понять query generation pipeline, guardrails, тестирование OLAP-интеграции
- **Пререквизиты:** Модули 1-9
- **Результат:** QA умеет тестировать генерацию запросов, валидацию, guardrails

---

## Урок 10.1: Query Generation Pipeline (Release 2)

### Как это работает

```
User question (финансовый)
    ↓
Agent → выбирает query_generator tool
    ↓
MCP Server (query generation)
    ↓
Query Generator → создаёт SQL/MDX запрос
    ↓
Query Validator / Guardrails → проверяет безопасность
    ↓
OLAP Adapter → выполняет запрос
    ↓
Результат → Agent → контекст для LLM → ответ
```

### Что тестировать

**Query Generator:**
- Генерирует синтаксически корректный SQL/MDX
- Запрос соответствует вопросу пользователя
- Запрос содержит правильные таблицы/поля

**Query Validator / Guardrails:**
- Блокирует DROP, DELETE, UPDATE, INSERT
- Блокирует UNION-based injection
- Блокирует запросы без WHERE (слишком широкие)
- Позволяет только SELECT / read-