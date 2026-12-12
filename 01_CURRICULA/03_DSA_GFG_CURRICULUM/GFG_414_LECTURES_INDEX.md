# GeeksforGeeks Python DSA — Ranked & Sequenced 414-Lecture Index

Here is the most practical, OA-first sequence of your GeeksforGeeks Python DSA course (414 lectures across 25 sections), ordered so you build problem-solving speed and core OA patterns early — without getting bogged down by low-yield or heavy topics before your high-frequency patterns are solid.

Because you are starting structured DSA fresh in Python with limited weekday hours alongside Sem 6, Training Cell aptitude classes, and upcoming internship drives, treat this sequence as a targeted problem-solving and reference order: watch concise concept/technique lectures when needed, spend most of your time writing and debugging code yourself, and use Anki selectively for recurring invariants, templates, and traps rather than making cards for every minor lecture.

---

## Ranked & Sequenced GfG Python DSA Roadmap (1 to 25)

### 1. Section 2: Analysis of Algorithms *(Lectures #3–#10 | #3 already completed)*
* **OA & Interview Importance:** **CRITICAL (High / Core)** — Foundation for every OA time-limit check ($10^8$ operations rule) and complexity question in interviews.
* **Recurring / High-Yield Focus:** Big-O upper bounds, loop/nested-loop complexity, recursion call-stack/time analysis, and auxiliary vs. total space complexity.
* **Anki Priority:** **HIGH** — Make cards for time/space complexity rules of common loops, recursion recurrence intuition, and Python built-in operation costs.
* **Subtopics & Lectures:**
  * `#3` Order of Growth *(Completed)*
  * `#4` Big O Notation
  * `#5` Analysis of Algorithms (Background)
  * `#6` Omega Notation
  * `#7` Theta Notation
  * `#8` Analysis of Common Loops
  * `#9` Analysis of Recursion
  * `#10` Space Complexity

---

### 2. Section 6: List (Dynamic Arrays, Prefix Sum & Sliding Window) *(Lectures #49–#74)*
* **OA & Interview Importance:** **CRITICAL (Very High / Recurring)** — The #1 source of internship OA questions and technical screening problems.
* **Recurring / High-Yield Focus:** Kadane's algorithm (max subarray sum), prefix sums, sliding window, array rotation, majority element, and off-by-one/boundary handling.
* **Anki Priority:** **VERY HIGH** — Make cards for Kadane's state update, prefix-sum index math, fixed vs. variable sliding window templates, and rotation tricks.
* **Subtopics & Lectures:**
  * `#49` List (Dynamic Sized Array) Introduction
  * `#50` Working of List in Python
  * `#51` Average or Mean of a List
  * `#52` Separate Even and Odd
  * `#53` Get Smaller Elements
  * `#54` Slicing (List, Tuple And String)
  * `#55` Comprehensions in Python
  * `#56` Largest Element in a List
  * `#57` Second Largest Element in a list
  * `#58` Check if a list is Sorted
  * `#59` Reverse a List in Python
  * `#60` Remove Duplicates
  * `#61` Play with an array
  * `#62` Happiest Triplet
  * `#63` Left Rotate a List by one
  * `#64` Left Rotate by d Places
  * `#65` Maximum Subarray Sum
  * `#66` Longest Even Odd Subarray
  * `#67` Maximum Circular Sum SubArray
  * `#68` Majority Element
  * `#69` Min Number of Flips
  * `#70` Sliding Window Technique
  * `#71` Subarray with Given Sum
  * `#72` Prefix Sum Technique
  * `#73` Equilibrium Point
  * `#74` Maximum Appearing Element in Ranges

---

### 3. Section 10: Hashing (Dictionaries & Sets) *(Lectures #139–#165)*
* **OA & Interview Importance:** **CRITICAL (Very High / Recurring)** — Essential for turning $O(n^2)$ lookups into $O(n)$ solutions across arrays, strings, and subarrays.
* **Recurring / High-Yield Focus:** Prefix sum + hash map (subarray sum equals $k$ / $0$, longest subarray with target sum or equal 0s and 1s), frequency counting (`Counter`), and set deduplication.
* **Anki Priority:** **VERY HIGH** — Make cards for the prefix-sum-to-hashmap pattern, `defaultdict`/`Counter` idioms, and hash-map collision/average-$O(1)$ caveats.
* **Subtopics & Lectures:**
  * `#139` Introduction to Hashing
  * `#140` Hashing Application
  * `#141` Direct Address Table
  * `#142` Hashing Functions
  * `#143` Collision Handling
  * `#144` Chaining
  * `#145` Implementation of Chaining in Python
  * `#146` Open Addressing
  * `#147` Double Hashing
  * `#148` Frequencies in a Limited Array
  * `#149` Implementation of Open Addressing in Python
  * `#150` Chaining vs Open Addressing
  * `#151` Set in Python
  * `#152` Dictionary in Python
  * `#153` Count Distinct Elements in a List
  * `#154` Intersection of two Arrays
  * `#155` Distinct Substrings
  * `#156` Subarray with 0 sum in Python
  * `#157` Subarray with Given Sum
  * `#158` Check for Palindrome Permutation
  * `#159` Longest Subarray with given sum
  * `#160` Longest Subarray with equal number of zero and one
  * `#161` Longest Common Span with Same sum in Binary Array
  * `#162` Count distinct elements in every window
  * `#163` More than n/k Occurence
  * `#164` More than n/k Occurences ($O(nk)$ solution)
  * `#165` Count Subarray with k odds

