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
| 24–26 | Dynamic Programming · Greedy · Backtracking | ✅ done |
| **27** | **Divide & Conquer** | ✅ **this file** |
| 28 | Bit Manipulation | ⬜ next (type `CONTINUE`) |
| 29–37 | … (Sliding Window → Mathematical Algorithms) | ⬜ |

---

# Topic 27 — Divide & Conquer

> **Break it in pieces, solve the pieces, stitch them back together.** Divide & conquer splits a problem into **independent** subproblems of the same type, solves each **recursively**, then **combines** their answers. The independence is the whole point — unlike DP (Topic 24), nothing is recomputed, so no memoization is needed. Its running time follows a recurrence `T(n) = aT(n/b) + f(n)`, solved by the **Master Theorem** (the tool the Big-O chapter pointed here for). This is merge sort, quicksort/quickselect, counting inversions, and fast exponentiation — and the **combine** step is usually where the real ingenuity hides.

---

## 1. What Is It?

### Formal definition
**Divide & Conquer** is an algorithmic paradigm that solves a problem in three steps: **Divide** the instance into `a` smaller subproblems of the same type (each of size ≈ `n/b`), **Conquer** them by solving recursively (with a base case for small inputs), and **Combine** their solutions into the answer for the original problem. Its cost is captured by the recurrence `T(n) = a·T(n/b) + f(n)`, where `f(n)` is the divide + combine work.

### Intuition
**Big problems are hard; small copies of them are easy.** If you can split a problem so the pieces don't depend on each other, solve each piece, and merge the results cheaply, you get an efficient algorithm — often `O(n log n)` instead of `O(n²)`. Sorting is the canonical example: sorting two halves and merging them is far less work than sorting the whole thing directly.

### Real-world analogy
- **Splitting a huge task among teams** — each team handles a chunk independently, then you merge their work.
- **A tournament bracket** — resolve each half of the bracket, then play the final to combine.
- **Counting ballots by precinct** — tally each precinct separately, then sum the tallies.
- **Looking up a word in a dictionary** — open to the middle, decide which half, repeat (the decrease-and-conquer cousin: binary search).

### Why it exists
1. **Turns `O(n²)` into `O(n log n)` (or better).** When subproblems shrink by a constant factor and combining is cheap, the recurrence collapses to log-linear or faster (merge sort, FFT, Karatsuba).
2. **Independent subproblems mean no bookkeeping.** Because nothing overlaps, you never cache — simpler than DP and naturally **parallelizable**.
3. **The combine step generalizes.** Many problems (closest pair, counting inversions, maximum subarray) reduce to "solve halves + a clever merge."
4. **It's the foundation of fundamental algorithms** — the fast sorts, selection, big-number/matrix multiplication — and the Master Theorem gives a one-line complexity answer.

---

## 2. Core Theory

### 2.1 The three steps
- **Divide** — split the instance into `a` subproblems of size ≈ `n/b`.
- **Conquer** — solve each subproblem **recursively**; stop at a **base case** (size 0 or 1).
- **Combine** — merge the sub-solutions into the solution for the whole.

The **combine** step is frequently the crux: merging two sorted halves (merge sort), counting cross-boundary pairs (inversions), the strip check (closest pair), the crossing sum (maximum subarray).

### 2.2 Independence — the contrast with DP
D&C subproblems are **independent**: they share **no sub-subproblems**, so a value is never computed twice. This is exactly why **no memoization is needed** — and the precise dividing line from **dynamic programming** (Topic 24), where subproblems **overlap** and caching is essential. *Same skeleton, opposite assumption:* if you split a problem and find the pieces *do* overlap, you're looking at DP, not D&C.

### 2.3 The recurrence
The running time obeys:
```
T(n) = a · T(n/b) + f(n)
        ▲       ▲       ▲
        │       │       └ cost to divide + combine at this level
        │       └ size of each subproblem (shrink factor b)
        └ number of subproblems
```
Solving this recurrence gives the algorithm's complexity — and the **Master Theorem** does it mechanically.

### 2.4 The Master Theorem
For `T(n) = a·T(n/b) + f(n)` with `a ≥ 1`, `b > 1`, let the **critical exponent** be `c = log_b(a)` (compare the leaf work `n^c` against the per-level work `f(n)`):

