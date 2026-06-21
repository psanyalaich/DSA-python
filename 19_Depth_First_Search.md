# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–18 | Graphs · Breadth-First Search | ✅ done |
| **19** | **Depth-First Search (DFS)** | ✅ **this file** |
| 20 | Topological Sort | ⬜ next (type `CONTINUE`) |
| 21–37 | … (Union-Find → Mathematical Algorithms) | ⬜ |

---

# Topic 19 — Depth-First Search (DFS)

> Explore a graph by going **as deep as possible along each branch before backtracking** — using a **stack** (explicit, or the call stack via recursion). Where BFS spreads in rings, DFS plunges down one path to a dead end, retreats to the last junction, and tries the next. It's the engine behind **connectivity/components, cycle detection, topological sort, pathfinding, and backtracking**. Its tools are the stack (Topic 07) and recursion (Topic 02); its structural payoff is the **discovery/finish-time** framework and **edge classification**.

---

## 1. What Is It?

### Formal definition
**Depth-First Search** is a graph traversal that, from a source, repeatedly advances to an **unvisited neighbor** — going **deeper** — and only **backtracks** when the current vertex has no unvisited neighbors left. It is naturally **recursive** (using the call stack) or **iterative** (using an explicit stack). DFS visits every vertex reachable from the source in **O(V + E)**.

### Intuition
Solving a **maze with a ball of string** (Theseus in the labyrinth): follow one corridor to its end; if it's a dead end, **walk back** (unspooling) to the last junction and try a different corridor; repeat until everything reachable has been seen. DFS commits fully to one branch before considering alternatives — the opposite of BFS's cautious layer-by-layer expansion.

### Real-world analogy
- **Maze / labyrinth exploration** — go deep, backtrack at dead ends.
- **Exploring a cave system** branch by branch before returning to try another.
- **A recursive file-system search** — descend into a folder completely before moving to the next sibling.
- **Solving a puzzle by trial** — commit to a choice, explore its consequences, undo if it fails (backtracking).

### Why it exists
1. **Connectivity & components** — DFS naturally floods an entire connected region, so counting components or labeling reachable sets is direct.
2. **Cycle detection** — a "back edge" to a vertex still being explored reveals a cycle (directed and undirected).
3. **Topological ordering** — in a DAG, **finish times** give a valid dependency order (Topic 20).
4. **Pathfinding & backtracking** — enumerating paths, generating combinations, and constraint search (Topic 26) are all DFS over a (possibly implicit) state space.

---

## 2. Core Theory

### 2.1 The mechanic: go deep, then backtrack
DFS expands the **most recently discovered** vertex first (LIFO) — fully exploring that vertex's reachable subgraph before returning. Recursion makes the call stack do this implicitly; an explicit stack does it manually. Both visit each vertex once and scan each edge once → **O(V + E)**.

### 2.2 Recursive vs iterative
- **Recursive DFS** is concise (the call stack *is* the DFS stack) but in Python is capped by the **recursion limit (~1000 frames)** — a long/skewed graph can raise `RecursionError`.
- **Iterative DFS** uses an explicit `list` as a stack, sidestepping the recursion limit; it's the safe choice for large or deep graphs (the same stack-vs-recursion duality as Topic 07).

### 2.3 Discovery and finish times (the timestamp framework)
Stamp each vertex twice: **discovery time** `disc[u]` when DFS first visits `u`, and **finish time** `fin[u]` when DFS has explored *all* of `u`'s descendants and returns from it. These timestamps expose the graph's structure (cycle detection, topological order, ancestry).

### 2.4 The parenthesis structure
Discovery/finish intervals `[disc[u], fin[u]]` behave like **balanced parentheses**: for any two vertices, the intervals are either **disjoint** (neither is an ancestor of the other) or **properly nested** (the contained one is a **descendant**). They are *never* partially overlapping. This **parenthesis theorem** (§11.1) is the formal backbone of DFS-based reasoning.

### 2.5 Edge classification (what DFS reveals)
As DFS runs, each edge `u → v` is one of (directed graphs):

