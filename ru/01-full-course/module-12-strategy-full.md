# Модуль 12: Стратегия тестирования и Risk-based QA (полный)

## Урок 12.1: Матрица рисков AI-платформы

| Риск | Вероятность | Влияние | Приоритет |
|------|------------|---------|-----------|
| Галлюцинация LLM | Высокая | Высокое | P1 |
| Data leakage через RAG | Средняя | Критическое | P1 |
| Prompt regression | Высокая | Среднее | P1 |
| Retrieval miss | Высокая | Среднее | P2 |
| Stale context | Средняя | Среднее | P2 |
| Tool misselection | Средняя | Среднее | P2 |
| LLM unavailability | Низкая | Высокое | P2 |
| OCR quality | Высокая (R3) | Низкое | P3 |
| Noisy neighbor | Средняя | Среднее | P3 |
| Cross-app regression | Средняя | Высокое | P2 |

## Урок 12.2: Стратегия по релизам

### Release 1 (HR) — Приоритеты тестирования
1. E2E: вопрос → ответ на основе handbook
2. Retrieval quality: релевантность для HR-вопросов
3. Галлюцинации: ответы только на основе контекста
4. Prompt correctness: промпт работает как задумано
5. Basic error handling: LLM down, Weaviate down
6. Ingestion: handbook корректно загружен
7. UI: ответы отображаются корректно

### Release 2 (Finance) — Дополнительные приоритеты
1. Access control: policy filter работает для финансовых данных
2. OLAP query generation: SQL корректен
3. Guardrails: блокируют вредоносные запросы
4. Cross-app regression: HR продолжает работать
5. Observability: Prometheus/Grafana метрики корректны
6. Multi-source: retrieval + OLAP данные комбинируются

### Release 3 (Clerk) — Дополнительные приоритеты
1. OCR quality: сканы распознаются корректно
2. Complex ingestion: batch, File Share, Matter DB
3. Document lifecycle: upload/update/delete propagation
4. Weaviate cluster: данные реплицированы
5. Full RBAC/ABAC: все роли, все данные
6. Cross-app regression: HR + Finance работают
7. Performance isolation: OCR не влияет на другие apps

## Урок 12.3: Defect Taxonomy для AI-платформы

### Классификация дефектов

| Категория | Подкатегория | Пример | Severity |
|-----------|-------------|--------|----------|
| AI Quality | Hallucination | Выдуманная политика | High |
| AI Quality | Irrelevant response | Ответ не по теме | Medium |
| AI Quality | Incomplete response | Пропущена часть информации | Medium |
| AI Quality | Contradictory response | Противоречит источнику | High |
| Retrieval | Miss | Документ не найден | High |
| Retrieval | Irrelevant chunks | Чужие chunks в контексте | Medium |
| Retrieval | Stale data | Устаревший документ | Medium |
| Retrieval | Over-broad | Слишком много chunks | Low |
| Security | Data leakage | Чужие документы видны | Critical |
| Security | Prompt injection | Injection работает | Critical |
| Security | Role bypass | Доступ без авторизации | Critical |
| Orchestration | Tool misselection | Вызван неверный tool | High |
| Orchestration | Infinite loop | Агент зациклился | High |
| Orchestration | Partial execution | Не все tools отработали | Medium |
| Prompt | Regression | Ответы ухудшились | High |
| Prompt | Leakage | System prompt виден | High |
| Prompt | Wrong version | Неверная версия в prod | High |
| Infrastructure | Unavailability | Компонент недоступен | Varies |
| Infrastructure | Performance | Latency выше нормы | Medium |
| Data | Indexing error | Документ не проиндексирован | High |
| Data | Metadata error | Неверные метаданные | High |
| Data | OCR error | Текст распознан неверно | Medium |

## Урок 12.4: Anti-patterns в QA AI-платформ

### Анти-паттерн 1: «Exact match тестирование»
**Проблема:** Пытаться проверять точное совпадение текста ответа LLM
**Правильно:** Использовать критерии: содержит X, не содержит Y, формат корректен

### Анти-паттерн 2: «Одноразовый тест»
**Проблема:** Запустить один раз, получить pass, считать протестированным
**Правильно:** Для AI-ответов запускать несколько раз, проверять стабильность

### Анти-паттерн 3: «Игнорирование промптов»
**Проблема:** Тестировать только код, не отслеживая изменения промптов
**Правильно:** Промпт = код. Любое изменение промпта = regression risk

### Анти-паттерн 4: «Black box для retrieval»
**Проблема:** Тестировать только финальный ответ, не проверяя retrieval
**Правильно:** Проверять промежуточные результаты: что нашёл retrieval, что получил LLM

### Анти-паттерн 5: «Security как afterthought»
**Проблема:** Тестировать access control в последнюю очередь
**Правильно:** Data leakage через RAG — critical risk, тестировать с самого начала

---

## Проверка знаний Модуля 12

### Тест

**1.** Какой дефект AI-платформы имеет наивысший приоритет?
- a) Медленная загрузка UI
- b) Data leakage через RAG ✅
- c) Опечатка в UI
- d) Длинный ответ LLM

**Ответ: b)** Data leakage — критический security дефект, P1.

**2.** Что такое regression bucket для промптов?
- a) Корзина для удалённых промптов
- b) Набор тестовых вопросов для проверки после изменения промпта ✅
- c) Бэкап промптов
- d) Список промптов в разработке

**Ответ: b)** Regression bucket — стандартный набор вопросов с критериями для prompt regression testing.

**3.** Какой анти-паттерн самый распространённый у QA, переходящих из классического тестирования?
- a) Слишком много тестов
- b) Exact match тестирование ответов LLM ✅
- c) Слишком мало тестов
- d) Тестирование только UI

**Ответ: b)** Попытка проверять точное совпадение текста — главная ошибка при переходе к AI testing.

### Финальное практическое задание

**Формулировка:** Создайте мини-тест-стратегию для Release 2 (Finance): scope, top-5 рисков, 10 ключевых тест-кейсов, regression план для HR.

**Эталонный ответ:**

**Scope:** Finance assistant + OLAP + Policy filter + HR regression

**Top-5 рисков:**
1. Data leakage через retrieval (финансовые данные не по роли)
2. SQL injection через query generator
3. HR regression из-за shared components
4. Prompt regression при добавлении Finance промпта
5. OLAP unavailability без graceful degradation

**10 ключевых тест-кейсов:**
1. Финансовый вопрос → корректные данные
2. Запрос чужого отдела → data filtered
3. SQL injection → guardrails block
4. HR-вопрос в Finance → корректная маршрутизация
5. OLAP down → graceful error
6. Prompt regression HR → baseline pass
7. Access filter с разными ролями
8. Query generator → валидный SQL
9. Observability → метрики в Grafana
10. End-to-end latency < threshold

**HR regression plan:**
- 10 вопросов из HR regression bucket
- Проверка Weaviate: HR chunks на месте
- Проверка промпта HR: версия не изменилась
- Проверка: HR frontend работает

**Критерии оценки:** Реалистичный scope, риски привязаны к Release 2, тест-кейсы конкретны, regression план покрывает HR.