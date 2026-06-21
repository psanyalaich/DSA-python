# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Built by merging course/book/repo knowledge and filling every gap with first-principles explanation. Python-first, beginner → advanced.

**How to use this handbook**
- Each file = **one topic** from the 37-topic roadmap, in dependency order.
- Every topic follows the same 14-section structure, so you always know where to look.
- The **Connections** section in each topic links forward/backward — read it to see the bigger map.
- **Revision Notes** (1-min / 5-min / cheat sheet) at the end of each topic are your pre-interview ammo.

**Roadmap progress**

| #      | Topic                                 | Status                   |
| ------ | ------------------------------------- | ------------------------ |
| **01** | **Big-O Analysis**                    | ✅ **this file**          |
| 02     | Recursion                             | ⬜ next (type `CONTINUE`) |
| 03     | Arrays                                | ⬜                        |
| 04     | Strings                               | ⬜                        |
| 05–37  | … (Hashing → Mathematical Algorithms) | ⬜                        |

---

# Topic 01 — Big-O Analysis (Asymptotic Complexity)

> The "measuring tape" of computer science. Before you can choose *the right* data structure or algorithm, you must be able to **predict how it scales**. Every other topic in this handbook is graded against the vocabulary defined here.

---

## 1. What Is It?

### Formal definition
**Asymptotic analysis** describes how the **resource usage** of an algorithm (time or space) grows **as the input size `n` → ∞**, ignoring machine-specific constants and lower-order terms.

The most-used notation, **Big-O**, gives an **asymptotic upper bound**:

> `f(n) = O(g(n))` if there exist positive constants `c` and `n₀` such that
> `0 ≤ f(n) ≤ c · g(n)` for all `n ≥ n₀`.

In plain English: *beyond some input size `n₀`, `f` never grows faster than a constant multiple of `g`.* `g(n)` is the "shape" of the growth; `c` and `n₀` absorb all the messy real-world details.

### Intuition
You don't care that one laptop is 3× faster than another, or that a loop has 5 instructions vs 8. Those are **constant factors** — they shift the line up or down but don't change its *shape*. What kills you at scale is the **shape**: a quadratic algorithm will *always* lose to a linear one once `n` is big enough, no matter how fast your hardware or how tight your constant.

Big-O answers: **"If I 10× the input, what happens to the running time?"**
- O(1): nothing.
- O(log n): adds a tiny constant.
- O(n): also 10×.
- O(n²): 100×.
- O(2ⁿ): catastrophe.

### Real-world analogy
Think of **shipping options**, not stopwatch times:
- A **flat-rate envelope** (O(1)) costs the same whether it holds 1 page or 5.
- **Per-item pricing** (O(n)) scales linearly with how much you ship.
- **"Introduce everyone at a party to everyone else"** (O(n²)) — 10 guests = 45 handshakes, 100 guests = 4,950 handshakes.
- **A phone-book lookup by halving** (O(log n)) — doubling the book adds just *one* extra split.

You pick a shipping *category* to reason about cost at scale; you pick a complexity *class* to reason about runtime at scale.

### Why it exists
1. **Hardware independence** — compare algorithms without benchmarking on every machine.
2. **Scalability focus** — predict behavior at `n = 10⁶` from analysis, not experiment.
3. **Design guidance** — tells you *before coding* whether an approach can possibly pass the constraints.
4. **A shared language** — "can you do better than O(n²)?" is the single most common sentence in technical interviews.

---

## 2. Core Theory

### 2.1 The five asymptotic notations

| Notation | Name | Bound | Mnemonic | Definition (∃ c, n₀ > 0 s.t. ∀ n ≥ n₀) |
|----------|------|-------|----------|------------------------------------------|
| `O(g)` | Big-O | Upper (≤) | "at most" | `0 ≤ f(n) ≤ c·g(n)` |
| `Ω(g)` | Big-Omega | Lower (≥) | "at least" | `0 ≤ c·g(n) ≤ f(n)` |
| `Θ(g)` | Big-Theta | Tight (=) | "exactly, up to constants" | `c₁·g(n) ≤ f(n) ≤ c₂·g(n)` |
| `o(g)` | little-o | Strict upper (<) | "grows strictly slower" | `f(n)/g(n) → 0` |
| `ω(g)` | little-omega | Strict lower (>) | "grows strictly faster" | `f(n)/g(n) → ∞` |

**Limit shortcut** (works for the functions you meet in practice). Let `L = limₙ→∞ f(n)/g(n)`:
- `L = 0` → `f = o(g)` (so also `O(g)`)
- `L = c` (finite, > 0) → `f = Θ(g)`
- `L = ∞` → `f = ω(g)` (so also `Ω(g)`)

**Analogy to comparison operators:** `O ≈ ≤`, `Ω ≈ ≥`, `Θ ≈ =`, `o ≈ <`, `ω ≈ >`.

> ⚠️ **The #1 misconception:** Big-O is **not** "worst case." Big-O is an *upper bound on a function*. You can talk about the Big-O of the best case, average case, or worst case. People *colloquially* use O() for worst case because that's the function they usually bound — but they are independent ideas (see §2.5).

### 2.2 The growth-rate hierarchy (memorize this order)

```
O(1) < O(log log n) < O(log n) < O(√n) < O(n) < O(n log n)
     < O(n²) < O(n³) < O(2ⁿ) < O(3ⁿ) < O(n!) < O(nⁿ)
```

