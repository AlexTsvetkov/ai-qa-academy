# Module 8: Ingestion Pipeline, OCR, Document Processing

## Module Metadata
- **Duration:** 3 days (Week 5-6)
- **Goal:** Understand ingestion pipeline, OCR, chunking, data quality testing
- **Prerequisites:** Modules 1-7
- **Outcome:** QA can test document loading, OCR, indexing

---

## Lesson 8.1: Ingestion Pipeline

### Architecture
```
Data Sources (Handbook, File Share, Matter DB)
→ Ingestion API (REST)
→ Job Orchestration → Work Queue (Redis/RQ)
→ Ingestion Workers (Python):
   1. Parse document (PDF, DOCX, HTML)
   2. OCR (if scan) — via /ocr endpoint
   3. Chunking (split into fragments)
   4. Embedding generation — via /embed endpoint
   5. Metadata enrichment
   6. Index into Weaviate
```

### What to Test Per Stage

**Parsing:** Document correctly read, text extracted
**Chunking:** Reasonable size, no mid-sentence splits
**Embedding:** Created for each chunk, correct dimensions
**Metadata:** Source, date, author, department, access level correct
**Indexing:** Chunks in Weaviate, searchable, correct count

---

## Lesson 8.2: OCR Testing (Release 3)

```
Scan → Ingestion Worker → POST /ocr (PaddleOCR) → Text → Chunking → Embedding → Weaviate
```

| Test | Expected |
|------|----------|
| OCR-01: Clear scan | 95%+ text recognized correctly |
| OCR-02: Poor quality scan | Partial recognition + warning |
| OCR-03: Scan with tables | Table structure recognized |
| OCR-04: Multilingual document | Correct recognition |
| OCR-05: Empty page | No empty chunk created |
| OCR-06: Very large file (100+ pages) | Processing or graceful limit |
| OCR-07: Unsupported format | Correct error |

### Typical OCR Defects
1. Number/letter confusion (0↔O, 1↔l)
2. Lost table structure
3. Wrong encoding characters
4. Skipped header/footer text
5. Duplicate text from watermarks

---

## Lesson 8.3: Document Lifecycle Testing

**Upload:** API accepts → Job created → Chunks indexed → Retrievable
**Update:** New version uploaded → Old chunks deleted → New indexed → Retrieval returns new
**Delete:** Delete API called → Chunks removed → Not in retrieval → No orphaned metadata
**Batch:** 100+ docs → All indexed → Partial failures don't block others
**Reindex:** Data available during/after → All docs present → Embeddings recalculated

---

## Module 8 Quiz (with answers)

**1.** Ingestion pipeline stages? **b) Parse → OCR (if needed) → Chunk → Embed → Index** ✅
**2.** What is chunking? **b) Splitting document into fragments for indexing** ✅
**3.** Critical ingestion defect? **b) Wrong access metadata → data leakage** ✅
**4.** After document deletion verify? **b) Chunks removed + not returned in retrieval** ✅
**5.** Typical OCR defect? **b) Number/letter confusion (0↔O, 1↔l)** ✅

### Practical Assignment 8.1

**Task:** Create checklist for end-to-end testing of new document upload to KB. Minimum 15 checks.

**Model Answer:**

**Upload:** 1) API accepts (200 OK) 2) Job created (ID returned) 3) Invalid format → error 4) Too large → limit error 5) Duplicate → defined behavior

**Processing:** 6) Job status trackable 7) Text extracted correctly 8) OCR (if scan) works 9) Chunks reasonable size 10) Embedding created

**Indexing:** 11) Chunks in Weaviate 12) Metadata correct 13) Chunk count matches doc size

**Retrieval:** 14) Topic search finds new chunks 15) Access filter works 16) LLM answer uses new document

**Errors:** 17) Parse error → graceful fail 18) Embedding error → retry or report 19) Index error → no partial data

**Evaluation:** 15+ checks covering all pipeline stages; positive and negative scenarios included.