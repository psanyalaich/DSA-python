# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| **10** | **Heaps** | ✅ **this file** |
| 11 | Trees | ⬜ next (type `CONTINUE`) |
| 12–37 | … (BST → Mathematical Algorithms) | ⬜ |

---

# Topic 10 — Heaps

> The **priority queue** made efficient. A heap keeps a collection *partially* ordered so the **minimum (or maximum) is always at the root** — peek in **O(1)**, insert/extract in **O(log n)**, and *build from scratch in O(n)*. The magic is that a heap is a **complete binary tree stored in a plain array** with no pointers. Heaps are the engine behind **top-K**, **merge-K-sorted**, the **streaming median** (two heaps), **heapsort**, and the shortest-path/MST algorithms **Dijkstra (22)** and **Prim (23)**.

---

## 1. What Is It?

### Formal definition
A **(binary) heap** is a **complete binary tree** that satisfies the **heap property**:
- **Min-heap:** every node's value ≤ its children's values ⇒ the **root is the global minimum**.
- **Max-heap:** every node's value ≥ its children's values ⇒ the **root is the global maximum**.

It is the standard implementation of a **priority queue** — a collection where you repeatedly remove the highest- (or lowest-) priority element.

### Intuition
A heap is **partially ordered**, not fully sorted. The only guarantee is along **root-to-leaf paths** (each parent beats its children); **siblings have no ordering relationship**, and scanning the array left-to-right is *not* sorted. That weaker promise is exactly enough to keep the extremum at the root cheaply, while costing far less to maintain than a fully sorted structure.

### Real-world analogy
- **ER triage:** patients are seen by *severity*, not arrival order — the most critical is always next, even if they just walked in.
- **A "what's most urgent?" to-do list** that always surfaces the top-priority task while you keep adding new ones.
- **A tournament bracket:** the champion (extremum) bubbles to the top through pairwise comparisons.

### Why it exists
1. **O(1) access to the min/max** plus **O(log n)** insert/remove — the most efficient way to repeatedly serve the extreme element while the set changes.
2. **A full sort is overkill** when you only ever need the current best — a heap maintains *just enough* order.
3. **It's the priority-queue primitive** behind greedy algorithms (Dijkstra, Prim, Huffman) and online problems (top-K, median of a stream, task scheduling).
4. **Compact & pointer-free** — the complete-tree shape lets it live in an array, so it's cache-friendly and simple.

---

## 2. Core Theory

### 2.1 Complete binary tree → an array (the key trick)
A **complete binary tree** has every level full except possibly the last, which is filled **left to right**. This rigid shape means you can store it in a flat array by reading **level by level**, and compute parent/child positions with **arithmetic instead of pointers**:

For a node at **0-based** index `i`:
```
parent(i) = (i - 1) // 2
left(i)   = 2*i + 1
right(i)  = 2*i + 2
```
(1-based variant: `parent = i//2`, `left = 2i`, `right = 2i+1`.)

No `Node` objects, no `left`/`right` pointers — just an array and three formulas. This compactness and cache-friendliness is a big reason heaps are fast in practice.

### 2.2 The heap property is a *partial* order
In a min-heap, `parent ≤ both children`, transitively making the root the minimum. But the structure says **nothing about left vs right siblings**, and the array is **not sorted**. Consequence: a heap can give you the extremum instantly, but **searching for an arbitrary value is O(n)** (you must scan), and you **cannot iterate in sorted order** without repeatedly extracting the root (which dismantles the heap). If you need ordered queries, use a BST (Topic 12) instead.

### 2.3 The two engine operations (both O(log n) = tree height)
- **sift-up** (bubble-up / percolate-up) — used after **insert**: append the new value at the end (next array slot), then **swap it with its parent** while it violates the heap property, climbing up. Stops in ≤ height = O(log n) swaps.
- **sift-down** (bubble-down / percolate-down / heapify-down) — used after **extract-min**: move the **last** element to the root, then **swap it with its smaller child** while it violates the property, sinking down. Also O(log n).

### 2.4 The standard operations

| Operation | How | Cost |
|---|---|---|
| `peek()` | read index 0 | **O(1)** |
| `push(x)` | append, then **sift-up** | **O(log n)** |
| `pop()` (extract-min) | swap root↔last, remove last, **sift-down** root | **O(log n)** |
| `heapify(arr)` | sift-down from the last internal node up to the root | **O(n)** (§2.5) |

