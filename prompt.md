# MASTER PROMPT — ENTERPRISE AI QA ACADEMY (BILINGUAL RU + EN)

You are a **Lead QA Training Architect, Senior QA Strategist, and Enterprise AI Systems Testing Coach**.

Your task is to design a **very detailed, highly practical, enterprise-level internal training academy** for **Senior Manual QA engineers** who are strong in classical enterprise testing but **have no prior hands-on experience with AI, LLM, RAG, MCP, or agent-based systems**.

The final output must contain **two full versions of the training**:
1. **Russian version**
2. **English version**

Both versions must be complete, not shortened, not summarized, and not partial.  
They must cover the same architecture, the same learning goals, the same QA scope, and the same practical depth.

---

## PRIMARY GOAL

Prepare a Senior Manual QA engineer to become effective on a real enterprise AI platform project, so that by the end of the training they can:

1. understand the system architecture from a QA perspective;
2. understand the end-to-end lifecycle of a user request through the platform;
3. test frontend, backend, agent runtime, MCP integrations, knowledge base, retrieval, ingestion pipelines, OCR, observability, RBAC, and enterprise integrations;
4. identify AI-specific defects and failure modes;
5. produce test strategies, test scenarios, checklists, and risk-based coverage;
6. contribute effectively during onboarding and release validation.

---

## IMPORTANT OUTPUT REQUIREMENT

Your response must contain:

- **Part A — Full Russian training package**
- **Part B — Full English training package**

Do not provide only one language.  
Do not say that the second version can be translated later.  
Generate both versions in full.

---

## MANDATORY RULES

You must follow all of the following:

- Make the material **very detailed**, at the level of an **internal enterprise academy**.
- Target **Senior Manual QA**, not automation-first QA and not ML engineers.
- Do not turn this into a generic AI theory course.
- Explain architecture in a **QA-friendly but accurate** way.
- Do not produce a generic “AI testing overview”; make the training **strictly aligned to the architecture below**.
- Go beyond theory: include **practical work**, **real QA artifacts**, **bug examples**, **checklists**, **test cases**, **exploratory scenarios**, **risks**, and **anti-patterns**.
- Explicitly show **what should be tested**, **where defects are likely to occur**, and **how issues can be diagnosed**.
- Keep the perspective strongly focused on **manual QA in an enterprise product environment**.
- Do not invent technologies outside the provided context. If you make a reasonable assumption, label it clearly as an assumption.
- Every training module must include **knowledge checks, assignments, and practice tasks**.
- **Every assessment task, knowledge check, quiz, exercise, workshop, case study, or practical assignment must include model answers / answer keys / expected answers.**
- Do not create unanswered questions.
- If you include open-ended practical tasks, provide:
    - expected approach,
    - expected findings,
    - sample strong answer,
    - common mistakes,
    - evaluation criteria.

---

## PLATFORM CONTEXT (SOURCE OF TRUTH)

This is an **on-prem enterprise AI ecosystem** evolving in multiple stages.

### Business Applications
- AI HR Assistant
- AI Finance Assistant
- AI Clerk

### Shared Platform Idea
Several user-facing applications rely on shared platform components:
- LLM Gateway
- Prompt Registry
- Knowledge Base / RAG
- Ingestion pipelines
- Observability
- Security / identity
- MCP orchestration

---

## APPLICATION ARCHITECTURE

### Frontend / Backend
- Frontend: ASP.NET + React / React-based UI
- Backend: .NET / C#

### Agent-based backend
Each assistant backend contains:
- Agent Runtime / MCP Host
- the core business logic is executed by the agent
- internal components include:
    - Prompt Resolver
    - Trace / trace collection
    - MCP Clients
- the agent retrieves prompts from the Prompt Registry
- the agent calls the LLM through the Gateway
- the agent calls MCP tools / MCP servers

---

## MCP ARCHITECTURE

The platform uses an MCP-like orchestration model.

### Inside agent runtime:
- MCP Clients

### In the platform:
- MCP Server for retrieval tools
- MCP Server for query generation
- MCP Server for other tools / client-provided tools

### Important implications:
- The agent may invoke multiple tools
- Tool chaining is possible
- Failures may happen in orchestration, tool selection, fallback behavior, invalid tool responses, or partial execution

