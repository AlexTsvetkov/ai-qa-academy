# Module 7 (continued): Retrieval Quality and Knowledge Check

## Lesson 7.4: Evaluating Retrieval Quality

- **Relevance**: Are found chunks related to the question?
- **Completeness**: Are all needed chunks found?
- **Position**: Most relevant chunks at the top of the list?

### Practical Evaluation Process
1. Prepare 10-20 test questions
2. For each: know which documents should be found
3. Execute search via API
4. Evaluate: found/not found, relevance, position
5. Create report

---

## Module 7 Quiz (with answers)

**1.** What is top-K in retrieval context? **b) Number of chunks returned in search** ✅
**2.** What does Weaviate store? **b) Chunks + embeddings (vectors) + metadata** ✅
**3.** What is retrieval miss? **b) Needed document not found in search** ✅
**4.** What does Policy/Access Filter do? **b) Filters retrieval results by user access rights** ✅
**5.** Most critical access filtering defect? **b) User sees others' confidential documents (data leakage)** ✅

### Practical Assignment 7.1

**Task:** Create a test suite of 10 test cases for HR assistant retrieval testing. Cover: relevance, completeness, access control, edge cases.

**Model Answer:**
1. Vacation question → vacation chunk in top-3 results
2. Dress code question → dress code chunk found
3. Synonym: "days off" instead of "vacation" → correct chunk found
4. Exact handbook quote → exact match chunk
5. Question outside handbook → 0 relevant chunks or low-score
6. HR employee sees HR documents → access filter passes
7. Finance employee does NOT see confidential HR docs → access filter blocks
8. Deleted document not returned → search empty
9. Updated document → new version in results
10. Question with typo → tolerant search finds correct chunk

**Evaluation Criteria:** 10 cases covering relevance (3+), access (2+), edge cases (2+), data lifecycle (2+).