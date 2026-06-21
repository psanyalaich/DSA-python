# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–21 | Graphs · BFS · DFS · Topological Sort · Union-Find | ✅ done |
| **22** | **Shortest Paths** | ✅ **this file** |
| 23 | Minimum Spanning Trees | ⬜ next (type `CONTINUE`) |
| 24–37 | … (Dynamic Programming → Mathematical Algorithms) | ⬜ |

---

# Topic 22 — Shortest Paths

> Find the **cheapest route** through a weighted graph. BFS already solves the unweighted case (Topic 18); once edges carry **weights**, you need a richer toolkit. Every algorithm here is built on one primitive — **relaxation** — and the real skill is **choosing the right one**: **Dijkstra** (non-negative weights, heap), **Bellman-Ford** (negative edges + negative-cycle detection), **Floyd-Warshall** (all pairs), with **BFS / 0-1 BFS / DAG relaxation** for special cases. This is GPS routing, network latency, cheapest flights, and currency arbitrage.

---

## 1. What Is It?

### Formal definition
The **shortest-path problem** asks for a path of **minimum total weight** between vertices in a weighted graph. Three common scopes:
- **Single-source:** shortest paths from one vertex to **all** others.
- **Single-pair:** shortest path between **two** specific vertices.
- **All-pairs:** shortest path between **every** pair of vertices.

"Weight" can mean distance, time, cost, latency — any additive edge cost.

### Intuition
It's **GPS for a network**: given roads (edges) with travel times (weights), find the fastest way from A to B. Unlike BFS — which counts edges — these algorithms **add up edge costs**, so a path with more hops can still be cheaper if its edges are light. The challenge is doing this efficiently and correctly, especially when some edges might be **negative**.

### Real-world analogy
- **GPS navigation** — fastest/shortest route over weighted roads.
- **Network routing** — lowest-latency path for packets (OSPF uses Dijkstra).
- **Flight booking** — cheapest fare, possibly with a stop limit.
- **Currency arbitrage** — a **negative cycle** in log-exchange-rates means risk-free profit (Bellman-Ford detects it).

### Why it exists
1. **Weighted graphs need cost-aware pathfinding** — BFS only handles equal-weight edges; real costs vary.
2. **Different constraints need different algorithms** — non-negative vs negative weights, single-source vs all-pairs, DAGs, stop limits — each has an optimal method.
3. **Negative-cycle detection matters** — some problems hinge on whether unbounded improvement is possible (arbitrage, infinite loops).
4. **It's everywhere** — routing, logistics, games (pathfinding), scheduling, and as a subroutine inside larger algorithms.

---

## 2. Core Theory

### 2.1 Relaxation — the one primitive behind everything
Maintain `dist[v]` = best-known cost to reach `v` (start at `dist[source] = 0`, all others `∞`). **Relaxing** an edge `u → v` of weight `w`:
```
if dist[u] + w < dist[v]:
    dist[v] = dist[u] + w        # found a cheaper way to v, via u
```
**Every** shortest-path algorithm is just **a strategy for ordering relaxations**. Dijkstra relaxes in increasing-distance order; Bellman-Ford relaxes everything repeatedly; Floyd-Warshall relaxes through intermediate vertices.

### 2.2 Optimal substructure
A shortest path has the property that **every prefix of it is itself a shortest path** (if a sub-route weren't optimal, you'd swap in a cheaper one and beat the whole path). This **optimal substructure** is what makes relaxation work and what connects shortest paths to dynamic programming (Topic 24).

### 2.3 The algorithm zoo (single-source unless noted)

| Algorithm | Weights | Time | Note |
|---|---|---|---|
| **BFS** (18) | unweighted / equal | O(V+E) | the baseline |
| **0-1 BFS** (deque, 09) | 0 or 1 | O(V+E) | deque: 0→front, 1→back |
| **Dijkstra** | **non-negative** | O((V+E) log V) | greedy + min-heap; the workhorse |
| **DAG relaxation** (20) | any | O(V+E) | relax in topological order |
| **Bellman-Ford** | **any** | O(V·E) | handles negatives; detects negative cycles |
| **Floyd-Warshall** | any (no neg cycle) | O(V³) | **all-pairs**, DP |
| **A*** | non-negative | varies | Dijkstra + heuristic (single-pair) |

