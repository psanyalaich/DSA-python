# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–23 | Graphs · BFS · DFS · Topo · Union-Find · Shortest Paths · MST | ✅ done |
| **24** | **Dynamic Programming** | ✅ **this file** |
| 25 | Greedy | ⬜ next (type `CONTINUE`) |
| 26–37 | … (Backtracking → Mathematical Algorithms) | ⬜ |

---

# Topic 24 — Dynamic Programming (DP)

> **Smart recursion that remembers.** When a problem can be broken into subproblems whose optimal answers build the whole (**optimal substructure**) and those subproblems **recur** (**overlapping subproblems**), DP solves each one **once** and caches it — collapsing exponential brute force into polynomial time. Master the **5-question recipe** (state, transition, base case, order, answer), the two implementations (**memoization** top-down vs **tabulation** bottom-up), and the handful of **canonical patterns** (1-D, knapsack, subsequence, grid, interval), and the vast majority of "DP-hard" problems become mechanical.

---

## 1. What Is It?

### Formal definition
**Dynamic Programming** is a technique for solving a problem by combining the solutions to **overlapping subproblems**, computing each distinct subproblem **exactly once** and **storing** its result for reuse. It applies precisely when a problem exhibits two properties: **optimal substructure** (an optimal solution is composed of optimal solutions to subproblems) and **overlapping subproblems** (the same subproblems arise repeatedly in a naive recursion).