| Edge type | Condition (`v`'s state when seen from `u`) | Meaning |
|---|---|---|
| **Tree edge** | `v` is **unvisited** (white) | part of the DFS tree |
| **Back edge** | `v` is **in progress** (gray, an ancestor) | **a cycle!** |
| **Forward edge** | `v` is **finished** (black) descendant | non-tree shortcut down |
| **Cross edge** | `v` is **finished** (black), not an ancestor | between different subtrees |

**Undirected** graphs have only **tree** and **back** edges. The crucial one is the **back edge = cycle**.

### 2.6 The three-color scheme (and what DFS is *for*)
Color vertices **WHITE** (unvisited), **GRAY** (discovered, still on the recursion stack), **BLACK** (finished). A **gray neighbor = back edge = cycle**. This drives DFS's main jobs:
- **Connectivity/components:** restart DFS from each unvisited vertex; each restart = one component.
- **Directed cycle detection:** a back edge to a **gray** vertex (⚠️ plain "visited" is *not* enough — you need the gray/in-progress distinction).
- **Undirected cycle detection:** reaching an already-visited vertex that is **not the parent**.
- **Topological sort:** the **reverse of finish order** in a DAG (Topic 20).
- **Backtracking:** DFS over a state space, undoing choices on the way back (Topic 26).

---

## 3. Visual Understanding

### 3.1 DFS goes deep, then backtracks
```
        A
       / \
      B   E        DFS(A): go to B → C (dead end) → back to B → D (dead end)
     / \           → back to B → back to A → E
    C   D
DFS visit order:  A, B, C, D, E   (one branch fully, then backtrack)
BFS visit order:  A, B, E, C, D   (level by level — contrast)
```

### 3.2 The recursion (call) stack peaks at the longest path
```
dfs(A) → dfs(B) → dfs(C)            stack: [A,B,C]   (C is a leaf → return)
                → dfs(D)            stack: [A,B,D]   (D leaf → return; B done)
       → dfs(E)                     stack: [A,E]     (E leaf → return; A done)
max stack depth = length of the LONGEST root-to-leaf path = O(height)
(in Python a long chain → RecursionError → use an iterative stack)
```

### 3.3 Discovery / finish times nest like parentheses
```
        1/8 (A)             d/f written as discovery/finish
       /      \
   2/5 (B)   6/7 (E)
     |
   3/4 (C)
parenthesization:  A( B( C( )C )B  E( )E )A
intervals:  [1,8] ⊃ [2,5] ⊃ [3,4]  ,  [6,7] ⊂ [1,8]
C ⊂ B (descendant) ; B and E disjoint (siblings)
```

### 3.4 Back edge = cycle (directed, three colors)
```
WHITE = unvisited · GRAY = on the stack (ancestor) · BLACK = finished
   A ─▶ B ─▶ C
        ▲_____|        edge C → B: B is GRAY (an ancestor) ⇒ BACK EDGE ⇒ CYCLE
rule: edge to GRAY = back edge = cycle ; to WHITE = tree edge ;
      to BLACK = forward/cross (no cycle)
```

---

## 4. Python Implementation

### 4.1 Beginner — recursive DFS traversal

```python
def dfs_recursive(graph, start, visited=None, order=None):
    if visited is None:
        visited, order = set(), []
    visited.add(start)                       # mark on visit
    order.append(start)
    for nbr in graph[start]:
        if nbr not in visited:
            dfs_recursive(graph, nbr, visited, order)   # go DEEP, then backtrack
    return order
```

### 4.2 Interview — iterative DFS, components, and cycle detection

```python
# ITERATIVE DFS with an explicit stack (avoids Python's recursion limit)
def dfs_iterative(graph, start):
    visited, order, stack = set(), [], [start]
    while stack:
        node = stack.pop()                   # LIFO → depth-first
        if node in visited:                  # may be pushed more than once
            continue
        visited.add(node)                    # mark on POP, with the skip-guard above
        order.append(node)
        for nbr in reversed(graph[node]):    # reversed → matches recursive order
            if nbr not in visited:
                stack.append(nbr)
    return order

# CONNECTED COMPONENTS (undirected): one DFS per unvisited vertex
def count_components(graph, n):
    visited, count = set(), 0
    for v in range(n):
        if v not in visited:
            count += 1                       # a new component
            stack = [v]
            while stack:
                node = stack.pop()
                if node in visited:
                    continue
                visited.add(node)
                stack.extend(w for w in graph[node] if w not in visited)
    return count

# DIRECTED cycle detection — three colors (back edge to a GRAY vertex)
def has_cycle_directed(graph, n):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n
    def dfs(u):
        color[u] = GRAY                      # u now in progress (on the stack)
        for v in graph[u]:
            if color[v] == GRAY:             # back edge → CYCLE
                return True
            if color[v] == WHITE and dfs(v):
                return True
        color[u] = BLACK                     # u fully explored
        return False
    return any(color[v] == WHITE and dfs(v) for v in range(n))

# UNDIRECTED cycle detection — visited neighbor that isn't the parent
def has_cycle_undirected(graph, n):
    visited = set()
    def dfs(u, parent):
        visited.add(u)
        for v in graph[u]:
            if v not in visited:
                if dfs(v, u):
                    return True
            elif v != parent:                # visited & not where we came from → cycle
                return True
        return False
    return any(v not in visited and dfs(v, -1) for v in range(n))
```
**Why these matter:** the iterative version marks visited **on pop** with a skip-guard (a vertex can be pushed by several neighbors before processing); directed cycle detection needs the **gray** state (a plain visited set would misfire on forward/cross edges); undirected needs the **parent** check (the edge back to where you came from isn't a cycle).

### 4.3 Optimized — discovery/finish times, all-paths backtracking, grid DFS

```python
# DISCOVERY / FINISH times (the basis of topo sort and ancestry)
def dfs_times(graph, n):
    disc, fin, visited, t = [0]*n, [0]*n, [False]*n, [1]
    def dfs(u):
        visited[u] = True
        disc[u] = t[0]; t[0] += 1
        for v in graph[u]:
            if not visited[v]:
                dfs(v)
        fin[u] = t[0]; t[0] += 1             # stamped when ALL descendants are done
    for v in range(n):
        if not visited[v]:
            dfs(v)
    return disc, fin

# ALL PATHS from start to target (DFS + backtracking, Topic 26)
def all_paths(graph, start, target):
    result, path = [], [start]
    def dfs(node):
        if node == target:
            result.append(path[:]); return   # record a complete path (copy!)
        for nbr in graph[node]:
            path.append(nbr)                  # choose
            dfs(nbr)                          # explore
            path.pop()                        # un-choose (BACKTRACK)
    dfs(start)
    return result

# GRID DFS — Number of Islands (sink each island as you find it)
def num_islands(grid):
    if not grid: return 0
    rows, cols = len(grid), len(grid[0])
    def dfs(r, c):
        if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] != '1':
            return
        grid[r][c] = '0'                      # mark visited by sinking
        dfs(r+1, c); dfs(r-1, c); dfs(r, c+1); dfs(r, c-1)
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1; dfs(r, c)         # each new land cell = one island
    return count
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| recursion = the DFS stack | concise, but **capped at ~1000 frames** in Python |
| **`sys.setrecursionlimit(10**6)`** | raise the limit for deep/skewed graphs (or go iterative) |
| iterative DFS: mark on **pop** + skip-guard | a vertex may be pushed multiple times before processing |
| `reversed(graph[node])` (iterative) | makes iterative order match recursive order (optional) |
| **directed cycle needs GRAY**, not "visited" ⚠️ | a finished (black) neighbor is a forward/cross edge, *not* a cycle |
| **undirected cycle: skip the parent** ⚠️ | the edge back to the parent isn't a cycle |
| grid: sink visited cells (`'1' → '0'`) | avoids a separate visited set (mutates input — note it) |
| backtracking: append a **copy** of the path | `path[:]`, or the recorded path mutates later |
| restart DFS per unvisited vertex | required to cover **disconnected** graphs / count components |

---

## 5. Complexity Analysis

| Setting | Time | Space | Why |
|---|---|---|---|
| DFS, adjacency **list** | **O(V + E)** | O(V) | each vertex visited once; each edge scanned once (twice undirected); stack + visited O(V) |
| DFS, adjacency **matrix** | **O(V²)** | O(V) | scanning a vertex's neighbors is an O(V) row scan |
| DFS on a **grid** (R×C) | **O(R·C)** | O(R·C) | each cell once, O(1) neighbors |
| Recursive DFS | O(V+E) | **O(longest path)** stack | recursion depth = longest path; skewed → O(V) → `RecursionError` risk |

**Why O(V + E):** DFS visits each vertex exactly once (the visited check prevents revisits) → O(V); when it visits a vertex it scans that vertex's adjacency list once, so across the run each edge is examined a constant number of times → O(E). Total **O(V + E)** with an adjacency list. (A matrix forces O(V) neighbor scans → O(V²).) The key space subtlety: **DFS stack depth equals the longest path** (the tree height), which is `O(log n)`-ish for balanced structures but `O(V)` for a long chain — hence the recursion-limit pitfall.

**DFS vs BFS (Topic 18):**

| | **DFS** | **BFS (18)** |
|---|---|---|
| Structure | stack / recursion (LIFO) | queue (FIFO) |
| Order | **deep first** | level by level |
| Shortest path (unweighted) | ❌ no (finds *a* path) | ✅ yes |
| Space | O(longest path / height) | O(max width) |
| Natural for | **connectivity, cycles, topo sort, backtracking, SCC** | **shortest path, levels, "nearest"** |
| Cheaper memory when | the graph is **wide/shallow** | the graph is **deep/narrow** |

---

## 6. Dry Runs

### 6.1 Recursive DFS (graph: A→B, A→E, B→C, B→D)

```
dfs(A): visit A → go to B
  dfs(B): visit B → go to C
    dfs(C): visit C, no neighbors → return
  back in B → go to D
    dfs(D): visit D, no neighbors → return
  B done → return
back in A → go to E
  dfs(E): visit E → return
A done.   order: A, B, C, D, E   (max stack depth 3 = path A→B→C)
```

### 6.2 Discovery/finish times for the same graph

```
A disc=1 ; B disc=2 ; C disc=3, fin=4 ; D disc=5, fin=6 ; B fin=7 ;
E disc=8, fin=9 ; A fin=10
intervals: A[1,10] ⊃ B[2,7] ⊃ {C[3,4], D[5,6]} ; E[8,9] ⊂ A, disjoint from B
reverse finish order: A, E, B, D, C ... (finish times: A10 E9 B7 D6 C4)
→ topological order candidate (for a DAG): A, E, B, D, C  (Topic 20)
```

### 6.3 Directed cycle detection (edges 0→1, 1→2, 2→0)

```
dfs(0): color[0]=GRAY → neighbor 1
  dfs(1): color[1]=GRAY → neighbor 2
    dfs(2): color[2]=GRAY → neighbor 0
      color[0] == GRAY → BACK EDGE → return True (cycle 0→1→2→0)
cycle detected. (Note: if 0 were BLACK instead of GRAY, it would be a finished
node — a forward/cross edge — and NOT signal a cycle.)
```

---

## 7. Patterns Recognition

### 7.1 The DFS signals

| Pattern | Trigger / clue | DFS use |
|---|---|---|
| **Connected components / regions** | "number of islands/provinces", "friend circles", "count groups" | flood each component; restart per unvisited vertex |
| **Cycle detection** | "does the graph have a cycle", "can finish all courses", "deadlock" | back edge (directed → gray; undirected → non-parent) |
| **Topological order** | "build/compile order", "course schedule II", "task ordering" | reverse of finish times in a DAG (Topic 20) |
| **All paths / path existence / path sum** | "all paths from source to target", "does a path exist", "root-to-leaf sum" | recurse, recording/checking along the way |
| **Backtracking / generate all** | "all permutations/combinations/subsets", "N-queens", "word search" | DFS over a state space, undo on return (Topic 26) |
| **Flood fill / region filling** | "fill region", "surrounded regions", "color a connected area" | DFS from seeds, mark reached cells |
| **Reachability / closure** | "can A reach B", "nodes reachable from X" | DFS from X |

### 7.2 Keywords & hidden clues
- "**connected / component / island / province / region / group**" → DFS (or BFS / union-find, Topic 21).
- "**cycle / can you finish / deadlock / circular dependency**" → DFS **cycle detection** (gray for directed).
- "**order / build order / prerequisites / schedule**" on a DAG → DFS finish times → **topological sort** (20).
- "**all paths / every path / path sum / does a path exist**" → DFS (often with backtracking).
- "**all permutations/combinations/subsets, N-queens, sudoku, word search, generate**" → **backtracking** (DFS, Topic 26).
- "**flood fill / surrounded / capture regions**" → DFS/BFS flood.
- *Anti-signal:* "**shortest** path / **minimum** steps" (unweighted) → **BFS** (18), not DFS — DFS doesn't give shortest paths.

### 7.3 The golden DFS rules
> **Reach for DFS for connectivity, cycles, ordering, paths, and backtracking** — anything where you fully explore a branch or use "deep-then-back." Use the **three-color** scheme for directed cycle detection (a **back edge to a gray vertex**), the **parent check** for undirected cycles, and **finish times** for topological order. Watch Python's **recursion limit** on deep graphs — go iterative. And for **shortest paths**, use **BFS**, not DFS.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Number of Islands / Provinces / Connected Components** — component counting via flood DFS.
- **Course Schedule (I)** — directed **cycle detection** ("can all courses be finished?").
- **Clone Graph** — DFS with a vertex→clone map.
- **Surrounded Regions / Pacific Atlantic Water Flow** — DFS from borders/oceans.
- **Path Sum / Binary Tree Paths / All Paths From Source to Target** — DFS path enumeration.
- **Word Search / Permutations / Subsets / N-Queens** — **backtracking** (Topic 26).

### 8.2 Follow-up questions to anticipate
- "Do it **iteratively** (no recursion)." → explicit stack (avoids the recursion limit).
- "What about a **very deep** graph?" → `sys.setrecursionlimit` or iterate.
- "**Directed vs undirected** cycle detection?" → gray-node back edge vs visited-non-parent.
- "**DFS or BFS** here?" → DFS for connectivity/cycles/ordering/backtracking; **BFS for shortest paths**.
- "Produce a **topological order**." → reverse finish times (Topic 20).
- "Find **strongly connected components**." → Kosaraju/Tarjan (two DFS passes, Topic 34).

### 8.3 Edge cases to handle proactively
- **Disconnected** graph — restart DFS from every unvisited vertex.
- **Self-loops** (`u→u`) and **parallel edges**.
- **Single vertex / empty** graph.
- **Deep / skewed** graph — recursion-depth overflow.
- **Cycles** — the visited set (or colors) prevents infinite recursion.
- **Undirected parent edge** — don't count it as a cycle.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Directed cycle detection with only a visited set | use **three colors**; cycle = back edge to a **gray** vertex |
| Undirected: flagging the parent edge as a cycle | skip the vertex you came from (`v != parent`) |
| Recursion overflow on deep graphs | iterate, or raise `sys.setrecursionlimit` |
| Iterative DFS marking on push without dedup | mark on **pop** with a `if visited: continue` guard |
| Backtracking: storing the live path | append a **copy** (`path[:]`) |
| Forgetting to restart for disconnected graphs | loop over **all** vertices |
| Using DFS for shortest paths | DFS finds *a* path; **BFS** finds the shortest (unweighted) |
| Mutating the graph/grid mid-DFS unexpectedly | sink/mark deliberately, and note that you're mutating input |

### 8.5 Phrases that score points
- "I'll **flood each component** with DFS, restarting from every unvisited vertex to count groups."
- "For a **directed** cycle I use **three colors** — a back edge to a **gray** (in-progress) vertex means a cycle."
- "A **topological order** is the **reverse of DFS finish times** in a DAG."
- "Because the graph could be **deep**, I'll do **iterative** DFS to avoid a recursion-limit crash — and for **shortest paths** I'd use BFS instead."

---

## 9. Variations

### 9.1 Recursive vs iterative DFS
Recursive is concise (call stack = DFS stack); iterative uses an explicit stack to dodge the recursion limit on deep/large graphs. Same O(V+E).

### 9.2 Preorder / postorder DFS (tree link, Topic 11)
Recording a vertex **before** recursing = preorder; **after** = postorder. Postorder (finish order) underlies topological sort and many bottom-up tree computations.

### 9.3 Three-color DFS
White/gray/black drives **cycle detection** (gray back edge) and **topological sort**, and is the standard correctness framework for directed-graph DFS.

### 9.4 DFS for strongly connected components (→ Topic 34)
**Kosaraju** (two DFS passes — one on the graph, one on its transpose, in reverse finish order) and **Tarjan** (one pass with low-link values) decompose a directed graph into SCCs in O(V+E).

### 9.5 Backtracking (→ Topic 26)
DFS over a **state space**: choose → explore → undo. Powers permutations, combinations, subsets, N-queens, Sudoku, and word search — the most common DFS interview disguise.

### 9.6 Iterative deepening DFS (IDDFS)
Repeated depth-limited DFS with increasing limits — combines DFS's **low memory** with BFS-like **shortest-path** behavior; used in AI/game search when the tree is huge.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Connectivity / components | DFS (or BFS / union-find, 21) |
| Cycle detection | DFS (gray back edge / non-parent) |
| Topological order | DFS finish times / Kahn's BFS (20) |
| All paths / generate all | DFS + backtracking (26) |
| Shortest path (unweighted) | **BFS** (18), not DFS |
| Low-memory deep search w/ optimal depth | IDDFS |
| Strongly connected components | Kosaraju / Tarjan (34) |

---

## 10. Connections

```
DFS (Topic 19)  ── go deep, then backtrack; stack/recursion ──┐
   │                                                           │
   ├── runs on a Graph (17); ENGINE is a Stack (07) / Recursion (02)
   │                                                           │
   ├── tree pre/in/post-order traversals (11) ARE DFS          │
   │                                                           │
   ├── ENABLES:                                                │
   │     connectivity / components   (flood + restart)         │
   │     cycle detection             (back edge: gray / non-parent)
   │     Topological Sort (20)       (reverse finish times)    │
   │     Backtracking (26)           (state-space DFS)         │
   │     SCC, bridges, articulation  (Advanced Graph, 34)      │
   │                                                           │
   ├── vs BFS (18): depth vs breadth; DFS ≠ shortest paths     │
   └── Union-Find (21) is an alternative for connectivity      │
```

**Mantra:** *Connectivity, cycles, ordering, paths, backtracking → DFS (deep-then-back). Directed cycle = back edge to a gray vertex; topo order = reverse finish times. Shortest path? Not DFS — that's BFS. Deep graph? Go iterative.*

---

## 11. Mathematical Foundation

### 11.1 The parenthesis theorem
In any DFS, for two vertices `u` and `v`, exactly one holds: (a) the intervals `[disc[u], fin[u]]` and `[disc[v], fin[v]]` are **disjoint** (neither is a descendant of the other), or (b) one interval is **entirely contained** within the other (the contained vertex is a **descendant** in the DFS tree). They are **never** partially overlapping — discovery/finish events nest like balanced parentheses. This gives a clean, provable notion of ancestry from timestamps alone, and underlies edge classification and topological ordering.

### 11.2 The white-path theorem
At the moment `u` is discovered, vertex `v` becomes a **descendant of `u`** in the DFS tree **iff** there exists a path from `u` to `v` consisting **entirely of white (undiscovered) vertices** at that instant. This characterizes the DFS tree precisely and explains why DFS captures *all* of a vertex's currently-reachable, not-yet-seen subgraph as its subtree.

### 11.3 Back edges ⟺ cycles
A directed graph has a **cycle iff a DFS produces a back edge** (an edge to a gray/ancestor vertex). Proof sketch: a back edge `u → v` plus the tree path `v ⇝ u` forms a cycle; conversely, on a cycle the first-discovered vertex `v` is an ancestor of the others (white-path theorem), so the edge entering `v` from within the cycle is a back edge. For **undirected** graphs the analogue is reaching a visited vertex **other than the parent**. This is the formal basis of DFS cycle detection — and why a plain "visited" flag is insufficient for directed graphs (it can't distinguish a back edge from a forward/cross edge).

### 11.4 Why DFS is O(V + E)
Each vertex is discovered once (the visited mark blocks re-entry) → **O(V)**. When discovered, DFS scans that vertex's adjacency list exactly once; summed over all vertices this touches each edge a constant number of times → **O(E)**. Total **O(V + E)** with an adjacency list (a matrix gives O(V²) due to O(V) neighbor scans).

### 11.5 Topological order = reverse finish order
In a **DAG**, sorting vertices by **decreasing finish time** yields a valid topological order. Proof: for any edge `u → v`, since there's no cycle, `v` is not an ancestor of `u`; DFS finishes `v` before `u` (either `v` is a descendant finished within `u`'s interval, or `v` was finished earlier in a different subtree) — so `fin[u] > fin[v]`. Thus every edge points from a **later** finish to an **earlier** one, and reverse-finish order respects all edges. (Topic 20 builds the algorithm on this.)

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A DFS JOB? (connectivity / cycles / ordering / paths / backtracking)
   "Components / islands"? "Cycle / can finish"? "Build order"? "All paths"?
   "Generate all / N-queens / word search"? → DFS.
   (If it's "shortest / minimum steps" unweighted → BFS (18), not DFS.)

STEP 2 — IDENTIFY THE GRAPH (often implicit)
   Explicit graph? Grid (cells + 4/8 neighbors)? State space (configs + moves)?
   Define how to generate a vertex's neighbors.

STEP 3 — PICK THE DFS VARIANT
   reachability / components       → flood DFS, restart per unvisited vertex
   directed cycle / topo order     → THREE-COLOR DFS (gray back edge / finish times)
   undirected cycle                → visited-neighbor-not-parent
   enumerate paths / generate all  → DFS + BACKTRACKING (choose / explore / undo)

STEP 4 — IMPLEMENT (recursive or iterative)
   Recursive for clarity; ITERATIVE (explicit stack) for deep/large graphs.
   Maintain visited (or colors); for backtracking, undo state on return and
   record COPIES of solutions.

STEP 5 — HANDLE EDGES & VERIFY
   Disconnected (restart), self-loops, single node, cycles, deep recursion.
   Confirm O(V+E) (O(R·C) on a grid); confirm gray/parent logic for cycles.
```

---

## 13. Practice Problems

### Easy
1. **Number of Islands.** *Why here:* the canonical flood-DFS component count. *Key insight:* each unvisited land cell starts an island; sink its connected region.
2. **Flood Fill.** *Why here:* simplest region DFS. *Key insight:* recolor the start cell's connected same-color region.
3. **Find if Path Exists in Graph.** *Why here:* basic reachability. *Key insight:* DFS from source; reached target ⇒ path exists.
4. **Maximum Depth of Binary Tree.** *Why here:* DFS = tree recursion (Topic 11). *Key insight:* `1 + max(depth(left), depth(right))`.

### Medium
5. **Course Schedule.** *Why here:* directed **cycle detection**. *Key insight:* feasible iff the prerequisite graph is acyclic — three-color DFS finds a back edge.
6. **Clone Graph.** *Why here:* DFS with memoization. *Key insight:* a vertex→clone map handles cycles and shared neighbors.
7. **Surrounded Regions / Pacific Atlantic Water Flow.** *Why here:* DFS from the **borders/oceans** inward. *Key insight:* mark cells reachable from the edge; the rest are captured / unreachable.
8. **All Paths From Source to Target.** *Why here:* DFS path enumeration on a DAG. *Key insight:* extend the path on the way down, backtrack, record copies at the target.
9. **Number of Provinces / Connected Components in an Undirected Graph.** *Why here:* component counting. *Key insight:* DFS from each unvisited vertex; count restarts (or union-find, 21).

### Hard
10. **Word Search / Word Search II.** *Why here:* grid **backtracking** (II adds a trie, Topic 14). *Key insight:* DFS from each cell choosing/un-choosing letters; prune with a trie of the word list.
11. **Critical Connections (Bridges) / Articulation Points.** *Why here:* DFS with **low-link** values (Tarjan, Topic 34). *Key insight:* an edge `u–v` is a bridge iff `low[v] > disc[u]` (no back edge bypasses it).
12. **Reconstruct Itinerary / Longest Increasing Path in a Matrix.** *Why here:* DFS + Hierholzer (Eulerian) or DFS + **memoization** on a DAG. *Key insight (matrix):* each cell's longest path is `1 + max` over larger neighbors, memoized → O(R·C).

**Difficulty progression:** Easy = flood-fill components and basic reachability/tree DFS → Medium = directed cycle detection, cloning with memoization, border-DFS, and path enumeration → Hard = grid backtracking with pruning, bridges/articulation via low-link, and DFS+memoization on DAGs.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- DFS = go **as deep as possible, then backtrack**, using a **stack/recursion** (LIFO).
- It powers **connectivity, cycle detection, topological sort, paths, and backtracking** — **not** shortest paths (that's BFS).
- **Directed cycle = back edge to a GRAY vertex** (three colors); **undirected cycle = visited neighbor ≠ parent**.
- **Topological order = reverse of finish times** (DAG, Topic 20).
- Watch Python's **recursion limit** on deep graphs → use **iterative** DFS.

### ⏳ 5-Minute Revision
- **Template (recursive):** mark visited, recurse on unvisited neighbors; **(iterative):** explicit stack, mark on **pop** with a skip-guard.
- **Timestamps:** `disc`/`fin`; intervals nest like parentheses (**parenthesis theorem**); reverse finish order = topo order.
- **Edge types (directed):** tree (→white), **back (→gray = cycle)**, forward/cross (→black). Undirected has only tree & back.
- **Costs:** O(V+E) list / O(V²) matrix / O(R·C) grid; space O(longest path) for recursion (skewed → O(V) → overflow).
- **Jobs:** components (flood + restart) · directed cycle (gray) · undirected cycle (non-parent) · topo sort (finish times) · SCC (Kosaraju/Tarjan, 34) · backtracking (26).
- **vs BFS:** depth vs breadth; **DFS ≠ shortest path**; DFS = O(height) space, BFS = O(width).
- **Traps:** visited-only directed cycle check; parent-edge in undirected; recursion depth; mark-on-push without dedup; storing live path in backtracking.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Components / islands / regions | **flood DFS**, restart per unvisited vertex. |
| Directed cycle / "can finish" | **three-color** DFS — back edge to **gray** = cycle. |
| Undirected cycle | visited neighbor **≠ parent** (or union-find). |
| Build / dependency order | **reverse finish times** (DAG → Topic 20). |
| All paths / path exists | DFS, extend & **backtrack**, record copies. |
| Generate all / N-queens / word search | **backtracking** (DFS, Topic 26). |
| Deep / large graph | **iterative** DFS or raise recursion limit. |
| Shortest path (unweighted) | **BFS** (18), not DFS. |
| Strongly connected components | **Kosaraju / Tarjan** (34). |
| Bridges / articulation points | DFS with **low-link** values (34). |

**Golden rules:**
1. DFS goes **deep then backtracks** (stack/recursion) — O(V+E).
2. It's for **connectivity, cycles, ordering, paths, backtracking** — **not** shortest paths.
3. **Directed cycle = back edge to a gray vertex; undirected = visited non-parent.**
4. **Topological order = reverse finish times** in a DAG.
5. Mind Python's **recursion depth** on deep graphs — go **iterative**; for shortest paths use **BFS**.

---

*End of Topic 19 — Depth-First Search. Type `CONTINUE` for Topic 20 — Topological Sort: ordering a DAG so every edge points forward, via Kahn's algorithm (BFS on in-degrees) and DFS finish times, with cycle detection and dependency-resolution applications.*
