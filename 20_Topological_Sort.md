# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–19 | Graphs · BFS · DFS | ✅ done |
| **20** | **Topological Sort** | ✅ **this file** |
| 21 | Union-Find (DSU) | ⬜ next (type `CONTINUE`) |
| 22–37 | … (Shortest Paths → Mathematical Algorithms) | ⬜ |

---

# Topic 20 — Topological Sort

> Put the vertices of a **DAG** in a line so that **every edge points forward** — every task comes after all its prerequisites. It's the algorithmic form of "what order can I do these dependent things in?" Two routes get you there: **Kahn's algorithm** (BFS, repeatedly take a task with no remaining prerequisites) and **DFS finish times** (reverse postorder, from Topic 19). Both run in **O(V + E)** and **detect cycles** for free — because a topological order exists **iff** the graph is acyclic.

---

## 1. What Is It?

### Formal definition
A **topological sort** (topological ordering) of a **directed acyclic graph** (DAG) is a linear ordering of its vertices such that for **every directed edge `u → v`, `u` appears before `v`** in the ordering. It exists **if and only if the graph is a DAG** (has no directed cycle), and it is generally **not unique**.

### Intuition
It's a valid **"do this before that"** sequence that respects all dependencies. If "compile A before B" and "compile B before C," then any order that lists A before B before C works. When tasks have a web of prerequisites, a topological sort flattens that web into a single legal schedule — *provided* there's no circular dependency (which would make scheduling impossible).

### Real-world analogy
- **Course prerequisites:** you must take Calculus I before Calculus II before Differential Equations.
- **Getting dressed:** socks before shoes, shirt before jacket (some items are independent, so several valid orders exist).
- **Build / compile order:** a source file's dependencies must be built first (Make, Bazel, npm/apt dependency resolution).
- **Recipe steps / project tasks** with "must finish X before starting Y."

### Why it exists
1. **Dependency resolution** — the canonical way to find an order to perform tasks so each runs after its prerequisites (build systems, package managers, schedulers).
2. **Cycle detection in directed graphs** — if no valid ordering covers all vertices, there's a **circular dependency** (a cycle); topological sort reports this.
3. **Fast DAG algorithms** — processing vertices in topological order lets you compute **DAG shortest/longest paths** in O(V+E) (longest path is NP-hard in general graphs, but easy on a DAG).
4. **Modeling partial orders** — any "precedes" relationship without cycles is a DAG, and its linear extensions are exactly its topological orders.

---

## 2. Core Theory

### 2.1 Defined only for DAGs; not unique
A topological order exists **exactly when the graph is acyclic**. A **cycle** (`A → B → C → A`) is a *circular dependency* — none of those tasks can come first, so no valid ordering exists. When the DAG is not a single chain, **multiple valid orderings** exist (independent tasks can be placed in any relative order).

### 2.2 In-degree = number of prerequisites
The **in-degree** of a vertex is its count of incoming edges = how many prerequisites it still has. A vertex with **in-degree 0** has **no unmet prerequisites** and is **ready to go**. This observation drives Kahn's algorithm.

### 2.3 Algorithm A — Kahn's algorithm (BFS on in-degrees)
"Repeatedly remove a ready task":
```
1. Compute the in-degree of every vertex.
2. Queue all in-degree-0 vertices (the initial "ready" set).
3. While the queue is non-empty:
     pop u → append u to the order
     for each neighbor v of u: in_degree[v] -= 1   (u's prerequisite satisfied)
                               if in_degree[v] == 0: enqueue v   (now ready)
4. If the order has fewer than V vertices → a CYCLE exists.
```
It's BFS-flavored (a queue of "ready" vertices), uses **in-degrees**, and **detects cycles** via the processed-count check.

### 2.4 Algorithm B — DFS finish times (reverse postorder)
From Topic 19: run DFS; when a vertex **finishes** (all descendants explored), push it onto a stack; the **reverse of the finish order is a topological order**. Detect cycles with the **three-color** scheme (a back edge to a gray/in-progress vertex). This works because in a DAG every edge `u → v` has `fin[u] > fin[v]` (§11.2), so reversing finish order puts `u` before `v`.

