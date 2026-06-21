# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01 | Big-O Analysis | ✅ done |
| 02 | Recursion | ✅ done |
| **03** | **Arrays** | ✅ **this file** |
| 04 | Strings | ⬜ next (type `CONTINUE`) |
| 05 | Hashing | ⬜ |
| 06–37 | … (Linked Lists → Mathematical Algorithms) | ⬜ |

---

# Topic 03 — Arrays

> The most fundamental data structure — a block of **contiguous memory** giving **O(1) random access**. Arrays are the bedrock the rest of the handbook is built on: heaps, hash tables, stacks/queues, strings, matrices, and DP tables are all arrays underneath. They're also the gateway to the great array techniques — **prefix sums, sliding window, two pointers, and binary search**.

---

## 1. What Is It?

### Formal definition
An **array** is a collection of elements stored in **contiguous memory locations**, where each element is identified by an **index** (usually 0-based). Because the cells are adjacent and (in a true array) **uniform in size**, the address of any element is computed by arithmetic — giving **constant-time access** to any position.

> `address(A[i]) = base_address + i × element_size`

- **Static array:** fixed capacity chosen at creation (C arrays, Java `int[]`).
- **Dynamic array:** grows/shrinks automatically by reallocating (Python `list`, C++ `vector`, Java `ArrayList`).

### Intuition
Think of a **single long shelf with numbered, equal-width slots**. To reach slot 7 you don't walk past slots 0–6 — you compute "start + 7 widths" and step directly there. That direct-address jump is what "O(1) random access" means, and it's the array's superpower.

### Real-world analogy
- **A street of identical houses** numbered 0, 1, 2, … — knowing the first house's address and the house width, you can locate house #50 instantly without visiting the others.
- **An egg carton** — fixed slots, each holds one egg, you point straight at slot 9.
- **Theatre seats** in a row — "Row A, Seat 12" maps to one exact spot.

### Why it exists
1. **Constant-time indexed access** — the single most useful property in computing; nothing else gives it as cheaply.
2. **Cache efficiency** — contiguous storage means CPU caches load neighbors together, so sequential scans fly (see §2.3). This is why arrays often *beat* asymptotically-equal structures in the real world.
3. **The substrate for everything** — most other data structures are implemented *on top of* arrays.
4. **Simplicity & memory compactness** — minimal per-element overhead (in true/typed arrays).

---

## 2. Core Theory

### 2.1 Memory layout & address arithmetic
Elements sit back-to-back in memory. With a known `base_address` and fixed `element_size`, element `i` is found by one multiply-and-add:
```
address(A[i]) = base_address + i × element_size
```
No loop, no scan — **Θ(1)** regardless of `i` or array length. This is the mathematical heart of why arrays exist.

### 2.2 The fundamental trade-off (the array's personality)
- **Access/update by index: O(1)** — instant, via the formula above.
- **Insert/delete in the middle or front: O(n)** — to keep cells contiguous, every later element must **shift** by one. There are no "gaps."
- **Search (unsorted): O(n)** — you must scan.

Arrays optimize **reads at known positions** at the cost of **structural edits**. (Linked lists, Topic 06, make the opposite trade.)

### 2.3 Cache locality — why arrays are *fast*, not just *cheap in Big-O*
CPUs read memory in **cache lines** (e.g., 64 bytes), pulling in an element *and its neighbors*. Because array elements are contiguous, a sequential scan gets most of its data from fast cache (**spatial locality**), causing far fewer slow main-memory fetches than a pointer-chasing structure whose nodes are scattered. **Two structures with identical O(n) traversal can differ by 10×+ in wall-clock time** — the array wins. This is the "write better code" insight that Big-O alone hides.

### 2.4 Static vs dynamic arrays
- **Static:** capacity fixed forever; overflow is your problem. Zero resize cost, maximal predictability.
- **Dynamic:** maintains a `(size, capacity)` pair; when `size == capacity`, it allocates a **bigger** block, **copies** everything over, and frees the old one. The trick that makes this cheap is **geometric growth** (see §2.5).

