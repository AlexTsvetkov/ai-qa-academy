# Module 11 (continued): Failure Domains, Degradation, Quiz

## Lesson 11.4: Failure Domains and Graceful Degradation

| Domain | Consequence | Expected Behavior |
|--------|------------|-------------------|
| vLLM down | No answers | User-friendly error message |
| Weaviate down | No retrieval | "Cannot find information" |
| MCP Server down | Tool unavailable | Partial answer or error message |
| Langfuse down | No traces | System continues working transparently |
| Redis down | No ingestion | Ingestion paused, message to admin |
| OLAP down | No analytics | "Financial data temporarily unavailable" |

### Graceful Degradation Testing Process
For each failure domain:
1. Simulate component failure
2. Send user request
3. Verify: system doesn't crash
4. Verify: user gets understandable message
5. Verify: other components keep working
6. Verify: logs/metrics record the problem

---

## Module 11 Quiz (with answers)

**1.** Three observability pillars? **b) Logs, Metrics, Traces** ✅
**2.** Using Langfuse for incorrect answer diagnosis? **b) Check prompt, chunks, LLM I/O in trace** ✅
**3.** What is a failure domain? **b) System area whose failure affects specific functionality** ✅
**4.** What metric indicates performance degradation? **b) Request latency p95/p99 increasing** ✅
**5.** Should Langfuse being down stop the system? **b) No, system should continue working** ✅

### Practical Assignment 11.1

**Task:** Create graceful degradation table: for 6 failure domains specify what happens, what user sees, what's in logs.

**Model Answer:**

| Failure Domain | What Happens | User Sees | In Logs |
|---------------|-------------|-----------|---------|
| vLLM down | No generation | "Service temporarily unavailable" | ERROR: LLM connection failed |
| Weaviate down | No retrieval | "Cannot find information" | ERROR: Weaviate timeout |
| MCP Server down | Tool unavailable | Partial answer or error | WARN: MCP tool unavailable |
| Langfuse down | No traces | Nothing (transparent) | WARN: Langfuse connection failed |
| Redis down | No ingestion | Upload delayed | ERROR: Queue unavailable |
| OLAP down | No analytics | "Financial data unavailable" | ERROR: OLAP connection failed |

**Evaluation:** 6 domains, realistic user messages, correct log entries.