### 2.5 Cycle detection comes free
- **Kahn's:** if you place **fewer than V** vertices, the remaining ones are stuck in a cycle (their in-degrees never reach 0).
- **DFS:** a **back edge** (edge to a gray vertex) is a cycle.

So "can all courses be finished?" / "is there a circular dependency?" *is* a topological-sort feasibility question.

### 2.6 Useful refinements
- **Lexicographically smallest order:** replace Kahn's queue with a **min-heap** (always take the smallest ready vertex) → O((V+E) log V).
- **Parallel scheduling / critical path:** run Kahn's **level by level**; the number of levels = the **minimum time** if independent tasks run in parallel (the critical-path length).
- **DAG shortest/longest path:** relax edges **in topological order** → O(V+E), even with negative weights (no Dijkstra needed).

---

## 3. Visual Understanding

### 3.1 A DAG and a valid topological order
```
edges (u → v means "u before v"):  5→0, 5→2, 4→0, 4→1, 2→3, 3→1

     5        4
    / \      / \
   ▼   ▼    ▼   ▼
   2   0    0   1        (0 and 1 each have two prerequisites)
   │
   ▼
   3 ─▶ 1

a valid topo order:  5, 4, 2, 3, 1, 0   (scan: every edge points → forward)
ALSO valid:          4, 5, 0, 2, 3, 1   (NOT unique)
```

### 3.2 Kahn's algorithm in action
```
in-degree:  0:2  1:2  2:1  3:1  4:0  5:0
ready queue (in-deg 0): [4, 5]
pop 4 → order=[4] ; in-deg 0→1, 1→1                 queue=[5]
pop 5 → order=[4,5] ; in-deg 0→0, 2→0               queue=[0,2]
pop 0 → order=[4,5,0]                               queue=[2]
pop 2 → order=[4,5,0,2] ; in-deg 3→0                queue=[3]
pop 3 → order=[4,5,0,2,3] ; in-deg 1→0              queue=[1]
pop 1 → order=[4,5,0,2,3,1]                         queue=[]
placed all 6 ⇒ valid (no cycle)
```

### 3.3 DFS finish times → reverse
```
run DFS; push each vertex when it FINISHES (postorder):
finish order (one run): 1, 3, 2, 0, 4, 5
reverse it:             5, 4, 0, 2, 3, 1   ← a topological order
(every edge u→v has fin[u] > fin[v], so reversed → u before v)
```

### 3.4 A cycle ⇒ no topological order
```
A → B → C → A      (circular dependency)
in-degrees: A:1, B:1, C:1  → NO in-degree-0 vertex
Kahn's queue starts empty → order is empty (< V) ⇒ CYCLE detected, no ordering exists
```

---

## 4. Python Implementation

### 4.1 Beginner / Interview — Kahn's algorithm (BFS, with cycle detection)

```python
from collections import deque, defaultdict

def topo_sort_kahn(n, edges):
    """Edges are (u, v) meaning u must come before v. Returns an order, or None if cyclic."""
    graph = defaultdict(list)
    in_degree = [0] * n
    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1                         # v gains a prerequisite

    queue = deque(v for v in range(n) if in_degree[v] == 0)   # ready: no prerequisites
    order = []
    while queue:
        u = queue.popleft()
        order.append(u)
        for v in graph[u]:
            in_degree[v] -= 1                     # one prerequisite of v satisfied
            if in_degree[v] == 0:                 # v is now ready
                queue.append(v)

    return order if len(order) == n else None     # < n placed ⇒ a cycle exists
```

### 4.2 Interview — DFS-based topological sort (reverse finish order)

