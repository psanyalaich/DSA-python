# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10 | Heaps | ✅ done |
| **11** | **Trees** | ✅ **this file** |
| 12 | Binary Search Trees | ⬜ next (type `CONTINUE`) |
| 13–37 | … (Balanced Trees → Mathematical Algorithms) | ⬜ |

---

# Topic 11 — Trees

> The first **non-linear** structure: a branching **hierarchy**. Trees model anything nested — file systems, org charts, parse trees, decision trees — and they're the gateway to a huge family: **BSTs (12)**, **balanced trees (13)**, **tries (14)**, **segment/Fenwick trees (15/16)**, and the graph-traversal algorithms (**DFS 19 / BFS 18**). The whole topic rests on two ideas: a tree is **recursively defined** (a root plus subtrees), and its **height determines the cost** of everything you do with it.

---

## 1. What Is It?

### Formal definition
A **tree** is a hierarchical (non-linear) data structure: a set of **nodes** connected by **edges** such that there is **one root**, every non-root node has **exactly one parent**, and there are **no cycles**. Equivalently, a tree is a **connected, acyclic graph**: with `n` nodes it has exactly `n − 1` edges, and there is a **unique path between any two nodes**.

A **binary tree** restricts each node to **at most two children** (conventionally `left` and `right`) — the form most algorithm problems use.

### Intuition
Picture an upside-down family tree: a single ancestor (root) at the top, branching downward, each person having one parent and any number of children, no one being their own ancestor (no cycles). Every node is itself the root of a smaller tree (its **subtree**) — which is exactly why recursion is the natural way to work with trees.

### Real-world analogy
- **A file system** — folders contain folders and files; one root (`/`), unique path to each file.
- **A company org chart** — one CEO, each employee one manager.
- **A book's table of contents** — parts → chapters → sections.
- **A decision tree** — each question branches to sub-questions until a leaf answer.

### Why it exists
1. **Hierarchy is everywhere** — nested/containment relationships need a branching structure, not a linear one.
2. **O(log n) operations when balanced** — a balanced tree of `n` items has height `~log n`, so search/insert/delete can be logarithmic (BSTs, Topic 12) — far better than a list's O(n).
3. **Recursive/nested data maps directly** — expressions, JSON/XML, syntax trees are trees by nature.
4. **The base for specialized power tools** — heaps, tries, segment trees, B-trees, and graph algorithms all build on tree structure.

---

## 2. Core Theory

### 2.1 A tree is a connected acyclic graph
With `n` nodes, a tree has exactly **`n − 1` edges**, is **connected** (you can reach any node from any other), and **acyclic** (no loops). Removing any edge disconnects it; adding any edge creates a cycle. There's a **unique path** between every pair of nodes — the property that makes hierarchical reasoning unambiguous.

### 2.2 Terminology (learn these — interviews use them precisely)

| Term | Meaning |
|---|---|
| **Root** | the single top node (no parent) |
| **Edge** | a link between a parent and a child |
| **Parent / Child** | adjacent nodes, one level apart |
| **Sibling** | nodes sharing the same parent |
| **Leaf (external)** | a node with **no children** |
| **Internal node** | a node with **at least one child** |
| **Subtree** | a node together with all its descendants |
| **Ancestor / Descendant** | any node on the path up to the root / down from a node |
| **Degree** | number of children a node has |
| **Depth** of a node | number of edges from the **root** to it (root = depth 0) |
| **Height** of a node | number of edges on the **longest path down to a leaf** (leaf = height 0) |
| **Height of the tree** | the height of the root |
| **Level** | all nodes at the same depth |

> ⚠️ **Depth vs height convention.** Here, both count **edges**: an empty tree has height **−1**, a single node has height **0**. Many problems (e.g., LeetCode "maximum depth") count **nodes**, so an empty tree is **0** and a single node is **1**. State your convention; off-by-one here is a classic bug.

### 2.3 Types of binary trees (precise definitions)