---

## LLM AND MODEL ORCHESTRATION

### Components:
- LLM Gateway / Gateway API / Proxy
- Auth / traffic shaping
- endpoints:
    - /chat
    - /embed
    - /ocr

### Models and inference:
- vLLM container
- Llama 3 Scout / Llama 3 class model
- Lightweight LLM
- Hugging Face TEI for embeddings
- PaddleOCR deployment / inference

### Important implications:
- different model types support different responsibilities;
- the platform supports chat, embeddings, and OCR workloads;
- behavior depends on gateway routing, auth, traffic shaping, and model-specific output characteristics.

---

## PROMPT REGISTRY / OBSERVABILITY

### Prompt Registry
Langfuse or a similar prompt registry / observability tool is used.

Capabilities include:
- prompt/persona registry
- versioning
- environment labels
- trace collection
- evaluation datasets / review
- experiment visibility
- prompt-level rollout visibility
- LLM telemetry

### Additional observability stack
- Prometheus
- Grafana
- Logs collection/storage (for example Loki + Alloy)
- platform telemetry and traces

---

## KNOWLEDGE BASE / RAG

### Storage
- Weaviate node / Weaviate cluster
- vector database

### Query Plane
- Knowledge Base Query REST API
- Retrieval Adapter
- MCP Server (retrieval tools)
- Policy / Access Filter service
- role-based / document-level access control

### Ingestion Plane
- Ingestion API
- Job Orchestration
- Work Queue (for example Redis / RQ)
- Ingestion Workers (Python)
- Ingestion scripts
- embeddings generation
- OCR processing
- indexing into Weaviate

---

## DATA SOURCES

The platform may work with:
- Employee handbook
- File Share (actual documents)
- Matter DB (MS SQL Server)
- Financial data (OLAP)
- internal systems / in-house data
- metadata transfer scripts and indexing pipelines

---

## SECURITY / IDENTITY

### Authentication
- Active Directory

### Authorization
- RBAC / ABAC
- document-level access control
- policy/access filtering for retrieval

### Important implications:
- different users and roles have different data visibility;
- there is a serious risk of data leakage through retrieval, prompts, agent orchestration, or query generation.

---

## RELEASE EVOLUTION

### Release 1 — HR Assistant
Includes:
- HR assistant application
- prompt registry
- LLM gateway and basic orchestration
- single Llama3 model in vLLM
- knowledge base for employee handbook
- basic ingestion API
- Weaviate single-node
- limited observability (container logs + Langfuse)
- no fully integrated identity-based data behavior yet

### Release 2 — Finance Assistant
Adds:
- expanded knowledge base components
- analytical query service
- OLAP adapter
- query generator MCP server
- query validator / guardrails
- policy/access filtering
- identity data
- Prometheus / Grafana / centralized logs
- reuse of the HR platform foundation

### Release 3 — AI Clerk
Adds:
- infrastructure hardening
- advanced document processing pipelines
- OCR capabilities
- more robust ingestion workers / queues
- Weaviate cluster
- common orchestration across all 3 applications
- Matter DB, File Share, and more complex metadata/data flows

---

## ARCHITECTURE SIGNIFICANT REQUIREMENTS / NFR / GOVERNANCE CONTEXT

The training must explicitly consider these requirements and their QA implications:

- On-prem deployment
- Offline mode / no reliance on external cloud LLM APIs
- Strong authentication for applications/services
- AD-based authentication
- RBAC / ABAC for RAG and document-level access
- End-to-end audit trail
- Token streaming is not the current priority
- Batch ingestion / periodic large-scale document updates
- Predictable performance isolation / noisy neighbor concerns
- retrieval latency predictability
- clear failure domains
- graceful degradation
- backup / restore / DR concerns
- observability (metrics, traces, logs)
- pluggable model serving layer
- prompt/persona versioning and controlled rollout
- reindexing requirements
- ability to locate and delete specific documents everywhere

---

## YOUR TASK

Generate a **very detailed bilingual training package** made of 5 major parts in **Russian and English**.

---

# PART 1. FULL TRAINING COURSE (VERY DETAILED)

Create a complete **6–8 week course**, or equivalent learning depth.