```python
def topo_sort_dfs(n, edges):
    """Reverse of DFS finish order = topological order. None if cyclic."""
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n
    order = []
    cyclic = [False]

    def dfs(u):
        color[u] = GRAY                           # in progress (on the stack)
        for v in graph[u]:
            if color[v] == GRAY:                  # back edge → cycle
                cyclic[0] = True
            elif color[v] == WHITE:
                dfs(v)
        color[u] = BLACK
        order.append(u)                           # record on FINISH (postorder)

    for v in range(n):
        if color[v] == WHITE:
            dfs(v)
        if cyclic[0]:
            return None
    return order[::-1]                            # reverse finish order
```
**Why both:** Kahn's is iterative and naturally yields **parallel schedules** and **lexicographic** variants; DFS is concise and ties directly to the finish-time theory (Topic 19). They produce (possibly different) valid orders and both detect cycles.

### 4.3 Optimized — lexicographically smallest order & DAG longest path

```python
import heapq
from collections import deque, defaultdict

# Lexicographically SMALLEST topological order: a min-heap instead of a queue
def topo_sort_lex(n, edges):
    graph = defaultdict(list)
    in_degree = [0] * n
    for u, v in edges:
        graph[u].append(v); in_degree[v] += 1
    heap = [v for v in range(n) if in_degree[v] == 0]
    heapq.heapify(heap)                            # always take the smallest ready vertex
    order = []
    while heap:
        u = heapq.heappop(heap)
        order.append(u)
        for v in graph[u]:
            in_degree[v] -= 1
            if in_degree[v] == 0:
                heapq.heappush(heap, v)
    return order if len(order) == n else None      # O((V+E) log V)

# DAG LONGEST PATH: relax edges in topological order (O(V+E); NP-hard on general graphs!)
def longest_path_dag(n, edges):                    # edges: (u, v, weight)
    graph = defaultdict(list)
    in_degree = [0] * n
    for u, v, w in edges:
        graph[u].append((v, w)); in_degree[v] += 1
    queue = deque(v for v in range(n) if in_degree[v] == 0)
    dist = [0] * n
    while queue:                                    # Kahn's order = a valid relaxation order
        u = queue.popleft()
        for v, w in graph[u]:
            dist[v] = max(dist[v], dist[u] + w)     # safe: u finalized before v is processed
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)
    return max(dist)

# PARALLEL scheduling / minimum time: Kahn's LEVEL BY LEVEL → number of levels = critical path
def min_time_parallel(n, edges):
    graph = defaultdict(list)
    in_degree = [0] * n
    for u, v in edges:
        graph[u].append(v); in_degree[v] += 1
    queue = deque(v for v in range(n) if in_degree[v] == 0)
    levels = 0
    seen = 0
    while queue:
        levels += 1
        for _ in range(len(queue)):                 # snapshot one "round" of ready tasks
            u = queue.popleft(); seen += 1
            for v in graph[u]:
                in_degree[v] -= 1
                if in_degree[v] == 0:
                    queue.append(v)
    return levels if seen == n else -1              # -1 ⇒ cycle
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `in_degree` array + `defaultdict(list)` | the standard Kahn's setup |
| **only for DAGs** ⚠️ | a cycle ⇒ no ordering; always check feasibility |
| **always check the cycle case** ⚠️ | Kahn's: `len(order) < n`; DFS: gray back edge |
| edge direction convention ⚠️ | decide `u → v` = "u before v" and build in-degrees accordingly |
| `heapq` for lexicographically smallest | min-heap instead of a plain queue |
| Kahn's **level by level** | snapshot `len(queue)` → parallel rounds / critical path |
| DAG path: relax in topo order | O(V+E), works with negative weights (no Dijkstra) |
| recursion depth (DFS variant) ⚠️ | deep DAG → `RecursionError`; use Kahn's (iterative) |
| reverse the DFS finish order | the finish stack is *reverse* topo order |

---

## 5. Complexity Analysis

| Algorithm | Time | Space | Why |
|---|---|---|---|
| Kahn's (BFS) | **O(V + E)** | O(V) | compute in-degrees O(V+E); each vertex enqueued once; each edge relaxed once |
| DFS-based | **O(V + E)** | O(V) | each vertex visited once, each edge once; recursion/stack O(V) |
| Lexicographically smallest | **O((V + E) log V)** | O(V) | heap push/pop replace O(1) queue ops |
| DAG shortest/longest path | **O(V + E)** | O(V) | one relaxation pass in topo order |

**Why O(V + E):** computing in-degrees scans every edge once (O(E)) and every vertex once (O(V)). Then each vertex is **enqueued and dequeued exactly once** (O(V)), and each edge is **relaxed once** when its source is processed (O(E)). The DFS variant likewise visits each vertex and edge once. So both core algorithms are **O(V + E)** — the canonical graph-traversal bound (Topic 17). The lexicographic variant pays an extra `log V` for heap operations.

**Kahn's vs DFS:**

| | **Kahn's (BFS)** | **DFS-based** |
|---|---|---|
| Data structure | queue of in-degree-0 vertices | recursion + finish stack |
| Iterative | ✅ (no recursion) | recursion (or explicit stack) |
| Cycle detection | placed count `< V` | back edge (gray vertex) |
| Lexicographic order | easy (min-heap) | harder |
| Parallel scheduling / critical path | natural (level by level) | less natural |
| Mental model | "remove ready tasks repeatedly" | "reverse the finish order" |

---

## 6. Dry Runs

### 6.1 Kahn's on a small DAG (edges 0→1, 0→2, 1→3, 2→3)

```
in-degree: 0:0  1:1  2:1  3:2
ready queue: [0]
pop 0 → order=[0]; 1→0, 2→0            queue=[1,2]
pop 1 → order=[0,1]; 3→1               queue=[2]
pop 2 → order=[0,2]; ... wait order=[0,1,2]; 3→0   queue=[3]
pop 3 → order=[0,1,2,3]                queue=[]
placed all 4 ⇒ order [0,1,2,3] (valid)
```

### 6.2 DFS-based on the same DAG

```
dfs(0) → dfs(1) → dfs(3) [finish 3] ; back to 1 [finish 1] ;
       → dfs(2) → 3 already BLACK ; [finish 2] ; back to 0 [finish 0]