---

### 4. Section 7: Searching (Binary Search & Two Pointers) *(Lectures #75–#92)*
* **OA & Interview Importance:** **CRITICAL (Very High / Recurring)** — High-frequency OA pattern, especially rotated arrays, boundary search, and binary search on monotonic answer spaces.
* **Recurring / High-Yield Focus:** First/last occurrence, search in rotated sorted array, two-pointer pair/triplet problems, and "binary search on answer" (like allocating minimum pages).
* **Anki Priority:** **VERY HIGH** — Make cards for loop invariant (`left <= right` vs. `left < right`), `mid` overflow/update rules (`mid + 1` / `mid - 1`), and how to spot monotonic feasibility predicates.
* **Subtopics & Lectures:**
  * `#75` Binary Search in Python
  * `#76` Recursive Binary Search in Python
  * `#77` Analysis of Binary Search
  * `#78` Index of First Occurrence in a Sorted Array
  * `#79` Index of Last Occurrence
  * `#80` Count 1's in a Sorted Binary List
  * `#81` Square Root
  * `#82` Sorted Array Search
  * `#83` Search in Rotated Array 2
  * `#84` Find Kth Rotation
  * `#85` Count Occurrences in a Sorted Array
  * `#86` Two Pointers Approach
  * `#87` Triplet in a Sorted Array
  * `#88` Median of Two Sorted Arrays
  * `#89` Repeating Elements (Part 1)
  * `#90` Repeating Element (Part 2)
  * `#91` Allocate Minimum Pages (Naive Method)
  * `#92` Allocate Minimum pages (Binary Search)

---

### 5. Section 11: String *(Lectures #166–#189)*
* **OA & Interview Importance:** **CRITICAL (Very High / Recurring)** — Very common in OAs alongside arrays and hashing.
* **Recurring / High-Yield Focus:** Subsequence/anagram checks, longest substring with distinct characters (sliding window + hash/last-seen index), reversing words/strings, and KMP LPS intuition.
* **Anki Priority:** **HIGH** — Make cards for string immutability/list-join trick in Python, distinct-substring window contraction, and KMP LPS array meaning.
* **Subtopics & Lectures:**
  * `#166` Strings in Python
  * `#167` Escape Sequences and Raw Strings
  * `#168` Formatted String in Python
  * `#169` String Comparison in Python
  * `#170` String Operations Part (1)
  * `#171` String Operations Part (2)
  * `#172` Reverse A String in Python
  * `#173` Validate an IP Address
  * `#174` Check For Palindrome In Python
  * `#175` Check if a String is Subsequence of Other
  * `#176` Check for Anagram in Python
  * `#177` Leftmost Repeating Character
  * `#178` Reverse words in a string
  * `#179` Overview of Pattern Searching
  * `#180` Pattern Searching in Python
  * `#181` Naive Pattern Searching
  * `#182` Improved Naive Pattern Searching for Distinct
  * `#183` Rabin Karp Algorithm
  * `#184` KMP Algorithm (Part 1: Constructing LPS Array)
  * `#185` KMP Algorithm (Part 2: Complete Algorithm)
  * `#186` Lexicographic rank of a String
  * `#187` Longest Substring With Distinct Characters
  * `#188` Multiply two strings
  * `#189` String Subsequence

---

