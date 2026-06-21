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
| 24–28 | DP · Greedy · Backtracking · Divide & Conquer · Bit Manipulation | ✅ done |
| 29–30 | Sliding Window · Two Pointers | ✅ done |
| **31** | **Binary Search** | ✅ **this file** |
| 32 | Monotonic Stack | ⬜ next (type `CONTINUE`) |
| 33–37 | … (Monotonic Queue → Mathematical Algorithms) | ⬜ |

---

# Topic 31 — Binary Search

> **Halve the search space every step.** Binary search finds a target — or a *boundary* — in a **sorted or monotonic** space in **O(log n)** by repeatedly discarding half. The deeper idea, and the one that unlocks the hard problems: it works on **any monotonic predicate** (`FFF…TTT`), not just literal sorted arrays — so "find the minimum X for which something is feasible" is binary search too. Three templates carry everything: **exact match**, **lower/upper bound**, and **binary search on the answer space**. The whole skill is choosing the right template and getting the **off-by-one bounds** exactly right.

---

## 1. What Is It?

### Formal definition
**Binary search** locates a target value, or the **boundary** of a monotonic condition, within a **sorted array** (or any monotonic search space) by repeatedly comparing against the middle element and **discarding the half that cannot contain the answer**, halving the range each step → **O(log n)** comparisons.

### Intuition
**Guess the middle; eliminate half.** Like the "guess my number, I'll say higher or lower" game: each guess at the midpoint, plus one bit of feedback, throws away half the remaining possibilities. After `log₂ n` guesses, only one candidate remains. The power comes from the search space being **ordered** so that a single comparison reliably tells you which half to keep.

### Real-world analogy
- **The number-guessing game** with "higher/lower" feedback.
- **Looking up a word in a dictionary** — open to the middle, decide which half, repeat.
- **Finding a bug via `git bisect`** — test a middle commit; the result halves the suspect range.
- **Tuning a dial to the lowest setting that works** — too low fails, high enough works; find the threshold.

