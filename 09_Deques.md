# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06 | Linked Lists | ✅ done |
| 07 | Stacks | ✅ done |
| 08 | Queues | ✅ done |
| **09** | **Deques** | ✅ **this file** |
| 10 | Heaps | ⬜ next (type `CONTINUE`) |
| 11–37 | … (Trees → Mathematical Algorithms) | ⬜ |

---

# Topic 09 — Deques

> The **double-ended queue** (pronounced "deck"): insert and remove at **both** ends in O(1). That makes it a **superset of both the stack and the queue** — one structure that does LIFO, FIFO, or both at once. In Python, `collections.deque` is the Swiss-army linear container. Its standout algorithmic payoff is the **monotonic deque**, which solves sliding-window maximum/minimum in **O(n)** — the technique Topic 33 expands on.

---

## 1. What Is It?

### Formal definition
A **deque** (double-ended queue) is an abstract data type supporting **O(1) insertion and removal at *both* the front and the rear**. Its interface combines a stack's and a queue's:
- `add_front(x)` / `add_rear(x)` — insert at either end
- `remove_front()` / `remove_rear()` — remove from either end
- `peek_front()` / `peek_rear()` — view either end
- `is_empty()`, `size()`

Because it allows operations at both ends, a deque can **impersonate a stack** (use one end) or a **queue** (add at one end, remove at the other), or do genuinely two-ended work.

### Intuition
Think of a **deck of cards** you can add to or draw from **either the top or the bottom**. A stack only lets you touch the top; a queue lets you add at the back and take from the front; a deque removes that restriction entirely — both ends are always available, cheaply.

### Real-world analogy
- **A deck of cards** — deal from the top or the bottom.
- **A hallway with doors at both ends** — people enter/leave from either side.
- **Browser history with Back *and* Forward** — move off either end.
- **Undo/Redo** — two stacks back to back, i.e., a two-ended structure.

### Why it exists
1. **Some problems need O(1) at both ends** — sliding windows, palindrome checks, and 0-1 BFS all push/pop at *both* sides.
2. **One primitive for stack *and* queue** — rather than two structures, a deque covers both, which is why Python's recommended queue *is* a deque.
3. **The monotonic-deque pattern** — maintaining a window's running max/min in O(1) amortized requires removing from **both** ends, which only a deque allows.
4. **Bounded buffers / work-stealing** — fixed-size "last k" buffers (`maxlen`) and parallel schedulers that steal from one end while owners work the other.

---

## 2. Core Theory

### 2.1 A deque is the generalization of stack + queue
- **As a stack (LIFO):** `append` + `pop` at the *same* end → push/pop the newest.
- **As a queue (FIFO):** `append` + `popleft` at *opposite* ends → serve the oldest.
- **As a deque:** use all four operations.

So everything you learned in Topics 07–08 is a *restriction* of the deque. This is why `collections.deque` is the single structure recommended for both stack-like and queue-like needs.

### 2.2 Implementation: doubly linked list or circular array
Two natural backings both give O(1) at both ends:
- **Doubly linked list** (Topic 06): each node has `prev`/`next`, so inserting/removing at either end rewires a constant number of pointers. With **sentinel** (dummy) head and tail nodes, there are *no* edge cases.
- **Circular dynamic array** (Topic 03): a ring buffer that can grow at *both* ends (head index can move backward with wraparound). O(1) amortized at both ends.

### 2.3 `collections.deque` internals (the Python reality)
CPython's `deque` is a **doubly-linked list of fixed-size blocks** — each block is a small array (64 element-pointers). This hybrid gives:
- **O(1) at both ends** (operations touch only the boundary blocks),
- **better cache locality** than a node-per-element linked list (elements are batched in block arrays),
- **but O(n) indexing in the middle** — `d[i]` for an interior `i` must walk block by block.

> 🔑 **A deque is for the *ends*, not for random access.** If you need `d[i]` in the middle often, you want a `list` (Topic 03), not a deque.

