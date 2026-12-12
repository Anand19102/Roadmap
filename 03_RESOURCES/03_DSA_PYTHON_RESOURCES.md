# Python DSA & Problem-Solving Resource Bank (100% Free)

*Curriculum 3: Designed to pair directly with your GeeksforGeeks Python DSA course (414 lectures) so video concepts convert into independent OA speed.*

---

## 1. Primary Structured Spine (Concept + Syntax)
* **Core Course:** **GeeksforGeeks — Complete DSA in Python (414 lectures)** — followed strictly in our ranked OA-priority order (`00_MASTER_ROADMAP/03_DSA_OA_SEQUENCE.md`):
  > Complexity → Lists → Hashing → Searching → Strings → Sorting/Intervals → Matrix → Recursion → Stack → Queue → Deque → Linked List → Trees → BST → Heaps → Graphs → Backtracking → Greedy → DP → Math → Bit Magic → Trie → Disjoint Set.
* **How to Use:** Treat GfG lectures as your concept unlock, not the finish line. Watch at 1.25x–1.5x, pause before the code walkthrough to write logic yourself, and skip grinding low-yield lectures (obscure sorting variants, Segment Trees) until core OA patterns are solid.

---

## 2. Best Free Backup Explainers (YouTube — Python-First & Intuition-First)
*Use only when a GfG explanation feels dry, rushes a mental model, or uses non-idiomatic Python:*

* **NeetCode** (YouTube & `neetcode.io`): #1 free Python DSA explainer for clean, idiomatic Python 3 solutions, visual whiteboard dry-runs, and pattern recognition across Arrays, Sliding Window, Binary Search, Trees, Graphs, and DP.
* **Greg Hogg** (YouTube — *DSA in Python Playlist*): Crisp, concise Python-native walkthroughs of Big-O, Hash Maps, Two Pointers, Heaps (`heapq`), Trees, Graphs, and DP — ideal for quick 10-minute resets.
* **takeUforward / Striver** (YouTube — *Graphs, Trees & Dynamic Programming Playlists*): Unmatched first-principles intuition for Recursion/Backtracking, Binary Trees, Graphs (BFS/DFS/Topo/Dijkstra/DSU), and DP (Memoization → Tabulation → Space Optimization). State-transition thinking translates 1:1 into Python.
* **Abdul Bari** (YouTube): Surgical backup strictly for Time/Space Complexity, Recurrence Relations, Divide & Conquer, and Greedy/DP textbook fundamentals.

---

## 3. Curated Problem Sheets & Hands-On Practice *(70% of DSA Time)*
* **NeetCode 150** (`neetcode.io/practice` — Free): Primary hands-on problem sheet. Every pattern from your GfG sequence maps cleanly to NeetCode 150 (clear the Blind 75 core first, then complete all 150).
* **LeetCode** (`leetcode.com` — Free Tier): Primary coding judge for OA-style constraints, edge cases, and clean Python 3 submissions. Use tags only after finishing a topic's core NeetCode problems.
* **GeeksforGeeks Practice** (`geeksforgeeks.org/explore`): Best for solving the exact practice problems attached to your GfG lectures (especially during Dec–Jan Lists, Hashing, and Searching).
* **Striver's A2Z DSA Sheet** (`takeuforward.org` — Free): Optional extra structured medium problems on Binary Search on Answer, Trees, Graphs, or DP after NeetCode 150.

---

## 4. Timed OA Coding & Speed-Debugging Practice
* **LeetCode Weekly / Biweekly Virtual Contests (Free):** After finishing Searching, Strings, and Stacks, run 1 virtual contest (90 min, 4 problems) every 1–2 weeks. Focus strictly on solving Q1 (Easy) + Q2 (Medium) cleanly without peeking.
* **HackerRank** (`hackerrank.com` — *Problem Solving & Python Tracks*): Essential for raw stdin/stdout input parsing (`sys.stdin.read().split()`) and strict problem statements, since campus OAs (HirePro, Mettl, HackerRank) often omit LeetCode's pre-parsed function signatures.
* **CodeChef / Codeforces — Skip for Now:** Explicitly skip competitive-programming rating grinds; your goal is internship/placement OA reliability, not CP math.

---

## 5. Visualization, Dry-Run & Python Internals Tools (Free)
* **Python Tutor** (`pythontutor.com/visualize.html`): Paste tricky recursion, linked list, or shallow-vs-deep-copy snippets to watch the call stack, heap objects, and pointers live.
* **VisuAlgo** (`visualgo.net`): Interactive visualizer for Sorting, Binary Heaps, BST operations, BFS/DFS, Dijkstra, and Union-Find.
* **Big-O Cheat Sheet** (`bigocheatsheet.com`) & **Official Python Wiki TimeComplexity** (`wiki.python.org/moin/TimeComplexity`): Authoritative reference for exact Python `list`, `dict`, `set`, and `deque` complexities.

---

## 6. DSA Retention & Anti-Tutorial-Hell Rules
1. **The 30/70 Rule:** Max **30%** watching videos, **70%** writing, dry-running, and debugging code independently.
2. **The 25-Minute Struggle Cap:** Think and code for 20–25 minutes. If stuck, read *only* the pattern hint or watch the whiteboard intuition, then close it and code from a blank editor.
3. **Complexity Header Habit:** Before submitting, write a 2-line comment at the top of every `.py` file with Time Complexity, Space Complexity, and the key edge case (empty, 1-element, duplicates, negatives).
4. **Anki Discipline:** Never put whole solutions in `DSA Pattern Engine`. Store only pattern triggers → templates, loop invariants (`left <= right` vs `left < right`), and Python gotchas (`heapq` negation, `deque` $O(1)$ `popleft`, `[[0]*c for _ in range(r)]`).
5. **Spaced Re-Solve Tracker (3-Day / 14-Day Rule):** Any problem not solved independently within 25–30 min is marked Red/Yellow in `13_TRACKING_LOGS_ANKI/logs/dsa_errors.md` and re-solved from a blank editor 3 days later.