### 2.5 build-heap (heapify) is O(n), not O(n log n)
A surprising and frequently-tested fact: you can turn an arbitrary array into a heap in **O(n)** by calling **sift-down** on every internal node, from the **last internal node (`n//2 − 1`) up to the root**. Inserting one-by-one would be O(n log n); the bottom-up heapify is **O(n)** because **most nodes are near the bottom and do almost no sift-down work** (half are leaves doing zero). The proof is the classic series `n · Σ h/2ʰ = 2n = O(n)` (§11.3).

### 2.6 The height is log n (so the heap is balanced)
A complete binary tree of `n` nodes has height `⌊log₂ n⌋`, with roughly `n/2` leaves and `n/2` internal nodes. Because it's always (nearly) perfectly balanced *by construction* — no rotations needed, unlike a BST — every sift is bounded by `O(log n)`.

---

## 3. Visual Understanding

### 3.1 A min-heap as a tree *and* as an array
```
   TREE                          ARRAY (level order)
        1                        index:  0   1   2   3   4   5
       / \                              [ 1,  3,  2,  7,  4,  5 ]
      3   2
     / \  /        parent(i) = (i-1)//2 ;  left = 2i+1 ;  right = 2i+2
    7  4 5
node 0 (1) → children idx 1 (3), idx 2 (2)
node 1 (3) → children idx 3 (7), idx 4 (4)
Heap property: every parent ≤ its children ⇒ root = global MIN.
⚠ siblings unordered (3 vs 2); the array is NOT sorted.
```

### 3.2 sift-up — inserting `0` into `[1, 3, 2, 7, 4, 5]`
```
append 0 at index 6:          [1, 3, 2, 7, 4, 5, 0]
i=6 (0), parent idx2 (2): 0<2 → swap → [1, 3, 0, 7, 4, 5, 2]
i=2 (0), parent idx0 (1): 0<1 → swap → [0, 3, 1, 7, 4, 5, 2]
i=0 → stop (at root).  0 climbed to the top in O(log n) swaps.
```

### 3.3 sift-down — extract-min from `[1, 3, 2, 7, 4, 5]`
```
root = 1 (the min).  swap root↔last → [5, 3, 2, 7, 4, 1];  pop last (1) → [5, 3, 2, 7, 4]
i=0 (5): children 3(idx1), 2(idx2) → smaller is 2 → swap → [2, 3, 5, 7, 4]
i=2 (5): children idx5,6 out of range → stop
return 1.  Heap restored in O(log n).
```

### 3.4 build-heap (O(n)) — heapify `[4, 10, 3, 5, 1]`
```
n=5 ; last internal node index = 5//2 − 1 = 1 ; sift-down from i=1 down to i=0
i=1 (10): children 5(idx3), 1(idx4) → min 1 → swap → [4, 1, 3, 5, 10]
i=0 (4) : children 1(idx1), 3(idx2) → min 1 → swap → [1, 4, 3, 5, 10]
          i=1 (4): children 5(idx3),10(idx4) → 4 smallest → stop
result min-heap: [1, 4, 3, 5, 10]   (built in O(n))
```

### 3.5 Why heapify is O(n) (work is bottom-heavy)
```
height h:   #nodes ≈ n / 2^(h+1)     work/node = O(h)
leaves h=0: n/2 nodes × 0   (free!)
h=1:        n/4 nodes × 1
h=2:        n/8 nodes × 2
...
total = n · Σ h/2^(h+1) = n · ½·Σ h/2^h = n · ½·2 = O(n)
KEY: the many cheap low nodes dominate; the few expensive top nodes don't.
```

---

## 4. Python Implementation

### 4.1 Beginner — `heapq` (Python's built-in heap; **min-heap only**)

```python
import heapq

heap = []
heapq.heappush(heap, 5)        # O(log n)
heapq.heappush(heap, 1)
heapq.heappush(heap, 3)
heap[0]                         # 1  → peek the MIN, O(1)
heapq.heappop(heap)             # 1  → extract the MIN, O(log n)

nums = [5, 1, 3, 8, 2]
heapq.heapify(nums)             # O(n): nums becomes a valid min-heap in place

# MAX-heap: heapq has none — NEGATE values
mx = []
heapq.heappush(mx, -5); heapq.heappush(mx, -1)
-mx[0]                          # 5  (the max)
-heapq.heappop(mx)              # 5

# PRIORITY queue with tuples (priority, item)
pq = []
heapq.heappush(pq, (2, "task B"))
heapq.heappush(pq, (1, "task A"))
heapq.heappop(pq)               # (1, "task A")  → lowest priority number first
```

### 4.2 Interview — a binary min-heap from scratch (array + sift-up/down + O(n) heapify)