| Case | Condition | Result | Who dominates |
|---|---|---|---|
| **1** | `f(n) = O(n^{c−ε})` for some `ε>0` | `T(n) = Θ(n^c)` | **leaves** (recursion) |
| **2** | `f(n) = Θ(n^c · log^k n)`, `k ≥ 0` | `T(n) = Θ(n^c · log^{k+1} n)` | **balanced** across levels |
| **3** | `f(n) = Ω(n^{c+ε})` + regularity | `T(n) = Θ(f(n))` | **root** (combine) |

(Regularity for Case 3: `a·f(n/b) ≤ k·f(n)` for some `k < 1`.) **Merge sort** has `a=2, b=2, f(n)=n` → `c = log₂2 = 1`, `f(n)=Θ(n¹)=Θ(n^c log⁰ n)` → **Case 2 (k=0)** → `Θ(n log n)`.

### 2.5 Where the work lives (recursion-tree view)
The Master Theorem cases correspond to **which level of the recursion tree carries the most work**: leaf-heavy (Case 1, many cheap-to-combine subproblems), **balanced** (Case 2, equal work per level — merge sort), or root-heavy (Case 3, an expensive combine). Summing work across levels (the recursion-tree method, §11.2) reproduces the same answers and is the fallback when the Master Theorem doesn't apply.

### 2.6 D&C vs decrease-and-conquer
**Divide & conquer** splits into **multiple** (`a ≥ 2`) subproblems and combines them. **Decrease-and-conquer** reduces to **one** smaller subproblem with a trivial combine — **binary search** (Topic 31) is the archetype (`T(n)=T(n/2)+O(1)` → `O(log n)`), as is fast exponentiation. Both are recursive; the difference is `a`.

---

## 3. Visual Understanding

### 3.1 Divide → conquer → combine
```
              problem(n)
   DIVIDE  ──▶ problem(n/b) … problem(n/b)   (a subproblems, independent)
   CONQUER ──▶ solve each recursively (base case for tiny n)
   COMBINE ──▶ f(n) work to merge sub-solutions into the answer
the COMBINE step is often where the cleverness lives
```

### 3.2 The recursion tree (merge sort: a=2, b=2, f(n)=n)
```
level 0:            [ n ]                         work = n
level 1:        [n/2]   [n/2]                     work = 2·(n/2) = n
level 2:    [n/4][n/4][n/4][n/4]                  work = 4·(n/4) = n
   ⋮                  ⋮                              ⋮
level log n: [1][1] … [1]  (n leaves)             work = n
TOTAL = n per level × (log n + 1) levels = Θ(n log n)
```

### 3.3 Merge sort — the work is in the merge
```
[5,2,8,1]
   ├ split → [5,2]            [8,1]
   │           ├ [5] [2]        ├ [8] [1]
   │           └ merge → [2,5]  └ merge → [1,8]
   └ merge [2,5] & [1,8] → [1,2,5,8]
DIVIDE is trivial (split in half); COMBINE (merge) does the sorting
```

### 3.4 Master Theorem at a glance
```
T(n) = a·T(n/b) + f(n) ,  c = log_b(a) ,  compare f(n) vs n^c:
   f(n) ≪ n^c   (Case 1) → Θ(n^c)          leaves win
   f(n) ≈ n^c   (Case 2) → Θ(n^c · log n)   balanced  ← merge sort (c=1, f=n)
   f(n) ≫ n^c   (Case 3) → Θ(f(n))          root wins
```

---

## 4. Python Implementation

### 4.1 Merge sort — the flagship (stable, O(n log n))

```python
def merge_sort(arr):
    if len(arr) <= 1:                          # base case
        return arr
    mid = len(arr) // 2
    left  = merge_sort(arr[:mid])              # divide + conquer (left half)
    right = merge_sort(arr[mid:])              # divide + conquer (right half)
    return merge(left, right)                  # COMBINE (the real work)

def merge(left, right):
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:                # '<=' keeps it STABLE
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:]); result.extend(right[j:])   # leftovers (already sorted)
    return result
```

### 4.2 Quicksort & quickselect — partition-based (in-place)

```python
import random

def partition(arr, lo, hi):
    r = random.randint(lo, hi)                 # RANDOM pivot → avoids the O(n²) worst case
    arr[r], arr[hi] = arr[hi], arr[r]
    pivot, i = arr[hi], lo
    for j in range(lo, hi):
        if arr[j] < pivot:                     # smaller elements to the left
            arr[i], arr[j] = arr[j], arr[i]; i += 1
    arr[i], arr[hi] = arr[hi], arr[i]          # pivot into its final slot
    return i

def quicksort(arr, lo=0, hi=None):
    if hi is None: hi = len(arr) - 1
    if lo < hi:
        p = partition(arr, lo, hi)             # DIVIDE (partition); no separate combine
        quicksort(arr, lo, p - 1)              # conquer left
        quicksort(arr, p + 1, hi)              # conquer right
    return arr

def quickselect(arr, k):
    """kth SMALLEST (0-indexed). Average O(n) — recurse into ONE side only."""
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        p = partition(arr, lo, hi)
        if p == k:   return arr[p]
        elif p < k:  lo = p + 1                # the kth element is to the right
        else:        hi = p - 1                # … or to the left
    return None
```
**Why quickselect is O(n):** unlike quicksort it discards one side each step, so the work is `n + n/2 + n/4 + … = 2n` on average — a geometric series, not `n log n`.

