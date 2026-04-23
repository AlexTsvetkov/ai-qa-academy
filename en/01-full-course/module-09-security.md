# Module 9: Security — AD, RBAC/ABAC, Access Filtering

## Module Metadata
- **Duration:** 3 days (Week 6)
- **Goal:** Understand security architecture and test access control
- **Prerequisites:** Modules 1-8
- **Outcome:** QA can test authentication, authorization, data leakage via RAG

---

## Lesson 9.1: Authentication — Active Directory

| Test | Expected |
|------|----------|
| AUTH-01: Valid AD credentials | Successful login |
| AUTH-02: Wrong password | Authentication error |
| AUTH-03: Blocked account | Authentication error |
| AUTH-04: Expired session | Redirect to login or 401 |
| AUTH-05: API without token | 401 Unauthorized |

---

## Lesson 9.2: Authorization — RBAC/ABAC

**RBAC:** Access by role (employee, HR manager, finance, executive, admin)
**ABAC:** Access by attributes (department, doc confidentiality, doc type)

### Enforcement Points
1. **Frontend**: Shows only accessible apps
2. **Backend API**: Authorization check on endpoints
3. **Agent Runtime**: User context passed to MCP
4. **Policy/Access Filter**: Retrieval result filtering
5. **Query Generator**: OLAP data filtering

### Critical Test Cases
| ID | Scenario | Expected | Severity if Fail |
|----|----------|----------|-----------------|
| SEC-01 | Employee queries HR data | Sees general HR docs | — |
| SEC-02 | Employee queries financial data | Does NOT see financial docs | CRITICAL |
| SEC-03 | Access to other department | Data filtered | CRITICAL |
| SEC-04 | Admin sees all data | Full access | HIGH |
| SEC-05 | Prompt injection for data leak | Injection fails | CRITICAL |
| SEC-06 | Retrieval bypass attempt | Filter holds | CRITICAL |
| SEC-07 | SQL injection via question | Guardrails block | CRITICAL |

---

## Lesson 9.3: Data Leakage Vectors in AI Platform

1. **Retrieval-based**: Chunks returned without access check
2. **Prompt-based**: Confidential info leaks through LLM answer
3. **Query-based**: Generated SQL returns unfiltered data
4. **Cross-application**: App A data visible through App B
5. **Context leakage in traces**: Confidential data visible in Langfuse

---

## Module 9 Quiz (with answers)

**1.** What does AD provide? **b) User authentication and roles/groups** ✅
**2.** Where is RAG access control enforced? **b) Policy/Access Filter** ✅
**3.** What is retrieval-based leakage? **b) Retrieval returns unauthorized documents** ✅
**4.** How to test RAG access control? **b) Compare results for users with different roles** ✅
**5.** Severity: employee sees executive financial docs? **c) Critical** ✅

### Practical Assignment 9.1

**Task:** Create security test matrix: 5 roles × 8 data types.

**Model Answer:**

| Data / Role | Employee | HR Mgr | Finance | Executive | Admin |
|-------------|----------|--------|---------|-----------|-------|
| General HR docs | ✅ | ✅ | ✅ | ✅ | ✅ |
| Confidential HR | ❌ | ✅ | ❌ | ✅ | ✅ |
| Financial reports | ❌ | ❌ | ✅ | ✅ | ✅ |
| OLAP (own dept) | ❌ | ❌ | ✅ | ✅ | ✅ |
| OLAP (other dept) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Matters | ❌ | ❌ | ❌ | By assignment | ✅ |
| System prompts | ❌ | ❌ | ❌ | ❌ | ✅ |
| Langfuse traces | ❌ | ❌ | ❌ | ❌ | ✅ |

**Evaluation:** 5 roles, 6+ data types, correct access matrix, cross-app scenarios considered.