Two whole "families" to keep straight:
- **Polynomial** (`nᵏ`): tractable. "P".
- **Exponential / factorial** (`kⁿ`, `n!`): intractable beyond tiny `n`.

The jump from polynomial to exponential is the single most important boundary in algorithm design.

### 2.3 The simplification rules (how to *reduce* a raw count to Big-O)

1. **Drop constant factors.** `O(3n) = O(n)`, `O(n/2) = O(n)`.
2. **Drop lower-order terms.** `O(n² + n + 7) = O(n²)` — the fastest-growing term dominates.
3. **Sum rule (sequential code):** total = the **max** of the parts. `O(n) + O(n²) = O(n²)`.
4. **Product rule (nested code):** total = the **product**. A loop running `n` times around work that costs `O(m)` is `O(n·m)`.
5. **Log base is irrelevant.** `log₂ n`, `log₁₀ n`, `ln n` differ only by a constant factor (`logₐ n = log_b n / log_b a`), so all are `O(log n)`. *(But the base of an exponent matters: `2ⁿ` ≠ `3ⁿ`.)*

### 2.4 Invariants & properties

- **Reflexivity:** `f = O(f)`, `f = Ω(f)`, `f = Θ(f)`.
- **Transitivity:** if `f = O(g)` and `g = O(h)` then `f = O(h)` (holds for all five notations).
- **Symmetry of Θ:** `f = Θ(g)` ⇔ `g = Θ(f)`.
- **Transpose symmetry:** `f = O(g)` ⇔ `g = Ω(f)`; `f = o(g)` ⇔ `g = ω(f)`.
- **Θ is the "AND" of O and Ω:** `f = Θ(g)` ⇔ `f = O(g)` **and** `f = Ω(g)`.
- **Constants vanish:** for any constant `k > 0`, `k·f = Θ(f)`.

These let you treat asymptotic classes almost like an ordering on functions — which is exactly how you reason about "is approach A asymptotically better than B?"

### 2.5 Case analysis vs notation (the cross-product)

These are **two independent axes.** Any algorithm has a function for each *case*, and you can describe each function with any *notation*.

| | What it measures |
|---|---|
| **Best case** | Fewest operations over all inputs of size `n` (often a lucky early exit) |
| **Worst case** | Most operations over all inputs of size `n` (the guarantee that matters in interviews) |
| **Average case** | Expected operations over a probability distribution of inputs |
| **Amortized** | Average cost *per operation* across a worst-case *sequence* of operations (see §9) |

**Example — linear search** for a key in an unsorted list:
- Best: `Θ(1)` (key is first).
- Worst: `Θ(n)` (key absent or last).
- Average (uniform): `Θ(n)` (~`n/2` comparisons).

> Interview rule of thumb: when someone says "the complexity," they mean **worst-case time** unless they say otherwise.

### 2.6 Important observations

- **Big-O hides the constant — and sometimes the constant wins.** For small `n`, an `O(n²)` algorithm with a tiny constant can beat an `O(n log n)` one with a huge constant. (This is *why* real sort implementations like Timsort switch to insertion sort for small subarrays.)
- **Two variables → two symbols.** Graph algorithms are `O(V + E)`, not `O(n)`. Don't collapse independent inputs.
- **Output size counts.** Generating all subsets is `Ω(2ⁿ)` *because the output itself is `2ⁿ` items* — no algorithm can beat that. This is an **output-sensitive** lower bound.
- **Space is analyzed the same way**, and includes the **recursion call stack** (a common blind spot).

---

## 3. Visual Understanding

### 3.1 Operations as `n` grows (≈ at 10⁸ ops/sec, "—" = astronomically infeasible)

| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) | O(2ⁿ) | O(n!) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 1 | ~3 | 10 | ~33 | 100 | 1,024 | 3,628,800 |
| 100 | 1 | ~7 | 100 | ~664 | 10,000 | 1.3×10³⁰ | 9.3×10¹⁵⁷ |
| 1,000 | 1 | ~10 | 1,000 | ~9,966 | 1,000,000 | — | — |
| 10⁶ | 1 | ~20 | 10⁶ | ~2×10⁷ | 10¹² | — | — |
| 10⁹ | 1 | ~30 | 10⁹ | ~3×10¹⁰ | — | — | — |

Read the columns as "how bad does it get": O(log n) barely moves; O(n²) explodes by `n = 10⁶`; O(2ⁿ) is dead on arrival past `n ≈ 40`.

### 3.2 Shape of the curves (relative growth)

```
runtime
  ^
  |                                                     2^n   n!
  |                                                    /     /
  |                                               .   /     /
  |                                          n^2 .   /     /
  |                                        /     .  /     /
  |                                      /      . /     /
  |                          n log n   /      ./     /
  |                        _______   /      / /    /
  |                  n   /        \ /     // /   /
  |              ____/         X  /     // /  /
  |        ___/         ______/ \/    //_/_/
  |   ___/        _____/        /____//
  | _/_______/log n ___________/  √n
  |/_____________________________________________________ > n
       small n                       large n
```
**Takeaway:** near the origin everything is tangled (constants dominate); far to the right the hierarchy is brutal and absolute.

### 3.3 The "doubling test" — fastest way to *recognize* complexity empirically

If you **double `n`** and measure the time ratio:

| Time multiplies by… | Complexity is… |
|---|---|
| ~1× (unchanged) | O(1) |
| + a constant | O(log n) |
| ~2× | O(n) |
| ~2× and a bit (`2 + 2/log n`) | O(n log n) |
| ~4× | O(n²) |
| ~8× | O(n³) |
| **squares** (e.g., from 1s → 1s² behavior) | O(2ⁿ) |

### 3.4 Decision picture: constraint → required complexity (the CP cheat-map)

```
 n ≤ 12        → O(n!)            permutations / brute force
 n ≤ 20        → O(2^n)          subset enumeration, bitmask DP
 n ≤ 100       → O(n^3)          Floyd–Warshall, interval DP
 n ≤ 2,000     → O(n^2)          DP tables, nested loops
 n ≤ 10^5      → O(n log n)      sorting, heaps, segment trees, divide & conquer
 n ≤ 10^6      → O(n)            two pointers, prefix sums, hashing
 n ≤ 10^8      → O(n) tiny const, or O(log n)
 n ≥ 10^9      → O(log n) / O(1) math, binary search on the answer
```
*(Assumes ~10⁸ simple operations per second — a standard contest rule of thumb.)*

---

## 4. Python Implementation

Big-O isn't a data structure you "implement" — you **analyze** code and **measure** it. So this section gives you (a) canonical code for each complexity class, (b) the rules for reading complexity off code, and (c) an empirical profiler.

### 4.1 Beginner — one representative snippet per class

```python
# O(1) — constant: work independent of n
def first_element(arr):
    return arr[0] if arr else None          # one indexing op, always

# O(log n) — logarithmic: the search space halves each step
def binary_search(arr, target):             # arr must be sorted
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2                 # integer midpoint
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1                     # discard left half
        else:
            hi = mid - 1                     # discard right half
    return -1

# O(n) — linear: touch each element once
def total(arr):
    s = 0
    for x in arr:                            # n iterations
        s += x
    return s

# O(n log n) — linearithmic: n elements, log n "levels" (e.g., good sorts)
def sort_then_first(arr):
    arr = sorted(arr)                        # Timsort: O(n log n)
    return arr[0]

# O(n^2) — quadratic: nested loop over the same data
def has_duplicate_pair(arr):
    n = len(arr)
    for i in range(n):                       # outer: n
        for j in range(i + 1, n):            # inner: ~n
            if arr[i] == arr[j]:
                return True
    return False

# O(2^n) — exponential: branch into two recursive calls each step
def fib_naive(n):
    if n < 2:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)   # T(n)=T(n-1)+T(n-2)

# O(n!) — factorial: generate every permutation
def permutations(seq):
    if len(seq) <= 1:
        return [seq]
    out = []
    for i in range(len(seq)):
        rest = seq[:i] + seq[i+1:]
        for p in permutations(rest):
            out.append([seq[i]] + p)
    return out
```

### 4.2 Interview — *how to read complexity off code* (the analysis "rules")

```python
# Rule A: sequential statements → ADD (then keep the max)
def example_a(arr):
    s = sum(arr)            # O(n)
    arr.sort()              # O(n log n)   <-- dominates
    return s, arr           # O(n log n) total

# Rule B: nested loops → MULTIPLY the iteration counts
def example_b(matrix):      # matrix is n x m
    total = 0
    for row in matrix:      # n
        for val in row:     # m
            total += val    # O(1)
    return total            # O(n * m)

# Rule C: loop bound that SHRINKS/GROWS → use a summation, not n*n
def example_c(arr):
    n = len(arr)
    count = 0
    for i in range(n):          # i = 0..n-1
        for j in range(i):      # inner runs i times
            count += 1
    return count
# inner work = 0 + 1 + 2 + ... + (n-1) = n(n-1)/2  →  O(n^2)
# (Triangular nested loops are STILL O(n^2), not O(n).)

# Rule D: loop whose index MULTIPLIES/DIVIDES → logarithmic
def example_d(n):
    i = 1
    steps = 0
    while i < n:             # 1, 2, 4, 8, ... up to n
        i *= 2               # doubling -> log2(n) iterations
        steps += 1
    return steps             # O(log n)

# Rule E: two SEPARATE loops over n → O(n), not O(n^2)
def example_e(arr):
    for x in arr:  pass      # O(n)
    for x in arr:  pass      # O(n)
    # total O(n) + O(n) = O(n)

# Rule F: recursion → write the recurrence, then solve (see §11 Master Theorem)
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left  = merge_sort(arr[:mid])    # T(n/2)
    right = merge_sort(arr[mid:])    # T(n/2)
    return _merge(left, right)       # O(n) merge
# T(n) = 2T(n/2) + O(n)  →  O(n log n)
```

### 4.3 Optimized — an empirical complexity profiler

Measuring the **doubling ratio** is the single best sanity check that your analysis is right.

```python
import time
from typing import Callable

def profile(func: Callable, sizes, make_input):
    """Print runtime and the doubling-ratio for each size.
    A ratio near 2 ⇒ O(n); near 4 ⇒ O(n^2); near 1 ⇒ O(1)/O(log n)."""
    prev_t = None
    print(f"{'n':>10} {'time(s)':>12} {'ratio':>8}")
    for n in sizes:
        data = make_input(n)
        t0 = time.perf_counter()
        func(data)
        t = time.perf_counter() - t0
        ratio = (t / prev_t) if prev_t else float('nan')
        print(f"{n:>10} {t:>12.6f} {ratio:>8.2f}")
        prev_t = t

# Example: confirm has_duplicate_pair is ~O(n^2) (ratio ≈ 4 when n doubles)
if __name__ == "__main__":
    sizes = [1000, 2000, 4000, 8000]
    profile(has_duplicate_pair, sizes, make_input=lambda n: list(range(n)))
    # worst case = no duplicates, so it scans everything
```