| Type | Definition | Notes |
|---|---|---|
| **Full (strict/proper)** | every node has **0 or 2** children | no node has a single child |
| **Complete** | all levels full **except possibly the last**, which is filled **left to right** | the **heap** shape (Topic 10); array-storable |
| **Perfect** | all internal nodes have 2 children **and** all leaves on the same level | has exactly `2^(h+1) − 1` nodes |
| **Balanced** | height is **O(log n)** | strict version (AVL): subtree heights differ by ≤ 1 |
| **Degenerate / skewed** | each node has **one** child | behaves like a **linked list**; height `n − 1` |

### 2.4 The central insight: **height drives cost**
Almost every tree operation costs **O(height)**. A **balanced** tree has height `O(log n)` → fast (O(log n)) search/insert/delete. A **skewed** tree has height `O(n)` → those same operations degrade to **O(n)**. This single fact is *why* Topic 13 (balanced trees: AVL, Red-Black) exists — to guarantee logarithmic height no matter the insertion order.

### 2.5 Two representations
- **Linked nodes** (general): a `TreeNode` with `val`, `left`, `right` (or a `children` list for n-ary trees). Flexible; the default for problems.
- **Array** (for **complete** trees only): store level-by-level so `parent(i)=(i−1)//2`, `left=2i+1`, `right=2i+2` — no pointers. This is exactly the **heap** trick (Topic 10); it's compact and cache-friendly but only fits complete trees.

### 2.6 Trees are recursive → recursion is the natural tool
A tree is *defined* as "a root plus its left and right subtrees, each itself a tree." So most tree algorithms follow the recursive template: handle the base case (`None`/leaf), recurse on the children, and combine. The recursion's call-stack depth equals the **tree height** (Topic 02), which is why skewed trees risk `RecursionError` in Python.

---

## 3. Visual Understanding

### 3.1 Anatomy of a tree
```
            (1)  ← root (depth 0, height 2)
           /   \
        (2)     (3)         ← internal nodes (depth 1)
        / \       \
     (4) (5)      (6)       ← leaves (depth 2, height 0)

parent of 4,5 = 2  ·  siblings: 4 & 5  ·  subtree(2) = {2,4,5}
ancestors(4) = {2,1}  ·  descendants(1) = everything
n = 6 nodes ⇒ 5 edges (always n − 1)
```

### 3.2 Binary tree, linked and array forms
```
LINKED                          ARRAY (only for COMPLETE trees)
        10                      index: 0   1   2   3   4
       /  \                            [10,  5, 15,  2,  7]
      5   15            left(i)=2i+1 · right(i)=2i+2 · parent=(i-1)//2
     / \
    2   7              (this is the heap representation, Topic 10)
```

### 3.3 The four traversals on one tree
```
        1
       / \
      2   3
     / \
    4   5

Preorder  (Node, Left, Right): 1 2 4 5 3   ← root first   (copy / serialize / prefix)
Inorder   (Left, Node, Right): 4 2 5 1 3   ← SORTED for a BST!  (Topic 12)
Postorder (Left, Right, Node): 4 5 2 3 1   ← root last    (delete / height / postfix)
Level-order (BFS):             1 2 3 4 5   ← by depth, uses a QUEUE
```

### 3.4 Balanced vs skewed — same `n`, wildly different height
```
BALANCED (height ≈ log n)        SKEWED / DEGENERATE (height n−1)
        4                         1
       / \                         \
      2   6                         2
     / \ / \                         \
    1  3 5  7                         3      ← effectively a linked list
   operations O(log n)                \
                                       4     operations O(n)
```

---

## 4. Python Implementation

### 4.1 Beginner — node + recursive traversals

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def preorder(node, out):            # Node → Left → Right
    if not node:                    # base case
        return
    out.append(node.val)            # visit root FIRST
    preorder(node.left, out)
    preorder(node.right, out)

def inorder(node, out):             # Left → Node → Right
    if not node:
        return
    inorder(node.left, out)
    out.append(node.val)            # visit root BETWEEN children
    inorder(node.right, out)

def postorder(node, out):           # Left → Right → Node
    if not node:
        return
    postorder(node.left, out)
    postorder(node.right, out)
    out.append(node.val)            # visit root LAST
