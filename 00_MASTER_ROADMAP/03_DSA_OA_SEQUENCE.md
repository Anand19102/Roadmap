# Python DSA OA-Priority Sequence (GfG 414 Lectures)

*Source: Ranked & Sequenced GfG Python DSA Roadmap (25 Sections, 414 Lectures).*

---

## 1. Non-Negotiable Execution Rules

1. **The 30/70 Rule:** Spend at most **30%** of DSA time watching GfG/NeetCode videos (1.25x–1.5x) and **70%** writing, dry-running, and debugging code yourself.
2. **The 25-Minute Struggle Cap:** Think and code independently for 20–25 min. If stuck, check *only* the pattern hint/whiteboard intuition, then close it and code from a blank editor.
3. **Red / Yellow / Green Re-Solve Loop:**
   * **Red** (stuck >25m, needed solution, or major bug) → Re-solve from blank editor in **3 days** → move to Yellow.
   * **Yellow** (solved slowly/messily or missed edge case) → Re-solve cleanly in **7–14 days** → move to Green.
   * **Green** (independent, optimal complexity, clean edge cases) → Spot-check at **30 days**.
4. **Complexity Header Habit:** Every `.py` solution file starts with a 2-line comment stating Time Complexity, Space Complexity, and the key edge case.

---

## 2. Ranked OA-Priority Sequence (1 to 25)

| Rank | GfG Section | Lecture Range | Count | OA Importance | High-Yield Focus | Anki Priority | Target Month |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| **1** | **Sec 2: Analysis of Algorithms** | #3–#10 *(#3 done)* | 8 | CRITICAL | Big-O, loop analysis, recursion stack & auxiliary space ($10^8$ ops rule) | HIGH | Dec 2026 |
| **2** | **Sec 6: List (Arrays/SW/Prefix)** | #49–#74 | 26 | CRITICAL | Slicing, rotations, Kadane's, majority element, sliding window, prefix sum | VERY HIGH | Dec 2026 |
| **3** | **Sec 10: Hashing (Dict & Set)** | #139–#165 | 27 | CRITICAL | Prefix sum + hashmap (subarray sum = 0/k, equal 0s/1s), `Counter`, distinct in window | VERY HIGH | Dec 2026 |
| **4** | **Sec 7: Searching (BS & 2P)** | #75–#92 | 18 | CRITICAL | Loop invariants (`<=` vs `<`), first/last occurrence, rotated array, 2-pointers, BS on answer | VERY HIGH | Dec 2026 |
| **5** | **Sec 11: String** | #166–#189 | 24 | CRITICAL | Immutability/`join`, palindrome, anagram, subsequence, longest distinct substring, KMP LPS | HIGH | Dec–Jan |
| **6** | **Sec 8: Sorting & Intervals** | #93–#130 | 38 | HIGH | Custom `key`/`cmp_to_key`, Merge Sort/inversions, Quick Sort partition, Merge Intervals, Meeting Guests *(skim radix/bucket)* | MED-HIGH | Jan 2027 |
| **7** | **Sec 9: Matrix** | #131–#138 | 8 | MED-HIGH | 2D list aliasing trap (`[[0]*c for _ in range(r)]`), snake/boundary, transpose, sorted matrix search | MEDIUM | Jan 2027 |
| **8** | **Sec 5: Recursion** | #33–#48 | 16 | HIGH | Base cases, call-stack trace, pick/not-pick subset sums, permutations | HIGH | Jan 2027 |
| **9** | **Sec 13: Stack** | #231–#252 | 22 | HIGH | Balanced parens, **Monotonic Stack** (Stock Span, NGE/PGE, Largest Histogram), O(1) Min-Stack | HIGH | Feb 2027 |
| **10** | **Sec 14: Queue** | #253–#260 | 8 | MED-HIGH | `collections.deque` $O(1)$ `popleft` vs `list.pop(0)`, BFS queue generation | MEDIUM | Feb 2027 |
| **11** | **Sec 15: Deque** | #261–#268 | 8 | MED-HIGH | Monotonic deque for **Sliding Window Maximum**, First Circular Tour | MED-HIGH | Feb 2027 |
| **12** | **Sec 12: Linked List** | #190–#230 | 41 | MED-HIGH | Dummy head, pointer order, fast-slow middle, reverse (iter/rec), merge sorted, reverse in k-groups, random pointer | MEDIUM | Feb 2027 |
| **13** | **Sec 16: Tree (Binary Trees)** | #269–#297 | 29 | CRITICAL | DFS (in/pre/post), BFS level-order, height, balanced check, diameter, LCA, construct, serialize | VERY HIGH | Mar 2027 |
| **14** | **Sec 17: Binary Search Tree** | #298–#312 | 15 | HIGH | Search, insert, delete (2-child), floor/ceiling, BST bounds *(AVL/RB awareness only)* | HIGH | Mar 2027 |
| **15** | **Sec 18: Heap (Priority Queue)** | #313–#326 | 14 | HIGH | `heapq` min/negated max-heap, Top-K, K-Closest, Merge K Sorted, Median of Stream | HIGH | Mar 2027 |
| **16** | **Sec 19: Graph** | #327–#356 | 30 | CRITICAL | Adj list, BFS/DFS, components, cycle detection, Kahn's/DFS Topo Sort, **Dijkstra** *(defer Tarjan/bridges)* | VERY HIGH | Apr 2027 |
| **17** | **Sec 21: Backtracking** | #365–#368 | 4 | MED-HIGH | Choose-explore-unchoose template, pruning, Rat in a Maze, N-Queens, Sudoku | MED-HIGH | Apr 2027 |
| **18** | **Sec 20: Greedy** | #357–#364 | 8 | MED-HIGH | Activity selection (sort by finish time), fractional knapsack, max trains | MEDIUM | Apr 2027 |
| **19** | **Sec 22: Dynamic Programming** | #369–#396 | 28 | CRITICAL | Memoization → Tabulation → Space opt, 1D DP (House Robber, Coin Change), Grid DP, LCS, LIS, Knapsack | VERY HIGH | May–Jun |
| **20** | **Sec 3: Mathematics** | #11–#22 | 12 | MEDIUM | Euclidean GCD/LCM, $\sqrt{n}$ prime check, Sieve of Eratosthenes, binary exponentiation | MEDIUM | Jun 2027 |
| **21** | **Sec 4: Bit Magic** | #23–#32 | 10 | MEDIUM | Bitwise ops, `n & (n - 1)` power of 2, XOR single/two odd occurring, bitmask power set | MEDIUM | Jun 2027 |
| **22** | **Sec 23: Trie** | #397–#400 | 4 | MEDIUM | Trie node (`children`, `is_end`), insert, search, prefix check, delete | LOW-MED | Jun 2027 |
| **23** | **Sec 25: Disjoint Set (DSU)** | #410–#414 | 5 | MED-HIGH | `find` with path compression, `union` by rank/size, Kruskal's MST | MED-HIGH | Jun 2027 |
| **24** | **Sec 24: Segment & BIT Trees** | #401–#409 | 9 | LOW-MED | Conceptual awareness (`i & -i`, dynamic range queries) — skip heavy drills unless required | LOW-MED | Optional |
| **25** | **Sec 1: Orientation** | #1–#2 *(Done)* | 2 | DONE | Already completed | NONE | Done |