finish order: 3, 1, 2, 0
reverse:      0, 2, 1, 3   ← a valid topological order (different from Kahn's, also correct)
```

### 6.3 Cycle detection (edges 0→1, 1→2, 2→1)

```
in-degree: 0:0  1:2  2:1
ready queue: [0]
pop 0 → order=[0]; 1→1                 queue=[]   (1 still needs 2; 2 still needs 1)
queue empty, order has 1 < 3 vertices ⇒ CYCLE (1 ⇄ 2 deadlock) → return None
```

---

## 7. Patterns Recognition

### 7.1 The topological-sort signals

| Pattern | Trigger / clue | Use |
|---|---|---|
| **Dependency ordering** | "build/compile order", "task order", "install dependencies" | Kahn's or DFS topo sort |
| **Course / prerequisite scheduling** | "course schedule", "can finish all courses", "course order" | topo sort + cycle check |
| **Circular-dependency detection** | "is there a cycle in dependencies", "deadlock", "valid schedule?" | feasibility (placed count < V / back edge) |
| **Derive an order from constraints** | "alien dictionary", "rank from comparisons", "sequence reconstruction" | build a DAG of constraints, then topo sort |
| **DAG shortest/longest path / critical path** | "minimum time", "longest chain", "critical path" | relax in topo order / level-by-level Kahn's |
| **Parallel task scheduling** | "minimum semesters/rounds with parallelism" | Kahn's by levels (number of levels) |

### 7.2 Keywords & hidden clues
- "**order / sequence / schedule**" with **"before / prerequisite / dependency / depends on"** → topological sort.
- "**course schedule**", "**build order**", "**compile/link order**", "**package/dependency resolution**" → topo sort.
- "**can you finish all … / is it possible to complete / valid order exists?**" → topo-sort **feasibility** (cycle detection).
- "**alien dictionary / order of letters / reconstruct sequence / rank from pairwise**" → build a constraint **DAG**, then topo sort.
- "**minimum time / semesters / rounds** with tasks in **parallel**", "**critical path**", "**longest chain**" → Kahn's **by levels** / DAG longest path.
- *Anti-signal:* the graph **has cycles** and you need an order anyway → impossible; you can only report the cycle (or must break it first).

### 7.3 The golden topological-sort rules
> **"Order things with dependencies" → topological sort** (Kahn's if you want iterative / parallel / lexicographic; DFS if you think in finish times). It's **DAG-only**, so **always handle the cycle case** (placed count `< V`, or a gray back edge). Many problems are secretly topo sort: **build a DAG from the constraints first**, then sort. And **DAG paths** (shortest/longest/critical) are just edge relaxation **in topological order**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Course Schedule (I)** — feasibility = "is the prerequisite graph acyclic?"
- **Course Schedule II** — return an actual valid order (Kahn's or DFS).
- **Alien Dictionary** — infer a letter ordering from sorted words → build a DAG → topo sort.
- **Parallel Courses / Minimum Semesters** — Kahn's **by levels** (critical-path length).
- **Sequence Reconstruction / Build Order** — does a *unique* topological order exist?

### 8.2 Follow-up questions to anticipate
- "**Detect** the cycle / report which tasks are stuck." → Kahn's leftover (in-degree > 0) vertices, or the DFS gray cycle.
- "Return the **lexicographically smallest** order." → Kahn's with a **min-heap**.
- "Is the order **unique**?" → unique iff at every Kahn's step the ready set has **exactly one** vertex.
- "**Kahn's or DFS** — which and why?" → Kahn's for iterative/parallel/lex; DFS for finish-time reasoning.
- "**Minimum time** if tasks run in parallel?" → number of Kahn's **levels** (critical path).
- "**Longest path** in this DAG?" → relax in topo order (NP-hard on general graphs, easy here).

### 8.3 Edge cases to handle proactively
- **Cyclic** input → no ordering (return None / report the cycle).
- **Disconnected DAG** → multiple components; all in-degree-0 sources seed the queue.
- **Single vertex / no edges** → any order (each vertex independent).
- **Multiple valid orders** → don't assume uniqueness unless asked.
- **Self-loop** (`u → u`) → an immediate cycle (in-degree never 0).
- **Duplicate edges** → may inflate in-degrees; dedup if the problem implies simple edges.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Forgetting the **cycle** case | Kahn's: `len(order) < n`; DFS: gray back edge |
| Applying topo sort to a graph **with cycles** | impossible — must be a DAG (or break cycles first) |
| Wrong **edge direction** (in-degree of the wrong endpoint) | fix the convention: `u → v` = "u before v" |
| Assuming the order is **unique** | usually many valid orders; check the ready-set size for uniqueness |
| **Recursion depth** in DFS variant on a deep DAG | use Kahn's (iterative) |
| Not reversing the **DFS finish order** | the finish stack is *reverse* topological order |
| Mishandling **self-loops / duplicate edges** | treat self-loops as cycles; dedup if needed |
| Lexicographic order with a plain queue | use a **min-heap** |

### 8.5 Phrases that score points
- "These are dependencies, so I'll **topologically sort** — Kahn's algorithm, taking tasks with **in-degree 0**."
- "If I can't place all `V` vertices, there's a **cycle** — a circular dependency, so no valid order exists."
- "For the smallest order I'd swap the queue for a **min-heap**."
- "Minimum time with parallelism is the number of **Kahn's levels** — the critical-path length."

---

## 9. Variations

### 9.1 Kahn's (BFS) vs DFS-based
Two equivalent routes: Kahn's "remove ready tasks" (queue + in-degrees) vs DFS "reverse finish order." Choose by need (iterative/parallel/lex → Kahn's; finish-time reasoning → DFS).

### 9.2 Lexicographically smallest order
Kahn's with a **min-heap** of ready vertices → the alphabetically/numerically smallest valid order, O((V+E) log V).

### 9.3 All topological orderings
**Backtracking** (Topic 26): at each step, try every currently-ready vertex, recurse, undo. Exponential in the worst case (the count is the number of **linear extensions** of the partial order).

### 9.4 DAG shortest / longest path & critical path
Relax edges **in topological order** → O(V+E) shortest *or* longest paths (longest is NP-hard on general graphs). Level-by-level Kahn's gives the **critical-path length** = minimum completion time with unlimited parallelism.

### 9.5 Uniqueness / Hamiltonian-path check
A topological order is **unique iff** at every Kahn's step exactly one vertex is ready — equivalently, the DAG has a **Hamiltonian path** connecting consecutive vertices in the order (used in "sequence reconstruction").

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Any valid order, iteratively | Kahn's (BFS) |
| Order via finish-time logic | DFS-based |
| Smallest order | Kahn's + min-heap |
| All orders | backtracking |
| Min time with parallelism / critical path | Kahn's by levels |
| Shortest/longest path on a DAG | relax in topo order |

---

## 10. Connections

```
TOPOLOGICAL SORT (Topic 20)  ── linear order of a DAG; every edge forward ──┐
   │                                                                         │
   ├── DAG = acyclic directed Graph (17); exists IFF acyclic                 │
   │                                                                         │
   ├── Algorithm A: Kahn's — BFS (18) on in-degrees, queue (08)             │
   ├── Algorithm B: DFS (19) finish times — reverse postorder               │
   │                                                                         │
   ├── CYCLE DETECTION (directed): placed count < V  /  gray back edge       │
   │                                                                         │
   ├── ENABLES: DAG shortest/longest path (relax in topo order) → Sh. Paths (22)
   │            critical path / parallel scheduling (Kahn's by levels)       │
   │                                                                         │
   └── APPLICATIONS: build systems, package managers, course scheduling,
                     spreadsheet recalculation, linker symbol resolution
```

**Mantra:** *Dependencies to order → topological sort. Kahn's = remove in-degree-0 tasks (queue); DFS = reverse finish order. DAG-only → always check for a cycle. DAG path problems = relax in topo order; parallel time = number of Kahn's levels.*

---

## 11. Mathematical Foundation

### 11.1 A topological order exists ⟺ the graph is a DAG
**(⇐ acyclic → orderable.)** Every finite DAG has at least one **source** (a vertex with in-degree 0): if every vertex had an incoming edge, you could walk backward forever and, being finite, would repeat a vertex — a cycle, contradiction. Place a source first, remove it (the rest stays a DAG), and induct → a full ordering. **(⇒ orderable → acyclic.)** If a cycle `v₁ → v₂ → … → v₁` existed, any ordering would need `v₁` before `v₂` before … before `v₁` — impossible. Hence orderability ⟺ acyclicity. This is exactly why topological sort doubles as a **cycle detector**.

### 11.2 DFS finish-time order = reverse topological order
For any edge `u → v` in a DAG, **`fin[u] > fin[v]`** (proven in Topic 19 §11.5: `v` is not an ancestor of `u`, so DFS finishes `v` before `u`). Therefore listing vertices by **decreasing finish time** puts `u` before `v` for every edge → a valid topological order. Equivalently, pushing each vertex on finish and **reversing** the stack gives the order.

### 11.3 Kahn's correctness (the in-degree-0 invariant)
**Invariant:** the queue always holds vertices **all of whose prerequisites have already been placed**. Initially these are the original sources (in-degree 0). When a placed vertex `u` is removed, each neighbor's remaining-prerequisite count drops by one; a neighbor reaching 0 has now had *all* its prerequisites placed and is correctly enqueued. Thus every vertex is output **only after all its predecessors**, which is precisely a topological order. If some vertices never reach in-degree 0, they lie on a **cycle** (their mutual prerequisites can never all be satisfied) — detected by `placed < V`.

### 11.4 Counting orderings (linear extensions)
The number of distinct topological orders equals the number of **linear extensions** of the partial order the DAG represents — which can be **exponential** (e.g., `n` mutually independent vertices admit `n!` orders). Counting linear extensions is #P-complete in general, which is why "all orderings" uses backtracking rather than a formula.

### 11.5 Why DAG paths are easy in topological order
Process vertices in topological order and relax each outgoing edge. When you process `u`, **all predecessors of `u` have already been finalized** (they come earlier in the order), so `dist[u]` is correct before it's used to relax `u`'s out-edges. One pass therefore computes correct shortest **or** longest path distances in **O(V+E)** — no priority queue, and it tolerates negative weights (and longest path, NP-hard on general graphs, becomes trivial). The critical-path length equals the longest such path.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A DEPENDENCY-ORDERING PROBLEM?
   "Order/schedule with prerequisites/dependencies"? "Build/compile/install order"?
   "Can all be completed / circular dependency?" "Derive an order from constraints"?
   → topological sort. (Often you must BUILD the DAG from the constraints first.)

STEP 2 — BUILD THE DAG
   Vertices = items/tasks. Edge u → v for each "u must come before v".
   Decide the direction convention and accumulate in-degrees.

STEP 3 — CHOOSE THE ALGORITHM
   iterative / parallel / lexicographic → KAHN'S (queue or min-heap of in-degree-0)
   finish-time reasoning / concise      → DFS (reverse postorder, gray = cycle)

STEP 4 — RUN IT (and detect cycles)
   Kahn's: pop a ready vertex, append, decrement neighbors, enqueue new-zeros.
   DFS: record on finish, reverse at the end. CYCLE if placed < V / gray back edge.

STEP 5 — ANSWER THE ACTUAL QUESTION & VERIFY
   order? feasibility? unique? min parallel time (levels)? DAG path (relax in order)?
   Edges: cycles, disconnected DAG, single vertex, self-loops, multiple orders.
   Confirm O(V+E) (or O((V+E) log V) for lexicographic).
```

---

## 13. Practice Problems

### Easy
1. **Course Schedule.** *Why here:* the canonical feasibility = cycle check. *Key insight:* all courses finishable ⇔ the prerequisite graph is a DAG (Kahn's places all V / DFS finds no back edge).
2. **Find the Town Judge.** *Why here:* in-/out-degree reasoning (a topo-sort cousin). *Key insight:* the judge has in-degree `n−1`, out-degree 0.
3. **Build a simple dependency order.** *Why here:* basic Kahn's. *Key insight:* start from in-degree-0 items, peel them off in waves.
4. **Kahn's vs DFS on the same DAG.** *Why here:* see two valid orders. *Key insight:* topological order isn't unique.

### Medium
5. **Course Schedule II.** *Why here:* return an actual order. *Key insight:* Kahn's output order (or reversed DFS finish order) is a valid schedule; empty/short ⇒ cycle.
6. **Alien Dictionary.** *Why here:* infer constraints, then sort. *Key insight:* adjacent sorted words give "letter a before letter b" edges; build a DAG and topo sort (watch the invalid-prefix edge case).
7. **Parallel Courses / Minimum Number of Semesters.** *Why here:* Kahn's **by levels**. *Key insight:* each level = one semester of independent courses; #levels = minimum time (critical path).
8. **Minimum Height Trees.** *Why here:* a "peel leaves" cousin of Kahn's on an undirected tree. *Key insight:* repeatedly remove degree-1 leaves; the last 1–2 remaining are the centroids.

### Hard
9. **Sequence Reconstruction.** *Why here:* uniqueness of a topological order. *Key insight:* the order is unique iff at every Kahn's step exactly one vertex is ready (and the subsequences are consistent).
10. **Parallel Courses II / Job Scheduling with constraints.** *Why here:* topo structure + extra resource/deadline limits (often DP/bitmask on top). *Key insight:* respect the DAG, but the scheduling layer needs more than plain topo sort.
11. **Largest Color Value in a Directed Graph.** *Why here:* DAG DP over a topological order (and cycle detection). *Key insight:* process in topo order, accumulating per-color path counts; a cycle ⇒ answer is undefined (−1).
12. **Strange Printer II / Sort Items by Groups Respecting Dependencies.** *Why here:* **two-level** topological sort (groups, then items within groups). *Key insight:* topo-sort the groups and the items separately, then stitch — detect cycles at both levels.

**Difficulty progression:** Easy = feasibility (cycle check) and basic Kahn's → Medium = producing orders, inferring a DAG from constraints (alien dictionary), and parallel scheduling by levels → Hard = uniqueness, DAG DP over a topological order, and multi-level / constrained scheduling.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Topological sort = order a **DAG** so **every edge points forward** (each task after its prerequisites).
- Exists **iff acyclic** → it's also a **cycle detector**; the order is **not unique**.
- **Kahn's (BFS):** repeatedly take an **in-degree-0** vertex; if `< V` placed → cycle.
- **DFS:** **reverse of finish order**; back edge to a gray vertex → cycle.
- Both **O(V+E)**. Min-heap → **lexicographically smallest**; Kahn's by levels → **parallel/critical path**.

### ⏳ 5-Minute Revision
- **In-degree** = #prerequisites; in-degree 0 = ready. Kahn's: pop ready → append → decrement neighbors → enqueue new zeros.
- **DFS:** record on finish (postorder), reverse at the end; three-color cycle check.
- **Cycle detection:** Kahn's `placed < V`; DFS gray back edge. "Can finish all?" = feasibility.
- **Costs:** O(V+E) both; O((V+E) log V) lexicographic.
- **DAG paths:** relax edges **in topological order** → O(V+E) shortest *or* longest (longest is NP-hard on general graphs); critical path = longest path = #Kahn's levels.
- **Build the DAG from constraints** (alien dictionary, sequence reconstruction) before sorting.
- **Uniqueness:** exactly one ready vertex at every Kahn's step.
- **Traps:** missing cycle case; wrong edge direction; assuming uniqueness; recursion depth (DFS); forgetting to reverse the finish order; self-loops/duplicate edges.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Dependencies / build / course order | **topological sort** (Kahn's or DFS). |
| "Can all be finished / circular?" | feasibility: Kahn's `placed < V` / DFS gray back edge. |
| Need an actual order | Kahn's output (or reversed DFS finish order). |
| Smallest order | Kahn's with a **min-heap**. |
| Order from comparisons (alien dict) | build a **constraint DAG**, then topo sort. |
| Min time with parallelism | Kahn's **by levels** (critical path). |
| Longest chain / DAG path | relax **in topological order**. |
| Is the order unique? | exactly one ready vertex each step. |
| Deep DAG | **Kahn's** (iterative) to avoid recursion limits. |
| Edge direction | `u → v` = "u before v"; in-degree of `v`. |

**Golden rules:**
1. Topological sort orders a **DAG** so every edge points **forward** — dependency resolution.
2. **Kahn's** = peel in-degree-0 vertices (queue); **DFS** = reverse finish order.
3. **Exists iff acyclic** → it doubles as a **cycle detector** (always check the cycle case).
4. Both are **O(V+E)**; min-heap → lexicographic; level-by-level Kahn's → parallel/critical path.
5. Many problems hide a topo sort — **build the DAG from the constraints first**; DAG paths = relax in topo order.

---

*End of Topic 20 — Topological Sort. Type `CONTINUE` for Topic 21 — Union-Find (Disjoint Set Union): near-O(1) connectivity with union by rank and path compression, and its starring role in Kruskal's MST and dynamic-connectivity problems.*