### 4.3 Counting inversions — a merge-sort variant (the classic "clever combine")

```python
def count_inversions(arr):
    def sort_count(a):
        if len(a) <= 1:
            return a, 0
        mid = len(a) // 2
        left,  cl = sort_count(a[:mid])
        right, cr = sort_count(a[mid:])
        merged, cm = merge_count(left, right)
        return merged, cl + cr + cm            # inversions: left + right + crossing
    def merge_count(left, right):
        result, i, j, inv = [], 0, 0, 0
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                result.append(left[i]); i += 1
            else:
                result.append(right[j]); j += 1
                inv += len(left) - i           # right[j] jumps ahead of ALL remaining left
        result.extend(left[i:]); result.extend(right[j:])
        return result, inv
    return sort_count(arr)[1]                   # O(n log n) (cf. Fenwick tree, Topic 16)
```

### 4.4 Fast exponentiation & maximum subarray (D&C)

```python
# FAST (BINARY) EXPONENTIATION — x^n in O(log n) multiplications
def fast_pow(x, n):                            # iterative
    if n < 0: x, n = 1 / x, -n
    result = 1
    while n:
        if n & 1:        result *= x           # odd bit → fold in current x
        x *= x                                 # square the base
        n >>= 1                                # halve the exponent
    return result

def fast_pow_rec(x, n):                        # recursive (clearer D&C structure)
    if n == 0: return 1
    half = fast_pow_rec(x, n // 2)
    return half * half * (x if n & 1 else 1)   # x^n = (x^(n//2))² · (x if n odd)

# MAXIMUM SUBARRAY (D&C) — left | right | crossing. O(n log n) (Kadane's O(n) is better;
# this illustrates the paradigm and the cross-boundary COMBINE).
def max_subarray(arr):
    def helper(lo, hi):
        if lo == hi:
            return arr[lo]
        mid = (lo + hi) // 2
        left_best  = helper(lo, mid)
        right_best = helper(mid + 1, hi)
        s = 0; left_cross = float('-inf')      # best suffix of the left half
        for i in range(mid, lo - 1, -1):
            s += arr[i]; left_cross = max(left_cross, s)
        s = 0; right_cross = float('-inf')     # best prefix of the right half
        for i in range(mid + 1, hi + 1):
            s += arr[i]; right_cross = max(right_cross, s)
        return max(left_best, right_best, left_cross + right_cross)
    return helper(0, len(arr) - 1)
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| merge sort = **stable**, O(n) extra | use `<=` in merge to preserve order; slicing copies (O(n) space) |
| **quicksort worst case** ⚠️ | sorted input + bad pivot → O(n²); use a **random** (or median-of-3) pivot |
| quickselect recurses **one side** | average O(n); median-of-medians → O(n) worst |
| **slicing overhead** ⚠️ | `arr[:mid]` copies; pass **indices** for in-place variants |
| **recursion depth** ⚠️ | deep recursion → Python ~1000 limit; iterate or raise it |
| inversions: count in the **merge** | `len(left) - i` when a right element is placed first |
| fast exp via bit tricks | `n & 1` (odd?), `n >>= 1` (halve); basis of **modular** exponentiation (Topic 37) |
| **independent subproblems** ⚠️ | if they overlap, it's **DP** (memoize) — not D&C |
| combine is the crux | most D&C cleverness lives in the merge/cross step |

---

## 5. Complexity Analysis

| Algorithm | Recurrence | Time | Space | Notes |
|---|---|---|---|---|
| **Merge sort** | `2T(n/2)+O(n)` | **O(n log n)** | O(n) | **stable**; external-sort friendly |
| **Quicksort** | `2T(n/2)+O(n)` avg | **O(n log n)** avg, **O(n²)** worst | O(log n) | in-place, not stable; random pivot |
| **Quickselect** | `T(n/2)+O(n)` avg | **O(n)** avg, O(n²) worst | O(1) | selection (kth element) |
| **Binary search** (31) | `T(n/2)+O(1)` | **O(log n)** | O(1) | decrease-and-conquer |
| **Fast exponentiation** | `T(n/2)+O(1)` | **O(log n)** | O(log n) | `x^n`, modular pow |
| **Counting inversions** | `2T(n/2)+O(n)` | **O(n log n)** | O(n) | merge-based (or Fenwick, 16) |
| **Karatsuba** (big-int ×) | `3T(n/2)+O(n)` | **O(n^{1.585})** | O(n) | beats schoolbook O(n²) |
| **Strassen** (matrix ×) | `7T(n/2)+O(n²)` | **O(n^{2.807})** | O(n²) | beats naive O(n³) |
| **Closest pair** | `2T(n/2)+O(n)` | **O(n log n)** | O(n) | geometry; strip combine |

**Why these bounds:** apply the **Master Theorem** to each recurrence. Merge sort / inversions / closest pair are `a=b=2, f=n` → `c=1`, Case 2 → `Θ(n log n)`. Binary search and fast exp are `a=1, b=2, f=O(1)` → `c=0`, Case 2 → `Θ(log n)`. Karatsuba is `a=3, b=2, f=O(n)` → `c=log₂3≈1.585 > 1` → Case 1 → `Θ(n^{1.585})`; Strassen is `a=7, b=2` → `c=log₂7≈2.807`. **Quicksort's** average `O(n log n)` assumes balanced partitions (random pivot); an **adversarial** input (already sorted, naive pivot) degrades to `O(n²)`. **Quickselect's** `O(n)` average follows from recursing into only one half (`n + n/2 + … = 2n`).

**D&C vs DP:**

| | **Divide & Conquer** | **DP (Topic 24)** |
|---|---|---|
| Subproblems | **independent** (disjoint) | **overlapping** |
| Caching | **none** needed | **essential** (memo/table) |
| Skeleton | divide → conquer → combine | optimal substructure + overlap |
| Examples | merge sort, quickselect, FFT, Karatsuba | LCS, knapsack, edit distance |

---

## 6. Dry Runs

### 6.1 Merge sort of `[5, 2, 8, 1, 9, 3]`

```
split → [5,2,8] | [1,9,3]
  [5,2,8] → [5] | [2,8] → [2,8]→[2,8] ; merge [5] & [2,8] → [2,5,8]
  [1,9,3] → [1] | [9,3] → [3,9] ; merge [1] & [3,9] → [1,3,9]
