# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06 | Linked Lists | ✅ done |
| 07 | Stacks | ✅ done |
| **08** | **Queues** | ✅ **this file** |
| 09 | Deques | ⬜ next (type `CONTINUE`) |
| 10–37 | … (Heaps → Mathematical Algorithms) | ⬜ |

---

# Topic 08 — Queues

> The **FIFO** structure: first in, first out — the data-structure embodiment of a fair line. Conceptually as small as a stack, but with one practical landmine every Python programmer must internalize: **a naive `list`-based queue is O(n) per dequeue**, and the fix (`collections.deque`, a circular buffer, or two stacks) is non-obvious. Queues are the engine of **BFS** (Topic 18), **level-order tree traversal** (Topic 11), and **Kahn's topological sort** (Topic 20).

---

## 1. What Is It?

### Formal definition
A **queue** is an abstract data type storing a collection with **First-In-First-Out (FIFO)** access: insertions (**enqueue**) happen at the **rear** (back), and removals (**dequeue**) happen at the **front**. The element waiting longest is served first. Core interface:
- `enqueue(x)` — add `x` at the rear
- `dequeue()` — remove and return the front element
- `front()` / `peek()` — view the front without removing
- `is_empty()`, `size()`

### Intuition
A **checkout line**: you join at the back, you're served at the front, and everyone is served in arrival order. No cutting, no serving from the middle. "First come, first served" is the whole idea — the exact opposite of a stack's "most recent first."

### Real-world analogy
- **A supermarket checkout line** — join the back, leave from the front.
- **A printer job queue** — documents print in submission order.
- **A call-center hold queue** — earliest caller answered first.
- **Cars at a single-lane toll booth** — strict arrival order.

### Why it exists
1. **Fairness / arrival order** — schedulers, task queues, request handling all need "first come, first served."
2. **Buffering between producer and consumer** — a queue decouples a fast producer from a slower consumer (streaming, pipelines, I/O buffers).
3. **Breadth-first exploration** — processing things in waves/levels (BFS, shortest paths in unweighted graphs, level-order traversal) *requires* a queue.
4. **Smoothing bursts** — bounded queues (ring buffers) hold recent items in fixed memory.

---

## 2. Core Theory

### 2.1 A queue is an ADT (behavior, not storage)
Like the stack, a queue is defined by its **operations and FIFO semantics**, independent of implementation. The contract (enqueue at rear, dequeue at front, in order) holds whether it's backed by a circular array, a linked list, or two stacks. Choosing the backing is purely a performance decision.

