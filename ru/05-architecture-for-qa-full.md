# Архитектура для QA — Полная версия

## 8. Retrieval Flow

```
MCP Server (retrieval) → KB Query REST API → Retrieval Adapter
    → Policy/Access Filter (проверяет роль пользователя)
    → Weaviate (vector search, top-K)
    → Chunks возвращаются агенту
```

**QA focus:** Релевантность chunks, access filtering, latency, пустые результаты

## 9. Access Filtering

Policy/Access Filter стоит между Retrieval Adapter и результатами:
- Получает роль/отдел пользователя из контекста запроса
- Фильтрует chunks по metadata (access_level, department)
- Возвращает только разрешённые chunks

**QA focus:** Data leakage, over-filtering, missing metadata

## 10. Формирование ответа LLM

Agent собирает финальный промпт:
```
[System Prompt] — persona, инструкции, ограничения (из Langfuse)
[Context] — retrieved chunks и/или OLAP data
[User Question] — вопрос пользователя
```
→ Отправляет в LLM Gateway → /chat → vLLM → Llama 3 → текстовый ответ

**QA focus:** Context включён, не превышен context window, ответ на основе context

## 11. Ingestion Flow

```
Document source → Ingestion API → Job Orchestration → Work Queue (Redis)
    → Ingestion Workers:
        1. Parse (PDF/DOCX/HTML)
        2. OCR (если скан, через /ocr)
        3. Chunk (разбить на фрагменты)
        4. Embed (через /embed → TEI)
        5. Enrich metadata
        6. Index (→ Weaviate)
```

**QA focus:** Корректность парсинга, OCR quality, chunking, metadata, indexing success

## 12. OCR

PaddleOCR deployment — вызывается через LLM Gateway /ocr endpoint.
- Принимает изображения/PDF-сканы
- Возвращает распознанный текст
- Текст далее идёт в chunking → embedding → indexing

**QA focus:** Качество распознавания, обработка ошибок, edge cases (плохие сканы)

## 13. Observability для дебага

**Langfuse:** AI-specific traces — полный flow запроса: prompt, tools, chunks, LLM I/O
**Prometheus:** Метрики — latency, error rate, throughput
**Grafana:** Визуализация метрик, dashboards
**Loki + Alloy:** Логи — текстовые записи событий

**QA workflow диагностики:**
1. Пользователь сообщает о проблеме
2. QA находит trace в Langfuse по timestamp/query
3. Проверяет: prompt version, tool calls, chunks, LLM output
4. Определяет root cause: retrieval? prompt? LLM? data?
5. Проверяет метрики/логи для контекста (latency, errors)

## 14. Где система хрупка (fragile points)

1. **Prompt Resolver → Langfuse:** Если Langfuse недоступен, агент не получит промпт
2. **MCP Server → Weaviate:** Если Weaviate медленный, весь pipeline медленный
3. **LLM Gateway → vLLM:** Если модель перегружена, ответы задерживаются
4. **Ingestion → Redis Queue:** Если очередь упала, документы не обработаются
5. **Access Filter:** Если metadata неполная, фильтрация может быть неверной
6. **Embedding generation:** Если TEI недоступен, индексация и поиск сломаны
7. **Cross-app shared resources:** Один сбой может затронуть все приложения

## 15. Что QA должен тестировать в каждой области

| Область | Ключевые проверки |
|---------|------------------|
| Frontend | Рендеринг, ошибки, таймауты, markdown |
| Backend API | Валидация, auth, error codes |
| Agent Runtime | Tool selection, error handling, trace |
| Prompts | Version, regression, injection |
| MCP | Invocation, timeout, chaining, fallback |
| Retrieval | Relevance, completeness, access filter |
| Ingestion | Parsing, OCR, chunking, metadata, indexing |
| LLM Gateway | Routing, auth, timeout, error handling |
| Security | Auth, RBAC, data leakage, injection |
| Observability | Traces exist, logs correct, metrics accurate |
| Degradation | Each component failure → graceful handling |

## 16. Ментальная модель для Senior Manual QA

**Думайте о системе как о конвейере:**
```
Вопрос → [Кто я?] → [Что знаю?] → [Где искать?] → [Что нашёл?] → [Что ответить?] → Ответ
           Auth        Prompt        Tools/MCP       Retrieval        LLM
```

**На каждом этапе спрашивайте:**
1. Правильно ли работает этот этап?
2. Что произойдёт при ошибке на этом этапе?
3. Как я могу это проверить?
4. Где посмотреть доказательства (trace, logs, metrics)?

**Три ключевых навыка для AI QA:**
1. **Trace analysis** — умение читать Langfuse traces
2. **Criteria-based evaluation** — оценка качества без exact match
3. **Security mindset** — всегда думать о data leakage

---

## Список точек отказа (Failure Points)

1. Frontend timeout при ожидании ответа
2. Backend: невалидный auth token
3. Agent: неверный выбор tool
4. Agent: бесконечный цикл
5. Prompt Resolver: неверная версия промпта
6. MCP Server: timeout или ошибка
7. Retrieval: нерелевантные результаты
8. Access Filter: data leakage
9. LLM Gateway: модель недоступна
10. LLM: галлюцинация
11. LLM: context overflow
12. Ingestion: ошибка парсинга
13. OCR: некорректное распознавание
14. Weaviate: данные не проиндексированы
15. OLAP: query timeout или ошибка
16. Langfuse: trace не записан

## Список паттернов дефектов (Top 15)

1. Hallucination: выдуманные факты
2. Retrieval miss: нужный doc не найден
3. Stale context: устаревший документ
4. Data leakage: чужие документы видны
5. Prompt regression: качество ответов упало после изменения
6. System prompt leakage: инструкции видны пользователю
7. Tool misselection: вызван неверный MCP server
8. Infinite agent loop: агент зациклился
9. Context overflow: промпт обрезан
10. Missing metadata: документ без access level
11. OCR errors: неверно распознанный текст
12. Query injection: вредоносный SQL прошёл
13. Cross-app contamination: данные одного app видны в другом
14. Partial response: не все tools отработали
15. Noisy neighbor: производительность деградировала

## Зоны наивысшего QA-риска

1. **Policy/Access Filter** — data leakage = critical
2. **Agent Runtime decision loop** — tool selection, error handling
3. **Prompt versioning** — wrong version = regression
4. **Ingestion metadata** — wrong access level = data leakage
5. **LLM response quality** — hallucinations, incomplete answers