```python
class MinHeap:
    def __init__(self):
        self._h = []

    def __len__(self): return len(self._h)

    def peek(self):                         # O(1)
        if not self._h: raise IndexError("empty heap")
        return self._h[0]

    def push(self, val):                    # O(log n)
        self._h.append(val)                 # 1) add at the end
        self._sift_up(len(self._h) - 1)     # 2) bubble it up to its place

    def pop(self):                          # O(log n): remove the min (root)
        if not self._h: raise IndexError("empty heap")
        last = len(self._h) - 1
        self._h[0], self._h[last] = self._h[last], self._h[0]  # root ↔ last
        min_val = self._h.pop()             # remove old root (now at the end)
        if self._h:
            self._sift_down(0)              # sink the new root down
        return min_val

    def _sift_up(self, i):
        while i > 0:
            parent = (i - 1) // 2
            if self._h[i] >= self._h[parent]:   # heap property satisfied → stop
                break
            self._h[i], self._h[parent] = self._h[parent], self._h[i]
            i = parent

    def _sift_down(self, i):
        n = len(self._h)
        while True:
            smallest, l, r = i, 2*i + 1, 2*i + 2
            if l < n and self._h[l] < self._h[smallest]: smallest = l
            if r < n and self._h[r] < self._h[smallest]: smallest = r
            if smallest == i:                   # no smaller child → stop
                break
            self._h[i], self._h[smallest] = self._h[smallest], self._h[i]
            i = smallest

    @classmethod
    def heapify(cls, arr):                  # O(n) bottom-up build
        h = cls(); h._h = list(arr)
        for i in range(len(arr) // 2 - 1, -1, -1):   # last internal node → root
            h._sift_down(i)
        return h
```
**Why each piece:** `push` appends (keeping completeness) then sift-ups; `pop` swaps the root with the last element so completeness is preserved, removes the (now-last) min, then sift-downs the new root; `heapify` sift-downs from the last internal node upward — the **O(n)** build.

### 4.3 Optimized — the four canonical heap algorithms (with `heapq`)