```

### 4.2 Interview — iterative traversals + BFS + height/diameter

```python
from collections import deque

# Iterative PREORDER (explicit stack; push RIGHT before LEFT)
def preorder_iter(root):
    if not root: return []
    out, stack = [], [root]
    while stack:
        node = stack.pop()
        out.append(node.val)
        if node.right: stack.append(node.right)   # so left is popped first
        if node.left:  stack.append(node.left)
    return out

# Iterative INORDER (go left, visit, go right)
def inorder_iter(root):
    out, stack, cur = [], [], root
    while cur or stack:
        while cur:                  # dive to the leftmost node
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()           # visit
        out.append(cur.val)
        cur = cur.right             # then explore the right subtree
    return out

# Iterative POSTORDER (modified preorder Node→Right→Left, then reverse)
def postorder_iter(root):
    if not root: return []
    out, stack = [], [root]
    while stack:
        node = stack.pop()
        out.append(node.val)
        if node.left:  stack.append(node.left)
        if node.right: stack.append(node.right)
    return out[::-1]

# BFS LEVEL-ORDER (queue; process one full level per outer iteration)
def level_order(root):
    if not root: return []
    out, q = [], deque([root])
    while q:
        level = []
        for _ in range(len(q)):     # snapshot the current level's size
            node = q.popleft()
            level.append(node.val)
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
        out.append(level)
    return out

# HEIGHT (edge convention: empty = -1, leaf = 0)
def height(node):
    if not node:
        return -1
    return 1 + max(height(node.left), height(node.right))

# DIAMETER (longest path between any two nodes, in edges) — postorder pattern
def diameter(root):
    best = 0
    def depth(node):                # returns height; updates best as a side effect
        nonlocal best
        if not node: return 0
        l, r = depth(node.left), depth(node.right)
        best = max(best, l + r)     # path THROUGH this node = left depth + right depth
        return 1 + max(l, r)
    depth(root)
    return best
```
**Why these matter:** iterative traversals make explicit the stack the recursion uses implicitly (Topic 07) — essential when a skewed tree would overflow recursion. The **height** and **diameter** functions are the model for the whole "compute a value bottom-up from children" family (postorder thinking).

### 4.3 Optimized — Morris inorder (O(1) space) and generator traversal

```python
# MORRIS inorder: O(n) time, O(1) space — no stack, no recursion.
# It temporarily THREADS each node to its inorder predecessor, then unthreads.
def morris_inorder(root):
    out, cur = [], root
    while cur:
        if not cur.left:
            out.append(cur.val)         # no left subtree → visit, go right
            cur = cur.right
        else:
            pred = cur.left             # find inorder predecessor (rightmost in left subtree)
            while pred.right and pred.right is not cur:
                pred = pred.right
            if pred.right is None:
                pred.right = cur        # create thread, descend left
                cur = cur.left
            else:
                pred.right = None        # thread exists → restore, visit, go right
                out.append(cur.val)
                cur = cur.right
    return out

# Lazy traversal with a generator (stream nodes without building a list)
def inorder_gen(node):
    if node:
        yield from inorder_gen(node.left)
        yield node.val
        yield from inorder_gen(node.right)
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| recursion for trees | the default — base case `if not node`, recurse, combine |
| `collections.deque` for BFS | `popleft()` O(1); process `len(q)` nodes per level |
| `len(q)` snapshot per level | lets level-order group nodes by depth |
| `nonlocal best` | accumulate a result across recursive calls (diameter, path sum) |
| `yield from` | clean lazy/streaming traversal without an explicit list |
| **height: edges vs nodes** ⚠️ | empty = −1 (edges) or 0 (nodes) — pick one, stay consistent |
| **skewed tree + recursion** ⚠️ | depth `n` → `RecursionError`; use iterative/Morris for huge/degenerate trees |
| `postorder = reversed (Node,Right,Left)` | the clean iterative postorder trick |
| modifying the tree during traversal ⚠️ | capture children first, or you'll corrupt the walk |

