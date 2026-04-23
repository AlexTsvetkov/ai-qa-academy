# Architecture Explanation for QA — Full Version

## 11. Ingestion Flow
```
Document → Ingestion API → Job Orchestration → Queue (Redis)
→ Workers: Parse → OCR (if scan) → Chunk → Embed → Enrich metadata → Index to Weaviate
```
**QA focus:** Parsing correctness, OCR quality, chunking, metadata, indexing success.

## 12. OCR
PaddleOCR via LLM Gateway /ocr endpoint. Accepts images/PDF scans, returns recognized text.
**QA focus:** Recognition quality, error handling, edge cases (poor scans).

## 13. Observability for Debugging
- **Langfuse:** AI-specific traces — full request flow: prompt, tools, chunks, LLM I/O
- **Prometheus:** Metrics — latency, error rate, throughput
- **Grafana:** Metric visualization, dashboards
- **Loki + Alloy:** Logs — text event records

**QA diagnostic workflow:**
1. User reports issue → 2. Find trace in Langfuse → 3. Check prompt, tools, chunks, LLM output → 4. Determine root cause → 5. Check metrics/logs for context

## 14. Where the System is Fragile
1. Prompt Resolver → Langfuse: If down, agent gets no prompt
2. MCP Server → Weaviate: If slow, entire pipeline slow
3. LLM Gateway → vLLM: If overloaded, responses delayed
4. Ingestion → Redis Queue: If down, no document processing
5. Access Filter: If metadata incomplete, filtering may be wrong
6. Embedding generation: If TEI down, indexing and search broken
7. Cross-app shared resources: One failure may affect all apps

## 15. What QA Should Test in Each Area

| Area | Key Checks |
|------|-----------|
| Frontend | Rendering, errors, timeouts, markdown |
| Backend API | Validation, auth, error codes |
| Agent Runtime | Tool selection, error handling, trace |
| Prompts | Version, regression, injection |
| MCP | Invocation, timeout, chaining, fallback |
| Retrieval | Relevance, completeness, access filter |
| Ingestion | Parsing, OCR, chunking, metadata, indexing |
| LLM Gateway | Routing, auth, timeout, error handling |
| Security | Auth, RBAC, data leakage, injection |
| Observability | Traces exist, logs correct, metrics accurate |
| Degradation | Each component failure → graceful handling |

## 16. Mental Model for Senior Manual QA

**Think of the system as a pipeline:**
```
Question → [Who am I?] → [What do I know?] → [Where to look?] → [What found?] → [What to answer?] → Answer
              Auth          Prompt            Tools/MCP         Retrieval         LLM
```

**At each stage ask:**
1. Is this stage working correctly?
2. What happens if this stage fails?
3. How can I verify it?
4. Where to find evidence (trace, logs, metrics)?

**Three key skills for AI QA:**
1. **Trace analysis** — reading Langfuse traces
2. **Criteria-based evaluation** — quality assessment without exact match
3. **Security mindset** — always thinking about data leakage

---

## Failure Points List (16 points)
1. Frontend timeout waiting for response
2. Backend: invalid auth token
3. Agent: wrong tool selection
4. Agent: infinite loop
5. Prompt Resolver: wrong prompt version
6. MCP Server: timeout or error
7. Retrieval: irrelevant results
8. Access Filter: data leakage
9. LLM Gateway: model unavailable
10. LLM: hallucination
11. LLM: context overflow
12. Ingestion: parsing error
13. OCR: incorrect recognition
14. Weaviate: data not indexed
15. OLAP: query timeout or error
16. Langfuse: trace not recorded

## Top 15 Defect Patterns
1. Hallucination: made-up facts
2. Retrieval miss: needed doc not found
3. Stale context: outdated document used
4. Data leakage: others' docs visible
5. Prompt regression: quality dropped after change
6. System prompt leakage: instructions visible to user
7. Tool misselection: wrong MCP server called
8. Infinite agent loop
9. Context overflow: prompt truncated
10. Missing metadata: doc without access level
11. OCR errors: incorrectly recognized text
12. Query injection: malicious SQL passed
13. Cross-app contamination: one app's data visible in another
14. Partial response: not all tools completed
15. Noisy neighbor: performance degraded

## Highest QA-Risk Zones
1. **Policy/Access Filter** — data leakage = critical
2. **Agent Runtime decision loop** — tool selection, error handling
3. **Prompt versioning** — wrong version = regression
4. **Ingestion metadata** — wrong access level = data leakage
5. **LLM response quality** — hallucinations, incomplete answers