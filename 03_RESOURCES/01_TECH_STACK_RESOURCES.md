# Tech Stack Curated Resource Bank (100% Free)

*Curriculum 1: Python Backend, Applied AI & RAG (59-Page Technical Curriculum, excluding GfG DSA which lives in `03_DSA_PYTHON_RESOURCES.md`).*

> **Anti-Tutorial-Hopping Rule:** Every domain below is split into **Primary Learning (YouTube-first)**, **Secondary / Deep-Dive**, **Practice & Testing**, **Revision**, and **How to Use It**. Finish the chosen primary resource to its mastery gate before touching backups.

---

## 1. Python 3 Core, OOP, Type Hints, Async & Packaging
*(PDF Sections 4 & 17 — Target Depth: Master / Strong)*

* **Primary Learning (YouTube):**
  * **Corey Schafer** — *Python OOP Tutorials - Working with Classes* (6-video playlist) and standalone videos on *AsyncIO (Complete Guide to Asynchronous Programming with Animations)*, *Decorators*, *Generators*, and *Context Managers*.
  * **ArjanCodes** — *7 Python Mistakes That Instantly Expose Junior Developers* and videos on *Type Hints*, *Dataclasses*, *Protocols*, and `uv` / `pyproject.toml`.
* **Secondary / Deep-Dive (Docs & Guides):**
  * **Official Python 3 Documentation** (`docs.python.org/3/` — specifically Data Structures, Errors and Exceptions, `typing`, `pathlib`, and `collections`).
  * **Real Python** (free articles on Python typing, virtual environments, and `asyncio`).
* **Practice & Testing:**
  * **Exercism (Python Track)** — free, test-driven exercises that force clean, idiomatic Python rather than competitive-programming shortcuts.
  * **Mini-Project Gate:** Build a modular CLI expense/notes manager using `pathlib`, JSON/CSV persistence, custom exceptions, type hints, and `pytest`.
* **Revision:**
  * Maintain a 1-page Python gotchas note + Anki cards for mutable default args, shallow vs. deep copy, `==` vs. `is`, LEGB scope, and async vs. blocking I/O.
* **How to Use:** Watch Corey Schafer only for topics where you feel rusty (OOP, decorators, generators, asyncio) — code every example in VS Code without copy-pasting, then immediately write a tiny CLI tool to lock it in.

---

## 2. Software Engineering Architecture, Folder Structure, `.env` & HTTP/REST
*(PDF Sections 6, 7 & 33 — Target Depth: Strong)*

* **Primary Learning (YouTube):**
  * **ArjanCodes** — *Anatomy of a Scalable Python Project (FastAPI)* (balanced folder structure, centralized config/env management, logging, dependency injection, and business/service seams).
  * **ArjanCodes** — *Refactor a Messy FastAPI App Into Clean Architecture* (separating domain logic from HTTP/ORM layers).
  * **Hayk Simonyan** — *How to Design APIs Like a Senior Engineer (REST, Auth, Security)* (HTTP semantics, status codes, pagination, idempotency, and clean REST conventions).
* **Secondary / Deep-Dive (Docs & References):**
  * **MDN Web Docs** — *HTTP Overview, Methods, Status Codes, and CORS* (`developer.mozilla.org`).
  * **The Twelve-Factor App** (`12factor.net` — specifically *III. Config* and *XI. Logs* for production `.env` and logging mindset).
* **Practice & Testing:**
  * Design a REST API contract on paper/Markdown (endpoints, HTTP verbs, status codes `200/201/204/400/401/403/404/409/422`, error JSON shape, and folder layout) before writing code.
* **Revision:**
  * Anki cards for HTTP status code distinctions (`401` vs `403`, `400` vs `422`, `PUT` vs `PATCH`, idempotent vs safe methods) and layer responsibilities (`router -> service -> repository -> model/schema`).
* **How to Use:** Watch ArjanCodes' *Anatomy of a Scalable Python Project* once right before building your first real FastAPI app, and re-watch it after your first messy prototype so the folder boundaries actually click.

