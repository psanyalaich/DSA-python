# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–12 | Heaps · Trees · Binary Search Trees | ✅ done |
| **13** | **Balanced Trees (AVL & Red-Black)** | ✅ **this file** |
| 14 | Tries | ⬜ next (type `CONTINUE`) |
| 15–37 | … (Segment Trees → Mathematical Algorithms) | ⬜ |

---

# Topic 13 — Balanced Trees (AVL & Red-Black)

> The **fix** for the BST's fatal flaw. A plain BST (Topic 12) degenerates to O(n) on sorted input; a **self-balancing BST** rebalances itself after every insert/delete to **guarantee O(log n) height** — turning "usually fast" into "always fast." The universal mechanism is the **rotation** (an O(1) local rearrangement that preserves sorted order). **AVL** trees keep strict height balance; **Red-Black** trees keep looser color balance with fewer rotations — and Red-Black is what `std::map`, Java's `TreeMap`, and the Linux kernel actually use.

---

## 1. What Is It?

### Formal definition
A **balanced (self-balancing) binary search tree** is a BST that maintains a **balance invariant** — automatically restored after each insertion and deletion via **rotations** (and, for Red-Black trees, **recoloring**) — so that its height stays **Θ(log n)** regardless of the order keys arrive in.
- **AVL tree:** *height-balanced* — at every node, the heights of the two subtrees differ by **at most 1**.
- **Red-Black tree:** *color-balanced* — nodes are colored red/black under rules that keep the longest root-to-leaf path **at most twice** the shortest.

### Intuition
A plain BST *hopes* the data arrives in a balanced order. A balanced BST **enforces** balance: after each edit it checks whether it has become lopsided and performs a tiny, O(1) **rotation** to even things out — like a librarian who reshelves a few books after each return so no aisle ever gets too long. The guarantee, not the hope, is the whole point.

### Real-world analogy
- **A self-leveling shelf** that redistributes weight whenever you add or remove a book, so it never tips.
- **Auto-rebalancing an investment portfolio:** small periodic adjustments keep allocations within target bounds.
- **A librarian reshelving** to keep every aisle roughly the same length, so any book is found in a few steps.

### Why it exists
1. **To guarantee O(log n)** search/insert/delete — eliminating the BST's O(n) worst case on sorted/adversarial input (Topic 12 §2.6).
2. **Ordered operations with a worst-case promise** — min/max, successor/predecessor, ranges, and sorted iteration, all O(log n) *every time*, which databases and libraries require.
3. **Predictable performance** — systems can't tolerate "fast on average, catastrophic sometimes"; balanced trees give hard bounds.
4. **The backbone of ordered containers** — the standard library's `map`/`set` (C++), `TreeMap`/`TreeSet` (Java), and kernel schedulers are Red-Black trees.

---

## 2. Core Theory

### 2.1 The problem (recap) and the strategy
A BST's cost is O(height); sorted insertion makes height = `n − 1` → O(n). The fix: **define a balance invariant** that forces height = O(log n), and **restore it after every modification** using **rotations**. Both AVL and Red-Black follow this strategy; they differ only in *which* invariant they enforce and *how aggressively*.

### 2.2 Rotations — the universal rebalancing primitive
A **rotation** rearranges three connected nodes (a pivot, one child, and a "middle" subtree) to change the local height **while preserving the BST ordering** — i.e., the **inorder sequence is unchanged**. There are two mirror-image forms, each **O(1)**:

- **Left rotation** at `x` (whose right child is `y`): `y` rises to become the subtree root, `x` becomes `y`'s left child, and `y`'s old left subtree reattaches as `x`'s new right subtree.
- **Right rotation** at `y` (whose left child is `x`): the mirror image.

Because rotations keep keys in order (§11.3) and run in constant time, they're the atomic move every balanced BST uses to repair itself.

### 2.3 AVL trees — strict height balance
- **Balance factor** of a node = `height(left) − height(right)`; the AVL invariant is **BF ∈ {−1, 0, +1}** for *every* node.
- After a BST insert/delete, walk **back up** the path, updating heights. If a node's `|BF|` becomes **2**, it's unbalanced → fix with **one of four rotation cases** (based on *where* the offending insertion landed):

| Case | Where the imbalance is | Fix |
|---|---|---|
| **LL** (Left-Left) | left subtree of the left child | **right** rotation |
| **RR** (Right-Right) | right subtree of the right child | **left** rotation |
| **LR** (Left-Right) | right subtree of the left child | **left** on child, then **right** on node |
| **RL** (Right-Left) | left subtree of the right child | **right** on child, then **left** on node |

