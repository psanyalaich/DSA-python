# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14 | Tries | ✅ done |
| **15** | **Segment Trees** | ✅ **this file** |
| 16 | Fenwick Trees (BIT) | ⬜ next (type `CONTINUE`) |
| 17–37 | … (Graphs → Mathematical Algorithms) | ⬜ |

---

# Topic 15 — Segment Trees

> The structure for **range queries *with* updates**. A prefix-sum array answers "sum over [l, r]" in O(1) but needs O(n) to absorb a single update; a segment tree makes **both** the query and the update **O(log n)** — for sum, min, max, gcd, or any **associative** combine. With **lazy propagation** it even does **range updates** in O(log n). This is a competitive-programming workhorse and the dynamic cousin of prefix sums (and of the Fenwick tree, Topic 16).

---

## 1. What Is It?

### Formal definition
A **segment tree** is a binary tree built over an array `A[0..n−1]` in which **each node stores an aggregate** (sum / min / max / gcd / …) over a **contiguous range `[lo, hi]`**:
- **leaves** correspond to individual elements `A[i]`,
- each **internal node** stores the **merge** of its two children (which cover the two halves of its range),
- the **root** covers the whole array `[0, n−1]`.

It supports **range query** over any `[l, r]` and **point/range update**, each in **O(log n)**.

### Intuition
Precompute aggregates over a **hierarchy of ranges** so that *any* query interval can be assembled from a handful of already-computed pieces. A query for `[l, r]` doesn't scan the range — it stitches together **O(log n)** "canonical" subranges whose aggregates are stored at tree nodes. Updates touch only the **single root-to-leaf path** that contains the changed element, re-merging along the way.

### Real-world analogy
- **Organizational rollups:** totals are precomputed per team, per department, per company. A custom report over several teams sums a few precomputed group totals instead of every employee.
- **A tournament bracket** where partial scores aggregate upward — you read a subtree's total rather than re-adding all the leaves.

### Why it exists
1. **Prefix sums can't handle updates cheaply.** A prefix-sum array gives O(1) range sums but **O(n) per update** (you must rebuild the suffix). A segment tree gives **O(log n) for *both*** query and update.
2. **It generalizes beyond sums.** Min, max, gcd, product, bitwise AND/OR — any **associative** operation works (Fenwick trees, Topic 16, mainly handle sums).
3. **Range updates via lazy propagation.** "Add x to every element in [l, r]" plus "query [l, r]" — both O(log n).
4. **It's the canonical range-query/update tool** in contests and systems (interval stats, range min/max with edits, order-statistics variants).

---

## 2. Core Theory

### 2.1 The problem prefix sums leave open
With a **static** array, a prefix-sum array answers range sums in O(1) (Topic 03). But once elements **change**, each update forces an **O(n)** recomputation of the prefix sums. The segment tree solves the **dynamic** version: interleaved updates and range queries, each **O(log n)**.

### 2.2 Structure
The root covers `[0, n−1]`. Each node's range splits at `mid = (lo+hi)//2` into a **left child** `[lo, mid]` and a **right child** `[mid+1, hi]`. Recursing down, leaves cover single indices. Each node holds the **aggregate of its range**, computed by **merging its children**. Height is **⌈log₂ n⌉**.

### 2.3 The merge must be associative (and need an identity)
The combine function `merge(a, b)` must be **associative** — combining `[a,b]` then `[b+1,c]` must equal combining `[a,c]` regardless of grouping. Works: **`+`, `min`, `max`, `gcd`, `*`, bitwise AND/OR/XOR**. Each also needs an **identity** for the "range entirely outside the query" case:

| Operation | Identity |
|---|---|
| sum / xor | 0 |
| product | 1 |
| min | +∞ |
| max | −∞ |
| gcd | 0 |
| AND | all-ones |

### 2.4 The three core operations

| Operation | Recursion rule | Cost |
|---|---|---|
| **build** | recursively build both children, then merge up | **O(n)** |
| **query(l, r)** | node ⊆ [l,r] → return its value; node ∩ [l,r] = ∅ → return identity; **partial** → recurse both children and merge | **O(log n)** |
| **point update(i, v)** | recurse to leaf `i`, set it, re-merge on the way back up | **O(log n)** |