### 2.5 Dynamic-array resizing & amortized O(1) append
When full, a dynamic array **doubles** its capacity. A single append that triggers a resize is O(n) (it copies everything), but resizes are **rare and geometrically spaced**, so the cost *averaged over a sequence* of appends is **O(1) amortized** (proof in §11.2). 

> ⚠️ The growth factor must be **multiplicative** (×2, ×1.5, …), not additive (+k). Additive growth makes append **O(n) amortized** — quadratic over `n` appends (§11.3). Multiplicative growth is the whole game.

### 2.6 Python-specific: a `list` is an array of **pointers**
A CPython `list` is a dynamic array, but it does **not** store values inline — it stores **pointers (object references)** to PyObjects that live elsewhere on the heap. That's why:
- a list can hold **mixed types** (`[1, "hi", 3.5]`) — every slot is just a reference;
- lists use **more memory** and have **worse cache behavior** than C/`numpy` arrays of raw values;
- CPython **over-allocates** on growth (so not every append reallocates), using a modest growth factor (~1.125×, the sequence 0, 4, 8, 16, 25, 35, 46, 58, …) — geometric enough to keep append amortized O(1).

For **true contiguous, typed, cache-friendly** arrays in Python, use the `array` module (homogeneous primitives) or, for numeric work, **NumPy** `ndarray`.

### 2.7 Multidimensional arrays & row-major order
A 2-D array is logically a grid but physically a 1-D block. In **row-major** order (C, NumPy default) entire rows are stored consecutively:
```
M[i][j] lives at offset  (i × num_cols + j) × element_size
```
(Column-major — Fortran/MATLAB — stores columns consecutively instead.) The order you iterate matters: traversing in storage order maximizes cache hits.

---

## 3. Visual Understanding

### 3.1 Indexing via address arithmetic
```
Index:      0      1      2      3      4
         ┌──────┬──────┬──────┬──────┬──────┐
Value:   │  17  │  42  │   9  │  33  │   6  │
         └──────┴──────┴──────┴──────┴──────┘
Address: 1000   1004   1008   1012   1016        (4 bytes each)

A[3]  →  base + 3×4  =  1000 + 12  =  1012   ← direct jump, O(1)
```

### 3.2 Insertion forces a shift → O(n)
```
insert 99 at index 2 of [17, 42, 9, 33, 6]:

         shift everything from index 2 right by one slot
              ┌──────────────────────────┐
[17][42][ 9 ][33][ 6 ][  ]   →   [17][42][  ][ 9 ][33][ 6 ]
            └────────────────────────────────┘
then write 99:             →   [17][42][99][ 9 ][33][ 6 ]
                                         ▲ n−i elements moved → O(n)
```

### 3.3 Deletion also shifts → O(n)
```
delete index 1 of [17, 42, 9, 33, 6]:
[17][42][ 9][33][ 6]   →   [17][ 9][33][ 6][ _ ]
       └───left shift fills the hole───┘   → O(n)
```

### 3.4 Dynamic array doubling
```
append repeatedly; double when full (copies marked ✱):

cap=1  [a]                                    full
cap=2  [a][b]                  ✱ copy a        full
cap=4  [a][b][c][d]            ✱ copy a,b      full
cap=8  [a][b][c][d][e][f][g][h]✱ copy a..d     full
...
total copies over n appends: 1+2+4+…+n  <  2n   →  amortized O(1)
```

### 3.5 2-D array, row-major flattening
```
Logical 3×4 matrix          Physical contiguous memory (row-major)
┌──────────────┐            ┌────────────────────────────────────┐
│ a  b  c  d   │  row 0     │ a b c d │ e f g h │ i j k l │
│ e  f  g  h   │  row 1     └─ row0 ──┴─ row1 ──┴─ row2 ──┘
│ i  j  k  l   │  row 2      M[i][j] at offset  i×4 + j
└──────────────┘            (M[2][1] = j  → offset 2×4+1 = 9)
```

---

## 4. Python Implementation

### 4.1 Beginner — the Python `list` (your everyday array)