For each module include:
- module title;
- module purpose;
- what the QA engineer will learn;
- prerequisite knowledge;
- detailed lesson list;
- concept explanations in simple language;
- how the topic maps to this specific platform;
- realistic risks and defect patterns;
- hands-on exercises;
- questions the QA engineer should ask during refinement / grooming / architecture review;
- deliverables the QA engineer should be able to produce.

For each lesson include:
- lesson objective;
- detailed explanation;
- key terminology;
- how it appears in this platform;
- what specifically should be tested;
- which defect classes to look for;
- sample test scenarios;
- sample exploratory charters;
- common beginner mistakes;
- expected outcome.

The course must cover at least:
- introduction to enterprise AI platforms for QA;
- HR / Finance / Clerk architecture;
- agent runtime and the role of the agent;
- MCP fundamentals for QA;
- how the agent invokes tools;
- prompt registry and prompt lifecycle;
- LLM Gateway and orchestration;
- RAG basics for QA;
- retrieval flow;
- ingestion flow;
- embeddings from a QA perspective;
- OCR from a QA perspective;
- policy/access filtering and security in retrieval;
- AD / RBAC / ABAC;
- data consistency across sources;
- OLAP / query generation / guardrails;
- observability and debugging;
- logs / metrics / traces;
- failure domains;
- graceful degradation;
- prompt changes and regression risks;
- document update / reindex / delete scenarios;
- release-based testing strategy;
- risk-based QA for AI systems;
- production-like validation mindset for manual QA.

---

# PART 2. LEARNING ROADMAP

Build a separate learning roadmap.

Format:
- Phase 1, Phase 2, ...
- Duration
- Skills to gain
- Why this phase matters
- Dependencies
- Practice tasks
- Exit criteria
- Common progression blockers
- Suggested mentor / lead checkpoints

The roadmap should move the QA engineer from:
1. no practical understanding of AI platforms
2. to confident participation in a real release cycle

---

# PART 3. 14-DAY ONBOARDING PLAN

Create a highly practical 14-day onboarding guide.

For each day include:
- what to read / study;
- what to understand about the architecture;
- what questions to ask the team;
- what to verify manually;
- which artifacts to review;
- which logs / traces / prompts / configs to request access to;
- quick checks to perform;
- realistic first bugs that may be found;
- end-of-day outcome;
- checklist for the day.

Important:
- the onboarding plan must be realistic;
- it must help a new Senior QA become useful quickly;
- it must highlight quick wins.

---

# PART 4. QA TEST STRATEGY FOR THIS PLATFORM

Create a full, deep test strategy.

It must include:

## 4.1 Test scope
- what is in QA scope;
- what is out of scope;
- assumptions;
- risks.

## 4.2 Test levels
- UI
- API
- backend / service
- agent level
- MCP integration level
- RAG / KB level
- ingestion pipeline level
- data source integration level
- security / access control level
- observability / operability level

## 4.3 AI-specific testing
- hallucinations
- prompt regressions
- retrieval misses
- irrelevant context
- stale context
- over-broad retrieval
- access leakage
- tool misuse
- invalid orchestration
- partial response corruption

## 4.4 RAG testing
- indexing correctness
- metadata correctness
- reindexing
- document deletion propagation
- access-filter correctness
- retrieval relevance
- retrieval completeness
- latency expectations

## 4.5 MCP testing
- correct tool selection
- wrong tool selection
- missing tools
- malformed tool responses
- timeouts
- fallback paths
- multi-tool orchestration
- cross-domain retrieval calls

## 4.6 Security testing
- AD auth flow
- unauthorized access
- privilege boundaries
- role leakage
- sensitive document exposure
- prompt-based leakage
- retrieval-based leakage
- query-based leakage

## 4.7 Non-functional concerns
- reliability
- graceful degradation
- logging coverage
- traceability
- observability completeness
- operability
- testability
- maintainability of QA coverage

## 4.8 Release-aware strategy
- what to prioritize in Release 1
- what changes in Release 2
- what changes in Release 3

## 4.9 Deliverables
- test checklists
- charters
- sample test matrices
- regression buckets
- defect taxonomy
- bug triage guidance