**Why query is O(log n):** at each level at most **two** nodes are "partial" (straddling a query endpoint); fully-inside nodes return immediately and fully-outside nodes return the identity. So `[l, r]` decomposes into at most `2·⌈log n⌉` canonical segments (§11.1).

### 2.5 Lazy propagation — range updates in O(log n)
A naive "add x to all of [l, r]" would touch O(n) leaves. **Lazy propagation** stores a **pending-update tag** ("lazy" value) at a node whose *entire* range is covered, **without** immediately updating its descendants. The deferred update is **pushed down** to children only when a later query/update actually needs to descend into them. This turns **range update** into **O(log n)**.

### 2.6 Array representation & sizing
Like a heap (Topic 10), a segment tree lives in an array.
- **Recursive (1-indexed) layout:** node `i` has children `2i`, `2i+1`. Allocate **`4n`** slots — safe for any `n` (a non-power-of-two `n` can push indices toward 4n).
- **Iterative bottom-up layout:** leaves occupy indices `[n, 2n)`, parent of `i` is `i//2`. Uses exactly **`2n`** and is shorter/faster, but less flexible for lazy propagation.

---

## 3. Visual Understanding

### 3.1 A sum segment tree over `[1, 3, 5, 7, 9, 11]`
```
                       [0,5] = 36                     (root: total)
                     /            \
               [0,2] = 9        [3,5] = 27
              /        \         /        \
        [0,1]=4     [2,2]=5  [3,4]=16   [5,5]=11
        /     \              /     \
   [0,0]=1  [1,1]=3     [3,3]=7  [4,4]=9
each node = sum of its range ; leaves = elements ; root = whole-array sum
```

### 3.2 Query `[1, 4]` decomposes into O(log n) pieces
```
query sum over [1, 4]:
[0,5] partial → recurse
  [0,2] partial → recurse
     [0,1] partial → [0,0] OUTSIDE→0 , [1,1]=3 INSIDE→3
     [2,2]=5 INSIDE → 5
  [3,5] partial → recurse
     [3,4]=16 INSIDE → 16
     [5,5] OUTSIDE → 0
total = 3 + 5 + 16 = 24
canonical pieces used: {[1,1], [2,2], [3,4]}  →  O(log n) nodes visited
```

### 3.3 Point update — only one path changes
```
set A[2] = 8 (was 5):
walk root → [0,2] → [2,2]; set leaf [2,2] = 8
re-merge up the path: [0,2] = 1+3+8 = 12 ; [0,5] = 12 + 27 = 39
(all other nodes untouched → O(log n))
```

### 3.4 Lazy propagation — defer, then push down
```
range_add([0,3], +2):
  node [0,1] is FULLY inside [0,3] → tree[[0,1]] += 2*(2 elems); lazy[[0,1]] += 2
       (its children [0,0],[1,1] are NOT updated yet — the work is DEFERRED)
later, a query/update that must enter [0,1] first PUSHES DOWN:
  lazy 2 flows to [0,0] and [1,1], their values adjust, lazy[[0,1]] cleared
⇒ range update done in O(log n) instead of O(range size)
```

---

## 4. Python Implementation

### 4.1 Beginner / Interview — recursive sum segment tree (build, query, point update)

```python
class SegmentTree:
    """Range-sum segment tree with point updates. Recursive, 4n array."""
    def __init__(self, data):
        self.n = len(data)
        self.tree = [0] * (4 * self.n)      # 4n is the safe size for any n
        if self.n:
            self._build(data, 1, 0, self.n - 1)

    def _build(self, data, node, lo, hi):
        if lo == hi:                        # leaf = single element
            self.tree[node] = data[lo]
            return
        mid = (lo + hi) // 2
        self._build(data, 2*node,   lo,    mid)
        self._build(data, 2*node+1, mid+1, hi)
        self.tree[node] = self.tree[2*node] + self.tree[2*node+1]   # merge children

    def update(self, idx, val):             # point update: A[idx] = val
        self._update(1, 0, self.n - 1, idx, val)

    def _update(self, node, lo, hi, idx, val):
        if lo == hi:
            self.tree[node] = val
            return
        mid = (lo + hi) // 2
        if idx <= mid:
            self._update(2*node,   lo,    mid, idx, val)
        else:
            self._update(2*node+1, mid+1, hi,  idx, val)
        self.tree[node] = self.tree[2*node] + self.tree[2*node+1]   # re-merge up

    def query(self, ql, qr):                # sum over [ql, qr] inclusive
        return self._query(1, 0, self.n - 1, ql, qr)

    def _query(self, node, lo, hi, ql, qr):
        if qr < lo or hi < ql:              # fully OUTSIDE → identity (0 for sum)
            return 0
        if ql <= lo and hi <= qr:           # fully INSIDE → this node's value
            return self.tree[node]
        mid = (lo + hi) // 2                # PARTIAL → recurse both, merge
        return (self._query(2*node,   lo,    mid, ql, qr) +
                self._query(2*node+1, mid+1, hi,  ql, qr))
```
**Why each piece:** `_build` fills leaves and merges upward (O(n)); `_query` uses the three cases (inside/outside/partial) so it visits O(log n) nodes; `_update` walks to one leaf and re-merges the single path back to the root.