---

## 5. Complexity Analysis

| Operation | Time | Space | Why |
|---|---|---|---|
| Traversal — DFS (pre/in/post) | **O(n)** | **O(h)** | visit each node once; recursion stack = height |
| Traversal — BFS (level-order) | **O(n)** | **O(w)** | queue holds up to one level; max width `w` ≤ ~n/2 |
| Search (general tree, no order) | O(n) | O(h) | nothing prunes the search |
| Search / insert / delete (balanced BST) | **O(log n)** | — | height log n (covered in Topic 12/13) |
| Search / insert / delete (skewed) | **O(n)** | — | height degrades to n |
| Height / depth / diameter | O(n) | O(h) | postorder over all nodes |
| Morris inorder | O(n) | **O(1)** | threading replaces the stack |

**Why DFS space is O(h) but BFS is O(w):** recursive DFS only keeps the **current root-to-node path** on the stack, so its space is the **height** `h` (O(log n) balanced, O(n) skewed). BFS keeps a **whole level** in the queue, so its space is the **maximum width** `w` (which can be ~`n/2` at the bottom of a complete tree → O(n)). **Rule of thumb:** prefer DFS when the tree is wide, BFS when it's deep — to minimize auxiliary memory. The dominating theme remains §2.4: **balanced height → O(log n) ops; skewed → O(n)**.

---

## 6. Dry Runs

### 6.1 The three DFS orders on the sample tree

```
        A
       / \
      B   C
     / \    \
    D   E    F

Preorder  (N,L,R): visit A → recurse B (→ D, → E) → recurse C (→ F)
                   = A B D E C F
Inorder   (L,N,R): leftmost first: D, then B, then E, then A, then C, then F
                   = D B E A C F
Postorder (L,R,N): children before parent: D E B F C A
                   = D E B F C A
```

### 6.2 Recursion stack during `inorder` of the tree above (first few steps)

```
inorder(A) → inorder(B) → inorder(D) → inorder(None) returns
            stack: [A,B,D]            visit D
            back in D → inorder(D.right=None) returns; D done
            back in B → visit B; inorder(E)
            stack: [A,B,E]            visit E; E done; B done
            back in A → visit A; inorder(C) ...
output builds: D, B, E, A, ...   (max stack depth = tree height = 2 → O(h))
```

### 6.3 BFS level-order of the sample tree

```
q=[A]                 level snapshot len=1 → pop A, enqueue B,C   level=[A]
q=[B,C]               len=2 → pop B (enq D,E), pop C (enq F)      level=[B,C]
q=[D,E,F]             len=3 → pop D,E,F (no children)             level=[D,E,F]
q=[]                  done
result: [[A],[B,C],[D,E,F]]   (queue held at most one level → O(w) space)
```

---

## 7. Patterns Recognition

### 7.1 The tree-problem playbook

| Pattern | Trigger / clue | Technique |
|---|---|---|
| **Top-down DFS** (pass info down) | "path from root", "depth/level of each node", "is it a valid …" | recurse carrying state (depth, path, bounds) |
| **Bottom-up DFS** (combine from children) | "height", "diameter", "max path sum", "count …", "balanced?" | **postorder**: compute child results, combine at the node |
| **BFS / level-order** | "level by level", "each level's …", "minimum depth", "right side view", "zigzag" | queue, process `len(q)` per level |
| **Inorder** | "BST sorted order", "kth smallest in BST", "validate BST" | inorder of a BST is sorted (Topic 12) |
| **Two-tree recursion** | "same tree", "symmetric", "merge two trees", "subtree of another" | recurse on pairs of nodes |
| **LCA / path** | "lowest common ancestor", "path between two nodes", "distance" | recurse; return found-markers up |
| **Serialize / reconstruct** | "serialize & deserialize", "build tree from pre+inorder" | a traversal encodes structure |