### 2.2 The FIFO invariant
`dequeue()` always returns the element that has been present **longest**. Enqueue `a, b, c` → dequeue `a, b, c` (same order). This *order-preserving* behavior (vs the stack's reversal) is exactly why queues drive level-order/breadth-first processing.

### 2.3 ⚠️ The naive-list trap (the single most important point)
A natural-looking Python queue — `append` to enqueue, **`pop(0)`** to dequeue — is **broken on performance**: `pop(0)` removes the first element and then **shifts every remaining element left by one** to keep the list contiguous → **O(n) per dequeue**, so `n` dequeues cost **O(n²)**. (Same root cause as `insert(0)`, Topic 03.) **Never build a queue from `list.pop(0)`.**

### 2.4 The four correct implementations

| Implementation | Idea | enqueue / dequeue |
|---|---|---|
| **`collections.deque`** | doubly-linked list of array blocks; O(1) at both ends | `append` / `popleft` — **O(1)** |
| **Circular buffer (ring buffer)** | fixed array + `head`/`size` indices, wrap with `% capacity` | **O(1)** (bounded capacity) |
| **Two stacks** | an `in` stack for pushes, an `out` stack for pops | **amortized O(1)** |
| **Linked list (head + tail)** | dequeue at head, enqueue at tail (need a **tail** pointer) | **O(1)** |

`deque` is the right default in Python. The circular buffer is the classic "design a queue" interview answer and the model for fixed-memory buffers. The two-stack queue is a favorite "build X from Y" puzzle.

### 2.5 The circular buffer in detail (and the full/empty problem)
A ring buffer stores the queue in a fixed array, advancing a `head` index for dequeue and writing at `(head + size) % capacity` for enqueue, **wrapping around** the end. The classic subtlety: when `head == tail`, is the buffer **full or empty**? Three standard resolutions:
1. **Keep a separate `size` counter** (cleanest — used below): empty ⇔ `size == 0`, full ⇔ `size == capacity`.
2. **Leave one slot empty:** full ⇔ `(tail + 1) % capacity == head`.
3. **A boolean `full` flag.**

### 2.6 Producer–consumer & buffering
Queues are the canonical **buffer** between asynchronous parties: producers enqueue, consumers dequeue, and the queue absorbs rate mismatches. Thread-safe variants (`queue.Queue`) add locking so multiple threads can share one safely.

---

## 3. Visual Understanding

### 3.1 FIFO: dequeue at front, enqueue at rear
```
 dequeue ◀── ┌─────┬─────┬─────┬─────┐ ◀── enqueue
  (front)    │  7  │  3  │  9  │  4  │      (rear)
             └─────┴─────┴─────┴─────┘
 remove the OLDEST (7)              add the NEWEST (4)
 FIFO: first in (7) is first out.   (a stack would remove 4 instead)
```

### 3.2 Why a naive `list` queue is O(n)
```
list = [7, 3, 9, 4];  dequeue via pop(0):
 pop(0) → returns 7, then SHIFTS everyone left:
 [7][3][9][4]  ⟶  [3][9][4]
     └──┴──┴── every remaining element moves one slot ⇒ O(n)
FIX: deque.popleft() removes the front in O(1) (no shifting).
```

### 3.3 Circular buffer (wraparound), capacity 5
```
enqueue 1,2,3 → dequeue 1 → enqueue 4,5,6:
index:   0     1     2     3     4
       [ 6 ] [  -  ] [ 3 ] [ 4 ] [ 5 ]
         ▲tail        ▲head
 head = 2 (front value 3); logical order = 3, 4, 5, 6 (wrapped past the end)
 enqueue writes at (head + size) % cap ;  dequeue does head = (head+1) % cap
 size counter cleanly distinguishes FULL (size==cap) from EMPTY (size==0)
```

### 3.4 Two-stack queue
```
in: [1,2,3]   out: []          (enqueued 1,2,3)
dequeue → out empty → POUR in into out (reverses): out:[3,2,1], in:[]
       → pop out → 1            out:[3,2]
enqueue 4 → in:[4]             out:[3,2]
dequeue → out non-empty → pop → 2   out:[3]
each element moves in→out at most ONCE ⇒ amortized O(1)
```

### 3.5 BFS uses a queue (level by level) — preview of Topic 18
```
graph: 1—2, 1—3, 2—4
queue: [1] → pop 1, push 2,3  → [2,3]
       pop 2, push 4          → [3,4]
       pop 3                  → [4]
       pop 4                  → []
visit order: 1, 2, 3, 4  (distance 0, then 1, then 2 — waves outward)
```

---

## 4. Python Implementation

### 4.1 Beginner — `collections.deque` *is* the Python queue

```python
from collections import deque

q = deque()
q.append(7)      # enqueue at rear     O(1)  → deque([7])
q.append(3)      # enqueue             O(1)  → deque([7, 3])
q[0]             # peek front (no removal) → 7
q.popleft()      # dequeue from front  O(1)  → 7  (q now deque([3]))
len(q) == 0      # is_empty?
# ⚠ NEVER use a plain list with pop(0) as a queue — that's O(n) per dequeue.
```

### 4.2 Interview — circular buffer, two-stack, and linked-list queues

```python
class CircularQueue:
    """Fixed-capacity ring buffer. O(1) enqueue/dequeue; size counter avoids
    the full-vs-empty ambiguity."""
    def __init__(self, capacity):
        self._cap  = capacity
        self._data = [None] * capacity
        self._head = 0          # index of the front element
        self._size = 0          # number of elements stored

    def enqueue(self, item):                       # O(1)
        if self._size == self._cap:
            raise OverflowError("queue is full")
        tail = (self._head + self._size) % self._cap   # next free slot (wraps)
        self._data[tail] = item
        self._size += 1

    def dequeue(self):                             # O(1)
        if self._size == 0:
            raise IndexError("dequeue from empty queue")
        item = self._data[self._head]
        self._data[self._head] = None              # release reference
        self._head = (self._head + 1) % self._cap  # advance front (wraps)
        self._size -= 1
        return item

    def front(self):
        if self._size == 0:
            raise IndexError("front of empty queue")
        return self._data[self._head]
    def is_empty(self): return self._size == 0
    def is_full(self):  return self._size == self._cap
    def __len__(self):  return self._size


class QueueFromStacks:
    """FIFO from two LIFO stacks. enqueue O(1); dequeue amortized O(1)."""
    def __init__(self):
        self._in, self._out = [], []
    def enqueue(self, item):                       # O(1): push onto `in`
        self._in.append(item)
    def _shift(self):
        if not self._out:                          # only refill when `out` is empty
            while self._in:
                self._out.append(self._in.pop())   # pour in→out (reverses order)
    def dequeue(self):                             # amortized O(1)
        self._shift()
        if not self._out:
            raise IndexError("dequeue from empty queue")
        return self._out.pop()
    def front(self):
        self._shift()
        if not self._out:
            raise IndexError("front of empty queue")
        return self._out[-1]
    def __len__(self):
        return len(self._in) + len(self._out)


class LinkedQueue:
    """Linked list with head (dequeue end) + tail (enqueue end). O(1) both."""
    class _Node:
        __slots__ = ("val", "next")
        def __init__(self, val):
            self.val, self.next = val, None
    def __init__(self):
        self._head = self._tail = None
        self._size = 0
    def enqueue(self, item):                       # O(1): link at tail
        node = self._Node(item)
        if self._tail:
            self._tail.next = node
        else:
            self._head = node                      # was empty
        self._tail = node
        self._size += 1
    def dequeue(self):                             # O(1): unlink head
        if not self._head:
            raise IndexError("dequeue from empty queue")
        node = self._head
        self._head = node.next
        if self._head is None:                     # queue became empty
            self._tail = None
        self._size -= 1
        return node.val
    def __len__(self):
        return self._size
```
**Why these choices:** the ring buffer uses `(head + size) % cap` so both ends move in O(1) with no shifting; the two-stack queue refills `out` only when empty (the key to amortization); the linked queue keeps a **tail** pointer so enqueue is O(1) (without it, appending would be O(n), Topic 06).

### 4.3 Optimized — `deque`, ring-buffer-by-`maxlen`, and BFS

```python
from collections import deque

# (1) deque is the go-to queue (and is the standard tool for BFS)
def bfs(graph, start):
    visited, order = {start}, []
    q = deque([start])
    while q:
        node = q.popleft()            # FIFO → explores level by level
        order.append(node)
        for nbr in graph[node]:
            if nbr not in visited:
                visited.add(nbr)
                q.append(nbr)         # enqueue newly discovered nodes
    return order

# (2) deque(maxlen=k) = a fixed-size ring buffer: appending when full
#     automatically drops the OPPOSITE end. Great for "last k items".
window = deque(maxlen=3)
for x in [1, 2, 3, 4, 5]:
    window.append(x)                  # after 5: deque([3, 4, 5], maxlen=3)

# (3) Thread-safe queue for producer/consumer across threads
import queue
tq = queue.Queue()                    # locks make it safe (slower than deque)
tq.put(1); tq.get()                   # enqueue / dequeue
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `from collections import deque` | the idiomatic O(1) queue — `append` + `popleft` |
| **`list.pop(0)` as dequeue** ⚠️ | O(n) per call → O(n²) overall; the classic bug |
| `deque(maxlen=k)` | auto-evicting ring buffer for "last k" / fixed windows |
| `q[0]` on a deque | peek front in O(1) (but `q[i]` mid-deque is O(n)) |
| `queue.Queue` vs `deque` | `Queue` is thread-safe (locking) for multithreading; `deque` for single-threaded algorithms |
| ring buffer **full vs empty** ⚠️ | use a `size` counter (or leave one slot empty / a flag) |
| forgetting the **tail** pointer (linked queue) ⚠️ | enqueue becomes O(n) |
| dequeue/front on empty ⚠️ | guard with `is_empty()` |

---

## 5. Complexity Analysis

| Operation | `deque` | Circular buffer | Two stacks | Linked (head+tail) | **Naive list** |
|---|---|---|---|---|---|
| `enqueue` | **O(1)** | **O(1)** | **O(1)** | **O(1)** | O(1) |
| `dequeue` | **O(1)** | **O(1)** | **amortized O(1)** | **O(1)** | **O(n)** ✗ |
| `front` / `peek` | **O(1)** | **O(1)** | amortized O(1) | **O(1)** | O(1) |
| `is_empty` / `size` | O(1) | O(1) | O(1) | O(1) | O(1) |
| search / contains | O(n) | O(n) | O(n) | O(n) | O(n) |
| storage | O(n) | **O(capacity)** | O(n) | O(n)+ptrs | O(n) |

**Why O(1) is achievable (and why the naive list isn't):** a queue only ever touches its **two ends**. A `deque` and a linked list with head+tail edit each end in O(1); a circular buffer advances indices with modular arithmetic and **never shifts**. The naive `list` fails *only* because `pop(0)` forces an O(n) shift to keep elements contiguous — removing from the front of a contiguous array is inherently linear. **The two-stack queue is amortized O(1)** because each element is moved between stacks at most once (§11.4).

---

## 6. Dry Runs

### 6.1 `deque` queue (enqueue 1,2,3; dequeue twice; enqueue 4)

```
append 1     deque([1])
append 2     deque([1, 2])
append 3     deque([1, 2, 3])
popleft → 1  deque([2, 3])         (front removed, O(1), no shift)
popleft → 2  deque([3])
append 4     deque([3, 4])
front (q[0]) = 3
```

### 6.2 Circular buffer, capacity 3 (fill, wrap, empty)

```
enqueue A: head=0 size=1  → [A, _, _]
enqueue B: tail=(0+1)%3=1 → [A, B, _]   size=2
enqueue C: tail=2         → [A, B, C]   size=3  (FULL)
dequeue  : front=A, head=(0+1)%3=1 → [_, B, C]  size=2
enqueue D: tail=(1+2)%3=0 → [D, B, C]   size=3  (D wrapped into slot 0!)  FULL
dequeue  : front=B, head=2 → [D, _, C]  size=2
logical order now: C, D
```

### 6.3 Two-stack queue (amortization visible)

```
enqueue 1,2,3:        in=[1,2,3]   out=[]
dequeue: out empty → pour: out=[3,2,1], in=[]; pop → 1   out=[3,2]
dequeue: out has items → pop → 2                          out=[3]
enqueue 4:            in=[4]        out=[3]
dequeue: out has items → pop → 3                          out=[]
dequeue: out empty → pour: out=[4], in=[]; pop → 4        out=[]
output order: 1, 2, 3, 4  ✓ FIFO. Each element poured at most once → amortized O(1)
```

### 6.4 BFS distance order (queue gives shortest paths in unweighted graphs)

```
edges: 1-2,1-3,3-4 ; start 1
q=[1] dist{1:0}  → pop1, enqueue 2,3 (dist 1)       q=[2,3]
                 → pop2 (no new)                     q=[3]
                 → pop3, enqueue 4 (dist 2)          q=[4]
                 → pop4                              q=[]
nodes dequeued in non-decreasing distance: 1(0), 2(1), 3(1), 4(2)
⇒ first time a node is reached = its shortest distance (proof §11.5)
```

---

## 7. Patterns Recognition

### 7.1 The queue signals

| Pattern | Trigger / clue | Why a queue |
|---|---|---|
| **BFS / level-order** | "shortest path (unweighted)", "minimum steps", "level by level", "nearest" | FIFO processes nodes in waves of increasing distance |
| **Fair scheduling / FCFS** | "first come first served", "process in arrival order", "task queue" | preserves arrival order |
| **Buffering / streaming** | "producer/consumer", "rate limiting", "sliding window of fixed size", "last k" | absorbs bursts; `deque(maxlen)` for fixed memory |
| **Topological sort (Kahn's)** | "course schedule", "build order", "dependencies" | repeatedly dequeue nodes with in-degree 0 (Topic 20) |
| **Multi-source BFS** | "rotting oranges", "walls and gates", "nearest exit" | seed the queue with all sources, expand together |
| **Round-robin** | "take turns", "time slices" | cycle through participants in order |

### 7.2 Keywords & hidden clues
- "**shortest / minimum number of steps / moves**" in an **unweighted** graph or grid → **BFS with a queue**.
- "**level by level**", "**each level**", "tree by depth" → queue (level-order).
- "**rotting / spreading / flood from multiple starts**" → multi-source BFS (queue seeded with all sources).
- "**dependencies / prerequisites / build order**" → Kahn's algorithm (queue of in-degree-0 nodes).
- "**last k items / fixed-size window / streaming**" → `deque(maxlen=k)`.
- "**first come first served / scheduler / buffer**" → plain queue.

### 7.3 The golden queue rules
> See **"shortest path / minimum steps / level by level"** → BFS with a **`deque`**. Need a **bounded buffer / last k** → `deque(maxlen=k)`. And in Python, **never** dequeue with `list.pop(0)` — use `popleft()`.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Design a Circular Queue."** — fixed array + `head`/`size`, wrap with `% capacity`; nail the full-vs-empty logic.
- **"Implement a Queue using Stacks."** — two stacks, amortized O(1); explain *why* it's amortized.
- **"Implement a Stack using Queues."** — rotate the queue on each push (or pop); O(n) one way.
- **"BFS / shortest path in an unweighted graph or grid."** — queue + visited set (Topic 18).
- **"Number of Islands / Rotting Oranges / Word Ladder."** — BFS variants driven by a queue.

### 8.2 Follow-up questions to anticipate
- "What's the complexity of the two-stack dequeue?" → **amortized O(1)** — justify via the pour-once argument.
- "How do you tell a full ring buffer from an empty one?" → size counter / sacrifice a slot / flag.
- "Make it **thread-safe**." → `queue.Queue` (locks) or a lock around the deque.
- "Why does BFS find the **shortest** path?" → nodes are dequeued in non-decreasing distance order (§11.5).
- "Bounded vs unbounded?" → ring buffer for fixed memory; deque/linked for unbounded.

### 8.3 Edge cases to handle proactively
- **Empty queue** dequeue/front → guard.
- **Full** circular buffer (overflow) and the **full == empty** boundary.
- **Single element**; queue becoming empty (reset `tail` in a linked queue).
- **Wraparound** correctness (off-by-one in `% capacity`).
- BFS: **already-visited** nodes (mark on enqueue, not dequeue, to avoid duplicates).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using `list.pop(0)` to dequeue | use `deque.popleft()` (O(1)) |
| Ring buffer: ambiguous `head == tail` | keep a `size` counter (or leave one slot empty) |
| Linked queue without a tail pointer | enqueue becomes O(n) — keep `tail` |
| Forgetting to reset `tail` when the linked queue empties | set `tail = None` when `head` becomes `None` |
| BFS marking visited on **dequeue** | mark on **enqueue** → otherwise nodes get enqueued multiple times |
| Off-by-one in `(head + size) % cap` | derive enqueue slot and dequeue advance carefully |
| Using `deque` for random indexing | `q[i]` mid-deque is O(n); deque is for the ends |
| Confusing FIFO with LIFO | queue removes the **oldest**; stack removes the **newest** |

### 8.5 Phrases that score points
- "I'll use a **`deque`** so both enqueue and dequeue are **O(1)** — a list's `pop(0)` would be O(n)."
- "For the ring buffer I keep a **size counter** to disambiguate full from empty."
- "The two-stack queue is **amortized O(1)**: each element is poured from `in` to `out` at most once."
- "BFS gives the shortest path because nodes leave the queue in **non-decreasing distance order**."

---

## 9. Variations

### 9.1 Circular queue / ring buffer
Fixed-capacity, O(1), constant memory; the model for I/O buffers, streaming "last k," and bounded producer-consumer. Distinguish full/empty with a size counter.

### 9.2 Deque (double-ended queue) — Topic 09 bridge
A `deque` supports O(1) insert/remove at **both** ends, so it's a **superset** of both a queue and a stack. Python's `collections.deque` is exactly this — which is why it's the recommended queue.

### 9.3 Priority queue — Topic 10 bridge
A **priority queue** dequeues the **highest-priority** element, not the oldest. It is *not* FIFO and is implemented with a **heap** (O(log n) push/pop), not a plain queue. (Don't confuse "priority queue" with "queue.")

### 9.4 Two-stack queue / two-queue stack
Build FIFO from two LIFO stacks (amortized O(1) dequeue), or LIFO from queues (O(n) push). Classic "implement X using Y" exercises.

### 9.5 Concurrent / blocking queue
Thread- or process-safe queues (`queue.Queue`, `multiprocessing.Queue`) add locking and **blocking** `get`/`put` (wait when empty/full) — the backbone of producer-consumer pipelines.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| General O(1) FIFO in Python | `collections.deque` |
| Fixed memory / "last k" / streaming | ring buffer / `deque(maxlen=k)` |
| O(1) at both ends (queue + stack) | deque (Topic 09) |
| Highest-priority-first (not FIFO) | heap / priority queue (Topic 10) |
| Thread-safe sharing | `queue.Queue` |
| Build a queue from stacks (puzzle) | two-stack queue (amortized O(1)) |

---

## 10. Connections

```
QUEUES (Topic 08)  ── FIFO ADT, O(1) both ends (done right) ──┐
   │                                                           │
   ├── IMPLEMENTED on Arrays (03, circular buffer) or          │
   │   Linked Lists (06, head + tail). Python: deque.          │
   │                                                           │
   ├── IS THE ENGINE of breadth-first algorithms:              │
   │     BFS (18) — shortest paths in unweighted graphs/grids  │
   │     Level-order tree traversal (11)                       │
   │     Kahn's Topological Sort (20) — queue of in-degree 0   │
   │     Multi-source BFS (rotting oranges, walls & gates)     │
   │                                                           │
   ├── RELATES to Stacks (07): two stacks ⇄ a queue            │
   ├── GENERALIZES to Deques (09): O(1) at BOTH ends           │
   └── SPECIALIZES to Priority Queues → Heaps (10): not FIFO   │
```

**Mantra:** *"Shortest steps / level by level"? BFS with a `deque`. "Fixed-size / last k"? `deque(maxlen)`. "Highest priority first"? That's a heap, not a queue. And never `pop(0)`.*

---

## 11. Mathematical Foundation

### 11.1 FIFO preserves order (vs LIFO's reversal)
Enqueue then dequeue returns the **same** sequence (identity on order), whereas a stack reverses it. This order-preservation is the formal reason a queue yields **breadth-first / level-order** processing: items leave in the order they arrived, so they're processed in waves.

### 11.2 Circular indexing (modular arithmetic)
In a capacity-`C` ring buffer with front at `head`:
- the element `i` positions from the front sits at `(head + i) mod C`;
- the next free slot (rear) is `(head + size) mod C`;
- dequeue advances `head ← (head + 1) mod C`.
Modular arithmetic makes the array behave as a **logical ring**, so neither end ever needs shifting — the source of O(1) operations in fixed memory.

### 11.3 The full-vs-empty boundary
Because `head == tail` occurs both when the buffer is empty *and* when it's full, you need one extra bit of information. Options: a **`size` counter** (cleanest, distinguishes the two directly), **sacrifice one slot** so capacity is `C−1` and full ⇔ `(tail+1) mod C == head`, or a **boolean flag**. This is a small but classic correctness point.

### 11.4 Two-stack queue is amortized O(1) (aggregate analysis)
Consider any sequence of `n` enqueues and `n` dequeues. Each element is: pushed onto `in` once, popped from `in` once (during a pour), pushed onto `out` once, popped from `out` once — **at most 4 stack operations total over its lifetime**. So the entire sequence does ≤ `4n` O(1) operations → **O(1) amortized** per queue operation, even though a single dequeue that triggers a pour is O(k). (Same amortized spirit as dynamic-array append, Topic 01 §9.1.)

### 11.5 Why BFS finds shortest paths (queue invariant)
BFS maintains the invariant that the queue holds nodes in **non-decreasing order of distance** from the source, and at most two adjacent distance levels at once. Because nodes are dequeued in this order and each is marked visited the first time it's enqueued, the **first time a node is reached is along a shortest path** in an unweighted graph. (Full proof in Topic 18; this is the reason a queue — not a stack — gives shortest paths.)

---

## 12. Problem-Solving Framework

```
STEP 1 — SPOT THE QUEUE SIGNAL
   "Shortest/minimum steps" (unweighted)? "Level by level"? "First come first
   served"? "Buffer / last k / streaming"? "Dependencies/build order"? → queue.

STEP 2 — PICK THE FLAVOR
   BFS / level-order / topo sort   → deque
   fixed memory / last-k / window  → deque(maxlen=k) / ring buffer
   "implement a queue" (design)    → circular buffer (array + head + size)
   "queue from stacks" (puzzle)    → two-stack queue (amortized O(1))
   highest-priority-first          → heap (Topic 10), NOT a plain queue

STEP 3 — SET UP CORRECTLY
   Use collections.deque (append / popleft). For BFS: a visited set, mark on
   ENQUEUE. For a ring buffer: a size counter for full/empty.

STEP 4 — PROCESS IN FIFO ORDER
   Dequeue, do work, enqueue newly produced items. In BFS, enqueue unvisited
   neighbors (optionally track distance/level via len(queue) per wave).

STEP 5 — HANDLE EDGES & VERIFY
   Empty dequeue, full buffer / full-vs-empty, wraparound, single element,
   visited handling. Confirm O(1) ops (and amortized O(1) for two stacks).
```

---

## 13. Practice Problems

### Easy
1. **Implement Queue using Stacks.** *Why here:* the foundational two-stack construction. *Key insight:* push to `in`, pour into `out` only when `out` is empty → amortized O(1).
2. **Implement Stack using Queues.** *Why here:* the inverse construction. *Key insight:* rotate the queue on push so the newest sits at the front.
3. **Number of Recent Calls (sliding-window counter).** *Why here:* a moving time window via a queue. *Key insight:* dequeue calls older than the window, return the queue's size.
4. **Moving Average from Data Stream.** *Why here:* `deque(maxlen=k)` as a ring buffer. *Key insight:* maintain a running sum as old values auto-evict.

### Medium
5. **Design Circular Queue / Circular Deque.** *Why here:* the canonical ring-buffer design. *Key insight:* array + `head`/`size`, wrap with `% capacity`, handle full/empty.
6. **Binary Tree Level Order Traversal.** *Why here:* the archetypal queue-BFS on trees. *Key insight:* process one level at a time using the current `len(queue)`.
7. **Rotting Oranges / Walls and Gates.** *Why here:* **multi-source BFS** on a grid. *Key insight:* seed the queue with *all* sources, then expand simultaneously (counts minutes/distance).
8. **Open the Lock / Word Ladder.** *Why here:* shortest transformation as BFS over a state graph. *Key insight:* each state is a node; BFS gives the minimum number of moves.
9. **Course Schedule II (Topological Sort, Kahn's).** *Why here:* queue-driven dependency ordering. *Key insight:* enqueue in-degree-0 nodes; dequeue, decrement neighbors, enqueue newly-zero ones.

### Hard
10. **Sliding Window Maximum.** *Why here:* a **monotonic deque** (Topic 33) used as a double-ended queue. *Key insight:* keep indices in decreasing value order; pop from the front when out of window, from the back when dominated → O(n).
11. **Shortest Path in a Grid with Obstacle Elimination / Bus Routes.** *Why here:* BFS over an augmented state space. *Key insight:* the state includes extra dimensions (remaining eliminations / routes taken); BFS still gives the minimum.
12. **Design Hit Counter / Task Scheduler.** *Why here:* time-window queues and interval reasoning. *Key insight:* a queue of timestamps (evict stale) or a frequency-driven schedule with cooldown.

**Difficulty progression:** Easy = building queues from other structures and simple windowing → Medium = ring-buffer design and the core BFS/topo-sort patterns (including multi-source) → Hard = monotonic deques and BFS over augmented/multi-dimensional state spaces.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Queue = **FIFO**; enqueue at rear, dequeue at front; both **O(1)** done right.
- **Python: use `collections.deque`** (`append`/`popleft`). **Never `list.pop(0)`** (O(n)).
- Four impls: **deque**, **circular buffer** (array + head + size), **two stacks** (amortized O(1)), **linked list** (head+tail).
- Queues power **BFS** (shortest path, unweighted), **level-order traversal**, **Kahn's topo sort**.
- `deque(maxlen=k)` = auto-evicting **ring buffer** for "last k" / fixed windows.

### ⏳ 5-Minute Revision
- **FIFO vs LIFO:** queue removes the **oldest**; stack the **newest**. FIFO preserves order ⇒ breadth-first.
- **Costs:** deque/circular/linked = O(1) enqueue & dequeue; two-stack = amortized O(1) dequeue; **naive `list.pop(0)` = O(n)** (shifts everything).
- **Ring buffer:** `tail = (head + size) % cap`; dequeue `head = (head+1) % cap`; **size counter** distinguishes full/empty.
- **Two-stack queue:** `in` for enqueue, `out` for dequeue; pour in→out only when out empty; each element poured once ⇒ amortized O(1).
- **BFS:** `deque` + visited (mark on **enqueue**); nodes leave in non-decreasing distance ⇒ shortest paths in unweighted graphs.
- **Don't confuse** a **priority queue** (highest-priority-first, a **heap**, Topic 10) with a FIFO queue.
- **Traps:** `pop(0)`; full/empty ambiguity; missing tail pointer; marking visited on dequeue; deque random indexing O(n).

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Need a queue in Python | `collections.deque` — `append` / `popleft` (O(1)). |
| "Shortest steps / level by level" | **BFS** with a deque (+ visited, mark on enqueue). |
| Design a queue | **circular buffer**: array + `head` + `size`, wrap with `% cap`. |
| Full vs empty in a ring buffer | keep a **size counter**. |
| Queue from stacks | two stacks; pour `in→out` when `out` empty → amortized O(1). |
| Linked-list queue | keep a **tail** pointer for O(1) enqueue. |
| "Last k / fixed window / streaming" | `deque(maxlen=k)`. |
| Dependencies / build order | **Kahn's** topo sort (queue of in-degree 0). |
| "Highest priority first" | **heap** (Topic 10), not a FIFO queue. |
| Thread-safe queue | `queue.Queue` (locks). |

**Golden rules:**
1. **FIFO, O(1) both ends** — enqueue at rear, dequeue at front.
2. **Python queue = `deque`** (`popleft`); **`list.pop(0)` is O(n)** — never use it.
3. **Circular buffer** = array + `head` + `size`, wrap with `% capacity`; size counter for full/empty.
4. **Two stacks build a queue** in **amortized O(1)** (pour once).
5. **Queues drive BFS / level-order / topo sort** — and a **priority queue is a heap**, not this.

---

*End of Topic 08 — Queues. Type `CONTINUE` for Topic 09 — Deques (the double-ended queue that subsumes both stack and queue, `collections.deque` internals, and the monotonic-deque pattern behind sliding-window extrema).*
