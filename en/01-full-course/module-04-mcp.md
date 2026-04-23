# Module 4: MCP (Model Context Protocol) for QA

## Module Metadata
- **Duration:** 3 days (Week 3)
- **Goal:** Understand MCP architecture and test tool orchestration
- **Prerequisites:** Modules 1-3
- **Outcome:** QA understands client-server MCP model and can test tool invocation

---

## Lesson 4.1: What is MCP

**Analogy:** MCP is like a USB port for the AI agent:
- Agent = computer
- MCP = standard interface (USB)
- MCP Servers = devices (mouse, keyboard, printer)
- Agent calls different "devices" through a unified protocol

### MCP Servers on Our Platform
1. **Retrieval tools** — Knowledge Base search
2. **Query generation** — SQL/MDX for OLAP
3. **Custom tools** — other client-provided functionality

## Lesson 4.2: MCP Testing Categories

### 1. Correct Tool Selection
Agent picks right tool for question type. Verify via trace.

### 2. Wrong Tool Selection
Agent picks wrong tool. Negative testing + trace verification.

### 3. Missing Tool
Tool not registered/unavailable → graceful degradation.

### 4. Malformed Tool Response
Invalid JSON from tool → agent handles gracefully.

### 5. Tool Timeout
Tool doesn't respond → timeout handling verified.

### 6. Multi-tool Orchestration
Multiple tools called sequentially → all results combined.

### 7. Fallback Paths
Primary tool fails → fallback behavior exists?

### 8. Cross-domain Retrieval
Query spans multiple domains → correct tools for each.

## Lesson 4.3: MCP Test Cases

| ID | Scenario | Expected |
|----|----------|----------|
| MCP-01 | HR question → retrieval tool | Trace shows retrieval call |
| MCP-02 | Budget question → query generator | Trace shows query gen call |
| MCP-03 | Retrieval server down | Graceful error to user |
| MCP-04 | Query gen timeout | Timeout handling, friendly message |
| MCP-05 | Empty tool response | Agent: "no information found" |
| MCP-06 | Invalid JSON from tool | Agent handles deserialization error |
| MCP-07 | Multi-tool query | Both tools called, results combined |

---

## Module 4 Quiz (with answers)

**1.** What is an MCP Server? **b) External tool callable via MCP protocol** ✅
**2.** What is tool chaining? **b) Sequential invocation of multiple tools** ✅
**3.** Which MCP Servers exist