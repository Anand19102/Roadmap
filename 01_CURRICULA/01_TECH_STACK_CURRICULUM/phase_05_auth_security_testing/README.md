# Phase 5: Authentication, Security and Testing

**Phase 5 Mastery Gate:** Users can authenticate and cannot access another user's resources. Tests prove both positive and negative cases.

---

## Section 13: Authentication, Authorisation and Backend Security

### 13.1 Authentication *(Target depth: Strong)*
* Registration; login; password hashing; salts; secure password libraries; password verification; session-based authentication; token-based authentication; access and refresh-token concepts; token expiry; token revocation limitations; secure cookies; logout behaviour; email verification concept; password reset flow; API keys for service access; OAuth 2.0 concepts; OpenID Connect awareness.
* *(You need one correctly implemented authentication approach, not every approach.)*

### 13.2 Authorisation
* Authentication vs. authorisation; role-based access control (RBAC); object/resource ownership; permission checks; admin boundaries; least privilege; tenant isolation; preventing users from accessing another user's documents or vectors.

### 13.3 Security Topics *(Target depth: Working to strong)*
* SQL injection; XSS concepts; CSRF (especially with cookies); CORS; broken access control; insecure direct object references (IDOR); insecure file uploads; path traversal; command injection; SSRF concepts; brute-force attacks; rate limiting; secret leakage; sensitive-data logging; dependency vulnerabilities; secure error messages; HTTPS requirement; input validation; output encoding; file-size and content-type restrictions; data retention and deletion; PII; database least-privilege accounts.
* **RAG Security Additions:** Prompt injection; indirect prompt injection in documents; unauthorised retrieval; cross-user vector leakage; untrusted generated output; sensitive information sent to an external model; safe tool use; retrieval filters based on user ownership.

---

## Section 14: Testing and Quality

### 14.1 `pytest` *(Target depth: Strong)*
* Test discovery; plain assertions; fixtures; fixture scopes; parameterised tests; exception assertions; temporary files; monkeypatching; mocking external services; test organisation; coverage concepts.

### 14.2 Backend Testing
* Unit tests; integration tests; API/endpoint tests; database tests; authentication tests; authorisation tests; validation tests; failure-path tests; external LLM API mocking; deterministic tests; test database isolation; transaction rollback between tests; dependency overrides; testing file uploads; testing pagination and ownership boundaries.

### 14.3 What Must Be Tested (Minimum)
* Successful registration and login; duplicate registration; invalid credentials; expired or invalid tokens; unauthorised access; cross-user access attempts; CRUD behaviour; invalid request data; database constraint conflicts; missing resources; external API timeout or failure; document-ingestion failure; retrieval with no useful results; citation generation; deletion of documents and associated vectors.

### 14.4 Code Quality Tools *(Target depth: Working)*
* Automatic formatting; linting; import organisation; optional static type checking; pre-commit hooks; test coverage reports; dependency audits.
