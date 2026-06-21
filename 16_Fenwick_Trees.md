# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–15 | Tries · Segment Trees | ✅ done |
| **16** | **Fenwick Trees (BIT)** | ✅ **this file** |
| 17 | Graphs | ⬜ next (type `CONTINUE`) |
| 18–37 | … (BFS → Mathematical Algorithms) | ⬜ |

---

# Topic 16 — Fenwick Trees (Binary Indexed Trees / BIT)

> The **minimalist** range-sum structure. Where a segment tree (Topic 15) is general but heavy, a **Fenwick tree** does **prefix-sum query + point update in O(log n)** using just `n` integers and about **five lines of code** — by encoding an *implicit* tree in the **binary representation of indices**. The entire magic is one operation: `i & -i`, the **lowest set bit**. Perfect for "range sum with updates," counting inversions, and order statistics; not for min/max (those aren't invertible).

---

## 1. What Is It?

### Formal definition
A **Fenwick tree** (a.k.a. **Binary Indexed Tree, BIT**) is a 1-indexed array `tree[1..n]` that maintains **prefix aggregates** of an underlying array `A`, supporting:
- **point update** — add a delta to `A[i]`,
- **prefix query** — sum of `A[1..i]`,

each in **O(log n)** time and **O(n)** space. There is no explicit tree of nodes/pointers — the parent/child structure is **implicit**, determined by each index's **lowest set bit** `lowbit(i) = i & (-i)`.

### Intuition
Instead of storing every prefix sum (O(1) query but O(n) update) or building a full segment tree (heavier), a BIT stores **partial sums at cleverly chosen checkpoints**. Each index `i` is "responsible" for a block of `lowbit(i)` elements ending at `i`. A prefix sum is then assembled by **hopping backward**, each hop stripping the lowest set bit; an update **propagates forward**, each step adding the lowest set bit. Both touch only as many cells as there are set bits → **O(log n)**.

### Real-world analogy
- **Nested running totals / a multi-wheel odometer:** the right wheel tracks small increments, the next a coarser group, and so on — to read a total you read a few wheels, not every tick.
- **Strategic checkpoints on a route:** distances are recorded at milestones chosen so any prefix distance is the sum of a few milestones.

### Why it exists
1. **A leaner, faster alternative to a segment tree** for the common case of **prefix/range sums with point updates** — `n` space (vs 2n–4n), tiny code, a smaller constant factor.
2. **Dynamic prefix sums** — prefix sums (Topic 03) are O(1) to query but O(n) to update; a BIT makes both **O(log n)**.
3. **Counting problems** — inversions, "count of smaller elements after self," frequency/order statistics — all reduce to BIT prefix-count queries over compressed values.
4. **Elegance** — it's a famous demonstration that a clever index encoding can replace an explicit tree.

---

## 2. Core Theory

### 2.1 The lowbit trick — `lowbit(i) = i & (-i)`
`lowbit(i)` isolates the **value of the lowest set bit** of `i`. In two's complement, `-i = (~i) + 1`, which flips every bit above the lowest set bit and leaves that bit set, so `i & -i` keeps **only** that lowest bit:
```
i = 12 = 1100₂ ; −12 = …0100₂ (two's complement) ; 12 & −12 = 0100₂ = 4
lowbit(6)=2  lowbit(8)=8  lowbit(7)=1  lowbit(12)=4
```
This single operation drives both the query and the update.

### 2.2 What each cell stores
`tree[i]` holds the **sum of the `lowbit(i)` elements of `A` ending at index `i`** — i.e., the range:
```
tree[i]  =  A[i − lowbit(i) + 1]  +  …  +  A[i]      (range  [i − lowbit(i) + 1, i])
```
So `tree[4]` (lowbit 4) covers `[1,4]`, `tree[6]` (lowbit 2) covers `[5,6]`, `tree[7]` (lowbit 1) covers `[7,7]`, and `tree[8]` (lowbit 8) covers `[1,8]`.

### 2.3 Prefix query — hop **down** by lowbit (O(log n))
To compute `sum(A[1..i])`, start at `i`, add `tree[i]`, then move to `i − lowbit(i)`, and repeat until `i` reaches 0:
```python
s = 0
while i > 0:
    s += tree[i]
    i -= i & (-i)      # strip the lowest set bit → jump to the previous block
```
Each step removes the lowest set bit, so the number of steps equals the number of **set bits** in `i` → **O(log n)**.

### 2.4 Point update — hop **up** by lowbit (O(log n))
To add `delta` to `A[i]`, start at `i`, add `delta` to `tree[i]`, then move to `i + lowbit(i)`, repeat while `i ≤ n`:
```python
while i <= n:
    tree[i] += delta
    i += i & (-i)      # move to the next index whose block contains i
```
Each step jumps to a strictly larger index whose covered range includes `i` → at most **O(log n)** steps.

### 2.5 Range sum needs an **invertible** operation
A range sum is `range_sum(l, r) = prefix(r) − prefix(l−1)` — it **subtracts** one prefix from another. This requires the aggregate to have an **inverse**. **Sum** (and **XOR**) are invertible → BIT handles them naturally. **Min/max/gcd are *not* invertible** (you can't "subtract" a min), so a BIT cannot do range min/max — that's a job for a **segment tree** (Topic 15).

### 2.6 1-indexing is mandatory; building is O(n)
The structure **must be 1-indexed**: `lowbit(0) = 0`, so visiting index 0 would loop forever. Index 0 is an unused sentinel. **Building** can be done naively with `n` updates (**O(n log n)**) or, better, in **O(n)** by letting each cell push its contribution to its parent `i + lowbit(i)` in one pass.

---

## 3. Visual Understanding

### 3.1 The implicit structure (which range each `tree[i]` covers), n = 8
```
i   binary   lowbit   covers [i−lowbit+1, i]
1    0001      1       [1,1]
2    0010      2       [1,2]
3    0011      1       [3,3]
4    0100      4       [1,4]
5    0101      1       [5,5]
6    0110      2       [5,6]
7    0111      1       [7,7]
8    1000      8       [1,8]

as "bars" ending at each index:
[1,1]
[ 1 , 2 ]
            [3,3]
[   1   ,   4   ]
                     [5,5]
                     [ 5 , 6 ]
                                 [7,7]
[          1          ,          8          ]
```

### 3.2 Prefix query `sum(A[1..7])` — strip the lowest set bit each hop
```
i=7 (0111): add tree[7] = [7,7] ; i -= 1 → 6
i=6 (0110): add tree[6] = [5,6] ; i -= 2 → 4
i=4 (0100): add tree[4] = [1,4] ; i -= 4 → 0  (stop)
sum = [1,4] + [5,6] + [7,7] = A[1..7] ✓   (3 hops = O(log n); 7 has 3 set bits)
```

### 3.3 Point update `add x to A[5]` — add the lowest set bit each hop
```
i=5 (0101): tree[5] += x ; i += 1 → 6
i=6 (0110): tree[6] += x ; i += 2 → 8
i=8 (1000): tree[8] += x ; i += 8 → 16 > 8  (stop)
updated tree[5], tree[6], tree[8] — exactly the cells whose blocks contain index 5
```

### 3.4 Range sum via two prefixes
```
range_sum(3, 7) = prefix(7) − prefix(2)
prefix(7) = tree[7]+tree[6]+tree[4]      (covers [1,7])
prefix(2) = tree[2]                       (covers [1,2])
difference = sum of A[3..7]   ← works because SUM is invertible
```

---

## 4. Python Implementation

### 4.1 Beginner / Interview — the classic BIT (the whole thing in ~10 lines)

```python
class BIT:
    """1-indexed Fenwick tree: point update + prefix/range SUM, all O(log n)."""
    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n + 1)            # index 0 is an unused sentinel

    def update(self, i, delta):              # add delta to A[i]   (1-indexed)
        while i <= self.n:
            self.tree[i] += delta
            i += i & (-i)                    # hop UP by the lowest set bit

    def prefix_sum(self, i):                 # sum of A[1..i]
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & (-i)                    # hop DOWN by the lowest set bit
        return s

    def range_sum(self, l, r):               # sum of A[l..r]   (needs invertibility)
        return self.prefix_sum(r) - self.prefix_sum(l - 1)
```
**Why it's so short:** there are no nodes, pointers, or recursion — the tree is *implicit* in the indices. `i & -i` is the only nontrivial step; `update` walks up the responsibility chain, `prefix_sum` walks down it.

### 4.2 Interview — O(n) build & a 0-indexed-friendly wrapper

```python
def build_bit(arr):
    """O(n) build: each cell pushes its contribution to its parent i + lowbit(i)."""
    n = len(arr)
    tree = [0] * (n + 1)
    for i in range(1, n + 1):
        tree[i] += arr[i - 1]                # arr is 0-indexed input
        parent = i + (i & (-i))
        if parent <= n:
            tree[parent] += tree[i]          # contribute upward — single pass, O(n)
    return tree

class FenwickSum:
    """Convenience: point-set, point-add, and range-sum over a 0-indexed array."""
    def __init__(self, nums):
        self.n = len(nums)
        self.A = list(nums)                  # keep raw values to support 'set'
        self.tree = build_bit(nums)

    def add(self, i, delta):                 # 0-indexed point add
        self.A[i] += delta
        i += 1
        while i <= self.n:
            self.tree[i] += delta
            i += i & (-i)

    def set(self, i, val):                   # 0-indexed point assignment
        self.add(i, val - self.A[i])

    def _prefix(self, i):                    # sum of A[0..i-1]  (i in 1..n)
        s = 0
        while i > 0:
            s += self.tree[i]; i -= i & (-i)
        return s

    def range_sum(self, l, r):               # inclusive 0-indexed [l, r]
        return self._prefix(r + 1) - self._prefix(l)
```

### 4.3 Optimized — the four power-ups

```python
# (A) RANGE UPDATE + POINT QUERY — a BIT over a DIFFERENCE array
class RangeAddPointQuery:
    def __init__(self, n):
        self.bit = BIT(n)
    def range_add(self, l, r, delta):        # add delta to A[l..r]  (1-indexed)
        self.bit.update(l, delta)
        self.bit.update(r + 1, -delta)       # cancel beyond r (difference trick)
    def point_query(self, i):                # value of A[i]
        return self.bit.prefix_sum(i)        # prefix of the diff array = A[i]

# (B) COUNT OF SMALLER NUMBERS AFTER SELF — BIT over compressed values
def count_smaller(nums):
    ranks = {v: i + 1 for i, v in enumerate(sorted(set(nums)))}   # compress → 1..m
    bit = BIT(len(ranks))
    res = [0] * len(nums)
    for i in range(len(nums) - 1, -1, -1):   # process RIGHT → LEFT
        r = ranks[nums[i]]
        res[i] = bit.prefix_sum(r - 1)       # how many already-seen values are smaller
        bit.update(r, 1)                     # record this value
    return res

# (C) FIND kth ELEMENT (order statistic) via binary lifting on the BIT — O(log n)
def find_kth(bit, n, k):
    pos, remaining = 0, k
    for j in range(n.bit_length(), -1, -1):
        nxt = pos + (1 << j)
        if nxt <= n and bit.tree[nxt] < remaining:
            pos = nxt
            remaining -= bit.tree[nxt]
    return pos + 1                           # smallest index with prefix_sum ≥ k

# (D) 2D BIT — submatrix sums with point updates, O(log m · log n) per op (sketch)
class BIT2D:
    def __init__(self, rows, cols):
        self.R, self.C = rows, cols
        self.t = [[0] * (cols + 1) for _ in range(rows + 1)]
    def update(self, r, c, delta):
        i = r
        while i <= self.R:
            j = c
            while j <= self.C:
                self.t[i][j] += delta
                j += j & (-j)
            i += i & (-i)
    def prefix(self, r, c):                  # sum of submatrix [1..r][1..c]
        s, i = 0, r
        while i > 0:
            j = c
            while j > 0:
                s += self.t[i][j]; j -= j & (-j)
            i -= i & (-i)
        return s
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `i & (-i)` | the lowest-set-bit — the heart of every BIT operation |
| **1-indexing** ⚠️ | index 0 has `lowbit(0)=0` → infinite loop; reserve it as a sentinel, add 1 to 0-indexed inputs |
| O(n) build | push each cell to `i + lowbit(i)` in one pass — don't do `n` updates if avoidable |
| **range_sum off-by-one** ⚠️ | `prefix(r) − prefix(l−1)` (1-indexed); be careful when wrapping a 0-indexed API |
| **min/max won't work** ⚠️ | not invertible → use a **segment tree** (Topic 15) |
| coordinate compression | for counting problems, map values to ranks `1..m` first |
| range update + point query | a BIT over the **difference array** (`+delta` at l, `−delta` at r+1) |
| range update + range query | needs **two BITs** (a known formula) |

---

## 5. Complexity Analysis

| Operation | Time | Space | Why |
|---|---|---|---|
| Point update | **O(log n)** | — | each hop adds the lowest set bit → ≤ log n hops |
| Prefix query | **O(log n)** | — | each hop strips the lowest set bit → ≤ log n hops |
| Range sum | **O(log n)** | — | two prefix queries |
| Build | **O(n)** (clever) / O(n log n) (n updates) | — | one upward-contribution pass is O(n) |
| Total space | **O(n)** | — | a single array of size `n + 1` |
| 2D update / query | O(log m · log n) | O(m·n) | nested lowbit hops |

**Why O(log n):** an index has at most `⌊log₂ n⌋ + 1` bits. Prefix query removes one set bit per step; point update sets/advances past one bit per step. Either way the number of steps is bounded by the number of bits → **O(log n)**. Space is just one length-`(n+1)` array — the implicit tree means **no extra node overhead**.

**Fenwick tree vs segment tree:**

| | **Fenwick / BIT** | **Segment Tree (15)** |
|---|---|---|
| Memory | **n** | 2n–4n |
| Code length | **~5–10 lines** | much longer |
| Constant factor | **faster** | slower |
| sum / XOR query + point update | ✅ | ✅ |
| **min / max / gcd** | ❌ (not invertible) | ✅ |
| **range updates** | tricky (difference / two BITs) | ✅ easy (lazy) |
| kth / order statistic | ✅ (binary lifting) | ✅ |
| Best for | **prefix/range SUM + point update; counting** | min/max/gcd, range updates, general aggregates |

**Rule of thumb:** if the operation is **sum (or XOR) with point updates** — and especially for **counting/inversion** problems — reach for a **BIT** (smaller, faster, simpler). For **min/max/gcd** or **range updates**, use a **segment tree**.

---

## 6. Dry Runs

### 6.1 Build `tree` for `A = [3, 2, 5, 1]` (1-indexed conceptually)

```
start tree = [_, 3, ?, 5, ?]  then push contributions:
i=1: tree[1]=3 ; parent 1+1=2 → tree[2] += 3 → tree[2] = 2+3 = 5
i=2: tree[2]=5 ; parent 2+2=4 → tree[4] += 5 → tree[4] = 1+5 = 6
i=3: tree[3]=5 ; parent 3+1=4 → tree[4] += 5 → tree[4] = 6+5 = 11
i=4: tree[4]=11; parent 4+4=8 > 4 → stop
tree = [_, 3, 5, 5, 11]
check: tree[2]=A[1..2]=5 ✓ ; tree[4]=A[1..4]=11 ✓ ; tree[3]=A[3]=5 ✓
```

### 6.2 Prefix query `prefix_sum(3)` on the tree above (= A[1]+A[2]+A[3] = 10)

```
i=3 (011): s += tree[3]=5 ; i -= 1 → 2
i=2 (010): s += tree[2]=5 ; i -= 2 → 0  (stop)
s = 5 + 5 = 10 ✓   (covers [3,3] then [1,2])
```

### 6.3 Point update `add +4 to A[2]` then re-query

```
update(2, +4): i=2 → tree[2] += 4 → 9 ; i += 2 → 4
               i=4 → tree[4] += 4 → 15; i += 4 → 8 > 4 stop
tree = [_, 3, 9, 5, 15]
prefix_sum(3): tree[3]=5 + tree[2]=9 = 14   (A became [3,6,5,1] → 3+6+5 = 14 ✓)
```

### 6.4 Count smaller after self — `nums = [5, 2, 6, 1]`

```
compress: 1→1, 2→2, 5→3, 6→4
process RIGHT→LEFT, query prefix_sum(rank−1), then update(rank, 1):
i=3 v=1 (r1): res[3]=prefix(0)=0 ; mark 1            seen={1}
i=2 v=6 (r4): res[2]=prefix(3)=1 (the '1' is smaller); mark 6   seen={1,6}
i=1 v=2 (r2): res[1]=prefix(1)=1 (the '1');           mark 2     seen={1,2,6}
i=0 v=5 (r3): res[0]=prefix(2)=2 (1 and 2);           mark 5
result = [2, 1, 1, 0]
```

---

## 7. Patterns Recognition

### 7.1 The BIT signals

| Pattern | Trigger / clue | Use |
|---|---|---|
| **Range/prefix SUM with point updates** | "mutable range sum", "running total that changes" | BIT (simpler than a segment tree) |
| **Count inversions** | "number of inversions", "pairs out of order" | BIT over compressed values (or merge sort, Topic 27) |
| **Count smaller / greater after self** | "how many smaller elements appear later" | BIT, process right→left, prefix-count |
| **Frequency / count ≤ x so far** | "elements seen ≤ x", "rank queries on a stream" | BIT over value ranks |
| **kth smallest in a frequency structure** | "find the kth element by count" | BIT + **binary lifting** |
| **Range update + point query** | "add to a range, then read one element" | BIT over a **difference array** |
| **2D submatrix sum with updates** | "sum over a rectangle, values change" | **2D BIT** |

### 7.2 Keywords & hidden clues
- "**range sum / prefix sum** **with updates / mutable**" → BIT (or segment tree).
- "**count inversions**", "**reverse pairs**", "**pairs (i<j) with A[i] > A[j]**" → **BIT over compressed values**.
- "**count of smaller numbers after self**", "**number of elements ≤ x to the left**" → BIT prefix-count.
- "**kth smallest by frequency**", "**order statistic on counts**" → BIT + binary lifting.
- "**add to a whole range, query single points**" → BIT on a difference array.
- *Anti-signal:* **min/max/gcd** queries, or **arbitrary range updates with range queries** → **segment tree** (BIT can't invert min/max; range-range needs two BITs and a formula).

### 7.3 The golden BIT rules
> **Sum (or XOR) with point updates → reach for a BIT** — it's smaller, faster, and ~5 lines. **Counting problems** (inversions, smaller-after-self, rank) become BIT prefix-counts over **compressed values**. Remember it's **1-indexed**, the trick is **`i & -i`**, and **min/max needs a segment tree** (not invertible).

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Range Sum Query – Mutable** — the canonical "BIT or segment tree" problem (BIT is the leaner answer for sum).
- **Count of Smaller Numbers After Self** — BIT over compressed values, right→left.
- **Reverse Pairs / Count of Range Sum** — BIT (or merge sort) over compressed prefix values.
- **Number of inversions** in an array — the classic BIT/merge-sort problem.
- *Follow-up flavor:* "support range updates," "do it in 2D," "find the kth element."

### 8.2 Follow-up questions to anticipate
- "Why a **BIT over a segment tree**?" → less memory (n vs 2–4n), shorter code, faster constant — when you only need **sum + point update**.
- "Support **range updates**." → BIT on a **difference array** (range add + point query), or **two BITs** for range add + range sum.
- "Why can't a BIT do **min/max**?" → range queries rely on `prefix(r) − prefix(l−1)`, and **min/max aren't invertible**.
- "Handle **huge/sparse values**." → **coordinate-compress** to ranks first.
- "Find the **kth** element." → **binary lifting** down the implicit tree (O(log n)).
- "Do **2D** sums." → nested lowbit loops (O(log²)).

### 8.3 Edge cases to handle proactively
- **1-indexing** — never touch index 0 (infinite loop); shift 0-indexed inputs by +1.
- **Empty / single-element** array.
- **Range-sum off-by-one** — `prefix(r) − prefix(l−1)`.
- **Duplicate values** in counting problems — compression must give equal ranks; decide `<` vs `≤` carefully.
- **Out-of-range** queries; the largest index hitting `i > n` to stop the update loop.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using index 0 / 0-indexing | BIT is **1-indexed**; `lowbit(0)=0` loops forever — add 1 to 0-indexed positions |
| Off-by-one in `range_sum` | `prefix(r) − prefix(l−1)` (mind 1- vs 0-indexed wrapper) |
| Trying min/max with a BIT | not invertible → use a **segment tree** |
| Naive O(n log n) build when O(n) exists | use the single upward-contribution pass |
| Counting: forgetting **coordinate compression** | map values to ranks `1..m` first |
| Counting: wrong direction / boundary | "smaller after self" → process **right→left**, query `prefix(rank−1)` |
| Range update with a plain sum-BIT | use a **difference-array BIT** (or two BITs for range+range) |
| Confusing what `tree[i]` stores | it's the sum of `[i−lowbit(i)+1, i]`, not `A[i]` |

### 8.5 Phrases that score points
- "Since it's **sum with point updates**, a **Fenwick tree** is leaner than a segment tree — `n` space and a few lines."
- "I'll **compress the values to ranks** and use a BIT to count smaller elements as I sweep **right to left**."
- "A BIT can't do **min/max** because range queries need an **invertible** prefix subtraction."
- "For **range updates** I'd put a BIT over the **difference array** — `+delta` at `l`, `−delta` at `r+1`."

---

## 9. Variations

### 9.1 Point update + prefix/range query (the standard)
The base BIT (§4.1): point add, prefix/range **sum** in O(log n), `n` space. Also works for **XOR** (invertible).

### 9.2 Range update + point query
Maintain a BIT over the **difference array**: `range_add(l, r, delta)` does `update(l, +delta)` and `update(r+1, −delta)`; then `point_query(i) = prefix_sum(i)` recovers `A[i]`. O(log n).

### 9.3 Range update + range query (two BITs)
Use **two Fenwick trees** to maintain a closed-form for `prefix_sum` after range additions — the standard "range update + range query" BIT technique, still O(log n) per operation.

### 9.4 2D BIT
Nested lowbit loops over rows and columns give **submatrix sums with point updates** in **O(log m · log n)** — the BIT analogue of 2D prefix sums when the matrix changes.

### 9.5 BIT for counting & order statistics
Over a **frequency** array (values compressed to ranks): count occurrences, count elements ≤ x (prefix), count inversions, and find the **kth smallest** via **binary lifting** down the implicit tree (O(log n)). This is the most common interview/contest use beyond plain range sums.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Sum + point update, minimal code | **Fenwick / BIT** |
| min/max/gcd query+update | segment tree (15) |
| Range update + range query | segment tree (lazy), or two-BIT trick |
| Static range sums | prefix sums (03) — O(1) |
| Count inversions / smaller-after-self / rank | BIT over compressed values |
| Submatrix sums with updates | 2D BIT / 2D segment tree |

---

## 10. Connections

```
FENWICK TREE / BIT (Topic 16)  ── implicit tree in an array, O(log n) ──┐
   │                                                                     │
   ├── built on Arrays (03) + prefix sums; the trick uses Bit Manip (28): i & -i
   │                                                                     │
   ├── DYNAMIC prefix sums: O(1) static (prefix array) → O(log n) WITH updates
   │                                                                     │
   ├── vs Segment Tree (15): BIT = leaner/faster for SUM (+XOR, counting);
   │                         segment tree = min/max/gcd + range updates (lazy)
   │                                                                     │
   ├── COUNTING: inversions, smaller-after-self, ranks (over compressed values)
   │       — also solvable by merge sort (Divide & Conquer, 27)          │
   │                                                                     │
   └── VARIANTS: difference-BIT (range update), two BITs (range+range), 2D BIT,
                 binary-lifting kth (order statistics)
```

**Mantra:** *Sum with point updates → Fenwick tree (small, fast, 1-indexed, `i & -i`). Counting/inversions → BIT over compressed values. Min/max or range updates → segment tree instead. Static sums → prefix sums.*

---

## 11. Mathematical Foundation

### 11.1 Why `i & (-i)` is the lowest set bit (two's complement)
In two's complement, `-i = (~i) + 1`. Flipping all bits of `i` turns its lowest set bit (and everything below, which is 0) into …1 with carries, and adding 1 propagates the carry up to exactly that lowest set bit, leaving the bits **above** it as the complement and the bits **at and below** it aligned so that `i & -i` keeps **only the lowest set bit**. Example: `i = 12 = 1100`, `-12 = …0100`, `12 & -12 = 0100 = 4`. This is the constant-time primitive behind every BIT hop.

### 11.2 Why query and update are O(log n)
`prefix_sum` repeatedly does `i -= i & -i`, which **clears the lowest set bit** of `i`; after at most (number of set bits) ≤ `⌊log₂ n⌋ + 1` steps, `i` becomes 0. `update` repeatedly does `i += i & -i`, which **advances to the next index whose covered block contains the original `i`**; each step strictly increases `i` and reduces the number of trailing operations, terminating in ≤ `log₂ n` steps once `i > n`. Hence both are **O(log n)**.

### 11.3 What range each cell covers (and why prefixes compose)
`tree[i]` covers exactly `[i − lowbit(i) + 1, i]` — `lowbit(i)` consecutive elements ending at `i`. The set of cells visited by `prefix_sum(i)` (stripping one set bit at a time) corresponds to a **disjoint partition of `[1, i]`** into blocks whose sizes are the powers of two in `i`'s binary expansion. Because the blocks are disjoint and cover `[1, i]` exactly, their sum is the true prefix sum — the structural reason the algorithm is correct.

### 11.4 Why range queries need invertibility
`range(l, r) = prefix(r) − prefix(l−1)` recovers a *suffix-of-a-prefix* by **subtraction**. This works only if the aggregate has an **inverse**: sum (subtract), XOR (XOR again). **Min and max have no inverse** — knowing `min(A[1..r])` and `min(A[1..l−1])` tells you nothing about `min(A[l..r])` — so a Fenwick tree fundamentally cannot answer range-min/max, which is precisely the dividing line with segment trees (Topic 15).

### 11.5 Why the O(n) build is correct
Initialize `tree[i] = A[i]`, then for each `i` in increasing order, add `tree[i]` to `tree[i + lowbit(i)]` (its "parent"). After processing `i`, `tree[i]` already equals the full sum of its block `[i − lowbit(i) + 1, i]`, because every smaller index inside that block has already pushed its contribution up to `i`. Each cell contributes to exactly one parent, so the whole construction is a **single O(n) pass**.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A SUM-WITH-UPDATES OR COUNTING PROBLEM?
   Prefix/range SUM (or XOR) with point updates → Fenwick tree.
   Inversions / "smaller after self" / rank / count ≤ x → BIT over compressed values.
   (min/max/gcd or range updates → segment tree, Topic 15. Static sums → prefix sums.)

STEP 2 — SET UP (1-INDEXED!)
   Allocate tree[0..n]; reserve index 0. Shift 0-indexed positions by +1.
   For counting: COORDINATE-COMPRESS values to ranks 1..m first.

STEP 3 — PICK THE VARIANT
   point update + range sum        → base BIT
   range update + point query      → BIT over the difference array
   range update + range query      → two BITs
   kth / order statistic           → BIT + binary lifting
   2D submatrix sums               → 2D BIT

STEP 4 — IMPLEMENT THE TWO HOPS
   update: i += i & -i while i ≤ n.   prefix: i -= i & -i while i > 0.
   range_sum(l, r) = prefix(r) − prefix(l−1).

STEP 5 — VERIFY COMPLEXITY & EDGES
   O(log n) per op, O(n) space, O(n) build. Edges: 1-indexing (no index 0),
   range off-by-one, duplicates in compression (< vs ≤), direction of the sweep.
```

---

## 13. Practice Problems

### Easy
1. **Range Sum Query – Mutable.** *Why here:* the canonical point-update + range-sum. *Key insight:* a BIT does both in O(log n) with `n` space — leaner than a segment tree for sums.
2. **Single Number / prefix-XOR with updates.** *Why here:* XOR is invertible, so a BIT works. *Key insight:* same hops, replace `+` with `^`.
3. **(Conceptual) static prefix sums vs a BIT.** *Why here:* recognize when a BIT is overkill. *Key insight:* no updates → prefix sums (O(1)).
4. **Build a Fenwick tree in O(n).** *Why here:* the single-pass construction. *Key insight:* each cell contributes once to `i + lowbit(i)`.

### Medium
5. **Count of Smaller Numbers After Self.** *Why here:* the flagship BIT counting problem. *Key insight:* compress values, sweep right→left, query `prefix(rank−1)`, then `update(rank, 1)`.
6. **Number of Inversions in an Array.** *Why here:* count pairs out of order. *Key insight:* BIT over compressed values (or merge sort) counts, for each element, how many larger values came before.
7. **Range Update + Point Query.** *Why here:* the difference-array BIT. *Key insight:* `+delta` at `l`, `−delta` at `r+1`; point value = prefix of the diff array.
8. **Range Sum Query 2D – Mutable.** *Why here:* the 2D BIT. *Key insight:* nest lowbit hops over both dimensions; submatrix sum via inclusion–exclusion of four prefixes.

### Hard
9. **Reverse Pairs (pairs with `A[i] > 2·A[j]`).** *Why here:* counting with a transformed threshold. *Key insight:* compress both `A[i]` and `2·A[j]`; BIT counts qualifying earlier elements (or merge sort).
10. **Count of Range Sum.** *Why here:* BIT over **compressed prefix sums**. *Key insight:* for each prefix `P[j]`, count earlier prefixes in `[P[j]−upper, P[j]−lower]` via prefix-count queries.
11. **Kth Smallest Number in a Multiset / "Find kth by frequency".** *Why here:* order statistics on a BIT. *Key insight:* **binary lifting** down the implicit tree to locate the smallest index with cumulative count ≥ k, O(log n).
12. **Maximum Sum Increasing Subsequence / LIS count via BIT.** *Why here:* DP optimized by range-max/count over value ranks. *Key insight:* a BIT indexed by value supports "best DP value among smaller elements" in O(log n) (use a **max-BIT** when the aggregate is a max with point updates — careful: max-BIT supports point update + prefix max only, not arbitrary range).

**Difficulty progression:** Easy = the base point-update/range-sum BIT and its O(n) build → Medium = the counting/inversion pattern and the difference/2D variants → Hard = compressed-prefix counting, order statistics via binary lifting, and DP accelerated by a value-indexed BIT.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Fenwick tree (BIT) = **prefix-sum query + point update in O(log n)**, just **`n` space**, ~5 lines.
- The whole trick is **`lowbit(i) = i & -i`** (lowest set bit); **1-indexed** (never touch index 0).
- `update`: `i += i & -i`; `prefix`: `i -= i & -i`; `range_sum(l,r) = prefix(r) − prefix(l−1)`.
- **Counting** (inversions, smaller-after-self, rank) → BIT over **compressed values**.
- **No min/max** (not invertible) → use a **segment tree**; **static sums** → prefix sums.

### ⏳ 5-Minute Revision
- **`tree[i]` covers `[i − lowbit(i) + 1, i]`** — a block of `lowbit(i)` elements ending at `i`.
- **Query** strips the lowest set bit each hop (down to 0); **update** adds it each hop (up past n) → both **O(log n)**.
- **Range sum needs invertibility:** sum/XOR ✅, min/max ❌ (no inverse → segment tree).
- **Build O(n):** push each cell to `i + lowbit(i)` in one pass.
- **Variants:** difference-BIT (range update + point query) · two BITs (range + range) · 2D BIT (O(log²)) · binary-lifting kth (order statistic).
- **vs segment tree:** BIT = `n` space, faster, sum/counting only; segment tree = 2–4n, min/max/gcd + range updates.
- **Traps:** 0-indexing infinite loop; range off-by-one; forgetting coordinate compression; sweep direction; what `tree[i]` actually stores.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Mutable range/prefix SUM | **Fenwick tree** (leaner than segment tree). |
| Count inversions / smaller-after-self | BIT over **compressed values**, sweep right→left. |
| Count ≤ x so far / rank queries | BIT prefix-count over value ranks. |
| Range update + point query | BIT over the **difference array**. |
| Range update + range query | **two BITs** (formula). |
| Find kth element | BIT + **binary lifting** (O(log n)). |
| 2D submatrix sums with updates | **2D BIT** (O(log²)). |
| min / max / gcd query | **segment tree** — BIT can't invert these. |
| Static range sums | **prefix sums** (O(1)). |
| Index convention | **1-indexed**; never use index 0. |

**Golden rules:**
1. BIT = **O(log n) prefix-sum query + point update** in **`n` space**, ~5 lines.
2. The engine is **`i & -i`** (lowest set bit); the array is **1-indexed**.
3. **Range sum = `prefix(r) − prefix(l−1)`** — works only for **invertible** ops (sum, XOR).
4. **Counting problems** (inversions, smaller-after-self, rank) → BIT over **compressed values**.
5. **min/max/gcd or range updates → segment tree;** static sums → prefix sums.

---

*End of Topic 16 — Fenwick Trees. Type `CONTINUE` for Topic 17 — Graphs (representations: adjacency list vs matrix; directed/weighted/cyclic; the vocabulary and the launchpad for BFS, DFS, topological sort, union-find, shortest paths, and MST).*