merge [2,5,8] & [1,3,9]:
  1<2 →1 ; 2<3 →2 ; 3<5 →3 ; 5<9 →5 ; 8<9 →8 ; 9 → result [1,2,3,5,8,9] ✓
```

### 6.2 Quickselect for the 3rd smallest of `[7,2,9,4,1]` (k=2, 0-indexed)

```
partition (say pivot 4): [2,1,4,9,7] → pivot index p=2
p == k(2) → return arr[2] = 4   (the 3rd smallest)
(had p < k: recurse right; p > k: recurse left — only ONE side)
```

### 6.3 Fast exponentiation `3^13`

```
13 = 1101₂
n=13 (odd): result=3      ; x=9 ; n=6
n=6  (even):              ; x=81 ; n=3
n=3  (odd): result=3·81=243 ; x=6561 ; n=1
n=1  (odd): result=243·6561=1,594,323 ; x=… ; n=0 → stop
3^13 = 1,594,323  (4 multiplications, not 12)
```

---

## 7. Patterns Recognition

### 7.1 The divide & conquer signals

| Pattern | Trigger / clue | D&C algorithm |
|---|---|---|
| **Sort efficiently** | "sort the array", "O(n log n) sort" | merge sort / quicksort |
| **kth smallest/largest** | "find the kth element", "median without full sort" | **quickselect** |
| **Count pairs across order** | "number of inversions", "reverse pairs", "count smaller after" | merge-sort variant (or Fenwick, 16) |
| **Compute `x^n` fast** | "power", "modular exponentiation", "x to the n" | **fast exponentiation** |
| **Search a sorted structure** | "sorted array / monotonic", "find/insert position" | binary search (31, decrease-and-conquer) |
| **"Solve halves, then combine"** | the problem splits cleanly with a cheap merge | generic D&C (max subarray, closest pair) |
| **Multiply huge numbers/matrices** | "n-digit multiply", "matrix product faster than n³" | Karatsuba / Strassen |

### 7.2 Keywords & hidden clues
- "**sort** efficiently / stable sort / O(n log n)" → **merge sort** (stable) or **quicksort** (in-place).
- "**kth largest/smallest**, **median**, **top-k by value** (no full sort)" → **quickselect** (average O(n)).
- "**count inversions**, **reverse pairs**, **number of significant pairs**" → **merge-sort counting** (or Fenwick, Topic 16).
- "**x^n**, **a^b mod m**, **power**" → **fast (binary) exponentiation** → O(log n).
- "**split into halves and combine**", "**maximum crossing**", "**closest pair**" → generic D&C with a clever **combine**.
- "**multiply two large numbers / matrices** faster" → **Karatsuba / Strassen**.
- *Decision cue:* if the natural recursion's subproblems **overlap**, it's **DP** (memoize), **not** D&C. If they're **independent**, it's D&C.

### 7.3 The golden divide & conquer rules
> **Split into independent subproblems, recurse, and combine — the combine step is where the work and the cleverness usually live.** Get the complexity instantly from the recurrence via the **Master Theorem** (`T(n)=aT(n/b)+f(n)`, compare `f(n)` to `n^{log_b a}`). Reach for it to **sort** (merge/quick), **select** (quickselect, O(n)), **count cross-boundary pairs** (inversions), and compute **`x^n`** (fast exp). If subproblems **overlap**, that's **DP**, not D&C.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Sort an Array** — implement merge sort or randomized quicksort.
- **Kth Largest Element in an Array** — **quickselect** (average O(n)) or a heap.
- **Count of Smaller Numbers After Self / Reverse Pairs** — merge-sort counting (or Fenwick, Topic 16).
- **Maximum Subarray** — Kadane's O(n), but the **D&C** version (cross-boundary combine) is a classic follow-up.
- **Pow(x, n)** — fast binary exponentiation, O(log n).
- **Majority Element** — Boyer–Moore O(n), with a textbook **D&C** alternative.

### 8.2 Follow-up questions to anticipate
- "Give the **complexity** via a recurrence." → state `T(n)=aT(n/b)+f(n)` and apply the **Master Theorem**.
- "Is your sort **stable / in-place**?" → merge sort stable + O(n) space; quicksort in-place but not stable.
- "Avoid quicksort's **worst case**." → randomized pivot or median-of-three; median-of-medians for O(n) selection worst case.
- "Make selection **O(n) worst case**." → **median of medians** pivot.
- "**D&C or DP** here?" → independent subproblems → D&C; overlapping → DP (memoize).
- "Multiply big numbers faster than O(n²)?" → **Karatsuba** (`3T(n/2)+O(n)` → `O(n^{1.585})`).

### 8.3 Edge cases to handle proactively
- **Empty / single-element** array (base case).
- **All duplicates** — quicksort can degrade; **3-way partition** (Dutch flag) fixes it.
- **Already sorted / reverse sorted** — quicksort's worst case with a naive pivot.
- **Negative exponents** (fast pow → reciprocal) and **`x = 0` / `n = 0`**.
- **Recursion depth** on large inputs (Python limit).
- **k out of range** in quickselect.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Quicksort with a **fixed pivot** | randomize (or median-of-three) to dodge O(n²) |
| Forgetting quicksort's **O(n²) worst** | mention it; randomize; median-of-medians for selection |
| Treating overlapping subproblems as D&C | if they overlap, it's **DP** (memoize) |
| **Slicing** in "in-place" sorts | pass **lo/hi indices**, not slices |
| Off-by-one in the **combine/merge** | careful bounds in the merge and the crossing scans |
| Counting inversions on the **wrong side** | add `len(left) - i` when a **right** element is emitted |
| **Recursion depth** overflow | iterate (fast exp, binary search) or raise the limit |
| Unstable merge (using `<` not `<=`) | use `<=` to keep equal elements in order |

### 8.5 Phrases that score points
- "I'll split, recurse, and **combine** — and read off the complexity from the recurrence with the **Master Theorem**."
- "For the kth element I'll use **quickselect** — average **O(n)** because I only recurse into one side."
- "I'll **randomize the pivot** so quicksort avoids the O(n²) worst case on sorted input."
- "These subproblems are **independent**, so it's divide & conquer; if they overlapped I'd memoize and call it DP."

---

## 9. Variations

### 9.1 Merge sort family
**Stable** comparison sort, O(n log n), great for **linked lists** (O(1) extra) and **external sorting** (data that doesn't fit in memory). The merge generalizes to **k-way merge** (with a heap, Topic 10).

### 9.2 Quicksort family
In-place, cache-friendly, average O(n log n). **Randomized pivot** avoids the worst case; **3-way (Dutch national flag) partition** handles many duplicates efficiently; **introsort** switches to heapsort when recursion gets too deep (guaranteeing O(n log n)).

### 9.3 Selection
**Quickselect** (average O(n)); **median of medians** gives **O(n) worst-case** selection by choosing a provably good pivot. Both find the kth element without fully sorting.

### 9.4 Decrease-and-conquer
**Binary search** (Topic 31) and **fast exponentiation** reduce to a *single* smaller subproblem (`a=1`), giving O(log n). The "combine" is trivial — the work is in choosing which half.

### 9.5 Fast multiplication & transforms
**Karatsuba** (3 sub-multiplications → `O(n^{1.585})`) and **Toom–Cook** for big integers; **Strassen** (7 sub-multiplications → `O(n^{2.807})`) for matrices; **FFT** (`O(n log n)`) for polynomial/convolution multiplication — all D&C built on a clever combine.

### 9.6 Geometry
**Closest pair of points** (`O(n log n)`: solve halves, check a thin middle strip) and **convex hull** (some variants) — D&C with geometric combine steps.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Stable O(n log n) sort | merge sort |
| In-place O(n log n) sort | randomized quicksort |
| kth element, average O(n) | quickselect |
| kth element, O(n) worst | median of medians |
| Search a sorted array | binary search (31) |
| `x^n` / modular power | fast exponentiation |
| Multiply huge numbers | Karatsuba / FFT |
| Overlapping subproblems | **DP** (24), not D&C |

---

## 10. Connections

```
DIVIDE & CONQUER (Topic 27)  ── divide → conquer → combine; independent subproblems ──┐
   │                                                                                   │
   ├── built on Recursion (02); complexity via the MASTER THEOREM (Big-O, 01)          │
   │                                                                                   │
   ├── CONTRAST with DP (24): independent (no caching) vs overlapping (must cache)      │
   │                                                                                   │
   ├── DECREASE-and-conquer special case → Binary Search (31), fast exponentiation     │
   │                                                                                   │
   ├── SORTING: merge sort (stable) / quicksort (in-place) — k-way merge uses Heaps (10)│
   ├── SELECTION: quickselect / median of medians                                      │
   ├── counting inversions ↔ Fenwick Trees (16) ; fast exp ↔ modular arithmetic (37)   │
   └── Karatsuba / Strassen / FFT — fast multiplication via a clever combine