### 4.2 Interview — generic + the compact **iterative** segment tree (2n)

```python
class SegTree:
    """Generic, iterative bottom-up segment tree (sum/min/max/gcd via `func`)."""
    def __init__(self, data, func, identity):
        self.n = len(data)
        self.func = func                    # e.g. min, max, or lambda a,b: a+b
        self.identity = identity            # 0 sum · +inf min · -inf max · 0 gcd
        self.t = [identity] * (2 * self.n)
        for i in range(self.n):             # leaves occupy [n, 2n)
            self.t[self.n + i] = data[i]
        for i in range(self.n - 1, 0, -1):  # internal nodes computed downward
            self.t[i] = func(self.t[2*i], self.t[2*i + 1])

    def update(self, i, val):               # point update, O(log n)
        i += self.n
        self.t[i] = val
        i //= 2
        while i:
            self.t[i] = self.func(self.t[2*i], self.t[2*i + 1])
            i //= 2

    def query(self, l, r):                  # [l, r] inclusive, O(log n)
        res = self.identity
        l += self.n
        r += self.n + 1                     # half-open [l, r)
        while l < r:
            if l & 1:                       # l is a right child → include & move in
                res = self.func(res, self.t[l]); l += 1
            if r & 1:                       # r-1 is a right child → include & move in
                r -= 1; res = self.func(res, self.t[r])
            l //= 2; r //= 2
        return res

# usage:
# st = SegTree(arr, min, float('inf'))     # range-MIN with point updates
# st = SegTree(arr, lambda a,b: a+b, 0)    # range-SUM
```

### 4.3 Optimized — lazy propagation (range add + range sum)

