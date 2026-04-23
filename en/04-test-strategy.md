# QA Test Strategy for Enterprise AI Platform

## 4.1 Test Scope

### In Scope:
- UI testing for all three applications (HR, Finance, Clerk)
- API testing for backend endpoints
- Agent Runtime: orchestration correctness, tool selection
- MCP integrations: tool invocation, error handling, chaining
- RAG/KB: retrieval quality, access filtering, relevance
- Ingestion: document lifecycle, OCR, batch processing
- Security: authentication, RBAC/ABAC, data leakage
- Observability: traces, logs, metrics correctness
- Prompt testing: regression, injection, versioning
- Graceful degradation: failure handling per domain
- Cross-app regression per release

### Out of Scope:
- ML model training/evaluation (ML team)
- Prompt authoring (Product/ML team)
- Infrastructure setup (DevOps)
- Model benchmarking (ML team)

### Assumptions:
- Test environments with production-like data available
- Test users with different roles provided
- Access to Langfuse, Grafana, Weaviate API granted

## 4.2 Test Levels
- **UI**: Chat functionality, markdown rendering, error handling
- **API**: REST endpoints, validation, response codes, auth
- **Agent**: Prompt resolution, tool selection, decision loop, traces
- **MCP**: Tool invocation, parameters, timeouts, fallback, chaining
- **RAG/KB**: Retrieval relevance, completeness, access filtering
- **Ingestion**: Parsing, OCR, chunking, embedding, metadata, indexing
- **Security**: AD auth, RBAC/ABAC, document access, injection resistance
- **Observability**: Trace creation, log correctness, metric accuracy

## 4.3 AI-Specific Testing
| Defect Type | How to Test | Severity |
|-------------|------------|----------|
| Hallucination | Check answer against source docs | High |
| Prompt regression | Regression bucket before/after | High |
| Retrieval miss | Known doc → verify found | High |
| Irrelevant context | Check chunks in trace | Medium |
| Stale context | Update doc → check answer | Medium |
| Access leakage | Same query, different roles | Critical |
| Tool misuse | Check tool calls in trace | High |
| Invalid orchestration | Complex queries + trace | High |

## 4.4 RAG Testing
- Indexing correctness, metadata, reindexing, deletion propagation
- Access filter correctness, retrieval relevance/completeness, latency

## 4.5 MCP Testing
- Correct/wrong tool selection, missing tools, malformed responses
- Timeouts, fallback paths, multi-tool orchestration, cross-domain

## 4.6 Security Testing
- AD auth flow, unauthorized access, privilege boundaries
- Role leakage, sensitive doc exposure, prompt/retrieval/query-based leakage

## 4.7 Non-Functional Concerns
- Reliability, graceful degradation, logging coverage
- Traceability, observability completeness, operability, testability

## 4.8 Release-Aware Strategy
- **R1 (HR):** E2E, retrieval, hallucinations, ingestion, UI
- **R2 (Finance):** Access control, OLAP, guardrails, HR regression, observability
- **R3 (Clerk):** OCR, complex ingestion, cluster, full RBAC, three-app regression

## 4.9 Deliverables
- Smoke/regression checklists per app
- Exploratory charters per feature area
- Access control matrix, MCP tool selection matrix, failure domain matrix
- Regression buckets per app and per prompt
- Defect taxonomy and bug triage guidance

## Risk Matrix
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Hallucination | High | High | Regression bucket, prompt testing |
| Data leakage | Medium | Critical | Access matrix, role-based tests |
| Prompt regression | High | Medium | Prompt regression bucket |
| Retrieval miss | High | Medium | Retrieval test suite |
| Cross-app regression | Medium | High | Per-app regression suites |

## Bug Triage Guidance
- **Critical:** Data leakage, prompt injection success, system crash
- **High:** Hallucination with wrong facts, retrieval miss, tool misselection
- **Medium:** Incomplete answer, stale context, slow response
- **Low:** Formatting issue, minor OCR error, cosmetic UI issue

## Anti-Patterns in AI Platform QA
1. Exact match assertions for LLM responses
2. Ignoring retrieval — testing only final answer
3. Security as afterthought
4. No prompt tracking
5. Single-run testing
6. No trace analysis
7. Copy-paste from classical QA without adaptation