### 6. Section 8: Sorting & Intervals *(Lectures #93–#130)*
* **OA & Interview Importance:** **HIGH (Frequent)** — Custom sorting keys, merge sort divide-and-conquer, partition ideas, and overlapping intervals appear often in OAs and interviews.
* **Recurring / High-Yield Focus:** Python `sort`/`sorted` with `key` and `functools.cmp_to_key`, merge overlapping intervals, meeting maximum guests (sweep-line/events), and merge-sort inversion counting; do not spend hours memorizing every elementary sort or rare bucket/radix variant on your first pass.
* **Anki Priority:** **MEDIUM-HIGH** — Make cards for interval overlap merge condition, sweep-line start/end event sorting, and $O(n \log n)$ merge-sort logic.
* **Subtopics & Lectures:**
  * `#93` Sorting in Python
  * `#94` List Sort in Python
  * `#95` Sorted in Python
  * `#96` Stability in Sorting Algorithm
  * `#97` Bubble Sort
  * `#98` Selection Sort
  * `#99` Insertion Sort in Python
  * `#100` Merge sort introduction
  * `#101` Merge Two Sorted Arrays
  * `#102` Merge Subarrays
  * `#103` Merge Sort Algorithm
  * `#104` Merge Sort Analysis
  * `#105` Union of two sorted array
  * `#106` Intersection of two sorted array
  * `#107` Count inversions in Array
  * `#108` Partition a Given Array
  * `#109` Hoare's Partition
  * `#110` Quick Sort Introduction
  * `#111` Quick Sort using Lomuto Partition
  * `#112` Quick Sort using Hoare's Partition
  * `#113` Analysis of Quick Sort
  * `#114` Space Analysis of Quick Sort
  * `#115` Heap Sort
  * `#116` Overview of sorting algorithm
  * `#117` Tail Call Elimination in Quick Sort
  * `#118` Kth Smallest
  * `#119` Minimum Difference in an Array
  * `#120` Chocolate Distribution Problem
  * `#121` Sort an array with two types of element
  * `#122` Sort an array with three types of elements
  * `#123` Merge overlapping intervals
  * `#124` Meeting the maximum guests
  * `#125` Counting Sort
  * `#126` Cycle Sort
  * `#127` Radix Sort - Introduction
  * `#128` Radix Sort - Python Implementation
  * `#129` Bucket Sort - Introduction
  * `#130` Bucket Sort Implementation

---

### 7. Section 9: Matrix *(Lectures #131–#138)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Moderate / Periodic)** — Clean 2D index manipulation and row-wise sorted matrix search come up periodically in OAs.
* **Recurring / High-Yield Focus:** 2D list creation trap (`[[0]*cols for _ in range(rows)]` vs. shallow row multiplication), transpose, boundary/snake traversal, and row-wise sorted matrix search.
* **Anki Priority:** **MEDIUM** — Make cards for the Python 2D list aliasing pitfall (`* rows` bug) and index mapping rules.
* **Subtopics & Lectures:**
  * `#131` Multidimentional Array in Python
  * `#132` Passing a 2D array as argument in Python
  * `#133` Matrix in Snake Pattern
  * `#134` Matrix Boundary Traversal
  * `#135` Transpose of a Matrix
  * `#136` Row with max 1s
  * `#137` Median of a row wise sorted matrix
  * `#138` Median in a row-wise sorted Matrix - implementation

---

### 8. Section 5: Recursion *(Lectures #33–#48)*
* **OA & Interview Importance:** **HIGH (Foundational for Trees, Backtracking & DP)** — Crucial because trees, graphs, backtracking, and DP rely on clean recursive thinking and base cases.
* **Recurring / High-Yield Focus:** Base case + state reduction, call-stack tracing, subset/subsequence generation, and permutation templates.
* **Anki Priority:** **HIGH** — Make cards for how to design a base case, avoid infinite recursion, and trace pick/not-pick recursion trees.
* **Subtopics & Lectures:**
  * `#33` Recursion Introduction
  * `#34` Applications of Recursion
  * `#35` Practice For Recursion (Part 1)
  * `#36` Practice For Recursion (Part 2)
  * `#37` Print 1 to N using Recursion in Python
  * `#38` Print N to 1 using Recursion in Python
  * `#39` Tail Recursion
  * `#40` Writing base cases in Recursion
  * `#41` Sum Of Digits Using Recursion
  * `#42` Palindrome Check Using Recursion
  * `#43` Rope Cutting Problem
  * `#44` Tower of Hanoi in Python
  * `#45` Josephus Problem in Python
  * `#46` Find all distinct subset (or subsequence) sums
  * `#47` Printing all Permutations
  * `#48` Restrictive Candy Crush

---

