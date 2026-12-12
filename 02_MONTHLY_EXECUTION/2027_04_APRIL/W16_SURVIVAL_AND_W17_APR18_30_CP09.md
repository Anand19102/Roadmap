# Week 16 (Floating Survival), Week 17 (Apr 25 – Apr 30) & Hard Gate CP #9

---

## Week 16 — Sun Apr 18 to Sat Apr 24, 2027
**Mode:** Floating Series 2 Internals / S6 Mini-Project Evaluation Survival Week *(~3–5 hrs total)*

- [ ] **Priority #1:** S6 Series 2 internals, lab records, and S6 mini-project evaluation come strictly first.
- [ ] **Non-Negotiable Maintenance:** **10–15 min/day Anki reviews** (`DSA Grind`, `Core CS & Systems Engine`, `Concept Master`; **0 new cards**).
- [ ] **Optional Light Warmup:** 2–3 easy Graph re-solves only on lighter days.
- [ ] **S6 Mini-Project Delivery:** Present and defend your bounded S6 mini-project using seeded/demo data and your **fallback demo path** (in case live internet, free-tier hosting, or external LLM APIs hiccup during evaluation).

---

## Week 17 — Sun Apr 25 to Fri Apr 30, 2027 *(6-Day Month-End Sprint | ~10–12 hrs)*

*(Pressure Valve Reminder: If S6 academics squeeze this week, Phase 9 polish and Backtracking/Greedy can spill cleanly into May 25–June 30 without derailing placement readiness.)*

### Track A — Python DSA (~4h)
- [ ] **GfG Sec 21 (Backtracking, #365–#368):** Master choose-explore-unchoose template, pruning, subsets/permutations, Rat in a Maze (#366), and N-Queens (#367).
- [ ] **GfG Sec 20 (Greedy, #357–#364):** Activity Selection / interval scheduling (sort by finish time, #358–#359), Fractional Knapsack (#360–#361), and Maximum Trains (#362).
- [ ] **Output:** **10–12 Backtracking & Greedy problems** solved in `05_DSA_PYTHON/16_BACKTRACKING/` & `17_GREEDY/` (April total: **30–35**; cumulative: **~170–175**).
- **Resources:** GfG lectures + NeetCode Backtracking & Greedy + Striver Backtracking.

### Track B — Tech Stack: Phase 9 Mastery Gate Complete — Complete Cited RAG (~4.5h)
- [ ] Build **context assembly**: token budgeting, chunk deduplication, and explicit delimiter separation between trusted system instructions and untrusted retrieved passages.
- [ ] Generate grounded answers returning **verifiable citations** (`document_id`, `page_number`, source snippet) and **safe no-answer refusal** when retrieved evidence is insufficient.
- [ ] Add bounded recent-message conversation history and optional PostgreSQL full-text + `pgvector` hybrid search if justified by your queries.
- [ ] **Output:** **Phase 9 Mastery Gate Passed** — end-to-end cited, permission-isolated RAG working cleanly via FastAPI endpoints.
- **Resources:** Dave Ebbelaar (*Hybrid Search with PostgreSQL*) + Better Stack (*RAG System That Actually Works*) + Anthropic/OpenAI Grounding Docs.

### Track C — Non-Stack: Full Timed OA Mock #5 → Gate D (~2.5h)
- [ ] Run **Full Timed OA Mock #5** (3rd consecutive stable full mock including HackerRank-style coding with explicit edge-case & complexity checks) → **Gate D (Timed Assessment Readiness) Passed**.

---

## Biweekly Checkpoint #9 (Month 5 Hard Gate) — Friday, Apr 30 *(or Sat May 1)* *(60 min)*
### Milestone: Working Flagship RAG + Gate D (Timed OA Readiness) Complete

- [ ] **RAG Demo Check (25m):** Upload 2 documents under 2 separate users, query both, verify verifiable citations, verify an unanswerable question triggers safe refusal, and confirm zero cross-user leakage.
- [ ] **Gate D & DSA Audit (20m):** Confirm 3 consecutive stable OA mocks ($\ge 85\%$ accuracy, declining repeat error categories) and **~170–175 cumulative DSA problems** (Graphs solid).
- [ ] **Pre-Exam Freeze (15m):** Import final April TSV batch into Anki, sync to AnkiDroid, update `00_PROGRESS_DASHBOARD.md`, and switch cleanly into **May Exam Survival Mode**.
