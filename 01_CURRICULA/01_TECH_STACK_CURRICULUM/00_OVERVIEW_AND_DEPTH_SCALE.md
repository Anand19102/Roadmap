# Complete Python Backend, Applied AI and RAG Curriculum — Overview

## Summary
The target profile is a Python backend/SDE candidate who can build, test, secure, deploy, and explain database-backed applications, then add reliable LLM/RAG capabilities using PostgreSQL and `pgvector`.

The primary stack is **Python 3, FastAPI, Pydantic, PostgreSQL, SQLAlchemy, Alembic, `pytest`, Git, Docker, and Linux**. Applied AI includes LLM APIs, structured outputs, embeddings, retrieval, `pgvector`, citations, evaluation, and basic AI security. Analytical SQL and Pandas remain supporting skills. Frontend work is limited to what is necessary to demonstrate the backend.

The curriculum is intentionally not a full frontend, data-science, ML-research, cloud-engineering, or DevOps curriculum. **Mastery is measured by what can be built and explained independently, not by course completion.**

---

## 1. Target Technical Profile
By completing this curriculum, you should be able to:
1. Solve internship-level DSA problems in Python.
2. Write clean, typed, and modular Python programs.
3. Design REST APIs using HTTP correctly.
4. Build FastAPI applications with validation, authentication, and authorisation.
5. Design relational schemas and write SQL independently.
6. Use PostgreSQL, SQLAlchemy, and Alembic properly.
7. Test backend behaviour with `pytest`.
8. Package and run applications with Docker.
9. Deploy an application on a Linux-based platform.
10. Log, monitor, and debug production-like failures.
11. Integrate external LLM APIs safely.
12. Create embeddings and store them using `pgvector`.
13. Build a complete RAG pipeline with citations.
14. Evaluate retrieval and generated answers.
15. Perform practical data analysis using SQL and Pandas.
16. Create a minimal interface that demonstrates the backend.
17. Explain architecture, trade-offs, failures, and design decisions in an interview.

---

## 2. Depth Scale

| Depth | Meaning |
| :--- | :--- |
| **Master** | Build independently, debug it, explain internals, and defend design choices |
| **Strong** | Use independently in projects and answer normal interview questions |
| **Working** | Use correctly with documentation and explain its role |
| **Awareness** | Understand what it solves and when it becomes necessary |
| **Skip** | Not part of the current preparation cycle |

---

## 3. Complete Stack at a Glance

| Domain | Technology or Subject | Target Depth |
| :--- | :--- | :--- |
| Programming | Python 3 | Master |
| Problem solving | DSA in Python | Strong |
| Web fundamentals | HTTP, REST, JSON, networking basics | Strong |
| Backend framework | FastAPI | Master |
| Validation | Pydantic | Strong |
| Relational database | PostgreSQL | Strong |
| Query language | SQL | Strong |
| ORM | SQLAlchemy 2.x concepts | Strong |
| Migrations | Alembic | Strong |
| Testing | `pytest`, FastAPI testing | Strong |
| Authentication | Password hashing, tokens, sessions/JWT concepts | Strong |
| Security | OWASP-oriented backend practices | Working to strong |
| Packaging | `pip`, virtual environments, `pyproject` concepts | Strong |
| Version control | Git and GitHub | Strong |
| Containers | Docker and Docker Compose | Working to strong |
| Operating system | Linux shell and process basics | Working |
| Deployment | One Linux/cloud deployment route | Working |
| Observability | Logging, health checks, metrics concepts | Working |
| LLM integration | Model APIs and structured outputs | Strong |
| Retrieval | Embeddings, semantic search, hybrid search | Strong |
| Vector support | PostgreSQL with `pgvector` | Strong |
| RAG | Ingestion, retrieval, generation, and citations | Strong |
| AI evaluation | Retrieval and answer evaluation | Working to strong |
| Analytics | Analytical SQL and Pandas | Working |
| Frontend | HTML, CSS, and JavaScript fundamentals | Working |
| Advanced frontend | React | Awareness or optional |
| ML | Existing-project comprehension | Working |
| Full ML curriculum | Training, deep learning, and MLOps | Skip for now |
| Java/Spring Boot | Conditional May–June track | Deferred |

---

## 38. Continuous Parallel Tracks
*(These continue while backend phases progress. Do not postpone DSA until after backend completion.)*

| Track | Frequency | Required Outcome |
| :--- | :--- | :--- |
| DSA | Most study days | OA problem-solving ability |
| SQL | Two or three sessions weekly initially | Independent query writing |
| Core CS | One or two sessions weekly later | Interview-level explanations |
| Aptitude | Based on campus-test urgency | Timed-test readiness |
| Project ownership | Weekly | Explainable repositories |
| Git | Every project session | Clean development history |
| Communication | Weekly | Clear project explanations |

---

## 39. Explicitly Deferred or Excluded Topics

* **Defer until evidence requires them:** Java and Spring Boot; Power BI and deeper DAX; Redis as a production component; a distributed task queue; React; WebSockets; GraphQL; cloud-provider certifications; advanced CI/CD; advanced system design.
* **Skip during the current cycle:** Full deep-learning curriculum; training transformers; LLM fine-tuning; distributed model training; advanced MLOps; autonomous multi-agent systems; multiple vector databases; Kafka; Kubernetes; service meshes; advanced microservices; advanced frontend animation; mobile development; blockchain; competitive-programming specialisation.

---

## 40. Final Competency Checklist

* **Python Backend Candidate:** Independently write typed, modular Python; use Git without risking repository history; explain HTTP and REST; build FastAPI endpoints; validate input with Pydantic; design a PostgreSQL schema; write SQL joins, subqueries, CTEs, and window functions; use SQLAlchemy while understanding the underlying SQL; change schemas using Alembic; implement authentication and ownership; write unit, integration, and API tests; debug failures using logs; containerise the application; deploy it; document setup and architecture; solve common DSA patterns in Python.
* **Applied LLM / RAG Ability:** Independently call an LLM API safely; validate structured outputs; explain tokens, context limits, latency, and cost; extract and chunk documents; create embeddings; store and query vectors in PostgreSQL; enforce access control during retrieval; construct grounded prompts; return verifiable citations; handle insufficient evidence; evaluate retrieval and answer quality; test prompt-injection and data-isolation failures; explain why each component exists.
* **Analytics Support:** Write analytical SQL; use Pandas to clean, join, and aggregate project data; calculate relevant project metrics; produce a few honest, readable visualisations; explain what the data does and does not prove.
* **Full Project Ownership:** Start from a blank environment; run and test the project; trace a request end to end; explain every major dependency; find and fix a bug; change the schema safely; identify security risks; discuss performance bottlenecks; defend design decisions; state limitations without bluffing.
