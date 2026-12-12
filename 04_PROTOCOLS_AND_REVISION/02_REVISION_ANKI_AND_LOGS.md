# 3-Layer Revision Cadence, Anki System & 4 Error Logs

---

## 1. The 3-Layer Revision System

| Layer | Cadence | Time Budget | Exact Execution |
| :--- | :--- | :--- | :--- |
| **Layer 1: Daily Recall** | Every day (including Exams & IV) | **10–15 min** | Clear due **AnkiDroid** reviews during commute/downtime. During Exams & IV: **0 new cards**, reviews only. |
| **Layer 2: Weekly Synthesis** | Every Sunday | **30–45 min** | Score weekly outputs vs. targets → review all 4 error logs → batch-convert `weekly_scratchpad.md` traps into **15–25 Anki cards via TSV** → lock next week's top 3 priorities in `CURRENT_EXECUTION.md`. |
| **Layer 3: Biweekly & Monthly Gates** | Every 2nd Sunday / Month-End | **60–90 min** | Run the scheduled **Biweekly Checkpoint** (timed coding/OA simulation + live tech gate demo + oral Core CS/STAR check) and update `00_PROGRESS_DASHBOARD.md`. |

---

## 2. Active Anki System (5 Active Note Types — Everforest Dark)

> **Golden Anki Rules:**
> * **Never** copy entire textbook chapters or full DSA solutions into Anki.
> * **Card Triggers Only:** Repeated mistakes, easily confused comparisons, loop invariants, Python/SQL gotchas, key formulas, and interview trade-offs.
> * **New Card Caps:** Normal weeks = **10–15/day** (or **15–25/week** via Sunday TSV batch). Exam/IV survival weeks = **0 new cards**.
> * **Leech Rule:** If a card fails repeatedly, stop clicking *Again* — rewrite it simpler, split it into atomic cards, or relearn the underlying concept. Suspend mastered cards in June.

*(Note: The 6th template `Placement Code` is intentionally **parked** for this cycle so all cards stay focused across the 5 high-signal templates below.)*

| # | Active Note Type | Target Domains | Exact TSV Field Order (Tab-Separated) | What Goes In (Keep Atomic) |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **`DSA Pattern Engine`** | Python DSA (`05_DSA_PYTHON`) | `Topic` `TAB` `Pattern_Trigger` `TAB` `Core_Intuition` `TAB` `Python_Template` `TAB` `Complexity` `TAB` `Traps_Edge_Cases` | Pattern recognition trigger → short skeleton snippet + loop invariant + Python gotcha (`heapq`, `deque`, `[[0]*c for _ in range(r)]`) |
| **2** | **`Core CS & Systems Engine`** | OOP/Java/`HashMap`, DBMS, OS, CN (`08_CORE_CS`) | `Subject` `TAB` `Question_Prompt` `TAB` `Core_Answer` `TAB` `Example_Diagram_Cue` `TAB` `Interview_Trap` | Crisp 60-sec oral recall prompt + contrast/example cue (e.g., `401` vs `403`, `HashMap` resizing, 3NF vs BCNF, mutex vs semaphore, TCP vs UDP) |
| **3** | **`System Design & Backend Engine`** | FastAPI, PostgreSQL, Auth, Docker, RAG, Eval, Modular Monolith (`06_`, `07_`) | `Domain` `TAB` `Scenario_Question` `TAB` `Architecture_Decision` `TAB` `Tradeoffs_Limits` `TAB` `SQL_Code_Cue` | Status codes, Alembic workflow, `selectinload` N+1 fix, `pgvector` `<=>` + `WHERE owner_id`, HNSW vs IVFFlat, prompt-injection defense, 10x scaling bottlenecks |
| **4** | **`Project Nexus`** | Flagship RAG, S6 Mini-Project, Modbus Gateway, Apex NIDS (`11_PROJECTS_AND_S6`) | `Project` `TAB` `Defense_Prompt` `TAB` `Concise_Answer` `TAB` `Metrics_Evidence` `TAB` `Limitation_Next_Step` | 11-point defense cues, real bugs fixed (8-step bank), schema/chunking trade-offs, verified metrics, honest limitations |
| **5** | **`Concept Master`** | QA Formulas, Reasoning Rules, Verbal Grammar/Vocab, Python Core Gotchas (`09_`, `06_`) | `Category` `TAB` `Prompt` `TAB` `Answer` `TAB` `Rule_Or_Example` `TAB` `Common_Mistake` | High-frequency QA traps (SI-CI diff, false weights), syllogism/contrapositive rules, missed grammar rules & error-driven vocab, Python `==` vs `is` / mutable defaults |

### Sunday TSV Batch Workflow
1. During Mon–Sat study, jot raw 1-line traps into `13_TRACKING_LOGS_ANKI/anki_tsv_staging/weekly_scratchpad.md` (zero formatting mid-week).
2. On Sunday (15–20 min), group raw traps by Note Type into clean `.tsv` files in `13_TRACKING_LOGS_ANKI/anki_tsv_staging/` (`YYYY-MM-DD_<notetype>.tsv`).
3. Import into Anki Desktop (`Tab` delimiter, allow HTML if using `<code>`/`<br>`) and sync to **AnkiDroid**.

---

## 3. The 4 Centralized Error Logs (`13_TRACKING_LOGS_ANKI/logs/`)

Never scatter mistake notes across 50 subfolders. Every error goes into one of these 4 master logs:

1. **`dsa_errors.md`** — Columns: `Date | Problem & Link | Topic | Status (R/Y/G) | Root Cause (Pattern / Edge Case / Invariant / Complexity) | Fix / Mental Model | Next Re-Solve Date`
2. **`aptitude_oa_errors.md`** — Columns: `Date | Source / Mock # | Section (QA / LR / NVR / Verbal / Coding) | Topic | Root Cause (Concept / Misread / Calc / Time Trap / Guess) | Corrected Rule | Anki?`
3. **`backend_rag_bugs.md`** — Columns: `Date | Project / Phase | Symptom & Repro | Expected vs Actual | Evidence / Logs | Root Cause | Fix & Regression Test | Remaining Risk` *(feeds your 8-Step Interview Bug-Defense Bank directly!)*
4. **`core_cs_gaps.md`** — Columns: `Date | Subject (OOP / DBMS / OS / CN / SD) | Prompt Missed | Missing Detail / Confusion | Crisp 60-Sec Oral Answer | Example / Diagram Cue | Anki?`
