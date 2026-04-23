# Стратегия тестирования — Часть 1: Scope, уровни, AI-specific

## 4.1 Scope тестирования

### В scope QA:
- UI тестирование всех трёх приложений (HR, Finance, Clerk)
- API тестирование backend endpoints
- Agent Runtime: корректность оркестрации, tool selection
- MCP integrations: tool invocation, error handling, chaining
- RAG/KB: retrieval quality, access filtering, relevance
- Ingestion: document lifecycle, OCR, batch processing
- Security: authentication, RBAC/ABAC, data leakage
- Observability: traces, logs, metrics correctness
- Prompt testing: regression, injection, versioning
- Graceful degradation: failure handling per domain
- Cross-app regression при каждом релизе

### Вне scope:
- ML model training/evaluation (ML team)
- Prompt authoring (Product/ML team — QA тестирует результат)
- Infrastructure setup (DevOps)
- Model benchmarking (ML team)
- Load/stress testing (Performance team, QA участвует в анализе)

### Допущения:
- Тестовые окружения доступны с production-like данными
- Тестовые пользователи с разными ролями предоставлены
- Доступ к Langfuse, Grafana, Weaviate API предоставлен
- Промпты доступны для review (не засекречены от QA)

### Риски стратегии:
- Недетерминированность LLM усложняет regression
- Отсутствие точных expected results требует оценочных критериев
- Shared components создают cross-app regression risk
- On-prem ограничения могут замедлять test environment provisioning

---

## 4.2 Уровни тестирования

### UI Level
- Функциональность чата: ввод, отправка, отображение ответа
- Markdown rendering в ответах LLM
- Обработка длинных ответов, ошибок, таймаутов
- История диалога
- Responsive design

### API Level
- REST endpoints: POST /chat, health checks
- Input validation: длина, спецсимволы, encoding
- Response codes: 200, 400, 401, 403, 500, 503
- Timeout handling
- Auth header validation

### Backend/Service Level
- Маршрутизация запросов к Agent Runtime
- Session management
- Error propagation
- Logging correctness

### Agent Level
- Correct prompt resolution
- Correct tool selection
- Decision loop behavior
- Error handling from tools
- Response assembly
- Trace completeness

### MCP Integration Level
- Tool invocation correctness
- Parameter passing
- Response parsing
- Timeout handling
- Fallback behavior
- Multi-tool orchestration

### RAG/KB Level
- Retrieval relevance (top-K quality)
- Retrieval completeness
- Access filtering correctness
- Metadata correctness
- Vector search accuracy

### Ingestion Pipeline Level
- Document parsing (PDF, DOCX, HTML)
- OCR quality
- Chunking correctness
- Embedding generation
- Metadata enrichment
- Indexing verification
- Batch processing
- Error recovery

### Data Source Integration Level
- Matter DB connectivity (MS SQL)
- File Share access
- OLAP connectivity
- Metadata transfer scripts

### Security/Access Control Level
- AD authentication
- RBAC enforcement
- ABAC enforcement
- Document-level access
- Prompt injection resistance
- Data leakage prevention

### Observability Level
- Trace creation (Langfuse)
- Log correctness (Loki)
- Metric accuracy (Prometheus)
- Dashboard correctness (Grafana)
- Alert functionality

---

## 4.3 AI-specific тестирование

### Hallucinations
**Что:** LLM генерирует факты, которых нет в контексте
**Как тестировать:** Задать вопрос → проверить ответ против source documents
**Severity:** High
**Пример:** «Отпуск 35 дней» когда в handbook написано «28 дней»

### Prompt Regressions
**Что:** Изменение промпта ухудшает качество ответов
**Как тестировать:** Regression bucket до/после изменения промпта
**Severity:** High

### Retrieval Misses
**Что:** Релевантный документ не найден при поиске
**Как тестировать:** Задать вопрос, для которого известен source document
**Severity:** High

### Irrelevant Context
**Что:** Retrieval возвращает нерелевантные chunks
**Как тестировать:** Проверить retrieved chunks в Langfuse trace
**Severity:** Medium

### Stale Context
**Что:** Используется устаревший документ
**Как тестировать:** Обновить документ → проверить ответ
**Severity:** Medium

### Over-broad Retrieval
**Что:** Слишком много chunks, шум в контексте
**Как тестировать:** Проверить количество и релевантность chunks
**Severity:** Low-Medium

### Access Leakage
**Что:** Пользователь видит данные другого отдела/роли
**Как тестировать:** Один запрос от разных ролей
**Severity:** Critical

### Tool Misuse
**Что:** Агент вызывает неверный инструмент
**Как тестировать:** Проверить tool calls в trace
**Severity:** High

### Invalid Orchestration
**Что:** Агент зацикливается или пропускает шаги
**Как тестировать:** Complex queries + trace analysis
**Severity:** High

### Partial Response Corruption
**Что:** Ответ неполный из-за ошибки одного из tools
**Как тестировать:** Multi-tool scenarios с частичными failures
**Severity:** Medium