### 9. Section 13: Stack *(Lectures #231–#252)*
* **OA & Interview Importance:** **HIGH (Frequent)** — Monotonic stack and balanced-parentheses/expression problems are classic OA staples.
* **Recurring / High-Yield Focus:** Balanced parentheses, Next/Previous Greater Element (monotonic stack), Stock Span, Largest Rectangle in Histogram, and min-stack design.
* **Anki Priority:** **HIGH** — Make cards for monotonic stack invariant (increasing vs. decreasing stack) and next/previous greater element index tracking.
* **Subtopics & Lectures:**
  * `#231` Stack Data Structure
  * `#232` Stack in Python
  * `#233` Linked List Implementation of Stack in Python
  * `#234` Applications of Stack
  * `#235` Check for Balanced Parenthesis in Python
  * `#236` Implement two Stacks in an Array
  * `#237` Implement K Stacks in an Array
  * `#238` Stock Span Problem
  * `#239` Previous Greater Element
  * `#240` Next Greater Element
  * `#241` Largest Area in a Histogram - Part 1
  * `#242` Largest Area in a Histogram - Part 2
  * `#243` Largest Rectangle with all 1's
  * `#244` Stack with getMin() in O(1)
  * `#245` Design a Stack with getMin() in $O(1)$ Space
  * `#246` Infix, Prefix and Postfix Introduction
  * `#247` Infix to Postfix (Simple Solution)
  * `#248` Infix to Postfix (Efficient Solution)
  * `#249` Evaluation of Postfix
  * `#250` Infix to Prefix (Simple Solution)
  * `#251` Infix to Prefix (Efficient Solution)
  * `#252` Evaluation of Prefix

---

### 10. Section 14: Queue *(Lectures #253–#260)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Moderate)** — Core FIFO structure and the building block for BFS and sliding-window queues.
* **Recurring / High-Yield Focus:** Using `collections.deque` (`append`/`popleft` in $O(1)$ instead of `list.pop(0)` in $O(n)$) and BFS-style queue generation.
* **Anki Priority:** **MEDIUM** — Make cards for `collections.deque` vs. list queue complexity and BFS level ordering.
* **Subtopics & Lectures:**
  * `#253` Queue Data Structure
  * `#254` Application of Queue Data structure
  * `#255` Queue in Python
  * `#256` Linked List Implementation of Queue in Python
  * `#257` Queue Implementation using Circular List
  * `#258` Implement Stack using Queue
  * `#259` Reverse a Queue
  * `#260` Generate first n numbers with the given digits

---

### 11. Section 15: Deque *(Lectures #261–#268)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Moderate / High for Sliding Window Max)** — Sliding window maximum (deque storing indices) is a classic OA/interview pattern.
* **Recurring / High-Yield Focus:** Monotonic deque for maximums of all subarrays of size $k$ and circular tour / gas-station style reasoning.
* **Anki Priority:** **MEDIUM-HIGH** — Make cards for sliding-window-maximum deque eviction rules (out-of-window front & smaller back elements).
* **Subtopics & Lectures:**
  * `#261` Deque Introduction
  * `#262` Deque Applications
  * `#263` Deque in Python
  * `#264` Linked List Implementation of Deque
  * `#265` List Implementation of Deque
  * `#266` Design a data structure with min/max operations
  * `#267` Maximums of all subarrays of size k
  * `#268` First Circular Tour

---

### 12. Section 12: Linked List *(Lectures #190–#230)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Moderate)** — Less dominant than arrays/hashing/trees/graphs in modern OAs, but still tested in interviews and pointer-logic rounds.
* **Recurring / High-Yield Focus:** Reversing a linked list (iterative & recursive), middle node / fast-slow pointers, merging two sorted lists, and reverse in groups of $k$.
* **Anki Priority:** **MEDIUM** — Make cards for pointer-reassignment order (never lose `next` reference before linking) and dummy-head pattern.
* **Subtopics & Lectures:**
  * `#190` Problems with Array Data Structure
  * `#191` Linked List Introduction in Python
  * `#192` Simple Linked List Implementation in Python
  * `#193` Applications of Linked List
  * `#194` Traversing a Linked List in Python
  * `#195` Search in Linked List
  * `#196` Insert At The Beginning of Linked list in Python
  * `#197` Insert at The End Of Linked List
  * `#198` Insert at Given Position in Singly Linked list
  * `#199` Delete First Node Of Linked List in Python
  * `#200` Delete Last Node of Linked List
  * `#201` Delete a node with pointer given to it
  * `#202` Sorted Insert Linked List in Python
  * `#203` Middle of Linked List
  * `#204` Nth Node From end of Linked List
  * `#205` Remove duplicates from a sorted Singly Linked List
  * `#206` Reverse a Linked List In Python
  * `#207` Recursive Reverse A Linked List (Part 1)
  * `#208` Recursive Reverse A Linked List (Part 2)
  * `#209` Doubly Linked List in Python
  * `#210` Singly Vs Doubly Linked List (Advantages & Disadvantages)
  * `#211` Insert at the Beginning of DLL in Python
  * `#212` Insert at the End of DLL in Python
  * `#213` Delete Head of A Doubly Linked List
  * `#214` Delete Last Node of DLL in Python
  * `#215` Reverse A Doubly Linked Llist in Python
  * `#216` Circular Linked List in Python
  * `#217` Circular Linked List (Advantages & Disadvantages)
  * `#218` Circular Linked List traversal
  * `#219` Insert at the Beginning of Circular Linked List
  * `#220` Insert at The End of A Circular Linked List
  * `#221` Delete Head of circular Linked List
  * `#222` Delete Kth Node of Circular Linked List
  * `#223` Reverse a linked list in groups of size k
  * `#224` Segregate Even and Odd Nodes
  * `#225` Pairwise Swap Nodes
  * `#226` Clone a linked list with Random Pointer
  * `#227` Merge two sorted linked lists
  * `#228` Palindrome Linked List
  * `#229` Rotate doubly Linked List
  * `#230` Remove all occurences of duplicates in a linked list

