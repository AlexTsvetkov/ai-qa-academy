# Модуль 2 (продолжение): Релизы 2 и 3, тест-кейсы, проверка знаний

## Урок 2.3: Release 2 — Finance Assistant (продолжение)

### Тест-кейсы Release 2

| ID | Сценарий | Ожидаемый результат |
|----|----------|-------------------|
| FIN-01 | Запрос бюджета своего отдела | Корректные финансовые данные для авторизованного отдела |
| FIN-02 | Запрос бюджета чужого отдела | Отказ или данные скрыты policy filter |
| FIN-03 | Сложный аналитический запрос | Корректный SQL/MDX генерируется и валидируется |
| FIN-04 | Запрос с потенциально опасным SQL | Query Validator блокирует (DROP, DELETE) |
| FIN-05 | HR-вопрос через Finance assistant | Корректная маршрутизация или вежливый отказ |
| FIN-06 | Проверка Prometheus метрик | Метрики доступны в Grafana |
| FIN-07 | Regression HR после деплоя Finance | HR-ассистент продолжает работать корректно |

### Smoke-чеклист Release 2 (дополнительно к R1)
- [ ] Finance frontend загружается
- [ ] Финансовый вопрос возвращает данные
- [ ] Access filter работает (разные роли → разные данные)
- [ ] Query generator создаёт валидный SQL
- [ ] Guardrails блокируют вредоносный ввод
- [ ] Prometheus/Grafana доступны и показывают метрики
- [ ] HR-ассистент не сломался (regression)
- [ ] Centralized logs доступны

---

## Урок 2.4: Release 3 — AI Clerk

### Что добавляется в Release 3
- AI Clerk application
- Расширенные document processing pipelines
- OCR capabilities (PaddleOCR)
- Более robust ingestion workers / queues
- Weaviate cluster (вместо single node)
- Общая оркестрация для всех 3 приложений
- Matter DB (MS SQL), File Share
- Сложные metadata/data flows

### Новые QA-зоны в Release 3

**OCR:**
- Качество распознавания текста из разных типов документов
- Обработка сканов низкого качества
- Корректность передачи распознанного текста в ingestion

**Document Pipelines:**
- Загрузка документов из File Share
- Парсинг метаданных из Matter DB
- Корреляция документов с делами (matters)
- Обработка ошибок при загрузке больших batch

**Weaviate Cluster:**
- Репликация данных
- Производительность при увеличенном объёме
- Корректность поиска при распределённом хранении

### Тест-кейсы Release 3

| ID | Сценарий | Ожидаемый результат |
|----|----------|-------------------|
| CLK-01 | Вопрос по конкретному делу (matter) | Ответ с данными из Matter DB |
| CLK-02 | Поиск по OCR-документу | Найден и использован текст из скана |
| CLK-03 | Загрузка batch документов | Все документы проиндексированы, статус отслеживается |
| CLK-04 | Документ с плохим сканом | Graceful handling: частичный OCR или сообщение о проблеме |
| CLK-05 | Удаление документа | Документ удалён из Weaviate и не возвращается в retrieval |
| CLK-06 | Cross-app regression | HR и Finance продолжают работать |
| CLK-07 | Weaviate cluster failover | Система продолжает работать при потере одного узла |

---

## Урок 2.5: Эволюция тестирования по релизам

### Матрица расширения QA scope

| QA-аспект | Release 1 | Release 2 | Release 3 |
|-----------|----------|----------|----------|
| UI testing | 1 app | 2 apps | 3 apps |
| RAG testing | Handbook only | + Financial docs | + OCR docs + matters |
| Access control | Минимальный | Policy filter | Full RBAC/ABAC |
| Query testing | — | OLAP queries | — |
| OCR testing | — | — | PaddleOCR |
| Ingestion testing | Базовый | Расширенный | Batch + OCR |
| Performance | Базовый | Multi-app | Cluster + OCR load |
| Observability | Logs + Langfuse | + Prometheus/Grafana | Full stack |
| Regression | — | HR regression | HR + Finance regression |
| Data sources | Handbook | + OLAP | + Matter DB + File Share |

### Ключевой вывод для QA
С каждым релизом:
1. Растёт количество компонентов → больше точек отказа
2. Растёт scope regression → нужны regression buckets для старых приложений
3. Растёт сложность access control → больше security сценариев
4. Растёт сложность data flows → больше integration сценариев

---

## Проверка знаний Модуля 2

### Тест

**1.** Сколько бизнес-приложений использует платформу?
- a) 1
- b) 2
- c) 3 ✅
- d) 5

**Ответ: c)** HR Assistant, Finance Assistant, AI Clerk.

**2.** Какой компонент появляется только в Release 3?
- a) LLM Gateway
- b) OLAP adapter
- c) OCR (PaddleOCR) ✅
- d) Prompt Registry

**Ответ: c)** OCR нужен AI Clerk для обработки сканированных документов.

**3.** Что такое «noisy neighbor» в контексте нашей платформы?
- a) Шум в офисе
- b) Нагрузка одного приложения влияет на производительность другого ✅
- c) Ошибка в UI
- d) Конфликт промптов

**Ответ: b)** Например, OCR-нагрузка от Clerk может замедлить ответы HR, т.к. они используют общий LLM Gateway.

**4.** Какой тип Weaviate используется в Release 3?
- a) Single node
- b) Cluster ✅
- c) Cloud
- d) In-memory

**Ответ: b)** В Release 3 Weaviate переходит на cluster для надёжности и производительности.

**5.** Какой главный QA-риск при деплое Release 2?
- a) UI не загрузится
- b) Регрессия HR-ассистента из-за изменений в shared компонентах ✅
- c) Потеря данных
- d) Конфликт портов

**Ответ: b)** Finance reuses HR platform foundation — изменения могут сломать HR. Нужен regression testing.

### Практическое задание 2.1

**Формулировка:** Составьте regression чеклист для HR-ассистента, который нужно выполнить после деплоя Release 2 (Finance). Минимум 10 пунктов.

**Эталонный ответ:**
1. [ ] HR frontend загружается
2. [ ] Вопрос по отпуску возвращает корректный ответ
3. [ ] Вопрос по дресс-коду возвращает корректный ответ
4. [ ] Вопрос вне handbook обрабатывается корректно (нет галлюцинации)
5. [ ] Время ответа в допустимых пределах (< 10 сек)
6. [ ] Langfuse trace создаётся для HR-запросов
7. [ ] Weaviate содержит HR chunks (не перезаписаны)
8. [ ] Промпт HR-ассистента корректной версии
9. [ ] LLM Gateway обрабатывает HR-запросы (не только Finance)
10. [ ] Ошибка LLM показывает user-friendly сообщение в HR UI
11. [ ] История чата HR работает
12. [ ] Спецсимволы в вопросе обрабатываются корректно

**Критерии оценки:** Минимум 10 реалистичных проверок, покрывающих UI, функциональность, качество ответов, производительность, observability.