### Why it exists
1. **O(log n) instead of O(n).** For a billion sorted elements, ~30 comparisons replace a billion — the difference between instant and infeasible.
2. **Boundaries, not just values.** Lower/upper bound finds first/last occurrences and insertion points — the basis of `bisect`, ordered multisets, and range counts.
3. **Search the *answer*, not the input.** When feasibility is monotonic, you binary-search over candidate answers (Koko's eating speed, ship capacity) — turning optimization into log-many feasibility checks.
4. **It's everywhere** — inside `bisect`, `sortedcontainers`, database indexes, and as a subroutine in countless algorithms; and it's a top interview topic precisely because the off-by-ones are subtle.

---

## 2. Core Theory

### 2.1 The requirement: monotonicity (sorted *or* a monotonic predicate)
Binary search needs the search space to be **monotonic** so one comparison tells you which half to discard. That means either a **sorted array** (values non-decreasing) **or**, more generally, a **predicate `p(x)` that is monotonic** — false then true (`FFF…TTT`) or true then false — so there's a **single boundary** to find. *This generalization is the key to the hard problems:* binary search isn't about sorted *values*, it's about a **monotonic condition**.

### 2.2 The mechanic
Maintain a search range; compute `mid`; based on the comparison or predicate, **discard half** (move `lo` or `hi`); repeat until the range collapses to the answer. The art is the **loop invariant** — the answer is *always* within the current range — which must be preserved by every update (§11.3).

### 2.3 Template 1 — exact match
Find a specific target; return its index or `-1`. Inclusive range `[lo, hi]`, loop while `lo <= hi`:
```
lo, hi = 0, n-1
while lo <= hi:
    mid = lo + (hi-lo)//2
    if arr[mid] == target: return mid
    elif arr[mid] < target: lo = mid + 1
    else:                   hi = mid - 1
return -1
```

### 2.4 Template 2 — lower / upper bound (the most useful, most error-prone)
- **Lower bound:** the **first** index `i` with `arr[i] >= target` (the insertion point / first `True` of a predicate). Half-open `[lo, hi)`, loop while `lo < hi`, and crucially **`hi = mid`** (not `mid-1`), because `mid` itself might be the answer:
```
lo, hi = 0, n
while lo < hi:
    mid = lo + (hi-lo)//2
    if arr[mid] < target: lo = mid + 1   # mid too small → discard it and the left
    else:                 hi = mid        # mid is a candidate → keep it in range
return lo
```
- **Upper bound:** first index with `arr[i] > target` — same shape with `<=`. **Count of `target` = upper_bound − lower_bound.**

### 2.5 Template 3 — binary search on the answer (parametric search)
When you **can't search the input directly** but can ask **"is answer `x` feasible?"** and feasibility is **monotonic** (if `x` works, all larger — or all smaller — `x` work), **binary-search the answer range** for the boundary. The feasibility check is frequently an **O(n) greedy** pass (Topic 25). Total **O(n · log(range))**.
- Examples: **Koko eating bananas** (min speed to finish in `H` hours), **capacity to ship packages in `D` days**, **split array largest sum**, **minimize the maximum**.

### 2.6 The pitfalls (where binary search goes wrong)
- **Bound convention:** inclusive `[lo, hi]` (use `lo <= hi`, `hi = mid-1`) **vs** half-open `[lo, hi)` (use `lo < hi`, `hi = mid`). **Pick one and be consistent** — mixing them is the #1 bug.
- **Infinite loops:** with `lo < hi` and an update `lo = mid` (instead of `mid+1`), when `hi = lo+1` you get `mid = lo` and no progress. Fix by rounding `mid` **up** (`lo + (hi-lo+1)//2`) for the `lo = mid` branch, or restructure.
- **`mid = lo + (hi-lo)//2`** avoids `lo+hi` overflow — a habit from fixed-width languages; Python has big ints so it can't overflow, but the form is clearer and prevents confusion.

**Complexity:** **O(log n)** — the range halves each iteration (§11.1).

---

## 3. Visual Understanding

### 3.1 Halving the search space (find 6 in [1,3,5,7,9,11,13])
```
lo=0 hi=6 mid=3 arr[3]=7 > 6 → discard right → hi=2
lo=0 hi=2 mid=1 arr[1]=3 < 6 → discard left  → lo=2
lo=2 hi=2 mid=2 arr[2]=5 < 6 → lo=3
lo=3 hi=2 → lo > hi → NOT FOUND
range shrinks 7 → 3 → 1 → 0 : ~log₂7 ≈ 3 steps
```

### 3.2 Exact match vs boundaries
```
arr = [1, 2, 2, 2, 3] , target = 2
EXACT       → returns SOME index of a 2 (e.g., 2)
LOWER bound → first index with arr[i] ≥ 2  = 1
UPPER bound → first index with arr[i] > 2  = 4
count of 2  = upper − lower = 4 − 1 = 3
```

### 3.3 The monotonic-predicate view (the real power)
```
index:     0  1  2  3  4  5  6  7
feasible:  F  F  F  F  T  T  T  T     ← binary-search the BOUNDARY (first T) → 4
the space need not be "sorted values" — any FFF…TTT condition works
```

### 3.4 Binary search on the answer (Koko's eating speed)
```
speed:      1  2  3  4  5  6  …
finishes?:  F  F  F  T  T  T          ← feasible(speed) is MONOTONIC in speed
binary-search the speed range for the FIRST feasible speed → the minimum speed
```

---

## 4. Python Implementation

### 4.1 Exact match

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1               # inclusive [lo, hi]
    while lo <= hi:
        mid = lo + (hi - lo) // 2          # overflow-safe habit
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1                   # target is in the right half
        else:
            hi = mid - 1                   # target is in the left half
    return -1                              # not found
```

### 4.2 Lower / upper bound (and the bisect module)

```python
def lower_bound(arr, target):
    """First index i with arr[i] >= target (insertion point)."""
    lo, hi = 0, len(arr)                   # half-open [lo, hi)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] < target:
            lo = mid + 1                   # mid too small → discard mid and left
        else:
            hi = mid                       # mid is a candidate → KEEP it (hi = mid)
    return lo

def upper_bound(arr, target):
    """First index i with arr[i] > target."""
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if arr[mid] <= target:
            lo = mid + 1
        else:
            hi = mid
    return lo

# count of `target` in a sorted array:
def count(arr, target):
    return upper_bound(arr, target) - lower_bound(arr, target)

# Prefer the stdlib when you can:
#   import bisect
#   bisect.bisect_left(a, x)  == lower_bound   (first i with a[i] >= x)
#   bisect.bisect_right(a, x) == upper_bound   (first i with a[i] >  x)
#   bisect.insort(a, x)       inserts x keeping a sorted
```
**The one rule for boundary search:** in the half-open form, the "keep" branch uses **`hi = mid`** (the midpoint might be the answer) and the "discard" branch uses **`lo = mid + 1`**. Getting this pair right is the whole game.

### 4.3 The reusable predicate-boundary form

```python
def first_true(lo, hi, predicate):
    """Smallest x in [lo, hi] with predicate(x) True, assuming FFF...TTT. O(log(range)·C)."""
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if predicate(mid):
            hi = mid                       # works → try smaller
        else:
            lo = mid + 1                   # fails → need larger
    return lo
```
Most "binary search on the answer" problems are just this function with a problem-specific `predicate`.

### 4.4 Modified searches — rotated array & peak

```python
# SEARCH IN ROTATED SORTED ARRAY — one half is always sorted
def search_rotated(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:          # LEFT half is sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1               # target lies in the sorted left
            else:
                lo = mid + 1
        else:                              # RIGHT half is sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1               # target lies in the sorted right
            else:
                hi = mid - 1
    return -1                              # (with duplicates, worst case O(n))

# FIND PEAK ELEMENT — climb toward the larger neighbor; a peak must exist
def find_peak(nums):
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] < nums[mid + 1]:
            lo = mid + 1                   # ascending → a peak is to the right
        else:
            hi = mid                       # descending/peak → keep mid and left
    return lo                              # lo == hi → a peak index
```

### 4.5 Binary search on the answer — Koko & ship-within-days

```python
import math

# KOKO EATING BANANAS — minimum speed to finish all piles within h hours
def min_eating_speed(piles, h):
    def feasible(speed):
        return sum(math.ceil(p / speed) for p in piles) <= h   # monotonic in speed
    lo, hi = 1, max(piles)                 # speed range
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid):
            hi = mid                       # fast enough → try slower
        else:
            lo = mid + 1                   # too slow → speed up
    return lo