### 4.4 Python-specific gotchas (these silently change your real complexity)

| Operation | Cost | Trap |
|---|---|---|
| `list.append(x)` | **amortized O(1)** | individual appends occasionally trigger an O(n) resize (see §9) |
| `list.insert(0, x)` / `list.pop(0)` | **O(n)** | shifts every element — use `collections.deque` for O(1) ends |
| `x in my_list` | **O(n)** | membership in a **list** is linear; in a **set/dict** it's O(1) |
| `x in my_set` / `dict[key]` | **O(1)** avg | hashing — prefer for lookups |
| `arr[a:b]` (slice) | **O(b−a)** | slicing **copies**; a slice in a loop can turn O(n) into O(n²) |
| `s += char` in a loop (str) | **O(n²)** | strings are immutable; build a `list` and `''.join()` → O(n) |
| `sorted()` / `list.sort()` | **O(n log n)** | Timsort; near-sorted data hits its O(n) best case |
| `min`/`max`/`sum` | **O(n)** | a single pass, but still linear |
| `copy.deepcopy` | **O(size)** | can be far more expensive than it looks |

> **Most common hidden-quadratic bug:** string concatenation in a loop, and `list.pop(0)` in a loop. Both *look* O(n) but are O(n²).

---

## 5. Complexity Analysis

### 5.1 Reference: common algorithms

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Access array index | Θ(1) | Θ(1) | Θ(1) | O(1) |
| Linear search | Θ(1) | Θ(n) | Θ(n) | O(1) |
| Binary search (sorted) | Θ(1) | Θ(log n) | Θ(log n) | O(1) iter / O(log n) rec |
| Insertion sort | Θ(n) | Θ(n²) | Θ(n²) | O(1) |
| Merge sort | Θ(n log n) | Θ(n log n) | Θ(n log n) | O(n) |
| Quicksort | Θ(n log n) | Θ(n log n) | Θ(n²) | O(log n) avg stack |
| Heapsort | Θ(n log n) | Θ(n log n) | Θ(n log n) | O(1) |
| Hash lookup | Θ(1) | Θ(1) | Θ(n) (all collide) | O(n) |
| BFS / DFS (graph) | — | Θ(V+E) | Θ(V+E) | O(V) |
| Dijkstra (binary heap) | — | — | Θ((V+E) log V) | O(V) |

### 5.2 Why those bounds hold (the *reasoning*, not memorization)

- **Binary search → O(log n):** each step **halves** the candidate range: `n → n/2 → n/4 → … → 1`. Number of halvings to reach 1 = `log₂ n`. (See §11.1 for why "halving ⇒ log".)
- **Merge sort → O(n log n):** the recursion tree has **`log n` levels** (halving), and **each level does O(n) total work** to merge. `levels × work-per-level = log n × n`.
- **Quicksort worst case → O(n²):** if the pivot is always the smallest/largest (e.g., already-sorted input with naive pivot), partitions are size `n−1, n−2, …` → the summation `n + (n−1) + … = O(n²)`. Randomized pivots make this astronomically unlikely → expected O(n log n).
- **Insertion sort best case → O(n):** on already-sorted data each element is compared once and not moved → one pass.
- **Hash lookup worst case → O(n):** if an adversary forces every key into the same bucket, the bucket degenerates into a linked list you must scan.
- **BFS/DFS → O(V+E):** every vertex is enqueued/visited once (`V`) and every edge is examined once (`E`); you can't collapse `E` into `V` because a graph can have up to `V²` edges.

---

## 6. Dry Runs

### 6.1 Counting operations in a triangular nested loop

Code (`example_c`, n = 4):

```
i=0 : inner runs 0 times   → count += (nothing)        count = 0
i=1 : inner runs 1 time    → count = 1
i=2 : inner runs 2 times   → count = 1+2 = 3
i=3 : inner runs 3 times   → count = 3+3 = 6
```
Total iterations `= 0+1+2+3 = 6 = n(n−1)/2 = 4·3/2`.
General: `n(n−1)/2 = (n²−n)/2 → Θ(n²)`. **Lesson:** a shrinking inner loop is still quadratic — the `1/2` is just a dropped constant.

### 6.2 Recursion-tree / call-stack trace for `fib_naive(4)`

```
                         fib(4)
                /                       \
            fib(3)                      fib(2)
          /        \                  /        \
      fib(2)      fib(1)          fib(1)      fib(0)
     /     \         |               |           |
 fib(1)  fib(0)      1               1           0
   |        |
   1        0
```
- **Call-stack depth (space):** at most the longest root→leaf path = **O(n)** frames live at once (here depth 4: fib(4)→fib(3)→fib(2)→fib(1)).
- **Total calls (time):** the tree has `O(2ⁿ)` nodes — `fib(2)` is recomputed twice, `fib(1)` three times, etc. This redundancy is *exactly* what memoization (Topic 24, DP) eliminates, collapsing it to O(n).
- **Number of calls ≈ Fibonacci itself ≈ φⁿ** where `φ ≈ 1.618`, so a tighter bound is `Θ(1.618ⁿ)` ⊂ `O(2ⁿ)`.