```python
arr = [17, 42, 9, 33, 6]

arr[2]            # O(1)  access            → 9
arr[2] = 99       # O(1)  update            → [17, 42, 99, 33, 6]
arr.append(7)     # O(1)* amortized append  → [..., 6, 7]
arr.pop()         # O(1)  remove from end   → 7
arr.insert(0, 5)  # O(n)  insert at front   (shifts everything!)
arr.pop(0)        # O(n)  remove from front (shifts everything!)
len(arr)          # O(1)  size is stored, not counted
9 in arr          # O(n)  membership = linear scan
arr[1:4]          # O(k)  slice → a COPY of k elements

# Idiomatic traversal
for x in arr: ...                 # value
for i, x in enumerate(arr): ...   # index + value (don't use range(len))
for a, b in zip(arr, other): ...  # parallel
```

### 4.2 Interview — implement a dynamic array **from scratch** (the classic)

Builds `append`, `insert`, `remove` on a raw fixed-size array (via `ctypes`), making the resize logic explicit. This is the canonical Goodrich-style exercise interviewers love.

```python
import ctypes

class DynamicArray:
    """A simplified Python list, to expose the O(1)-amortized resize trick."""

    def __init__(self):
        self._n = 0                       # number of elements stored
        self._capacity = 1                # slots currently allocated
        self._A = self._make_array(self._capacity)

    def __len__(self):
        return self._n                    # O(1): size is tracked, not counted

    def __getitem__(self, k):
        if not 0 <= k < self._n:
            raise IndexError('invalid index')
        return self._A[k]                 # O(1): direct slot access

    def append(self, obj):
        if self._n == self._capacity:     # no room left...
            self._resize(2 * self._capacity)   # ...so DOUBLE capacity
        self._A[self._n] = obj
        self._n += 1                      # amortized O(1)

    def _resize(self, c):                 # O(n): the expensive (rare) step
        B = self._make_array(c)           # bigger block
        for k in range(self._n):
            B[k] = self._A[k]             # copy everything over
        self._A = B
        self._capacity = c

    def _make_array(self, c):
        return (c * ctypes.py_object)()   # low-level fixed-size array of c refs

    def insert(self, k, value):           # O(n): shift to make a gap
        if self._n == self._capacity:
            self._resize(2 * self._capacity)
        for j in range(self._n, k, -1):   # walk right→left, shifting up
            self._A[j] = self._A[j - 1]
        self._A[k] = value
        self._n += 1

    def remove(self, value):              # O(n): find, then shift to close gap
        for k in range(self._n):
            if self._A[k] == value:
                for j in range(k, self._n - 1):
                    self._A[j] = self._A[j + 1]
                self._A[self._n - 1] = None   # help GC
                self._n -= 1
                return
        raise ValueError('value not found')
```
**Why each piece matters:** `_n` vs `_capacity` is the size/capacity split every dynamic array keeps; `append` checks fullness *before* writing and doubles; `_resize` is the only O(n) operation and runs rarely; `insert`/`remove` show the **shift** that makes positional edits O(n).

### 4.3 Optimized — typed/contiguous arrays for speed & memory

```python
# (a) `array` module: homogeneous primitives, true contiguous storage, compact
from array import array
nums = array('i', [1, 2, 3])      # 'i' = C int; ~4 bytes each, no per-object overhead

# (b) NumPy: contiguous typed n-D arrays + vectorized (C-speed) operations
import numpy as np
a = np.array([1, 2, 3, 4], dtype=np.int64)
a * 2                              # vectorized, runs in C → far faster than a Python loop
grid = np.zeros((3, 4), dtype=int)   # real 2-D contiguous array, row-major
grid[2, 1] = 5                       # native 2-D indexing
```

### 4.4 Python tricks & gotchas (high-frequency interview material)