# CAPACITY TO SHIP PACKAGES WITHIN D DAYS — minimum daily capacity
def ship_within_days(weights, days):
    def feasible(cap):
        d, cur = 1, 0
        for w in weights:
            if cur + w > cap:
                d += 1; cur = 0            # start a new day
            cur += w
        return d <= days
    lo, hi = max(weights), sum(weights)    # cap ≥ heaviest item; ≤ everything in one day
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

### 4.6 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| **pick one bound convention** ⚠️ | inclusive `[lo,hi]` (`lo<=hi`, `hi=mid-1`) **or** half-open `[lo,hi)` (`lo<hi`, `hi=mid`) — don't mix |
| boundary keep-branch = **`hi = mid`** ⚠️ | the midpoint may be the answer; `mid-1` would skip it |
| **`bisect_left` / `bisect_right`** | use the stdlib for lower/upper bound instead of hand-rolling |
| `mid = lo + (hi-lo)//2` | overflow-safe habit (harmless in Python, clearer everywhere) |
| **infinite loop with `lo = mid`** ⚠️ | round `mid` up (`lo+(hi-lo+1)//2`) when the update keeps `mid` |
| binary search the **answer**, not the array | when feasibility is monotonic (Koko, ship capacity) |
| rotated array: **one half is sorted** | decide which, then test the target against it |
| count of x | `bisect_right(a,x) - bisect_left(a,x)` |
| `sortedcontainers.SortedList` | O(log n) insert/lookup with binary search under the hood |

---

## 5. Complexity Analysis

| Variant | Time | Space | Why |
|---|---|---|---|
| Exact match | **O(log n)** | O(1) | the range halves each step |
| Lower / upper bound | **O(log n)** | O(1) | same halving, finds a boundary |
| Binary search on the answer | **O(log(range) · C)** | O(1) | `log(range)` checks, each `C` (often O(n)) |
| Rotated array | **O(log n)** | O(1) | O(n) worst case **with duplicates** |
| Peak element | **O(log n)** | O(1) | climb toward the larger side |
| Median of two sorted arrays | **O(log(min(m,n)))** | O(1) | binary-search the partition |
| Linear scan (for contrast) | O(n) | O(1) | checks every element |