### 7.2 Keywords & hidden clues
- "**level by level / each level / minimum depth / right view / zigzag**" → **BFS** with a queue.
- "**height / diameter / max path sum / balanced / count nodes**" → **bottom-up postorder** DFS.
- "**path from root to leaf / root-to-leaf sum / all paths**" → **top-down DFS** carrying the path/sum.
- "**kth smallest / validate / sorted order**" + the tree is a **BST** → **inorder** traversal.
- "**lowest common ancestor / distance between nodes**" → recursive ancestor search.
- "**same / symmetric / merge / is-subtree**" → simultaneous recursion on two nodes.
- "**serialize / build from traversals**" → preorder/inorder encode and reconstruct structure.

### 7.3 The golden tree rules
> **Default to recursion** (root + subtrees). Ask: do I need info **flowing down** (depth, path, valid-range) → *top-down*; or info **flowing up** (height, sums, counts) → *bottom-up postorder*? If the problem is **per level**, switch to **BFS**. If it's a **BST and mentions order**, use **inorder**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Traversals** (pre/in/post + level-order), **recursive and iterative** — the absolute baseline.
- **Maximum / minimum depth**, **Balanced Binary Tree**, **Diameter** — the bottom-up family.
- **Level Order / Zigzag / Right Side View / Average of Levels** — the BFS family.
- **Lowest Common Ancestor**, **Path Sum (I/II/III)**, **Binary Tree Maximum Path Sum** — path problems.
- **Invert/Flip Tree**, **Same Tree**, **Symmetric Tree**, **Subtree of Another Tree** — structural recursion.
- **Serialize and Deserialize**, **Construct Tree from Preorder + Inorder** — encoding structure.

### 8.2 Follow-up questions to anticipate
- "Now do it **iteratively**." → explicit stack (DFS) / queue (BFS).
- "Do it in **O(1) space**." → **Morris** traversal (inorder/preorder).
- "**BFS or DFS** — which and why?" → DFS for deep/narrow (O(h) space), BFS for level-wise needs (O(w) space).
- "What's the cost on a **skewed** tree?" → O(n) height; recursion may overflow → iterate.
- "How would you handle an **n-ary** tree?" → recurse over a `children` list instead of left/right.

### 8.3 Edge cases to handle proactively
- **Empty tree** (`root is None`) and **single node**.
- **Skewed / degenerate** tree (height n → recursion depth, O(n) ops).
- **Full vs incomplete** last level (matters for array indexing / completeness checks).
- **Duplicate values** (affects "same tree", BST validation).
- **Depth/height convention** (edges vs nodes) — confirm before coding.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Off-by-one in height (edges vs nodes) | fix a convention: empty = −1 (edges) or 0 (nodes); be consistent |
| Confusing **depth** (from root) with **height** (to leaf) | depth measures down from root; height measures up from leaf |
| Recursing on a huge **skewed** tree | O(n) depth → `RecursionError`; use iterative/Morris |
| Iterative preorder pushing left before right | push **right first** so left is processed first (stack is LIFO) |
| BFS not snapshotting `len(q)` per level | grab the level size *before* the inner loop |
| Using inorder on a **non-BST** and expecting sorted output | inorder is sorted **only** for BSTs |
| Mutating children mid-traversal | capture `node.left/right` before changing them |
| Building tree from traversals incorrectly | preorder gives the root; inorder splits left/right subtrees — index carefully |

### 8.5 Phrases that score points
- "I'll solve this **bottom-up** with postorder — each node returns its height while I update the diameter."
- "This is per-level, so **BFS with a queue**, snapshotting `len(q)` to group each level."
- "**Inorder** of a BST is sorted, so the kth smallest is the kth value I emit."
- "On a degenerate tree recursion is O(n) deep — I'd switch to an **iterative** stack to avoid overflow."

---

## 9. Variations

### 9.1 Binary vs n-ary
**Binary** trees (≤ 2 children) dominate problems; **n-ary** trees use a `children` list and recurse with a loop over children. Tries (Topic 14) are n-ary trees keyed by characters.

### 9.2 Shape classifications (recap)
**Full** (0/2 children), **complete** (heap shape, array-storable), **perfect** (`2^(h+1)−1` nodes), **balanced** (height O(log n)), **degenerate** (linked-list-like, height n−1). The shape sets the achievable performance.