```python
class LazySegTree:
    """Range ADD updates + range SUM queries, both O(log n), via lazy propagation."""
    def __init__(self, data):
        self.n = len(data)
        self.tree = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)      # pending add for a node's whole range
        if self.n:
            self._build(data, 1, 0, self.n - 1)

    def _build(self, data, node, lo, hi):
        if lo == hi:
            self.tree[node] = data[lo]; return
        mid = (lo + hi) // 2
        self._build(data, 2*node, lo, mid)
        self._build(data, 2*node+1, mid+1, hi)
        self.tree[node] = self.tree[2*node] + self.tree[2*node+1]

    def _push_down(self, node, lo, hi):     # flush this node's lazy add to children
        if self.lazy[node]:
            mid = (lo + hi) // 2
            for child, clo, chi in ((2*node, lo, mid), (2*node+1, mid+1, hi)):
                self.lazy[child] += self.lazy[node]
                self.tree[child] += self.lazy[node] * (chi - clo + 1)
            self.lazy[node] = 0

    def range_add(self, ql, qr, delta):
        self._range_add(1, 0, self.n - 1, ql, qr, delta)

    def _range_add(self, node, lo, hi, ql, qr, delta):
        if qr < lo or hi < ql:              # outside
            return
        if ql <= lo and hi <= qr:           # fully covered → TAG, don't recurse
            self.tree[node] += delta * (hi - lo + 1)
            self.lazy[node] += delta
            return
        self._push_down(node, lo, hi)       # must descend → flush pending first
        mid = (lo + hi) // 2
        self._range_add(2*node, lo, mid, ql, qr, delta)
        self._range_add(2*node+1, mid+1, hi, ql, qr, delta)
        self.tree[node] = self.tree[2*node] + self.tree[2*node+1]

    def query(self, ql, qr):
        return self._query(1, 0, self.n - 1, ql, qr)

    def _query(self, node, lo, hi, ql, qr):
        if qr < lo or hi < ql:
            return 0
        if ql <= lo and hi <= qr:
            return self.tree[node]
        self._push_down(node, lo, hi)       # flush before reading children
        mid = (lo + hi) // 2
        return (self._query(2*node, lo, mid, ql, qr) +
                self._query(2*node+1, mid+1, hi, ql, qr))
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| **4n** array (recursive) ⚠️ | safe for any `n`; a too-small array → index error on non-powers-of-two |
| **2n** array (iterative) | exact and faster, but lazy propagation is awkward — use recursive for lazy |
| correct **identity** ⚠️ | 0 sum · +∞ min · −∞ max · 1 product · 0 gcd — wrong identity corrupts queries |
| **associative** merge only ⚠️ | sum/min/max/gcd/AND/OR/XOR — not "average," "mode," etc. (non-associative) |
| **push down before descending** (lazy) ⚠️ | always flush pending updates before reading/updating children |
| recursion depth | log n ≈ tiny — recursion is fine here (unlike skewed trees) |
| `sys.setrecursionlimit` for huge n | rarely needed (depth is log n), but raise it for very large recursive builds |
| coordinate compression | for sparse/huge index ranges, map values to a small index set first |

---

## 5. Complexity Analysis

| Operation | Time | Space | Why |
|---|---|---|---|
| Build | **O(n)** | O(4n) recursive / O(2n) iterative | visit each of ~2n nodes once |
| Range query | **O(log n)** | — | ≤ 2 partial nodes per level (§11.1) |
| Point update | **O(log n)** | — | one root-to-leaf path, re-merge up |
| Range update (lazy) | **O(log n)** | — | tag ≤ O(log n) covering nodes; defer the rest |
| Total space | **O(n)** | — | 4n (recursive) or 2n (iterative) |

**Why O(log n):** the tree has `⌈log₂ n⌉` levels. A query touches at most a constant number of nodes per level (2 fully-inside that stop, ≤2 partial that recurse, the rest pruned), and an update follows a single path of length `log n`. Lazy propagation keeps range updates logarithmic by deferring work to descendants until forced.

**Segment tree vs the alternatives:**

| | **Segment Tree** | **Fenwick/BIT (16)** | **Prefix Sum** | **Sqrt Decomp** |
|---|---|---|---|---|
| Range query | O(log n) | O(log n) | **O(1)** | O(√n) |
| Point update | O(log n) | O(log n) | O(n) | **O(1)** |
| Range update | **O(log n)** (lazy) | hard / clever tricks | O(n) | O(√n) |
| min / max / gcd | **✅** | ❌ (not invertible) | ❌ (static) | ✅ |
| Memory | 4n | **n** | n | n |
| Code complexity | high | **low** | trivial | medium |
| Best for | range query+update, any associative op | sum query+update | **static** range sums | simple, easy-to-code range ops |

**Takeaways:** use **prefix sums** for a *static* array; a **Fenwick tree** when you only need *sum* query+update (less code, less memory); a **segment tree** when you need **min/max/gcd**, **range updates (lazy)**, or other associative aggregates.

---

## 6. Dry Runs

### 6.1 Build over `[2, 1, 4, 3]` (sum)

```
leaves:  [0,0]=2  [1,1]=1  [2,2]=4  [3,3]=3
merge:   [0,1] = 2+1 = 3        [2,3] = 4+3 = 7
root:    [0,3] = 3 + 7 = 10
                 [0,3]=10
                /        \
           [0,1]=3      [2,3]=7
           /   \         /   \
        2(0,0) 1(1,1) 4(2,2) 3(3,3)
```

### 6.2 Query sum over `[1, 2]`

```
[0,3] partial → recurse
  [0,1] partial → [0,0] OUTSIDE→0 , [1,1]=1 INSIDE→1
  [2,3] partial → [2,2]=4 INSIDE→4 , [3,3] OUTSIDE→0