**Why O(log n):** each iteration **halves** the candidate range. Starting from `n` candidates, after `k` steps at most `n / 2ᵏ` remain; the search ends when this reaches 1, i.e. when `k = ⌈log₂ n⌉`. So the number of comparisons is **`Θ(log n)`** (§11.1). For **binary search on the answer**, the range is the span of possible answers (often a numeric interval), so you do `log(range)` iterations, each running a feasibility check of cost `C` — typically an O(n) greedy pass — giving **O(n log(range))**.

**Binary search vs linear search:** linear is O(n); binary is O(log n) but **requires sorted/monotonic** data. For `n = 10⁹`: ~30 steps vs a billion. The trade-off: if the data isn't sorted and you only search once, sorting first (O(n log n)) isn't worth it — but for repeated queries, sort once and binary-search many times.

---

## 6. Dry Runs

### 6.1 Exact match — find 9 in `[1,3,5,7,9,11]`

```
lo=0 hi=5 mid=2 arr[2]=5 < 9 → lo=3
lo=3 hi=5 mid=4 arr[4]=9 = 9 → FOUND at index 4
```

### 6.2 Lower bound of 2 in `[1,2,2,2,3]`

```
lo=0 hi=5
mid=2 arr[2]=2 ≥ 2 → hi=2
mid=1 arr[1]=2 ≥ 2 → hi=1
mid=0 arr[0]=1 < 2 → lo=1
lo==hi==1 → return 1   (first index with value ≥ 2)
upper bound would return 4 → count of 2 = 3
```

### 6.3 Binary search on the answer — Koko, `piles=[3,6,7,11], h=8`

```
lo=1 hi=11
mid=6 hours = ceil(3/6)+ceil(6/6)+ceil(7/6)+ceil(11/6) = 1+1+2+2 = 6 ≤ 8 → feasible → hi=6
mid=3 hours = 1+2+3+4 = 10 > 8 → not feasible → lo=4
mid=5 hours = 1+2+2+3 = 8 ≤ 8 → feasible → hi=5
mid=4 hours = 1+2+2+3 = 8 ≤ 8 → feasible → hi=4
lo==hi==4 → minimum speed = 4
```

---

## 7. Patterns Recognition

### 7.1 The binary-search signals

| Pattern | Trigger / clue | Template |
|---|---|---|
| **Find a value in sorted data** | "search a sorted array", "is X present" | exact match |
| **First/last occurrence / insertion point** | "first index ≥/>", "leftmost/rightmost", "where to insert" | lower / upper bound |
| **Min/max X such that feasible** | "minimum capacity/speed/size to …", "largest X with …" | **binary search on the answer** |
| **Rotated sorted array** | "search in a rotated array", "find the minimum in a rotated array" | modified (one half sorted) |
| **Peak / unimodal** | "find a peak", "mountain array" | climb-toward-larger |
| **2D sorted matrix** | "search a row+column sorted matrix" | treat as 1-D / staircase |
| **Monotonic condition anywhere** | a `FFF…TTT` predicate over an index/answer | predicate boundary |

### 7.2 Keywords & hidden clues
- "**sorted**" + "**search / find / present**" → exact-match binary search.
- "**first / last / leftmost / rightmost / insertion position / number of elements ≤ x**" → **lower/upper bound**.
- "**minimum/maximum … such that [condition]**", "**smallest capacity/speed/size**", "**largest value that still works**", "**minimize the maximum / maximize the minimum**" → **binary search on the answer** (monotonic feasibility).
- "**rotated sorted array**", "**find minimum in rotated**" → modified binary search.
- "**peak / mountain / unimodal**" → climb toward the larger neighbor.
- "**O(log n) / can't be linear / n is up to 10⁹**" → strong binary-search hint.
- *The deep cue:* whenever you can phrase the question as **"find the boundary where a monotonic condition flips,"** it's binary search — even with no array in sight.