```

**Mantra:** *Divide into independent subproblems, conquer recursively, combine — and the combine is where the cleverness lives. Read the complexity off the recurrence with the Master Theorem. Independent ⇒ D&C (no caching); overlapping ⇒ DP.*

---

## 11. Mathematical Foundation

### 11.1 The Master Theorem (statement & intuition)
For `T(n) = a·T(n/b) + f(n)` with `a ≥ 1`, `b > 1`, and critical exponent `c = log_b a`, the recursion tree has depth `log_b n`, `a^i` nodes at level `i`, each of size `n/b^i`, contributing `a^i · f(n/b^i)` work; the **leaves** number `a^{log_b n} = n^c` and contribute `Θ(n^c)`. The theorem compares the **per-level work** `f(n)` to the **leaf work** `n^c`:
- **Case 1** (`f` polynomially smaller than `n^c`): the **geometric series is bottom-heavy** → leaves dominate → `Θ(n^c)`.
- **Case 2** (`f ≈ n^c`, up to log factors): **every level contributes about equally** → multiply by the number of levels → `Θ(n^c log^{k+1} n)`.
- **Case 3** (`f` polynomially larger, plus regularity): the **series is top-heavy** → the root's `f(n)` dominates → `Θ(f(n))`.
This gives an instant complexity for the standard D&C recurrences without summing by hand.

### 11.2 The recursion-tree method (the fallback)
When the Master Theorem doesn't directly apply (uneven splits, unusual `f`), **sum the work level by level**: total `= Σ_{i=0}^{log_b n} a^i · f(n/b^i)`. For merge sort each level is `Θ(n)` and there are `Θ(log n)` levels → `Θ(n log n)`. The recursion-tree method both **proves** the Master Theorem's cases (by recognizing the geometric series' behavior) and **handles** recurrences outside its scope (it can be made rigorous via the substitution/induction method).

### 11.3 Why merge sort is Θ(n log n)
Merge sort satisfies `T(n) = 2T(n/2) + Θ(n)` (two halves + linear merge). Here `c = log₂2 = 1`, and `f(n) = Θ(n) = Θ(n^1 log^0 n)` → **Case 2 with k=0** → `T(n) = Θ(n log n)`. Equivalently: `log₂ n` levels, `Θ(n)` merge work per level. The bound is **worst-case** (merging is always linear), making merge sort a reliably `Θ(n log n)`, **stable** sort — at the cost of `Θ(n)` extra space.

### 11.4 Quicksort: average vs worst case
Quicksort's cost is governed by the **balance of its partitions**. A **balanced** split gives `T(n) = 2T(n/2) + Θ(n) = Θ(n log n)`. A maximally **unbalanced** split (pivot is always the min or max — e.g., sorted input with a naive first/last pivot) gives `T(n) = T(n−1) + Θ(n) = Θ(n²)`. Averaging over **random** pivots (or randomizing the input), the expected number of comparisons is `Θ(n log n)` — the splits are "good enough" with high probability. This is why **randomized pivots** make `Θ(n²)` astronomically unlikely in practice.

### 11.5 The independence requirement (vs DP)
D&C's correctness and efficiency both assume the subproblems are **independent** — they don't share sub-subproblems, so each is solved **once** and there's nothing to cache. The instant subproblems **overlap** (the same instance is reached by different recursion paths), naive D&C **recomputes** it exponentially often, and the right tool becomes **dynamic programming**: add memoization (top-down) or tabulation (bottom-up) to compute each distinct subproblem once (Topic 24). Thus *independence vs overlap* is the precise criterion separating the two paradigms — same recursive skeleton, opposite assumption about subproblem reuse.

---

## 12. Problem-Solving Framework

```
STEP 1 — CAN THE PROBLEM SPLIT INTO INDEPENDENT SUBPROBLEMS?
   "Sort", "kth element", "count cross-boundary pairs", "x^n", "solve halves and
   combine"? → DIVIDE & CONQUER. (If subproblems OVERLAP → DP, Topic 24.)