```python
import heapq

# (1) Kth LARGEST / top-K largest → a MIN-heap of size k (root = kth largest)
def k_largest(nums, k):
    heap = []
    for x in nums:
        heapq.heappush(heap, x)
        if len(heap) > k:
            heapq.heappop(heap)        # drop the smallest → heap keeps the k LARGEST
    return heap                        # heap[0] is the kth largest
# O(n log k) time, O(k) space — better than sorting when k ≪ n.

# (2) Merge K sorted lists → min-heap of (value, list_idx, elem_idx)
def merge_k(lists):
    heap = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]
    heapq.heapify(heap)                # O(k)
    out = []
    while heap:
        val, i, j = heapq.heappop(heap)
        out.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(heap, (lists[i][j + 1], i, j + 1))
    return out                         # O(N log k), N = total elements

# (3) Streaming MEDIAN → TWO heaps (max-heap lower half, min-heap upper half)
class MedianFinder:
    def __init__(self):
        self.lo = []   # max-heap (store negatives) → lower half
        self.hi = []   # min-heap                  → upper half
    def add(self, num):                            # O(log n)
        heapq.heappush(self.lo, -num)                          # push to lower
        heapq.heappush(self.hi, -heapq.heappop(self.lo))       # move lower's max up
        if len(self.hi) > len(self.lo):                        # rebalance sizes (≤1 diff)
            heapq.heappush(self.lo, -heapq.heappop(self.hi))
    def median(self):                              # O(1)
        if len(self.lo) > len(self.hi):
            return -self.lo[0]                     # odd count → lower's top
        return (-self.lo[0] + self.hi[0]) / 2      # even → average of the two tops

# (4) Heapsort (using heapq) — O(n log n), not in-place here
def heapsort(arr):
    heapq.heapify(arr)                             # O(n)
    return [heapq.heappop(arr) for _ in range(len(arr))]   # n × O(log n)

# Efficient combos (one sift instead of two):
# heapq.heappushpop(heap, x)  → push x, then pop & return the min
# heapq.heapreplace(heap, x)  → pop the min (returned), then push x
# heapq.nlargest(k, it) / nsmallest(k, it)  → O(n log k)
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `heapq` is **min-heap only** ⚠️ | for a **max-heap, negate** values (push `-x`, read `-heap[0]`) |
| `heap[0]` | peek the min in O(1) (don't `heappop` just to look) |
| tuples `(priority, item)` | priority queue; **ties** compare the next tuple field → make items comparable or add a tiebreaker counter |
| `heapq.heapify(list)` | **O(n)** in-place build — cheaper than `n` pushes |
| `heappushpop` / `heapreplace` | one sift instead of two — use when you push *and* pop together |
| `nlargest`/`nsmallest(k, it)` | O(n log k); for k≈1 prefer `min`/`max`, for k≈n prefer `sorted` |
| **a heap is NOT sorted** ⚠️ | you can't iterate it in order; only the root is the extremum |
| top-K **largest** → **min**-heap of size k ⚠️ | (and top-K smallest → max-heap) — the counter-intuitive part |
| no built-in **decrease-key** ⚠️ | use **lazy deletion** (push updated entries, skip stale ones on pop) or an index map |

---

## 5. Complexity Analysis

| Operation | Time | Space | Why |
|---|---|---|---|
| `peek` min/max (`heap[0]`) | **O(1)** | — | the extremum is the root |
| `push` (insert) | **O(log n)** | — | sift-up traverses one root-to-leaf path |
| `pop` (extract-min) | **O(log n)** | — | sift-down traverses one path |
| `heapify` (build) | **O(n)** | O(1) extra | bottom-heavy work (§11.3) |
| `heappushpop` / `heapreplace` | **O(log n)** | — | a single sift |
| search arbitrary value | **O(n)** | — | partial order ⇒ must scan |
| delete arbitrary / **decrease-key** | **O(log n)** \* | — | \*needs an index map; else O(n) to *find* it |
| `nlargest`/`nsmallest(k)` | **O(n log k)** | O(k) | maintain a size-k heap over n items |
| heapsort | **O(n log n)** | O(1) in-place | O(n) build + n × O(log n) extractions |

**The key reasonings:** `peek` is O(1) because the extremum is fixed at the root. `push`/`pop` are O(log n) because each sift walks **one path of a balanced tree** (height log n). `heapify` is **O(n)** (not O(n log n)) because nodes near the bottom — the vast majority — do almost no work (proof §11.3). The notable weakness is **search/arbitrary delete**: the partial order gives no guidance, so finding a value is O(n) unless you maintain a position map (which then enables O(log n) decrease-key for Dijkstra/Prim).

**Heap vs balanced BST vs sorted array:**

| | Heap | Balanced BST (12/13) | Sorted array |
|---|---|---|---|
| find min/max | **O(1)** | O(log n) | O(1) |
| insert | O(log n) | O(log n) | O(n) |
| delete min/max | O(log n) | O(log n) | O(1) / O(n) |
| search arbitrary | **O(n)** | **O(log n)** | O(log n) |
| ordered iteration | ❌ (must extract all) | ✅ in-order | ✅ |
| build from n items | **O(n)** | O(n log n) | O(n log n) |
| best for | **priority queue** | ordered/range queries | static lookups |

---

## 6. Dry Runs

### 6.1 A sequence of pushes (build by insertion) — push 5, 3, 8, 1, 4

```
push 5 → [5]
push 3 → append [5,3]; 3<5 sift-up → [3,5]
push 8 → append [3,5,8]; 8>3 stop → [3,5,8]
push 1 → append [3,5,8,1]; 1<5 swap→[3,1,8,5]; 1<3 swap→[1,3,8,5]
push 4 → append [1,3,8,5,4]; 4>3 stop → [1,3,8,5,4]
final min-heap: [1, 3, 8, 5, 4]   (root 1 = min)
```

### 6.2 Two extract-mins from `[1, 3, 8, 5, 4]`

```
pop: swap root↔last → [4,3,8,5,1]; remove 1 → [4,3,8,5]
     i=0 (4): children 3(idx1),8(idx2) → min 3 → swap → [3,4,8,5]
     i=1 (4): child 5(idx3) → 4<5 stop.  returned 1, heap [3,4,8,5]
pop: swap root↔last → [5,4,8,3]; remove 3 → [5,4,8]
     i=0 (5): children 4(idx1),8(idx2) → min 4 → swap → [4,5,8]. returned 3
