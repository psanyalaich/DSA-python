# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–11 | Heaps · Trees | ✅ done |
| **12** | **Binary Search Trees** | ✅ **this file** |
| 13 | Balanced Trees (AVL, Red-Black) | ⬜ next (type `CONTINUE`) |
| 14–37 | … (Tries → Mathematical Algorithms) | ⬜ |

---

# Topic 12 — Binary Search Trees (BST)

> Binary search **made into a living structure**. A BST keeps keys ordered so that search, insert, and delete are **O(log n)** *and* you also get ordered superpowers a hash table can't give: min/max, predecessor/successor, floor/ceiling, range queries, and **sorted iteration via inorder traversal**. The catch — and the reason Topic 13 (self-balancing trees) exists — is that a **naively built BST can degenerate to O(n)** if keys arrive in sorted order.

---

## 1. What Is It?

### Formal definition
A **binary search tree** is a binary tree (Topic 11) satisfying the **BST ordering property** at *every* node:
> For a node with key `k`: **all keys in its left subtree are `< k`, and all keys in its right subtree are `> k`** — recursively, for the *entire* subtree, not just the immediate children.

It implements a **dynamic ordered set/map**: a collection that stays sorted while supporting fast insertion and deletion.

### Intuition
A BST is **binary search baked into the structure**. At each node you compare your target to the key and go **left (smaller)** or **right (larger)**, discarding the other subtree — exactly like halving a sorted array, except the structure is *mutable*: you can insert and delete without re-sorting.

### Real-world analogy
- **"Guess my number" (higher/lower):** each guess halves the remaining range — a BST is that game frozen as a tree.
- **A dictionary you open in the middle:** the word you want is earlier or later, so you discard half each time.
- **A sorted filing cabinet** that lets you insert a new folder in its correct place without reshuffling everything.

### Why it exists
1. **O(log n) search/insert/delete *with order*** — unlike a hash table, a BST keeps keys sorted, so you also get min/max, successor/predecessor, and ranges efficiently.
2. **Dynamic sorted data** — a sorted *array* is great for lookup but O(n) to insert/delete; a BST keeps the sortedness while making edits O(log n) (when balanced).
3. **Inorder = sorted, for free** — one traversal yields all keys in order, the basis for range and rank queries.
4. **The base for self-balancing structures** — AVL, Red-Black, B-trees (Topics 13 and databases) are all BSTs with extra machinery to *guarantee* O(log n).

---

## 2. Core Theory

### 2.1 The BST invariant (and the #1 mistake)
At **every** node `N`: every key in `N`'s **left subtree** `< N.key <` every key in `N`'s **right subtree**.

> ⚠️ **The most common bug:** validating only against the *immediate children* (`left.key < node.key < right.key`). That's **wrong** — the property is about the **entire subtree**. A node deep in the left subtree could violate the ancestor's bound while satisfying its parent. Correct validation passes a **(lo, hi) range** down the recursion (§4.3).

### 2.2 Consequence #1 — inorder traversal is sorted
An **inorder** traversal (Left → Node → Right) of a BST visits keys in **strictly increasing order**. This is the BST's behavioral signature: "BST + sorted/kth/validate/range" almost always means *use inorder*. (Proof in §11.1.)

### 2.3 Consequence #2 — search is binary-search-like
To find `k`: compare with the current node; if equal, done; if `k` is smaller, recurse **left**; if larger, recurse **right**. Each step **eliminates one entire subtree**, so search visits one root-to-leaf path → **O(height)**.

### 2.4 The operations

| Operation | How | Cost |
|---|---|---|
| **search** | compare & descend left/right | O(h) |
| **insert** | search for the spot, attach as a **new leaf** | O(h) |
| **min / max** | go all the way **left / right** | O(h) |
| **successor / predecessor** | next/previous key in sorted order | O(h) |
| **delete** | three cases (§2.5) | O(h) |
| **inorder** (all keys sorted) | full traversal | O(n) |
| **floor / ceiling / rank / kth** | guided descent (often augmented) | O(h) |

