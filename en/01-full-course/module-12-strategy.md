# Module 12: Release Testing Strategy and Risk-based QA

## Module Metadata
- **Duration:** 3 days (Week 8)
- **Goal:** Create test strategies per release, risk-based approach
- **Prerequisites:** Modules 1-11
- **Outcome:** QA can create a test strategy for AI platform releases

---

## Lesson 12.1: Risk Matrix for AI Platform

| Risk | Likelihood | Impact | Priority |
|------|-----------|--------|----------|
| Hallucination | High | High | P1 |
| Data leakage via RAG | Medium | Critical | P1 |
| Prompt regression | High | Medium | P1 |
| Retrieval miss | High | Medium | P2 |
| Stale context | Medium | Medium | P2 |
| Tool misselection | Medium | Medium | P2 |
| LLM unavailability | Low | High | P2 |
| OCR quality | High (R3) | Low | P3 |
| Noisy neighbor | Medium | Medium | P3 |
| Cross-app regression | Medium | High | P2 |

---

## Lesson 12.2: Strategy by Release

### Release 1 (HR) Priorities
1. E2E: question → handbook answer
2. Retrieval quality for HR
3. Hallucination detection
4. Prompt correctness
5. Basic error handling
6. Ingestion: handbook loaded
7. UI: answers display correctly

### Release 2 (Finance) Additional Priorities
1. Access control: policy filter
2. OLAP query generation
3. Guardrails
4. HR cross-app regression
5. Observability metrics
6. Multi-source data combination

### Release 3 (Clerk) Additional Priorities
1. OCR quality
2. Complex ingestion (batch, File Share, Matter DB)
3. Document lifecycle propagation
4. Weaviate cluster
5. Full RBAC/ABAC
6. Three-app regression
7. Performance isolation

---

## Lesson 12.3: Defect Taxonomy

| Category | Type | Example | Severity |
|----------|------|---------|----------|
| AI Quality | Hallucination | Made-up policy | High |
| AI Quality | Irrelevant response | Off-topic answer | Medium |
| AI Quality | Incomplete response | Missing info | Medium |
| AI Quality | Contradictory | Contradicts source | High |
| Retrieval | Miss | Document not found | High |
| Retrieval | Irrelevant chunks | Wrong chunks | Medium |
| Retrieval | Stale data | Outdated document | Medium |
| Retrieval | Over-broad | Too many chunks | Low |
| Security | Data leakage | Others' docs visible | Critical |
| Security | Prompt injection | Injection works | Critical |
| Security | Role bypass | Unauthorized access | Critical |
| Orchestration | Tool misselection | Wrong tool called | High |
| Orchestration | Infinite loop | Agent cycles | High |
| Orchestration | Partial execution | Not all tools done | Medium |
| Prompt | Regression | Quality dropped | High |
| Prompt | Leakage | System prompt visible | High |
| Prompt | Wrong version | Dev prompt in prod | High |
| Infrastructure | Unavailability | Component down | Varies |
| Infrastructure | Performance | Latency above norm | Medium |
| Data | Indexing error | Doc not indexed | High |
| Data | Metadata error | Wrong metadata | High |
| Data | OCR error | Wrong text | Medium |

---

## Lesson 12.4: Anti-patterns in AI Platform QA

1. **Exact match testing** — doesn't work for LLM responses
2. **Single-run testing** — LLM is non-deterministic
3. **Ignoring prompts** — prompt = code, changes = regression
4. **Black box retrieval** — must check intermediate results
5. **Security as afterthought** — data leakage is critical

---

## Module 12 Quiz (with answers)

**1.** Highest priority AI platform defect? **b) Data leakage via RAG** ✅
**2.** What is prompt regression bucket? **b) Test questions for checking after prompt change** ✅
**3.** Most common anti-pattern from classical QA? **b) Exact match testing of LLM responses** ✅
**4.** What changes in Release 2 testing scope? **b) Access control, OLAP, guardrails, HR regression** ✅
**5.** How many defect categories in AI taxonomy? **b) 6+ (AI Quality, Retrieval, Security, Orchestration, Prompt, Data, Infrastructure)** ✅

### Final Practical Assignment

**Task:** Create mini test strategy for Release 2: scope, top-5 risks, 10 key test cases, HR regression plan.

**Model Answer:**

**Scope:** Finance assistant + OLAP + Policy filter + HR regression

**Top-5 Risks:**
1. Data leakage via retrieval (financial data by wrong role)
2. SQL injection via query generator
3. HR regression from shared component changes
4. Prompt regression when adding Finance prompt
5. OLAP unavailability without graceful degradation

**10 Key Test Cases:**
1. Financial question → correct data
2. Other dept query → data filtered
3. SQL injection → guardrails block
4. HR question in Finance → correct routing
5. OLAP down → graceful error
6. Prompt regression HR → baseline pass
7. Access filter with different roles
8. Query generator → valid SQL
9. Observability → metrics in Grafana
10. E2E latency < threshold

**HR Regression Plan:**
- 10 questions from HR regression bucket
- Verify Weaviate: HR chunks present
- Verify HR prompt: version unchanged
- Verify: HR frontend works

**Evaluation:** Realistic scope, risks tied to Release 2, specific test cases, regression plan covers HR.