### 6.3 Binary search halving trace (`n = 16`, target absent → worst case)

```
range size: 16 → 8 → 4 → 2 → 1 → 0     (lo > hi, return -1)
step #:      0    1    2    3    4   5
```
5 comparisons for `n = 16`; `log₂ 16 = 4`, plus one to detect the empty range → **Θ(log n)**. Doubling `n` to 32 adds **exactly one** more step — the signature of logarithmic growth.

### 6.4 Doubling test, worked

Suppose you profile an unknown function and see:

```
 n=1000   time=0.010s   ratio=   nan
 n=2000   time=0.040s   ratio=  4.00
 n=4000   time=0.160s   ratio=  4.00
 n=8000   time=0.642s   ratio=  4.01
```
Ratio ≈ **4** each time `n` doubles ⇒ time ∝ n² ⇒ the function is **O(n²)**. (If ratios were ≈2 → O(n); ≈1 → O(1)/O(log n); ≈8 → O(n³).)

---

## 7. Patterns Recognition

> "How do I know which complexity is *required*?" — read the **constraints** first; they encode the intended solution.

### 7.1 Constraints → intended complexity

| You see in the problem… | It's hinting… |
|---|---|
| `n ≤ 20` (or "subsets", "all combinations") | exponential `O(2ⁿ)` / bitmask DP is expected |
| `n ≤ 100`–`500` | `O(n³)` (or `O(n²)` with heavy per-step work) |
| `n ≤ 1000`–`5000` | `O(n²)` DP / double loop |
| `n ≤ 10⁵`–`10⁶`, "sorted", "kth", "ranges" | `O(n log n)` (sort / heap / segment tree / binary search) |
| `n ≤ 10⁶`–`10⁷`, "subarray", "window", "pair sum" | `O(n)` (two pointers / sliding window / prefix sums / hashing) |
| `n` up to `10⁹`–`10¹⁸`, "minimum/maximum feasible X" | `O(log n)` — **binary search on the answer**, or closed-form math |
| "count the ways", "number of paths", overlapping subproblems | DP — analyze states × transition cost |
| "is it possible / does there exist", small `n` | backtracking (exponential, pruned) |

### 7.2 Keywords & hidden clues

- **"sorted input"** → think O(log n) (binary search) or O(n) two-pointer, *not* O(n²).
- **"top K", "K largest/smallest", "median of stream"** → heap → O(n log k).
- **"contiguous subarray / substring"** → sliding window / prefix sums → O(n).
- **"all pairs", "every combination"** → at least O(n²) / O(2ⁿ) — but ask if a hash map drops it to O(n).
- **"distinct", "seen before", "count occurrences"** → hashing → O(1) per op.
- **"shortest / cheapest path", "levels", "minimum steps"** → BFS/Dijkstra → O(V+E) / O((V+E) log V).
- **Tiny `n` with huge values** → the *values*, not `n`, may drive complexity (e.g., DP over a value range).

### 7.3 The mental flowchart

```
Read constraints
      │
      ├─ n huge (≥1e6)? ── yes → must be O(n) or O(n log n). Think: hashing,
      │                          two pointers, prefix sums, sort+scan.
      │
      ├─ n medium (~1e3)? ─ yes → O(n^2) DP / nested loops are fine.
      │
      └─ n tiny (≤~20)? ── yes → exponential OK. Think: backtracking,
                                 bitmask, full enumeration — but PRUNE.
```

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"What's the time and space complexity of your solution?"** — the universal follow-up to *every* coding answer. Always state **both**, and always say which **case**.
- **"Can you do better?"** — they want the next tier down (e.g., O(n²) → O(n log n) → O(n)). Usually achieved by adding a data structure (hash map, heap) or a smarter traversal.
- **"What's the space if we ignore the output / input?"** — they're probing whether you count the recursion stack and auxiliary structures separately from required output.

### 8.2 Follow-up questions you should anticipate
- "Is that worst case or average?" → know both.
- "What's the recurrence?" (for recursion) → write `T(n) = …` and solve via Master Theorem.
- "Why is the log base irrelevant here?" → constant-factor change of base.
- "What dominates if `n` is small?" → the constant factor; Big-O is an *asymptotic* claim.
- "Trade time for space?" → memoization, precomputation, hashing.

### 8.3 Edge cases to mention proactively
- **Empty input** (`n = 0`), **single element** (`n = 1`).
- **All-equal / all-distinct** inputs (worst case for hashing & some sorts).
- **Already-sorted / reverse-sorted** (best vs worst for insertion sort & naive quicksort).
- **Huge values vs huge count** — which one is `n`?

### 8.4 Traps & common mistakes

| Mistake | Reality |
|---|---|
| "Two loops one after another = O(n²)" | **O(n)** — sequential adds, only nesting multiplies. |
| "O(2n) and O(n+5) are different" | Both are **O(n)** — drop constants & lower terms. |
| "Big-O = worst case" | Big-O is an *upper bound on a function*; pair it with a case. |
| Forgetting the **recursion stack** in space | Recursion costs **O(depth)** space even with no extra structures. |
| Calling triangular nested loops O(n) | Still **O(n²)** — `n(n−1)/2`. |
| Ignoring hidden costs of slicing / `in list` / string `+=` | These can secretly add a factor of `n`. |
| "log base matters" | Not for `O(log n)`; it **does** for `O(2ⁿ)` vs `O(3ⁿ)`. |
| Saying O(n log n) is "basically linear" | It is **strictly** worse than O(n); matters at scale. |
| Treating average and amortized as the same | Average = over inputs; amortized = over an operation *sequence*. |

