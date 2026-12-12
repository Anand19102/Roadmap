# Week 18 (May 25 – May 31) & Biweekly Checkpoint #10 (May 31, 2027)

**Mode:** Sem Break Launch Sprint *(~25–30 active study hours)*

---

## Week 18 — Tue May 25 to Mon May 31, 2027

### Track A — Python DSA (~12–14h — Dynamic Programming Core)
- [ ] Clear any April Backtracking/Greedy spillover first (if April pressure-valve was used).
- [ ] **GfG Sec 22 (Dynamic Programming Part 1, #369–#385):**
  * Master the 3-step progression: **Recursion + Memoization (top-down) → Tabulation (bottom-up) → Space Optimization**.
  * **1D DP Core:** Climbing Stairs, **Max Sum No Two Consecutive / House Robber (#385)**, **Coin Change Ways & Min Coins (#373–#374, #379)**, Rope Cutting / Max Cuts (#378), Minimum Jumps (#380).
  * **Intro 2D / Grid DP & Strings:** Unique Paths, Minimum Path Sum, and **Longest Common Subsequence (LCS, #372)** + Edit Distance intuition.
- [ ] **Output:** **15–20 DP problems** solved independently and saved in `05_DSA_PYTHON/18_DYNAMIC_PROGRAMMING/` (cumulative: **~190 problems**).
- **Resources:** GfG lectures + Striver DP Playlist (state/transition intuition) + NeetCode 1D/2D DP.

### Track B — Tech Stack: Phase 10 Mastery Gate Complete — RAG Evaluation & AI Security (~11–13h)
- [ ] Create a **15–25 question labelled evaluation dataset** (`eval/dataset.json`) covering:
  * Answerable single-document questions
  * Multi-document synthesis questions
  * Unanswerable / out-of-scope questions (must trigger safe refusal)
  * Similar-but-wrong distractors
  * **Cross-user permission isolation tests**
  * **Indirect prompt-injection documents** (e.g., embedded *"Ignore previous instructions..."* text inside an uploaded file)
- [ ] Write a repeatable Python evaluation script measuring:
  * **Top-$k$ Hit Rate & MRR** (retrieval quality)
  * **Answer Faithfulness, Citation Correctness & Refusal Accuracy**
  * **End-to-End Latency & Token/Cost Estimates**
- [ ] Enforce AI & backend security controls: upload type/size caps, query rate limits, max token caps, and **document + vector cascade deletion** (deleting a document cleanly removes all associated vectors).
- [ ] Document real observed failures and limitations honestly in `eval/RESULTS.md` (and copy key notes to `11_PROJECTS_AND_S6/02_FLAGSHIP_BACKEND_RAG/`).
- [ ] **Output:** **Phase 10 Mastery Gate Passed** — reproducible evaluation metrics + prompt-injection & data-isolation regression tests green in `pytest`.
- **Resources:** OWASP Top 10 for LLM Applications (*LLM01: Prompt Injection* & *Sensitive Info Disclosure*) + DeepLearning.AI (*Building & Evaluating Advanced RAG* — targeted eval clips).

### Track C — Non-Stack: Post-Exam OA Refresher (~2–3h)
- [ ] Run 1 light 45-min mixed Aptitude + Verbal refresher to shake off exam-month rust and log any rusty rules in `logs/aptitude_oa_errors.md`.

---

## Biweekly Checkpoint #10 — Monday, May 31, 2027 *(60 min)*

- [ ] **Gate G & Phase 10 Audit (30m):** Confirm S6 exams complete; run the RAG evaluation script end-to-end and verify honest retrieval, faithfulness, refusal, latency, and security regression outputs.
- [ ] **DSA & Anki Audit (30m):**
  * Verify 1D DP & Grid/LCS state-transition logic clicks cleanly without peeking.
  * Resume daily new Anki cards (cap: 10–15/day), import Week 18 TSV batch (`DSA Pattern Engine` for DP + `System Design & Backend Engine` for RAG eval/security), and update `00_PROGRESS_DASHBOARD.md`.