### 7.3 The golden binary-search rules
> **Binary search needs monotonicity** — a sorted array *or* a `FFF…TTT` predicate. Use **exact match** for a value, **lower/upper bound** for first/last/insertion (keep-branch is **`hi = mid`**), and **binary search on the answer** when feasibility is monotonic (the check is often greedy). It's **O(log n)** because the range halves. Pick **one bound convention** and hold it — the off-by-ones are where binary search dies.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Binary Search / Search Insert Position** — exact match and lower bound.
- **Find First and Last Position of Element in Sorted Array** — lower + upper bound.
- **Search in Rotated Sorted Array (I, II) / Find Minimum in Rotated Sorted Array** — modified search.
- **Find Peak Element / Sqrt(x) / Valid Perfect Square** — climb / numeric binary search.
- **Koko Eating Bananas / Capacity to Ship Packages Within D Days / Split Array Largest Sum** — binary search on the answer.
- **Median of Two Sorted Arrays / Kth Smallest in a Sorted Matrix** — partition / value-space search.

### 8.2 Follow-up questions to anticipate
- "**Lower or upper bound** — which, and how do they differ?" → first `≥` vs first `>`; count = upper − lower.
- "Can you binary-search the **answer**?" → yes if **feasibility is monotonic**; the check is often an O(n) greedy pass.
- "Why does it need to be **monotonic / sorted**?" → so one comparison reliably eliminates a half.
- "Handle **duplicates** in a rotated array." → may degrade to O(n) when `nums[lo]==nums[mid]==nums[hi]`.
- "Avoid the **infinite loop / off-by-one**." → fix the bound convention; round `mid` up for `lo = mid`.
- "Make it **O(log(min(m,n)))** for two sorted arrays." → binary-search the partition of the smaller array.

### 8.3 Edge cases to handle proactively
- **Empty** array; **single** element; **target not present**.
- **Target smaller than all / larger than all** (insertion at 0 or n).
- **Duplicates** (lower vs upper bound; rotated worst case).
- **All identical** elements.
- **Even/odd length** and the exact `lo`/`hi` at termination.
- **Answer-space bounds** correct (e.g., Koko `lo=1, hi=max(piles)`; ship `lo=max, hi=sum`).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| **Mixing** inclusive and half-open conventions | choose one (`lo<=hi`,`hi=mid-1`) **or** (`lo<hi`,`hi=mid`) and keep it |
| Boundary keep-branch using `hi = mid - 1` | use **`hi = mid`** (mid may be the answer) |
| **Infinite loop** with `lo = mid` | round `mid` up: `lo + (hi-lo+1)//2` |
| Forgetting **monotonicity** | binary search only works on sorted / `FFF…TTT` |
| Wrong **answer-space bounds** | set `lo`/`hi` to true min/max feasible answers |
| Off-by-one at termination | reason about what `lo`/`hi` equal when the loop ends |
| Rotated array logic errors | first decide **which half is sorted**, then test the target |
| Reaching for linear scan on huge sorted data | binary search → O(log n) |

### 8.5 Phrases that score points
- "I can phrase this as **finding the boundary of a monotonic predicate**, so it's binary search even though there's no obvious sorted array."
- "For first/last occurrence I'll use **lower and upper bound**; the count is their difference."
- "Feasibility is **monotonic** in the answer, so I'll **binary-search the answer space** with an O(n) greedy check — O(n log(range))."
- "I'll fix the **half-open convention** (`lo < hi`, `hi = mid`) to avoid the classic off-by-one and infinite loop."

---

## 9. Variations

### 9.1 Exact match
Find a value in a sorted array; return its index or `-1`. The textbook form, inclusive bounds.

### 9.2 Lower / upper bound (leftmost / rightmost)
First index `≥` / `>` a target — insertion points, first/last occurrence, range counts. This is what `bisect_left` / `bisect_right` implement and the most broadly useful template.

### 9.3 Binary search on the answer (parametric search)
Search the **answer range** using a **monotonic feasibility** check (Koko, ship capacity, split array largest sum, "minimize the maximum"). The check is often a greedy O(n) pass (Topic 25). The single most important "advanced" binary-search pattern.

### 9.4 Rotated / modified arrays
**Search in rotated sorted array** and **find minimum in rotated** — exploit that one half is always sorted. Duplicates can force O(n) worst case.

### 9.5 Peak / unimodal (and ternary search)
**Find peak** climbs toward the larger neighbor in O(log n). For continuous **unimodal** functions, **ternary search** narrows by thirds to find an extremum.

