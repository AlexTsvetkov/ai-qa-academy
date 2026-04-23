# Learning Roadmap: From Zero AI to Productive QA (Full)

## Phase 1: Foundations (Weeks 1-2)
**Duration:** 10 days | **Skills:** Fundamental AI platform understanding

**Study:** Modules 1-3 — LLM, RAG, embedding, agent, MCP, platform architecture

**Practice Tasks:**
1. Draw architecture diagram from memory
2. Create 20+ term glossary in own words
3. Describe request lifecycle (10 steps)
4. Classify 5 defect examples by component

**Exit Criteria:**
- ✅ Can explain platform architecture to a colleague
- ✅ Can name 5+ AI-specific defect types
- ✅ Can trace request from UI to LLM and back
- ✅ Passed Module 1-3 tests (8+/10)

**Common Blockers:** Not understanding non-determinism; trying exact match approach; not seeing prompts as "code"

**Mentor Checkpoint:** End of Week 2

---

## Phase 2: Core Components (Weeks 3-4)
**Duration:** 10 days | **Skills:** MCP, prompts, LLM Gateway

**Study:** Modules 4-6

**Practice Tasks:**
1. Create MCP testing matrix (9+ test cases)
2. Create prompt regression bucket (10 questions)
3. Write 5 prompt injection test cases
4. Analyze 3 Langfuse traces

**Exit Criteria:**
- ✅ Can explain MCP client-server model
- ✅ Can create prompt regression bucket
- ✅ Can conduct prompt injection testing
- ✅ Can read Langfuse traces

**Common Blockers:** No Langfuse access; not understanding tool chaining

**Mentor Checkpoint:** End of Week 4

---

## Phase 3: Data and Security (Weeks 5-6)
**Duration:** 10 days | **Skills:** RAG testing, ingestion, security

**Study:** Modules 7-9

**Practice Tasks:**
1. Create retrieval test suite (10 cases)
2. Create ingestion checklist (15+ checks)
3. Create security test matrix (5 roles × 8 data types)
4. Test document lifecycle (upload/update/delete)

**Exit Criteria:**
- ✅ Can evaluate retrieval quality
- ✅ Can test ingestion pipeline
- ✅ Can conduct access control testing
- ✅ Knows 5 data leakage vectors

**Common Blockers:** No test data; no Weaviate access; unclear access model

**Mentor Checkpoint:** End of Week 6

---

## Phase 4: Strategy and Practice (Weeks 7-8)
**Duration:** 10 days | **Skills:** OLAP, observability, test strategy

**Study:** Modules 10-12

**Practice Tasks:**
1. Create mini test strategy for one release
2. Create graceful degradation table (6 failure domains)
3. Conduct exploratory session with findings
4. Write AI-specific defect report

**Exit Criteria:**
- ✅ Can create release test strategy
- ✅ Can diagnose problems via Langfuse/Grafana
- ✅ Can conduct risk assessment
- ✅ Passed final Module 12 assignment

**Mentor Checkpoint:** End of Week 8 — final review of all artifacts

---

## Phase 5: Real Project (Week 9+)
**Duration:** Ongoing

**Activities:**
- Participate in grooming with AI-specific questions
- Execute current sprint testing
- Create and update test artifacts
- Share findings with team
- Develop regression buckets

**Success Criteria:**
- ✅ Independently found and reported AI-specific defect
- ✅ Created regression bucket for current application
- ✅ Participated in release validation
- ✅ Conducted access control security testing

---

## Mentor Recommendations

### Weekly Check-ins: 30 min 1-on-1 per week
### If QA is stuck:
1. Doesn't understand architecture → Joint walkthrough
2. Can't find bugs → Pair testing session
3. Unsure about criteria → Joint answer review
4. Overwhelmed by terms → Focus on "what does this mean for testing"

### Red Flags:
- QA tests AI like classical system (exact match)
- QA doesn't use Langfuse for diagnosis
- QA ignores security testing
- QA doesn't ask about prompts and data at grooming