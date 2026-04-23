# Module 4 (continued): MCP Testing and Knowledge Check

## Module 4 Quiz (with answers)

**1.** What is an MCP Server? **b) External tool callable via MCP protocol** ✅
**2.** What is tool chaining? **b) Sequential invocation of multiple tools by the agent** ✅
**3.** Which MCP Servers exist on our platform? **b) Retrieval, Query Generation, Custom Tools** ✅
**4.** How to check which tool agent called? **b) Look at trace in Langfuse** ✅
**5.** What should happen when MCP Server is unavailable? **b) Graceful degradation: user-friendly message or partial answer** ✅

## Practical Assignment 4.1

**Task:** Create an MCP testing matrix: for each MCP Server (retrieval, query gen, tools) write 3 positive and 3 negative scenarios.

**Model Answer:**

**Retrieval MCP Server:**
- ✅ Search by existing topic → relevant chunks returned
- ✅ Search with access filter → only permitted docs
- ✅ Search by exact phrase → exact match chunk
- ❌ Search when Weaviate down → graceful error
- ❌ Search with empty query → validation/empty result
- ❌ Search with corrupted index → error handling

**Query Gen MCP Server:**
- ✅ Simple financial query → correct SQL
- ✅ Query with grouping → GROUP BY in SQL
- ✅ Query for time period → WHERE with dates
- ❌ DROP TABLE request → guardrails block
- ❌ OLAP unavailable → graceful error
- ❌ Invalid SQL generated → query validator catches

**Custom Tools MCP Server:**
- ✅ Lookup matter by ID → matter data returned
- ✅ List documents for matter → document list
- ✅ Get metadata → correct metadata
- ❌ Matter not found → 404/empty result
- ❌ DB connection lost → graceful error
- ❌ Invalid ID format → validation

**Evaluation Criteria:** Minimum 3+3 per server; realistic scenarios; negatives cover different error types (unavailability, invalid data, security).

## Trace Analysis Checklist for MCP

- [ ] Were expected tools called?
- [ ] Tool parameters correct (search query, filters)?
- [ ] All tools returned results?
- [ ] Each tool call time within acceptable limits?
- [ ] Tool results used in final LLM prompt?
- [ ] No duplicate/unnecessary tool calls?