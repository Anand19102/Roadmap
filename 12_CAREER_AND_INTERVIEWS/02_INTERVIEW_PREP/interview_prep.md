# Interview Prep Master Sheet (Intro, STAR, Project Defense, GD & HR)

*Draft bullet outlines — never memorise word-for-word scripts. Practice speaking aloud 10 min/week.*

---

## 1. 60–90 Second Self-Introduction
* **Present:** B.Tech CSBS student at Government Model Engineering College (MEC), Kochi (9.95 CGPA), focused on Python backend engineering, relational databases, and applied AI/RAG systems.
* **Evidence:** *[Insert 1–2 concise sentences on Flagship FastAPI + PostgreSQL + `pgvector` RAG + supporting systems/ML work, stating what you personally engineered.]*
* **Strength:** *[e.g., First-principles debugging, structured system design, clear technical communication backed by mentoring 90+ peers/students.]*
* **Direction:** Looking for a Software Engineering / Backend internship or SDE role where I can build reliable APIs, data pipelines, and testable backend systems.
* **Close:** *"I'd be happy to walk through the architecture or trade-offs of my flagship backend project if you'd like."*

---

## 2. Truthful STAR Story Bank (8–10 Stories)
*For each story: prepare a **30s summary**, a **90s detailed version**, and a **1-line reflection**. Quantify only measured outcomes.*

| # | Category | Story Title / Context | S (Situation) & T (Task) | A (Your Personal Action) | R (Verifiable Result) & Reflection |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Ownership** | *TBD (Week 9)* | | | |
| 2 | **Problem Solving** | *TBD (Week 9)* | | | |
| 3 | **Teamwork** | *TBD (Week 9)* | | | |
| 4 | **Failure / Setback** | *TBD (Week 9)* | | | |
| 5 | **Conflict / Disagreement** | *TBD (Week 19)* | | | |
| 6 | **Learning Quickly** | *TBD (Week 19)* | | | |
| 7 | **Leadership / Initiative** | *TBD (Week 19)* | | | |
| 8 | **Pressure / Prioritisation** | *TBD (Week 19)* | | | |
| 9 | **Ethics / Integrity** | *TBD (Week 19)* | | | |

---

## 3. 11-Point Flagship Project Defense (`FastAPI + PostgreSQL + pgvector RAG`)
1. **Problem & User:** *Who has the problem and why it matters.*
2. **Scope & Non-Goals:** *Core use cases and what you intentionally excluded.*
3. **Architecture:** *Client → FastAPI Router → Service → Repository/SQLAlchemy → PostgreSQL (`pgvector`) + LLM Adapter.*
4. **End-to-End Request Flow:** *Trace upload/ingestion AND authenticated RAG query step-by-step.*
5. **Data Model:** *Core tables, constraints, foreign keys, B-tree + vector indexes, ownership column.*
6. **Failure Handling:** *Validation (`422`), LLM timeouts/retries, malformed JSON, ingestion failures, safe no-answer refusal.*
7. **Security:** *Password hashing, JWT expiry, `owner_id` retrieval filter, indirect prompt-injection defense, secret hygiene.*
8. **Testing:** *Positive & negative `pytest` suite (`401`, `403`/`404` IDOR, mocked LLM timeouts, cascade vector deletion).*
9. **Trade-Offs:** *Why modular monolith + PostgreSQL/`pgvector` + plain-Python pipeline instead of microservices/LangChain/separate vector DB.*
10. **Personal Contribution:** *Exact modules, tests, evals, and deployment you built.*
11. **Limitations & 10x Next Steps:** *Honest eval failure modes; next bottlenecks (connection pooling → Redis cache → worker queue).*

---

## 4. 8-Step Bug-Defense Bank (Pull Top 3–4 from `logs/backend_rag_bugs.md`)
* **Bug #1:** *Symptom → Expected vs Actual → Minimal Repro → Hypotheses → Logs/Evidence → Root Cause → Fix + Regression Test → Remaining Risk.*
* **Bug #2:** *TBD*
* **Bug #3:** *TBD*

---

## 5. GD & HR Quick Checklist
* **GD Flow:** Frame 2–3 dimensions → reference prior speaker accurately → polite counterpoint (*"I see that point; another consideration is..."*) → balanced airtime → crisp synthesis.
* **2–3 Role-Relevant Questions to Ask Interviewers:**
  1. *"What does a strong first 60–90 days look like for an intern / new engineer on this team?"*
  2. *"What are the most interesting reliability or scaling challenges the backend team is tackling right now?"*
  3. *"How does the team handle code reviews, testing, and mentorship during onboarding?"*
