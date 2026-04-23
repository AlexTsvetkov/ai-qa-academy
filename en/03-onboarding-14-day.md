# 14-Day Onboarding Plan for Senior QA

## Overview
Practical plan for rapid project entry. Goal: after 14 days, QA can independently test and find defects.

---

## Day 1: Context Familiarization
**Study:** Project README, wiki, confluence, business context
**Understand:** Which apps in production, current release, available environments
**Ask team:** Current testing priority, known issues, API docs location, who owns prompts
**Verify:** Open frontend → ask simple question → receive answer
**Request access to:** Test environments, Langfuse, Grafana, Weaviate API, Git repo
**Checklist:** [ ] Frontend loads [ ] Can ask question [ ] Answer arrives
**Outcome:** General project understanding, access requested

## Day 2: Architecture and Data Flow
**Study:** Module 1 (Lessons 1.1-1.2), architecture diagram
**Understand:** E2E flow: User → FE → BE → Agent → MCP → LLM → Response
**Verify:** Find a trace in Langfuse for any request
**Ask team:** Can someone show a Langfuse trace? How are prompts deployed?
**Outcome:** Data flow understanding, first Langfuse experience

## Day 3: First Exploratory Testing
**Charter:** "Explore HR assistant response quality" (1 hour)
**Ask 10+ questions:** On-topic, off-topic, borderline, with typos, very long, empty
**Common first bugs:** Poor out-of-domain handling, formatting issues, incomplete answers, missing source references
**Checklist:** [ ] Session conducted [ ] 10+ observations [ ] 1+ potential issue found
**Outcome:** First practical AI testing experience

## Day 4: Prompts and Retrieval
**Study:** Module 5 (prompt basics), Module 7 (RAG basics)
**Verify:** Check prompt version for 3 requests in Langfuse, review retrieved chunks
**Ask team:** How often are prompts updated? Who decides? Any regression testing?
**Outcome:** Understanding of prompts and retrieval

## Day 5: API Testing
**Study:** API documentation (Swagger/OpenAPI)
**Test via Postman/curl:** POST to chat API, various inputs, response codes, auth
**Common bugs:** Missing input length validation, 500 instead of 400, no rate limiting
**Checklist:** [ ] 5+ API scenarios tested [ ] Response codes correct
**Outcome:** API testing, possible validation bugs

## Days 6-7: Security and Access Control
**Study:** Module 9, system roles, access filtering
**Test:** Same query from 2 users with different roles, prompt injection attempts
**Ask team:** Test users with different roles available?
**Critical checks:** [ ] Different roles see different data [ ] Prompt injection fails [ ] System prompt not revealed
**Outcome:** Initial security testing

## Days 8-9: Ingestion and Data Quality
**Study:** Module 8, document loading process
**Test:** Check document count in KB, upload test document, verify metadata
**Checklist:** [ ] Document count verified [ ] Test upload checked [ ] Metadata correct [ ] Deleted doc not in retrieval
**Outcome:** Ingestion understanding, data quality check

## Days 10-11: Observability and Diagnostics
**Study:** Module 11, Grafana dashboards
**Practice:** Find trace for problematic request, analyze full flow, check metrics
**Outcome:** Ability to diagnose problems through traces

## Days 12-13: Test Artifacts
**Create:** Smoke checklist (15+ items), regression bucket (10 questions with pass/fail), exploratory charter, open questions list
**Review with team:** Show checklist → get feedback, discuss regression bucket
**Outcome:** First QA artifacts for the project

## Day 14: Review and Plan Forward
**Summarize:** What learned, bugs found, artifacts created, remaining questions
**Meet with Team Lead:** Present findings, discuss priorities, agree on next 2-week plan
**Final checklist:** [ ] Smoke checklist created [ ] Regression bucket created [ ] 2-3 bugs found [ ] Architecture understanding confirmed [ ] Next plan agreed
**Outcome:** QA ready for productive project work