# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–20 | Graphs · BFS · DFS · Topological Sort | ✅ done |
| **21** | **Union-Find (DSU)** | ✅ **this file** |
| 22 | Shortest Paths | ⬜ next (type `CONTINUE`) |
| 23–37 | … (MST → Mathematical Algorithms) | ⬜ |

---

# Topic 21 — Union-Find (Disjoint Set Union, DSU)

> The structure for **"are these two things in the same group?"** when groups keep **merging**. Union-Find maintains a partition of elements into disjoint sets and supports two operations — **find** (which set?) and **union** (merge two sets) — in **near-O(1) amortized** time once you add its two famous optimizations (**union by rank/size** + **path compression**), which together hit the **inverse-Ackermann** bound. It's the cleanest tool for **dynamic connectivity**, **undirected cycle detection**, and **Kruskal's MST (Topic 23)**.

---

## 1. What Is It?

### Formal definition
A **Disjoint Set Union (DSU)**, or **Union-Find**, maintains a collection of **disjoint (non-overlapping) sets** over `n` elements and supports:
- **`find(x)`** — return a **representative** (the "root") of the set containing `x`; two elements are in the same set **iff** they have the same representative,
- **`union(x, y)`** — **merge** the sets containing `x` and `y` into one.

With **union by rank/size** and **path compression**, both operations run in **O(α(n))** amortized — `α` being the inverse Ackermann function, which is **≤ 4 for any conceivable input** → effectively **O(1)**.

### Intuition
It answers **"who's in the same group as whom?"** while groups are being combined. Each set is represented by a single "leader"; checking whether two elements are grouped together is just checking whether they share the same leader, and merging two groups is pointing one leader at the other. The clever part is keeping the leader-lookup fast even after many merges.

### Real-world analogy
- **Friend groups merging:** when two people become friends, their whole circles merge into one; "are A and B in the same circle?" is a quick lookup.
- **Islands joined by bridges:** building a bridge merges two landmasses; you can instantly ask whether two points are now reachable.
- **Team rosters / clustering:** combine groups and query membership efficiently.