STEP 2 — DEFINE DIVIDE / CONQUER / COMBINE
   Divide: how to split (in half? around a pivot?). Conquer: recurse (base case
   for size 0/1). COMBINE: how to merge sub-answers — usually the crux.

STEP 3 — WRITE THE RECURRENCE & APPLY THE MASTER THEOREM
   T(n) = a·T(n/b) + f(n). Compute c = log_b a, compare f(n) to n^c → pick the case
   → get Θ(...). (Use the recursion-tree method if the Master Theorem doesn't fit.)

STEP 4 — IMPLEMENT WITH CARE
   In-place? pass lo/hi indices (avoid slice copies). Quicksort → RANDOM pivot.
   Selection → recurse one side (quickselect). Watch recursion depth.

STEP 5 — VERIFY & HARDEN
   Edges: empty/single, all-duplicates (3-way partition), sorted input (pivot),
   negative exponent, k out of range. Confirm the complexity and the combine bounds.
```

---

## 13. Practice Problems

### Easy
1. **Sort an Array (merge sort).** *Why here:* the canonical D&C. *Key insight:* split in half, recurse, merge; the merge does the sorting (stable, O(n log n)).
2. **Pow(x, n).** *Why here:* fast exponentiation. *Key insight:* `x^n = (x^{n/2})²` (× `x` if odd) → O(log n); handle negative `n`.
3. **Search a 2D Matrix / Binary Search.** *Why here:* decrease-and-conquer. *Key insight:* halve the search space each step → O(log n).
4. **Majority Element.** *Why here:* a textbook D&C (and Boyer–Moore). *Key insight:* the overall majority is the majority of one half or the combine count.

### Medium
5. **Kth Largest Element in an Array.** *Why here:* **quickselect**. *Key insight:* partition and recurse into only the side containing rank k → average O(n).
6. **Maximum Subarray (D&C version).** *Why here:* the cross-boundary combine. *Key insight:* the answer is in the left half, right half, or the best sum **crossing** the middle.
7. **Sort List (merge sort on a linked list).** *Why here:* D&C on a list. *Key insight:* split with slow/fast pointers, merge sorted halves — O(1) extra space (Topic 06).
8. **Different Ways to Add Parentheses.** *Why here:* D&C over expression splits. *Key insight:* split at each operator, recursively compute results of both sides, combine all pairs.

### Hard
9. **Count of Smaller Numbers After Self / Reverse Pairs.** *Why here:* merge-sort counting. *Key insight:* count cross-boundary pairs during the merge (or use a Fenwick tree, Topic 16).
10. **Median of Two Sorted Arrays.** *Why here:* binary-search divide-and-conquer. *Key insight:* binary-search the partition of the smaller array so left halves ≤ right halves → O(log(min(m,n))).
11. **The Skyline Problem.** *Why here:* D&C with a merge of building "skylines." *Key insight:* recursively build left/right skylines, then **merge** them like merge sort while tracking max heights.
12. **Beautiful Array / Count Inversions with a twist / Karatsuba multiply.** *Why here:* D&C constructions and fast multiplication. *Key insight:* build/solve from halves with a clever combine (`3T(n/2)+O(n)` for Karatsuba → `O(n^{1.585})`).

**Difficulty progression:** Easy = merge sort, fast exponentiation, and binary search → Medium = quickselect, the crossing-sum combine, and list merge sort → Hard = merge-based counting, partition binary search (median of two arrays), and skyline/fast-multiplication-style combines.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- D&C = **divide** into independent subproblems → **conquer** recursively → **combine**.
- **Independent** subproblems (no caching) — the opposite of DP's **overlapping** ones.
- Complexity from the recurrence **`T(n) = aT(n/b) + f(n)`** via the **Master Theorem** (compare `f(n)` to `n^{log_b a}`).
- Classics: **merge sort** (stable O(n log n)), **quicksort** (in-place, randomize the pivot), **quickselect** (O(n) avg), **counting inversions**, **fast exponentiation** (O(log n)).
- The **combine** step is usually where the cleverness lives.

### ⏳ 5-Minute Revision
- **Three steps:** divide / conquer / combine; base case for tiny inputs.
- **Master Theorem cases:** Case 1 `Θ(n^c)` (leaves), Case 2 `Θ(n^c log n)` (balanced — merge sort `c=1,f=n`), Case 3 `Θ(f(n))` (root). Recursion-tree method sums work per level.
- **Merge sort:** `2T(n/2)+O(n)` → `Θ(n log n)`, stable, O(n) space. **Quicksort:** avg `Θ(n log n)`, worst `Θ(n²)` (sorted + bad pivot) → randomize; not stable, in-place.
- **Quickselect:** recurse one side → `O(n)` average (`n+n/2+…=2n`); median-of-medians → O(n) worst.
- **Counting inversions:** add `len(left)-i` during the merge. **Fast exp:** square-and-multiply, O(log n).
- **Decrease-and-conquer:** one subproblem (binary search, fast exp), trivial combine.
- **Fast multiply:** Karatsuba `3T(n/2)+O(n)` → `O(n^{1.585})`; Strassen `O(n^{2.807})`; FFT `O(n log n)`.
- **vs DP:** independent → D&C (no memo); overlapping → DP (memoize). Same skeleton, opposite assumption.
- **Traps:** quicksort fixed pivot (O(n²)); slicing in "in-place" sorts; recursion depth; off-by-one in combine; treating overlap as D&C.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Sort efficiently (stable) | **merge sort** (O(n log n), O(n) space). |
| Sort in place | **quicksort** with a **random pivot**. |
| kth largest/smallest, median-ish | **quickselect** (avg O(n)); O(n) worst via median-of-medians. |
| Count inversions / reverse pairs | **merge-sort counting** (or Fenwick, 16). |
| `x^n` / modular power | **fast exponentiation** (O(log n)). |
| Sorted-array search | **binary search** (31, decrease-and-conquer). |
| "Solve halves + combine" | generic D&C — the **combine** is the crux. |
| Complexity of a D&C | recurrence + **Master Theorem**. |
| Big-number multiply | **Karatsuba** (`O(n^{1.585})`). |
| Subproblems overlap | it's **DP** (memoize), not D&C. |

**Golden rules:**
1. D&C = **divide → conquer → combine** with **independent** subproblems.
2. The **combine step** is usually where the work and the cleverness live.
3. Get complexity from `T(n)=aT(n/b)+f(n)` via the **Master Theorem** (compare `f(n)` to `n^{log_b a}`).
4. Know the canon: merge sort (stable), quicksort (randomize), quickselect (O(n)), inversions, fast exp (O(log n)).
5. **Independent ⇒ D&C (no caching); overlapping ⇒ DP** — same skeleton, opposite assumption.

---

*End of Topic 27 — Divide & Conquer. Type `CONTINUE` for Topic 28 — Bit Manipulation: binary representation, the bitwise operators and their tricks (AND/OR/XOR/shifts), masks, and techniques like XOR-pairing, lowest-set-bit, and bit-counting.*
