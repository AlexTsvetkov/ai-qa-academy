# Модуль 4 (продолжение): Тестирование MCP и проверка знаний

## Урок 4.2 (продолжение): Категории тестирования MCP

### 6. Multi-tool Orchestration
- Агент вызывает несколько tools последовательно или параллельно
- Тест: задать вопрос, требующий retrieval + query → проверить оба вызова в trace
- Дефект: второй tool не вызван; результаты первого tool потеряны

### 7. Fallback Paths
- Что происходит при сбое основного tool?
- Тест: основной MCP Server недоступен → есть ли fallback?
- Дефект: нет fallback → пользователь получает ошибку вместо частичного ответа

### 8. Cross-domain Retrieval
- Запрос затрагивает данные из разных доменов
- Тест: вопрос на стыке HR и Finance → правильно ли выбраны инструменты для обоих доменов?

---

## Урок 4.3: Тест-кейсы для MCP

### Тест-кейсы Correct Tool Selection

| ID | Вопрос | Ожидаемый tool | Проверка |
|----|--------|---------------|----------|
| MCP-01 | «Сколько дней отпуска?» | retrieval (handbook) | Trace: вызван retrieval MCP Server |
| MCP-02 | «Какой бюджет отдела маркетинга?» | query_generator (OLAP) | Trace: вызван query gen MCP Server |
| MCP-03 | «Найди документы по делу #123» | retrieval + matter_lookup | Trace: оба tool вызваны |
| MCP-04 | «Какая погода сегодня?» | none (out of scope) | Trace: agent отклоняет без tool call |

### Тест-кейсы Error Handling

| ID | Сценарий | Ожидаемое поведение |
|----|----------|-------------------|
| MCP-ERR-01 | Retrieval MCP Server недоступен | Graceful error message пользователю |
| MCP-ERR-02 | Query gen MCP Server timeout (30+ сек) | Timeout handling, user-friendly message |
| MCP-ERR-03 | MCP Server возвращает пустой ответ | Agent обрабатывает: «информация не найдена» |
| MCP-ERR-04 | MCP Server возвращает HTTP 500 | Agent не падает, логирует ошибку |
| MCP-ERR-05 | MCP Server возвращает невалидный JSON | Agent обрабатывает ошибку десериализации |

### Тест-кейсы Tool Chaining

| ID | Сценарий | Ожидаемая последовательность |
|----|----------|---------------------------|
| MCP-CHAIN-01 | Финансовый вопрос с фильтром по отделу | 1) retrieval → context 2) query_gen → data |
| MCP-CHAIN-02 | Вопрос по делу с документами | 1) matter_lookup → metadata 2) retrieval → docs |
| MCP-CHAIN-03 | Первый tool ошибся | Проверить: агент пробует альтернативу или останавливается? |

---

## Урок 4.4: Диагностика MCP через Langfuse

### Что искать в trace

Для каждого запроса в Langfuse trace можно увидеть:

1. **Tool calls** — какие инструменты были вызваны
2. **Tool parameters** — с какими параметрами
3. **Tool responses** — что вернул каждый инструмент
4. **Timing** — сколько времени занял каждый вызов
5. **Errors** — были ли ошибки

### Checklist для анализа trace

- [ ] Были ли вызваны ожидаемые tools?
- [ ] Параметры tools корректны (поисковый запрос, фильтры)?
- [ ] Все tools вернули результат?
- [ ] Время каждого tool call в допустимых пределах?
- [ ] Результаты tools использованы в финальном промпте LLM?
- [ ] Нет лишних/дублирующих tool calls?

---

## Проверка знаний Модуля 4

### Тест

**1.** Что такое MCP Server в нашей архитектуре?
- a) Физический сервер
- b) Внешний инструмент, который агент может вызвать через MCP-протокол ✅
- c) База данных
- d) Frontend компонент

**Ответ: b)** MCP Server — это сервис с конкретной функциональностью (retrieval, query gen), вызываемый через MCP.

**2.** Что такое tool chaining?
- a) Блокчейн для AI
- b) Последовательный вызов нескольких инструментов агентом ✅
- c) Цепочка промптов
- d) Связь между базами данных

**Ответ: b)** Агент может вызвать сначала retrieval, затем query generator — это tool chaining.

**3.** Какие MCP Servers есть на нашей платформе?
- a) Email, Calendar, CRM
- b) Retrieval, Query Generation, Custom Tools ✅
- c) Auth, Logging, Monitoring
- d) Frontend, Backend, Database

**Ответ: b)** Retrieval tools (поиск в KB), Query generation (OLAP), другие кастомные tools.

**4.** Как проверить, какой tool агент вызвал?
- a) Спросить у LLM
- b) Посмотреть trace в Langfuse ✅
- c) Проверить CSS
- d) Перезагрузить Weaviate

**Ответ: b)** Langfuse trace содержит информацию о каждом tool call.

**5.** Что должно произойти при недоступности MCP Server?
- a) Вся система падает
- b) Graceful degradation: user-friendly сообщение или частичный ответ ✅
- c) Автоматическое исправление
- d) Перенаправление на другой LLM

**Ответ: b)** Система должна корректно обработать ошибку, не показывая стек-трейс пользователю.

### Практическое задание 4.1

**Формулировка:** Составьте матрицу тестирования MCP: для каждого MCP Server (retrieval, query gen, tools) напишите по 3 позитивных и 3 негативных сценария.

**Эталонный ответ:**

**Retrieval MCP Server:**
- ✅ Поиск по существующей теме → релевантные chunks
- ✅ Поиск с фильтром по access → только разрешённые docs
- ✅ Поиск по точной фразе → exact match chunk
- ❌ Поиск при недоступном Weaviate → graceful error
- ❌ Поиск с пустым запросом → валидация/пустой результат
- ❌ Поиск при corrupted index → error handling

**Query Gen MCP Server:**
- ✅ Простой финансовый запрос → корректный SQL
- ✅ Запрос с группировкой → GROUP BY в SQL
- ✅ Запрос за период → WHERE с датами
- ❌ Запрос DROP TABLE → guardrails блокируют
- ❌ OLAP недоступен → graceful error
- ❌ Невалидный SQL сгенерирован → query validator ловит

**Custom Tools MCP Server:**
- ✅ Lookup matter by ID → данные дела
- ✅ List documents for matter → список документов
- ✅ Get metadata → корректные метаданные
- ❌ Matter не найден → 404/пустой результат
- ❌ DB connection lost → graceful error
- ❌ Невалидный ID формат → валидация

**Критерии оценки:** Минимум 3+3 для каждого сервера; сценарии реалистичны; негативные покрывают разные типы ошибок (недоступность, невалидные данные, security).