---

## 3. SQL, Relational Database Design & PostgreSQL (Core + Analytical SQL)
*(PDF Sections 9, 10 & 31.3 — Target Depth: Strong)*

* **Primary Learning (YouTube):**
  * **freeCodeCamp.org** — *PostgreSQL Course for Beginners* (hands-on PostgreSQL setup, `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, joins, constraints, and challenges).
  * **Data with Baraa** — *SQL Window Functions Course* & *SQL CTE (Common Table Expression) Visually Explained* (visual breakdowns of `PARTITION BY`, `ORDER BY`, frame clauses, `ROW_NUMBER`/`RANK`/`LAG`/`LEAD`, and CTEs).
  * **Decomplexify** — *Learn Database Normalization - 1NF, 2NF, 3NF* (crystal-clear schema design & anomaly intuition).
* **Secondary / Deep-Dive (Blogs & Docs):**
  * **Use The Index, Luke!** (`use-the-index-luke.com`) — best free guide on B-tree indexes, composite index column order, and reading `EXPLAIN ANALYZE`.
  * **PostgreSQL Official Tutorial** (`postgresql.org/docs/current/tutorial.html`).
* **Practice & Testing:**
  * **SQLBolt** (`sqlbolt.com`) — fastest free browser refresher for core joins, grouping, and CRUD.
  * **PostgreSQL Exercises** (`pgexercises.com`) — gold-standard free interactive PostgreSQL practice covering joins, subqueries, aggregates, timestamps, and window functions.
  * **DataLemur (Free SQL Questions)** & **LeetCode SQL 50** — for OA/interview-style analytical SQL queries.
* **Revision:**
  * Keep a `sql_patterns.sql` cheat sheet in `07_SQL_POSTGRESQL/` (CTEs, top-N per group via `DENSE_RANK()`, running totals, `COALESCE`, `ON CONFLICT` upserts) + Anki cards for `WHERE` vs `HAVING`, `NULL` logic, and index scan traps.
* **How to Use:** Do SQLBolt in 1–2 sessions to warm up, watch Data with Baraa for CTEs & Window Functions, then spend 70% of your SQL time solving queries on `pgexercises.com` and inspecting real plans with `EXPLAIN ANALYZE` in PostgreSQL/DBeaver.

---

## 4. FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic & Auth/Security
*(PDF Sections 8, 11, 12, 13 & 21 — Target Depth: Master / Strong)*

* **Primary Learning (YouTube):**
  * **Ssali Jonathan** — *FastAPI Beyond CRUD Full Course* (and his updated *FastAPI Beyond CRUD (2026 edition)* / *FastAPI + PostgreSQL + SQLAlchemy + Docker* playlists) — primary video spine covering realistic project structure, PostgreSQL, SQLAlchemy, Alembic migrations, JWT auth, error handling, middleware, and Docker.
  * **Sanjeev Thiyagarajan (freeCodeCamp)** — *Python API Development - Comprehensive Course for Beginners (19 Hours)* — strong mental model (Raw SQL → ORM → Pydantic schemas → JWT auth & resource ownership → Alembic → `pytest` → Docker). *(Cross-check SQLAlchemy 2.0 `Mapped`/`select()` and Pydantic v2 syntax against official docs.)*
  * **pixegami** — *Pydantic Tutorial* (fast, crisp Pydantic v2 validation & serialization guide).
  * **BugBytes** — *Alembic Introduction* & *FastAPI & Alembic - Database Migrations in FastAPI apps* (`alembic revision --autogenerate`, reviewing migrations, `upgrade`/`downgrade`).
* **Secondary / Deep-Dive (Official Docs — Essential):**
  * **FastAPI Official Tutorial / User Guide** (`fastapi.tiangolo.com/tutorial/` — `Depends()`, `pydantic-settings`, lifespan, middleware, background tasks, testing).
  * **SQLAlchemy 2.0 Unified Tutorial** (`docs.sqlalchemy.org/en/20/tutorial/` — strictly modern 2.0 `DeclarativeBase`, `Mapped`, `mapped_column`, `select()`, and `selectinload`/`joinedload`).
  * **OWASP API Security Top 10** (`owasp.org/API-Security/` — Broken Object Level Authorization / IDOR, Broken Authentication, Excessive Data Exposure).
* **Practice & Testing:**
  * Build a small non-DB FastAPI API first (validation, status codes, custom error handlers), then add PostgreSQL + SQLAlchemy 2.0 + Alembic + JWT Auth + ownership checks (ensuring User A gets `403`/`404` when requesting User B's data).
* **Revision:**
  * Anki cards for Alembic commands, `401` vs `403`, `argon2`/`bcrypt` hashing rules, `selectinload` vs lazy loading (N+1 fix), and separating Pydantic input/output schemas from ORM models.
* **How to Use:** Use Ssali Jonathan's *FastAPI Beyond CRUD* as your main video spine, pause after every feature to code it yourself in a different mini-domain (never blindly clone a Book/Post app), and check FastAPI/SQLAlchemy 2.0 official docs whenever syntax differs.

---

## 5. Automated Testing (`pytest`) & Code Quality
*(PDF Section 14 — Target Depth: Strong)*

* **Primary Learning (YouTube):**
  * **freeCodeCamp.org** — *Pytest Tutorial – How to Test Python Code* (fixtures, parametrization, exceptions, mocking).
  * **pixegami** — *How To Write Unit Tests in Python (Pytest Tutorial)* & **ArjanCodes** — *How to Write Great Unit Tests in Python*.
* **Secondary / Deep-Dive (Docs):**
  * **FastAPI Testing Docs** (`fastapi.tiangolo.com/tutorial/testing/` & `advanced/testing-dependencies/` — specifically `TestClient` and `app.dependency_overrides` for swapping the DB session or mocking external LLM APIs).
  * **Ruff Documentation** (`docs.astral.sh/ruff/`) — fast formatting and linting in one tool.
* **Practice & Testing:**
  * Mandatory backend test suite covering: registration/login, duplicate email (`409`), invalid token (`401`), cross-user access (`403`/`404`), invalid payload (`422`), and mocked external API timeout/failure.
* **Revision:**
  * Keep a reusable `conftest.py` template (test DB fixture + transaction rollback + `dependency_overrides`) in `06_PYTHON_BACKEND_RAG/05_AUTH_SECURITY_PYTEST/`.
* **How to Use:** Watch the first 60–90 minutes of the freeCodeCamp `pytest` video, then immediately write tests alongside your FastAPI endpoints rather than leaving testing for the end.

---

## 6. Git/GitHub, Linux CLI, Docker, Deployment & Observability
*(PDF Sections 15, 16, 18, 19 & 20 — Target Depth: Working to Strong)*

* **Primary Learning (YouTube):**
  * **MIT** — *The Missing Semester of Your CS Education* (specifically *Lecture 1: The Shell*, *Lecture 2: Shell Tools & Scripting*, *Lecture 5: Command-line Environment*, and *Lecture 6: Version Control (Git)*).
  * **TechWorld with Nana** — *Docker Tutorial for Beginners [FULL COURSE in 3 Hours]* & *Ultimate Docker Compose Tutorial*.
  * **ArjanCodes** — *This Is How You Write an Efficient Python Dockerfile* & *Why Most Python Logging Setups Fail in Production*.
  * **Traversy Media** — *FastAPI Crash Course* (includes a practical walkthrough of deploying FastAPI live to Render).
* **Secondary / Deep-Dive (Docs):**
  * **Pro Git Book** (`git-scm.com/book/en/v2` — free online; read Chapters 2 & 3 on commits, branching, merging, and undoing mistakes).
  * **Docker Official Docs** (`docs.docker.com/compose/` — `docker-compose.yml`, persistent Postgres volumes, healthchecks, `.dockerignore`).
* **Practice & Testing:**
  * **Learn Git Branching** (`learngitbranching.js.org`) — interactive visual sandbox for branching, merging, reverting, and rebasing.
  * **Containerization Gate:** Spin up FastAPI + PostgreSQL (`pgvector/pgvector:pg16`) via a single `docker compose up --build` command, run Alembic migrations inside the container, and deploy one live instance (Render / Railway / Fly.io free tier or Linux VPS).
* **Revision:**
  * Keep a 1-page terminal/Docker/Git command cheat sheet (`docker compose logs -f`, `docker exec -it`, `ss -tulpn`, `curl -i`, `git revert` vs `git reset`).
* **How to Use:** Skip beginner Linux install videos (Pop!_OS is already your daily driver) — watch only MIT Missing Semester shell/Git lectures and TechWorld with Nana's Docker + Compose sections, then immediately containerize your own backend.

---

## 7. Applied AI, LLM APIs, Embeddings, Chunking, `pgvector` & RAG
*(PDF Sections 22–30 — Target Depth: Strong)*

* **Primary Learning (YouTube):**
  * **Andrej Karpathy** — *Deep Dive into LLMs like ChatGPT* (or *[1hr Talk] Intro to Large Language Models*) — best conceptual grounding on tokens, context windows, pretraining vs. instruction tuning, hallucinations, and inference without math/training detours.
  * **Tech With Tim** — *How to Build RAG From Scratch in 50 Lines of Python* — strips away framework magic so you see chunking → embeddings → similarity search → prompt assembly in plain Python first.
  * **Dave Ebbelaar** — *Build High-Performance RAG Using Just PostgreSQL (Full Tutorial)* & *How to Implement Hybrid Search with PostgreSQL (Full Tutorial)* — directly covers PostgreSQL + `pgvector`, cosine similarity, metadata/ownership filtering, structured outputs, and "enough context" refusal logic.
  * **Better Stack** — *How to Build a RAG System That Actually Works* (production failure modes, chunking, and evaluation mindset).
* **Secondary / Deep-Dive (Free Courses, Docs & Guides):**
  * **`pgvector` GitHub README** (`github.com/pgvector/pgvector`) — authoritative reference for `CREATE EXTENSION vector`, distance operators (`<=>`, `<->`, `<#>`), HNSW vs. IVFFlat indexes, and SQLAlchemy integration.
  * **OpenAI / Anthropic Prompt Engineering & Structured Outputs Docs** (`platform.openai.com/docs` & `docs.anthropic.com` — structured JSON schemas, system vs. user roles, grounding/citation patterns).
  * **OWASP Top 10 for LLM Applications** (`genai.owasp.org` — *LLM01: Prompt Injection* & *Sensitive Information Disclosure*).
  * **DeepLearning.AI Free Short Courses** (*Building and Evaluating Advanced RAG Applications* — watch selectively for retrieval/faithfulness evaluation concepts without adopting heavy frameworks blindly).
* **Practice & Testing:**
  * Build the RAG pipeline in plain Python + SQLAlchemy + `pgvector` first (no LangChain): ingest PDF/text → clean & chunk with overlap + metadata (`document_id`, `owner_id`, `page`) → embed → store in Postgres → query with mandatory `WHERE owner_id = :current_user_id` → return structured JSON `{answer, citations, sufficient_context}` → test against a 15–20 question eval set (including unanswerable and prompt-injection cases).
* **Revision:**
  * Anki cards for cosine vs. L2 vs. inner product operators in `pgvector`, HNSW vs. IVFFlat trade-offs, chunking/overlap trade-offs, hit rate/MRR/faithfulness definitions, and indirect prompt injection defenses.
* **How to Use:** Strictly wait until your core FastAPI + PostgreSQL + Auth + Docker backend works. Then watch Karpathy (1 hr) → Tech With Tim (30 min) → Dave Ebbelaar's PostgreSQL RAG & Hybrid Search tutorials, and build directly inside your existing backend repo.

---

## 8. Supporting Data Analytics (NumPy, Pandas & Basic Plotting)
*(PDF Section 31 — Target Depth: Working — Supporting Track Only)*

* **Primary Learning (YouTube):**
  * **Keith Galli** — *Complete Python Pandas Data Science Tutorial! (2025 Updated Edition)* (DataFrames, CSV/JSON/SQL loading, filtering, missing values, `groupby`, pivot tables, Pandas 2.0 updates).
  * **Keith Galli** — *Complete Python NumPy Tutorial* (arrays, shapes, indexing, boolean masks, broadcasting).
* **Secondary / Deep-Dive:**
  * **Pandas Official 10-Minute Guide** (`pandas.pydata.org/docs/user_guide/10min.html`).
  * **Matplotlib Official Quick Start** (`matplotlib.org/stable/users/explain/quick_start.html` — line, bar, scatter, histogram).
* **Practice & Testing:**
  * Query your own PostgreSQL backend logs/metrics into a Pandas DataFrame to compute error rates, average latency, token usage, and cost per query, and plot 2–3 clean charts.
* **Revision:**
  * Keep a 1-page Pandas syntax note (`loc`/`iloc`, `isna`/`fillna`, `groupby().agg()`, `merge`, `pd.to_datetime`).
* **How to Use:** Treat this as a light weekend refresh later in your timeline — do not let it turn into a separate data science track.

---

## 9. Minimal Frontend for Backend Demos (HTML, CSS, Vanilla JS `fetch`)
*(PDF Section 32 — Target Depth: Working — Demo UI Only)*

* **Primary Learning (YouTube):**
  * **Web Dev Simplified** — *Learn Fetch API In 6 Minutes*, *JavaScript Promises in 10 Minutes*, and *JavaScript Async Await*.
  * **Traversy Media** — *HTML Crash Course*, *CSS Crash Course*, and *Fetch API Introduction* (watch selectively for forms, flexbox, auth headers, and file uploads via `FormData`).
* **Secondary / Deep-Dive:**
  * **MDN Web Docs** — *Using the Fetch API* & *FormData* (`developer.mozilla.org`).
* **Practice & Testing:**
  * Build one clean single-page HTML/CSS/JS client wired to your FastAPI backend supporting: login/register, file upload, document list/delete, question box, answer + citation display, and loading/error states (using `textContent` instead of unsafe `innerHTML`).
* **Revision:**
  * None needed in Anki — keep one clean `fetch` + JWT `Authorization: Bearer ...` + `FormData` upload snippet in `06_PYTHON_BACKEND_RAG/10_MINIMAL_FRONTEND_UI/`.
* **How to Use:** Spend at most 2–3 focused sessions here after API endpoints work in Swagger/Postman. Do not touch React unless backend + RAG + DSA are already solid.

---

## 10. Basic Backend System Design (Modular Monolith)
*(PDF Section 34 — Target Depth: Working)*

* **Primary Learning (YouTube):**
  * **ByteByteGo** (short visual videos on load balancers, caching, rate limiting, reverse proxies, connection pooling, and message queues).
  * **Zachary Huang** — *Give Me 44 Minutes, I'll Make System Design Click Forever* (scaling, stateless servers, DB bottlenecks, and trade-offs).
* **Secondary / Deep-Dive:**
  * **System Design Primer** (`github.com/donnemartin/system-design-primer` — read selectively for caching, load balancing, database scaling, and consistency vs. availability; skip deep distributed-systems rabbit holes for now).
* **Practice & Testing:**
  * Draw a clean 1-page architecture diagram for your FastAPI + PostgreSQL + `pgvector` flagship and practice defending why you chose a modular monolith, where the first bottleneck appears at 10x traffic, and what you'd add next (connection pooling → Redis cache → background worker queue).
* **Revision:**
  * Anki cards for vertical vs. horizontal scaling, stateless API servers, cache-aside pattern, rate limiting, and why background queues exist for slow document ingestion.
* **How to Use:** Watch 1–2 short ByteByteGo videos per week after Phase 4 (PostgreSQL backend) so you connect every concept to a real system you have actually built.