### 2.4 Thread-safety note
A deque's `append`, `appendleft`, `pop`, and `popleft` are **atomic** in CPython (safe to call from multiple threads under the GIL), unlike compound list operations. This makes a plain `deque` a lightweight thread-safe stack/queue for simple producer-consumer use (heavier needs → `queue.Queue`, Topic 08).

### 2.5 The monotonic deque (the headline algorithmic use)
A **monotonic deque** keeps its elements in **sorted (increasing or decreasing) order** by *evicting* elements that can never again be the answer. For **sliding-window maximum**, store **indices** and keep their values **decreasing front→back**:
- when a new element arrives, **pop from the back** every index whose value is ≤ the new value (they're now useless — the new element is larger *and* newer);
- **pop from the front** if it has slid out of the window;
- the **front is the window's maximum**.

Each index is appended once and removed once, so the whole sweep is **O(n)** (§11.1) — beating the naive O(n·k). This needs both ends (pop dominated elements off the back, evict out-of-window elements off the front), which is *exactly* why a deque is required.

### 2.6 0-1 BFS (a deque replaces a heap)
For shortest paths where every edge weight is **0 or 1**, a deque gives Dijkstra-quality results in **O(V+E)**: relax a weight-**0** edge by `appendleft` (same distance band → process first) and a weight-**1** edge by `append` (next band → later). The deque stays in non-decreasing distance order without the log factor of a heap (§11.4).

---

## 3. Visual Understanding

### 3.1 Both ends are O(1)
```
 add_front ◀─┐                              ┌─▶ add_rear
remove_front │   ┌────┬────┬────┬────┐      │ remove_rear
   (left)    └──▶│ 7  │ 3  │ 9  │ 4  │ ◀────┘   (right)
                 └────┴────┴────┴────┘
        O(1) at BOTH ends  →  superset of stack AND queue
```

### 3.2 The same deque, used three ways
```
AS A STACK (LIFO)            AS A QUEUE (FIFO)            AS A DEQUE
append + pop (one end)       append + popleft (both ends) all four ops
push 1,2,3 → pop → 3         enqueue 1,2,3 → deq → 1      front & rear both live
```

### 3.3 `collections.deque` = doubly-linked list of fixed-size blocks
```
 [block:64]  ⇄  [block:64]  ⇄  [block:64]
  ▲ left end                     ▲ right end
 O(1) at the ends (touch the boundary blocks)
 O(n) to reach the middle (walk block by block)  → not for random access
```

### 3.4 Monotonic deque — sliding window maximum, `nums=[1,3,-1,-3,5,3,6,7]`, `k=3`
```
deque holds INDICES; their values stay DECREASING (front = window max)
i=0 v=1 : append0                          dq idx:[0]
i=1 v=3 : nums[0]=1≤3 pop0; append1         dq:[1]              (window not full)
i=2 v=-1: -1<3 keep; append2                dq:[1,2]   → max nums[1]=3   out:[3]
i=3 v=-3: -3<-1 keep; append3               dq:[1,2,3] → max 3            out:[3,3]
i=4 v=5 : pop 3,2,1 (all ≤5); append4       dq:[4]     → max 5            out:[3,3,5]
i=5 v=3 : 3<5 keep; append5                 dq:[4,5]   → max 5            out:[3,3,5,5]
i=6 v=6 : pop5,pop4 (≤6); append6           dq:[6]     → max 6            out:[3,3,5,5,6]
i=7 v=7 : pop6 (≤7); append7                dq:[7]     → max 7            out:[3,3,5,5,6,7]
answer = [3, 3, 5, 5, 6, 7]   (each index pushed once & popped once → O(n))
```

---

## 4. Python Implementation

### 4.1 Beginner — `collections.deque`, the Swiss-army container

```python
from collections import deque

d = deque([1, 2, 3])
d.append(4)         # add at RIGHT        → deque([1, 2, 3, 4])
d.appendleft(0)     # add at LEFT         → deque([0, 1, 2, 3, 4])
d.pop()             # remove from RIGHT   → 4   deque([0, 1, 2, 3])
d.popleft()         # remove from LEFT    → 0   deque([1, 2, 3])
d[0], d[-1]         # peek front / rear   → (1, 3)   (ends are O(1))
d.rotate(1)         # rotate right by 1   → deque([3, 1, 2])
d.rotate(-1)        # rotate left by 1    → deque([1, 2, 3])

bounded = deque(maxlen=3)   # fixed-size ring buffer; full append drops far end
for x in [1, 2, 3, 4]:
    bounded.append(x)       # → deque([2, 3, 4], maxlen=3)
```

### 4.2 Interview — deque from scratch (sentinels) + sliding-window maximum

```python
class Deque:
    """Doubly linked list with sentinel head & tail → zero edge cases, O(1) ends."""
    class _Node:
        __slots__ = ("val", "prev", "next")
        def __init__(self, val):
            self.val = val
            self.prev = self.next = None

    def __init__(self):
        self._head = self._Node(None)        # dummy front sentinel
        self._tail = self._Node(None)        # dummy rear sentinel
        self._head.next = self._tail
        self._tail.prev = self._head
        self._size = 0

    def _insert_between(self, val, before, after):
        node = self._Node(val)
        node.prev, node.next = before, after
        before.next = after.prev = node
        self._size += 1

    def _delete(self, node):
        node.prev.next = node.next            # splice out (Topic 06)
        node.next.prev = node.prev
        self._size -= 1
        return node.val

    def add_front(self, val):  self._insert_between(val, self._head, self._head.next)
    def add_rear(self, val):   self._insert_between(val, self._tail.prev, self._tail)

    def remove_front(self):
        if not self._size: raise IndexError("empty deque")
        return self._delete(self._head.next)
    def remove_rear(self):
        if not self._size: raise IndexError("empty deque")
        return self._delete(self._tail.prev)

    def peek_front(self):
        if not self._size: raise IndexError("empty deque")
        return self._head.next.val
    def peek_rear(self):
        if not self._size: raise IndexError("empty deque")
        return self._tail.prev.val
    def __len__(self): return self._size


from collections import deque
def max_sliding_window(nums, k):
    """O(n) window maxima via a decreasing monotonic deque of INDICES."""
    dq, out = deque(), []
    for i, v in enumerate(nums):
        while dq and nums[dq[-1]] <= v:       # 1) pop dominated (smaller/equal) back items
            dq.pop()
        dq.append(i)                          #    current index is a candidate
        if dq[0] == i - k:                    # 2) front slid out of the window → evict
            dq.popleft()
        if i >= k - 1:                        # 3) window complete → front is the max
            out.append(nums[dq[0]])
    return out
```
**Why these choices:** the **sentinels** (dummy head *and* tail) make `add_front`/`remove_rear` identical in form to every other op — the Topic 06 dummy-node lesson taken to its clean conclusion. The sliding-window function stores **indices** (so it can detect out-of-window fronts) and maintains a **decreasing** value order (so the front is always the max).

### 4.3 Optimized — deque-as-stack/queue, palindrome, and 0-1 BFS

```python
from collections import deque

# (1) One structure, both roles
stack = deque(); stack.append(1); stack.pop()        # LIFO (one end)
queue = deque(); queue.append(1); queue.popleft()    # FIFO (opposite ends)

# (2) Palindrome check by comparing both ends — natural deque use
def is_palindrome(s):
    dq = deque(s)
    while len(dq) > 1:
        if dq.popleft() != dq.pop():                 # compare front vs rear
            return False
    return True

# (3) 0-1 BFS: shortest path with edge weights ∈ {0, 1} in O(V+E) (no heap!)
def zero_one_bfs(adj, src, n):
    INF = float("inf")
    dist = [INF] * n
    dist[src] = 0
    dq = deque([src])
    while dq:
        u = dq.popleft()
        for v, w in adj[u]:                  # w is 0 or 1
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                dq.appendleft(v) if w == 0 else dq.append(v)   # 0 → front, 1 → back
    return dist
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `append` / `appendleft` / `pop` / `popleft` | the four O(1) end operations |
| `deque(maxlen=k)` | auto-evicting ring buffer (sliding/fixed "last k") |
| `rotate(n)` | cyclic shift in O(min(n, len)); `rotate(1)` moves the rear to the front |
| **`extendleft(iterable)`** ⚠️ | **reverses** the iterable (each item is appended left one by one) |
| `d[i]` in the middle ⚠️ | **O(n)** — deque is for ends, not random access |
| insert/remove in the middle ⚠️ | O(n) — use a `list` if you need that |
| monotonic deque: store **indices** | needed to detect out-of-window fronts and compute positions |
| `<=` vs `<` when popping the back ⚠️ | `<=` removes equal values (fine for max); choose deliberately for duplicates |
| atomic ends under the GIL | `deque` ends are thread-safe for simple cases (unlike compound list ops) |

---

## 5. Complexity Analysis

| Operation | `deque` (Python) | Doubly linked | Circular array | Why |
|---|---|---|---|---|
| `append` / `appendleft` | **O(1)** | **O(1)** | O(1) amortized | touch a boundary |
| `pop` / `popleft` | **O(1)** | **O(1)** | **O(1)** | remove a boundary |
| `peek` front / rear | **O(1)** | **O(1)** | **O(1)** | read a boundary |
| index `d[i]` (middle) | **O(n)** | O(n) | **O(1)** | deque/list must walk; array indexes |
| insert / delete middle | O(n) | O(n) | O(n) | shift / walk |
| `rotate(k)` | O(min(k, n)) | — | — | move k elements |
| storage | O(n) | O(n) + 2 ptrs/node | O(capacity) | — |

**Why both ends are O(1):** with a doubly linked list (or block list), each end is a fixed boundary you can edit with constant pointer rewiring; with a circular array, both a front and a rear index move via modular arithmetic with no shifting. The trade-off vs a `list` is **middle access**: a `list` indexes in O(1) but edits the front in O(n); a `deque` edits both ends in O(1) but indexes the middle in O(n). **The monotonic-deque sweep is O(n) overall** despite an inner `while`, because each element is appended and popped at most once (§11.1).

---

## 6. Dry Runs

### 6.1 Deque acting as a stack, then as a queue (`add 1,2,3`)

```
AS STACK:  append 1,2,3 → deque([1,2,3]); pop → 3; pop → 2   (LIFO)
AS QUEUE:  append 1,2,3 → deque([1,2,3]); popleft → 1; popleft → 2   (FIFO)
```

### 6.2 Sliding-window minimum (the mirror: keep an *increasing* deque)

```
nums=[4,2,12,11,-5], k=2 ; deque indices, values INCREASING (front = min)
i=0 v=4 : append0                       dq:[0]
i=1 v=2 : nums[0]=4≥2 pop0; append1      dq:[1]   → min nums[1]=2   out:[2]
i=2 v=12: 12≥2? no→append2               dq:[1,2] → min 2            out:[2,2]
i=3 v=11: 11≥12 pop2; 11≥2? no→append3   dq:[1,3] → min 2 ... front 1==3-2=1 → evict1
          dq:[3] → min nums[3]=11        out:[2,2,11]
i=4 v=-5: -5≤11 pop3; append4            dq:[4]   → min -5           out:[2,2,11,-5]
answer = [2, 2, 11, -5]
```

### 6.3 `rotate` and `extendleft` (the reversal gotcha)

```
d = deque([1,2,3])
d.rotate(1)      → deque([3,1,2])    (rear element moved to front)
d.rotate(-2)     → deque([2,3,1])    (two shifts left)
e = deque([1,2,3]); e.extendleft([4,5])
                 → deque([5,4,1,2,3])  ⚠ 4 then 5 each appended LEFT ⇒ reversed
```

---

## 7. Patterns Recognition

### 7.1 The deque signals

| Pattern | Trigger / clue | Why a deque |
|---|---|---|
| **Sliding-window max/min** | "maximum/minimum of every window of size k", "max in each subarray" | monotonic deque → O(1) amortized window extremum |
| **Need O(1) at both ends** | "add/remove from front and back", "process from both sides" | only a deque gives both cheaply |
| **Palindrome / two-ended compare** | "compare ends", "is it a palindrome" | pop from front and rear together |
| **0-1 BFS** | "shortest path, edges weigh 0 or 1", "minimum flips/cost grid" | weight-0 → front, weight-1 → back; O(V+E) |
| **Undo/redo, back/forward** | "history both directions" | two-ended access |
| **Bounded "last k" buffer** | "most recent k", "fixed-size stream window" | `deque(maxlen=k)` auto-evicts |
| **Work-stealing scheduler** | "steal tasks from the other end" | owner uses one end, thieves the other |

### 7.2 Keywords & hidden clues
- "**maximum/minimum in every window of size k**" → **monotonic deque** (the signature use).
- "**both ends / front and back / either side**" → deque.
- "**palindrome** by comparing ends" → deque.
- "**shortest path with 0/1 weights**", "**minimum cost to flip a grid path**" → **0-1 BFS** with a deque.
- "**last k / sliding fixed window / streaming buffer**" → `deque(maxlen=k)`.
- "**undo and redo**", "**back and forward**" → two-ended structure.

### 7.3 The golden deque rules
> See **"max/min of every window"** → monotonic deque (store indices, keep values monotonic, evict out-of-window fronts). Need **both ends in O(1)** → deque, not a list. But for **middle random access**, use a `list` — `deque` indexing is O(n).

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Sliding Window Maximum."** — the flagship deque problem; O(n) via a decreasing monotonic deque. Know it cold.
- **"Design a Circular Deque."** — both ends on a fixed-capacity ring buffer.
- **"Palindrome check / valid palindrome"** — pop both ends and compare.
- **"Shortest path with 0/1 weights"** — 0-1 BFS with a deque (instead of Dijkstra's heap).
- **"Implement a stack *and* a queue with one structure"** — show the deque doing both.

### 8.2 Follow-up questions to anticipate
- "Why is the sliding-window deque solution **O(n)**, not O(n·k)?" → each index is appended once, popped once (amortized).
- "Store values or indices in the monotonic deque?" → **indices** (to detect out-of-window fronts and report positions).
- "Why does 0-1 BFS work without a heap?" → distances form only two adjacent bands; front insertion keeps order (§11.4).
- "What's the cost of indexing a deque?" → **O(n)** in the middle — it's an ends structure.
- "Increasing or decreasing deque — which for max vs min?" → **decreasing** for max, **increasing** for min.

### 8.3 Edge cases to handle proactively
- **Empty deque** removal/peek → guard.
- **Window size 1** (answer is the element itself), **k == n** (single window), **k > n**.
- **All equal** / **strictly increasing** / **strictly decreasing** windows (stress the monotonic logic and `<=` vs `<`).
- **Single element**; the moment a deque empties.
- `extendleft` **reversal** surprise; deque **middle indexing** cost.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using `extendleft` expecting same order | it **reverses** — append individually or reverse first |
| Indexing the middle of a deque (`d[i]`) | O(n); use a `list` for random access |
| Storing **values** in a monotonic deque when you need positions | store **indices** |
| Forgetting to **evict the out-of-window front** | check `dq[0] == i - k` (or `< i-k+1`) each step |
| `<` vs `<=` when popping the back | `<=` drops equals (ok for max); choose per duplicate semantics |
| Treating a deque as random-access like a list | it's an **ends** structure |
| 0-1 BFS pushing weight-1 edges to the front | weight-1 → **back**, weight-0 → **front** |
| Removal/peek on empty | guard with `is_empty()` |

### 8.5 Phrases that score points
- "Sliding-window maximum is **O(n)** with a **monotonic deque** — each index enters and leaves the deque once."
- "I'll store **indices** so I can drop fronts that have slid out of the window."
- "With 0/1 edge weights I can use **0-1 BFS** — a deque, weight-0 to the front, weight-1 to the back — for **O(V+E)** instead of Dijkstra's log factor."
- "A deque gives O(1) at both ends, but I'd use a **list** if I needed O(1) random access."

---

## 9. Variations

### 9.1 Restricted deques
- **Input-restricted deque:** insert at **one** end only, remove at both.
- **Output-restricted deque:** insert at both, remove from **one** end only.
These restrictions sometimes simplify reasoning or hardware buffers.

### 9.2 Monotonic deque (→ Topic 33, Monotonic Queue)
The deque kept strictly increasing or decreasing. Solves **sliding-window max/min**, "shortest subarray with sum ≥ K," and certain DP optimizations (the "sliding-window maximum" speedup of 1-D DP). Each element enters/leaves once → **O(n)**.

### 9.3 Deque as stack / queue (the unification)
A deque restricted to one end is a stack; restricted to add-one-end/remove-other is a queue. This is precisely why `collections.deque` is the recommended Python implementation of *both*.

### 9.4 0-1 BFS / 0-k tricks
With 0/1 weights, a deque replaces Dijkstra's heap (O(V+E)). With small integer weights up to `k`, **dial's algorithm** (an array of buckets, a cousin of the deque idea) generalizes it.

### 9.5 Bounded deque (`maxlen`) — ring buffer
A capacity-limited deque that auto-drops from the opposite end on overflow — perfect for "last k items," moving statistics, and fixed-memory streaming.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| O(1) at both ends (stack + queue in one) | `deque` |
| Window max/min in O(n) | monotonic deque |
| O(1) random access | `list` (not a deque) |
| Shortest path, 0/1 weights | 0-1 BFS (deque) |
| Highest-priority-first | heap (Topic 10) |
| Fixed "last k" buffer | `deque(maxlen=k)` |

---

## 10. Connections

```
DEQUES (Topic 09)  ── O(1) at BOTH ends ──┐
   │                                       │
   ├── GENERALIZES Stacks (07) + Queues (08): one structure, both roles
   │       (which is why Python's go-to queue IS collections.deque)
   │                                       │
   ├── BACKED by Doubly Linked Lists (06, sentinels) or circular Arrays (03)
   │                                       │
   ├── Monotonic Deque → Monotonic Queue (33) + Sliding Window (29):
   │       sliding-window max/min in O(n); 1-D DP speedups
   │                                       │
   ├── 0-1 BFS → BFS (18) + Shortest Paths (22): heap-free O(V+E)
   │                                       │
   └── CONTRASTS with list (03): list = O(1) index / O(n) front;
                                 deque = O(1) ends / O(n) index
```

**Mantra:** *Window max/min → monotonic deque. Need both ends fast → deque. Need random access → list. 0/1-weight shortest path → 0-1 BFS with a deque.*

---

## 11. Mathematical Foundation

### 11.1 Monotonic deque is amortized O(n) (aggregate analysis)
Over a full sweep of `n` elements, each index is **appended exactly once** and **removed at most once** (either popped off the back when dominated, or off the front when out of window). So the total number of deque operations is ≤ `2n`. The outer loop does `n` iterations of O(1) work plus these ≤ `2n` operations → **O(n)** overall, even though the inner `while` *looks* quadratic. (Same amortized argument as the monotonic stack, Topic 07 §11.3, and dynamic-array append, Topic 01 §9.1.)

### 11.2 The sliding-window-maximum invariant
At every step the deque holds indices whose values are **strictly decreasing front→back**, and all lie within the current window. Therefore:
- the **front always indexes the maximum** of the current window;
- any index whose value is ≤ a newer index's value is useless (the newer one is both larger-or-equal *and* survives longer), so it's safely evicted.
This invariant is what guarantees correctness while each element is touched O(1) amortized.

### 11.3 A deque offers both reversal *and* order preservation
A stack reverses (LIFO), a queue preserves order (FIFO); a deque can do **either**, because it exposes both ends. That dual capability is the structural reason it subsumes both and enables algorithms (like 0-1 BFS) that need to insert at the *front* of an otherwise FIFO process.

### 11.4 Why 0-1 BFS is correct (and O(V+E))
Maintain the invariant that the deque's distances are **non-decreasing** and span at most **two adjacent values** `d` and `d+1`. Relaxing a weight-**0** edge keeps the neighbor at distance `d` → push to the **front** so it's processed within the same band; a weight-**1** edge puts the neighbor at `d+1` → push to the **back**. Because each vertex's final distance is settled the first time it leaves the front (in non-decreasing order, exactly like Dijkstra), the result is a correct shortest-path tree — computed in **O(V+E)** since every edge is relaxed O(1) times with no priority-queue log factor.

---

## 12. Problem-Solving Framework

```
STEP 1 — SPOT THE DEQUE SIGNAL
   "Max/min of every window"? Need O(1) at BOTH ends? Palindrome by ends?
   Shortest path with 0/1 weights? "Last k" buffer? → a deque is the tool.

STEP 2 — PICK THE FLAVOR
   window max/min                → MONOTONIC deque (store indices)
   both-ends O(1) work           → plain deque (append/appendleft/pop/popleft)
   0/1-weight shortest path      → 0-1 BFS (front for 0, back for 1)
   fixed "last k"                → deque(maxlen=k)
   highest priority first        → heap (Topic 10), NOT a deque

STEP 3 — SET THE INVARIANT (for monotonic)
   Decreasing values for MAX, increasing for MIN. Store INDICES so you can
   evict out-of-window fronts (dq[0] == i - k) and report positions.

STEP 4 — PROCESS
   For each element: pop the back while it's dominated; append; evict the
   stale front; once the window is full, read the front as the answer.

STEP 5 — HANDLE EDGES & VERIFY
   Empty deque, k = 1 / k = n, all-equal windows, extendleft reversal,
   middle-index O(n). Confirm the monotonic sweep is O(n) (push/pop once each).
```

---

## 13. Practice Problems

### Easy
1. **Implement Stack & Queue using a Deque.** *Why here:* cements that a deque subsumes both. *Key insight:* one end → stack; opposite ends → queue.
2. **Valid Palindrome (deque approach).** *Why here:* the natural two-ended comparison. *Key insight:* `popleft()` vs `pop()` until ≤ 1 element remains.
3. **Number of Recent Calls / Moving Average.** *Why here:* `deque(maxlen)` / front-eviction by time. *Key insight:* evict stale items from the front, keep a running aggregate.
4. **Design Circular Deque.** *Why here:* both-ends ring buffer design. *Key insight:* head/tail indices with wraparound and a size counter.

### Medium
5. **Sliding Window Maximum.** *Why here:* the flagship monotonic-deque problem. *Key insight:* decreasing deque of indices; front = max; evict out-of-window front; O(n).
6. **Sliding Window Minimum / First Negative in Every Window.** *Why here:* the mirror (increasing deque) and a variant. *Key insight:* swap the comparison direction; same O(n) sweep.
7. **Shortest Subarray with Sum at Least K.** *Why here:* monotonic deque over **prefix sums** (handles negatives, unlike a plain window). *Key insight:* keep increasing prefix sums; pop fronts that satisfy K, pop backs that are ≥ current.
8. **0-1 Matrix / Minimum Obstacle Removal (0-1 BFS).** *Why here:* grid shortest path with 0/1 step costs. *Key insight:* cost-0 moves to the front, cost-1 to the back → O(V+E).
9. **Constrained Subsequence Sum.** *Why here:* DP sped up by a monotonic deque. *Key insight:* `dp[i] = nums[i] + max(0, dp[j])` over a window → deque tracks the window max in O(1).

### Hard
10. **Jump Game VI / Max Value of Equation.** *Why here:* 1-D DP / pairing optimized by a sliding-window maximum deque. *Key insight:* maintain a window of best previous states; the deque front is the optimum, O(n).
11. **Sliding Window Median.** *Why here:* contrast — a deque is *not* enough; you need two heaps / an ordered structure. *Key insight:* recognize when monotonic-deque doesn't apply (median needs order statistics, Topic 10).
12. **Shortest Path in Binary Matrix with k Eliminations (deque/BFS hybrid).** *Why here:* augmented-state BFS where step costs are uniform but state has extra dimensions. *Key insight:* combine BFS layering with state `(cell, budget)`; deque/queue keeps distance order.

**Difficulty progression:** Easy = using a deque as stack/queue and simple two-ended/`maxlen` work → Medium = the core **monotonic-deque** window-extremum pattern (and 0-1 BFS) → Hard = DP optimized by a sliding-window-maximum deque, plus knowing the pattern's **limits** (median needs heaps, not a deque).

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Deque = **O(1) insert/remove at BOTH ends** → a **superset of stack and queue**.
- Python: **`collections.deque`** — `append`/`appendleft`/`pop`/`popleft`; **middle indexing is O(n)** (use a `list` for random access).
- **Monotonic deque** → **sliding-window max/min in O(n)** (store indices, keep values monotonic, evict out-of-window fronts).
- **0-1 BFS:** weight-0 edge → front, weight-1 → back → shortest path in **O(V+E)** (no heap).
- `deque(maxlen=k)` = auto-evicting "last k" ring buffer; **`extendleft` reverses** its input.

### ⏳ 5-Minute Revision
- **One structure, three roles:** stack (one end), queue (opposite ends), deque (all four).
- **Internals:** doubly-linked list of fixed-size blocks → O(1) ends, decent cache, O(n) middle. Ends are **atomic** under the GIL.
- **Costs:** all end ops O(1); `d[i]` middle O(n); `rotate(k)` O(min(k,n)). vs `list`: list = O(1) index / O(n) front; deque = O(1) ends / O(n) index.
- **Monotonic deque (max):** decreasing values; pop back while `≤` new; append; evict front if `dq[0]==i-k`; front = window max. **O(n)** (push/pop once each). Min = increasing deque.
- **0-1 BFS:** maintains two adjacent distance bands; front insertion for 0-edges keeps Dijkstra order without a log factor.
- **Traps:** `extendleft` reversal; middle indexing O(n); store **indices** not values; `<=` vs `<`; evict stale fronts; weight-1 goes to the **back**.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Max/min of every window of size k" | **monotonic deque** of indices; O(n). |
| Need O(1) at both ends | use a `deque` (not a list). |
| Palindrome by ends | `popleft()` vs `pop()` compare. |
| Shortest path, edges 0/1 | **0-1 BFS**: 0 → front, 1 → back; O(V+E). |
| "Last k / fixed window buffer" | `deque(maxlen=k)`. |
| One structure as stack AND queue | `deque` (one end vs opposite ends). |
| Need O(1) random access | a **`list`**, not a deque. |
| Window **median** (not max) | two heaps / ordered structure — a deque won't do. |
| Monotonic deque store values? | store **indices** (positions + out-of-window checks). |

**Golden rules:**
1. **Deque = O(1) both ends** → it *is* both a stack and a queue.
2. **Python: `collections.deque`** for ends; **`list`** for random access (deque middle = O(n)).
3. **Window max/min → monotonic deque** (indices, monotonic values, evict stale fronts), O(n).
4. **0/1-weight shortest path → 0-1 BFS** (front for 0, back for 1), O(V+E).
5. **`extendleft` reverses**, and a **median window needs heaps**, not a deque.

---

*End of Topic 09 — Deques. Type `CONTINUE` for Topic 10 — Heaps (the binary-heap array trick, sift-up/sift-down, O(n) heapify, `heapq`, top-K and the two-heaps median pattern, and the priority queue that powers Dijkstra and Prim).*
