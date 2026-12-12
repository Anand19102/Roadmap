# Study, DSA & Timed OA Execution Protocol

---

## 1. The Python DSA Execution Loop

1. **The 30/70 Split:** Spend at most **30%** of DSA time watching GfG/NeetCode explanations (1.25x–1.5x) and **70%** writing, tracing, and debugging code yourself.
2. **The 25-Minute Struggle Cap:**
   * Spend 20–25 minutes thinking, drawing examples, and writing a brute-force or optimal attempt on your own.
   * If completely stuck at minute 25, look at **only** the pattern name or conceptual whiteboard intuition.
   * Close the reference and implement the solution from a **blank editor**.
3. **Mandatory Complexity & Edge-Case Header:** Every `.py` file inside `05_DSA_PYTHON/` starts with:

~~~python
# Pattern: <e.g., Prefix Sum + HashMap>
# Time: O(n) | Space: O(n) | Key Edge Cases: empty array, negative numbers, single element
~~~

4. **Red / Yellow / Green Mastery Loop:**

| Status | Trigger Criteria | Mandatory Next Action |
| :--- | :--- | :--- |
| **Red** | Stuck > 25 min, needed solution/editorial, or hit a major logic/invariant bug | Log in `logs/dsa_errors.md` → **Re-solve from blank editor in 3 days** → promote to Yellow |
| **Yellow** | Solved independently but slowly/messily, missed an edge case, or suboptimal complexity | Log in `logs/dsa_errors.md` → **Re-solve cleanly in 7–14 days** → promote to Green |
| **Green** | Solved independently, optimal complexity, clean code & edge cases handled | Spot-check once at **30 days** (or during June NeetCode 150 zero-out) |

---

## 2. Core CS & Non-Stack Study Protocol

* **No Definition-Only Mastery:** For OOP/Java, DBMS, OS, and CN, never mark a topic done after reading notes or watching a video. You must be able to:
  * Speak a crisp **60-second explanation aloud** without notes.
  * Attach a **5-line code snippet, table trace, or paper diagram** (e.g., `HashMap` bucket collision, 3NF decomposition, $T_1/T_2$ dirty read, Round Robin Gantt chart, paging TLB lookup, DNS → TCP/TLS → HTTP trace).
* **Aptitude Accuracy Before Speed:**
  * Hit **$\ge 85\%$ untimed accuracy** on topic drills before running timed speed sets.
  * Never memorize a shortcut you cannot derive or whose boundary conditions you don't understand.
  * For Reasoning puzzles (Disha *Applicator → Builder → Cracker → Deviator*), always draw the constraint table/diagram before attempting questions.
  * For Verbal RC, cite the exact sentence/passage line supporting every answer — never rely on outside assumptions.

---

## 3. Timed OA & Coding Assessment Strategy *(Companion PDF Sec 8)*

### Before Clicking Start
* Verify section order, duration, sectional cut-offs, negative marking, navigation locks, calculator rules, allowed languages, and proctoring rules from the official invite.
* Close background apps/notifications, plug in charger, and confirm stable internet.

### The 3-Bucket Triage (Aptitude / Reasoning / Verbal)
* **Bucket A (Quick & High-Confidence):** Solve immediately on Pass 1.
* **Bucket B (Solvable with Moderate Work):** Mark and solve on Pass 2.
* **Bucket C (Uncertain / Lengthy / Unfamiliar):** Skip cleanly; attempt only if time and negative-marking math justify it.
* **Per-Question Cap:** If no clear setup emerges within **60–90 seconds** on an aptitude item, mark/skip immediately. Never spend the opening minutes fighting the hardest question.
* **Submission Buffer:** Reserve the final **3–5%** of test time to check unanswered easy items, verify code compilation, and confirm final submission.

### Coding OA Execution & Debugging Under a Clock
1. **Read Constraints First:** $N \le 10^5 \Rightarrow O(n)$ or $O(n \log n)$; $N \le 10^3 \Rightarrow O(n^2)$; $N \le 20 \Rightarrow O(2^n)$ backtracking/bitmask. Choose data structure before typing.
2. **Simplest Correct Baseline:** Write clean, readable code; avoid unnecessary abstractions under a clock.
3. **Mandatory Edge-Case Checklist (Before Submit):**
   * Empty input / $N = 0$ or $N = 1$
   * Maximum constraint bounds (time & memory limits)
   * Duplicates & all-equal elements
   * Already sorted & reverse-sorted arrays
   * Negative numbers, zeros, integer division (`//` vs Python negative floor division), off-by-one bounds, multiple test cases, raw stdin parsing (`sys.stdin.read().split()`).
4. **Hypothesis-Driven Debugging:** Classify failure (**Compile / Runtime / Wrong Answer / TLE / MLE**), trace a tiny failing input by hand, and change **one hypothesis at a time**. Remove debug `print()` statements before submitting.
5. **SQL OA Checklist:** Verify join cardinality (row multiplication?), `NULL` three-valued logic, `WHERE` vs `HAVING` grouping level, duplicates (`DISTINCT`), tie handling (`RANK` vs `DENSE_RANK` vs `ROW_NUMBER`), and `ORDER BY`.
