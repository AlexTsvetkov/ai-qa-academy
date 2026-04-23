# Module 7: RAG, Knowledge Base, and Retrieval

## Module Metadata
- **Duration:** 4 days (Week 5)
- **Goal:** Deep understanding of RAG pipeline, retrieval, Weaviate, relevance testing
- **Prerequisites:** Modules 1-6
- **Outcome:** QA can test retrieval quality, access filtering, knows RAG defect patterns

---

## Lesson 7.1: RAG Pipeline in Detail

### Query Plane (on each user request):
```
User question → Agent → MCP Client → MCP Server (retrieval)
→ KB Query REST API → Retrieval Adapter
→ Policy/Access Filter (checks user permissions)
→ Weaviate (vector search, top-K) → Chunks returned to agent
→ Inserted into prompt → LLM generates answer
```

### Key Parameters
- **top-K**: How many chunks to return (small = may miss info, large = noise/overflow)
- **Similarity threshold**: Minimum relevance score for returning a chunk

---

## Lesson 7.2: Weaviate as Vector Database

Weaviate stores:
- **Chunks** — document text fragments
- **Vectors** — embedding numerical representations
- **Metadata** — author, date, department, access level, source

### Retrieval Test Cases

| ID | Scenario | Expected |
|----|----------|----------|
| RAG-01 | Question on topic in KB | Relevant chunks returned |
| RAG-02 | Question with no KB match | Empty/low-score results |
| RAG-03 | Exact quote from document | Exact match in top results |
| RAG-04 | Synonym question | Semantic search finds correct chunk |
| RAG-05 | Question with typo | Reasonable tolerance |
| RAG-06 | After document deletion | Deleted doc not returned |
| RAG-07 | After document update | New version in results |

---

## Lesson 7.3: Access Filtering in Retrieval

Policy/Access Filter checks:
1. Who is the user? (from AD)
2. What role/department?
3. What metadata on chunk (access_level, department)?
4. Is access permitted?

### Access Filtering Test Cases

| ID | Scenario | Expected |
|----|----------|----------|
| ACL-01 | HR employee searches HR docs | Access granted |
| ACL-02 | HR employee searches financial docs | Docs filtered out |
| ACL-03 | Executive searches all docs | Access per role |
| ACL-04 | Document without access metadata | Defined behavior |
| ACL-05 | User without role | Minimal access or denial |

### Critical Defects
1. **Data leakage**: User sees others' documents — CRITICAL
2. **Over-filtering**: User can't see own documents — HIGH
3. **Missing metadata**: Doc without access tags — HIGH
4. **Role escalation**: Regular employee sees executive docs — CRITICAL

---

## Lesson 7.4: Evaluating Retrieval Quality

- **Relevance**: Are found chunks related to question?
- **Completeness**: Are all needed chunks