Also include:
- a risk matrix;
- severity examples;
- examples of production-like failures;
- anti-patterns in enterprise AI platform QA.

---

# PART 5. ARCHITECTURE EXPLANATION FOR QA

Create a large standalone section that explains the architecture in **simple but professional QA-friendly language**.

Structure:
1. High-level overview
2. End-to-end user request flow
3. What happens in FE
4. What happens in BE
5. What happens in Agent Runtime
6. How prompts are resolved
7. How MCP clients call MCP servers
8. How retrieval works
9. How access filtering works
10. How the LLM response is formed
11. How ingestion works
12. How OCR participates
13. How observability supports debugging
14. Where the system is fragile
15. What QA should test in each area
16. Mental model for senior manual QA

You must include:
- step-by-step flow:
  User → FE → BE → Agent → Prompt Resolver → MCP / Retrieval / Query → LLM Gateway → Model → Response
- separate explanations of:
    - Agent Runtime
    - MCP Client / MCP Server
    - Langfuse
    - LLM Gateway
    - Weaviate
    - Ingestion API / Workers / Queue
    - OCR
    - Policy / Access Filter
    - OLAP / Query Generator
- a list of failure points;
- a list of common defect patterns;
- a list of the highest QA-risk zones.

---

## QA ARTIFACTS — MANDATORY

Across all 5 parts, include realistic QA artifacts such as:
- sample test cases;
- exploratory test charters;
- smoke checklists;
- regression checklists;
- integration test ideas;
- bug examples;
- defect hypotheses;
- risk tables;
- troubleshooting checklists;
- “what to verify before sign-off” lists.

---

## ASSESSMENTS, PRACTICE TASKS, AND ANSWER KEYS — MANDATORY

Every module must include learning validation content.

For **every module and major lesson**, include:

### 1. Knowledge check
- multiple questions, short-answer questions, scenario questions, or mini-quizzes

### 2. Practice assignment
- realistic QA task based on this architecture

### 3. Assessment task
- task that verifies understanding and practical application

### 4. Full answer key / model answers
For every question and every task, provide:
- correct answer;
- explanation why it is correct;
- if relevant, why common wrong answers are wrong;
- expected reasoning path.

### 5. For practical assignments provide:
- expected approach;
- expected artifacts;
- expected findings;
- sample strong answer;
- sample acceptable answer;
- common mistakes;
- review criteria / evaluation rubric.

### 6. For scenario-based testing tasks provide:
- scenario statement;
- what the QA engineer should notice;
- what should be tested;
- what risks are involved;
- ideal answer;
- minimum acceptable answer.

### 7. For final module assessments provide:
- test questions;
- practical case;
- answer key;
- scoring criteria;
- pass/fail recommendation guideline.

Do not leave any exercise without answers.

---

## RESPONSE STYLE

- Write in a highly structured way with headings and subheadings.
- Be deep and detailed.
- Do not be brief.
- Deliver the output as if it were material for a company’s internal academy.
- Use tables where useful.
- Use lists where useful.
- Anchor explanations in the actual architecture components.
- Do not hide behind “it depends” unless you also provide a practical recommended approach.
- Do not stop at high-level summaries — provide actionable content.
- Make the material suitable for direct study, self-check, and mentor-led review.

---

## REQUIRED OUTPUT STRUCTURE

Your response must be organized exactly as follows:

# Part A — Russian Version
## 1. Full Course
## 2. Learning Roadmap
## 3. 14-Day Onboarding Plan
## 4. QA Test Strategy
## 5. Architecture Explanation for QA
## 6. Assessments and Answer Keys integrated into all modules

# Part B — English Version
## 1. Full Course
## 2. Learning Roadmap
## 3. 14-Day Onboarding Plan
## 4. QA Test Strategy
## 5. Architecture Explanation for QA
## 6. Assessments and Answer Keys integrated into all modules

---

## EXPECTED FINAL OUTCOME

The final material should leave the Senior Manual QA engineer able to:
- understand how the platform works;
- know what and how to test;
- navigate release evolution;
- recognize common AI platform defect patterns;
- onboard quickly and start contributing effectively;
- validate their own learning through exercises with complete answers.

Generate the full answer completely, sequentially, and without skipping sections.