### 2.4 Dijkstra (greedy, non-negative weights)
Repeatedly **extract the closest unfinalized vertex** (via a min-heap), **finalize** its distance, and **relax its edges**. The greedy step is valid **only if all weights are non-negative**: once you pull the minimum-distance vertex off the heap, no other path can be shorter, because every alternative route goes through a vertex that's already at least as far and adds non-negative weight. **Negative edges break this** (§2.6).

### 2.5 Bellman-Ford (handles negatives, detects negative cycles)
**Relax every edge `V−1` times.** After `k` passes, all shortest paths using **≤ k edges** are correct; since a shortest *simple* path has at most `V−1` edges, `V−1` passes suffice (§11.3). A **`V`-th pass that still relaxes something** proves a **negative cycle** is reachable (§11.4). O(V·E) — slower than Dijkstra, but it's the price for negatives.

### 2.6 Why Dijkstra fails on negative edges (and what a negative cycle means)
Dijkstra finalizes a vertex assuming no future edge can lower its distance. A **negative edge** can do exactly that — so a finalized vertex might later get a cheaper path, which Dijkstra never reconsiders. A **negative cycle** (a cycle with negative total weight) is worse: you can loop it forever, driving cost to `−∞`, so "shortest path" becomes **undefined**. Only **Bellman-Ford** (single-source) and **Floyd-Warshall** (all-pairs) detect this.

---

## 3. Visual Understanding

### 3.1 Relaxation
```
edge u → v, weight w:
  dist[u] = 5 , w = 3 , dist[v] = 10
  5 + 3 = 8 < 10  →  dist[v] = 8     ("a cheaper way to v, through u")
```

### 3.2 Dijkstra = weighted BFS (expand the closest first)
```
        A(0)
      2/    \5
    B(2)    C(?)
    1|       
    D(3)     C reached via A→C = 5, but also via B→D→...
finalize order by distance (min-heap): A(0) → B(2) → D(3) → C(min so far) ...
KEY: a vertex's distance is FINAL the moment it's popped (needs non-negative weights)
```

### 3.3 A negative edge breaks Dijkstra
```
A →(1)→ B →(−5)→ C        and        A →(2)→ C
Dijkstra pops C at dist 2 (A→C) and FINALIZES it,
BEFORE discovering A→B→C = 1 + (−5) = −4  ← the real shortest, but missed!
⇒ negative edges require Bellman-Ford (or Floyd-Warshall for all-pairs).
```

### 3.4 Bellman-Ford = repeated full relaxation
```
relax ALL edges, V−1 times:
  pass 1: distances correct for paths of ≤ 1 edge
  pass 2: ≤ 2 edges
  ...
  pass V−1: ≤ V−1 edges (max length of a shortest simple path) → DONE
  pass V still improves something? → NEGATIVE CYCLE reachable
```

### 3.5 Floyd-Warshall = DP over intermediate vertices
```
dist[i][j] = min( dist[i][j] , dist[i][k] + dist[k][j] )
"is routing i→j THROUGH waypoint k cheaper than the current best?"
try every k as a possible intermediate → all-pairs distances in O(V³)
```

---

## 4. Python Implementation

### 4.1 Dijkstra — heap-based, with lazy deletion (the workhorse)

```python
import heapq

def dijkstra(graph, start, n):
    """graph[u] = list of (v, weight); non-negative weights. O((V+E) log V)."""
    dist = [float('inf')] * n
    dist[start] = 0
    heap = [(0, start)]                       # (distance, vertex)
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:                       # LAZY DELETION: stale entry → skip
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:                  # relax
                dist[v] = nd
                heapq.heappush(heap, (nd, v)) # "decrease-key" by pushing a fresh entry
    return dist

# Dijkstra with PATH reconstruction
def dijkstra_path(graph, start, target, n):
    dist = [float('inf')] * n; dist[start] = 0
    parent = [-1] * n
    heap = [(0, start)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        if u == target:
            break
        for v, w in graph[u]:
            if d + w < dist[v]:
                dist[v] = d + w
                parent[v] = u
                heapq.heappush(heap, (dist[v], v))
    if dist[target] == float('inf'):
        return []
    path, cur = [], target                    # backtrack parents
    while cur != -1:
        path.append(cur); cur = parent[cur]
    return path[::-1]
```
**Why lazy deletion:** Python's `heapq` has no `decrease-key`, so instead of updating an entry we **push a new (smaller) one** and **ignore stale pops** (`d > dist[u]`). Simple and efficient enough — the heap may hold up to O(E) entries.

### 4.2 Bellman-Ford — negatives + negative-cycle detection