| Pattern / pitfall | Note |
|---|---|
| `[0] * n` | fast way to make a length-`n` array of a value |
| **`[[0] * c] * r`** ⚠️ | **BUG:** makes `r` references to the **same** inner list — editing one row edits all. Use `[[0] * c for _ in range(r)]`. |
| `a[::-1]` | reverse (creates a copy); `a.reverse()` reverses **in place** |
| `a[start:stop:step]` | slicing **copies**; a slice inside a loop can hide O(n²) |
| `enumerate`, `zip` | idiomatic indexed/parallel iteration — avoid `range(len(a))` |
| list comprehension | `[f(x) for x in a if cond]` — faster & clearer than manual loops |
| `b = a` vs `b = a[:]` / `a.copy()` | `b = a` aliases the same list; slice/`copy()` makes a **shallow** copy; `copy.deepcopy` for nested |
| mutable default arg `def f(x, acc=[])` ⚠️ | the list is shared across calls — use `acc=None; if acc is None: acc=[]` |
| modifying a list **while iterating** it ⚠️ | skips/duplicates elements — iterate a copy or build a new list |
| `del a[i]`, `a.pop(i)` | both O(n) for non-end `i` (shifting) |

> **The two bugs that bite everyone:** `[[0]*c]*r` (aliased rows) and string/`pop(0)` quadratics. Internalize both.

---

## 5. Complexity Analysis

| Operation | Best | Average | Worst | Space | Why |
|---|---|---|---|---|---|
| Access `A[i]` / update `A[i]=x` | Θ(1) | Θ(1) | Θ(1) | O(1) | address arithmetic — no scan |
| Append (dynamic) | Θ(1) | **Θ(1) amortized** | Θ(n) (resize) | O(1) amort. | geometric doubling (§11.2) |
| Pop from **end** | Θ(1) | Θ(1) | Θ(1) | O(1) | just decrement size |
| Insert at **front/middle** | Θ(n) | Θ(n) | Θ(n) | O(1) | shift `n−i` elements right |
| Delete at **front/middle** | Θ(n) | Θ(n) | Θ(n) | O(1) | shift `n−i` elements left |
| Search, **unsorted** | Θ(1) | Θ(n) | Θ(n) | O(1) | linear scan |
| Search, **sorted** (binary) | Θ(1) | Θ(log n) | Θ(log n) | O(1) | halving (Topic 31) |
| Membership `x in A` (list) | Θ(1) | Θ(n) | Θ(n) | O(1) | linear scan |
| Slice `A[a:b]` (size k) | Θ(k) | Θ(k) | Θ(k) | O(k) | copies k elements |
| `min` / `max` / `sum` | Θ(n) | Θ(n) | Θ(n) | O(1) | one full pass |
| Reverse / iterate | Θ(n) | Θ(n) | Θ(n) | O(1)* | touch each once (`a[::-1]` is O(n) space) |

**Why the asymmetry?** Reads at a known index are pure arithmetic → O(1). Structural edits must **preserve contiguity** → shifting → O(n). The "amortized O(1)" of append is the one subtle entry — a single append can be O(n), but a *run* of appends averages O(1) because resizes are geometrically rare.

---

## 6. Dry Runs

### 6.1 Append triggering a resize (start empty, append a,b,c,d,e)

```
append a: n=0,cap=1 → fits  → A=[a]                         n=1
append b: n=1,cap=1 → FULL  → resize→2 (copy a) → A=[a,_]   → A=[a,b]   n=2  ✱1 copy
append c: n=2,cap=2 → FULL  → resize→4 (copy a,b)            → A=[a,b,c,_] n=3 ✱2 copies
append d: n=3,cap=4 → fits  → A=[a,b,c,d]                    n=4
append e: n=4,cap=4 → FULL  → resize→8 (copy a,b,c,d)        → A=[a,b,c,d,e,_,_,_] n=5 ✱4 copies
```
Total element-copies = 1+2+4 = 7 for 5 appends; over `n` appends it stays `< 2n` → **amortized O(1)** per append, even though the b-, c-, and e-appends were individually O(n).

### 6.2 Insertion shift (`insert(1, 99)` into `[10, 20, 30, 40]`)

```
start:        [10][20][30][40][ _ ]      n=4
shift j=4←3:  [10][20][30][40][40]
shift j=3←2:  [10][20][30][30][40]
shift j=2←1:  [10][20][20][30][40]
write k=1:    [10][99][20][30][40]       n=5     (3 shifts = n−k → O(n))
```

### 6.3 Two-pointer in-place reversal (`[1,2,3,4,5]`)