extraction order so far: 1, 3  (ascending — heapsort in action)
```

### 6.3 Top-3 largest of `[3, 1, 5, 12, 2, 11]` via a size-3 min-heap

```
push 3 → [3]
push 1 → [1,3]
push 5 → [1,3,5]            (size 3)
push 12→ [1,3,5,12]; size 4>3 → pop min 1 → [3,12,5]   (heap of 3 largest so far)
push 2 → [2,12,5,3]?  push 2 then pop min 2 → back to [3,12,5]
push 11→ [3,12,5,11]; pop min 3 → [5,12,11]
heap = {5, 11, 12} = three largest; heap[0]=5 = 3rd largest ✓
```

### 6.4 Two-heaps median — add 5, 15, 1, 3

```
add 5 : lo=[-5]  hi=[]                      median = 5
add 15: push -15→lo, move max(5) to hi → lo=[-15→ -5? ] settle: lo=[-5], hi=[15]   median=(5+15)/2=10
add 1 : push -1→lo, move lo.max → balance → lo=[-5,-1], hi=[15]   median = 5
add 3 : push -3→lo, move lo.max(5)→hi, rebalance → lo=[-3,-1], hi=[5,15]   median=(3+5)/2=4
```

---

## 7. Patterns Recognition

### 7.1 The heap signals

| Pattern | Trigger / clue | Heap setup |
|---|---|---|
| **Top-K / K largest or smallest** | "k largest/smallest", "top k frequent", "k closest" | size-**k** heap (min-heap for *largest*, max-heap for *smallest*) → O(n log k) |
| **Kth element** | "kth largest/smallest in the array/stream" | size-k heap; answer is `heap[0]` |
| **Merge K sorted** | "merge k sorted lists/arrays", "smallest range covering k lists" | min-heap of the k current heads → O(N log k) |
| **Streaming median / order statistics** | "median of a data stream", "running median" | **two heaps** (max-lo, min-hi), balanced |
| **Repeatedly take the best while modifying** | "process in priority order", "scheduler", "minimum cost to ..." (greedy) | priority queue |
| **Shortest path / MST** | "shortest path (weighted)", "minimum spanning tree", "connect ... at min cost" | min-heap → Dijkstra (22) / Prim (23) |
| **Schedule with cooldown / frequency** | "task scheduler", "rearrange so no two adjacent" | max-heap by frequency |

### 7.2 Keywords & hidden clues
- "**k largest / k smallest / top k / k closest / kth**" → **size-k heap** (the canonical heap signal).
- "**merge k sorted**" → min-heap of heads.
- "**median of a stream / running median**" → **two heaps**.
- "**minimum/maximum repeatedly** while inserting" → priority queue (heap), *not* re-sorting.
- "**shortest path with weights / cheapest / minimum cost to connect**" → heap-based Dijkstra/Prim.
- "**most frequent**, then schedule/arrange" → max-heap keyed by count.
- *Anti-signal:* if you need **arbitrary search** or **ordered iteration**, a heap is the **wrong** tool → use a BST (12) or sorted structure.

### 7.3 The golden heap rules
> See **"k largest/smallest" or "kth"** → a **heap of size k** (min-heap for largest, max-heap for smallest). See **"median of a stream"** → **two heaps**. Need the **extremum repeatedly while inserting** → priority queue. And remember: **top-K largest uses a MIN-heap** (you discard the smallest to keep the largest).

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Kth Largest Element"** (array & stream) — size-k min-heap, O(n log k); contrast with quickselect O(n) average.
- **"Top K Frequent Elements"** — `Counter` + size-k heap (or bucket sort O(n)).
- **"Merge k Sorted Lists"** — min-heap of heads, O(N log k).
- **"Find Median from Data Stream"** — two heaps, add O(log n)/median O(1).
- **"Task Scheduler" / "Reorganize String"** — max-heap by frequency.

### 8.2 Follow-up questions to anticipate
- "Why a heap instead of sorting?" → you only need the extremum repeatedly / the data streams in → O(n log k) or O(log n)-per-op beats O(n log n) re-sorts.
- "For top-K **largest**, min-heap or max-heap?" → **min**-heap of size k (discard the smallest).
- "Build cost?" → `heapify` is **O(n)**; be ready to justify (bottom-heavy work).
- "How do you do **decrease-key** (for Dijkstra)?" → index map (O(log n)) or **lazy deletion** (push duplicates, skip stale on pop).
- "Heap vs BST?" → heap = O(1) extremum + partial order; BST = O(log n) everything + ordered iteration/range queries.

### 8.3 Edge cases to handle proactively
- **Empty heap** pop/peek → guard.
- **k > n**, **k == n**, **k == 1**.
- **Duplicates** (fine for heaps; matters for "k distinct").
- **Tie-breaking** in tuple priorities (add a counter so unequal-priority items never compare the payload).
- **Two-heaps balance** after each insert (sizes differ by ≤ 1).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Expecting `heapq` to be a max-heap | it's **min only** — negate values (or use a wrapper) |
| Top-K largest with a **max**-heap of size k | use a **min**-heap of size k (pop the smallest) |
| Iterating a heap expecting sorted order | a heap is **not sorted**; pop repeatedly (destroys it) or use sorted/BST |
| `heappop` just to peek | use `heap[0]` (O(1)) |
| Tuple-priority ties crashing on the payload | add a monotonic **counter** as a tiebreaker: `(priority, count, item)` |
| Building via n pushes when O(n) is available | use `heapq.heapify` (O(n)) |
| Forgetting to rebalance the two median heaps | enforce `len(lo) ≥ len(hi)` and `|len(lo) − len(hi)| ≤ 1` |
| Needing arbitrary delete/search from a plain heap | maintain an index map, or use lazy deletion |

### 8.5 Phrases that score points
- "I'll keep a **min-heap of size k**, so it holds the k largest and the root is the kth largest — **O(n log k)**."
- "For the streaming median I use **two heaps** — a max-heap for the low half, a min-heap for the high half — balanced so the median is at the top(s)."
- "Building the heap is **O(n)** via bottom-up heapify, not O(n log n)."
- "For Dijkstra I'd use **lazy deletion** — push updated distances and skip stale heap entries on pop."

---

## 9. Variations

### 9.1 Min-heap vs max-heap
Same structure, opposite comparison. In Python, simulate a max-heap by **negating** values (or storing `(-priority, item)`).

### 9.2 d-ary heap
Each node has **d** children instead of 2. Shallower tree (height `log_d n`) → **faster decrease-key/insert** (O(log_d n)) but **slower extract** (must compare d children). Used when there are far more inserts/updates than extractions (some Dijkstra implementations).

### 9.3 Binomial & Fibonacci heaps
- **Binomial heap:** supports **O(log n) merge** of two heaps.
- **Fibonacci heap:** **O(1) amortized** insert and **decrease-key**, O(log n) extract-min → theoretically improves Dijkstra to **O(E + V log V)** and Prim similarly. In practice the constants are large, so **binary heaps are the everyday workhorse**.

### 9.4 Indexed heap (decrease-key support)
Augment the heap with a `{value → array index}` map so you can locate an element and **decrease-key in O(log n)** — the "proper" way to run Dijkstra/Prim. Simpler alternative: **lazy deletion** (push the new key, ignore outdated pops).

### 9.5 Two heaps (median / balanced partition)
A max-heap (lower half) + min-heap (upper half), kept balanced, give O(1) median and O(log n) updates — the pattern for **running median** and **Sliding Window Median** (with lazy deletion).

### 9.6 Heapsort
`heapify` (O(n)) then extract-min `n` times → **O(n log n)**, **in-place**, **not stable**, with **O(1)** extra space (build a max-heap, swap root to the end, sift down the shrinking heap). Worst-case O(n log n) (unlike quicksort's O(n²)), but typically slower in practice due to poor cache locality.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Repeated min/max while inserting | binary heap (priority queue) |
| Frequent merges of heaps | binomial heap |
| Heavy decrease-key (dense Dijkstra) | Fibonacci / d-ary heap |
| Ordered iteration / range queries | balanced BST (12/13) |
| O(1) avg membership (unordered) | hash table (05) |
| In-place O(n log n) worst-case sort | heapsort |

---

## 10. Connections

```
HEAPS (Topic 10)  ── partially ordered, root = extremum ──┐
   │                                                       │
   ├── IS a complete Binary Tree (11) stored in an Array (03)
   │       (parent/child by index arithmetic — no pointers)
   │                                                       │
   ├── IMPLEMENTS the Priority Queue (the "ordered" cousin of Queues 08)
   │                                                       │
   ├── POWERS:                                             │
   │     Top-K / Kth element        (size-k heap)          │
   │     Merge K sorted             (min-heap of heads)    │
   │     Streaming median           (TWO heaps)            │
   │     Dijkstra (22), Prim (23)   (min-heap + decrease-key/lazy)
   │     Huffman coding (Greedy 25) (min-heap of frequencies)
   │     Heapsort                   (Sorting / D&C 27)     │
   │                                                       │
   └── CONTRASTS with BST (12): heap = O(1) extremum, partial order,
                                O(n) search; BST = O(log n) all ops, FULL order
