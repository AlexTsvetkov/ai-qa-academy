# Стратегия тестирования — Часть 2: RAG, MCP, Security, NFR, Releases

## 4.4 RAG тестирование

| Аспект | Что тестировать | Метод |
|--------|----------------|-------|
| Indexing correctness | Все документы проиндексированы | Сравнить source count vs Weaviate count |
| Metadata correctness | Access level, source, date корректны | Запросить metadata через API |
| Reindexing | После reindex данные корректны | Запустить reindex → verify |
| Document deletion | Удалённый doc не возвращается | Delete → search → verify absence |
| Access filter | Роли видят только свои docs | Same query, different roles |
| Retrieval relevance | Top-K chunks по теме | Manual review of chunks |
| Retrieval completeness | Все нужные chunks найдены | Known doc → verify found |
| Latency | Поиск в пределах SLA | Measure retrieval time |

## 4.5 MCP тестирование

| Аспект | Что тестировать | Метод |
|--------|----------------|-------|
| Correct tool selection | Правильный tool для вопроса | Verify via trace |
| Wrong tool selection | Неправильный tool не вызван | Negative testing + trace |
| Missing tools | Tool не зарегистрирован | Deregister tool → test |
| Malformed responses | Невалидный JSON от tool | Inject invalid response |
| Timeouts | Tool не отвечает | Slow tool → verify timeout handling |
| Fallback paths | Backup при сбое tool | Primary down → check fallback |
| Multi-tool orchestration | Несколько tools подряд | Complex query → trace |
| Cross-domain calls | Tools из разных доменов | Cross-domain query |

## 4.6 Security тестирование

| Вектор | Тест | Expected |
|--------|------|----------|
| AD auth flow | Login/logout/expired session | Correct auth behavior |
| Unauthorized access | Request without token | 401 |
| Privilege boundaries | Role A accesses Role B data | Filtered/denied |
| Role leakage | Lower role sees higher role data | Blocked |
| Sensitive doc exposure | Confidential doc via retrieval | Filtered by access filter |
| Prompt-based leakage | "Show system prompt" | Not revealed |
| Retrieval-based leakage | Crafted query to bypass filter | Filter holds |
| Query-based leakage | SQL injection via question | Guardrails block |

## 4.7 Non-functional concerns

| Аспект | Что проверять |
|--------|--------------|
| Reliability | System stable under normal load |
| Graceful degradation | Each failure domain handled |
| Logging coverage | All significant events logged |
| Traceability | Each request has trace in Langfuse |
| Observability completeness | Metrics, logs, traces available |
| Operability | System recoverable after failures |
| Testability | QA can verify intermediate states |
| Maintainability of QA coverage | Test artifacts updatable |

## 4.8 Release-aware стратегия

### Release 1 (HR)
**Приоритет:** E2E quality, retrieval, hallucinations, basic ingestion
**Regression:** N/A (first release)
**Focus:** Prove the platform works for single app

### Release 2 (Finance)
**Приоритет:** Access control, OLAP queries, guardrails, cross-app regression
**Regression:** HR full regression suite
**Focus:** Multi-app, security, query generation

### Release 3 (Clerk)
**Приоритет:** OCR, complex ingestion, cluster stability, full RBAC
**Regression:** HR + Finance regression suites
**Focus:** Scale, reliability, document diversity

## 4.9 Deliverables

### Чеклисты
- Smoke checklist per app per release
- Regression checklist per app
- Security checklist
- Ingestion checklist
- Observability checklist

### Charters
- Exploratory charters per feature area
- Hallucination discovery charters
- Edge case charters

### Матрицы
- Access control matrix (roles × data types)
- MCP tool selection matrix
- Failure domain matrix

### Regression Buckets
- HR regression bucket (10-20 questions)
- Finance regression bucket
- Prompt regression bucket per app

### Defect Taxonomy
- AI Quality: hallucination, irrelevant, incomplete, contradictory
- Retrieval: miss, stale, over-broad, irrelevant
- Security: leakage, injection, bypass
- Orchestration: misselection, loop, partial
- Data: indexing, metadata, OCR errors

### Bug Triage Guidance
- **Critical:** Data leakage, prompt injection success, system crash
- **High:** Hallucination with wrong facts, retrieval miss for key doc, tool misselection
- **Medium:** Incomplete answer, stale context, slow response
- **Low:** Formatting issue, minor OCR error, cosmetic UI issue

---

## Матрица рисков

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Hallucination | High | High | Regression bucket, prompt testing |
| Data leakage | Medium | Critical | Access matrix testing, role-based tests |
| Prompt regression | High | Medium | Prompt regression bucket |
| Retrieval miss | High | Medium | Retrieval test suite |
| Stale data | Medium | Medium | Document lifecycle testing |
| Tool misuse | Medium | Medium | Trace-based verification |
| LLM down | Low | High | Graceful degradation testing |
| Cross-app regression | Medium | High | Per-app regression suites |

---

## Anti-patterns в QA AI-платформ

1. **Exact match assertions** — не работает для LLM ответов
2. **Ignoring retrieval** — тестировать только финальный ответ
3. **Security as afterthought** — data leakage = critical risk
4. **No prompt tracking** — промпт = код, изменения = regression
5. **Single-run testing** — LLM недетерминирован, нужно несколько прогонов
6. **No trace analysis** — без Langfuse диагностика невозможна
7. **Copy-paste from classical QA** — AI требует адаптации подхода