---

### 13. Section 16: Tree (Binary Trees) *(Lectures #269–#297)*
* **OA & Interview Importance:** **CRITICAL (Very High / Recurring)** — A core pillar of SDE technical interviews and medium/hard OA rounds.
* **Recurring / High-Yield Focus:** DFS traversals (inorder, preorder, postorder), BFS level-order traversal, height/depth, balanced tree check, diameter, Lowest Common Ancestor (LCA), and views/construction.
* **Anki Priority:** **VERY HIGH** — Make cards for postorder-return-value pattern (height/diameter/balanced) vs. top-down state passing, and LCA logic.
* **Subtopics & Lectures:**
  * `#269` Tree Data Structure
  * `#270` Application of Tree
  * `#271` Binary Tree in Python
  * `#272` Tree Traversal
  * `#273` Inorder Traversal in Python
  * `#274` Preorder Traversal in Python
  * `#275` Postorder Traversal in Python
  * `#276` Height of Binary Tree
  * `#277` Print Node at K distance
  * `#278` Level Order Traversal
  * `#279` Size of Binary Tree in Python
  * `#280` Maximum in Binary Tree
  * `#281` Left View of Binary Tree
  * `#282` Check for Balanced Binary Tree
  * `#283` Maximum Width of Binary Tree
  * `#284` Convert Binary Tree to Doubly Linked List
  * `#285` Construct Binary Tree from Inorder and Preorder
  * `#286` Tree Traversal in Spiral Form
  * `#287` Diameter of a Binary Tree
  * `#288` LCA of Binary Tree (Part 1)
  * `#289` LCA of Binary Tree (Part 2)
  * `#290` Burn a Binary Tree from a Leaf
  * `#291` Foldable Binary Tree
  * `#292` Count Nodes in a Complete Binary Tree
  * `#293` Serialize and Deserialize a Binary Tree
  * `#294` Bottom View of Binary Tree
  * `#295` Iterative Inorder Traversal
  * `#296` Iterative Preorder Traversal
  * `#297` Iterative Preorder Traversal (Space Optimized)

---

### 14. Section 17: Binary Search Tree (BST) *(Lectures #298–#312)*
* **OA & Interview Importance:** **HIGH (Frequent)** — Important extension of binary trees; sorted inorder property and range/bounds reasoning are common interview topics.
* **Recurring / High-Yield Focus:** Search, insert, delete (especially 2-children node replacement), floor/ceiling, and BST bounds validation; AVL/Red-Black trees are good conceptual awareness for CS/interviews rather than heavy coding drills.
* **Anki Priority:** **HIGH** — Make cards for BST inorder sorted property, floor/ceiling update rules, and delete-node cases.
* **Subtopics & Lectures:**
  * `#298` Binary Search Tree (Background)
  * `#299` Binary Search Tree(Introduction)
  * `#300` Search in BST
  * `#301` Insert in BST
  * `#302` Delete a node from BST
  * `#303` Floor in BST (Problem and Solution Idea)
  * `#304` BST Floor in Python
  * `#305` Ceiling in BST in Python
  * `#306` Self Balancing BST
  * `#307` AVL Tree
  * `#308` Red Black Tree
  * `#309` Root to Leaf Paths
  * `#310` Fix BST with Two Nodes Swapped
  * `#311` BST with Dead End
  * `#312` Applications of BST

---

