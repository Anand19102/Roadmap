# Master Backend, SQL, Docker & RAG Bug Log (8-Step Defense Bank)

> **Purpose:** Every real bug you diagnose and fix here directly feeds your **8-Step Interview Bug-Defense Bank** (*Symptom & Repro → Expected vs Actual → Smallest Failing Example → Hypotheses → Evidence/Logs → Root Cause → Fix + Regression Test → Remaining Risk*).

| Date | Project / Phase | Symptom & Repro Steps | Expected vs. Actual | Evidence / Logs | Root Cause | Fix & Regression Test Added | Remaining Risk |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *YYYY-MM-DD* | *Flagship / Phase 5* | *User A `GET /docs/{b_id}` returned 200* | *Expected `403`/`404`, got `200`* | *SQL query filtered only by `id`* | *Missing `owner_id` check (IDOR)* | *Added `WHERE owner_id = :uid` + negative `pytest` case* | *Verify batch delete & vector search routes too* |