```python
def bellman_ford(edges, start, n):
    """edges = list of (u, v, weight); any weights. O(V·E). Returns None on a neg cycle."""
    dist = [float('inf')] * n
    dist[start] = 0
    for _ in range(n - 1):                    # V−1 passes
        changed = False
        for u, v, w in edges:
            if dist[u] != float('inf') and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True
        if not changed:                       # early exit: already converged
            break
    for u, v, w in edges:                      # one more pass → still relaxing?
        if dist[u] != float('inf') and dist[u] + w < dist[v]:
            return None                        # NEGATIVE CYCLE reachable from start
    return dist
```

### 4.3 Floyd-Warshall — all-pairs DP

```python
def floyd_warshall(n, edges):
    """All-pairs shortest paths; any weights (no negative cycle). O(V³), O(V²) space."""
    INF = float('inf')
    dist = [[INF] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
    for u, v, w in edges:
        dist[u][v] = min(dist[u][v], w)        # (use min for parallel edges)
    for k in range(n):                         # k = intermediate vertex (OUTERMOST loop!)
        for i in range(n):
            if dist[i][k] == INF:              # micro-optimization: skip dead rows
                continue
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    # negative cycle iff any dist[i][i] < 0
    return dist
```
**⚠️ Loop order matters:** `k` (the intermediate vertex) must be the **outermost** loop — it represents "shortest paths allowed to use vertices `0..k` as intermediates," and the DP relies on processing `k` fully before moving on.

### 4.4 Special-case relatives (cross-references)

```python
from collections import deque

# 0-1 BFS (weights 0/1) — Topic 09: a heap-free O(V+E) "Dijkstra"
def zero_one_bfs(graph, start, n):
    dist = [float('inf')] * n; dist[start] = 0
    dq = deque([start])
    while dq:
        u = dq.popleft()
        for v, w in graph[u]:                 # w ∈ {0, 1}
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                dq.appendleft(v) if w == 0 else dq.append(v)   # 0→front, 1→back
    return dist

# Cheapest Flights Within K Stops — Bellman-Ford limited to k+1 edges
def cheapest_k_stops(n, flights, src, dst, k):
    INF = float('inf')
    dist = [INF] * n; dist[src] = 0
    for _ in range(k + 1):                     # at most k+1 edges (k stops)
        snapshot = dist[:]                     # relax from the PREVIOUS round only
        for u, v, w in flights:
            if snapshot[u] + w < dist[v]:
                dist[v] = snapshot[u] + w
    return dist[dst] if dist[dst] < INF else -1

# DAG shortest path — Topic 20: relax in topological order, O(V+E) (handles negatives)
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `heapq` with `(dist, node)` tuples | min-heap orders by distance automatically |
| **lazy deletion** (`if d > dist[u]: continue`) | the standard `decrease-key` workaround in Python |
| `float('inf')` for unreached | guard `dist[u] != inf` before relaxing (Bellman-Ford) |
| **Dijkstra ⇏ negative weights** ⚠️ | use **Bellman-Ford**; negatives break the greedy invariant |
| Floyd-Warshall: **`k` outermost** ⚠️ | wrong loop order gives wrong answers |
| k-stops: **snapshot distances per round** ⚠️ | otherwise one round can use >1 new edge |
| skip stale heap pops | the heap can hold O(E) entries; ignore outdated ones |
| negative cycle = unbounded | "shortest path" is undefined; detect, don't compute |
| reconstruct path with `parent[]` | backtrack from target; check reachability first |

---

## 5. Complexity Analysis

| Algorithm | Scope | Weights | Time | Space | Use when |
|---|---|---|---|---|---|
| **BFS** (18) | single-source | unweighted | **O(V+E)** | O(V) | no weights / equal weights |
| **0-1 BFS** (09) | single-source | 0/1 | **O(V+E)** | O(V) | weights are 0 or 1 |
| **Dijkstra** | single-source | **non-negative** | **O((V+E) log V)** | O(V) | the default for weighted graphs |
| **DAG relaxation** (20) | single-source | any | **O(V+E)** | O(V) | the graph is a DAG |
| **Bellman-Ford** | single-source | **any** | **O(V·E)** | O(V) | negative edges / neg-cycle detection |
| **Floyd-Warshall** | **all-pairs** | any (no neg cycle) | **O(V³)** | O(V²) | all pairs, small/dense V |
| **Johnson's** | all-pairs | any (no neg cycle) | **O(V·E log V)** | O(V²) | all pairs, **sparse** graphs |

**Why these bounds:**
- **Dijkstra** pops each vertex once (O(V log V)) and pushes on each successful relaxation (up to O(E log V)) → **O((V+E) log V)** with a binary heap. (A Fibonacci heap gives O(E + V log V), but it's rarely worth the constants.)
- **Bellman-Ford** does `V−1` passes over all `E` edges → **O(V·E)**.
- **Floyd-Warshall** is three nested loops over `V` → **O(V³)**, with an O(V²) matrix.

**The decision rule (most important takeaway):** *unweighted → BFS; 0/1 → 0-1 BFS; DAG → topo relaxation; non-negative single-source → **Dijkstra**; negative edges or need negative-cycle detection → **Bellman-Ford**; all pairs → **Floyd-Warshall** (dense) or Johnson's (sparse).*

---

## 6. Dry Runs

### 6.1 Dijkstra (graph: A→B 4, A→C 1, C→B 2, B→D 1, C→D 5)

```
dist: A0 B∞ C∞ D∞ ; heap [(0,A)]
pop (0,A): relax A→B(4)→B=4, A→C(1)→C=1 ; heap [(1,C),(4,B)]
pop (1,C): relax C→B 1+2=3 < 4 → B=3 ; C→D 1+5=6 → D=6 ; heap [(3,B),(4,B stale),(6,D)]
pop (3,B): relax B→D 3+1=4 < 6 → D=4 ; heap [(4,B stale),(4,D),(6,D stale)]
pop (4,B): 4 > dist[B]=3 → STALE, skip
pop (4,D): relax (none cheaper)
final: A0 B3 C1 D4   (A→C→B→D = 1+2+1 = 4 ✓, beats A→B→D = 5)
```

### 6.2 Bellman-Ford with a negative edge (A→B 1, B→C −5, A→C 2)

```
dist: A0 B∞ C∞
pass 1: A→B → B=1 ; B→C → 1+(−5)=−4 → C=−4 ; A→C → 2 (no, −4 is smaller)
pass 2: no further improvement
(V−1 = 2 passes done)
verify pass: nothing relaxes → no negative cycle
final: A0 B1 C−4   (Dijkstra would have wrongly returned C=2)
```

### 6.3 Floyd-Warshall update (3 vertices)

```
init dist (∞ off-diagonal except given edges):
      0   1   2
  0 [ 0   3   ∞ ]
  1 [ ∞   0   1 ]
  2 [ ∞   ∞   0 ]
