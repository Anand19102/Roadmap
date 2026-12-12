# Phase 6: Packaging, Docker and Deployment

**Phase 6 Mastery Gate:** A new machine can run the application from documented instructions, and a deployed version is reachable securely over HTTPS.

---

## Section 18: Docker and Local Infrastructure *(Target depth: Working to strong)*
* Images and containers; `Dockerfile`; base images; build context; layers and caching; `WORKDIR`; copying dependency files efficiently; environment variables; exposed ports; container commands; volumes; networks; container logs; health checks; multi-stage build concept; running as a non-root user; `.dockerignore`; Docker Compose; backend and PostgreSQL services; persistent database volumes; startup dependencies; applying migrations.
* **Core Rule:** Must be able to run the complete application and database using a documented command. Kubernetes is excluded.

---

## Section 19: Deployment and Production Basics *(Target depth: Working)*
* Development vs. production servers; application process; ASGI server concepts; environment configuration; managed PostgreSQL; database migrations during deployment; HTTPS; domain and DNS concepts; reverse proxies (conceptual); container deployment; health endpoints; restart behaviour; logs; backups; CORS configuration; secure secrets; CI/CD concepts; rollback concepts; cost awareness; free-tier limitations; sleeping services and cold starts.
* **Core Rule:** Master one deployment route. Do not attempt to learn every cloud provider.

---

## Section 20: Logging, Monitoring and Reliability *(Target depth: Working)*
* Structured logging; log levels; request IDs; timestamps; avoiding sensitive data in logs; application vs. access logs; error traces; health and readiness checks; uptime concepts; latency; error rate; request count; database-connection monitoring concepts; external API latency; token/cost tracking for LLM requests; alerting concepts; retries; exponential backoff; jitter concept; timeouts; idempotency; circuit-breaker awareness; graceful degradation.
* **Core Rule:** A failed LLM call must not corrupt the core application.