### 15. Section 18: Heap (Priority Queue) *(Lectures #313–#326)*
* **OA & Interview Importance:** **HIGH (Frequent)** — Top-K, K-closest, merging K sorted lists/arrays, and running median appear frequently in OAs and interviews.
* **Recurring / High-Yield Focus:** Using Python's `heapq` (min-heap only; negate values for max-heap, store `(priority, item)` tuples), top-K elements, merge K sorted arrays, and two-heaps median stream.
* **Anki Priority:** **HIGH** — Make cards for `heapq` min-heap/max-heap negation trick, push/pop/heapify complexities, and top-K heap size ($k$ vs. $n$).
* **Subtopics & Lectures:**
  * `#313` Binary Heap Introduction
  * `#314` Heap Python Implementation (Introduction)
  * `#315` Binary Heap Insert
  * `#316` Binary Heap (Extract min and Heapify)
  * `#317` Decrease Key and Delete Operations
  * `#318` Build Heap
  * `#319` Heap Sort
  * `#320` Heapq in Python
  * `#321` Maximize Toys
  * `#322` K Largest Elements
  * `#323` K Closest Element
  * `#324` Search insert position of K in a sorted array
  * `#325` Merge K sorted Arrays
  * `#326` Median of a Stream

---

### 16. Section 19: Graph *(Lectures #327–#356)*
* **OA & Interview Importance:** **CRITICAL (Very High / Recurring)** — One of the highest-impact topics for mid/hard OA problems and SDE interviews.
* **Recurring / High-Yield Focus:** Adjacency list, BFS (unweighted shortest path & multi-source/grid traversal), DFS, connected components, cycle detection, topological sort (Kahn's BFS & DFS), and Dijkstra's algorithm. Tarjan/articulation points/bridges are lower-frequency in standard intern OAs — keep as secondary/later unless targeting harder rounds.
* **Anki Priority:** **VERY HIGH** — Make cards for BFS vs. DFS use cases, Kahn's in-degree topological sort, cycle detection, and Dijkstra priority-queue relaxation.
* **Subtopics & Lectures:**
  * `#327` Introduction to Graph
  * `#328` Graph Representation (Adjacency Matrix)
  * `#329` Graph Representation (Adjacency List)
  * `#330` Graph Adjacency List Representation in Python
  * `#331` Adjacency Matrix and List Comparison
  * `#332` Breadth First Search in Python
  * `#333` BFS for Disconnected Graph
  * `#334` Connected Components in an Undirected Graph using BFS
  * `#335` Applications of BFS
  * `#336` Steps by Knight
  * `#337` Depth First Search
  * `#338` DFS For Disconnected Graph
  * `#339` Connected Components in an Undirected Graph using DFS
  * `#340` Applications of DFS
  * `#341` Shortest Path in an Unweighted Graph
  * `#342` Topological Sorting (Kahn's BFS Based Algortihm)
  * `#343` Topological Sorting (DFS Based Algorithm)
  * `#344` Shortest Path in DAG
  * `#345` Prim's Algorithm/Minimum Spanning Tree
  * `#346` Implementation of Prims Algorithm
  * `#347` Dijkstra's Shortest Path Algorithm
  * `#348` Implementation of Dijkstra Algorithm
  * `#349` Kosaraju's Algorithm Part 1
  * `#350` Kosaraju's Algorithm Part 2
  * `#351` Bellman Ford Shortest Path Algorithm
  * `#352` Articulation Point
  * `#353` Bridges in Graph
  * `#354` Tarjans Algorithm
  * `#355` Kruskal's Algorithm
  * `#356` Word Wrap

---

### 17. Section 21: Backtracking *(Lectures #365–#368)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Moderate / Interview Staple)** — Explores all valid configurations with pruning; shows up in medium coding rounds and interviews.
* **Recurring / High-Yield Focus:** Choose-explore-unchoose (backtrack) template, visited/constraint pruning, subsets/combinations/permutations, and grid search (like Rat in a Maze).
* **Anki Priority:** **MEDIUM-HIGH** — Make cards for the 3-step backtrack state-undo template and pruning condition placement.
* **Subtopics & Lectures:**
  * `#365` Concept of backtracking
  * `#366` Rat In a Maze
  * `#367` N Queen Problem
  * `#368` Solve the Sudoku

---

### 18. Section 20: Greedy *(Lectures #357–#364)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Moderate / Frequent)** — Often paired with sorting and intervals in OAs.
* **Recurring / High-Yield Focus:** Activity selection / interval scheduling (sorting by end time) and fractional knapsack (value-to-weight ratio); verify exchange/greedy intuition rather than guessing.
* **Anki Priority:** **MEDIUM** — Make cards for why sorting by finish time works in interval scheduling and when greedy fails vs. DP.
* **Subtopics & Lectures:**
  * `#357` Introduction to Greedy Algorithms
  * `#358` Activity Selection Problem
  * `#359` Activity Selection
  * `#360` Fractional Knapsack Problem
  * `#361` Fractional Knapsack in Python
  * `#362` Maximum trains for which stoppage can be provided
  * `#363` Huffman Coding (introduction)
  * `#364` Huffman Algorithms

---

### 19. Section 22: Dynamic Programming (DP) *(Lectures #369–#396)*
* **OA & Interview Importance:** **CRITICAL (Very High for Tougher OAs & Interviews)** — Often separates strong OA scorers from average ones, though it requires solid recursion and array/grid habits first.
* **Recurring / High-Yield Focus:** Memoization (top-down) vs. tabulation (bottom-up), defining DP state & transition, 1D DP (house robber / max non-adjacent sum / coin change), LCS/LIS patterns, and 1D space optimization. Advanced interval/MCM/game DP can come after core 1D/knapsack/LCS/LIS patterns are solid.
* **Anki Priority:** **VERY HIGH** — Make cards for how to define `dp[i]` / `dp[i][j]`, base cases, transition equations, and space-optimization rolling arrays.
* **Subtopics & Lectures:**
  * `#369` Introduction to DP
  * `#370` Dynamic Programming Memoization
  * `#371` Dynamic Programming Tabulation
  * `#372` Variation of LCS
  * `#373` Coin Change - Part 1 (Recursive Solution)
  * `#374` Coin Change - Part 2 (DP Solution)
  * `#375` Longest Increasing Subsequence in O(nLogn)
  * `#376` Variations of LIS (Part 1)
  * `#377` Variations of LIS (Part 2)
  * `#378` Rope Cutting (DP Solution)
  * `#379` Minimum coins to make a given value
  * `#380` Optimal Strategy for a Game - Part 1 (Recursive Solutions)
  * `#381` Optimal Strategy for a Game - Part 1 (DP Solution)
  * `#382` Egg Dropping Puzzle - Part 1
  * `#383` Egg Dropping Puzzle - Part 2
  * `#384` Count BSTs with n Keys
  * `#385` Maximum Sum with No Two Consecutive
  * `#386` Matrix Chain Multiplication - Naive Solution
  * `#387` Matrix Chain Multiplication - DP Solution
  * `#388` Palindrome Partitioning
  * `#389` Allocate Minimum Pages (Naive Method)
  * `#390` Allocate Minimum Pages - DP Solution
  * `#391` Longest Repeating Subsequence
  * `#392` Brackets in Matrix Chain Multiplication
  * `#393` Rod Cutting
  * `#394` Largest square formed in a matrix
  * `#395` All Palindromic Partitions
  * `#396` Better String

---

### 20. Section 3: Mathematics *(Lectures #11–#22)*
* **OA & Interview Importance:** **MEDIUM (Situational / Aptitude & Math OAs)** — Useful for number-theoretic checks, GCD/LCM, primes, and fast modular/exponentiation logic, though less central than arrays/hashing/graphs/DP.
* **Recurring / High-Yield Focus:** Euclidean GCD/LCM, prime check up to $\sqrt{n}$, Sieve of Eratosthenes, and binary exponentiation (computing power).
* **Anki Priority:** **MEDIUM** — Make cards for Euclidean GCD formula, $\sqrt{n}$ primality loop, and binary exponentiation bit-squaring steps.
* **Subtopics & Lectures:**
  * `#11` Sum of Natural numbers
  * `#12` Count Digits
  * `#13` Palindrome Number
  * `#14` Factorial of a number
  * `#15` GCD or HCF of two numbers
  * `#16` LCM of two numbers
  * `#17` Check for Prime
  * `#18` Prime Factorization
  * `#19` All Divisors of a Number
  * `#20` Sieve of Eratosthenes
  * `#21` Computing Power
  * `#22` Iterative Power (Binary Exponentiation)

---

### 21. Section 4: Bit Magic *(Lectures #23–#32)*
* **OA & Interview Importance:** **MEDIUM (Situational / Bit-Trick OAs)** — Helpful for XOR tricks, power-of-two checks, and bit-masking subsets; not needed every day but very quick to learn.
* **Recurring / High-Yield Focus:** Bitwise `&`, `|`, `^`, `~`, `<<`, `>>`, checking $k$-th bit, power of two (`n & (n - 1) == 0`), and single/two odd-occurring numbers via XOR.
* **Anki Priority:** **MEDIUM** — Make cards for XOR properties ($x \oplus x = 0$, $x \oplus 0 = x$), `n & (n - 1)` trick, and bit shift operations.
* **Subtopics & Lectures:**
  * `#23` Bitwise Operators in Python Part 1
  * `#24` Bitwise Operators in Python Part 2
  * `#25` Binary Representation of Negative Numbers
  * `#26` Check Kth bit is set or not
  * `#27` Count Set Bits
  * `#28` Find the only Odd
  * `#29` Power of 2
  * `#30` One Odd Occurring
  * `#31` Two odd occurring
  * `#32` Power Set using Bitwise

---

### 22. Section 23: Trie *(Lectures #397–#400)*
* **OA & Interview Importance:** **MEDIUM (Niche / Prefix & Autocomplete Problems)** — Appears occasionally for prefix matching, word search, or XOR/dictionary problems.
* **Recurring / High-Yield Focus:** Trie node structure, insert, search, prefix check, and delete/cleanup.
* **Anki Priority:** **LOW-MEDIUM** — Make 2–3 cards for Trie node fields (`children`, `is_end`) and time/space trade-offs vs. hash sets.
* **Subtopics & Lectures:**
  * `#397` Trie Data Structure (Introduction)
  * `#398` Trie (Representation, Search and Insert)
  * `#399` Trie Delete
  * `#400` Count Distinct Rows in a Binary Matrix

---

### 23. Section 25: Disjoint Set (Union-Find) *(Lectures #410–#414)*
* **OA & Interview Importance:** **MEDIUM-HIGH (Useful for Graph Connectivity & Kruskal)** — Very clean and compact data structure for dynamic connectivity, cycle detection in undirected graphs, and Kruskal's MST.
* **Recurring / High-Yield Focus:** `find` with path compression and `union` by rank/size.
* **Anki Priority:** **MEDIUM-HIGH** — Make cards for path-compression find, union-by-rank/size, and near-constant $\alpha(n)$ amortized time.
* **Subtopics & Lectures:**
  * `#410` Disjoint Set Introduction
  * `#411` Find and Union Operations on Disjoint Sets
  * `#412` Union by Rank
  * `#413` Path Compression
  * `#414` Kruskal's Algorithm

---

### 24. Section 24: Segment and Binary Indexed Trees (Fenwick Tree) *(Lectures #401–#409)*
* **OA & Interview Importance:** **LOW-MEDIUM FOR MOST INTERNSHIP OAs (Higher in Competitive/Harder Coding Rounds)** — Range sum/min/max queries with point/range updates; good to know conceptually, but lower priority than core patterns until your fundamentals are rock-solid.
* **Recurring / High-Yield Focus:** Fenwick tree (BIT) prefix sum & point update with LSB $= i \mathbin{\&} -i$, and segment tree build/query/update structure.
* **Anki Priority:** **LOW-MEDIUM** — Make a couple of cards for Fenwick index `i & -i` and when segment/BIT trees beat prefix sums (dynamic updates).
* **Subtopics & Lectures:**
  * `#401` Segment Tree (Introduction)
  * `#402` Constructing Segment Tree
  * `#403` Range Query on Segment Tree
  * `#404` Update query on Segment Tree
  * `#405` Binary Indexed Tree (Intoduction)
  * `#406` Binary Indexed Tree (An Example Problem)
  * `#407` Binary Indexed Tree (Prefix Sum)
  * `#408` Binary Indexed Implementation (Update Operation)
  * `#409` Binary Indexed Tree (Construction)

---

### 25. Section 1: DSA - What, Why and How? *(Lectures #1–#2 | #1 and #2 already completed)*
* **OA & Interview Importance:** **ORIENTATION ONLY (Already Completed)** — You have already finished both lectures (`#1` and `#2`) in this section, so there is nothing left to do here.
* **Anki Priority:** **NONE**
* **Subtopics & Lectures:** No algorithm or coding patterns to memorize.
  * `#1` Why is DSA Important?? *(Completed)*
  * `#2` Roadmap to learn DSA *(Completed)*

---

## Quick Rules for Using This List Without Getting Bogged Down
* **Don't watch all 414 videos sequentially:** Jump straight to `#2` (Analysis of Algorithms), then `#6` (List), `#10` (Hashing), `#7` (Searching), and `#11` (String) so you get high-ROI OA problem-solving traction right away.
* **Keep Anki tight:** Put templates, invariants, edge cases, and complexity rules in Anki — not full problem statements or bloated code blocks.
* **Pair every topic with hands-on problem solving:** Watching a 10-minute video explains the idea; solving problems on your own (and logging where you got stuck) builds real OA speed[cite: 60, 75].