### Intuition
It's **recursion with a memory**. A naive recursive solution often re-derives the same answers thousands of times; DP computes each answer once, writes it down, and looks it up thereafter. Equivalently (bottom-up), you **fill in a table** where each entry is built from already-computed entries — like a spreadsheet where each cell's formula references earlier cells. The "dynamic" is historical (Bellman's coinage); think of it as **"build answers from smaller answers."**

### Real-world analogy
- **A spreadsheet:** each cell depends on previously computed cells; you never recompute a cell.
- **Climbing stairs while counting routes:** the number of ways to reach step `n` is the sum of ways to reach `n−1` and `n−2` — built from smaller answers.
- **Saving intermediate math:** once you know `10!`, computing `11! = 11 × 10!` is instant — you reuse stored work.

### Why it exists
1. **Exponential → polynomial.** Many optimization/counting problems have naive recursions that branch exponentially because they recompute the same subproblems; caching makes them polynomial.
2. **It captures "optimal sequences of decisions."** Shortest paths, edit distance, knapsack, scheduling — all are "make a series of choices optimally," which is exactly optimal substructure.
3. **It's a unifying lens.** Floyd-Warshall (Topic 22), DAG longest path (Topic 20), and tree DP (Topics 11/19) are all DP — recognizing the pattern transfers across domains.
4. **It's the single most tested algorithmic technique** in interviews and contests, with a small set of reusable patterns.

---

## 2. Core Theory

### 2.1 The two prerequisites
DP applies **iff** both hold:
- **Optimal substructure** — the optimal solution to the whole is built from optimal solutions to its subproblems (this validates the **recurrence**). *Example:* a shortest path's prefix is itself a shortest path (Topic 22).
- **Overlapping subproblems** — a naive recursion solves the **same** subproblems many times (this is what makes **caching** pay off). *Example:* `fib(5)` recomputes `fib(3)` twice, `fib(2)` three times.

**The distinction from divide & conquer (Topic 27):** merge sort *also* has optimal substructure, but its subproblems are **disjoint** (the two halves never share work) — so there's nothing to cache, and it's D&C, not DP. **Overlap is the dividing line.**

### 2.2 Two implementations
- **Memoization (top-down):** write the natural recursion, add a **cache**; subproblems are solved **lazily** — only those actually reached. Easiest to write (often just `@cache`), but carries recursion overhead and Python's depth limit.
- **Tabulation (bottom-up):** determine the dependency **order** and **fill a table iteratively** from base cases up. Computes **all** states, no recursion, and usually enables **space optimization** — but you must work out a valid fill order.

### 2.3 The DP recipe — five questions
Every DP is nailed down by answering:
1. **State** — what parameters uniquely identify a subproblem? (These are the **dimensions** of your cache/table.)
2. **Recurrence (transition)** — how does a state's answer combine answers of **smaller** states?
3. **Base cases** — the smallest states with directly known answers.
4. **Order** — for tabulation, in what order to compute states so each state's dependencies are ready.
5. **Answer** — which state (or aggregate of states) holds the final result.

### 2.4 Complexity = states × transition
The running time of a DP is **(number of distinct states) × (work per transition)**, because each state is computed once. *Examples:* LCS has `O(m·n)` states × `O(1)` = `O(m·n)`; 0/1 knapsack `O(n·W)` states × `O(1)`; interval DP `O(n²)` states × `O(n)` split = `O(n³)`. **Space** is the table size, often reducible.

### 2.5 Space optimization (rolling arrays)
If a state depends only on the **previous row** (or last few values), keep just those rather than the whole table → **O(width)** or **O(1)** space. *Examples:* Fibonacci needs only the last two values; grid paths need one row; 0/1 knapsack collapses to a 1-D array (iterated **descending** in `w` so each item is used once).

### 2.6 The unifying view: DP = a DAG of subproblems
The subproblems form a **directed acyclic graph**: an edge from subproblem `A` to `B` means `A`'s answer needs `B`'s. **Tabulation** evaluates this DAG in **topological order** (Topic 20); **memoization** evaluates it **lazily** via DFS with caching (Topic 19). Shortest-path **relaxation** is DP on this DAG; **Floyd-Warshall** and **DAG longest path** are explicit instances. This is why DP feels like "graph traversal over states."

---

## 3. Visual Understanding

### 3.1 Overlapping subproblems — the Fibonacci recursion tree
```
fib(5) NAIVE recursion (note the repeats):
                 fib(5)
               /        \
           fib(4)        fib(3)
          /     \        /     \
      fib(3)   fib(2)  fib(2)  fib(1)
      /   \     ...
  fib(2) fib(1)
fib(3) computed 2×, fib(2) 3×, … → O(2ⁿ)  ⟵ the tree EXPLODES

with caching, the TREE collapses into a DAG (each fib(k) once) → O(n):
   fib(0) → fib(1) → fib(2) → fib(3) → fib(4) → fib(5)
```

### 3.2 Memoization caches results
```
fib_memo(5): need fib(4), fib(3)
  fib(4): need fib(3), fib(2) → compute & CACHE both
  fib(3): already CACHED → return instantly  ✅ (no recomputation)
every distinct subproblem solved exactly ONCE
```

### 3.3 Tabulation fills a table bottom-up
```
index:   0   1   2   3   4   5
value:   0   1   1   2   3   5
         └base┘    ↑ dp[i] = dp[i−1] + dp[i−2]
fill left → right; each cell reads already-computed cells
space-optimized: keep only the last TWO values
```

### 3.4 A 2-D DP table (LCS of "AGCAT" rows, "GAC" cols)
```
       ""  G   A   C
   ""   0   0   0   0
   A    0   0   1   1
   G    0   1   1   1
   C    0   1   1   2
   A    0   1   2   2
   T    0   1   2   2
dp[i][j] = dp[i−1][j−1]+1  if chars match,  else max(dp[i−1][j], dp[i][j−1])
answer = bottom-right cell = 2  (LCS "AC" or "GA")
```

---

## 4. Python Implementation

### 4.1 The Fibonacci progression — the canonical DP teaching ladder

```python
# 1) NAIVE recursion — O(2ⁿ): recomputes the same subproblems endlessly
def fib_naive(n):
    if n <= 1:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)

# 2) MEMOIZATION (top-down) — O(n) time, O(n) space + recursion. Often just add @cache.
from functools import cache
@cache
def fib_memo(n):
    if n <= 1:
        return n
    return fib_memo(n - 1) + fib_memo(n - 2)

# 3) TABULATION (bottom-up) — O(n) time, O(n) space, no recursion
def fib_tab(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1                                  # base cases
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]          # transition
    return dp[n]

# 4) SPACE-OPTIMIZED — O(n) time, O(1) space (rolling variables)
def fib_optimized(n):
    if n <= 1:
        return n
    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        prev2, prev1 = prev1, prev1 + prev2    # only the last two values matter
    return prev1
```
This ladder — **naive → memo → tabulation → space-optimized** — is the mental model for *every* DP: find the recurrence, cache it, flip it bottom-up, then shrink the space.

### 4.2 Interview — the workhorse patterns (linear, knapsack, grid)

```python
# CLIMBING STAIRS / HOUSE ROBBER — 1-D linear DP
def house_robber(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)   # rob x (+prev2) or skip (prev1)
    return prev1

# COIN CHANGE (min coins) — UNBOUNDED knapsack (coins reusable)
def coin_change(coins, amount):
    INF = amount + 1
    dp = [0] + [INF] * amount                  # dp[a] = fewest coins to make a
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a:
                dp[a] = min(dp[a], dp[a - c] + 1)
    return dp[amount] if dp[amount] <= amount else -1

# COIN CHANGE (number of ways) — coins OUTER loop to count combinations, not permutations
def coin_change_ways(coins, amount):
    dp = [1] + [0] * amount                    # dp[0] = 1 (the empty selection)
    for c in coins:                            # ← outer over coins (order-insensitive)
        for a in range(c, amount + 1):
            dp[a] += dp[a - c]
    return dp[amount]

# 0/1 KNAPSACK — each item once; 1-D, iterate weight DESCENDING
def knapsack_01(weights, values, W):
    dp = [0] * (W + 1)
    for i in range(len(weights)):
        for w in range(W, weights[i] - 1, -1): # descending ⇒ item i used at most once
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[W]

# UNIQUE PATHS — 2-D grid DP, space-optimized to one row
def unique_paths(m, n):
    dp = [1] * n                               # first row: 1 way each
    for _ in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]                 # from above (dp[j]) + from left (dp[j-1])
    return dp[n - 1]
```
**Key knapsack subtlety:** for **0/1** (each item once) iterate weight **descending** so an item can't be reused within the same pass; for **unbounded** (reusable) iterate **ascending**. For **counting ways**, loop coins **outer** to count combinations rather than permutations.

### 4.3 Interview — subsequence DP (LIS, LCS, edit distance)

```python
import bisect

# LIS — Longest Increasing Subsequence in O(n log n) (patience sorting)
def lis(nums):
    tails = []                                 # tails[k]=smallest tail of an incr. subseq of length k+1
    for x in nums:
        i = bisect.bisect_left(tails, x)       # strictly increasing (use bisect_right for non-strict)
        if i == len(tails):
            tails.append(x)                    # x extends the longest subsequence
        else:
            tails[i] = x                       # x replaces → keeps tails minimal
    return len(tails)

# LCS — Longest Common Subsequence, O(m·n)
def lcs(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1            # match → extend the diagonal
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])# drop one char from a or b
    return dp[m][n]

# EDIT DISTANCE (Levenshtein), O(m·n)
def edit_distance(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): dp[i][0] = i        # delete all of a's prefix
    for j in range(n + 1): dp[0][j] = j        # insert all of b's prefix
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]                 # no edit
            else:
                dp[i][j] = 1 + min(dp[i - 1][j],           # delete
                                   dp[i][j - 1],           # insert
                                   dp[i - 1][j - 1])       # replace
    return dp[m][n]
```

### 4.4 Optimized — interval DP (matrix-chain skeleton) & a memoized template

```python
# INTERVAL DP — O(n²) states (i, j) × O(n) split point = O(n³). Matrix-chain multiplication.
def matrix_chain(dims):
    """dims has len n+1; matrix i is dims[i-1] × dims[i]."""
    n = len(dims) - 1
    dp = [[0] * (n + 1) for _ in range(n + 1)]
    for length in range(2, n + 1):             # by increasing interval length
        for i in range(1, n - length + 2):
            j = i + length - 1
            dp[i][j] = float('inf')
            for k in range(i, j):              # try every split point k
                dp[i][j] = min(dp[i][j],
                               dp[i][k] + dp[k + 1][j] + dims[i-1]*dims[k]*dims[j])
    return dp[1][n]

# GENERIC MEMOIZED TEMPLATE — when the recurrence is natural but the order is fiddly
from functools import cache
def solve(args):
    @cache
    def dp(state):
        if base_case(state):                   # 1) base case
            return base_value
        best = NEUTRAL
        for choice in choices(state):          # 2) try each transition
            best = combine(best, dp(next_state(state, choice)))
        return best                            # 3) cached automatically
    return dp(initial_state)
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `@cache` / `@lru_cache(None)` | instant top-down memoization for any pure recursion |
| **state must be hashable** ⚠️ | tuples not lists for memo keys; convert as needed |
| 0/1 knapsack → iterate `w` **descending** ⚠️ | ascending would reuse an item (that's *unbounded*) |
| coin-change **ways** → coins **outer** ⚠️ | inner-coins counts permutations, not combinations |
| rolling array for O(1)/O(width) space | when `dp[i]` depends only on `dp[i−1]` (and `dp[i−2]`) |
| **recursion depth** (deep memo) ⚠️ | Python ~1000; switch to tabulation or raise the limit |
| `bisect` for LIS | O(n log n) patience sorting (`bisect_left` strict, `bisect_right` non-strict) |
| reconstruct the solution | store **parent/choice** per state, or backtrack the table |
| base cases first | a missing/incorrect base case is the #1 DP bug |
| `float('inf')` / sentinel | for min-DP; guard against using it in arithmetic blindly |

---

## 5. Complexity Analysis

| Problem (pattern) | States | Transition | Time | Space (optimized) |
|---|---|---|---|---|
| Fibonacci / climbing stairs / house robber (1-D) | O(n) | O(1) | **O(n)** | **O(1)** |
| Coin change (knapsack) | O(amount) | O(#coins) | **O(amount · coins)** | O(amount) |
| 0/1 knapsack | O(n·W) | O(1) | **O(n·W)** | **O(W)** |
| LIS | O(n) | O(log n) | **O(n log n)** | O(n) |
| LCS / edit distance (subsequence) | O(m·n) | O(1) | **O(m·n)** | O(min(m,n)) |
| Unique paths / min path sum (grid) | O(m·n) | O(1) | **O(m·n)** | O(n) |
| Interval DP (matrix-chain, burst balloons) | O(n²) | O(n) | **O(n³)** | O(n²) |
| Bitmask DP (TSP, assignment) | O(2ⁿ·n) | O(n) | **O(2ⁿ·n²)** | O(2ⁿ·n) |

**The master formula:** **time = (number of distinct states) × (work per transition)**, because each state is computed exactly once and cached. Identify the state dimensions and the per-state work, multiply, and you have the complexity — no recursion-tree counting needed. **Space** equals the table size, frequently reducible to one or two rows via a rolling array. DP's win over brute force is exactly the collapse from a recursion **tree** (often `O(2ⁿ)` or `O(branching^depth)`) to a recursion **DAG** with only `|states|` distinct nodes.

**Memoization vs tabulation:**

| | **Memoization (top-down)** | **Tabulation (bottom-up)** |
|---|---|---|
| Style | recursion + cache | iterative table fill |
| Computes | **only needed** states (lazy) | **all** states |
| Order | automatic (recursion handles it) | you must determine it |
| Overhead | recursion / **stack depth** | none |
| Space optimization | harder | **easier** (rolling arrays) |
| Ease of writing | **easiest** (`@cache`) | needs the fill order |

---

## 6. Dry Runs

### 6.1 Fibonacci with memoization

```
fib_memo(5):
  fib(5) → needs fib(4), fib(3)
    fib(4) → needs fib(3), fib(2)
      fib(3) → needs fib(2), fib(1)
        fib(2) → fib(1)+fib(0)=1 ; CACHE fib(2)=1
        fib(1)=1 → fib(3)=1+1=2 ; CACHE fib(3)=2
      fib(2) CACHED → 1 → fib(4)=2+1=3 ; CACHE fib(4)=3
    fib(3) CACHED → 2 → fib(5)=3+2=5
distinct calls: fib(0..5) = 6 (linear), not 2⁵
```

### 6.2 Coin change min (coins = [1,3,4], amount = 6)

```
dp[0]=0
dp[1]=min(.., dp[0]+1)=1
dp[2]=min(.., dp[1]+1)=2
dp[3]=min(dp[2]+1, dp[0]+1[coin3])=1
dp[4]=min(dp[3]+1, dp[1]+1[coin3], dp[0]+1[coin4])=1
dp[5]=min(dp[4]+1, dp[2]+1, dp[1]+1)=2
dp[6]=min(dp[5]+1, dp[3]+1[coin3], dp[2]+1[coin4])=2   → coins {3,3} ✓
answer: 2
```

### 6.3 LCS table ("ABC", "AC")

```
       ""  A  C
   ""   0  0  0
   A    0  1  1
   B    0  1  1
   C    0  1  2
match at (A,A) → 1 ; match at (C,C) → dp[2][1]+1 = 2
answer = dp[3][2] = 2  ("AC")
```

---

## 7. Patterns Recognition

### 7.1 How to recognize a DP problem
DP is likely when the problem asks for an **optimum or a count over a sequence of decisions** and a greedy choice **isn't** always safe:
- **"Number of ways to …"** → counting DP.
- **"Minimum / maximum cost / value / length to …"** → optimization DP.
- **"Is it possible / can you reach / can you partition …"** → boolean/decision DP.
- **"Longest / shortest subsequence/substring with …"** → subsequence DP.
- **Choices that affect future choices, where the same situation recurs** → overlapping subproblems → DP.

### 7.2 The canonical pattern families

| Family | Recurrence shape | Examples |
|---|---|---|
| **1-D / linear** | `dp[i]` from `dp[i−1]`, `dp[i−2]` | Fibonacci, climbing stairs, **house robber**, max subarray |
| **Knapsack** | include vs exclude an item | **0/1 knapsack**, unbounded, **subset sum / partition**, **coin change** |
| **Subsequence (2 strings/arrays)** | match → diagonal; else drop one | **LCS**, **edit distance**, **LIS**, distinct subsequences |
| **Grid / 2-D** | `dp[i][j]` from top/left | **unique paths**, min path sum, maximal square |
| **Interval** | split `[i..j]` at `k` | **matrix-chain**, **burst balloons**, palindrome partitioning, MCM |
| **Partition / decision** | break a sequence into valid pieces | **word break**, decode ways, perfect squares |
| **Bitmask** (advanced) | state includes a subset | **TSP**, assignment, "visited set" problems |
| **Digit** (advanced) | position + tight + accumulated | count numbers with digit constraints |
| **Tree** (Topics 11/19) | combine children (postorder) | tree diameter, house robber III, max independent set on a tree |
| **DAG** (Topic 20) | relax in topological order | DAG longest path, longest increasing path in a matrix |

### 7.3 Keywords & hidden clues
- "**number of ways / count the …**" → counting DP (sum over transitions).
- "**minimum / maximum** cost/profit/length/steps" with **choices** → optimization DP.
- "**can you / is it possible / partition into**" → boolean DP (subset sum, word break).
- "**longest / shortest** increasing/common/palindromic **subsequence/substring**" → subsequence/interval DP.
- "**knapsack / capacity / budget / target sum**" → knapsack DP.
- "**grid / robot / paths / matrix with movement**" → grid DP.
- "**multiply matrices / burst balloons / merge stones / partition the array optimally**" → interval DP.
- *Anti-signals:* a **provably safe local choice** exists → **greedy** (Topic 25), not DP; subproblems **don't overlap** → plain recursion / **divide & conquer** (Topic 27).

### 7.4 The golden DP rules
> **If it's "optimize or count over a sequence of decisions" and the same situations recur, it's DP.** Nail the **state** (what defines a subproblem), write the **recurrence** (whole from smaller parts) and **base cases**, then choose **memoization** (just add `@cache`) or **tabulation** (fill in dependency order). Complexity is **states × transition**. Optimize space with **rolling arrays** when only the last row matters.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Climbing Stairs / House Robber (I, II, III)** — 1-D linear DP (III is tree DP).
- **Coin Change / Coin Change II** — min-coins and count-ways knapsack.
- **Longest Increasing Subsequence** — O(n log n) patience sorting.
- **Longest Common Subsequence / Edit Distance** — 2-D subsequence DP.
- **0/1 Knapsack / Partition Equal Subset Sum / Target Sum** — knapsack family.
- **Unique Paths / Minimum Path Sum / Maximal Square** — grid DP.
- **Word Break / Decode Ways** — partition/decision DP.

### 8.2 Follow-up questions to anticipate
- "**Optimize the space.**" → rolling array (keep one/two rows); knapsack → 1-D.
- "**Reconstruct** the actual solution, not just its value." → store choices/parents and backtrack.
- "**Memoization or tabulation** — which and why?" → memo for sparse/awkward order; tabulation for full coverage + space optimization.
- "Could **greedy** work here?" → only if the greedy-choice property holds; otherwise DP (give a counterexample, e.g., coin change with coins {1,3,4} for 6).
- "**Bottom-up** version of your top-down solution?" → translate state order into nested loops.
- "Handle **larger constraints**?" → reduce states, compress dimensions, or find a closed form.

### 8.3 Edge cases to handle proactively
- **Empty input** (`""`, `[]`) → usually the base-case answer (0, 1, or True).
- **Single element** / **target 0** / **capacity 0**.
- **Unreachable** target → sentinel (`-1`, `inf`) handled correctly.
- **Negative numbers** (max subarray, paths) — initialize carefully.
- **Duplicates / ties** in subsequences (strict vs non-strict).
- **Overflow** — not in Python (big ints), but watch modulo requirements ("answer mod 1e9+7").

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| **Wrong state** (too few/many dimensions) | the state must *uniquely* determine a subproblem |
| **Missing / wrong base case** | the #1 DP bug — define the smallest states explicitly |
| **Wrong iteration order** (deps not ready) | fill so every dependency is computed first |
| 0/1 knapsack iterated **ascending** | iterate weight **descending** (ascending = unbounded) |
| Coin-change ways with coins **inner** | loop coins **outer** to count combinations |
| **Off-by-one** in indices / lengths | align table size and base rows (`+1` padding helps) |
| **Greedy** where DP is needed | verify the greedy-choice property; else use DP |
| **Forgetting to memoize** | exponential blowup; add `@cache` / a table |
| Mutable/unhashable memo key | use tuples; convert lists to tuples |
| Recomputing in the transition | precompute or cache sub-results |

### 8.5 Phrases that score points
- "This has **optimal substructure and overlapping subproblems**, so it's DP — let me define the **state** and **transition**."
- "I'll start **top-down with `@cache`**, then convert to **bottom-up** and **optimize space** to one row."
- "Complexity is **states × transition** — here `O(n·W)` states times O(1) work."
- "Greedy fails (counterexample: coins {1,3,4} for 6 → greedy gives 4+1+1, DP gives 3+3), so DP is necessary."

---

## 9. Variations

### 9.1 Memoization vs tabulation
Top-down (recursion + cache, lazy, easy) vs bottom-up (iterative, all states, space-optimizable). Same recurrence, different mechanics; pick by problem shape and constraints.

### 9.2 The pattern families (deep-dive pointers)
**1-D linear**, **knapsack** (0/1, unbounded, subset/partition, coin change), **subsequence** (LIS, LCS, edit distance), **grid/2-D**, **interval** (split `[i..j]`), **partition/decision** (word break, decode ways) — the bread and butter. Internalize one representative of each and most problems map onto them.

### 9.3 DP on trees (Topics 11/19)
State per node, combined from children in **postorder** (e.g., "rob this node or not" → House Robber III; tree diameter; maximum independent set). The "table" is the tree itself; the order is a DFS unwind.

### 9.4 DP on DAGs (Topic 20)
Relax states in **topological order**: DAG longest/shortest path, longest increasing path in a matrix (memoized DFS over a DAG of cells). This is the explicit "DP = topological evaluation of a subproblem DAG" view.

### 9.5 State compression
- **Bitmask DP** — encode a subset in an integer (TSP `O(2ⁿ·n²)`, assignment, "which items used").
- **Digit DP** — count integers in `[L, R]` with digit constraints (state = position, tight flag, accumulated value).
- **Rolling-array / dimension reduction** — drop a dimension when only the last layer is needed.
- **Broken-profile / SOS DP** — advanced grid/subset techniques.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Quick correct solution | memoization (`@cache`) |
| Minimal space / no recursion | tabulation + rolling array |
| Optimum over item choices | knapsack DP |
| Compare two sequences | subsequence DP (LCS/edit distance) |
| Optimal way to split/combine | interval DP |
| Subset-state problems | bitmask DP |
| Provably safe local choice exists | **greedy** (Topic 25), not DP |
| Independent subproblems | **divide & conquer** (Topic 27), not DP |

---

## 10. Connections

```
DYNAMIC PROGRAMMING (Topic 24)  ── cache overlapping subproblems; build up answers ──┐
   │                                                                                  │
   ├── = Recursion (02) + memoization (a cache, Hashing 05)                           │
   │                                                                                  │
   ├── CONTRAST: Divide & Conquer (27) — optimal substructure but NO overlap          │
   │             Greedy (25) — one safe local choice, no full recurrence              │
   │                                                                                  │
   ├── IS the same idea as: Floyd-Warshall (22), DAG longest/shortest path (20),      │
   │      shortest-path relaxation (22), tree DP = postorder (11/19)                  │
   │                                                                                  │
   ├── subproblems form a DAG → tabulation = topological order (20),                  │
   │      memoization = DFS with caching (19)                                         │
   │                                                                                  │
   └── recurrences ↔ Fibonacci/Catalan & combinatorics (Mathematical Algorithms, 37) │
```

**Mantra:** *Optimal substructure + overlapping subproblems → DP. Define the state, write the recurrence and base cases, then memoize (top-down) or tabulate (bottom-up). Time = states × transition. Overlap is what separates DP from divide & conquer; a safe local choice is what separates greedy from DP.*

---

## 11. Mathematical Foundation

### 11.1 Optimal substructure (Bellman's principle of optimality)
**Principle of optimality:** an optimal sequence of decisions has the property that, whatever the first decision and resulting state, the **remaining decisions are optimal for that resulting state**. Formally, if `OPT(s)` is the optimal value from state `s`, then `OPT(s) = best over choices c of [ cost(c) ⊕ OPT(next(s, c)) ]`. This is exactly the **recurrence** a DP encodes, and it's valid only when subproblem optima compose into the global optimum — the property you must verify before applying DP. (Counterexample where it fails: "longest *simple* path" in a general graph has no optimal substructure, which is why it's NP-hard.)

### 11.2 Overlapping subproblems and why caching wins
A naive recursion explores a **recursion tree** whose size can be exponential (`fib` is `Θ(φⁿ)`). But the number of **distinct** subproblems — the nodes of the recursion **DAG** — is only `|states|`. Memoization ensures each distinct node is evaluated **once**, so total work drops from (tree size) to (DAG size × transition) = **`|states| × transition`**. The gap between tree size and DAG size is precisely the "overlap" DP exploits; with no overlap (disjoint subproblems), the tree *is* the DAG and caching saves nothing.

### 11.3 Complexity as DAG evaluation
Computing a DP is evaluating its subproblem **DAG**: each node is processed once, doing `transition` work to combine its in-neighbors' (dependencies') values. **Tabulation** processes nodes in a **topological order** of this DAG (Topic 20); **memoization** processes them via **DFS with caching** (Topic 19). Therefore the running time is the sum of per-node work = **`Σ_states transition = |states| × (avg transition)`**, and correctness follows from each node being evaluated only after its dependencies — guaranteed by topological order (tabulation) or by recursion returning cached results (memoization).

### 11.4 Recurrences and closed forms
Many DP recurrences are **linear recurrences** with known theory: Fibonacci satisfies `F(n) = F(n−1) + F(n−2)` with closed form `F(n) = (φⁿ − ψⁿ)/√5` (golden ratio), and **Catalan numbers** `C(n) = Σ C(i)C(n−1−i)` count binary trees, balanced parentheses, and triangulations — and *are themselves* an interval-DP recurrence. Recognizing a recurrence's combinatorial identity can sometimes replace an O(n) (or O(n²)) DP with an **O(1)** formula (Topic 37).

### 11.5 DP vs greedy: the matroid/exchange boundary
Greedy is optimal exactly when the problem has the **greedy-choice property** (a locally optimal choice extends to a global optimum) — formalized for **matroids** (Topic 23's MST) and exchange arguments (Topic 25). DP is the strictly more general tool: it needs only **optimal substructure**, exploring *all* choices via the recurrence rather than committing to one. Whenever you can prove the greedy-choice property, greedy is faster; when you can't, DP's exhaustive-but-cached search is the safe fallback.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT DP? (optimize/count over decisions, with recurring subproblems)
   "Number of ways / min / max / is it possible / longest / shortest" + choices
   that recur → DP. (Safe local choice → GREEDY 25. Disjoint subproblems → D&C 27.)

STEP 2 — DEFINE THE STATE
   What parameters UNIQUELY identify a subproblem? (index, remaining capacity, two
   indices, an interval [i,j], a bitmask, position+tight…) → these are the table dims.

STEP 3 — WRITE THE RECURRENCE + BASE CASES
   Express dp[state] via SMALLER states (the choices/transitions). Pin down the
   smallest states with known answers. (A wrong/missing base case is the #1 bug.)

STEP 4 — CHOOSE MEMOIZATION OR TABULATION
   top-down: natural recursion + @cache (lazy, easy; watch recursion depth).
   bottom-up: fill in DEPENDENCY ORDER (often increasing index/length); enables
   ROLLING-ARRAY space optimization.

STEP 5 — COMPLEXITY, SPACE, RECONSTRUCTION, EDGES
   time = states × transition ; shrink space if only the last row matters ; store
   choices to reconstruct the solution. Edges: empty input, base cases, unreachable
   (-1/inf), 0/1-vs-unbounded knapsack direction, combination-vs-permutation order.
```

---

## 13. Practice Problems

### Easy
1. **Climbing Stairs.** *Why here:* the entry-point 1-D DP. *Key insight:* `dp[i] = dp[i−1] + dp[i−2]` (Fibonacci); O(1) space.
2. **House Robber.** *Why here:* the "take or skip" linear DP. *Key insight:* `dp[i] = max(dp[i−1], dp[i−2] + nums[i])`.
3. **Min Cost Climbing Stairs.** *Why here:* 1-D DP with a cost choice. *Key insight:* pay to step from `i−1` or `i−2`; take the min.
4. **Maximum Subarray (Kadane).** *Why here:* a DP in disguise. *Key insight:* `best_ending_here = max(x, best_ending_here + x)`.

### Medium
5. **Coin Change / Coin Change II.** *Why here:* min-coins and count-ways knapsack. *Key insight:* min → inner-coins; count-ways → **coins outer** (combinations).
6. **Longest Increasing Subsequence.** *Why here:* the patience-sorting trick. *Key insight:* maintain minimal tails; `bisect` gives O(n log n).
7. **Longest Common Subsequence / Edit Distance.** *Why here:* the 2-D subsequence template. *Key insight:* match → diagonal +1; else drop one character (min/max).
8. **Partition Equal Subset Sum / Target Sum.** *Why here:* subset-sum knapsack. *Key insight:* boolean/counting DP over reachable sums (target = total/2).
9. **Unique Paths / Minimum Path Sum / Maximal Square.** *Why here:* grid DP. *Key insight:* combine top and left; one-row space optimization.
10. **Word Break / Decode Ways.** *Why here:* partition/decision DP. *Key insight:* `dp[i]` true/count if some valid piece ends at `i` and `dp[start]` holds.

### Hard
11. **Burst Balloons / Matrix-Chain / Minimum Cost to Merge Stones.** *Why here:* interval DP. *Key insight:* DP over `[i..j]` splitting at `k`; think "which is last/first to act," O(n³).
12. **Best Time to Buy and Sell Stock IV / with Cooldown.** *Why here:* DP over (day, transactions, holding) state. *Key insight:* a small state machine per day; transitions buy/sell/rest.
13. **Edit Distance variants / Regular Expression & Wildcard Matching.** *Why here:* 2-D matching DP with pattern operators. *Key insight:* careful transitions for `*`/`.`; align table indices.
14. **Traveling Salesman (Held–Karp) / Bitmask DP.** *Why here:* state = (visited subset, current). *Key insight:* `dp[mask][i]` = min cost visiting `mask` ending at `i`; O(2ⁿ·n²).

**Difficulty progression:** Easy = 1-D linear recurrences (Fibonacci-family, Kadane) → Medium = knapsack, subsequence (LCS/LIS/edit distance), grid, and partition DP → Hard = interval DP, multi-dimensional state machines, pattern-matching DP, and bitmask DP.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- DP applies with **optimal substructure** (whole built from optimal parts) + **overlapping subproblems** (same parts recur) → solve each **once**, cache it.
- **Recipe:** state · recurrence · base cases · order · answer.
- **Two ways:** **memoization** (recursion + `@cache`, lazy) vs **tabulation** (iterative table, space-optimizable).
- **Time = states × transition.** Shrink space with **rolling arrays**.
- **Overlap** separates DP from divide & conquer; a **safe local choice** separates greedy from DP.

### ⏳ 5-Minute Revision
- **Ladder:** naive recursion → memoize → tabulate → optimize space (the Fibonacci progression).
- **Patterns:** 1-D linear (climb/rob) · **knapsack** (0/1 **descending**, unbounded **ascending**, coin-ways **coins outer**) · **subsequence** (LCS/edit distance/LIS) · **grid** · **interval** (split [i,j] at k, O(n³)) · partition (word break) · tree (postorder) · DAG (topo order) · bitmask/digit.
- **0/1 vs unbounded knapsack** = weight loop **descending vs ascending**; **count ways** = coins **outer** (combinations).
- **LIS O(n log n)** via patience sorting (`bisect`). **LCS/edit distance** O(m·n), 2-D.
- **DP = evaluating a subproblem DAG**: tabulation = topological order, memo = DFS+cache; Floyd-Warshall & DAG longest path are instances.
- **Reconstruct** via stored choices/parents. **Complexity** = states × transition; space often reducible to one/two rows.
- **Traps:** wrong state; missing base case; bad order; knapsack direction; combination-vs-permutation; forgetting to memoize; unhashable keys; recursion depth.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Number of ways" | counting DP (sum over transitions). |
| "Min/max cost over choices" | optimization DP (min/max over transitions). |
| "Is it possible / partition" | boolean DP (subset sum / word break). |
| Compare two strings/arrays | **LCS / edit distance** (2-D). |
| Longest increasing subseq | **LIS** O(n log n) (`bisect`). |
| Items with capacity/budget | **knapsack** (0/1 descending, unbounded ascending). |
| Grid with movement | grid DP (top + left), one-row space. |
| Optimal split/combine | **interval DP** ([i,j] split at k). |
| Subset-state problem (TSP) | **bitmask DP** `dp[mask][i]`. |
| Quick first pass | **`@cache`** top-down; then bottom-up + space-opt. |
| Greedy seems to work? | verify greedy-choice property; else **DP**. |

**Golden rules:**
1. DP = **optimal substructure + overlapping subproblems** → compute each subproblem **once**.
2. Nail the **state**, **recurrence**, and **base cases**; then **memoize** or **tabulate**.
3. **Time = states × transition**; optimize **space** with rolling arrays.
4. Learn the **patterns** (1-D, knapsack, subsequence, grid, interval, bitmask) — most problems map onto one.
5. **Overlap** distinguishes DP from divide & conquer; a **provably safe local choice** distinguishes greedy from DP.

---

*End of Topic 24 — Dynamic Programming. Type `CONTINUE` for Topic 25 — Greedy: the greedy-choice property and exchange-argument proofs, when local choices yield global optima (and when they don't), with classics like interval scheduling, Huffman coding, and the contrast with DP.*