```
i→ ←j
[1, 2, 3, 4, 5]   swap(i=0,j=4) → [5, 2, 3, 4, 1]
   i→     ←j
[5, 2, 3, 4, 1]   swap(i=1,j=3) → [5, 4, 3, 2, 1]
      i,j (meet)
stop when i ≥ j   → reversed in O(n) time, O(1) space (no copy)
```

---

## 7. Patterns Recognition

### 7.1 When an array is the right tool
- You need **fast random access by index/position**.
- Data is **ordered/sequential** and the size is roughly known.
- You'll do many **reads** and few middle insertions/deletions.
- You need a **contiguous numeric buffer** for math/vectorization (→ NumPy).

### 7.2 The four great array techniques (and their trigger words)

| Technique | Trigger words / clues | Turns | Topic |
|---|---|---|---|
| **Prefix sums** | "sum of subarray", "range sum", "running total", many range queries | O(n) per query → **O(1)** after O(n) build | (Connections) |
| **Sliding window** | "contiguous subarray/substring", "window of size k", "longest/shortest such that…" | O(n²) → **O(n)** | 29 |
| **Two pointers** | "sorted array", "pair/triplet that sums to…", "in-place", "remove duplicates", "merge" | O(n²) → **O(n)** | 30 |
| **Binary search** | "sorted", "find/insert position", "kth", "minimum X that works" | O(n) → **O(log n)** | 31 |

