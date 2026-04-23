# Module 1: Introduction to Enterprise AI Platforms for QA (Complete)

## Lesson 1.2: Components Through QA Eyes

**Backend (.NET/C#):** Server logic, request routing to Agent Runtime
- QA focus: REST endpoints, input validation, timeouts, auth context

**Agent Runtime:** The "brain" — decides how to process each request
- QA focus: tool selection, decision loop, error handling, traces

**Prompt Registry (Langfuse):** Prompt storage with versioning
- QA focus: active version, environment labels, prompt impact on quality

**LLM Gateway:** Proxy to language models with auth and traffic shaping
- QA focus: routing (/chat, /embed, /ocr), rate limiting, timeouts

**Knowledge Base (Weaviate):** Vector database with indexed documents
- QA focus: retrieval relevance, completeness, access control

**Ingestion Pipeline:** Document loading: parsing → chunking → embedding → indexing
- QA focus: parsing correctness, metadata, chunk quality

## Lesson 1.3: Five Fundamental Differences in AI Testing

### 1. Non-determinism
- Classical: input A → always output B
- AI: input A → output B₁, B₂, B₃... (similar but not identical)
- For QA: Cannot do exact text assertion. Check relevance, completeness, factual correctness.

### 2. No Exact Oracle
- Classical: Specification → exact expected result
- AI: Prompt + context = instruction, but result interpreted by model
- For QA: Create evaluation criteria: "must contain X", "must not contain Y"

### 3. New Defect Classes
- Classical: Functional bugs, UI bugs, performance, security
- AI: Hallucinations, retrieval miss, stale context, prompt regression, access leakage, tool misuse
- For QA: Learn AI defect taxonomy

### 4. Configuration as Code
- Classical: Logic in code, config in property files
- AI: Significant behavior defined by prompts, model parameters, retrieval settings
- For QA: Prompt change = potential regression

### 5. Multi-component Error Chains
- Classical: Bug usually in one component
- AI: Bad chunk → inaccurate embedding → irrelevant context → incorrect LLM answer
- For QA: Diagnose: "Problem in retrieval? prompt? model? data?"

## Lesson 1.4: QA Role in an AI Project

**Classical QA (remains):** UI, API, integration, security, regression testing

**New in AI QA:**
- LLM response quality evaluation
- Retrieval testing (does system find right documents?)
- Ingestion pipeline testing
- Prompt testing (how does prompt change affect answers?)
- Access control in RAG testing
- Graceful degradation testing
- Trace analysis

**QA Does NOT:** Train models, write prompts, configure model parameters, develop ML pipelines

---

## Module 1 Knowledge Check (10 Questions with Answers)

**1.** What is RAG?
- b) Pattern: context search + answer generation ✅
- RAG = Retrieval-Augmented Generation.

**2.** Why is AI system testing harder than classical?
- b) Results are non-deterministic and there's no exact oracle ✅

**3.** What is "hallucination" in LLM context?
- b) Generation of plausible but factually incorrect answer ✅

**4.** Which component orchestrates request processing?
- c) Agent Runtime ✅

**5.** What is an embedding?
- b) Numerical representation of text for semantic search ✅

**6.** Where are prompts stored?
- c) In Prompt Registry (Langfuse) ✅

**7.** What happens with stale documents in KB?
- b) User gets answer based on outdated information ✅

**8.** What three endpoints does LLM Gateway support?
- b) /chat, /embed, /ocr ✅

**9.** Root cause when user sees another department's documents?
- c) Error in Policy/Access Filter ✅

**10.** What is NOT a QA responsibility in an AI project?
- b) Training the language model ✅

**Pass criteria:** 8+/10 = proceed to Module 2

---

## Practical Assignment 1.1

**Task:** Create a table of 5 key differences between classical enterprise testing and AI platform testing. For each, provide: aspect, comparison, platform-specific example.

**Model Answer:**

| # | Aspect | Classical | AI | Platform Example |
|---|--------|-----------|-----|-----------------|
| 1 | Determinism | Same input → same output | Same input → different phrasing | "What's the dress code?" gives different text each time |
| 2 | Test oracle | Exact expected result | Quality criteria | Answer must contain "business casual" and reference handbook |
| 3 | Logic source | Application code | Code + prompt + data + model | Changing HR assistant prompt changes all response styles |
| 4 | Regression | Code changes only | Code + prompts + data + model changes | Reindexing handbook may change retrieval results |
| 5 | Diagnosis | Logs + stack trace | Logs + agent traces + prompt + context | Need Langfuse trace to see what context LLM received |

## Practical Assignment 1.2: Defect Classification

**Task:** For 5 defect examples, identify root component and diagnosis approach.

| Defect | Root Component | Diagnosis Start |
|--------|---------------|----------------|
| HR assistant says "No remote work policy" but policy exists | Retrieval/Ingestion | Check if doc in Weaviate → check retrieval query |
| Finance shows another dept's budget data | Policy/Access Filter | Check user role → check doc metadata → check filter logic |
| AI Clerk says "Can't find info" but doc exists | Retrieval/Embedding | Check doc in Weaviate → check search query → check embedding |
| After prompt update, no source references | Prompt Registry | Check active prompt version → compare with previous |
| Answer uses outdated document | Ingestion Pipeline | Check if reindex ran → check if old doc deleted |