### Why it exists
1. **Dynamic connectivity** — efficiently answer "are X and Y connected?" **while edges are being added**, far faster than re-running DFS/BFS after every change.
2. **Undirected cycle detection** — adding an edge between two already-connected vertices forms a cycle; DSU detects this in near-O(1) (the basis of Kruskal's MST).
3. **Grouping / clustering / merging** — accounts merge, equivalence relations, connected regions — anything where elements coalesce into groups.
4. **It's astonishingly fast and tiny** — two short operations on an array, with the best amortized bound of any general structure (effectively constant).

---

## 2. Core Theory

### 2.1 Disjoint sets and representatives
The elements are partitioned into sets, each identified by a **representative (root)**. The fundamental fact: **two elements are in the same set iff `find` returns the same root**. So connectivity queries reduce to comparing roots.

### 2.2 The parent-array forest
DSU is stored as a **`parent` array** encoding a **forest of trees**: `parent[x]` is `x`'s parent, and a **root is its own parent** (`parent[root] == root`). Each set is one tree; the tree's root is its representative. Initially every element is its own root (`parent[x] = x`) — `n` singleton sets.

### 2.3 `find` — walk to the root
`find(x)` follows parent pointers up to the root. Without care, a set's tree can **degenerate into a chain** (height `n`), making `find` O(n). The optimizations below keep trees shallow.

### 2.4 `union` — attach one root under the other
`union(x, y)` computes both roots; if they differ, it makes one root the parent of the other (merging the trees). If the roots are equal, the elements were **already in the same set** — and for an *edge*, that means adding it would create a **cycle**.

### 2.5 Optimization #1 — union by rank / size (keep trees shallow)
Always attach the **smaller/shorter** tree under the **larger/taller** one:
- **Union by rank:** `rank` ≈ an upper bound on tree height; attach the lower-rank root under the higher-rank root (increment rank only on a tie). Keeps height **O(log n)**.
- **Union by size:** attach the tree with **fewer nodes** under the larger one. Also O(log n) height — and you get **component sizes for free**.

Without this, naive unions can build a tall chain.

### 2.6 Optimization #2 — path compression (flatten on lookup)
During `find`, **repoint every node on the path directly to the root**. Subsequent `find`s on those nodes are O(1). Path compression *amortizes* the cost of one deep lookup across all future queries.

**Combined effect:** union by rank/size **plus** path compression → **O(α(n))** amortized per operation (Tarjan's analysis, §11.2). Since `α(n) ≤ 4` for all practical `n`, this is **effectively constant time**. (With only one of the two optimizations you get **O(log n)**; with neither, **O(n)**.)

---

## 3. Visual Understanding

### 3.1 Disjoint sets as a forest of trees
```
elements 0..6 ; sets {0,1,2}, {3,4}, {5}, {6}

     2          4        5     6        ← roots (representatives)
    / \         |
   0   1        3
parent = [2, 2, 2, 4, 4, 5, 6]
find(0)=find(1)=find(2)=2  → all in the same set
```

### 3.2 `find` and connectivity queries
```
find(0): parent[0]=2 → parent[2]=2 (root) → return 2
connected(0, 1)? find(0)=2, find(1)=2 → SAME root → yes
connected(0, 3)? find(0)=2, find(3)=4 → different → no
```

### 3.3 `union` merges two trees
```
union(2, 3):  find(2)=2, find(3)=4 → different → attach root 4 under root 2
     2                    2
    / \                  /|\
   0   1      ──▶       0 1 4
                            |
                            3
now {0,1,2,3,4} is one set with root 2
```

### 3.4 Union by rank — attach shorter under taller
```
   A (rank 2)        B (rank 1)
  /|\                 |
 ● ● ●                C
union(A, B): rank[A]=2 > rank[B]=1 → B hangs under A → total height stays 2
(attaching A under B would have made height 3 — worse)
```

### 3.5 Path compression flattens the tree
```
before find(0):       after find(0) (compression):
   3                       3
   |                      /|\
   2                     0 1 2     every node on the path now points
   |                                straight to the root → future finds O(1)
   1
   |
   0
```

---

## 4. Python Implementation

### 4.1 Beginner — the bare structure (no optimizations)

```python
class UnionFindNaive:
    def __init__(self, n):
        self.parent = list(range(n))      # each element is its own root

    def find(self, x):                    # walk up to the root
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx != ry:
            self.parent[rx] = ry          # attach one root under the other
    # ⚠ without optimizations, find can be O(n) (chains)
```

### 4.2 Interview — the **fully optimized** DSU (rank + path compression)

```python
class UnionFind:
    """Union by rank + path compression → O(α(n)) ≈ O(1) amortized."""
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank   = [0] * n             # approximate tree height
        self.count  = n                   # number of disjoint sets

    def find(self, x):                    # PATH COMPRESSION (two-pass, iterative)
        root = x
        while self.parent[root] != root:  # 1) locate the root
            root = self.parent[root]
        while self.parent[x] != root:     # 2) repoint everyone on the path to root
            self.parent[x], x = root, self.parent[x]
        return root

    def union(self, x, y):                # UNION BY RANK
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False                  # already in the same set
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx               # make rx the taller tree
        self.parent[ry] = rx              # attach shorter under taller
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1            # tie → height grows by 1
        self.count -= 1                   # two sets became one
        return True

    def connected(self, x, y):
        return self.find(x) == self.find(y)
```
**Why it's fast:** `find` flattens the path it walks (so deep lookups happen at most once per node), and `union` keeps trees shallow by always hanging the smaller tree off the larger. The `count` field tracks the number of components in O(1).

### 4.3 Optimized — union by **size** (component sizes for free) + recursive find

```python
class UnionFindBySize:
    """Union by size: also exposes each component's size."""
    def __init__(self, n):
        self.parent = list(range(n))
        self.size   = [1] * n
        self.count  = n

    def find(self, x):                    # path HALVING (one-pass, cache-friendly)
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # point to grandparent
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        if self.size[rx] < self.size[ry]:
            rx, ry = ry, rx               # rx is the larger component
        self.parent[ry] = rx
        self.size[rx] += self.size[ry]    # merged size
        self.count -= 1
        return True

    def component_size(self, x):
        return self.size[self.find(x)]

# Recursive find with full path compression (concise; mind recursion depth):
def find_recursive(self, x):
    if self.parent[x] != x:
        self.parent[x] = self.find_recursive(self.parent[x])   # compress on unwind
    return self.parent[x]
```

### 4.4 Optimized — the two canonical applications

```python
# UNDIRECTED CYCLE DETECTION: an edge between two already-connected vertices = cycle
def has_cycle(n, edges):
    uf = UnionFind(n)
    for u, v in edges:
        if not uf.union(u, v):            # union returns False ⇒ already connected ⇒ cycle
            return True
    return False

# CONNECTED COMPONENTS count: start at n, each successful union merges two → n drops
def count_components(n, edges):
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.count                       # O((V + E) · α)

# (Kruskal's MST uses exactly this "union if it doesn't form a cycle" idea — Topic 23.)
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `parent = list(range(n))` | initialize every element as its own root |
| **always apply both optimizations** ⚠️ | rank/size + path compression → O(α); skipping either → O(log n) or O(n) |
| `union` returns `True/False` | `False` = "already connected" → **cycle** detector / skip in Kruskal |
| track `count` / `size` | O(1) component count / component sizes |
| `dict` parent for non-integer keys | map arbitrary labels (strings, coords) → roots |
| **find roots before comparing/uniting** ⚠️ | compare `find(x)` vs `find(y)`, never `x` vs `y` directly |
| recursive find depth ⚠️ | deep chains → `RecursionError`; iterative find or path halving is safer |
| **edge deletion is hard** ⚠️ | DSU doesn't support removal cheaply (needs rollback/other techniques) |
| coordinate → index mapping | for grids, flatten `(r, c) → r*cols + c` |

---

## 5. Complexity Analysis

| Optimizations | `find` / `union` (amortized) | Space | Why |
|---|---|---|---|
| **None** | **O(n)** | O(n) | trees degenerate into chains |
| Union by rank/size only | **O(log n)** | O(n) | balanced trees, height O(log n) |
| Path compression only | **O(log n)** amortized | O(n) | trees flatten over repeated finds |
| **Both** | **O(α(n)) ≈ O(1)** | O(n) | inverse Ackermann; `α(n) ≤ 4` for all practical `n` |

**The key result:** with **both** union by rank/size and path compression, any sequence of `m` operations on `n` elements costs **O(m · α(n))** total, where `α` is the **inverse Ackermann function** — so slow-growing that `α(n) ≤ 4` for any `n` that could ever arise. In practice every `find`/`union` is **effectively constant time**. Space is **O(n)** for the `parent` (plus `rank`/`size`) arrays.

**Union-Find vs DFS/BFS for connectivity:**

| | **Union-Find** | **DFS / BFS (18/19)** |
|---|---|---|
| One-time (static) connectivity | O(n·α) to build | **O(V + E)** |
| **Dynamic** (edges added over time) | **O(α) per edge** | O(V+E) **re-run each change** ❌ |
| "Same group?" query | **O(α)** | O(V+E) or precompute |
| Component sizes | easy (union by size) | one pass |
| **Edge deletion** | hard (needs rollback) | re-run |
| Best for | **incremental connectivity, Kruskal, merging** | one-shot traversal, shortest paths, **directed** cycles |

**Rule of thumb:** **edges arriving incrementally + "are they connected?" queries → Union-Find**; a single static connectivity pass → DFS/BFS is fine.

---

## 6. Dry Runs

### 6.1 Build sets via unions (n = 5; optimized DSU)

```
start: parent=[0,1,2,3,4] rank=[0,0,0,0,0] count=5
union(0,1): roots 0,1 differ; equal rank → parent[1]=0, rank[0]=1, count=4
union(2,3): parent[3]=2, rank[2]=1, count=3
union(0,2): roots 0,2 (rank 1 each) → parent[2]=0, rank[0]=2, count=2
state: parent=[0,0,0,2,4]  sets {0,1,2,3}, {4}  count=2
       tree: 0 → children {1,2}; 2 → child {3}
```

### 6.2 `find` with path compression

```
find(3): walk 3→2→0 (root 0); then compress: parent[3]=0, parent[2]=0
after: parent=[0,0,0,0,4]  → tree flattened; future find(3) is O(1)
connected(3,1)? find(3)=0, find(1)=0 → SAME → yes
```

### 6.3 Cycle detection via DSU (edges 0-1, 1-2, 2-0)

```
union(0,1): different → merge (count 3→2)
union(1,2): roots 0,2 different → merge (count 2→1)
union(2,0): find(2)=0, find(0)=0 → SAME root → union returns False
            ⇒ edge 2-0 connects already-connected vertices ⇒ CYCLE detected
```

---

## 7. Patterns Recognition

### 7.1 The Union-Find signals

| Pattern | Trigger / clue | Use |
|---|---|---|
| **Dynamic connectivity** | edges/connections added over time + "are X and Y connected?" | DSU (union per edge, find per query) |
| **Connected components / groups** | "number of provinces/groups/clusters", "friend circles" | DSU `count` (or DFS/BFS for one-shot) |
| **Undirected cycle detection** | "does adding this edge form a cycle", "redundant connection" | `union` returns False ⇒ cycle |
| **Minimum spanning tree** | "connect all at minimum cost" (Kruskal) | sort edges + DSU to skip cycles (Topic 23) |
| **Merging entities** | "accounts merge", "merge groups by shared attribute" | union elements that share something |
| **Grid region merging (dynamic)** | "number of islands II" (cells added one by one) | flatten cells to indices, union neighbors |
| **Equivalence / relations** | "a == b constraints", "are these equal/consistent?" | union equals; (weighted DSU for offsets) |

### 7.2 Keywords & hidden clues
- "**connected / same group / are X and Y linked?**" especially with **edges added incrementally** → DSU.
- "**number of connected components / provinces / groups / clusters / friend circles**" → DSU `count` (or DFS/BFS).
- "**redundant connection / does this edge create a cycle / valid tree**" → DSU cycle detection.
- "**minimum spanning tree / connect all cities at min cost**" → **Kruskal** = sort + DSU (Topic 23).
- "**accounts merge / merge by common email / similar strings grouped**" → union by shared key.
- "**number of islands II** (queries adding land)" → **dynamic** grid connectivity → DSU.
- *Anti-signal:* you need **edge deletions** or **shortest path lengths** → DSU isn't the tool (use re-traversal / BFS / specialized structures).

### 7.3 The golden Union-Find rules
> **"Are these in the same group?" with groups merging → Union-Find.** Always use **both** optimizations (rank/size + path compression) for near-O(1). `union` returning **False = a cycle** (already connected) — that's both your cycle detector and Kruskal's skip rule. Track **`count`** for components and **`size`** for component sizes. And remember: DSU is for **adding** connections, not deleting them.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Number of Provinces / Number of Connected Components in an Undirected Graph** — DSU `count`.
- **Redundant Connection** — the edge that first connects two already-connected vertices (`union` returns False).
- **Graph Valid Tree** — connected **and** acyclic ⇔ exactly `n−1` unions all succeed (no cycle) and `count == 1`.
- **Accounts Merge** — union accounts sharing an email; group by root.
- **Number of Islands II** — dynamic grid connectivity (add land, union neighbors).

### 8.2 Follow-up questions to anticipate
- "Why **both** optimizations?" → rank/size keeps trees shallow; path compression flattens them; together → **O(α(n))** (either alone → O(log n)).
- "What is **α(n)**?" → inverse Ackermann, ≤ 4 for all realistic `n` → effectively constant.
- "**DSU or DFS/BFS** here?" → DSU for **incremental/dynamic** connectivity; DFS/BFS for a single static pass or shortest paths.
- "Support **component sizes**?" → union by **size**, return `size[find(x)]`.
- "Handle **edge deletions**?" → DSU can't cheaply; needs rollback DSU / offline techniques / re-traversal.
- "Track relationships (offsets/parity)?" → **weighted DSU** (store relative info to the parent).

### 8.3 Edge cases to handle proactively
- **Single element / all separate** (n singletons) and **all already merged** (one set).
- **Self-union** `union(x, x)` (no-op).
- **Duplicate edges** (second union returns False — fine).
- **Already-connected** unions (the cycle signal).
- **Non-integer labels** (map to indices via a dict).
- **Grid coordinates** (flatten `(r,c) → r*cols + c`).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Skipping path compression / union by rank | use **both** → O(α); otherwise O(log n) or O(n) |
| Comparing `x` and `y` instead of their roots | compare `find(x)` vs `find(y)` |
| Attaching the taller tree under the shorter | union **by rank/size** (shorter under taller) |
| Forgetting to update `count` / `size` on union | decrement `count`; add `size` on merge |
| Recursive find on a long chain | iterative find or **path halving** (avoid `RecursionError`) |
| Expecting **edge deletion** to work | DSU is merge-only; deletion needs other techniques |
| Using DSU for **shortest paths** | it only tells *connectivity*, not distances |
| Non-integer elements without mapping | use a `dict` parent or index-map labels |

### 8.5 Phrases that score points
- "Connections are added over time and I need 'same group?' queries — that's **Union-Find**, near-O(1) per op."
- "I'll use **union by rank with path compression**, giving **O(α(n))** — effectively constant."
- "If `union` returns **False**, the two vertices were already connected, so the edge forms a **cycle**."
- "For Kruskal's MST I sort edges and **union** each one that doesn't create a cycle."

---

## 9. Variations

### 9.1 Union by rank vs union by size
Both keep trees O(log n) tall. **Rank** tracks approximate height; **size** tracks node count and conveniently exposes **component sizes**. Either pairs with path compression for O(α).

### 9.2 Path compression variants
**Full compression** (point everything to the root) vs **path halving / splitting** (point each node to its grandparent in one pass — slightly less flattening but **one pass, cache-friendly**, no recursion). All achieve the O(α) bound when combined with union by rank/size.

### 9.3 Weighted / relational DSU
Store **relative information** (an offset/parity/ratio) from each node to its parent, so you can answer "what's the relationship between x and y?" — used for equality+offset constraints, currency-ratio consistency, and parity ("are x and y the same color?") problems.

### 9.4 DSU with rollback (and offline dynamic connectivity)
Record changes so a union can be **undone** (no path compression, so unions stay reversible). Combined with **union by rank** and a segment-tree-over-time, this handles **edge deletions** offline (the dynamic-connectivity problem DSU otherwise can't).

### 9.5 Component metadata
Augment roots with extra aggregates (size, sum, min/max, edge count) to answer queries about whole components in O(α) — e.g., largest component, component sum.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Incremental connectivity + queries | Union-Find (rank/size + path compression) |
| Component sizes | union by **size** |
| Undirected cycle detection / MST | DSU (Kruskal, Topic 23) |
| Relationships/offsets between elements | **weighted** DSU |
| Edge **deletions** (offline) | DSU with **rollback** + time segment tree |
| One-shot static connectivity / shortest paths | DFS/BFS (18/19) — not DSU |

---

## 10. Connections

```
UNION-FIND / DSU (Topic 21)  ── disjoint sets; find + union, O(α) ──┐
   │                                                                 │
   ├── solves CONNECTIVITY on Graphs (17) — alternative to DFS (19)/BFS (18)
   │       DSU wins for DYNAMIC (incremental) connectivity            │
   │                                                                 │
   ├── UNDIRECTED CYCLE DETECTION: union returns False ⇒ cycle        │
   │       (cf. DFS cycle detection, Topic 19/20)                     │
   │                                                                 │
   ├── POWERS Kruskal's MST (23): sort edges + union (skip cycles)    │
   │                                                                 │
   ├── stored as a parent-array FOREST (Trees 11 idea) over Arrays (03)
   │                                                                 │
   └── WEIGHTED DSU → equality/offset/parity relations; ROLLBACK DSU → 
       offline edge deletions (dynamic connectivity)
```

**Mantra:** *Groups that merge + "same group?" queries → Union-Find. Two optimizations (rank/size + path compression) → O(α) ≈ O(1). `union` returning False = a cycle. It's merge-only — for deletions or distances, look elsewhere.*

---

## 11. Mathematical Foundation

### 11.1 Why union by rank keeps trees O(log n) tall
**Claim:** a tree whose root has rank `r` contains at least `2^r` nodes. **Proof by induction on unions:** rank 0 is a single node (`2^0 = 1`). A root's rank increases to `r+1` only when it absorbs another root of equal rank `r`; by hypothesis each had ≥ `2^r` nodes, so the merged tree has ≥ `2^{r+1}` nodes. Hence rank `r` ⇒ ≥ `2^r` nodes ⇒ with `n` nodes total, **`r ≤ log₂ n`**, and tree height ≤ rank ≤ `log₂ n`. So even **without** path compression, union by rank guarantees **O(log n)** per operation.

### 11.2 Why both optimizations give O(α(n)) (inverse Ackermann)
With **union by rank** *and* **path compression**, Tarjan's amortized analysis shows any sequence of `m` operations on `n` elements costs **O(m · α(n))**, where `α` is the **inverse Ackermann function**. The Ackermann function `A(k)` grows so explosively that its inverse `α(n)` is **≤ 4 for every `n` up to astronomically large values** (far beyond the number of atoms in the universe). Intuitively, path compression repeatedly flattens trees so deep walks essentially never recur, and the rank structure bounds how often work can pile up. The practical upshot: each `find`/`union` is **effectively constant time** — the best general bound achievable for this problem (and provably **not** truly O(1) in the worst case, but indistinguishable from it).

### 11.3 Cycle-detection correctness
For an undirected graph processed edge by edge: maintaining DSU components as the connected components seen so far, an edge `(u, v)` with **`find(u) == find(v)`** means `u` and `v` are already in the same component — so there is already a path between them, and adding the edge creates a **cycle**. If instead the roots differ, `union` merges the two components and no cycle is formed. This is exactly the invariant Kruskal's algorithm relies on to build a spanning tree without cycles (Topic 23).

### 11.4 Component counting
Start with `n` components (singletons). Each `union` of **two distinct** sets reduces the component count by **exactly one** (two trees become one); a `union` of elements already in the same set changes nothing. Therefore after processing all edges, `count` equals the number of connected components — maintained in O(1) per successful union, with no extra traversal.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT GROUPING / CONNECTIVITY (ESPECIALLY DYNAMIC)?
   "Same group / connected?" with connections ADDED over time? Cycle detection in
   an UNDIRECTED graph? Merging entities? Minimum spanning tree? → Union-Find.
   (One static connectivity pass with no merging → DFS/BFS may be simpler.)

STEP 2 — MAP ELEMENTS TO INDICES
   Integers already? Use them. Strings/labels → a dict-to-index. Grid cells →
   flatten (r, c) → r*cols + c.

STEP 3 — INSTANTIATE OPTIMIZED DSU
   parent + rank (or size) + count; find with PATH COMPRESSION; union BY RANK/SIZE.

STEP 4 — PROCESS EDGES / CONSTRAINTS
   For each connection: union(u, v). For cycle detection / Kruskal: if union returns
   False, it's a cycle (skip / report). Track count (components) and size as needed.

STEP 5 — ANSWER & VERIFY
   components = count ; connected? = find(x)==find(y) ; component size = size[find(x)].
   Edges: self-union, duplicate edges, all-separate, all-merged, non-integer labels.
   Confirm O((V + E)·α) ≈ near-linear; remember deletions aren't supported.
```

---

## 13. Practice Problems

### Easy
1. **Number of Provinces.** *Why here:* the canonical component count. *Key insight:* union connected cities; answer = `count`.
2. **Find if Path Exists in Graph.** *Why here:* basic connectivity query. *Key insight:* union all edges, then `find(src) == find(dst)`.
3. **Number of Connected Components in an Undirected Graph.** *Why here:* `count` after unions. *Key insight:* each successful union drops the count by one.
4. **Redundant Connection.** *Why here:* first cycle-forming edge. *Key insight:* the edge where `union` returns False is the redundant one.

### Medium
5. **Graph Valid Tree.** *Why here:* tree = connected + acyclic via DSU. *Key insight:* exactly `n−1` edges, all unions succeed (no cycle), and `count == 1`.
6. **Accounts Merge.** *Why here:* union by shared attribute. *Key insight:* union accounts sharing any email; group emails by root, then sort.
7. **Most Stones Removed with Same Row or Column.** *Why here:* union stones sharing a row/column. *Key insight:* removable = total stones − number of components.
8. **Satisfiability of Equality Equations.** *Why here:* equality grouping, then inequality check. *Key insight:* union all `a==b`; then any `a!=b` with the same root is a contradiction.
9. **Number of Islands II.** *Why here:* **dynamic** grid connectivity. *Key insight:* as each land cell appears, union it with land neighbors; track the component count incrementally.

### Hard
10. **Smallest String With Swaps.** *Why here:* union swap-index pairs, sort within groups. *Key insight:* indices in the same DSU set can be permuted freely → sort each group's characters.
11. **Number of Operations to Make Network Connected.** *Why here:* components vs spare edges. *Key insight:* you need `(components − 1)` extra cables, possible iff spare edges ≥ that.
12. **Bricks Falling / Making a Large Island.** *Why here:* DSU run **in reverse** (re-adding) or with component-size aggregation. *Key insight (large island):* precompute component sizes, then for each empty cell sum the **distinct** neighboring components + 1.

**Difficulty progression:** Easy = component counting and basic connectivity/cycle detection → Medium = union-by-shared-attribute, dynamic grid connectivity, and equality constraints → Hard = grouping-then-reordering, reverse-time DSU, and component-size aggregation.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Union-Find maintains **disjoint sets** with **find** (representative) and **union** (merge) in **O(α(n)) ≈ O(1)**.
- Stored as a **parent-array forest**; same set ⇔ same root.
- Two optimizations are essential: **union by rank/size** (shallow trees) + **path compression** (flatten on find).
- `union` returning **False = already connected = a cycle** (the cycle detector / Kruskal skip rule).
- Track **`count`** for components, **`size`** for component sizes. **Merge-only** (no cheap deletions).

### ⏳ 5-Minute Revision
- **find:** walk to the root, compressing the path; **union:** attach the smaller/shorter tree under the larger/taller.
- **Costs:** none → O(n); one optimization → O(log n); **both → O(α(n))** (inverse Ackermann ≤ 4).
- **Cycle detection (undirected):** edge with `find(u)==find(v)` ⇒ cycle. **Components:** start at `n`, each successful union −1.
- **vs DFS/BFS:** DSU wins for **dynamic/incremental** connectivity (O(α) per edge) vs re-running O(V+E); DFS/BFS for one-shot or shortest paths; DSU can't do **shortest paths** or easy **deletions**.
- **Variations:** rank vs size; full compression vs path halving; **weighted DSU** (relations/offsets); **rollback DSU** (offline deletions); component metadata.
- **Powers Kruskal's MST** (sort edges + union skipping cycles, Topic 23).
- **Traps:** missing an optimization; comparing elements not roots; recursion depth; expecting deletions; non-integer labels (map to indices).

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Same group?" with merges | **Union-Find** (rank/size + path compression). |
| Count components | union edges → return **`count`**. |
| Undirected cycle / redundant edge | `union` returns **False** ⇒ cycle. |
| Minimum spanning tree | **Kruskal** = sort edges + union (skip cycles). |
| Merge by shared attribute | union elements sharing a key, group by root. |
| Dynamic grid connectivity (islands II) | flatten cells, union neighbors as added. |
| Component sizes | union by **size**, `size[find(x)]`. |
| Relationships/offsets | **weighted** DSU. |
| Edge deletions | DSU can't cheaply — rollback DSU / re-traversal. |
| Map labels to indices | dict-to-index, or `r*cols + c` for grids. |

**Golden rules:**
1. Union-Find = **disjoint sets**; `find` (root) + `union` (merge); same set ⇔ same root.
2. **Both optimizations** (union by rank/size + path compression) → **O(α(n)) ≈ O(1)**.
3. **`union` returns False ⇒ already connected ⇒ a cycle** (and Kruskal's skip rule).
4. Track **`count`** (components) and **`size`** (component sizes) in O(1).
5. DSU shines for **dynamic connectivity & merging** — not shortest paths, and **not deletions**.

---

*End of Topic 21 — Union-Find. Type `CONTINUE` for Topic 22 — Shortest Paths: Dijkstra (heap-based, non-negative weights), Bellman-Ford (negative edges & cycle detection), and Floyd-Warshall (all-pairs), with the criteria for choosing each.*