### 9.6 2-D and value-space search
**Search a sorted 2-D matrix** (treat as 1-D, or staircase from a corner), and **kth smallest in a sorted matrix / median of two sorted arrays** (binary-search the *value* or the *partition*).

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Value in sorted data | exact match |
| First/last/insertion point, range count | lower/upper bound (`bisect`) |
| Min/max feasible answer | binary search on the answer |
| Rotated sorted array | modified (sorted-half) search |
| Peak of unimodal data | climb / ternary search |
| Repeated queries on changing data | `SortedList` (sortedcontainers) |
| Unsorted, one-off membership | hash set (Topic 05), not binary search |

---

## 10. Connections

```
BINARY SEARCH (Topic 31)  ── halve a sorted/monotonic space; O(log n) ──┐
   │                                                                     │
   ├── on sorted Arrays (03); structurally the same idea as a BST (12)   │
   │                                                                     │
   ├── a DECREASE-AND-CONQUER algorithm (Divide & Conquer 27)            │
   │                                                                     │
   ├── lower/upper bound = Python's bisect; powers SortedList            │
   │                                                                     │
   ├── BINARY SEARCH ON THE ANSWER: feasibility check is often GREEDY (25)│
   │                                                                     │
   └── works on ANY monotonic predicate (FFF…TTT) — not just sorted values
```

**Mantra:** *Sorted or monotonic → binary search, O(log n). Exact match for a value; lower/upper bound for first/last (keep-branch `hi = mid`); binary-search the ANSWER when feasibility is monotonic. The off-by-ones live in the bound convention — pick one and hold it.*

---

## 11. Mathematical Foundation

### 11.1 Why binary search is O(log n)
Each iteration discards half the candidates, so if `n` candidates remain at the start, after `k` iterations at most `⌈n / 2ᵏ⌉` remain. The loop terminates when the range holds a single candidate (or is empty), i.e. when `n / 2ᵏ ≤ 1`, giving `k ≥ log₂ n`. Hence the number of iterations — and comparisons — is **`⌈log₂ n⌉ = Θ(log n)`**. Equivalently, the recurrence `T(n) = T(n/2) + O(1)` solves (Master Theorem, Topic 27, case 2 with `c=0`) to `Θ(log n)`. This logarithmic growth is why doubling the input adds only **one** more comparison.

### 11.2 The monotonic-predicate formalization
Let `p : {0, …, n} → {False, True}` be **monotonic**: `p(i) = True ⇒ p(j) = True` for all `j > i` (an `FFF…TTT` pattern). Then there is a **unique boundary** `b` — the smallest index with `p(b) = True` (or `n` if none). Binary search finds `b` in `O(log n)` predicate evaluations: it maintains a range `[lo, hi]` guaranteed to contain `b`, tests `p(mid)`, and discards the half that cannot contain the boundary (`p(mid)=True ⇒ b ≤ mid`, keep left including mid; `p(mid)=False ⇒ b > mid`, discard mid and left). Sorted-array search is the special case where `p(i) := (arr[i] ≥ target)`. **This abstraction is the whole reason "binary search on the answer" works** — the answer space, not the input, carries the monotone predicate.

### 11.3 Loop-invariant correctness
The correctness of every template rests on an **invariant: the answer always lies within the current `[lo, hi]`** (using whichever bound convention). Initially the range is the entire space, so the invariant holds. Each step computes `mid`, determines (by the comparison/predicate) which half **cannot** contain the answer, and moves `lo` or `hi` to exclude exactly that half — preserving the invariant while strictly shrinking the range. Because the range shrinks by at least one element each iteration and the invariant is maintained, the loop **terminates** with `lo`/`hi` pinned to the answer (or to the insertion point / `-1`). The subtle off-by-ones are precisely the conditions that keep this invariant true at the boundaries — e.g., `hi = mid` (not `mid-1`) in lower-bound search keeps a possibly-correct `mid` inside the range.

### 11.4 Why `mid = lo + (hi − lo) // 2`
Computing the midpoint as `(lo + hi) // 2` can **overflow** in fixed-width-integer languages when `lo + hi` exceeds the maximum representable value; `lo + (hi − lo) // 2` is algebraically equal but never forms the large intermediate sum. **Python integers are arbitrary precision**, so overflow is impossible and either form is correct — but the `lo + (hi − lo) // 2` idiom is a good cross-language habit and reads clearly as "lo plus half the gap." (It also makes the rounding-up variant `lo + (hi − lo + 1) // 2`, used to avoid infinite loops in `lo = mid` templates, an obvious tweak.)

