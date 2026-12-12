# Engineering Habits, Git Hygiene, AI Rules & Execution Guardrails

*Consolidated from Complete Python Backend/RAG Curriculum (Sections 15, 35, 36) & Companion Curriculum (Sections 9.3, 10.2, 11.4).*

---

## 1. Zero Tutorial Copying & Mastery-by-Demonstration

* **Mastery = Independent Performance & Explainability:** A completed video, solved book example, or AI-generated repository does **not** count as completion.
* **Pause-and-Build Rule:** When following a backend video (e.g., Ssali Jonathan's *FastAPI Beyond CRUD*), build in your own distinct mini-domain — never clone the instructor's exact app line-by-line.
* **Explainability Test:** If you cannot explain why a line, schema constraint, middleware, or retrieval filter exists without reading notes, you do not own it yet.

---

## 2. AI-Assisted Development Rules

AI tools (LLMs, coding assistants) are leverage for **debugging, reviewing, and explaining** — never a replacement for thinking.

1. **Never Bypass the 25-Minute Struggle Cap** on DSA problems or SQL queries.
2. **The 4-Choice Rule for Copied or AI-Generated Code:** For every block of generated or adapted code in your portfolio, you must either:
   * **Understand and retain it** (able to trace and modify it live),
   * **Rewrite it** cleanly in your own style,
   * **Simplify it** to match your project's actual scope, or
   * **Remove it**.
3. **No Silent Black Boxes:** Never paste unfamiliar libraries, complex regexes, or LangChain abstractions you cannot debug from logs during an interview.
4. **Honest Attribution:** In team projects (like the S6 Mini-Project), clearly separate your own design, code, tests, and debugging from teammates' work or starter templates.

---

## 3. Git, GitHub & Secrets Hygiene

* **Separate Production Repos:** Keep `~/ROADMAP` strictly for plans, notes, DSA `.py` files, SQL drills, audits, logs, and Anki staging. Every serious build (Phase 1 CLI, Flagship Backend+RAG, S6 Mini-Project) lives in its own clean, standalone GitHub repo.
* **Zero Secrets Ever Committed:**
  * Always maintain `.gitignore` (`.venv/`, `__pycache__/`, `.env`, `*.db`, `*.sqlite3`, `.pytest_cache/`, IDE caches).
  * Always commit `.env.example` with dummy placeholder keys — never real API keys, JWT secrets, or DB passwords.
  * Never log raw passwords, JWT tokens, or sensitive user payloads in structured logs.
* **Clean Commit Discipline:** Small, descriptive commits (no giant `final commit` dumps). Close stale TODOs and remove misleading README badges.
* **Clean-Clone Verification:** Before pinning any repo on GitHub or linking it on your resume, clone it into a fresh directory and verify every setup, migration, test, and `docker compose up --build` command works verbatim.

---

## 4. The 8-Step Bug-Defense Mini-Framework *(For `logs/backend_rag_bugs.md` & Interviews)*

Never say *"I fixed a bug"* without walking through evidence:
1. **Symptom & Reproducible Steps**
2. **Expected vs. Actual Behaviour**
3. **Smallest Failing Example**
4. **Hypotheses Tested**
5. **Evidence / Logs / Tests**
6. **Root Cause**
7. **Fix + Regression Test Added**
8. **Remaining Risk / Edge Cases**

---

## 5. Non-Negotiable Execution Guardrails *(Companion PDF Sec 11.4)*

* **No Resource Hopping:** Finish the chosen primary resource/chapter to its defined output before adding a second resource.
* **No Duplicate Learning:** Follow the Tech Stack vs. Companion boundary strictly (practical SQL/HTTP/Git/Linux/Python OOP in Track B; interview-depth Java OOP/`HashMap`, DBMS theory, OS, CN in Track C).
* **No Overengineering:** Prioritize campus OA patterns, interview depth, and demonstrable modular-monolith ownership over microservices, Kafka, Kubernetes, or fine-tuning.
* **No Unsupported Claims:** Every resume bullet and interview metric must be backed by code, tests, reproducible measurements, or documented personal contribution. Never invent users, traffic, or accuracy numbers.
* **Protect Academics First:** Placement preparation must never silently displace S6 labs, internals, attendance, or end-sem exam prep.
* **Deferred-Track Discipline:** Keep Java/Spring Boot, Power BI, Redis, Celery, and React **closed** until the **Mid-June 2027 JD Checkpoint** proves a concrete upcoming drive requires them.
