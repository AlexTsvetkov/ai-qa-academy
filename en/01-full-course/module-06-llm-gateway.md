# Module 6: LLM Gateway and Model Orchestration

## Module Metadata
- **Duration:** 2 days (Week 4)
- **Goal:** Understand LLM Gateway, model routing, model types
- **Prerequisites:** Modules 1-5
- **Outcome:** QA understands gateway routing, endpoints, can test model layer

---

## Lesson 6.1: What is LLM Gateway

LLM Gateway is a **proxy server between agent and models** (like an API Gateway in microservices).

**Functions:**
- Route requests to correct model
- Service authentication (who can call models)
- Traffic shaping (load limiting, queues)
- Unified interface for different models

### Gateway Endpoints

| Endpoint | Purpose | Model | Used For |
|----------|---------|-------|----------|
| `/chat` | Text generation | vLLM + Llama 3 | Answering questions |
| `/embed` | Create embeddings | HuggingFace TEI | KB search, indexing |
| `/ocr` | Text recognition | PaddleOCR | Processing scans (R3) |

### Models on Platform

- **Llama 3 Scout / Llama 3** (via vLLM): Main model for answer generation
- **Lightweight LLM**: Lighter model for simple tasks (classification, routing)
- **HuggingFace TEI**: Embedding model for indexing and search
- **PaddleOCR**: OCR model for text recognition from images (Release 3)

---

## Lesson 6.2: Gateway Test Cases

| Test | Description | Expected |
|------|-----------|----------|
| GW-01 | POST /chat with valid prompt | 200 + text response |
| GW-02 | POST /embed with text | 200 + number vector |
| GW-03 | POST /ocr with image | 200 + recognized text |
| GW-04 | Request without auth token | 401 Unauthorized |
| GW-05 | /chat when vLLM down | 503 + proper error |
| GW-06 | Exceeding max_tokens | Handling or proper error |
| GW-07 | Very long prompt (>context window) | 400 or graceful truncation |

### Authentication Testing
- Only authorized services can call Gateway
- Without token → 401; invalid token → 401/403; correct token → 200

### Traffic Shaping Testing
- Rate limiting: too many requests → 429
- Queue: overloaded requests wait, not dropped

### Routing Testing
- /chat → vLLM (not TEI, not PaddleOCR)
- /embed → TEI (not vLLM)
- /ocr → PaddleOCR (not vLLM)

---

## Lesson 6.3: Model Parameters

**temperature** (0.0-2.0): 0.0 = deterministic; 1.0+ = creative/unpredictable
**max_tokens**: Maximum response length in tokens
**top_p / top_k**: Sampling parameters affecting diversity

### QA Strategy for Parameters
- For quality testing: use temperature=0 for reproducibility
- For regression testing: fix model parameters
- When parameters change: run regression bucket

---

## Module 6 Quiz (with answers)

**1.** What endpoints does LLM Gateway support? **b) /chat, /embed, /ocr** ✅
**2.** What does temperature control? **b) Creativity/randomness of LLM responses** ✅
**3.** Which model for /embed endpoint? **c) HuggingFace TEI** ✅
**4.** Request to Gateway without auth token? **b) 401 Unauthorized** ✅
**5.** What is vLLM? **b) Optimized inference container for running Llama 3** ✅

### Practical Assignment 6.1
**Task:** Write 5 test scenarios for LLM Gateway authentication and error handling.

**Model Answer:**
1. Valid service token → 200 response with LLM output
2. Expired service token → 401 or 403
3. No auth header → 401
4. Valid token but vLLM container down → 503 with informative error body
5. Valid token, request to /ocr but PaddleOCR not deployed (R1/R2) → 404 or 503 with clear message

**Evaluation:** 5 scenarios covering auth success, auth failure variants, and backend unavailability.