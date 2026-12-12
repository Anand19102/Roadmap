# Week 4 (Jan 3 – Jan 9) & Biweekly Checkpoint #2 (Jan 10, 2027)

**Mode:** Normal S6 Week 1 *(~13–15 active study hours)*

---

## Week 4 — Sun Jan 3 to Sat Jan 9, 2027

### Track A — Python DSA (~5–6h)
- [ ] Clear 3–4 December **14-day Yellow** re-solves (Lists/Hashing/Binary Search).
- [ ] **GfG Sec 8 (Sorting & Intervals, #93–#130):**
  * Focus strictly on Python `sort`/`sorted` with `key` & `cmp_to_key` (#93–#96).
  * **Merge Sort + Count Inversions (#100–#107)**.
  * **Quick Sort Partition / 3-Way Dutch National Flag (#108–#114, #121–#122)**.
  * **Merge Overlapping Intervals (#123)** and **Meeting Maximum Guests sweep-line (#124)**.
  * *(Skim Bubble/Selection/Insertion/Radix/Bucket at awareness depth only.)*
- [ ] **Output:** **10–12 Sorting & Interval problems** solved and saved in `05_DSA_PYTHON/06_SORTING_INTERVALS/`.
- **Resources:** GfG lectures + NeetCode Intervals + `visualgo.net` (Sorting).

### Track B — Tech Stack: Phase 2 Gate Close + Phase 3 FastAPI Launch (~5–6h)
- [ ] **Close Phase 2 Gate (~2.5h):**
  * Finish **SQL CTEs & Window Functions** (top-N per group via `DENSE_RANK()`, running totals, YoY/MoM `LAG`/`LEAD` on DataLemur free SQL / LeetCode SQL 50 subset).
  * Run `EXPLAIN ANALYZE` on 2 indexed vs. unindexed PostgreSQL queries and record observations in `07_SQL_POSTGRESQL/05_INDEXING_EXPLAIN_ANALYZE/`.
- [ ] **Start Phase 3 (~3h):**
  * Study **HTTP/REST semantics** (`GET`/`POST`/`PUT`/`PATCH`/`DELETE`, safe vs. idempotent, status codes `200/201/204/400/401/403/404/409/422`) and **Scalable Folder Structure** (`routers/`, `schemas/`, `services/`, `core/config.py`).
  * Build your first 3–4 FastAPI routes with Pydantic v2 request/response models and verify OpenAPI docs (`/docs`).
- **Resources:** *Use The Index, Luke!* (B-tree basics) + ArjanCodes (*Anatomy of a Scalable Python Project*) + Hayk Simonyan (*REST API Design*) + pixegami (*Pydantic Tutorial*) + FastAPI Official Tutorial.

### Track C — Non-Stack: QA Counting + Verbal Diagnostic (~3h)
- [ ] **Rajesh Verma Ch 29–33:** Indices & Surds (Ch 29), Logarithms (Ch 30), Set Theory/Venn Diagrams (Ch 31), **Permutations & Combinations (Ch 32)**, **Probability (Ch 33)**.
- [ ] Take **1 Timed Verbal Diagnostic** (IndiaBIX / PrepInsta mixed set: grammar, error spotting, para-jumbles, 1 RC passage) and isolate exact weak grammar rules in `logs/aptitude_oa_errors.md`.
- **Resources:** Rajesh Verma + Rodha (only if P&C/Probability feels shaky) + IndiaBIX Verbal.

---

## Biweekly Checkpoint #2 — Sunday, Jan 10, 2027 *(60 min)*

- [ ] **Timed Coding Mini-OA (60m):** Solve **2 Easy + 1 Medium** (Arrays/Hashing/Strings/Binary Search/Intervals) on LeetCode or HackerRank under strict timing with edge-case & complexity checks — zero peeking.
- [ ] **Gate & Anki Audit:**
  * Confirm **Phase 2 SQL Gate Passed** (joins, subqueries, CTEs, window functions, `EXPLAIN ANALYZE` from scratch).
  * Confirm **~55 cumulative DSA problems** solved and 0 overdue Red problems.
  * Import Week 3–4 TSV batch into Anki (`DSA Pattern Engine` + `Concept Master`) and update `00_PROGRESS_DASHBOARD.md`.