### 11.5 Binary search on the answer — correctness
Given an answer range `[L, R]` and a **monotone** feasibility predicate `feasible(x)` (say `feasible(x)=True ⇒ feasible(x')=True` for all `x' ≥ x`), the optimum is the **boundary** `x*` = smallest feasible `x`. By §11.2 this boundary is found by binary search over `[L, R]` in `O(log(R−L))` evaluations of `feasible`. The technique is valid **iff** feasibility is genuinely monotone — which must be argued per problem (e.g., for Koko, a higher eating speed never *increases* the hours needed, so "finishes within `h`" is monotone in speed). Each evaluation costs whatever the check costs (commonly an O(n) greedy simulation), so the overall complexity is **O(n · log(range))** — converting a search over a huge or continuous answer space into log-many feasibility tests.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS THERE MONOTONICITY?
   Sorted array? OR a FFF…TTT predicate over an index or an ANSWER value?
   "Search / first / last / min-or-max X such that feasible / O(log n)" → binary search.

STEP 2 — CHOOSE THE TEMPLATE
   find a value                         → EXACT MATCH
   first/last/insertion/range count     → LOWER / UPPER BOUND (use bisect)
   min/max feasible answer              → BINARY SEARCH ON THE ANSWER (monotone check)
   rotated / peak / 2-D sorted          → the corresponding modified search

STEP 3 — FIX THE BOUND CONVENTION
   inclusive [lo,hi]  → lo<=hi, hi=mid-1 (exact match)
   half-open [lo,hi)  → lo<hi,  hi=mid   (lower/upper bound, predicate boundary)
   keep-branch is hi = mid ; discard-branch is lo = mid + 1.

STEP 4 — DEFINE THE COMPARISON / PREDICATE
   arr[mid] vs target, OR feasible(mid). For answer-search, set lo/hi to the true
   min/max possible answers and write an O(n) (often greedy) feasibility check.

STEP 5 — VERIFY & EDGE-CASE
   empty/single, not-found, target beyond ends, duplicates (lower vs upper), rotated
   worst case, infinite-loop guard (round mid up for lo=mid). Confirm O(log n) (or
   O(n log(range)) for answer-search) and reason about lo/hi at termination.
