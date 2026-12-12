# Phase 2: DSA and SQL Foundation

**Phase 2 Mastery Gate:** Solve common easy problems independently, explain complexity, and design/query a small relational schema. *(DSA continues throughout all later phases.)*

---

## Section 5: DSA and Problem Solving in Python *(Target depth: Strong for internship OAs)*

### 5.1 Complexity
* Time and space complexity; Big O, Omega, and Theta concepts; best, average, and worst cases; amortised complexity; recursion-stack space; complexity of Python collections; identifying bottlenecks.

### 5.2 Core Data Structures and Patterns
1. Arrays and strings
2. Hashing using dictionaries and sets
3. Two pointers
4. Sliding window
5. Prefix sums
6. Sorting and custom keys
7. Binary search
8. Stacks
9. Queues and deques
10. Linked lists
11. Recursion and backtracking
12. Trees and binary-search trees
13. Heaps and priority queues
14. Graphs *(adjacency list, BFS, DFS, connected components, cycle detection, topological sorting, shortest-path fundamentals, Dijkstra at working depth, directed vs. undirected)*
15. Greedy algorithms
16. Intervals
17. Dynamic programming fundamentals *(memoisation, tabulation, state and transition identification, 1D DP, grid DP, subsequence-style introductory problems)*
18. Tries and union-find at working depth

*(Do not prioritise competitive-programming mathematics or advanced graph algorithms before common OA patterns are stable.)*

---

## Section 9: SQL and Relational Database Design

### 9.1 SQL Fundamentals *(Target depth: Strong)*
* `CREATE`, `ALTER`, and `DROP`; `INSERT`, `SELECT`, `UPDATE`, and `DELETE`; `WHERE`; `ORDER BY`; `LIMIT` and `OFFSET`; aliases; `DISTINCT`; aggregate functions; `GROUP BY`; `HAVING`; inner, left, right, and full joins; self joins; subqueries; correlated subqueries; `CASE`; `COALESCE`; `NULL` semantics; set operations; common table expressions (CTEs); window functions; date and time queries; string operations; transactions.

### 9.2 Database Modelling *(Target depth: Strong)*
* Entities and relationships; primary keys; foreign keys; natural vs. surrogate keys; one-to-one, one-to-many, many-to-many; junction tables; nullability; unique constraints; check constraints; cascade behaviour; normalisation through third normal form (3NF); deliberate denormalisation concepts; audit timestamps; soft deletion trade-offs; ownership and tenant boundaries; storing money safely (`NUMERIC`/`DECIMAL`); time-zone-aware timestamps; schema diagrams.

### 9.3 Transactions and Concurrency *(Target depth: Working to strong)*
* ACID; `COMMIT` and `ROLLBACK`; atomic business operations; isolation-level concepts; dirty reads, non-repeatable reads, and phantom reads; lost updates; optimistic and pessimistic locking concepts; race conditions; database uniqueness as a correctness tool; retrying transaction failures carefully.

### 9.4 Indexes and Query Performance *(Target depth: Working to strong)*
* What an index is; B-tree index; composite index; column order; selectivity; unique index; partial index concept; why excessive indexes slow writes; reading basic query plans; `EXPLAIN` and `EXPLAIN ANALYZE`; avoiding $N+1$ queries; offset-pagination limitations; cursor/keyset pagination concepts.
