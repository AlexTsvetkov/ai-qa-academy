# Module 11: Observability — Logs, Metrics, Traces

## Module Metadata
- **Duration:** 2 days (Week 7)
- **Goal:** Understand observability stack and use it for QA
- **Prerequisites:** Modules 1-10
- **Outcome:** QA can read logs, traces, metrics for defect diagnosis

---

## Lesson 11.1: Three Pillars of Observability

**Logs** (Loki + Alloy → Grafana): Text event records — error search, request tracking
**Metrics** (Prometheus → Grafana): Numerical indicators — latency, error rate, throughput
**Traces** (Langfuse): Step-by-step processing record — request diagnosis

---

## Lesson 11.2: Langfuse for QA

### What QA Can See in a Trace
1. Full request processing steps
2. Prompt version used
3. Tool calls made
4. Retrieved chunks
5. LLM input/output
6. Latency breakdown per step
7. Token usage
8. Errors at any step

### Diagnostic Workflow
1. Find trace by timestamp/query
2. Check prompt version → correct?
3. Check retrieved chunks → relevant?
4. Check LLM input → context included?
5. Check LLM output → based on context?
6. Conclusion: problem in retrieval / prompt / LLM / data

---

## Lesson 11.3: Key Metrics for QA

| Metric | Purpose |
|--------|---------|
| Request latency (p50/p95/p99) | NFR verification |
| Error rate | Problem detection |
| LLM inference time | Performance baseline |
| Retrieval latency | Degradation detection |
| Ingestion job status | Pipeline monitoring |
| Weaviate object count | Completeness check |
| Queue depth (Redis) | Backlog detection |

---

## Lesson 11.4: Failure Domains and Graceful Degradation

|