```

---

## 13. Practice Problems

### Easy
1. **Binary Search.** *Why here:* the exact-match template. *Key insight:* halve `[lo,hi]` by `arr[mid]` vs target; return `-1` if `lo > hi`.
2. **Search Insert Position.** *Why here:* lower bound. *Key insight:* return the first index with `arr[i] ≥ target` (where it would be inserted).
3. **Sqrt(x).** *Why here:* numeric binary search. *Key insight:* find the largest `m` with `m*m ≤ x` over `[0, x]`.
4. **First Bad Version.** *Why here:* the predicate-boundary form. *Key insight:* `isBad` is `FFF…TTT`; find the first `True`.

### Medium
5. **Find First and Last Position of Element in Sorted Array.** *Why here:* lower + upper bound. *Key insight:* leftmost = lower bound; rightmost = upper bound − 1.
6. **Search in Rotated Sorted Array.** *Why here:* modified search. *Key insight:* one half is always sorted; decide which, then test whether the target lies in it.
7. **Find Minimum in Rotated Sorted Array.** *Why here:* boundary in a rotated array. *Key insight:* compare `nums[mid]` to `nums[hi]` to locate the unsorted side (the minimum).
8. **Find Peak Element.** *Why here:* unimodal climb. *Key insight:* move toward the larger neighbor; `lo == hi` is a peak.
9. **Koko Eating Bananas / Capacity to Ship Packages Within D Days.** *Why here:* binary search on the answer. *Key insight:* feasibility is monotone in speed/capacity; find the smallest feasible value with an O(n) check.

### Hard
10. **Split Array Largest Sum / Minimize Max Distance to Gas Station.** *Why here:* answer-search with a greedy/feasibility check. *Key insight:* binary-search the largest-allowed sum (or distance); `feasible` counts the pieces needed.
11. **Median of Two Sorted Arrays.** *Why here:* partition binary search. *Key insight:* binary-search the partition of the **smaller** array so left halves ≤ right halves → O(log(min(m,n))).
12. **Kth Smallest Element in a Sorted Matrix.** *Why here:* binary search on the **value** space. *Key insight:* count elements ≤ mid (staircase from a corner); shrink the value range until the count hits k.
13. **Find K Closest Elements / Search a 2D Matrix II.** *Why here:* bound + window, and staircase search. *Key insight:* lower-bound the window start (closest), or walk the 2-D matrix from a corner discarding a row/column each step.

**Difficulty progression:** Easy = exact match, insertion point, and simple predicate boundaries → Medium = lower/upper bound for ranges, rotated/peak searches, and the answer-space pattern → Hard = answer-search with greedy feasibility, partition search (median of two arrays), and value-space counting (kth in a matrix).

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Binary search halves a **sorted or monotonic** space → **O(log n)**.
- It works on **any monotonic predicate** (`FFF…TTT`), not just sorted values.
- **Exact match** (value), **lower/upper bound** (first/last/insertion — keep-branch `hi = mid`), **binary search on the answer** (monotone feasibility).
- Use **`bisect_left`/`bisect_right`** for bounds; count = upper − lower.
- Pick **one bound convention** (inclusive vs half-open) — off-by-ones live here.

### ⏳ 5-Minute Revision
- **Exact:** `[lo,hi]`, `lo<=hi`, `lo=mid+1`/`hi=mid-1`, return `-1` if not found.
- **Lower bound:** `[lo,hi)`, `lo<hi`, `arr[mid]<target → lo=mid+1` else `hi=mid`; returns first `≥ target`. **Upper bound:** `<=` instead.
- **Predicate boundary:** smallest `x` with `predicate(x)` True over `[lo,hi]` — the reusable form behind answer-search.
- **Binary search on the answer:** set `lo`/`hi` to true min/max answers; `feasible` is a monotone (often greedy O(n)) check → **O(n log(range))** (Koko, ship capacity, split-array-largest-sum).
- **Rotated:** one half is always sorted → decide which, test the target; duplicates → O(n) worst.
- **Peak:** climb toward the larger neighbor. **Median of two arrays:** partition search, O(log(min(m,n))).
- **Why O(log n):** range halves; `T(n)=T(n/2)+O(1)`. **mid:** `lo+(hi-lo)//2` (overflow-safe).
- **Traps:** mixed conventions; `hi=mid-1` in lower bound; infinite loop with `lo=mid` (round mid up); non-monotone; wrong answer-space bounds.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Value in sorted array | **exact match** (`lo<=hi`). |
| First/last/insertion/count | **lower/upper bound** (`bisect`); count = upper − lower. |
| "Min/max X such that feasible" | **binary search on the answer** (monotone check). |
| Rotated sorted array | one half is **sorted** → decide which, test target. |
| Find minimum in rotated | compare `nums[mid]` to `nums[hi]`. |
| Peak / mountain | move toward the **larger neighbor**. |
| Median of two sorted arrays | **partition search**, O(log(min(m,n))). |
| Kth smallest in matrix | binary-search the **value** + count ≤ mid. |
| Avoid off-by-one / infinite loop | fix bound convention; **`hi = mid`**; round mid up for `lo = mid`. |
| Monotone predicate (no array) | **predicate-boundary** binary search. |

**Golden rules:**
1. Binary search needs **monotonicity** — a sorted array *or* a `FFF…TTT` predicate — and runs in **O(log n)**.
2. **Exact match** for a value; **lower/upper bound** for first/last/insertion (keep-branch **`hi = mid`**).
3. **Binary-search the answer** when feasibility is monotone (the check is often greedy) → O(n log(range)).
4. The framing that unlocks hard problems: **find the boundary where a monotonic condition flips**.
5. **Pick one bound convention and hold it** — the off-by-ones (and infinite loops) are where binary search breaks.

---

*End of Topic 31 — Binary Search. Type `CONTINUE` for Topic 32 — Monotonic Stack: maintaining a stack in sorted order to solve next/previous-greater-or-smaller problems and histogram/area questions in O(n).*