### 2.5 Deletion — the only tricky operation (three cases)
To delete a node, first find it (O(h)), then:
1. **Leaf (no children):** just remove it (set parent's pointer to `None`).
2. **One child:** **splice** — replace the node with its single child.
3. **Two children:** replace the node's key with its **inorder successor** (the **minimum of the right subtree**) — or symmetrically its **predecessor** (max of the left subtree) — then **delete that successor**, which has at most one child, reducing to case 1 or 2.

The successor is chosen because it's the smallest key still larger than everything in the left subtree, so swapping it in **preserves the BST property**.

### 2.6 The fatal weakness: height depends on insertion order
A BST's cost is **O(height)**, and height depends entirely on the **order keys were inserted**:
- **Random / balanced insertion** → height `~log n` → **O(log n)** operations.
- **Sorted (or reverse-sorted) insertion** → each key becomes the right (or left) child of the last → a **degenerate, linked-list-shaped tree** of height `n − 1` → **O(n)** operations.

This is catastrophic and **not rare** (sorted input is common). It's the entire motivation for **self-balancing BSTs (Topic 13)**, which rebalance on every insert/delete to *guarantee* O(log n) height.

---

## 3. Visual Understanding

### 3.1 The ordering property (whole subtrees, not just children)
```
            8
          /   \
        3      10
       / \        \
      1   6       14
         / \      /
        4   7   13

node 8: left subtree {3,1,6,4,7} ALL < 8 ; right {10,14,13} ALL > 8
node 3: left {1} < 3 < right {6,4,7}
⚠ the bound is the ENTIRE subtree — 7 (< 8) sits in 8's left subtree, valid;
  if 7 were 9, it'd violate 8's bound even though 6 < 9 ... wait — it'd be invalid.
```

### 3.2 Inorder traversal = sorted order
```
inorder (Left, Node, Right) of the tree above:
   1  3  4  6  7  8  10  13  14      ← strictly increasing ✓
This is the defining behavioral signature of a BST.
```

### 3.3 Search for `6` — one root-to-leaf path
```
8 : 6 < 8 → go LEFT
3 : 6 > 3 → go RIGHT
6 : found!                 (2 comparisons; path length = O(h))
```

### 3.4 Insert `5` (always becomes a leaf)
```
8 → 5<8 left → 3 → 5>3 right → 6 → 5<6 left → empty → attach 5
          6
         / \
        5   7        (5 added as the left child of 6)
```

### 3.5 Delete a two-children node (delete `3`)
```
node 3 has children {1} and {6,4,7}.
inorder successor = min of right subtree = 4.
copy 4 into the node, then delete the original leaf 4:

        8                         8
      /   \                     /   \
     3     10        →         4     10
    / \       \              / \       \
   1   6      14            1   6      14
      / \     /                  \     /
     4   7  13                    7  13
```

### 3.6 Balanced vs skewed — *insertion order* decides
```
INSERT 4,2,6,1,3,5,7 (balanced)        INSERT 1,2,3,4,5 (SORTED → disaster)
        4                              1
       / \                              \
      2   6      height ≈ log n          2
     / \ / \                              \
    1  3 5  7                              3   ← degenerates into a
                                            \    linked list
                                             4   height = n−1 → O(n) ops
                                              \
                                               5
```

---

## 4. Python Implementation

> Python has **no built-in BST** (`dict`/`set` are hash tables). You implement one, or use `sortedcontainers` (§4.4) in practice.

### 4.1 Beginner — node + search + insert

```python
class TreeNode:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None

def search(root, key):                  # O(h): compare & descend
    node = root
    while node:
        if key == node.key:
            return node
        node = node.left if key < node.key else node.right
    return None

def insert(root, key):                  # O(h): attach as a new leaf
    if root is None:
        return TreeNode(key)
    if key < root.key:
        root.left = insert(root.left, key)
    elif key > root.key:
        root.right = insert(root.right, key)
    # equal key → ignore (duplicate policy; could keep a count instead)
    return root
```

### 4.2 Interview — full BST class with the three-case delete

```python
class BST:
    def __init__(self):
        self.root = None

    # ---- search (iterative) ----
    def search(self, key):              # O(h)
        node = self.root
        while node and node.key != key:
            node = node.left if key < node.key else node.right
        return node

    # ---- insert ----
    def insert(self, key):              # O(h)
        self.root = self._insert(self.root, key)
    def _insert(self, node, key):
        if node is None:
            return TreeNode(key)
        if key < node.key:
            node.left = self._insert(node.left, key)
        elif key > node.key:
            node.right = self._insert(node.right, key)
        return node                      # duplicates ignored

    # ---- min (leftmost) ----
    def _min_node(self, node):           # O(h)
        while node.left:
            node = node.left
        return node

    # ---- delete (the three cases) ----
    def delete(self, key):               # O(h)
        self.root = self._delete(self.root, key)
    def _delete(self, node, key):
        if node is None:
            return None
        if key < node.key:
            node.left = self._delete(node.left, key)
        elif key > node.key:
            node.right = self._delete(node.right, key)
        else:                            # found the node to remove
            if node.left is None:        # case 1/2: 0 or only-right child
                return node.right
            if node.right is None:       # case 2: only-left child
                return node.left
            # case 3: two children → replace with inorder successor
            succ = self._min_node(node.right)   # smallest key in right subtree
            node.key = succ.key                 # copy successor's key up
            node.right = self._delete(node.right, succ.key)  # delete the successor
        return node

    # ---- inorder → sorted keys ----
    def inorder(self):                   # O(n)
        out = []
        def walk(n):
            if n:
                walk(n.left); out.append(n.key); walk(n.right)
        walk(self.root)
        return out
```
**Why the delete is structured this way:** cases 1–2 are simple splices; case 3 swaps in the **inorder successor** (min of the right subtree) — the unique key that keeps everything in the left subtree smaller and everything else in the right subtree larger — then recursively deletes that successor (which can't have a left child, so it falls into case 1/2).

### 4.3 Optimized — validate, kth-smallest, LCA, and balanced build

```python
# VALIDATE a BST — pass a (lo, hi) RANGE down (NOT just compare children!)
def is_valid_bst(root):
    def valid(node, lo, hi):
        if not node:
            return True
        if not (lo < node.key < hi):        # must lie strictly inside the inherited range
            return False
        return (valid(node.left, lo, node.key) and    # left tightens the upper bound
                valid(node.right, node.key, hi))       # right tightens the lower bound
    return valid(root, float("-inf"), float("inf"))

# Kth SMALLEST — iterative inorder, stop at the kth visit (O(h + k))
def kth_smallest(root, k):
    stack, node = [], root
    while node or stack:
        while node:
            stack.append(node); node = node.left   # dive left
        node = stack.pop()
        k -= 1
        if k == 0:
            return node.key
        node = node.right

# LOWEST COMMON ANCESTOR in a BST — uses ordering to descend in O(h)
def lca_bst(root, p, q):
    node = root
    while node:
        if p < node.key and q < node.key:
            node = node.left              # both smaller → LCA is in the left subtree
        elif p > node.key and q > node.key:
            node = node.right             # both larger  → right subtree
        else:
            return node                   # split point (p ≤ node ≤ q) → the LCA

# Build a BALANCED BST from a sorted array — middle element as root
def sorted_to_bst(nums):
    def build(lo, hi):
        if lo > hi:
            return None
        mid = (lo + hi) // 2              # middle keeps subtrees balanced
        node = TreeNode(nums[mid])
        node.left  = build(lo, mid - 1)
        node.right = build(mid + 1, hi)
        return node
    return build(0, len(nums) - 1)
```

### 4.4 Python reality & tricks

| Pattern / pitfall | Note |
|---|---|
| **no built-in BST** | `dict`/`set` are hash tables; for an ordered structure use `sortedcontainers` |
| `from sortedcontainers import SortedList, SortedDict, SortedSet` | the practical "BST": O(log n) add/remove/search, indexing, `bisect_left` (B-tree-ish internally) |
| `import bisect` | `bisect_left`/`insort` for binary search on a plain sorted list (search O(log n), but **insert O(n)** from shifting) |
| **validate with a range, not children** ⚠️ | pass `(lo, hi)` down — comparing only immediate children is wrong |
| inorder = sorted | the go-to for "kth / validate / range" on a BST |
| **sorted insertion → skewed tree** ⚠️ | O(n) operations; balance (Topic 13) or build from a sorted array via the middle |
| duplicates policy | decide up front: reject / count field / consistent side |
| recursion on a skewed BST ⚠️ | depth n → `RecursionError`; prefer iterative search/insert for huge/degenerate trees |

---

## 5. Complexity Analysis

| Operation | Balanced | Worst (skewed) | Space | Why |
|---|---|---|---|---|
| Search | **O(log n)** | **O(n)** | O(h) | descend one root-to-leaf path = O(h) |
| Insert | **O(log n)** | **O(n)** | O(h) | search + attach a leaf |
| Delete | **O(log n)** | **O(n)** | O(h) | search + reconnect (successor swap) |
| Min / Max | **O(log n)** | **O(n)** | O(h) | leftmost / rightmost node |
| Successor / Predecessor | **O(log n)** | **O(n)** | O(h) | one path |
| Floor / Ceiling / Rank | **O(log n)** | **O(n)** | O(h) | guided descent (rank needs augmentation) |
| Inorder (emit all sorted) | O(n) | O(n) | O(h) | visit every node once |

**Everything is O(height).** Because each comparison discards one subtree, search-like operations cost `O(h)`. With a **balanced** tree `h = O(log n)`; with a **skewed** tree `h = O(n)`. **That gap is the whole story of BSTs.** Recursive operations also use `O(h)` stack space, so a skewed tree risks recursion-depth overflow in Python.

**BST vs the alternatives:**

| | BST (unbalanced) | **Balanced BST (13)** | Hash table (05) | Sorted array |
|---|---|---|---|---|
| search | O(log n) → **O(n)** | **O(log n)** | **O(1)** avg | O(log n) |
| insert / delete | O(log n) → **O(n)** | **O(log n)** | **O(1)** avg | O(n) |
| min / max | O(h) | O(log n) | O(n) | **O(1)** |
| successor / predecessor | O(h) | O(log n) | O(n) | O(log n) |
| ordered iteration | ✅ inorder | ✅ | ❌ | ✅ |
| range / rank queries | ✅ | ✅ | ❌ | ✅ |
| **worst-case guarantee** | ❌ (skew) | ✅ | ❌ (collisions) | — |

**Takeaways:** a BST buys you **ordered operations** at O(log n) — *if balanced*. A **hash table wins for pure lookup** (O(1)) but loses all ordering. A **sorted array** is great for static lookup but O(n) to mutate. **Balanced BSTs (13)** remove the BST's only flaw by guaranteeing O(log n) height.

---

## 6. Dry Runs

### 6.1 Insert sequence `5, 3, 8, 1, 4, 7` (balanced-ish)

```
insert 5 → root 5
insert 3 → 3<5 → left of 5
insert 8 → 8>5 → right of 5
insert 1 → 1<5 left → 1<3 left of 3
insert 4 → 4<5 left → 4>3 right of 3
insert 7 → 7>5 right → 7<8 left of 8
            5
          /   \
         3     8
        / \   /
       1   4 7
inorder: 1 3 4 5 7 8   ← sorted ✓
```

### 6.2 Search for `7` then `6` (present vs absent)

```
search 7: 5 (7>5 →R) → 8 (7<8 →L) → 7 found.   path = [5,8,7]
search 6: 5 (6>5 →R) → 8 (6<8 →L) → 7 (6<7 →L) → None → NOT FOUND
```

### 6.3 Delete the two-children node `5` (the root)

```
delete 5: two children. inorder successor = min(right subtree of 5) = 7.
copy 7 into the root, delete original 7 (a leaf):
            7
          /   \
         3     8
        / \
       1   4
inorder: 1 3 4 7 8  (still sorted ✓, BST property preserved)
```

### 6.4 Sorted insertion → degenerate tree

```
insert 1,2,3,4 (sorted):
1 → 2 (2>1, right) → 3 (right of 2) → 4 (right of 3)
   1
    \
     2
      \
       3
        \
         4      height 3 = n−1 → search/insert/delete now O(n)
```

---

## 7. Patterns Recognition

### 7.1 The BST signals

| Pattern | Trigger / clue | Technique |
|---|---|---|
| **Dynamic sorted set/map** | "insert/delete while keeping sorted order", "ordered set" | a (balanced) BST / `SortedList` |
| **kth smallest / largest** | "kth smallest in a BST", "find median dynamically" | inorder (stop at k); or **augment with subtree sizes** for O(log n) |
| **Predecessor / successor / floor / ceiling** | "next greater key", "largest ≤ x", "closest value" | guided descent using the ordering |
| **Range / count in [lo, hi]** | "how many keys between a and b", "range sum" | inorder within bounds; or augmented BST |
| **Validate / repair** | "is this a valid BST", "recover swapped nodes" | **inorder must be strictly increasing** |
| **LCA in a BST** | "lowest common ancestor" (keys ordered) | descend: both <node → left, both >node → right, else split = LCA |
| **Build balanced** | "convert sorted array/list to BST" | recursive **middle-as-root** |

### 7.2 Keywords & hidden clues
- "**sorted order + dynamic insert/delete**" → BST / `SortedList` (a sorted *array* would be O(n) to mutate).
- "**kth smallest/largest**", "**rank of x**", "**median of a stream that supports deletion**" → BST (often **augmented with subtree sizes**).
- "**predecessor / successor / floor / ceiling / closest**" → BST ordering descent.
- "**validate BST / recover BST / inorder**" → inorder is strictly increasing.
- "**count/keys in a range [lo, hi]**" → BST range traversal (or Fenwick/segment tree, 15/16).
- "**lowest common ancestor**" with ordered keys → the BST split-point trick (O(h)).
- *Anti-signal:* if **order doesn't matter** and you only need membership/lookup → a **hash table** (O(1)) beats a BST.

### 7.3 The golden BST rules
> **"BST + sorted / kth / validate / range" ⇒ think inorder.** Validate with a **(lo, hi) range**, never just children. Remember a plain BST is **O(log n) only if balanced** — sorted input degenerates it to O(n), so reach for a balanced BST / `SortedList`, or build from a sorted array via the **middle element**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Validate Binary Search Tree** — the range method (the classic "did you fall for the children-only check?" test).
- **Kth Smallest Element in a BST** — inorder (with the follow-up: augment with subtree sizes for repeated queries).
- **Lowest Common Ancestor of a BST** — exploit ordering for an O(h) descent.
- **Insert into / Delete Node in a BST** — especially the **two-children delete**.
- **Convert Sorted Array to BST** — middle-as-root for balance.
- **Inorder Successor in BST**, **Range Sum of BST**, **Trim a BST**.

### 8.2 Follow-up questions to anticipate
- "What's the **worst case**, and when?" → **O(n)** on a skewed tree (e.g., sorted insertion).
- "How do you **guarantee O(log n)**?" → a self-balancing BST (AVL/Red-Black, Topic 13).
- "Make kth-smallest **O(log n)** for many queries." → **augment** nodes with subtree sizes (order-statistic tree).
- "How do you handle **duplicates**?" → reject, keep a count, or fix a consistent side.
- "Do it **iteratively**." → loop-based search/insert (avoids recursion depth on skewed trees).
- "BST or **hash table** here?" → hash for unordered O(1) lookup; BST for ordered/range/successor queries.

### 8.3 Edge cases to handle proactively
- **Empty tree**; **single node**; **deleting the root**.
- **Skewed tree** (sorted insertion) → O(n) and recursion-depth risk.
- **Duplicates** — define the policy explicitly.
- **Two-children delete** — the case people get wrong; verify the BST property still holds.
- **Validation boundaries** — strict `<`/`>` (and watch `INT_MIN`/`INT_MAX` style edge values).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Validating with only immediate children | pass a **(lo, hi) range** down the recursion |
| Two-children delete done wrong | replace with **inorder successor** (min of right subtree), then delete it |
| Assuming a BST is balanced | it's **O(n)** if skewed; use a balanced BST / `SortedList`, or build via the middle |
| Building from sorted data by naive insertion | that **degenerates**; use the middle-as-root construction |
| Forgetting a **duplicates** policy | decide reject/count/side up front |
| Inorder-sorted assumption on a **non-BST** | inorder is sorted **only** for valid BSTs |
| Recursion on a huge/skewed BST | O(n) depth → `RecursionError`; go iterative |
| Using a BST when **order is irrelevant** | a hash table is O(1) — don't pay the log factor |

### 8.5 Phrases that score points
- "I'll validate by passing a **(lo, hi) range** down — checking only children misses deeper violations."
- "For the two-children delete I swap in the **inorder successor** (min of the right subtree), preserving the BST property."
- "A plain BST is **O(log n) only if balanced**; sorted input makes it O(n), so I'd use a **balanced BST** or `SortedList`."
- "For repeated kth-smallest queries I'd **augment nodes with subtree sizes** to get O(log n) order statistics."

---

## 9. Variations

### 9.1 Self-balancing BSTs (→ Topic 13)
**AVL** (strict height balance via rotations) and **Red-Black** (looser balance, fewer rotations — used in many standard libraries) **guarantee O(log n)** height regardless of insertion order. They're the production answer to the skew problem.

### 9.2 Augmented BST (order-statistic tree)
Store extra data per node — e.g., **subtree size** — to support **rank(key)** and **kth-smallest** in **O(log n)** (instead of O(n) inorder), or **interval/max** fields for range queries. This is the BST cousin of Fenwick/segment trees (15/16).

### 9.3 Other balancing schemes
- **Treap:** BST by key + heap by random priority → expected O(log n), simple to implement.
- **Splay tree:** moves accessed nodes to the root → great for skewed access patterns (amortized O(log n)).
- **Scapegoat tree:** rebuilds unbalanced subtrees occasionally; no per-node balance data.

### 9.4 B-tree / B+tree (disk & databases)
High-fanout balanced search trees that keep many keys per node to **minimize disk reads** — the backbone of database and filesystem indexes. Same ordered-search idea, tuned for block storage.

### 9.5 Duplicates & threaded BSTs
Handle duplicates with a **count field** (cleanest) or a consistent side convention. A **threaded BST** wires null pointers to inorder successors/predecessors for O(1)-space traversal (Topic 11's Morris idea).

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Ordered set/map with guaranteed O(log n) | balanced BST (AVL/Red-Black) / `SortedList` |
| Order statistics (rank, kth) in O(log n) | augmented BST (subtree sizes) / Fenwick (16) |
| Pure unordered lookup, fastest | hash table (05) — O(1) |
| Static sorted lookup only | sorted array + binary search (31) |
| Disk-resident index | B-tree / B+tree |
| Skewed access locality | splay tree |

---

## 10. Connections

```
BINARY SEARCH TREES (12)  ── ordered binary tree, O(h) ops ──┐
   │                                                          │
   ├── IS a Tree (11) + the ordering invariant; inorder = SORTED
   ├── APPLIES Binary Search (31) logic to a mutable structure
   │                                                          │
   ├── WEAKNESS (skew → O(n)) → fixed by Balanced Trees (13: AVL, Red-Black)
   │                                                          │
   ├── vs Heaps (10): heap = PARTIAL order, O(1) min, O(n) search;
   │                  BST  = FULL order, O(log n) everything (balanced)
   ├── vs Hashing (05): hash = O(1) UNORDERED; BST = O(log n) ORDERED + ranges
   │                                                          │
   ├── AUGMENTED (subtree sizes) → order statistics, akin to Fenwick (16)/Segment (15)
   └── Python: no built-in BST → sortedcontainers (SortedList/Dict/Set), bisect
```

**Mantra:** *Need ordered operations (min/max, successor, range, kth) with dynamic insert/delete → BST. "BST + sorted/kth/validate" → inorder. But a plain BST is O(log n) only if balanced — sorted input ruins it, so balance it (Topic 13). Order irrelevant? Use a hash table.*

---

## 11. Mathematical Foundation

### 11.1 Why inorder is sorted (structural induction)
Claim: inorder traversal of a BST emits keys in increasing order. **Base:** an empty tree emits nothing (trivially sorted). **Step:** inorder emits (inorder of left subtree) → node → (inorder of right subtree). By the BST property every left-subtree key `< node.key <` every right-subtree key, and by the inductive hypothesis each subtree's output is itself sorted. Concatenating *[everything < node]*, then *node*, then *[everything > node]* — each part sorted — yields a fully sorted sequence. ∎ This is *the* reason "BST + order" problems reduce to inorder.

### 11.2 Why search is O(height)
Each comparison sends you into exactly one child and **discards the other entire subtree**, so the search follows a single root-to-leaf path. Its length is at most the tree height `h`, giving **O(h)** — the BST analogue of binary search's `log n` halving (Topic 31). Insert and delete are search + O(1) local edits, so they're O(h) too.

### 11.3 Average vs worst height (why "usually fine, not guaranteed")
- **Worst case:** inserting keys in sorted (or reverse) order produces a chain of height `n − 1` → operations **O(n)**.
- **Average case:** for a BST built by inserting `n` distinct keys in **random** order, the **expected height is Θ(log n)** — precisely about `2.99 · ln n ≈ 4.31 · log₂ n`. So random data gives logarithmic performance, but **adversarial/sorted data is a disaster** — which is exactly why we need *guaranteed* balance (Topic 13), not just *probable* balance.

### 11.4 How many BSTs? — Catalan numbers again
The number of **structurally distinct BSTs** on `n` distinct keys equals the **n-th Catalan number** `C_n = C(2n, n)/(n+1)` (1, 1, 2, 5, 14, 42, …). Each key set admits `C_n` valid BST shapes (because once the shape is fixed, the keys' positions are forced by the ordering). This is the same Catalan sequence counting balanced parentheses (Topic 07) and binary-tree shapes (Topic 11), and it's the search space of "all unique BSTs" problems.

### 11.5 Successor/predecessor logic
The **successor** of a node is the **next-larger key**: if the node has a right subtree, it's the **minimum of that right subtree**; otherwise it's the **lowest ancestor for which the node lies in its left subtree** (you climb until you came up from a left child). Predecessor is the mirror image. Each is an O(h) walk and underlies floor/ceiling, range iteration, and inorder-successor problems.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS ORDER REQUIRED?
   Need min/max, successor/predecessor, floor/ceiling, range, kth, or sorted
   iteration WITH dynamic insert/delete? → BST. If order is irrelevant → hash table.

STEP 2 — WORRY ABOUT BALANCE
   Plain BST = O(log n) ONLY if balanced; sorted insertion → O(n). For guarantees
   use a balanced BST / SortedList; to build from sorted data use middle-as-root.

STEP 3 — PICK THE TECHNIQUE
   sorted / kth / validate / range   → INORDER (strictly increasing)
   successor / floor / ceiling / LCA → guided descent using the ordering
   rank / kth in O(log n) repeatedly → AUGMENT with subtree sizes
   delete                            → 3 cases (leaf / one child / successor swap)

STEP 4 — WRITE IT (mind the invariant)
   Validate with a (lo, hi) RANGE, not just children. Define the duplicates policy.
   Prefer iterative search/insert for very large or skewed trees (recursion depth).

STEP 5 — VERIFY COMPLEXITY & EDGES
   O(h): O(log n) balanced, O(n) skewed; space O(h). Edges: empty, single node,
   delete root, two-children delete, duplicates, strict comparison bounds.
```

---

## 13. Practice Problems

### Easy
1. **Search in a BST / Insert into a BST.** *Why here:* the core compare-and-descend. *Key insight:* go left if smaller, right if larger; insert becomes a new leaf.
2. **Minimum / Maximum in a BST.** *Why here:* the leftmost/rightmost walk. *Key insight:* min = keep going left; max = keep going right.
3. **Range Sum of BST.** *Why here:* pruned inorder. *Key insight:* skip subtrees entirely out of `[lo, hi]` using the ordering.
4. **Convert Sorted Array to BST.** *Why here:* balanced construction. *Key insight:* the **middle** element is the root → balanced height.

### Medium
5. **Validate Binary Search Tree.** *Why here:* the classic range-validation (and the children-only trap). *Key insight:* pass `(lo, hi)` down; every key must lie strictly inside.
6. **Kth Smallest Element in a BST.** *Why here:* inorder + the augmentation follow-up. *Key insight:* inorder yields sorted; stop at the kth; subtree sizes give O(log n) for repeated queries.
7. **Lowest Common Ancestor of a BST.** *Why here:* ordering-guided descent. *Key insight:* both keys smaller → go left; both larger → go right; otherwise you're at the split = LCA.
8. **Delete Node in a BST.** *Why here:* the three-case deletion. *Key insight:* leaf/one-child are splices; two children → replace with the inorder successor.
9. **Inorder Successor in BST / Trim a BST.** *Why here:* successor logic and structural pruning. *Key insight:* successor = min of right subtree, else the ancestor you turned left from; trimming reattaches the valid subtree.

### Hard
10. **Recover Binary Search Tree.** *Why here:* two nodes are swapped; find them via inorder. *Key insight:* in a sorted inorder sequence, the swapped pair are the out-of-order elements; swap them back (O(1) space with Morris).
11. **Count of Smaller Numbers After Self / Count of Range Sum.** *Why here:* order statistics via an **augmented BST** (or Fenwick/merge sort). *Key insight:* insert from the right, querying how many inserted keys are smaller — a rank query.
12. **Convert BST to Sorted Doubly Linked List / Binary Search Tree Iterator.** *Why here:* inorder made stateful/in-place. *Key insight:* an inorder walk relinks nodes (or an iterator exposes inorder one `next()` at a time using a stack, O(h) space, amortized O(1)).

**Difficulty progression:** Easy = compare-and-descend and balanced construction → Medium = range validation, inorder kth, ordering-guided LCA/successor, and the three-case delete → Hard = inorder-based repair and **augmented-BST order statistics**.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- BST = binary tree where **left subtree < node < right subtree** (whole subtrees) → search/insert/delete in **O(h)**.
- **Inorder traversal is sorted** — the BST's signature; use it for kth / validate / range.
- **O(log n) only if balanced;** **sorted insertion → skewed → O(n)** (the reason for Topic 13).
- **Delete:** leaf (remove) · one child (splice) · two children (**replace with inorder successor**).
- **Validate with a (lo, hi) range**, never just children. Python: no built-in BST → `sortedcontainers`.

### ⏳ 5-Minute Revision
- **Invariant (recursive):** every key in left subtree < node < every key in right subtree.
- **Two consequences:** inorder = sorted; search discards a subtree per step → O(h).
- **Ops & costs:** search/insert/delete/min/max/successor all **O(h)** → O(log n) balanced, **O(n) skewed**; inorder O(n); space O(h).
- **Two-children delete:** swap in the **min of the right subtree** (inorder successor), then delete it.
- **vs others:** heap = partial/O(1) min; **hash = O(1) unordered**; sorted array = O(1) min but O(n) insert; **balanced BST = O(log n) guaranteed + ordered**.
- **Augment with subtree sizes** → rank / kth in O(log n) (order-statistic tree).
- **Math:** inorder-sorted by induction; expected random height ≈ 2.99 ln n; worst n−1; #BST shapes on n keys = **Catalan** `C_n`.
- **Traps:** children-only validation; naive sorted insertion; two-children delete; duplicates policy; recursion depth on skewed trees.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Ordered set/map + dynamic edits | (balanced) BST / `SortedList`. |
| "BST + sorted / kth / validate / range" | **inorder** (strictly increasing). |
| Validate BST | pass a **(lo, hi) range** down — not just children. |
| Delete a node | 3 cases; two children → **inorder successor** swap. |
| kth smallest (repeated) | **augment** nodes with subtree sizes → O(log n). |
| LCA in a BST | descend: both < → left, both > → right, else = LCA. |
| Build balanced from sorted | **middle element as root**, recurse. |
| Worst case? | **O(n)** on a skewed (sorted-insertion) tree. |
| Guarantee O(log n)? | self-balancing BST (AVL / Red-Black, Topic 13). |
| Order irrelevant? | use a **hash table** (O(1)), not a BST. |

**Golden rules:**
1. **Left subtree < node < right subtree** (recursively) ⇒ **inorder is sorted**.
2. **Every operation is O(height):** O(log n) balanced, **O(n) skewed**.
3. **Validate with a range; delete two-children via the inorder successor.**
4. **Sorted insertion degenerates a BST** — balance it (Topic 13) or build via the middle.
5. **Ordered ops → BST; pure lookup → hash table** (don't pay the log factor for nothing).

---

*End of Topic 12 — Binary Search Trees. Type `CONTINUE` for Topic 13 — Balanced Trees (AVL & Red-Black): rotations, the balance invariants that force O(log n) height, and how the standard library's ordered maps actually work.*