### 8.5 The phrases that score points
- "**Worst-case** time is O(…), **space** is O(…) including the recursion stack."
- "I can trade **space for time** by memoizing, dropping it from O(2ⁿ) to O(n)."
- "Given `n ≤ 10⁵`, an O(n²) approach is ~10¹⁰ ops and will TLE, so I need O(n log n)."

---

## 9. Variations (Beyond Vanilla Big-O)

### 9.1 Amortized analysis — "average cost per op over a worst-case sequence"
Some operations are *occasionally* expensive but *usually* cheap; amortized analysis proves the *sequence* is cheap. Classic example: **dynamic-array `append`**.

When a Python list fills up, it allocates a bigger block and copies everything (O(n)). But that happens rarely (capacity ~doubles), so the cost spread over all appends is **O(1) each**.

**Three methods to prove it:**

| Method | Idea |
|---|---|
| **Aggregate** | Total cost of `n` ops ÷ `n`. For `n` appends, total copies across doublings = `1+2+4+…+n < 2n` → total O(n) → **O(1) amortized**. |
| **Accounting (banker's)** | Charge each cheap op a little extra ("credit") to pre-pay for the rare expensive op. Each append "pays 3": 1 for itself + 2 saved to fund the next copy. |
| **Potential** | Define a potential function Φ (stored energy, e.g., `2·size − capacity`); amortized cost = actual cost + ΔΦ. Show it's bounded. |

> Amortized ≠ average-case. Amortized is a **worst-case guarantee for the sequence** (no probability involved); average-case assumes an input distribution.

### 9.2 Best / Worst / Average — choose the right one
- Interviews & systems with hard guarantees → **worst case**.
- Randomized algorithms (quicksort, hashing) → **expected/average** is the honest, useful bound.
- Always state which you mean.

### 9.3 Space complexity variants
- **Auxiliary space** (extra beyond input) vs **total space** (incl. input).
- **In-place** = O(1) auxiliary (heapsort, in-place quicksort partition).
- **Recursion stack** counts: merge sort is O(n) space largely from buffers; a tree DFS is O(h) for height `h`.

### 9.4 Other refinements you'll meet later
- **Output-sensitive complexity** (cost depends on output size, e.g., `O(n + k)` where `k` = matches).
- **Input-restricted / smoothed analysis** (why "worst case" can be pessimistic for real inputs).
- **Multivariate bounds** (`O(V + E)`, `O(n·m)`) — never collapse independent dimensions.

### 9.5 Trade-off summary

| Want | Spend |
|---|---|
| Less time | More space (memo tables, hash maps, precompute) |
| Less space | More time (recompute, stream, two-pass) |
| Hard worst-case guarantee | Sometimes worse average (e.g., heapsort vs quicksort) |

---

## 10. Connections

Big-O is the **root** of the handbook — every topic is evaluated with it. Key links:

```
Big-O Analysis  (Topic 01)
   │
   ├── powers RECURSION (02) → recurrence relations → MASTER THEOREM
   │                                                  └── DIVIDE & CONQUER (27)
   │
   ├── grades all DATA STRUCTURES:
   │      Arrays(03) O(1) access  ·  Hashing(05) O(1) lookup
   │      Heaps(10) O(log n) push/pop  ·  BST(12)/Balanced(13) O(log n)
   │      Segment(15)/Fenwick(16) Trees O(log n) range ops
   │
   ├── grades all ALGORITHMS:
   │      Sorting O(n log n)  ·  Binary Search(31) O(log n)
   │      BFS/DFS(18,19) O(V+E)  ·  Dijkstra/Shortest Paths(22) O((V+E)log V)
   │      DP(24) = states × transition  ·  Greedy(25) often O(n log n)
   │
   └── the WHOLE POINT of techniques is to LOWER the Big-O:
          Brute force O(n²) ──hash map──▶ O(n)               (Two Pointers 30)
          Brute force O(n²) ──window────▶ O(n)               (Sliding Window 29)
          Exponential O(2ⁿ) ──memoize───▶ O(n) / O(n²)        (DP 24)
          Linear O(n) ──sorted + bisect─▶ O(log n)           (Binary Search 31)
```

**Mantra:** *Every optimization technique in this handbook is, at heart, a way to move one step down the growth hierarchy.*

---

## 11. Mathematical Foundation

### 11.1 Logarithms — *why* "halving/doubling" gives `log n`
`logₐ(x)` answers **"a to what power gives x?"** If a process **halves** the problem each step, after `k` steps the size is `n / 2ᵏ`. It stops when `n / 2ᵏ = 1` ⇒ `2ᵏ = n` ⇒ `k = log₂ n`. So **"repeatedly halve" ⇔ `log₂ n` steps.** Symmetrically, "repeatedly double until you reach `n`" also takes `log₂ n` steps.
- **Change of base:** `logₐ n = (log_b n)/(log_b a)` → bases differ by a constant → all `O(log n)`.
- **Useful identities:** `log(xy)=log x+log y`, `log(xᵏ)=k·log x`, `2^{log₂ n}=n`.

### 11.2 Summations — the engine of loop analysis
- **Arithmetic series** (triangular nested loops): `1+2+…+n = n(n+1)/2 = Θ(n²)`.
- **Geometric series** (doubling work): `1+2+4+…+2ᵏ = 2^{k+1}−1 = Θ(2ᵏ)`; and `1+½+¼+… < 2` (converges → contributes only a **constant**).
- **Harmonic series** (e.g., the inner loop `n/1 + n/2 + n/3 + …`): `n·(1+½+⅓+…+1/n) = n·Hₙ = Θ(n log n)`. *(This is why the Sieve of Eratosthenes is O(n log log n)-ish and why some "looks like n²" loops are actually n log n.)*

### 11.3 Recurrence relations & the **Master Theorem**
Many recursive algorithms satisfy:
> `T(n) = a · T(n/b) + f(n)`,  with `a ≥ 1`, `b > 1`, `f(n)` the non-recursive work.

Let the **critical exponent** be `c* = log_b a` (compare the recursion's branching to the work). Then:

| Case | Condition | Result | Reading |
|---|---|---|---|
| 1 | `f(n) = O(n^{c*−ε})` | `T(n) = Θ(n^{c*})` | leaves dominate (recursion-heavy) |
| 2 | `f(n) = Θ(n^{c*})` | `T(n) = Θ(n^{c*} · log n)` | balanced — every level costs the same |
| 3 | `f(n) = Ω(n^{c*+ε})` (+ regularity) | `T(n) = Θ(f(n))` | top-level work dominates |

**Worked examples:**
- **Merge sort:** `a=2, b=2, f=n` → `c*=log₂2=1`, `f=Θ(n¹)` → **Case 2** → `Θ(n log n)`. ✅
- **Binary search:** `a=1, b=2, f=1` → `c*=log₂1=0`, `f=Θ(n⁰)=Θ(1)` → **Case 2** → `Θ(log n)`. ✅
- **Naive matrix mult (divide & conquer):** `a=8, b=2, f=n²` → `c*=3`, `f=O(n^{3−ε})` → **Case 1** → `Θ(n³)`.
- **Strassen's:** `a=7, b=2, f=n²` → `c*=log₂7≈2.807` → **Case 1** → `Θ(n^{2.807})`. (Beats n³ — a famous D&C win.)
- **Karatsuba multiplication:** `a=3, b=2, f=n` → `c*=log₂3≈1.585` → `Θ(n^{1.585})`.

> When the Master Theorem doesn't apply (e.g., `T(n)=T(n−1)+1`), use the **recursion-tree** or **substitution/induction** method instead. `T(n)=T(n−1)+O(1)→O(n)`; `T(n)=T(n−1)+O(n)→O(n²)`; `T(n)=2T(n−1)+O(1)→O(2ⁿ)`.

### 11.4 Formal proof sketch — `3n² + 2n + 1 = O(n²)`
Find `c, n₀` with `3n²+2n+1 ≤ c·n²` for `n ≥ n₀`. For `n ≥ 1`: `2n ≤ 2n²` and `1 ≤ n²`, so `3n²+2n+1 ≤ 3n²+2n²+n² = 6n²`. Pick `c = 6, n₀ = 1`. ∎ (Conversely `≥ 3n²` shows it's `Ω(n²)`, hence `Θ(n²)`.)

### 11.5 Combinatorics & probability that show up as complexity
- **`n!` permutations**, **`2ⁿ` subsets**, **`C(n,k)` combinations** — these *count outputs*, so they become lower bounds on enumeration algorithms.
- **Expected linear-search cost** under a uniform key position = `(1+2+…+n)/n = (n+1)/2 = Θ(n)`.
- **Randomized quicksort** expected comparisons = `Θ(n log n)` (each pair compared with probability `2/(j−i+1)`; summing gives `2n·Hₙ`).

---

## 12. Problem-Solving Framework

A reusable 5-step routine. Run it on **every** problem before coding.

```
STEP 1 — IDENTIFY THE PATTERN
   What is the input shape? (array / string / tree / graph / number)
   What's being asked? (search / count / optimize / construct / verify)
   Match keywords to a known pattern (see §7.2).

STEP 2 — DETERMINE CONSTRAINTS  →  TARGET COMPLEXITY
   Read n's upper bound. Use the §7.1 map to fix the budget:
   "n ≤ 1e5 ⇒ I'm aiming for O(n log n) or better."

STEP 3 — CHOOSE DATA STRUCTURE / ALGORITHM
   Pick the structure whose operations meet the budget:
   need O(1) lookup → hash set/map; O(log n) ordered ops → heap/BST;
   range queries → segment/Fenwick tree; shortest path → BFS/Dijkstra.

STEP 4 — OPTIMIZE
   If your first idea exceeds the budget, apply ONE growth-lowering move:
   add a hash map (n² → n), a window (n² → n), memoization (2ⁿ → n),
   binary search on the answer (n → log n), or sort + two-pointer.

STEP 5 — VERIFY COMPLEXITY
   Re-derive time AND space (incl. recursion stack). Multiply by n's
   bound and compare to ~1e8 ops/sec. State worst case explicitly.
```

**Sanity check before you declare victory:** *Does `target_ops = complexity(n_max)` fit in the time limit?* If `n = 10⁵` and you wrote O(n²), that's `10¹⁰` — too slow. Back to Step 4.

---

## 13. Practice Problems

These build the *skill of analysis*. For each: figure out the complexity **before** running it, then verify with the §4.3 profiler.

### Easy
1. **"Compute the Big-O of this snippet"** drills — single loop, two sequential loops, nested loop. *Why here:* cements ADD-vs-MULTIPLY (Rules A/B/E). *Key insight:* sequential ≠ nested.
2. **Two Sum** (brute force O(n²) → hash map O(n)). *Why here:* the canonical "add a hash map to drop one tier." *Key insight:* trade O(n) space for O(n) time.
3. **Contains Duplicate** (sort O(n log n) vs set O(n)). *Why here:* compare two valid approaches by complexity. *Key insight:* a set beats sorting for pure existence checks.
4. **Binary Search** (implement, prove O(log n)). *Why here:* the archetype of halving. *Key insight:* doubling `n` adds one step.

### Medium
5. **Identify the recurrence & solve** for merge sort, binary search, and naive Fibonacci. *Why here:* connects recursion to Big-O via the Master Theorem (§11.3). *Key insight:* `levels × work-per-level`.
6. **Maximum Subarray** (Kadane's: brute O(n²) → DP O(n)). *Why here:* shows how an O(1) running-state collapses a quadratic scan. *Key insight:* reuse the previous answer.
7. **Kth Largest Element** (sort O(n log n) → heap O(n log k) → quickselect O(n) avg). *Why here:* three tiers of complexity for one problem. *Key insight:* you rarely need a *full* sort.
8. **Sliding Window Maximum** (brute O(n·k) → monotonic deque O(n)). *Why here:* forward reference to Monotonic Queue (Topic 33). *Key insight:* amortized O(1) per element.

### Hard
9. **Analyze amortized cost** of a dynamic array / a stack-with-getMin / `MovingAverage`. *Why here:* forces the accounting or potential method (§9.1). *Key insight:* expensive ops are rare enough to amortize to O(1).
10. **Median of Two Sorted Arrays** in O(log(m+n)). *Why here:* a problem whose *constraint* (log) dictates a non-obvious binary-search-on-partition. *Key insight:* the required complexity *is* the hint.
11. **Count of Smaller Numbers After Self** (brute O(n²) → merge-sort/BIT O(n log n)). *Why here:* shows divide-and-conquer / Fenwick tree lowering a quadratic count. *Key insight:* counting during a merge.

**Difficulty progression:** Easy = *read* complexity off straight-line/loop code → Medium = *derive* it for recursion and *lower* it by one tier → Hard = *prove* amortized bounds and let the *target complexity drive the algorithm*.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **Big-O = asymptotic upper bound**; ignores constants & lower-order terms; pair it with a *case*.
- **Hierarchy:** `1 < log n < √n < n < n log n < n² < 2ⁿ < n!`.
- **Rules:** drop constants; keep the dominant term; **sequential = ADD (max)**, **nested = MULTIPLY**; halving/doubling = `log n`.
- **Worst case** is the default; **count the recursion stack** in space.

### ⏳ 5-Minute Revision
- **Notations:** O ≤, Ω ≥, Θ =, o <, ω >. Θ = O **and** Ω.
- **Read code:** loop over `n` → O(n); two separate loops → O(n); nested → O(n·m); shrinking inner loop (`1+2+…+n`) → O(n²); index ×2 or ÷2 → O(log n); two recursive calls → O(2ⁿ).
- **Master Theorem** for `T(n)=aT(n/b)+f(n)`, `c*=log_b a`: f smaller→Θ(n^{c*}); f equal→Θ(n^{c*} log n); f bigger→Θ(f). *(Merge sort = Case 2 = n log n.)*
- **Python traps:** `in list`=O(n), `pop(0)`/`insert(0)`=O(n) (use deque), str `+=` in loop=O(n²) (use join), slicing copies.
- **Amortized ≠ average:** amortized = worst-case over a *sequence* (array append = O(1) amortized).
- **Constraint→budget:** n≤20→2ⁿ; n≤1e3→n²; n≤1e5→n log n; n≤1e6→n; n≥1e9→log n. (~1e8 ops/sec.)

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Asked "complexity?" | State **time AND space**, name the **case** (usually worst). |
| Asked "can you do better?" | Move one tier down: add hash map / heap / window / memo / binary search. |
| Recursion | Write `T(n)=…`, solve with Master Theorem or recursion tree. |
| Space | Include **recursion depth** = O(h) or O(n). |
| `n` is large (≥1e5) | O(n²) will TLE; target O(n log n) or O(n). |
| Two loops in a row | O(n), **not** O(n²). |
| Triangular nested loop | O(n²) (`n(n−1)/2`). |
| `log` base / `O(2n)` / `O(n+5)` | All simplify — base irrelevant for logs; constants dropped. |
| Hashing worst case | O(n) if all keys collide (mention it). |
| Quicksort | avg O(n log n), worst O(n²); randomize the pivot. |

**Golden rules:**
1. Constants & lower terms vanish; the **dominant term** survives.
2. **Sequential adds, nested multiplies.**
3. **Halving ⇒ log n.**
4. **Worst case** unless stated; **count the stack**.
5. Every optimization = **moving down the growth hierarchy**.

---

*End of Topic 01 — Big-O Analysis. Type `CONTINUE` for Topic 02 — Recursion (recursive thinking, the call stack, recurrence relations, tail vs tree recursion, recursion→iteration, and the bridge to Divide & Conquer and Dynamic Programming).*