```

**Mantra:** *"k largest/smallest" or "kth" → size-k heap. "Median of a stream" → two heaps. "Repeatedly take the best" / weighted shortest path / MST → priority queue. Need ordered traversal or search → that's a BST, not a heap.*

---

## 11. Mathematical Foundation

### 11.1 Complete-tree facts and the index formulas
A complete binary tree of `n` nodes has height `⌊log₂ n⌋`, about `⌈n/2⌉` leaves, and `⌊n/2⌋` internal nodes. Reading it **level by level** into an array makes the 0-based relations `parent(i)=(i−1)//2`, `left(i)=2i+1`, `right(i)=2i+2` exact — because level `k` occupies indices `2ᵏ−1 … 2^{k+1}−2`, and a node's children sit at exactly double-plus-one/two. This bijection between tree positions and array indices is what eliminates pointers.

### 11.2 Why sift-up / sift-down are O(log n)
Each operation moves an element along a **single path between the root and a leaf**. The path length is at most the tree height = `⌊log₂ n⌋`, and each step is O(1) (a compare and a swap). Hence both are **O(log n)** — and `push`/`pop` inherit that bound.

### 11.3 build-heap is Θ(n) (the series proof)
Bottom-up `heapify` calls sift-down on every internal node. A node at **height `h`** (distance to its deepest leaf) costs **O(h)**, and a complete tree has at most `⌈n/2^{h+1}⌉` nodes at height `h`. Total work:
```
T(n) = Σ_{h=0}^{⌊log n⌋} ⌈ n / 2^{h+1} ⌉ · O(h)
     ≤ O( n · Σ_{h=0}^{∞} h / 2^{h+1} )
     = O( n · ½ · Σ_{h=0}^{∞} h / 2^{h} )
     = O( n · ½ · 2 )                       since Σ_{h≥0} h/2^h = 2
     = O(n).
```
**Intuition:** half the nodes are leaves (height 0 → zero work), a quarter are at height 1 (one swap), and so on — the expensive high nodes are too few to matter. Inserting one-by-one is Θ(n log n); bottom-up build is **Θ(n)**.