total = 1 + 4 = 5    (pieces {[1,1],[2,2]})
```

### 6.3 Point update `A[3] = 9` (was 3)

```
walk [0,3] → [2,3] → [3,3]; set leaf [3,3] = 9
re-merge: [2,3] = 4 + 9 = 13 ; [0,3] = 3 + 13 = 16
query [1,2] is unaffected (= 5); query [0,3] now = 16
```

### 6.4 Lazy range add `range_add([0,1], +5)` then query `[0,1]`

```
range_add([0,1], +5):
  node [0,1] fully covered → tree[[0,1]] += 5*2 = +10 → [0,1] becomes 13;
                              lazy[[0,1]] += 5  (children NOT touched)
  re-merge up: [0,3] = 13 + 7 = 20
query([0,1]): node [0,1] fully inside → return its stored value 13  (no push needed)
query([0,0]): must enter [0,1] → push down (+5 to [0,0] and [1,1]) →
              [0,0] = 2+5 = 7 ; return 7
```

---

## 7. Patterns Recognition

### 7.1 The segment-tree signals

| Pattern | Trigger / clue | Use |
|---|---|---|
| **Range query + point update** | "sum/min/max over [l,r] **and** values change", "mutable range sum" | segment tree (or Fenwick for sum) |
| **Range update + range query** | "add x to all of [l,r]" plus "query [l,r]" | segment tree **with lazy propagation** |
| **Range min/max/gcd with updates** | non-sum associative aggregate that changes | segment tree (Fenwick can't do min/max) |
| **Count / kth in a range** | "count of values ≤ x in [l,r]", "kth smallest in range" | **merge sort tree** / persistent / wavelet (segment-tree family) |
| **Historical versions of an array** | "query the array as of version k" | **persistent** segment tree |
| **2D range query** | "sum over a submatrix with updates" | 2D segment tree / BIT |
| **Counting inversions / smaller-after-self** | "how many smaller elements appear later" | segment tree / BIT over value indices |

### 7.2 Keywords & hidden clues
- "**range sum/min/max/gcd** **with updates / mutable**" → segment tree (Fenwick if it's just *sum*).
- "**add/assign to a whole range** then query a range" → segment tree + **lazy propagation**.
- "**kth smallest in [l, r]**", "**count ≤ x in [l, r]**" → merge sort tree / persistent segment tree.
- "**number of inversions**", "**count of smaller numbers after self**" → BIT/segment tree over compressed values.
- "**range assignment**, **range minimum after range add**" → lazy segment tree (or segment tree beats).
- *Anti-signal:* if the array is **static** (no updates) → just use **prefix sums** (O(1)); a segment tree is overkill.

### 7.3 The golden segment-tree rules
> **Range query *with* updates → segment tree.** Static range sums → prefix sums; *sum-only* query+update → Fenwick (simpler). Need **range updates** → add **lazy propagation** (push down before descending). The merge must be **associative**, and the "outside" case must return the operation's **identity**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Range Sum Query – Mutable** — the canonical "build a segment tree (or Fenwick)" problem.
- **Range Minimum / Maximum Query** with updates — same structure, `min`/`max` merge.
- **Count of Smaller Numbers After Self** / **Count of Range Sum** — segment tree / BIT over compressed values.
- **My Calendar II/III**, **Range Module**, **The Skyline Problem** — interval/range tracking (segment tree or balanced BST).
- *Follow-up flavor:* "now support **range updates**" → lazy propagation.

### 8.2 Follow-up questions to anticipate
- "Support **range updates**." → lazy propagation (the natural extension).
- "Why not a **Fenwick tree**?" → Fenwick is simpler/leaner for **sum**, but can't do **min/max/gcd** or range updates as naturally.
- "What if the array is **static**?" → prefix sums (O(1) query) — don't build a segment tree.
- "Handle **huge/sparse indices**." → **coordinate compression** first.
- "Query **history** / past versions." → **persistent** segment tree.
- "2D ranges?" → 2D segment tree / 2D BIT.

### 8.3 Edge cases to handle proactively
- **Single element** array; **full-range** query `[0, n−1]`; **query/update out of bounds**.
- **Empty array** (`n = 0`).
- **Identity correctness** for the chosen op (especially min/max — `±∞`).
- **Lazy push-down ordering** — flush *before* descending; merge children *after* recursing.
- **Off-by-one** in `[lo, hi]` vs half-open `[l, r)` (the iterative version).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Array too small (`2n` recursive) | use **`4n`** for the recursive layout |
| Wrong **identity** (e.g., 0 for min) | min→+∞, max→−∞, sum→0, product→1, gcd→0 |
| Using a **non-associative** merge | only sum/min/max/gcd/AND/OR/XOR etc. work |
| Lazy: reading children **without** pushing down | always `push_down` before descending |
| Lazy: forgetting to **re-merge** after recursing | update `tree[node]` from children after the recursive calls |
| Mixing inclusive/half-open ranges | pick a convention; the iterative form uses `[l, r)` |
| Building a segment tree for a **static** array | prefix sums are O(1) — simpler |
| Huge index domain | **coordinate-compress** to size `O(#distinct)` |

### 8.5 Phrases that score points
- "Since the array is **mutable**, prefix sums won't do — a **segment tree** gives **O(log n)** for both query and update."
- "For **range updates** I'll add **lazy propagation** — tag fully-covered nodes and push the pending value down only when I descend."
- "This is a **min** query, so the merge is `min` and the identity is **+∞**."
- "If it were **sum-only**, I'd use a **Fenwick tree** — less code and less memory."

---

## 9. Variations

### 9.1 Aggregate variants
Swap the merge + identity to get **sum, min, max, gcd, product, bitwise** segment trees. The skeleton is identical; only `func` and the identity change.

### 9.2 Lazy propagation (range updates)
The key extension: defer range "add"/"assign" updates with per-node lazy tags, pushing down on demand. Supports **range add + range sum/min/max** in O(log n). Composing multiple lazy operations (e.g., add *and* assign) requires careful tag-combination rules.

### 9.3 Iterative segment tree
The compact `2n` bottom-up version (§4.2): faster and shorter for **point update + range query**, but clumsy for lazy propagation (use the recursive form there).

### 9.4 Persistent segment tree
Each update creates a new version sharing most nodes with the old one (path-copying), so you can **query any past version** in O(log n) and O(log n) extra memory per update — the tool for "kth smallest in [l, r]" and "array as of version k."

### 9.5 Merge sort tree / wavelet tree
Store a **sorted list** (or wavelet structure) at each node to answer **"count of values ≤ x in [l, r]"** and **range kth** queries in O(log² n) / O(log n). The segment-tree-family answer to range order statistics.

### 9.6 2D segment tree & segment tree beats
- **2D segment tree / 2D BIT:** range queries over a matrix (with updates).
- **Segment tree beats:** handles tricky **range-min-assign / range-add** combinations with amortized O(log² n).

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Static range sums | prefix sums (O(1)) |
| Sum query + update, minimal code | Fenwick/BIT (16) |
| Min/max/gcd query + update | segment tree |
| Range update + range query | segment tree + lazy propagation |
| kth/count in a range | merge sort tree / persistent segment tree |
| Query past versions | persistent segment tree |
| Easy-to-code range ops | sqrt decomposition (O(√n)) |

---

## 10. Connections

```
SEGMENT TREES (Topic 15)  ── tree of range aggregates, O(log n) query+update ──┐
   │                                                                            │
   ├── IS a Tree (11) over an Array (03); QUERY uses Divide & Conquer (27)      │
   │                                                                            │
   ├── DYNAMIC version of Prefix Sums (03): O(1) static → O(log n) WITH updates │
   │                                                                            │
   ├── vs Fenwick/BIT (16): segment tree = any associative op + lazy ranges;    │
   │                        BIT = simpler/leaner but mainly SUM                 │
   │                                                                            │
   ├── LAZY propagation → range updates ; PERSISTENT → versioned/range-kth      │
   │                                                                            │
   └── augmented Balanced BST (13) is the dynamic-KEYS analogue (vs fixed indices)
```

**Mantra:** *Range query with updates → segment tree. Static → prefix sums; sum-only → Fenwick. Range updates → lazy propagation (push down before descending). Merge must be associative; "outside" returns the identity.*

---

## 11. Mathematical Foundation

### 11.1 Why a query touches only O(log n) nodes (canonical decomposition)
Claim: any interval `[l, r]` is the disjoint union of **at most `2·⌈log₂ n⌉`** segment-tree node ranges. Proof sketch: descend from the root. At each level, the query interval can straddle the split point of at most the **two** nodes containing `l` and `r` respectively; every other node at that level is either **fully inside** `[l, r]` (returned whole, no further recursion) or **fully outside** (pruned). So at most **two partial nodes per level** keep recursing, across `⌈log₂ n⌉` levels → **O(log n)** nodes visited. The same bound makes updates O(log n) (a single root-to-leaf path). ∎

### 11.2 The associativity requirement
A node's value is `merge(leftChild, rightChild)`, and a query result is the merge of several canonical segments in left-to-right order. For the result to be **independent of how those segments are grouped/ordered into the tree**, `merge` must be **associative**: `merge(merge(a,b), c) = merge(a, merge(b, c))`. Sum, min, max, gcd, product, and bitwise ops satisfy this; "average" and "mode" do not (which is why they need different machinery).

### 11.3 The 4n space bound
For `n` a power of two, a perfect segment tree has `2n − 1` nodes → `2n` slots suffice. For arbitrary `n`, the recursive 1-indexed layout can place a node at an index up to just under **`4n`** (because the tree may be one level deeper on one side and indices are `2i`/`2i+1`). Allocating **`4n`** is the standard safe choice; the iterative bottom-up layout instead packs leaves into `[n, 2n)` and uses exactly **`2n`**.

### 11.4 Identity elements (why "outside" must be neutral)
When a node's range is entirely outside the query, the recursion returns a value that must **not change the merged result** — i.e., the **identity** of the operation: `x + 0 = x`, `min(x, +∞) = x`, `max(x, −∞) = x`, `gcd(x, 0) = x`, `x · 1 = x`. Using the wrong identity silently corrupts queries (e.g., returning 0 for a min-query makes every answer ≤ 0).

### 11.5 Lazy propagation correctness
The lazy tag at a node represents an update applied **uniformly to its entire range** but **not yet pushed to descendants**. Two invariants keep it correct: (1) a node's stored aggregate **already reflects** its own lazy tag, and (2) before you ever read or modify a node's **children**, you **push the tag down** (apply it to both children's aggregates and tags, then clear it). Maintaining these invariants makes range updates O(log n) while preserving correct query answers.

---

## 12. Problem-Solving Framework

```
STEP 1 — ARE THERE UPDATES?
   Static array + range queries → use PREFIX SUMS (O(1)); stop.
   Updates interleaved with range queries → a segment tree (or Fenwick).

STEP 2 — WHAT AGGREGATE, AND WHAT KIND OF UPDATE?
   sum only, point updates           → Fenwick/BIT (16) — simplest
   min/max/gcd/other associative op  → segment tree
   RANGE updates (add/assign to [l,r])→ segment tree + LAZY PROPAGATION
   kth/count in a range, versions     → merge sort / persistent segment tree

STEP 3 — SET UP CORRECTLY
   Choose merge + IDENTITY (0/±inf/1/0). Size the array (4n recursive, 2n iterative).
   Coordinate-compress if indices/values are huge or sparse.

STEP 4 — IMPLEMENT THE THREE CASES
   query: inside→value · outside→identity · partial→recurse+merge.
   update: walk to leaf, re-merge up. lazy: tag covered nodes, push down before
   descending, re-merge after recursing.

STEP 5 — VERIFY COMPLEXITY & EDGES
   Build O(n); query/update O(log n); lazy range update O(log n). Edges: n=0/1,
   full range, out-of-range, identity correctness, push-down ordering.
```

---

## 13. Practice Problems

### Easy
1. **Range Sum Query – Mutable.** *Why here:* the canonical build/query/point-update. *Key insight:* leaves hold elements, internal nodes hold sums; update re-merges one path.
2. **Range Minimum Query (with point updates).** *Why here:* swap the merge to `min` (identity +∞). *Key insight:* the skeleton is identical to sum; only `func`/identity change.
3. **(Conceptual) Static range sum.** *Why here:* recognize when a segment tree is **overkill**. *Key insight:* no updates → prefix sums in O(1).
4. **Immutable vs mutable range query.** *Why here:* contrast prefix sums with a segment tree. *Key insight:* updates are the deciding factor.

### Medium
5. **Count of Smaller Numbers After Self.** *Why here:* segment tree / BIT over **compressed values**. *Key insight:* process right→left, query "how many smaller values already inserted."
6. **My Calendar I / II (range booking).** *Why here:* interval overlap with counts. *Key insight:* a segment tree (or sorted intervals) tracks overlapping bookings; II needs counting double-bookings.
7. **Range Update + Range Sum (lazy).** *Why here:* the lazy-propagation workhorse. *Key insight:* tag fully-covered nodes; push down before descending; re-merge after.
8. **Falling Squares / Range Module.** *Why here:* range assignment + max/membership queries. *Key insight:* lazy "assign" updates with coordinate compression.

### Hard
9. **Count of Range Sum.** *Why here:* prefix sums + order statistics over a value domain. *Key insight:* for each prefix `P[j]`, count earlier prefixes in `[P[j]−upper, P[j]−lower]` via a segment tree/BIT (or merge sort).
10. **The Skyline Problem.** *Why here:* sweep-line + a range-max structure (segment tree over x-coordinates) or a heap. *Key insight:* track the current max height across active buildings at event points.
11. **Kth Smallest in a Range / Persistent queries.** *Why here:* the **merge sort tree / persistent segment tree** pattern. *Key insight:* version the tree by prefix, then binary-search the count within `[l, r]`.
12. **Range Min After Range Add / Segment Tree Beats.** *Why here:* composing lazy operations (and the "beats" technique). *Key insight:* maintain combined tags and break recursion early using auxiliary node info.

**Difficulty progression:** Easy = build/query/point-update and recognizing when prefix sums suffice → Medium = value-compressed counting, interval problems, and **lazy** range updates → Hard = order-statistics over ranges, sweep-line range-max, and persistent / segment-tree-beats techniques.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Segment tree = binary tree of **range aggregates**; **range query AND update in O(log n)**; build O(n).
- It's the **dynamic** version of prefix sums (which are O(1) query but O(n) update).
- The merge must be **associative** (sum/min/max/gcd/…); "outside" returns the **identity** (0 / ±∞ / 1).
- **Lazy propagation** → **range updates** in O(log n) (push down before descending).
- **vs Fenwick (16):** segment tree handles min/max/gcd + range updates; Fenwick is simpler/leaner but mainly **sum**.

### ⏳ 5-Minute Revision
- **Structure:** root [0,n−1]; split at mid; leaves = elements; each node = merge of children. Stored in a **4n** (recursive) or **2n** (iterative) array.
- **Query [l,r]:** inside → value; outside → identity; partial → recurse both + merge. ≤2 partial nodes/level ⇒ **O(log n)**.
- **Point update:** set leaf, re-merge the single path up.
- **Lazy:** tag fully-covered nodes; **push down before reading/updating children**; re-merge after recursing → range update O(log n).
- **Identities:** sum 0 · min +∞ · max −∞ · product 1 · gcd 0 · AND all-ones.
- **Choose:** static → prefix sums; sum query+update → Fenwick; min/max/gcd or range updates → segment tree; kth/count-in-range / versions → merge sort / persistent.
- **Traps:** 4n sizing, wrong identity, non-associative merge, forgetting push-down, off-by-one ranges, overkill on static arrays.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Range query + updates | segment tree → **O(log n)** both. |
| Static range sums | **prefix sums** (O(1)) — don't build a tree. |
| Sum-only query + update | **Fenwick/BIT** (simpler, less memory). |
| Range update + range query | segment tree + **lazy propagation**. |
| min/max/gcd query | merge = min/max/gcd, identity = ±∞ / 0. |
| kth / count in a range | merge sort tree / **persistent** segment tree. |
| Huge/sparse indices | **coordinate-compress** first. |
| Array size | **4n** recursive, **2n** iterative. |
| Inversions / smaller-after-self | segment tree / BIT over compressed values. |
| Lazy correctness | **push down before descending**, re-merge after. |

**Golden rules:**
1. Segment tree = **O(log n) range query AND update** — the dynamic prefix sum.
2. The merge must be **associative**; "outside" returns the operation's **identity**.
3. **Lazy propagation** gives **range updates** in O(log n) — push down before you descend.
4. Size the array **4n** (recursive) / **2n** (iterative); coordinate-compress sparse domains.
5. **Static → prefix sums; sum-only → Fenwick; min/max/gcd or range updates → segment tree.**

---

*End of Topic 15 — Segment Trees. Type `CONTINUE` for Topic 16 — Fenwick Trees (Binary Indexed Trees): the elegant low-bit trick that gives O(log n) prefix-sum query + point update in just `n` space and a few lines of code.*