### 9.3 The specialized-tree family (forward references)
- **BST (12):** ordered binary tree → O(log n) search when balanced.
- **Balanced BSTs (13):** AVL, Red-Black — rotations guarantee O(log n) height.
- **B-tree / B+tree:** high-fanout balanced trees for **disk/database** indexes.
- **Trie (14):** prefix tree for strings.
- **Segment tree (15) / Fenwick (16):** trees over array ranges for range queries/updates.
- **Heap (10):** complete binary tree with the heap property.

### 9.4 Threaded / Morris traversal
A **threaded binary tree** reuses null child pointers to point to in-order successors/predecessors, enabling **O(1)-space** traversal — the idea behind **Morris traversal**.

### 9.5 Representations & trade-offs

| Representation | Pros | Cons |
|---|---|---|
| Linked nodes | flexible, any shape, easy edits | pointer memory, poor cache locality |
| Array (complete only) | compact, cache-friendly, index math | only fits complete trees (heaps) |
| Parent-pointer / edge list | upward queries, graph-style | no direct child access |

---

## 10. Connections

```
TREES (Topic 11)  ── hierarchical, recursive, height-driven ──┐
   │                                                           │
   ├── GENERALIZES Linked Lists (06): a node with MULTIPLE child pointers
   │                                                           │
   ├── SPECIAL CASE Heap (10): a COMPLETE binary tree (array-stored)
   │                                                           │
   ├── traversals ARE graph search:                            │
   │     DFS pre/in/post → DFS on graphs (19)                  │
   │     level-order      → BFS on graphs (18)                 │
   │   (a tree IS a connected acyclic Graph, 17)               │
   │                                                           │
   ├── ORDERED trees → BST (12) → Balanced (13: AVL, Red-Black)│
   │                                                           │
   ├── SPECIALIZED: Tries (14), Segment (15), Fenwick (16),    │
   │                B-trees (databases)                        │
   │                                                           │
   └── Recursion (02) is THE tool; Stacks (07)/Queues (08) drive
       iterative traversals; Tree DP builds on bottom-up postorder
```

**Mantra:** *A tree is a root plus subtrees — recurse. Info flowing down → top-down DFS; info flowing up → bottom-up postorder; per-level → BFS; ordered BST → inorder. And remember: balanced height is log n, skewed is n.*

---

## 11. Mathematical Foundation

### 11.1 Nodes, edges, and the `n − 1` law
A tree on `n` nodes has exactly **`n − 1` edges** (proof by induction: the empty/one-node tree has 0 edges; each added node attaches by exactly one new edge). Connected + `n − 1` edges + acyclic are equivalent characterizations — any two imply the third.

