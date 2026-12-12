# Master Python DSA Error & Spaced Re-Solve Log

> **Re-Solve Rules:**
> * **Red** (stuck > 25m, needed solution, or major bug) $\rightarrow$ Re-solve from blank editor in **3 days** $\rightarrow$ promote to **Yellow**.
> * **Yellow** (slow/messy, missed edge case, or suboptimal complexity) $\rightarrow$ Re-solve cleanly in **7–14 days** $\rightarrow$ promote to **Green**.
> * **Green** (independent, optimal complexity, clean edge cases) $\rightarrow$ Spot-check at **30 days**.

| Date | Problem & Link | Topic | Status (R/Y/G) | Root Cause (Pattern / Edge Case / Invariant / Complexity) | Fix / Mental Model | Next Re-Solve Date |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| *YYYY-MM-DD* | *[Example] Subarray Sum Equals K* | *Hashing* | *R* | *Invariant: forgot `{0: 1}` seed for prefix starting at index 0* | *Initialize `prefix_counts = {0: 1}` before loop; check `curr - k` before updating map* | *YYYY-MM-DD* |