- An **insert needs at most one** (single or double) rotation to rebalance; a **delete may need up to O(log n)** rotations up the path. AVL is **strictly balanced** → shortest trees → **fastest lookups**.

### 2.4 Red-Black trees — looser color balance
Each node is **red** or **black**, subject to **five properties**:
1. Every node is **red or black**.
2. The **root is black**.
3. Every **leaf (NIL sentinel) is black**.
4. **No red node has a red child** (no two reds in a row on any path).
5. Every root-to-leaf path has the **same number of black nodes** (the node's **black-height**).

Together (4) + (5) force the **longest path ≤ 2× the shortest** ⇒ height ≤ `2·log₂(n+1)` = **O(log n)** (§11.2). On **insert**, the new node is colored **red**, then violations (mainly "red-red," property 4) are repaired by **recoloring** and **rotations** — at most **2 rotations** for insert, **3** for delete. Red-Black is **less rigidly balanced** than AVL but does **far fewer rotations**, so it's **faster for update-heavy** workloads — which is why it's the **library default**.

### 2.5 AVL vs Red-Black — the trade-off in one line
**AVL** = tighter balance → **shorter tree → faster reads**, but **more rotations on writes**. **Red-Black** = looser balance → **slightly taller**, but **O(1) amortized rotations → faster writes**, and only **1 color bit** of metadata per node. Pick AVL for **lookup-heavy**, Red-Black for **update-heavy / general purpose**.

### 2.6 Both guarantee O(log n) — that's the payoff
Search, insert, and delete are all **O(log n) worst case** (not just average), because the height is provably logarithmic. This is the precise improvement over the plain BST, whose same operations are O(n) in the worst case.

---

## 3. Visual Understanding

### 3.1 A rotation preserves inorder (the key invariant)
```
LEFT ROTATION at x (right child y):

      x                              y
     / \                            / \
   T1   y       ───────▶          x   T3
       / \                       / \
     T2  T3                    T1  T2

inorder BEFORE: T1  x  T2  y  T3
inorder AFTER : T1  x  T2  y  T3      ← IDENTICAL → BST property kept
(y rises, x sinks left, T2 reattaches under x; O(1) pointer rewiring)

RIGHT ROTATION is the mirror image (rotate the left child up).
```

### 3.2 The four AVL rebalancing cases
```
LL → right-rotate z          RR → left-rotate z
      z                            z
     /                              \
    y     ⇒ right rotation           y     ⇒ left rotation
   /                                  \
  x                                    x

LR → left-rotate y, then right-rotate z
     z              z                x
    /              /                / \
   y      ⇒       x        ⇒       y   z
    \            /
     x          y

RL → right-rotate y, then left-rotate z   (mirror of LR)
```

### 3.3 A Red-Black tree (colors enforce balance)
```
properties: root black · no red-red · equal black-height on every path

            13(B)
          /       \
       8(R)        17(B)
      /   \        /   \
    1(B)  11(B)  15(R) 25(R)
      \
      6(R)
black-height from root = 2 on every path ; no red parent has a red child
⇒ longest path ≤ 2 × shortest ⇒ height = O(log n)
```

### 3.4 The point: balanced vs the BST's skew (Topic 12)
```
PLAIN BST after sorting input        BALANCED BST after the same inserts
1                                              4
 \                                           /   \
  2                                          2     6
   \           height O(n)                  / \   / \
    3          (a linked list!)            1  3  5  7    height O(log n)
     \                                     (rotations kept it short)
      4
```

---

## 4. Python Implementation

> You rarely implement a balanced tree from scratch in interviews — usually it's **conceptual** (rotations, why O(log n)). **AVL insert** is the most teachable concrete version; Red-Black is sketched (its full code is long). In practice, use `sortedcontainers` (§4.4).

### 4.1 Beginner — rotations (the primitive everything builds on)

```python
class AVLNode:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None
        self.height = 1            # node-counting height: a leaf has height 1

def h(node):                       # height of a (possibly None) node
    return node.height if node else 0

def update_height(node):
    node.height = 1 + max(h(node.left), h(node.right))

def rotate_right(y):               # y's left child x rises
    x = y.left
    T2 = x.right
    x.right = y                    # y sinks to x's right
    y.left = T2                    # T2 reattaches under y
    update_height(y)               # update the LOWER node first
    update_height(x)
    return x                       # new subtree root

def rotate_left(x):                # x's right child y rises (mirror)
    y = x.right
    T2 = y.left
    y.left = x
    x.right = T2
    update_height(x)
    update_height(y)
    return y
```

### 4.2 Interview — full AVL insert (the four cases)

```python
def balance_factor(node):
    return h(node.left) - h(node.right)

def avl_insert(root, key):
    # 1) ordinary BST insert
    if root is None:
        return AVLNode(key)
    if key < root.key:
        root.left = avl_insert(root.left, key)
    elif key > root.key:
        root.right = avl_insert(root.right, key)
    else:
        return root                      # duplicates ignored

    # 2) update this node's height on the way back up
    update_height(root)

    # 3) rebalance if |BF| became 2
    bf = balance_factor(root)

    # Left-Left: heavy on the left, inserted into the left child's left
    if bf > 1 and key < root.left.key:
        return rotate_right(root)
    # Right-Right
    if bf < -1 and key > root.right.key:
        return rotate_left(root)
    # Left-Right: heavy left, inserted into the left child's RIGHT
    if bf > 1 and key > root.left.key:
        root.left = rotate_left(root.left)   # straighten the zig-zag...
        return rotate_right(root)            # ...then rotate
    # Right-Left
    if bf < -1 and key < root.right.key:
        root.right = rotate_right(root.right)
        return rotate_left(root)

    return root                              # already balanced
```
**Why it works:** the recursion does a normal BST insert, then **on the way back up** updates heights and, at the first node whose balance breaks (`|BF| = 2`), applies the matching rotation case. The `key < root.left.key` (etc.) tests detect *which* of the four shapes occurred. A single insert triggers **at most one** rotation case.

### 4.3 Optimized — Red-Black insert (conceptual fix-up)

Red-Black insertion is more involved; the *logic* is what matters:

```text
RB-INSERT(key):
  1. BST-insert the new node, color it RED.
  2. Fix-up while the new node's parent is RED (a red-red violation, property 4):
       Let z = new node, p = parent, g = grandparent, u = uncle (g's other child).
       CASE A — uncle u is RED:
           recolor p and u BLACK, g RED; move z up to g; repeat.   (pure recoloring)
       CASE B — uncle u is BLACK (or NIL):
           B1 (z is the "inner" grandchild): rotate p to make it the "outer" case.
           B2 (z is the "outer" grandchild): recolor p BLACK, g RED;
               rotate g (away from z).                              (≤ 2 rotations total)
  3. Color the ROOT black (property 2).
```
**Key facts:** insert does **≤ 2 rotations** and O(log n) recolorings; delete does **≤ 3 rotations**. This is *why* Red-Black is preferred when writes are frequent — far less rotation work than AVL.

### 4.4 Python reality — use `sortedcontainers`

```python
# Python has NO built-in balanced BST (dict/set are hash tables).
# sortedcontainers gives O(log n) ordered ops (B-tree-like internals; fast in CPython):
from sortedcontainers import SortedList, SortedDict, SortedSet

sl = SortedList()
sl.add(5); sl.add(1); sl.add(3)     # O(log n) insertion, kept sorted
sl[0]                                # min in O(log n) (indexable!)
sl.bisect_left(3)                    # rank/position → 1
sl.irange(2, 4)                      # range query [2, 4]
# SortedDict / SortedSet = ordered map / set with the same guarantees.
```

### 4.5 Tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| rotations **preserve inorder** | always sanity-check: the sorted order must be unchanged |
| **update heights bottom-up** (AVL) ⚠️ | update the lower node *before* the new root in a rotation |
| pick the rotation case by **shape**, not by feel ⚠️ | LL/RR = single, LR/RL = double; the inner vs outer grandchild decides |
| AVL insert ≤ 1 rotation; **delete up to O(log n)** | don't assume delete is as cheap as insert |
| RB: new node is **red**, root forced **black** | red-red is the violation you repair |
| **use `sortedcontainers`** in real Python | implementing RB from scratch is rarely the point |
| balance metadata cost | AVL stores a height/BF per node; RB stores **1 color bit** |
| don't confuse with a **heap** | balanced BST = full order, O(log n) search; heap = partial order, O(n) search |

---

## 5. Complexity Analysis

| Operation | AVL | Red-Black | Plain BST (12) | Why |
|---|---|---|---|---|
| Search | **O(log n)** | **O(log n)** | O(n) worst | height is provably Θ(log n) |
| Insert | **O(log n)** | **O(log n)** | O(n) worst | BST insert + rebalance |
| Delete | **O(log n)** | **O(log n)** | O(n) worst | BST delete + rebalance |
| Min / Max / Successor / Range | **O(log n)** | **O(log n)** | O(n) worst | guided descent on a short tree |
| A single rotation | **O(1)** | **O(1)** | — | constant pointer rewiring |
| Space | O(n) | O(n) | O(n) | one node per key (+ balance info) |

**Why O(log n) is *guaranteed*:** the balance invariant bounds the height — `≤ 1.44 log₂ n` for AVL, `≤ 2 log₂(n+1)` for Red-Black (proofs §11.1–11.2). Since every operation costs O(height), all become O(log n) **in the worst case**, not merely on average. This is the concrete win over the plain BST.

**AVL vs Red-Black — the decision table:**

| | **AVL** | **Red-Black** |
|---|---|---|
| Balance | strict (`|BF| ≤ 1`) | loose (longest path ≤ 2× shortest) |
| Height bound | **≤ 1.44 log₂ n** (shorter) | ≤ 2 log₂(n+1) (taller) |
| Lookups | **faster** (shorter tree) | slightly slower |
| Insert/delete rotations | up to O(log n) (on delete) | **O(1) amortized** |
| Per-node metadata | height / balance factor | **1 color bit** |
| Best for | **lookup-heavy** workloads | **update-heavy** / general purpose |
| Used by | some DB indexes, in-memory dictionaries | **C++ `std::map`/`set`, Java `TreeMap`/`TreeSet`, Linux kernel** |

---

## 6. Dry Runs

### 6.1 AVL insert triggering an **LL** rotation (insert 30, 20, 10)

```
insert 30 → root 30
insert 20 → left of 30           30
                                /
                              20
insert 10 → left of 20           30   BF(30)=2, BF(20)=1  → LL case
                                /      right-rotate at 30:
                              20
                             /
                           10
                                       20
result after right rotation:          /  \
                                     10    30      (balanced; height 2)
```

### 6.2 AVL insert triggering an **LR** rotation (insert 30, 10, 20)

```
insert 30 → 30 ; insert 10 → left of 30 ;
insert 20 → 20 > 10 → right of 10:
        30          BF(30) = 2, but 20 went into 10's RIGHT → LR (zig-zag)
       /
      10
       \
        20
step 1 — left-rotate the left child (10):     step 2 — right-rotate 30:
        30                                          20
       /                                           /  \
      20                                          10    30
     /
    10
result: balanced, inorder 10 20 30 preserved.
```

### 6.3 Red-Black insert with **recoloring** (uncle is red)

```
        B(black)                     insert a new RED node z under a RED parent p,
       /    \                        whose sibling (uncle u) is also RED:
    p(R)    u(R)
    /
  z(R)  ← red-red violation (p and z both red)

FIX (Case A): recolor p → BLACK, u → BLACK, grandparent B → RED;
then treat the grandparent as the new z and continue up if needed.
(No rotation here — pure recoloring. Root is finally forced black.)
```

---

## 7. Patterns Recognition

> Unlike most topics, you usually **use** a balanced tree (or a library) rather than hand-roll one. The recognition skill is knowing **when balance/guarantees matter**.

### 7.1 The balanced-tree signals

| Pattern | Trigger / clue | Use |
|---|---|---|
| **Guaranteed-O(log n) ordered set/map** | "worst-case", "no degeneration", "ordered map with guarantees" | Red-Black (library) / `SortedDict` |
| **Dynamic order statistics / ranks** | "rank of x", "kth smallest with updates", "count smaller after self" | balanced (augmented) BST / `SortedList` |
| **Range / interval queries with edits** | "count/keys in [lo, hi] while inserting", "interval overlap" | balanced BST / interval tree |
| **Predecessor/successor/floor/ceiling with guarantees** | "closest value", "next greater key", live data | `SortedList.bisect` / balanced BST |
| **Sweep-line algorithms** | "active intervals", "skyline", "nearest segment" | balanced BST keyed by coordinate |

### 7.2 Keywords & hidden clues
- "**worst-case O(log n)**", "**guaranteed**", "**adversarial input**", "must not degrade" → a **balanced** BST (a plain BST can be O(n)).
- "**ordered map/set**" in a systems/library context → think **Red-Black** (that's what `std::map`/`TreeMap` are).
- "**rank / kth / order statistics** with insertions and deletions" → balanced **augmented** BST or `SortedList`.
- "**range count / sum while updating**" → balanced BST (or Fenwick/segment tree, 15/16, if keys are fixed indices).
- "**sweep line / active set / skyline**" → balanced BST keyed by event coordinate.
- *In Python specifically:* reach for **`sortedcontainers`** — re-implementing AVL/RB is almost never the intended solution.

### 7.3 The golden balanced-tree rules
> When you need **ordered operations with a worst-case O(log n) guarantee** (not just average), use a **balanced BST**. Know that the universal mechanism is the **rotation** (O(1), preserves inorder), that **AVL = faster reads / Red-Black = faster writes**, and that **Red-Black is what the standard libraries ship**. In Python, that's `sortedcontainers`.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions (mostly conceptual)
- **"What is a rotation, and what does it preserve?"** → an O(1) local rearrangement that changes height while keeping the **inorder order** intact.
- **"How does an AVL tree stay balanced?"** → balance factor in {−1,0,+1}; rebalance with LL/RR/LR/RL rotations after each edit.
- **"What are the Red-Black properties, and what do they guarantee?"** → the five rules → longest path ≤ 2× shortest → O(log n) height.
- **"AVL vs Red-Black — when each?"** → AVL for lookup-heavy (shorter), Red-Black for update-heavy / general use (fewer rotations); RB is the library default.
- **"Why not just use a plain BST?"** → it degrades to O(n) on sorted/adversarial input.

### 8.2 Follow-up questions to anticipate
- "What's the **height bound** for each?" → AVL ≤ 1.44 log n; RB ≤ 2 log(n+1).
- "How many **rotations** per insert/delete?" → AVL: 1 on insert, up to O(log n) on delete; RB: ≤ 2 insert, ≤ 3 delete.
- "Which real systems use these?" → Red-Black: C++ `std::map`/`set`, Java `TreeMap`/`TreeSet`, Linux kernel scheduler/timers.
- "How would you support **rank/kth** in O(log n)?" → **augment** nodes with subtree sizes (order-statistic tree).
- "What's the Python tool?" → `sortedcontainers` (and *why* you wouldn't hand-roll RB).

### 8.3 Edge cases to handle proactively
- **Empty tree / single node**; inserting into an empty tree.
- **Duplicate keys** — policy (reject / count) as in Topic 12.
- **The double-rotation cases** (LR/RL) — the ones people get wrong.
- **Deletion rebalancing** — more complex than insertion (multiple rotations up the path).
- **Height/metadata updates** — easy to forget after a rotation.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Forgetting to **update heights** after a rotation | update the lower node first, then the new root |
| Choosing the wrong rotation case | LL/RR = single; **LR/RL = double** (inner grandchild → straighten first) |
| Assuming delete is as cheap as insert (AVL) | delete may need **O(log n)** rotations up the path |
| Thinking a rotation can break sorted order | it **can't** — inorder is invariant (sanity check) |
| Confusing balanced BST with a heap | BST = full order + O(log n) search; heap = partial order + O(n) search |
| Hand-rolling Red-Black in an interview unprompted | usually conceptual; in Python use `sortedcontainers` |
| Mixing up edge "black-height" / NIL handling (RB) | NIL leaves are black; black-height counts black nodes on a path |
| Ignoring the **duplicates** policy | decide reject/count up front |

### 8.5 Phrases that score points
- "A **rotation** is O(1) and **preserves the inorder order**, so it rebalances without breaking the BST property."
- "AVL keeps the balance factor within ±1; Red-Black's five properties bound the longest path to **twice** the shortest — both give **O(log n) worst case**."
- "**AVL** is shorter (faster reads); **Red-Black** does fewer rotations (faster writes) — which is why the **standard libraries use Red-Black**."
- "In Python I'd use **`sortedcontainers`** rather than re-implement a balanced tree."

---

## 9. Variations

### 9.1 AVL vs Red-Black (the headline pair)
Covered above: strict vs loose balance; reads vs writes; height vs 1-color-bit; AVL for lookup-heavy, Red-Black as the general-purpose library default.

### 9.2 B-tree / B+tree (multiway, disk-resident)
**High-fanout** balanced search trees storing many keys per node to **minimize disk/SSD block reads** — the structure behind database and filesystem **indexes**. Same ordered-search idea, tuned for block storage rather than RAM.

### 9.3 Equivalences and cousins
- A **Red-Black tree is isomorphic to a 2-3-4 tree** (and a left-leaning RB tree to a 2-3 tree) — a clean way to understand RB invariants.
- **Treap:** BST by key + heap by random priority → expected O(log n), very simple to code.
- **Splay tree:** moves accessed nodes to the root → amortized O(log n), excellent for skewed access locality.
- **Scapegoat tree:** rebuilds an unbalanced subtree occasionally; **no per-node balance metadata**.
- **Weight-balanced (BB[α]) trees:** balance by subtree *sizes* (naturally support order statistics).

### 9.4 Skip list (a non-tree alternative — Topic 06)
A probabilistic, layered linked list giving **expected O(log n)** with simpler code than RB; used by **Redis sorted sets**. A frequent "balanced-tree alternative" answer.

### 9.5 Augmented balanced trees
Add per-node fields (subtree **size** → order statistics/rank; subtree **max/min** → interval overlap) to support range/rank queries in O(log n). The balanced-tree analogue of Fenwick/segment trees (15/16) for *dynamic ordered keys*.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| General-purpose ordered map with guarantees | Red-Black (library) / `SortedDict` |
| Lookup-heavy ordered set | AVL |
| Disk/DB index | B-tree / B+tree |
| Simple probabilistic O(log n) | skip list / treap |
| Skewed access locality | splay tree |
| Pure unordered lookup | hash table (05) — O(1) |

---

## 10. Connections

```
BALANCED TREES (13)  ── self-balancing BSTs, O(log n) GUARANTEED ──┐
   │                                                                │
   ├── FIX the BST (12) skew problem via ROTATIONS (O(1), preserve inorder)
   │       AVL  = strict height balance  · Red-Black = loose color balance
   │                                                                │
   ├── GENERALIZE to B-trees / B+trees → database & filesystem indexes
   │                                                                │
   ├── POWER standard libraries: C++ std::map/set, Java TreeMap/TreeSet,
   │       Linux kernel structures (timers, scheduler)              │
   │                                                                │
   ├── AUGMENTED (subtree sizes) → order statistics, akin to Fenwick (16)/Segment (15)
   │                                                                │
   ├── vs Heaps (10): full order + O(log n) search  vs  partial order + O(1) min
   ├── vs Hashing (05): ordered O(log n)            vs  unordered O(1)
   └── ALTERNATIVE: Skip lists (06) — probabilistic O(log n), simpler
```

**Mantra:** *Need ordered operations with a worst-case O(log n) guarantee → a balanced BST. The engine is the rotation (O(1), inorder-preserving). AVL = faster reads, Red-Black = faster writes and the library default. In Python, use `sortedcontainers`.*

---

## 11. Mathematical Foundation

### 11.1 Why an AVL tree's height is ≤ ~1.44 log n (Fibonacci argument)
Let `N(h)` be the **minimum** number of nodes in an AVL tree of height `h`. To be as sparse as possible, one subtree has height `h−1` and the other `h−2` (the most imbalance AVL allows), so:
```
N(h) = N(h−1) + N(h−2) + 1,   with N(0)=0 (or 1) and N(1)=1.
```
This is the **Fibonacci recurrence** (plus 1): `N(h) = F(h+2) − 1`. Since `F(k) ≈ φᵏ/√5` with `φ = (1+√5)/2 ≈ 1.618`, we get `n ≥ N(h) ≈ φʰ/√5 − 1`, and solving for `h`:
```
h ≤ log_φ(n) · (1 + o(1)) ≈ 1.4404 · log₂ n.
```
So an AVL tree of `n` nodes has height **at most ~1.44 log₂ n** — strictly logarithmic, hence all operations are O(log n).

### 11.2 Why a Red-Black tree's height is ≤ 2 log(n+1) (black-height argument)
Let the **black-height** `bh(x)` be the number of black nodes on any path from `x` down to a leaf. By induction, a subtree rooted at `x` contains at least `2^{bh(x)} − 1` internal nodes (each black level at least doubles the minimum count). Property 4 (no red-red) means **at most half** the nodes on any root-to-leaf path are red, so the **height `h ≤ 2·bh(root)`**. Combining:
```
n ≥ 2^{bh(root)} − 1 ≥ 2^{h/2} − 1   ⟹   h ≤ 2·log₂(n + 1).
```
So a Red-Black tree's height is **at most `2 log₂(n+1)`** — logarithmic (a bit taller than AVL, the price for fewer rotations).

### 11.3 Rotations preserve the BST order (inorder invariant)
Take a left rotation at `x` with right child `y` and subtrees `T1 < x < T2 < y < T3`. **Before:** inorder is `T1, x, T2, y, T3`. **After:** `y` is the root with left child `x` (whose children are `T1`, `T2`) and right subtree `T3`, giving inorder `T1, x, T2, y, T3` — **identical**. Because the inorder sequence is unchanged, the BST ordering property is preserved, so a rotation can always be applied safely to rebalance. (Right rotation is the mirror.) This is *why* rotations are the legal atomic move.

### 11.4 Worst-case vs amortized balance
AVL and Red-Black both give **worst-case O(log n) height** at all times. They differ in **rotation work per update**: AVL does up to O(log n) rotations on deletion (strict balance is costly to maintain), whereas Red-Black does **O(1) amortized** rotations (≤2 insert, ≤3 delete). Splay trees, by contrast, give only **amortized** O(log n) per operation (a single operation can be O(n)) — a different guarantee suited to locality-of-reference workloads.

---

## 12. Problem-Solving Framework

```
STEP 1 — DO YOU NEED A WORST-CASE GUARANTEE?
   Ordered ops (min/max, successor, range, kth, sorted iteration) AND a hard
   O(log n) bound (adversarial/sorted input possible)? → a BALANCED BST.
   (Average-case okay & order needed → a plain BST may suffice, but risky.)

STEP 2 — IN PRACTICE, REACH FOR THE LIBRARY
   Python: sortedcontainers (SortedList/Dict/Set). C++/Java: std::map / TreeMap
   (Red-Black under the hood). Don't hand-roll AVL/RB unless explicitly asked.

STEP 3 — IF ASKED TO IMPLEMENT
   Implement rotations first (O(1), inorder-preserving). For AVL: BST insert →
   update heights bottom-up → apply LL/RR/LR/RL by shape. (RB: insert red, fix
   red-red by recolor/rotate, root black.)

STEP 4 — AUGMENT IF NEEDED
   For rank/kth/order statistics, store subtree SIZES per node (O(log n) queries).
   For interval overlap, store subtree max endpoints.

STEP 5 — VERIFY
   Confirm O(log n) worst case (height bound), rotations preserve sorted order,
   heights/colors updated after each edit, and duplicates policy is defined.
```

---

## 13. Practice Problems

> Most "balanced tree" interview value is **conceptual** plus **applying** a `SortedList`/order-statistic tree. These problems exercise that.

### Easy
1. **Explain & implement left/right rotations.** *Why here:* the foundational primitive. *Key insight:* rewire three links; **inorder must be unchanged**.
2. **Compute the balance factor / check if a tree is height-balanced.** *Why here:* the AVL invariant. *Key insight:* bottom-up height; `|BF| ≤ 1` at every node.
3. **Use `SortedList` to maintain a running sorted collection.** *Why here:* the practical Python tool. *Key insight:* `add`/`bisect` give O(log n) insertion and rank.
4. **Convert Sorted Array to (balanced) BST.** *Why here:* balance by construction (bridges Topic 12). *Key insight:* middle-as-root yields a height-balanced tree without rotations.

### Medium
5. **AVL Insert (the four cases).** *Why here:* the canonical "implement a balanced tree" task. *Key insight:* update heights up the path; choose LL/RR/LR/RL by where the insert landed.
6. **Count of Smaller Numbers After Self.** *Why here:* dynamic order statistics. *Key insight:* insert from the right into an order-statistic structure (`SortedList`/augmented BST), querying rank → O(n log n).
7. **Data Stream as Disjoint Intervals / Range Module.** *Why here:* ordered intervals with insert/query. *Key insight:* a `SortedList`/balanced BST keyed by interval endpoints, merging neighbors.
8. **Contains Duplicate III (values within k indices and t value-range).** *Why here:* a sliding window + ordered set. *Key insight:* keep a window in a `SortedList`; query the floor/ceiling within `t`.

### Hard
9. **Sliding Window Median.** *Why here:* needs an *ordered* multiset with deletion. *Key insight:* a `SortedList` supports O(log n) insert/remove and O(1) median by index — cleaner than two heaps with lazy deletion (Topic 10).
10. **The Skyline Problem / Falling Squares.** *Why here:* sweep-line with an active ordered set / coordinate map. *Key insight:* a balanced BST (or `SortedDict`) tracks current heights at event points.
11. **Count of Range Sum.** *Why here:* prefix sums + order statistics. *Key insight:* for each prefix, count earlier prefixes in a value range using an order-statistic structure (or merge sort / Fenwick, 16).
12. **Design a key-value store with `ceiling`/`floor`/range and worst-case guarantees.** *Why here:* the explicit "why Red-Black" design question. *Key insight:* a balanced BST gives O(log n) ordered queries with hard bounds a hash map can't.

**Difficulty progression:** Easy = rotations, the balance invariant, and using `SortedList` → Medium = implementing AVL insert and applying order-statistic/interval structures → Hard = sweep-line and order-statistic problems where an ordered, guaranteed-O(log n) structure is the clean solution.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Balanced BSTs **guarantee O(log n)** by rebalancing after every edit → fixes the plain BST's O(n) skew.
- The engine is the **rotation**: O(1), **preserves inorder** (sorted order unchanged).
- **AVL** = strict height balance (`|BF| ≤ 1`, four rotation cases) → **shorter → faster reads**.
- **Red-Black** = five color properties (no red-red, equal black-height) → **fewer rotations → faster writes**; it's the **library default** (`std::map`, `TreeMap`, Linux kernel).
- Python has no built-in balanced BST → use **`sortedcontainers`**.

### ⏳ 5-Minute Revision
- **Rotations:** left/right, mirror images, O(1), keep the BST order. The universal rebalancing move.
- **AVL:** balance factor = h(left) − h(right) ∈ {−1,0,+1}; rebalance via **LL (right), RR (left), LR (left+right), RL (right+left)**. Insert ≤ 1 rotation; **delete up to O(log n)**. Height ≤ **1.44 log n**.
- **Red-Black properties:** (1) red/black (2) root black (3) NIL black (4) **no red-red** (5) equal **black-height**. ⇒ longest path ≤ 2× shortest ⇒ height ≤ **2 log(n+1)**. Insert ≤ 2 rotations, delete ≤ 3; new node red, root forced black.
- **AVL vs RB:** strict vs loose; shorter vs taller; faster reads vs faster writes; height/BF vs **1 color bit**; RB = general-purpose/libraries.
- **Costs:** search/insert/delete **O(log n) worst case**; rotation O(1); space O(n).
- **Augment** with subtree sizes → order statistics (rank/kth) in O(log n).
- **Alternatives:** B-trees (disk), treap/splay/scapegoat, **skip list** (probabilistic).

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Why not a plain BST?" | it degrades to **O(n)** on sorted/adversarial input. |
| What's a rotation? | O(1) local rearrangement that **preserves inorder**; rebalances. |
| AVL balance | balance factor ∈ {−1,0,+1}; LL/RR single, **LR/RL double** rotations. |
| Red-Black guarantee | 5 properties ⇒ longest path ≤ 2× shortest ⇒ **O(log n)**. |
| AVL vs Red-Black | AVL faster reads (shorter); RB faster writes (fewer rotations), library default. |
| Real systems | RB: `std::map`/`set`, `TreeMap`/`TreeSet`, Linux kernel. |
| Rank / kth with updates | **augment** nodes with subtree sizes. |
| Python ordered structure | **`sortedcontainers`** (don't hand-roll RB). |
| Disk/DB index | **B-tree / B+tree**. |
| Simpler O(log n) alternative | **skip list** / treap. |

**Golden rules:**
1. Balanced BSTs **guarantee O(log n)** by restoring a balance invariant after each edit.
2. The **rotation** is the O(1) primitive — and it **preserves sorted order**.
3. **AVL** = strict balance, faster reads; **Red-Black** = fewer rotations, faster writes & the library default.
4. Height bounds: **AVL ≤ 1.44 log n, Red-Black ≤ 2 log(n+1)** — both logarithmic.
5. In practice, **use the library** (`sortedcontainers` / `std::map` / `TreeMap`); augment with subtree sizes for order statistics.

---

*End of Topic 13 — Balanced Trees. Type `CONTINUE` for Topic 14 — Tries (prefix trees): character-indexed nodes, O(L) insert/search by word length, autocomplete and prefix queries, and the space/time trade-offs vs hashing.*
