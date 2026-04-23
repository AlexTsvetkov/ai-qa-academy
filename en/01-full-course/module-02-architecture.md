# Module 2: Application Architecture — HR / Finance / Clerk

## Module Metadata
- **Duration:** 4 days (Week 1-2)
- **Goal:** Understand three business applications, shared/unique components, release evolution
- **Prerequisites:** Module 1
- **Outcome:** QA understands what to test in each application and their interconnections

---

## Lesson 2.1: Three Applications, One Platform

### Business Applications

**AI HR Assistant (Release 1):** Answers HR questions from employee handbook
**AI Finance Assistant (Release 2):** Answers financial questions using RAG + OLAP
**AI Clerk (Release 3):** Works with matters, documents, metadata using RAG + OCR

### Shared Platform Components

| Component | HR (R1) | Finance (R2) | Clerk (R3) |
|-----------|---------|--------------|------------|
| Frontend | ✅ | ✅ | ✅ |
| Backend | ✅ | ✅ | ✅ |
| Agent Runtime | ✅ | ✅ | ✅ |
| Prompt Registry | ✅ | ✅ | ✅ |
| LLM Gateway | ✅ | ✅ | ✅ |
| Weaviate | Single node | Single node | Cluster |
| OCR | ❌ | ❌ | ✅ |
| OLAP / Query Gen | ❌ | ✅ | ❌ |
| Policy/Access Filter | Basic | ✅ | ✅ |
| Observability | Basic | Prometheus/Grafana | Full stack |

### QA Risks of Shared Platform
1. Shared component regression
2. Noisy neighbor performance impact
3. Cross-contamination in shared Weaviate
4. Shared LLM resource competition
5. Prompt versioning conflicts

## Lesson 2.2-2.4: Release Evolution

### Release 1 (HR) Test Focus
- E2E: question → handbook-based answer
- Retrieval quality for HR questions
- Hallucination detection
- Basic error handling, ingestion, UI

### Release 2 (Finance) New Test Zones
- OLAP query generation and guardrails
- Policy/Access filtering
- Cross-app regression (HR still works?)
- Prometheus/Grafana metrics

### Release 3 (Clerk) New Test Zones
- OCR quality
- Complex document pipelines (batch, File Share, Matter DB)
- Weaviate cluster
- Full RBAC/ABAC
- Three-app regression

---

## Module 2 Quiz (with answers)

**1.** How many business applications use the platform? **c) 3** ✅
**2.** Which component appears only in Release 3? **c) OCR (PaddleOCR)** ✅
**3.** What is "noisy neighbor"? **b) One app's load affects another's performance** ✅
**4.** What Weaviate type in Release 3? **b) Cluster** ✅
**5.** Main QA risk when deploying Release 2? **b) HR regression due to shared component changes** ✅

### Practical Assignment 2.1
**Task:** Create HR regression checklist for after Release 2 deploy (10+ items).

**Model Answer:**
1. HR frontend loads without errors
2. Vacation question returns correct answer from handbook
3. Dress code question returns correct answer
4. Out-of-handbook question handled correctly (no hallucination)
5. Response time within acceptable limits (<10 sec)
6. Langfuse trace created for HR requests
7. Weaviate contains HR chunks (not overwritten)
8. HR prompt at correct version
9. LLM Gateway handles HR requests (not just Finance)
10. LLM error shows user-friendly message in HR UI
11. Chat history works
12. Special characters in questions handled correctly