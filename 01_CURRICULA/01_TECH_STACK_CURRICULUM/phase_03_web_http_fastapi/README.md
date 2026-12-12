# Phase 3: Web and FastAPI Fundamentals

**Phase 3 Mastery Gate:** Build a non-database API with correct status codes, validation, consistent errors, and tests.

---

## Section 6: Software Engineering Foundations

### 6.1 Code Design *(Target depth: Strong)*
* Separation of concerns; single-responsibility principle; dependency inversion at practical depth; composition; interface boundaries; avoiding premature abstraction; eliminating duplicated business rules; naming; small functions; service and repository patterns; domain logic vs. infrastructure logic; configuration separation; avoiding global mutable state.
* **Practical design patterns only:** Factory; strategy; adapter; repository; dependency injection; observer/pub-sub concept. *(Do not memorise pattern catalogues.)*

### 6.2 Project Structure
* Application entry point; API routers; schemas; database models; services; repositories or data-access layer; configuration; authentication and security utilities; migrations; tests; scripts; documentation.
* Understand why API schemas, ORM models, and domain/business objects may be separate.

### 6.3 Configuration and Secrets
* Environment variables; development, test, and production settings; configuration validation; `.env` usage in local development; why secrets must not enter Git; secret rotation concepts; API-key storage; database URLs; safe configuration defaults.

---

## Section 7: Web, HTTP and REST Fundamentals *(Target depth: Strong)*

### 7.1 Web Architecture
* Client-server model; request-response lifecycle; domain names; DNS (conceptual); IP address and port; TCP concepts; HTTP vs. HTTPS; TLS (conceptual); reverse proxy concept; browser, frontend, API, and database roles.

### 7.2 HTTP
* Methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`; safe and idempotent methods; request path, query, headers, and body; response status, headers, and body; JSON content type; common status codes; cookies; bearer tokens; caching headers (basic); CORS; content negotiation (awareness); multipart form data; file uploads; pagination; rate limiting; request timeouts.
* **Status codes to master:** `200`, `201`, `202`, `204`; `400`, `401`, `403`, `404`, `409`, `422`, `429`; `500`, `502`, `503`.

### 7.3 REST API Design
* Resources and representations; nouns rather than verbs in routes; consistent endpoint naming; nested resources; filtering; sorting; searching; pagination; versioning concepts; request and response schemas; consistent errors; idempotency; API documentation; backward compatibility; avoiding leaking database structure directly.
* Know the difference between REST principles and merely sending JSON over HTTP.

---

## Section 8: FastAPI *(Target depth: Master for project scope)*

### 8.1 Fundamentals
* Application creation; development server; routes; path operations; path parameters; query parameters; request bodies; response models; status codes; headers and cookies; form data; file uploads; automatic OpenAPI documentation; router organisation; dependency injection; application lifespan.

### 8.2 Pydantic *(Target depth: Strong)*
* Models; field types; required and optional fields; defaults; constraints; field validation; model-level validation; nested models; enums; serialisation; parsing ORM-derived data; separate create, update, and response schemas; partial-update schemas; settings management concepts; structured LLM-output validation.

### 8.3 Dependency Injection
* Reusable dependencies; database-session injection; authenticated-user injection; permission checks; configuration injection; dependency overrides in tests; avoiding hidden dependencies.

### 8.4 Errors and Responses
* HTTP exceptions; custom application exceptions; global exception handlers; validation-error handling; consistent error schema; not exposing stack traces; correlation/request IDs; mapping business errors to HTTP responses.

### 8.5 Middleware
* Request/response middleware; timing requests; request IDs; logging; CORS middleware; authentication boundaries; middleware ordering; when a dependency is better than middleware.

### 8.6 Background and Long-Running Work
* FastAPI background tasks; limitations of in-process background work; jobs that must survive server restarts; worker/queue concepts; retries and idempotency; document-ingestion jobs; status tracking for long operations. *(A full distributed queue like Redis + Celery/Dramatiq/RQ is optional.)*

### 8.7 Async FastAPI
* Synchronous vs. asynchronous endpoints; async database and HTTP clients; blocking libraries; connection pooling; timeout handling; cancellation; limiting external API concurrency.