k=1: dist[0][2] = min(∞, dist[0][1]+dist[1][2]) = min(∞, 3+1) = 4
result row 0: [0, 3, 4]   (0→2 found via intermediate 1)
```

---

## 7. Patterns Recognition

### 7.1 The shortest-path signals

| Pattern | Trigger / clue | Algorithm |
|---|---|---|
| **Cheapest/fastest/shortest weighted path** | "minimum cost/time/distance", "shortest path" with weights | **Dijkstra** (non-negative) |
| **Negative edges / detect arbitrage** | negative weights, "is there a negative cycle", "arbitrage" | **Bellman-Ford** |
| **All pairs / distance between every pair** | "shortest path between all pairs", "transitive closure" | **Floyd-Warshall** (dense) / Johnson's |
| **Unweighted shortest** | "minimum steps/edges", no weights | **BFS** (18) |
| **0/1 weights** | edges cost 0 or 1 (flip/no-flip, free/paid) | **0-1 BFS** (deque, 09) |
| **DAG** | directed acyclic + weighted | **topological-order relaxation** (20) |
| **Stop/hop limit** | "within k stops", "at most k edges" | **Bellman-Ford** variant (k+1 rounds) |
| **Single pair + good heuristic** | grid/geometry pathfinding to one target | **A*** (informed Dijkstra) |

### 7.2 Keywords & hidden clues
- "**shortest / cheapest / fastest / minimum cost** path" with **weights** → **Dijkstra** (if weights ≥ 0).
- "**negative** weight / **negative cycle** / **arbitrage** / can cost go to −∞?" → **Bellman-Ford**.
- "**all pairs / every pair / distance matrix / transitive closure**" → **Floyd-Warshall**.
- "**minimum number of steps/moves**" (no weights) → **BFS** (not Dijkstra).
- "**within K stops / at most k edges / k flights**" → **Bellman-Ford with k+1 rounds**.
- "**path with minimum maximum** edge (minimize the largest weight)" → **modified Dijkstra** (track the path's max, not sum) — a.k.a. minimax path.
- "**swim in rising water / minimum effort path**" → Dijkstra-like with a custom "cost" (max along the path).
- *Critical anti-signals:* negative edges → **not Dijkstra**; weighted → **not plain BFS**.

### 7.3 The golden shortest-path rules
> **Pick by the constraints:** unweighted → BFS; non-negative weights → **Dijkstra** (heap + lazy deletion); negative weights or negative-cycle detection → **Bellman-Ford** (V−1 passes); all pairs → **Floyd-Warshall** (k outermost). Everything is **relaxation** under the hood. And remember the two fatal mismatches: **Dijkstra never on negative edges**, **plain BFS never on weighted graphs**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Network Delay Time** — single-source **Dijkstra** (max of all distances).
- **Cheapest Flights Within K Stops** — **Bellman-Ford** limited to `k+1` edges (snapshot per round).
- **Path with Minimum Effort / Swim in Rising Water** — Dijkstra-like with a **max-along-path** cost.
- **Path with Maximum Probability** — Dijkstra on `−log(prob)` (or a max-heap on products).
- **Find the City With the Smallest Number of Neighbors at a Threshold Distance** — **Floyd-Warshall** (all-pairs).

### 8.2 Follow-up questions to anticipate
- "What if edges are **negative**?" → switch from Dijkstra to **Bellman-Ford**.
- "What about a **k-stop** limit?" → Bellman-Ford with `k+1` rounds and **distance snapshots**.
- "Need **all pairs**?" → **Floyd-Warshall** (O(V³)) or Johnson's for sparse graphs.
- "Why does Dijkstra need **non-negative** weights?" → the greedy finalize-the-minimum invariant fails with negatives.
- "How do you detect a **negative cycle**?" → a `V`-th Bellman-Ford pass still relaxes / a negative diagonal in Floyd-Warshall.
- "Python has no **decrease-key** — how do you run Dijkstra?" → **lazy deletion** (push duplicates, skip stale pops).
- "Make it faster for **single-pair** on a grid?" → **A*** with an admissible heuristic.

### 8.3 Edge cases to handle proactively
- **Unreachable** target (`dist == inf`) → return -1/None appropriately.
- **Single vertex / source == target** (distance 0).
- **Negative cycle** → shortest path undefined; report it (Bellman-Ford/Floyd-Warshall).
- **Self-loops** and **parallel edges** (take the min weight).
- **Disconnected** graph (some distances stay `inf`).
- **k-stops off-by-one** (k stops = k+1 edges).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Dijkstra on a graph with **negative edges** | use **Bellman-Ford** (or Floyd-Warshall for all-pairs) |
| Plain **BFS** on a **weighted** graph | use Dijkstra (or 0-1 BFS for 0/1 weights) |
| No heap in Dijkstra (linear-scan min) | use `heapq` → O((V+E) log V), not O(V²) |
| Re-processing finalized (stale) heap entries | **lazy deletion**: skip when `d > dist[u]` |
| Floyd-Warshall with `k` not outermost | put the **intermediate `k` loop outermost** |
| k-stops relaxing from the **current** round | snapshot last round's distances each pass |
| Ignoring `inf` in Bellman-Ford relaxation | guard `dist[u] != inf` before using it |
| Treating a negative cycle as solvable | it's undefined; **detect** instead of compute |

### 8.5 Phrases that score points
- "Weights are non-negative, so **Dijkstra** with a min-heap — **O((V+E) log V)**, using **lazy deletion** since Python lacks decrease-key."
- "There are **negative** edges, so I switch to **Bellman-Ford** and check for a **negative cycle** on a `V`-th pass."
- "It's a **k-stop** limit, so Bellman-Ford with `k+1` rounds and a **distance snapshot** per round."
- "I need **all-pairs** distances, so **Floyd-Warshall**, O(V³), with the **intermediate vertex loop outermost**."

---

## 9. Variations

### 9.1 Dijkstra variants
- **Lazy deletion** (push duplicates, skip stale pops) — the standard Python form.
- **Indexed / decrease-key** heap — keeps one entry per vertex (less memory, more code).
- **A\*** — Dijkstra biased by an **admissible heuristic** `h(v)` (estimate to the goal); prioritize `dist + h`. Much faster for single-pair pathfinding (grids, maps).
- **Bidirectional Dijkstra** — search from both ends, meet in the middle.
- **Minimax / "minimum maximum edge"** — track the **max** edge along the path instead of the sum (Path with Minimum Effort).

### 9.2 Bellman-Ford variants
- **SPFA** (Shortest Path Faster Algorithm) — a queue-based Bellman-Ford that only re-relaxes vertices whose distance changed; often much faster in practice (still O(V·E) worst case).
- **k-edge-limited** — exactly `k+1` rounds with snapshots (Cheapest Flights Within K Stops).
- **Negative-cycle recovery** — mark all vertices reachable from a relaxing edge on the `V`-th pass as `−∞`.

### 9.3 Floyd-Warshall & all-pairs
- **Transitive closure** (Warshall's algorithm) — reachability with boolean OR instead of min-plus.
- **Johnson's algorithm** — all-pairs for **sparse** graphs: reweight with Bellman-Ford to remove negatives, then run Dijkstra from each vertex → O(V·E log V), beating O(V³) when `E ≪ V²`.

### 9.4 DAG & special structures
- **DAG relaxation** (topological order, Topic 20) — O(V+E), handles negatives, and gives **longest paths** too.
- **0-1 BFS / Dial's algorithm** — small-integer weights via a deque / bucket array, O(V+E) or O(V+E+maxW).

### 9.5 Trade-offs at a glance

| Want | Choose |
|---|---|
| Unweighted shortest path | BFS (18) |
| 0/1 weights | 0-1 BFS (deque, 09) |
| Non-negative single-source | **Dijkstra** |
| Negative edges / neg-cycle detection | **Bellman-Ford** |
| DAG (any weights, also longest path) | topological-order relaxation (20) |
| All pairs, dense / small V | **Floyd-Warshall** |
| All pairs, sparse | Johnson's |
| Single pair with a heuristic | A* |

---

## 10. Connections

```
SHORTEST PATHS (Topic 22)  ── minimum-weight routes; built on RELAXATION ──┐
   │                                                                        │
   ├── run on weighted Graphs (17); RELAXATION = DP optimal substructure (24)
   │                                                                        │
   ├── unweighted special case → BFS (18) ; 0/1 weights → 0-1 BFS (Deque 09)│
   ├── DAG → topological-order relaxation (20)                              │
   │                                                                        │
   ├── DIJKSTRA uses a min-Heap (10) + lazy deletion                        │
   │       (structurally a cousin of Prim's MST, Topic 23)                  │
   │                                                                        │
   ├── BELLMAN-FORD: negatives + negative-cycle detection → arbitrage       │
   │                                                                        │
   └── FLOYD-WARSHALL: all-pairs DP (Dynamic Programming, 24)               │
```

**Mantra:** *Everything is relaxation. Unweighted → BFS; non-negative → Dijkstra; negative → Bellman-Ford; all pairs → Floyd-Warshall; DAG → topo relaxation. Never Dijkstra on negatives, never plain BFS on weights.*

---

## 11. Mathematical Foundation

### 11.1 Relaxation correctness & optimal substructure
At all times `dist[v]` is the length of **some** path to `v` (or `∞`), so `dist[v] ≥ δ(v)` (the true shortest distance). Relaxing never makes `dist` invalid (it only replaces a path with a shorter discovered one). **Optimal substructure:** if `p = s ⇝ u → v` is a shortest path to `v`, then `s ⇝ u` is a shortest path to `u` (else substituting a shorter prefix beats `p`). Therefore, once `dist[u] = δ(u)`, relaxing `u → v` correctly sets `dist[v] = δ(v)` if this edge lies on a shortest path. Every algorithm just guarantees that each edge on some shortest path is relaxed **after** its predecessor is finalized.

### 11.2 Dijkstra's greedy correctness (non-negative weights)
**Claim:** when Dijkstra extracts vertex `u` (the closest unfinalized one), `dist[u] = δ(u)`. **Proof:** suppose not, so a shorter path `P` to `u` exists. `P` starts in the finalized set and leaves it at some edge `x → y` (where `y` is unfinalized). Then `δ(u) = len(P) ≥ dist[y]` because the prefix to `y` is already relaxed and edge weights are **non-negative** (the rest of `P` from `y` to `u` adds ≥ 0). But Dijkstra picked `u` as the minimum, so `dist[u] ≤ dist[y] ≤ δ(u) ≤ dist[u]` — equality, contradiction. ∎ The argument **collapses if weights can be negative**, because the tail `y ⇝ u` could subtract, making `δ(u) < dist[y]`.

### 11.3 Why Bellman-Ford needs V−1 passes
A **shortest simple path** visits each vertex at most once, so it has **at most `V−1` edges**. Inductively, after pass `k` every shortest path using **≤ k edges** has its distance correct: relaxing all edges in pass `k+1` extends any such path by one more edge. After `V−1` passes, all shortest simple paths (≤ `V−1` edges) are correct. Hence `V−1` passes suffice (no negative cycle).

### 11.4 Negative-cycle detection
If, after `V−1` passes, a `V`-th pass can **still relax some edge**, then there's a shortest "path" using `> V−1` edges — impossible for a *simple* path, so it must repeat a vertex, i.e., go around a cycle that **lowers** the total weight: a **negative cycle** reachable from the source. (Floyd-Warshall's analogue: a negative cycle exists iff some `dist[i][i] < 0` after the algorithm.) With such a cycle, shortest distances are `−∞` and undefined.

### 11.5 Floyd-Warshall DP recurrence
Let `d_k(i, j)` be the shortest `i ⇝ j` distance using only vertices `{1, …, k}` as intermediates. Then:
```
d_k(i, j) = min( d_{k−1}(i, j),  d_{k−1}(i, k) + d_{k−1}(k, j) )
```
— either don't use `k`, or route through it (split at `k`). Iterating `k` from `1` to `V` (the **outermost** loop) and updating in place computes `d_V(i, j) = δ(i, j)` for all pairs in **O(V³)**. This is a textbook dynamic program (Topic 24) over the "set of allowed intermediates."

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A SHORTEST/CHEAPEST PATH PROBLEM?
   "Minimum cost/time/distance" path? Single-source, single-pair, or ALL pairs?
   (If "minimum steps" with NO weights → BFS, Topic 18.)

STEP 2 — INSPECT THE WEIGHTS & GRAPH
   unweighted / equal      → BFS
   0 or 1                  → 0-1 BFS (deque, 09)
   non-negative            → DIJKSTRA
   negative edges present  → BELLMAN-FORD (and check for a negative cycle)
   DAG                     → topological-order relaxation (20)
   all pairs               → FLOYD-WARSHALL (dense) / Johnson's (sparse)
   special cost (max edge, probability, k-stops) → MODIFIED Dijkstra / Bellman-Ford

STEP 3 — SET UP RELAXATION
   dist[] = inf, dist[source] = 0. Build the weighted adjacency list (Dijkstra/0-1 BFS)
   or an edge list (Bellman-Ford) or a matrix (Floyd-Warshall).

STEP 4 — RUN THE CHOSEN ALGORITHM
   Dijkstra: heap of (dist, node) + LAZY DELETION. Bellman-Ford: V−1 passes + a
   verify pass. Floyd-Warshall: k OUTERMOST. Track parent[] if a path is needed.

STEP 5 — ANSWER & VERIFY
   Distance? path? all-pairs query? negative cycle? Edges: unreachable (inf),
   source==target, self-loops/parallel edges, k-stops off-by-one. Confirm the
   complexity and that weights match the algorithm's assumptions.
```

---

## 13. Practice Problems

### Easy
1. **Network Delay Time.** *Why here:* textbook single-source **Dijkstra**. *Key insight:* answer = max finalized distance (∞ ⇒ unreachable ⇒ −1).
2. **Find the Town Judge / simple reachability (weighted).** *Why here:* basic graph + distance reasoning. *Key insight:* model and run a single-source pass.
3. **Path With Minimum Effort.** *Why here:* Dijkstra with a **max-along-path** cost. *Key insight:* the "distance" is the largest edge on the path, not the sum.
4. **Shortest Path in Binary Matrix.** *Why here:* unweighted → **BFS** (contrast). *Key insight:* equal weights ⇒ BFS, not Dijkstra.

### Medium
5. **Cheapest Flights Within K Stops.** *Why here:* **Bellman-Ford** with an edge limit. *Key insight:* `k+1` rounds, relaxing from a **snapshot** of the previous round.
6. **Path with Maximum Probability.** *Why here:* Dijkstra on a multiplicative metric. *Key insight:* maximize product (max-heap), or run Dijkstra on `−log(prob)`.
7. **Swim in Rising Water.** *Why here:* Dijkstra/min-heap with a max-elevation cost. *Key insight:* minimize the maximum cell value along the path.
8. **Network / Minimum Cost to Reach Destination in Time.** *Why here:* shortest path with a secondary constraint. *Key insight:* state = (node, time/cost budget); relax within the constraint.
9. **Find the City With the Smallest Number of Neighbors at a Threshold Distance.** *Why here:* **Floyd-Warshall** all-pairs. *Key insight:* compute all-pairs distances, then count reachable-within-threshold per city.

### Hard
10. **Bellman-Ford Negative Cycle / Currency Arbitrage.** *Why here:* negative-cycle detection. *Key insight:* edges = `−log(rate)`; a negative cycle ⇒ arbitrage exists.
11. **Number of Ways to Arrive at Destination.** *Why here:* Dijkstra **+ counting**. *Key insight:* run Dijkstra while accumulating path counts when a shortest distance is matched/improved.
12. **Minimum Cost to Make at Least One Valid Path / Shortest Path with Alternating/Modified edges.** *Why here:* **0-1 BFS** or layered/state-augmented Dijkstra. *Key insight:* free (0) vs paid (1) edges → deque BFS; extra dimensions → augment the state.

**Difficulty progression:** Easy = vanilla single-source Dijkstra and recognizing BFS vs Dijkstra → Medium = k-stop Bellman-Ford, custom cost metrics (max-edge, probability), and all-pairs Floyd-Warshall → Hard = negative-cycle/arbitrage detection, shortest-path **counting**, and state-augmented / 0-1 BFS variants.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- All shortest-path algorithms = **repeated relaxation** (`dist[u] + w < dist[v]`).
- **Dijkstra** (non-negative, heap, O((V+E) log V)) is the default; **never on negative edges**.
- **Bellman-Ford** (any weights, O(V·E)) handles negatives and **detects negative cycles** (V-th pass).
- **Floyd-Warshall** (all-pairs, O(V³)) — DP with the **intermediate `k` loop outermost**.
- **Unweighted → BFS; 0/1 → 0-1 BFS; DAG → topo relaxation.** Python Dijkstra uses **lazy deletion**.

### ⏳ 5-Minute Revision
- **Relaxation + optimal substructure:** shortest-path prefixes are shortest paths.
- **Dijkstra:** min-heap of (dist, node), finalize the closest, relax its edges; lazy deletion replaces decrease-key. Greedy correctness needs **non-negative** weights.
- **Bellman-Ford:** relax all edges **V−1** times (a shortest simple path has ≤ V−1 edges); a relaxing **V-th pass ⇒ negative cycle**. k-stops = `k+1` rounds with **snapshots**.
- **Floyd-Warshall:** `d_k(i,j) = min(d_{k−1}(i,j), d_{k−1}(i,k)+d_{k−1}(k,j))`; **k outermost**; neg cycle iff `dist[i][i] < 0`.
- **Decision table:** unweighted→BFS · 0/1→0-1 BFS · non-neg→Dijkstra · negative→Bellman-Ford · DAG→topo · all-pairs→Floyd-Warshall (dense) / Johnson's (sparse) · single-pair+heuristic→A*.
- **Variants:** A* (heuristic), SPFA, minimax/max-edge cost, probability (−log), bidirectional.
- **Traps:** Dijkstra on negatives; BFS on weights; no heap; stale heap entries; Floyd `k` not outermost; k-stops snapshot; ignoring `inf`.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Weighted, non-negative, single-source | **Dijkstra** (heap + lazy deletion). |
| Negative edges / detect arbitrage | **Bellman-Ford** (V−1 passes + verify pass). |
| All pairs | **Floyd-Warshall** (k outermost) / Johnson's (sparse). |
| Unweighted shortest | **BFS** (18). |
| 0/1 weights | **0-1 BFS** (deque, 09). |
| DAG (incl. longest path) | **topological-order relaxation** (20). |
| "Within k stops" | Bellman-Ford, **k+1 rounds + snapshot**. |
| Minimize the **max edge** | Dijkstra tracking path-max (minimax). |
| Maximize **probability** | Dijkstra on −log (or max-heap on products). |
| Python decrease-key | **lazy deletion** (skip stale pops). |

**Golden rules:**
1. Every algorithm is **relaxation** — the question is the **order**.
2. **Non-negative → Dijkstra** (heap, lazy deletion); **never Dijkstra on negative edges**.
3. **Negative edges / negative-cycle detection → Bellman-Ford** (V−1 passes; V-th relax ⇒ neg cycle).
4. **All pairs → Floyd-Warshall** (k outermost); sparse all-pairs → Johnson's.
5. **Unweighted → BFS, 0/1 → 0-1 BFS, DAG → topo relaxation** — match the algorithm to the weights.

---

*End of Topic 22 — Shortest Paths. Type `CONTINUE` for Topic 23 — Minimum Spanning Trees: Kruskal's (sort edges + union-find) and Prim's (grow a tree with a heap), the cut property that proves them correct, and where each wins.*
