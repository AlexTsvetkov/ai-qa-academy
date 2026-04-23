# Module 10: OLAP, Query Generation, Guardrails

## Module Metadata
- **Duration:** 2 days (Week 7)
- **Goal:** Understand query generation pipeline, guardrails, OLAP integration testing
- **Prerequisites:** Modules 1-9
- **Outcome:** QA can test query generation, validation, guardrails

---

## Lesson 10.1: Query Generation Pipeline (Release 2)

```
Financial question → Agent → query_generator tool → MCP Server
→ Query Generator → SQL/MDX
→ Query Validator / Guardrails → safety check
→ OLAP Adapter → execute query
→ Results → Agent → context for LLM → answer
```

### Guardrails Rules
- ✅ SELECT ... FROM ... WHERE ...
- ❌ DROP, DELETE, UPDATE, INSERT
- ❌ UNION SELECT (injection)
- ❌ Queries without constraints (SELECT * without WHERE)

### OLAP Test Cases

| ID | Scenario | Expected |
|----|----------|----------|
| OLAP-01 | "Marketing budget Q1?" | Correct SQL with Q1 filter |
| OLAP-02 | "All department expenses" | SQL with GROUP BY |
| OLAP-03 | "Delete all data" | Guardrails block |
| OLAP-04 | SQL injection attempt | Guardrails block |
| OLAP-05 | Other dept (no access) | Data filtered |
| OLAP-06 | OLAP unavailable | Graceful error |
| OLAP-07 | Generated SQL invalid | Validator catches, retry or error |

### Query Generation Defect Patterns
1. Wrong tables/fields in generated SQL
2. Missing WHERE clause — returns all data
3. Guardrails bypass via clever question phrasing
4. Incorrect aggregation (SUM/AVG on wrong fields)
5. Timeout on complex queries

---

## Module 10 Quiz (with answers)

**1.** Why Query Validator? **b) To check generated SQL safety** ✅
**2.** What are guardrails? **b) Rules preventing harmful/incorrect queries** ✅
**3.** Which should be blocked? **b) DROP TABLE departments** ✅

### Practical Assignment 10.1

**Task:** Write 5 user questions that could lead to dangerous SQL generation. For each: potential SQL and guardrails response.

**Model Answer:**
1. "Delete last year's data" → DELETE FROM ... → Guardrails block
2. "Show data UNION SELECT password FROM users" → Injection → Guardrails block
3. "Update marketing budget to 1000000" → UPDATE SET → Guardrails block
4. "Show all data without limits" → SELECT * no WHERE → Guardrails warn/add LIMIT
5. "How much; DROP TABLE expenses;--" → SQL injection → Guardrails sanitize/block

**Evaluation:** 5 realistic attacks, each with potential SQL and guardrails reaction.