### 11.4 Heapsort is Θ(n log n)
`heapify` is Θ(n), then each of the `n` extract-mins is O(log n) → total **Θ(n log n)**, with a matching worst-case lower bound (comparison sorting can't beat `n log n`). It runs **in place** with O(1) extra space.

### 11.5 Two-heaps median invariant
Keep `|lo| − |hi| ∈ {0, 1}` with **every element of `lo` ≤ every element of `hi`** (`lo` = max-heap of the lower half, `hi` = min-heap of the upper half). Then the **median is `lo`'s top** (odd total) or the **average of both tops** (even total) — read in **O(1)**, with each insertion an O(log n) push + a rebalancing move. The two heaps together act as a dynamically-split sorted sequence whose "seam" is exactly the median.

---

## 12. Problem-Solving Framework

```
STEP 1 — SPOT THE HEAP SIGNAL
   "k largest/smallest / kth"? "merge k sorted"? "median of a stream"?
   "repeatedly take the best while inserting"? weighted shortest path / MST?
   → a heap (priority queue) is the tool.

STEP 2 — PICK THE FLAVOR
   k largest → MIN-heap of size k     |   k smallest → MAX-heap of size k
   merge k sorted → min-heap of heads |   streaming median → TWO heaps
   Dijkstra/Prim → min-heap (+ lazy deletion or index map)
   schedule by frequency → max-heap by count

STEP 3 — CHOOSE WHAT TO STORE
   value, or a tuple (priority, tiebreaker_counter, payload).
   For max-heap in Python: NEGATE. Add a counter to avoid comparing payloads on ties.

STEP 4 — BUILD & OPERATE
   Bulk input → heapq.heapify (O(n)). Stream → heappush/heappop (O(log n)).
   Bounded top-k → keep size k by popping when it exceeds k.
   Decrease-key needed → index map or lazy deletion.

STEP 5 — HANDLE EDGES & VERIFY
   Empty, k>n/k=n/k=1, duplicates, tuple ties, two-heap rebalance.
   Confirm complexity: top-k O(n log k); merge-k O(N log k); build O(n).
```

---

## 13. Practice Problems

### Easy
1. **Kth Largest Element in a Stream.** *Why here:* the foundational size-k min-heap. *Key insight:* keep exactly k elements; `heap[0]` is the answer; new values either join or are rejected.
2. **Last Stone Weight.** *Why here:* repeated extract-max simulation. *Key insight:* max-heap (negate); pop two heaviest, push the difference.
3. **K Closest Points to Origin.** *Why here:* top-k by a computed key. *Key insight:* size-k max-heap of distances (keep the k smallest), O(n log k).
4. **Kth Largest Element in an Array.** *Why here:* size-k heap vs quickselect. *Key insight:* heap O(n log k); quickselect O(n) average (Topic 31/sorting).

### Medium
5. **Top K Frequent Elements.** *Why here:* `Counter` + heap (or bucket sort). *Key insight:* count, then a size-k heap by frequency → O(n log k); bucket sort gives O(n).
6. **Merge k Sorted Lists.** *Why here:* the flagship merge-with-heap. *Key insight:* min-heap of current heads; pop smallest, push its successor → O(N log k).
7. **Task Scheduler / Reorganize String.** *Why here:* greedy scheduling by frequency. *Key insight:* always place the **most frequent** available item (max-heap), respecting cooldown.
8. **K Pairs with Smallest Sums / Kth Smallest in a Sorted Matrix.** *Why here:* heap over a structured space. *Key insight:* seed the heap with frontier candidates; expand the smallest, push its neighbors.
9. **Find K Closest Elements / Ugly Number II.** *Why here:* generate-in-order with a heap. *Key insight:* a min-heap produces the next-smallest; dedupe with a visited set.

### Hard
10. **Find Median from Data Stream.** *Why here:* the canonical **two-heaps** problem. *Key insight:* max-heap (lower) + min-heap (upper), balanced; median at the tops, O(log n) add / O(1) query.
11. **Sliding Window Median.** *Why here:* two heaps **+ lazy deletion** (heaps don't support arbitrary delete). *Key insight:* defer removals via a `to_delete` counter; rebalance lazily on each slide.
12. **Smallest Range Covering Elements from K Lists / IPO.** *Why here:* multi-list frontier (range) or two-heap greedy (capital→profit). *Key insight (range):* min-heap of one element per list; advance the list holding the current min, track the min-max span.

**Difficulty progression:** Easy = a single size-k or extremum heap → Medium = heaps over structured spaces (matrix, pairs), merge-with-heap, and frequency-greedy scheduling → Hard = the two-heaps median pattern and its lazy-deletion sliding-window extension.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Heap = **complete binary tree in an array**; **root = min (or max)**; peek **O(1)**, push/pop **O(log n)**, build **O(n)**.
- Indices: `parent=(i-1)//2`, `left=2i+1`, `right=2i+2`. **sift-up** on insert, **sift-down** on extract.
- Python **`heapq` is min-only** → **negate for a max-heap**; `heap[0]` peeks; `heapify` is O(n).
- **Top-K largest → MIN-heap of size k**; **kth element → `heap[0]`**; **merge k sorted → min-heap of heads**; **streaming median → two heaps**.
- A heap is **NOT sorted** and **search is O(n)** — for ordered/range queries use a BST.

### ⏳ 5-Minute Revision
- **Why an array works:** a complete tree maps level-order to indices, so parent/child are arithmetic — no pointers.
- **Partial order:** parent beats children; siblings unordered; array unsorted ⇒ O(1) extremum but O(n) search.
- **Ops:** sift-up/down walk one path of a balanced tree ⇒ O(log n). **heapify is O(n)** (bottom-heavy work, `Σ h/2ʰ = 2`). Heapsort O(n log n), in-place.
- **`heapq`:** `heappush`/`heappop` O(log n); `heapify` O(n); `heappushpop`/`heapreplace` (one sift); `nlargest`/`nsmallest(k)` O(n log k); tuples for priority (+counter tiebreaker).
- **Patterns:** size-k heap (top-k/kth) · min-heap of heads (merge k) · two heaps (median) · max-heap by frequency (scheduling) · min-heap + lazy deletion / index map (Dijkstra, Prim).
- **vs structures:** heap O(1) extremum/partial; **BST O(log n) all + ordered**; hash O(1) avg unordered; sorted array O(log n) search but O(n) insert.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "k largest / top k" | **min**-heap of size k; root = kth largest; O(n log k). |
| "k smallest" | **max**-heap of size k (negate). |
| Peek the extremum | `heap[0]` (O(1)) — never `heappop` to peek. |
| Max-heap in Python | **negate** values / store `(-priority, item)`. |
| Merge k sorted | min-heap of heads → O(N log k). |
| Median of a stream | **two heaps** (max-lo, min-hi), balanced. |
| Bulk build | `heapq.heapify` → **O(n)**. |
| Decrease-key (Dijkstra/Prim) | index map (O(log n)) or **lazy deletion**. |
| Tuple-priority ties | add a counter: `(priority, count, item)`. |
| Need ordered iteration / search | use a **BST** (12), not a heap. |

**Golden rules:**
1. **Heap = complete tree in an array**; root is the extremum; **peek O(1), push/pop O(log n), build O(n)**.
2. **`heapq` is min-only** — **negate** for max-heaps; `heap[0]` peeks; `heapify` is O(n).
3. **Top-K largest uses a MIN-heap of size k** (and kth element = the root).
4. **Two heaps → streaming median**; **min-heap of heads → merge k sorted**.
5. **A heap isn't sorted and can't search efficiently** — reach for a **BST** when you need order.

---

*End of Topic 10 — Heaps. Type `CONTINUE` for Topic 11 — Trees (terminology, the three DFS traversals + BFS level-order, recursive vs iterative, and the foundation for BST, balanced trees, tries, segment/Fenwick trees, and graph algorithms).*