### 11.2 Height ↔ node-count relationships
- A **perfect** binary tree of height `h` has `2^(h+1) − 1` nodes, `2^h` leaves, and `2^h − 1` internal nodes (geometric series `1 + 2 + 4 + … + 2^h`).
- Therefore a binary tree with `n` nodes has height **at least `⌊log₂ n⌋`** (perfectly balanced) and **at most `n − 1`** (skewed). This bracket — `log n ≤ height ≤ n−1` — is exactly the performance range of every height-driven operation, and the reason balancing matters.
- A complete tree of `n` nodes has height `⌊log₂ n⌋` (Topic 10's heap height).

### 11.3 Counting tree *shapes* — Catalan numbers
The number of **structurally distinct binary trees** with `n` nodes is the **n-th Catalan number**:
```
C_n = (1 / (n + 1)) · C(2n, n)   →  1, 1, 2, 5, 14, 42, …
```
This is the *same* Catalan sequence that counts balanced parentheses and valid stack sequences (Topic 07 §11.2) — because choosing a left/right subtree split is structurally the same as a balanced nesting. It also bounds the search space of problems like "all structurally unique BSTs."

### 11.4 Recursion depth = tree height
A recursive traversal's call stack holds exactly the current root-to-node path, so its **maximum depth equals the tree height** (Topic 02). Hence DFS space is `O(h)`: `O(log n)` for balanced trees but `O(n)` for skewed ones — the formal reason deep/degenerate trees overflow Python's recursion limit.

### 11.5 Why balanced search is O(log n) (and the Master Theorem link)
Searching a balanced tree discards one subtree at each step, so the recurrence is `T(n) = T(n/2) + O(1) → O(log n)` (Master Theorem Case 2, Topic 01). Divide-and-conquer tree algorithms that recurse on both halves and do O(n) merge work satisfy `T(n) = 2T(n/2) + O(n) → O(n log n)` — the same shape as merge sort, and why many tree algorithms land at O(n) or O(n log n).

---

## 12. Problem-Solving Framework

```
STEP 1 — CONFIRM IT'S A TREE PROBLEM & THE SHAPE
   Hierarchy / nested / parent-child / "binary tree"? Note if it's a BST
   (ordered) or could be skewed (deep). Fix the depth/height convention.

STEP 2 — CHOOSE THE TRAVERSAL
   info flows DOWN (depth, path, valid-range)  → top-down DFS (preorder-ish)
   info flows UP (height, sums, counts, bool)  → bottom-up DFS (POSTORDER)
   per-level / shortest depth / by row         → BFS (queue, len(q) per level)
   BST + "sorted/kth/validate"                 → INORDER

STEP 3 — WRITE THE RECURSION (or its iterative form)
   Base case: `if not node`. Recurse on children. COMBINE results.
   Carry state down via parameters; bubble results up via return values
   (or a `nonlocal` accumulator for diameter / max-path-sum).

STEP 4 — HANDLE EDGES
   Empty tree, single node, skewed tree (recursion depth!), duplicates,
   incomplete last level. For huge/degenerate trees consider iterative/Morris.

STEP 5 — VERIFY COMPLEXITY
   Traversal O(n) time; space O(h) for DFS, O(w) for BFS. Confirm whether the
   tree is balanced (O(log n) height) or could be skewed (O(n)).
```

---

## 13. Practice Problems

### Easy
1. **Maximum Depth of Binary Tree.** *Why here:* the simplest bottom-up recursion. *Key insight:* `1 + max(depth(left), depth(right))`; empty = 0.
2. **Invert / Flip Binary Tree.** *Why here:* structural recursion. *Key insight:* swap children, recurse on both.
3. **Same Tree / Symmetric Tree.** *Why here:* simultaneous two-node recursion. *Key insight:* compare values and recurse on mirrored/aligned child pairs.
4. **Binary Tree Traversals (pre/in/post + level-order).** *Why here:* the foundational walks, recursive and iterative. *Key insight:* order = where you "visit" relative to the recursive calls; level-order uses a queue.

### Medium
5. **Binary Tree Level Order / Zigzag / Right Side View.** *Why here:* the BFS family. *Key insight:* process `len(q)` nodes per level; reverse alternate levels / take the last per level.
6. **Diameter of Binary Tree / Balanced Binary Tree.** *Why here:* the bottom-up "return height, track a side result" pattern. *Key insight:* a node returns its height while you update the global best (or detect imbalance) in postorder.
7. **Lowest Common Ancestor of a Binary Tree.** *Why here:* recursion returning found-markers upward. *Key insight:* if a node sees both targets in different subtrees (or is itself a target), it's the LCA.
8. **Path Sum II / Sum Root to Leaf Numbers.** *Why here:* top-down DFS carrying the path/accumulated value. *Key insight:* extend the path on the way down, record at leaves, backtrack.
9. **Construct Binary Tree from Preorder and Inorder Traversal.** *Why here:* traversals encode structure. *Key insight:* preorder's first element is the root; its index in inorder splits left/right subtrees.

### Hard
10. **Binary Tree Maximum Path Sum.** *Why here:* the classic bottom-up with a global maximum and a "return only the best downward branch" subtlety. *Key insight:* each node returns `val + max(0, best child branch)`; update global best with `val + left + right`.
11. **Serialize and Deserialize Binary Tree.** *Why here:* turn a tree into a string and back. *Key insight:* a preorder walk with explicit null markers uniquely encodes the structure.
12. **Vertical Order Traversal / Recover BST / Binary Tree Cameras.** *Why here:* coordinate-tracking BFS, inorder-based repair, or greedy postorder on trees. *Key insight:* augment the traversal with extra state (column index, swapped-node detection, or covering decisions made bottom-up).

**Difficulty progression:** Easy = single recursion / two-node comparison / the basic walks → Medium = BFS level handling, bottom-up "return-a-value-track-a-side-result," top-down path carrying, and reconstruction → Hard = global-optimum path DP, full serialization, and augmented traversals.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Tree = **hierarchy / connected acyclic graph**; `n` nodes ⇒ `n − 1` edges; one root, unique paths.
- A tree is **recursive** (root + subtrees) → **recursion is the default tool**; **height drives cost** (balanced O(log n), skewed O(n)).
- **Four traversals:** preorder (N,L,R) · inorder (L,N,R = **sorted for a BST**) · postorder (L,R,N) · level-order (**BFS, queue**).
- **DFS space O(h); BFS space O(w).** Iterative DFS uses a stack; BFS uses a queue.
- Info **down** → top-down DFS; info **up** → bottom-up postorder; **per level** → BFS.

### ⏳ 5-Minute Revision
- **Terms:** root/leaf/internal, parent/child/sibling, ancestor/descendant, subtree, **depth** (from root) vs **height** (to leaf) — pick edges-or-nodes convention.
- **Shapes:** full (0/2), complete (heap, array-storable), perfect (`2^(h+1)−1` nodes), balanced (O(log n)), skewed (n−1).
- **Traversals & uses:** preorder = copy/serialize/prefix; inorder = BST-sorted/kth; postorder = delete/height/postfix/bottom-up DP; level-order = per-level/min-depth.
- **Costs:** all traversals O(n) time; DFS O(h) space (skewed → O(n) → recursion risk → go iterative/Morris); BFS O(w) space.
- **Patterns:** bottom-up postorder (height/diameter/max-path/balanced) · top-down DFS (paths/sums/valid-range) · BFS (levels/zigzag/right-view) · inorder (BST order) · two-node recursion (same/symmetric/merge) · LCA · serialize.
- **Math:** `n−1` edges; perfect tree `2^(h+1)−1` nodes / `2^h` leaves; height ∈ `[log n, n−1]`; tree shapes counted by **Catalan** `C_n`; recursion depth = height.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Default approach | **recursion**: base `if not node`, recurse, combine. |
| Height / diameter / balanced / max-path | **bottom-up postorder**, return a value + track a global. |
| Path from root / root-to-leaf sum | **top-down DFS**, carry path/sum down, backtrack. |
| Per level / min depth / zigzag / right view | **BFS**, snapshot `len(q)` per level. |
| BST + sorted / kth / validate | **inorder** (sorted output). |
| Same / symmetric / merge / subtree | recurse on **two nodes** at once. |
| Iterative needed / O(1) space | explicit **stack**/**queue**, or **Morris** (O(1)). |
| Skewed tree warning | height n → recursion O(n) → may overflow → iterate. |
| Build from traversals | preorder/postorder gives the root; inorder splits subtrees. |

**Golden rules:**
1. **A tree is recursive** (root + subtrees) — recursion is the natural tool.
2. **Height drives cost:** balanced = O(log n), skewed = O(n).
3. **Pick the traversal by data flow:** down → top-down DFS; up → bottom-up postorder; per-level → BFS; BST order → inorder.
4. **DFS space O(h), BFS space O(w)** — choose to minimize memory (deep vs wide).
5. **Watch the depth/height convention** and **skewed-tree recursion depth** (go iterative/Morris when needed).

---

*End of Topic 11 — Trees. Type `CONTINUE` for Topic 12 — Binary Search Trees (the ordering invariant, why inorder is sorted, O(log n)-or-O(n) by balance, search/insert/delete including the two-children case, and the motivation for self-balancing in Topic 13).*