### 7.3 Keywords & hidden clues
- "**contiguous** subarray / substring" → sliding window or prefix sums (**not** subsequence — that's DP).
- "**in-place**, O(1) extra space" → two pointers / swapping; **no** new array.
- "**sorted** array" → binary search or two pointers.
- "**kth** largest/smallest" → heap (Topic 10) or quickselect, not full sort.
- "range **sum/min/max** queries, many of them" → prefix sums / segment tree (Topic 15).
- "rotate / cyclic shift" → reversal trick or modular indexing.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Array vs linked list — when each?"** → array for indexed access & cache-friendly scans; linked list for O(1) insert/delete at a known node and unknown/uneven size (Topic 06).
- **"Why is `list.insert(0, x)` slow?"** → it shifts all `n` elements right → O(n); use `collections.deque` for O(1) front ops.
- **"What's the complexity of `append`?"** → **amortized O(1)** (occasional O(n) resize); explain doubling.
- **"Do it in-place / O(1) space."** → swap/overwrite with two pointers instead of allocating.

### 8.2 Follow-up questions to anticipate
- "Can you avoid the extra array?" → in-place two-pointer rewrite.
- "What if the array is sorted?" → drop to O(log n) (binary search) or O(n) (two pointers).
- "Many queries on the same array?" → **precompute** (prefix sums) so each query is O(1).
- "How does the dynamic array grow, and why double?" → amortized analysis (§11.2–11.3).

### 8.3 Edge cases to handle proactively
- **Empty array** (`n = 0`) and **single element** (`n = 1`).
- **All elements equal** / **already sorted** / **reverse sorted**.
- **Negative numbers, zeros, duplicates** (matters for sum/window/two-pointer logic).
- **Index bounds** — first/last index, off-by-one in loops and slices.
- **Integer overflow** — irrelevant in Python (arbitrary precision) but mention it for C++/Java answers.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| `[[0]*c]*r` aliases rows ⚠️ | `[[0]*c for _ in range(r)]` |
| Off-by-one in loop/slice bounds | be explicit: `range(len)` vs `range(len-1)`; `a[i:j]` excludes `j` |
| Modifying a list **while iterating** it | iterate a copy `for x in a[:]` or build a new list |
| `b = a` then mutating `b` | that's the **same** list; use `a[:]` / `a.copy()` (shallow) or `deepcopy` (nested) |
| Mutable default arg `def f(x, acc=[])` | use `acc=None; acc = acc or []` |
| Using `list.pop(0)` / `insert(0)` in a loop | O(n²); use `deque` (Topic 09) |
| Building a string with `+=` over a list of chars | O(n²); use `''.join(list)` |
| Assuming `x in list` is O(1) | it's O(n); use a `set`/`dict` for O(1) membership (Topic 05) |
| Forgetting slices **copy** | a slice in a loop can be hidden O(n²) |

### 8.5 Phrases that score points
- "`append` is **amortized O(1)** thanks to geometric resizing; a single resize is O(n) but they're rare."
- "I'll do this **in-place with two pointers** for O(1) extra space."
- "Since the array's **sorted**, I can binary-search to O(log n)."
- "Many range-sum queries → I'll **precompute prefix sums** so each query is O(1)."

---

## 9. Variations

### 9.1 Static vs dynamic — trade-offs

| | Static array | Dynamic array |
|---|---|---|
| Capacity | fixed at creation | grows/shrinks automatically |
| Resize cost | none | O(n) on resize, **amortized O(1)** append |
| Memory | exact | over-allocated (some slack) |
| Use when | size known & fixed | size unknown/variable (Python's default) |

### 9.2 Multidimensional & jagged arrays
- **2-D / n-D:** grids, matrices, DP tables; row-major flattening (§2.7). In Python use nested lists or NumPy.
- **Jagged (ragged) arrays:** rows of different lengths (`[[1], [2,3], [4,5,6]]`) — natural in Python lists, impossible in a rectangular NumPy array.

### 9.3 Circular array / ring buffer
Indices wrap with modular arithmetic: `next = (i + 1) % capacity`. Enables **O(1)** enqueue/dequeue at both logical ends without shifting — the backbone of array-based queues/deques (Topics 08, 09) and fixed-size streaming buffers.

### 9.4 Sparse arrays
When most entries are a default (e.g., 0), store only the non-defaults in a `dict {index: value}` to save space — trading O(1) dense access for O(1)-average hashed access and big memory wins.

### 9.5 `list` vs `array` module vs NumPy — pick the right one

| | `list` | `array` module | NumPy `ndarray` |
|---|---|---|---|
| Element types | any (mixed) | one primitive | one dtype |
| Storage | pointers (boxed) | contiguous raw | contiguous raw |
| Speed (numeric) | slow (Python loop) | compact, still loops | **vectorized C-speed** |
| Best for | general purpose | memory-tight primitives | math, matrices, ML |

---

## 10. Connections

```
ARRAYS (Topic 03)  ── contiguous memory, O(1) indexed access ──┐
   │                                                            │
   ├── THE FOUR TECHNIQUES:                                     │
   │     → Prefix Sums      (range queries → O(1))              │
   │     → Sliding Window   (Topic 29; contiguous → O(n))       │
   │     → Two Pointers     (Topic 30; sorted/in-place → O(n))  │
   │     → Binary Search    (Topic 31; sorted → O(log n))       │
   │                                                            │
   ├── arrays UNDERLIE other structures:                        │
   │     Strings (04) = arrays of characters                    │
   │     Hash tables (05) = array of buckets                    │
   │     Stacks (07) / Queues (08) / Deques (09) = array-backed │
   │     Heaps (10) = array as an implicit complete binary tree │
   │     Graphs: adjacency MATRIX = 2-D array                   │
   │     DP (24): the DP TABLE is an array / 2-D array          │
   │                                                            │
   └── amortized resizing ── ties to Big-O (01) & the dynamic-array
                              append proof; recursion (02) often
                              fills/reads arrays (memo tables).
```

**Mantra:** *See an array problem? Ask in order: is it sorted (→ binary search / two pointers)? is it about a contiguous range (→ window / prefix sums)? must it be in-place (→ swap with pointers)?*

---

## 11. Mathematical Foundation

### 11.1 Address arithmetic (1-D and 2-D)
- **1-D:** `addr(A[i]) = base + i × size` — one multiply, one add → O(1).
- **2-D row-major:** `addr(M[i][j]) = base + (i × num_cols + j) × size`. The flattening map `(i, j) → i × num_cols + j` is a bijection between grid coordinates and linear offsets — the same formula used to store matrices and DP tables in a flat buffer.

### 11.2 Why append is amortized O(1) (geometric/doubling proof)
Do `n` appends starting from capacity 1, doubling when full. Resizes occur at sizes `1, 2, 4, …, 2^k ≤ n`, each copying that many elements. Total copy work:
```
1 + 2 + 4 + … + 2^k  =  2^(k+1) − 1  <  2n        (geometric series)
```
Add the `n` cheap writes: total ≈ `n + 2n = 3n = O(n)` for `n` appends → **O(1) amortized** per append. (See Topic 01 §9.1 for the accounting/potential proofs of the same fact.)

### 11.3 Why **doubling**, not **+k growth**
If you instead grow by a fixed `+k` each time, resizes happen at sizes `k, 2k, 3k, …, n`, copying:
```
k + 2k + 3k + … + n  ≈  (1/k) · (n²/2)  =  O(n²)   (arithmetic series)
```
→ **O(n) amortized** per append (quadratic total). The geometric series **converges to a constant multiple of n**; the arithmetic series blows up to `n²`. *That* is why every real dynamic array multiplies its capacity.

### 11.4 Geometric series facts you'll reuse
- `1 + 2 + 4 + … + 2^k = 2^(k+1) − 1` (doubling cost).
- `1 + ½ + ¼ + … < 2` (a *shrinking* geometric series sums to a constant — why "halving work" totals O(n), used in heap-build and many divide-and-conquer arguments).

### 11.5 Counting & indexing identities
- An array of length `n` has valid indices `0 … n−1` (n positions); off-by-one bugs come from confusing `n` (count) with `n−1` (last index).
- Number of pairs `(i, j)` with `i < j` is `C(n,2) = n(n−1)/2 = Θ(n²)` — the cost of the brute-force "all pairs" loop that two-pointer/hashing techniques exist to avoid.

---

## 12. Problem-Solving Framework

```
STEP 1 — CLASSIFY THE ARRAY PROBLEM
   Sorted or unsorted? Contiguous-range question or arbitrary subset?
   In-place required? Single query or many queries?

STEP 2 — READ CONSTRAINTS → SET THE BUDGET   (Topic 01 §7)
   n ≤ 1e5–1e6 ⇒ aim O(n) or O(n log n); n ≤ 1e3 ⇒ O(n²) tolerable.

STEP 3 — MATCH TO A TECHNIQUE
   sorted          → binary search / two pointers
   contiguous range→ sliding window / prefix sums
   many range sums → precompute prefix sums (each query O(1))
   in-place edit   → two pointers / swapping (no new array)
   else            → hashing (Topic 05) to drop an O(n²) scan to O(n)

STEP 4 — HANDLE EDGES & WRITE
   Empty / single / all-equal / sorted / duplicates / index bounds.
   Avoid the traps: aliased rows, slicing-in-loops, pop(0), in list.

STEP 5 — VERIFY COMPLEXITY
   Re-derive time AND space; confirm appends are amortized O(1),
   slices/membership aren't hiding an extra O(n). State worst case.
```

---

## 13. Practice Problems

### Easy
1. **Two Sum.** *Why here:* the bridge from O(n²) brute force to a one-pass **hash map** O(n). *Key insight:* store complements as you scan.
2. **Best Time to Buy and Sell Stock.** *Why here:* single-pass running-minimum. *Key insight:* track min-so-far; update best profit.
3. **Remove Duplicates from Sorted Array (in-place).** *Why here:* introduces **two pointers** & O(1)-space edits. *Key insight:* a slow write-pointer trails a fast read-pointer.
4. **Running Sum / Find Pivot Index.** *Why here:* the **prefix-sum** primitive. *Key insight:* `prefix[i]` answers range sums in O(1).

### Medium
5. **Maximum Subarray (Kadane's).** *Why here:* O(n²) → O(n) via a running best. *Key insight:* extend or restart the current subarray. (Recurrence ties to Topic 24.)
6. **Product of Array Except Self.** *Why here:* **prefix × suffix** products with no division, O(1) extra space. *Key insight:* two sweeps (left products, then right).
7. **Container With Most Water / 3Sum.** *Why here:* the canonical **two-pointer on a sorted array** problems. *Key insight:* move the pointer that can improve the answer; skip duplicates.
8. **Rotate Array by k / Rotate Image (matrix).** *Why here:* in-place index manipulation and the **reversal trick** (`reverse all, reverse parts`). *Key insight:* `rotate = three reversals`; matrix rotate = transpose + reverse rows.
9. **Merge Intervals / Insert Interval.** *Why here:* sort-then-scan, a workhorse pattern. *Key insight:* sort by start, merge overlaps in one pass.
10. **Set Matrix Zeroes (in-place).** *Why here:* clever O(1)-space use of the first row/column as markers. *Key insight:* encode "zero this row/col" into the matrix itself.

### Hard
11. **Trapping Rain Water.** *Why here:* multiple valid approaches — prefix max arrays O(n) space → **two pointers** O(1) space. *Key insight:* water at `i` = `min(maxLeft, maxRight) − height[i]`.
12. **Sliding Window Maximum.** *Why here:* O(n·k) → **O(n)** with a monotonic deque (forward ref Topic 33). *Key insight:* keep indices in decreasing-value order; pop from the front when out of window.
13. **First Missing Positive (O(n) time, O(1) space).** *Why here:* the array *is* the hash table — index-as-key placement. *Key insight:* put value `v` at index `v−1` (cyclic sort), then scan for the first mismatch.

**Difficulty progression:** Easy = single-pass scans & the hash-map / two-pointer / prefix-sum primitives → Medium = combine two sweeps or sort-then-scan; in-place index tricks → Hard = O(1)-space reformulations and using the array itself as auxiliary storage.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Array = **contiguous memory** → `addr = base + i×size` → **O(1) indexed access**.
- **Edits shift elements:** insert/delete at front/middle = **O(n)**; at the **end** = O(1).
- **Append is amortized O(1)** because dynamic arrays **double** (geometric) capacity.
- **Python `list` = array of pointers** (mixed types, boxed); use `array`/NumPy for typed contiguous speed.
- Four techniques: **prefix sums, sliding window, two pointers, binary search**.

### ⏳ 5-Minute Revision
- **O(1):** access/update/append(amortized)/pop-end. **O(n):** insert/delete middle, search-unsorted, `x in list`, slice, min/max/sum. **O(log n):** binary search on sorted.
- **Cache locality:** contiguous storage ⇒ arrays often beat equal-Big-O pointer structures in wall-clock.
- **Amortized append proof:** copies `1+2+4+…+n < 2n` ⇒ O(1)/append. **Double, not +k** (else `O(n²)` total).
- **2-D row-major:** `M[i][j] → i×cols + j`. Iterate in storage order for cache hits.
- **Top traps:** `[[0]*c]*r` aliases rows (use a comprehension); slicing copies; `pop(0)`/`insert(0)` are O(n) (use `deque`); don't mutate while iterating; `b=a` aliases.
- **Technique chooser:** sorted → binary search / two pointers; contiguous range → window / prefix sums; in-place → swap with pointers; unsorted lookups → hashing.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Access vs edit | "Indexed access O(1); middle insert/delete O(n) due to shifting." |
| `append` cost | "Amortized O(1) — geometric doubling; rare O(n) resize." |
| "O(1) extra space" | Two pointers / in-place swaps, no new array. |
| Sorted input | Binary search (O(log n)) or two pointers (O(n)). |
| Many range-sum queries | Precompute **prefix sums** → O(1) per query. |
| Contiguous subarray/substring | **Sliding window** → O(n). |
| 2-D init in Python | `[[0]*c for _ in range(r)]` (never `[[0]*c]*r`). |
| Fast front insert/remove | Use `collections.deque`, not `list`. |
| Membership checks | Use `set`/`dict` (O(1)), not `x in list` (O(n)). |

**Golden rules:**
1. **Indexed read = O(1); structural edit = O(n)** (contiguity must be preserved).
2. **Append is amortized O(1)** via geometric growth (double, never +k).
3. **Python lists hold pointers** — reach for `array`/NumPy when you need typed, contiguous speed.
4. **Sorted → binary search / two pointers; contiguous range → window / prefix sums; in-place → swap.**
5. **Avoid the classics:** aliased 2-D rows, hidden slice copies, `pop(0)`/`insert(0)`, mutate-while-iterating.

---

*End of Topic 03 — Arrays. Type `CONTINUE` for Topic 04 — Strings (immutability & why `+=` is O(n²), the `''.join` fix, character encodings, slicing/anagram/palindrome patterns, and the runway toward String Algorithms in Topic 35).*
