# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–23 | Graphs · BFS · DFS · Topo · Union-Find · Shortest Paths · MST | ✅ done |
| 24 | Dynamic Programming | ✅ done |
| **25** | **Greedy Algorithms** | ✅ **this file** |
| 26 | Backtracking | ⬜ next (type `CONTINUE`) |
| 27–37 | … (Divide & Conquer → Mathematical Algorithms) | ⬜ |

---

# Topic 25 — Greedy Algorithms

> **Take the best option now and never look back.** A greedy algorithm builds a solution by making the **locally optimal choice** at each step. When it works, it's beautifully simple and fast — usually `O(n log n)`. But the catch is real: a locally optimal choice doesn't always lead to a global optimum, so greedy is correct **only** when you can *prove* the **greedy-choice property** (typically via an **exchange argument**). This topic is the proof discipline plus the classics — interval scheduling, fractional knapsack, Huffman coding — and the crucial counterexamples where greedy **fails** and you must fall back to DP.

---

## 1. What Is It?

### Formal definition
A **greedy algorithm** constructs a solution incrementally, at each step making the choice that is **locally optimal** (looks best at this moment) and **never reconsidering** it. It produces a globally optimal solution **only** when the problem has the **greedy-choice property** (a global optimum is reachable through locally optimal choices) and **optimal substructure** (an optimal solution contains optimal solutions to its subproblems).

### Intuition
**Grab the best available now and commit.** Making change with the fewest coins, you instinctively take the largest coin that fits, then repeat. Greedy formalizes that instinct: sort or prioritize by some criterion, then sweep through making each step's best choice. The danger is tunnel vision — the choice that's best *right now* can paint you into a corner later — which is why a greedy algorithm is only trustworthy with a **correctness proof**.

### Real-world analogy
- **Cashier making change** — repeatedly hand over the largest denomination that fits (works for standard currency).
- **Packing the most valuable items first** when you can take fractions (fractional knapsack).
- **A hiker always stepping toward the steepest descent** — locally optimal, but can get stuck in a local valley (the failure mode).
- **Scheduling meetings** to fit the most into a room — always pick the one that frees the room earliest.

### Why it exists
1. **When valid, it's simpler and faster than DP** — no table of subproblems, no overlap to track; often just a sort plus a linear sweep (`O(n log n)`).
2. **Many fundamental algorithms are greedy** — Kruskal's & Prim's MST (Topic 23), Dijkstra (Topic 22), Huffman coding — recognizing the paradigm unifies them.
3. **It teaches proof discipline** — the exchange argument and matroid theory are core algorithmic reasoning tools.
4. **It's a first thing to try** — if you can prove the greedy-choice property, you get an elegant solution; if you can't, that *itself* signals DP/backtracking.

---

## 2. Core Theory

### 2.1 The greedy strategy and its risk
At each step a greedy algorithm makes an **irrevocable** locally optimal choice. The whole question is whether those local choices **compose** into a global optimum. Sometimes yes (interval scheduling, MST); sometimes catastrophically no (0/1 knapsack, general coin change). **Greedy without a proof is a guess.**

### 2.2 The two ingredients for correctness
- **Greedy-choice property** — there exists a globally optimal solution that **makes the greedy first choice**. This is what makes committing to the greedy choice **safe**: you're not foreclosing the optimum, because *some* optimum agrees with you. (This is the part you must prove — usually by exchange.)
- **Optimal substructure** — after the greedy choice, the **remaining subproblem's optimal solution combines with the choice** to yield the overall optimum. (Shared with DP, Topic 24.)

Both must hold. Optimal substructure alone gives you DP; the **greedy-choice property** is the extra ingredient that lets you commit to one choice instead of exploring all of them.

### 2.3 The exchange argument (the proof template)
The canonical way to prove a greedy algorithm correct:
```
1. Let G be the greedy solution and O an arbitrary optimal solution.
2. Find the first place they differ.
3. Show you can EXCHANGE O's choice there for G's choice, producing O'
   that is still valid and NO WORSE than O (≥ as good).
4. Repeating the exchange transforms O into G without ever losing value.
   ⇒ G is also optimal.  ∎
```
If you can carry out this swap-without-loss, greedy is proven; if you *can't*, that's strong evidence greedy is wrong (and you should look at DP).

### 2.4 Greedy vs DP (the central contrast)
| | **Greedy** | **DP (Topic 24)** |
|---|---|---|
| Choices considered | **one** (locally optimal), committed | **all** (via the recurrence) |
| Needs | greedy-choice property **+** optimal substructure | optimal substructure |
| Correctness proof | **exchange argument (required)** | recurrence correctness |
| Speed | usually `O(n log n)` | usually `states × transition` (more) |
| Applicability | **fewer** problems | **more** problems |
| If unproven | **may be wrong** | always correct given substructure |

DP is the safe, general hammer; greedy is the fast, sharp tool that only fits certain problems. **When in doubt, greedy needs a proof — or use DP.**

### 2.5 Common greedy strategies
- **Sort, then sweep** — order by a cleverly chosen key (end time, ratio, deadline), then make each step's local choice. *The choice of sort key is usually the whole problem.*
- **Heap-based** — keep a priority queue and always extract the current best (Huffman, scheduling with a min-heap).
- **Greedy + binary search** — greedily test feasibility while binary-searching the answer (e.g., "minimum capacity to ship in D days").

### 2.6 When greedy fails (and you need DP)
- **0/1 knapsack** — greedily taking the highest value/weight ratio can **waste capacity** because items are indivisible (§11.4). *Fractional* knapsack is fine; **0/1 needs DP**.
- **General coin change** — coins `{1, 3, 4}`, amount 6: greedy gives `4 + 1 + 1` = 3 coins; optimal is `3 + 3` = 2. Greedy works only for **canonical** coin systems → general case needs DP.
- **Longest path, many scheduling variants** — no greedy-choice property → DP or search.

---

## 3. Visual Understanding

### 3.1 The greedy choice — commit to the local best
```
at each step: pick the LOCALLY best option, COMMIT, never reconsider
   options: A(5)  B(8)  C(3)   →  greedily take B(8)
   from the rest: D(2)  E(6)   →  take E(6)  →  ...
⚠ RISK: a locally best choice can block a better global solution
   ⇒ valid only if the greedy-choice property holds (must be PROVEN)
```

### 3.2 Interval scheduling — sort by EARLIEST END
```
intervals sorted by end time:
   [1,3]   [2,5]   [4,7]   [6,8]   [8,9]
pick [1,3] (end 3) → skip [2,5] (start 2 < 3) → pick [4,7] (4 ≥ 3)
   → skip [6,8] (6 < 7) → pick [8,9] (8 ≥ 7)
selected: [1,3], [4,7], [8,9]  = 3  (the maximum)
KEY: earliest end leaves the MOST room for future intervals
```

### 3.3 Huffman coding — merge the two least frequent
```
frequencies: A:5  B:2  C:1  D:1
merge smallest two repeatedly:
   C(1)+D(1) → (2)
   B(2)+(2)  → (4)
   A(5)+(4)  → root(9)
codes: A=0 (frequent → short),  B=10,  C=110,  D=111 (rare → long)
minimizes Σ frequency × code_length  (optimal prefix-free code)
```

### 3.4 Greedy FAILS — 0/1 knapsack (capacity 50)
```
items (value, weight, ratio):
   A: (60, 10, 6.0)    B: (100, 20, 5.0)    C: (120, 30, 4.0)
greedy by ratio: A(10) + B(20) = 160 ; remaining 20 < 30 → can't take C → 160
OPTIMAL:         B(20) + C(30) = 220  ✅
⇒ greedy FAILS for 0/1 knapsack (indivisible items) → use DP (Topic 24)
   (fractional knapsack greedy WOULD work: A+B+⅔C = 60+100+80 = 240)
```

---

## 4. Python Implementation

### 4.1 Interval scheduling — the archetypal greedy (sort by end time)

```python
def max_non_overlapping(intervals):
    """Maximum number of mutually non-overlapping intervals. O(n log n)."""
    intervals.sort(key=lambda x: x[1])         # ← sort by END time (the crucial key)
    count, last_end = 0, float('-inf')
    for start, end in intervals:
        if start >= last_end:                  # doesn't overlap the last chosen
            count += 1
            last_end = end                     # commit greedily
    return count

def erase_overlap_intervals(intervals):
    """Minimum intervals to remove so the rest don't overlap (complement of the above)."""
    intervals.sort(key=lambda x: x[1])
    kept_end, removals = float('-inf'), 0
    for start, end in intervals:
        if start >= kept_end:
            kept_end = end                     # keep this interval
        else:
            removals += 1                      # drop the one ending later (it's the conflict)
    return removals
```
**Why end time:** choosing the interval that **frees the resource earliest** maximizes the room left for everything after it — provably optimal (§11.3). Sorting by start time or by length both fail.

### 4.2 Fractional knapsack — greedy by value/weight ratio

```python
def fractional_knapsack(items, capacity):
    """items = list of (value, weight); fractions allowed. Greedy is OPTIMAL here. O(n log n)."""
    items.sort(key=lambda iw: iw[0] / iw[1], reverse=True)   # highest ratio first
    total = 0.0
    for value, weight in items:
        if capacity >= weight:
            total += value                     # take the whole item
            capacity -= weight
        else:
            total += value * (capacity / weight)  # take the fraction that fits
            break                              # knapsack is now full
    return total
```

### 4.3 Huffman coding — heap-based greedy (optimal prefix code)

```python
import heapq

def huffman_codes(freq):
    """freq: dict symbol -> frequency. Returns symbol -> binary code (min expected length). O(n log n)."""
    if len(freq) == 1:                          # edge case: single symbol
        return {next(iter(freq)): "0"}
    # heap of (frequency, tie_breaker, node); node = ('leaf', sym) | ('node', left, right)
    heap = [(f, i, ('leaf', s)) for i, (s, f) in enumerate(freq.items())]
    heapq.heapify(heap)
    nxt = len(freq)
    while len(heap) > 1:
        f1, _, a = heapq.heappop(heap)          # two LEAST-frequent nodes
        f2, _, b = heapq.heappop(heap)
        heapq.heappush(heap, (f1 + f2, nxt, ('node', a, b)))  # merge under a parent
        nxt += 1
    codes = {}
    def walk(node, code):
        if node[0] == 'leaf':
            codes[node[1]] = code or "0"
        else:
            walk(node[1], code + "0")           # left = 0
            walk(node[2], code + "1")           # right = 1
    walk(heap[0][2], "")
    return codes
```

### 4.4 Linear-sweep greedy — jump game & gas station

```python
# JUMP GAME — can you reach the last index? Greedily track the farthest reach.
def can_jump(nums):
    farthest = 0
    for i, jump in enumerate(nums):
        if i > farthest:                        # current index is unreachable
            return False
        farthest = max(farthest, i + jump)      # extend the reachable frontier
    return True

# JUMP GAME II — minimum jumps. Greedy BFS-by-levels over reachable ranges.
def min_jumps(nums):
    jumps = cur_end = farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == cur_end:                        # exhausted the current jump's range → jump
            jumps += 1
            cur_end = farthest
    return jumps

# GAS STATION — find a valid start (greedy restart after any failure).
def can_complete_circuit(gas, cost):
    if sum(gas) < sum(cost):
        return -1                               # globally impossible
    total = start = 0
    for i in range(len(gas)):
        total += gas[i] - cost[i]
        if total < 0:                           # can't reach i+1 from 'start'
            start, total = i + 1, 0             # greedily restart just past i
    return start
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `sort(key=lambda x: x[1])` | the **sort key IS the algorithm** — choose it deliberately (end time, ratio, deadline) |
| **prove it (exchange argument)** ⚠️ | greedy without a proof is a guess; verify the greedy-choice property |
| `heapq` for "always best available" | Huffman, scheduling — extract the current min/max |
| **0/1 knapsack greedily** ⚠️ | wrong (indivisible items) → **DP** (Topic 24) |
| **non-canonical coin change** ⚠️ | greedy fails ({1,3,4} for 6) → **DP** |
| single linear sweep | jump game, gas station — O(n), O(1) space |
| ties in the sort key | break ties deliberately (e.g., by start time) when it matters |
| counterexample first | before coding greedy, try to *break* it — if you can, use DP |
| sort stability / float ratios | watch precision; compare `v1*w2` vs `v2*w1` to avoid float division if needed |

---

## 5. Complexity Analysis

| Algorithm | Time | Space | Why |
|---|---|---|---|
| Interval scheduling / non-overlapping | **O(n log n)** | O(1) | dominated by the sort; sweep is O(n) |
| Fractional knapsack | **O(n log n)** | O(1) | sort by ratio + linear sweep |
| Huffman coding | **O(n log n)** | O(n) | `n` heap pushes/pops at O(log n) each |
| Jump game / gas station | **O(n)** | O(1) | a single linear pass |
| Kruskal's MST (Topic 23) | O(E log E) | O(V) | sort edges + union-find |
| Dijkstra (Topic 22) | O((V+E) log V) | O(V) | min-heap of distances |

**Why greedy is fast:** most greedy algorithms are a **sort** (`O(n log n)`) followed by a **single linear sweep** (`O(n)`), or a sequence of **heap operations** (`O(n log n)`). There's **no table of subproblems** and **no overlapping work** to recompute — the savings over DP come precisely from committing to one choice per step instead of exploring all of them. The trade-off: this speed is only *correct* when the greedy-choice property holds, so greedy buys efficiency at the cost of **narrower applicability** and a **required proof**.

**Greedy vs DP cost:** for problems where greedy is valid, it typically beats the corresponding DP (e.g., activity selection `O(n log n)` greedy vs an `O(n²)`-ish DP). But for problems lacking the greedy-choice property (0/1 knapsack, general coin change), greedy is simply **wrong**, and DP's extra cost is the price of correctness.

---

## 6. Dry Runs

### 6.1 Interval scheduling — intervals `[(1,3),(2,5),(4,7),(6,8),(8,9)]`

```
sort by end (already sorted): [1,3],[2,5],[4,7],[6,8],[8,9]
last_end = -inf
[1,3]: 1 ≥ -inf → pick ; last_end = 3 ; count 1
[2,5]: 2 < 3    → skip
[4,7]: 4 ≥ 3    → pick ; last_end = 7 ; count 2
[6,8]: 6 < 7    → skip
[8,9]: 8 ≥ 7    → pick ; last_end = 9 ; count 3
answer: 3 non-overlapping intervals
```

### 6.2 Fractional knapsack — items `(60,10),(100,20),(120,30)`, capacity 50

```
ratios: 6.0, 5.0, 4.0 → already sorted descending
take (60,10) fully  → total 60 , capacity 40
take (100,20) fully → total 160, capacity 20
take (120,30): only 20 of 30 → 120·(20/30)=80 → total 240, capacity 0
answer: 240.0   (note: 0/1 knapsack on the same items maxes at 220 — fractions help)
```

### 6.3 Greedy FAILS on coin change — coins `{1,3,4}`, amount 6

```
greedy: take 4 (largest ≤ 6) → 2 left ; take 1 → 1 left ; take 1 → 0
        coins used = {4,1,1} = 3
optimal (DP): {3,3} = 2 coins
⇒ greedy is WRONG for this non-canonical system → use DP (Topic 24)
```

---

## 7. Patterns Recognition

### 7.1 The greedy signals

| Pattern | Trigger / clue | Greedy move |
|---|---|---|
| **Max non-overlapping intervals** | "maximum meetings/activities", "non-overlapping" | sort by **end time**, sweep |
| **Min removals/arrows/points to cover** | "minimum intervals to remove", "min arrows to burst balloons" | sort by end, count conflicts |
| **Fewest items / max value with fractions** | "fractional", "fill capacity by value density" | sort by **ratio** |
| **Optimal merge / encoding** | "minimum cost to merge", "optimal prefix code" | **heap**, merge two smallest (Huffman) |
| **Reach / coverage in one pass** | "can you reach the end", "minimum jumps", "gas station" | track the **farthest reach**, linear sweep |
| **Scheduling to minimize/maximize** | "deadlines", "minimum platforms", "task scheduler" | sort by a key (deadline/finish) or use a heap |
| **Assign/match to optimize** | "two pointers to pair extremes", "minimize max pairing" | sort + greedy pairing |

### 7.2 Keywords & hidden clues
- "**maximum number of non-overlapping** / **minimum to remove** / **minimum arrows/points**" → interval greedy (**sort by end**).
- "**fractional**", "**value per unit weight / density**" → fractional knapsack (**sort by ratio**).
- "**minimum cost to merge / combine / encode**", "**optimal prefix code**" → **Huffman** (heap, merge two smallest).
- "**can you reach / minimum jumps / minimum refuels / gas station**" → linear **reach** greedy.
- "**schedule / deadlines / minimum platforms / rooms / processors**" → sort-or-heap scheduling greedy.
- "**largest/smallest first**, **always pick the best available**" → sort or heap greedy.
- *Critical anti-signals (use DP, not greedy):* "**0/1 / each item once / indivisible**" knapsack; "**arbitrary coin denominations**"; problems where you can build a **counterexample** to the local choice.

### 7.3 The golden greedy rules
> **If a provably safe local choice exists, greedy wins** — usually a **sort by the right key** (end time, ratio, deadline) plus a linear sweep, or a **heap** that always yields the best option. **Prove it with an exchange argument** (or recognize a matroid). And know the **failure modes cold**: 0/1 knapsack and non-canonical coin change *look* greedy but aren't — those need **DP**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Jump Game (I, II)** — reachability / minimum jumps via a farthest-reach sweep.
- **Gas Station** — find a valid circular start with a single greedy pass.
- **Non-overlapping Intervals / Minimum Number of Arrows to Burst Balloons / Merge Intervals** — interval greedy (sort by end/start).
- **Task Scheduler / Reorganize String** — frequency-greedy with a heap.
- **Partition Labels** — extend a window to the last occurrence (greedy boundary).
- **Candy / Assign Cookies** — two-pass or sort-and-match greedy.

### 8.2 Follow-up questions to anticipate
- "**Prove** your greedy is correct." → state the **greedy-choice property** and give an **exchange argument**.
- "**Why greedy** here and not DP?" → the safe local choice holds (and it's faster); otherwise you'd need DP.
- "When does this **greedy fail**?" → give the counterexample (0/1 knapsack, coins {1,3,4} for 6).
- "What's the right **sort key**, and why not another?" → justify end-time vs start-time vs length, etc.
- "Make it handle **fractions / weights / deadlines**." → adjust the key or add a heap.
- "Greedy vs **DP** trade-off?" → greedy faster but narrower; DP general but heavier.

### 8.3 Edge cases to handle proactively
- **Empty** input / **single** element (trivial optimum).
- **All overlapping** intervals (pick 1) or **all disjoint** (pick all).
- **Ties** in the sort key — break them deliberately.
- **Infeasible** globally (gas station total < 0 → −1).
- **Single symbol** (Huffman) → assign a 1-bit code.
- **Zero weights / zero capacity** (knapsack) — guard division.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Applying greedy **without proof** | verify the greedy-choice property (exchange argument) |
| **Wrong sort key** (start time / length for scheduling) | sort by **end time** for max non-overlapping |
| **0/1 knapsack greedily** | greedy is wrong → **DP** (fractional is fine) |
| **General coin change greedily** | wrong for non-canonical systems → **DP** |
| Assuming a **local optimum** is global | prove it, or switch to DP/backtracking |
| Forgetting **ties / boundaries** | handle `start == last_end` consistently (inclusive vs exclusive) |
| Float-ratio precision (knapsack) | compare cross-products (`v1*w2` vs `v2*w1`) when exactness matters |
| Not checking **global feasibility** | e.g., gas station: total gas ≥ total cost first |

### 8.5 Phrases that score points
- "Sorting by **end time** is the key — the earliest-finishing interval leaves the most room, and an **exchange argument** proves it's optimal."
- "Greedy works here because the **greedy-choice property** holds; for **0/1 knapsack** it doesn't, so I'd use DP."
- "I'll use a **heap** to always merge the two least-frequent nodes — that's Huffman, the optimal prefix code."
- "Let me try to **break** the greedy first: coins {1,3,4} for 6 shows greedy gives 3 coins but DP gives 2 — so for arbitrary coins I need DP."

---

## 9. Variations

### 9.1 Sort-based greedy
Order by a chosen key, then sweep: interval scheduling (end time), fractional knapsack (ratio), job sequencing (deadline/profit), assign cookies (sizes). **The key choice is the crux.**

### 9.2 Heap-based greedy
Maintain a priority queue and repeatedly take the best: **Huffman** (merge two smallest), task scheduler / reorganize string (most frequent first), "minimum cost to connect sticks," and Dijkstra/Prim (Topics 22/23).

### 9.3 Greedy + binary search
Binary-search the answer while a greedy feasibility check validates it: "minimum capacity to ship within D days," "Koko eating bananas," "split array largest sum." (Ties into Binary Search, Topic 31.)

### 9.4 The classic greedy algorithms
**Kruskal's / Prim's MST** (Topic 23), **Dijkstra** (Topic 22), **Huffman coding**, **activity selection**, **fractional knapsack**, **job sequencing with deadlines**, **minimum number of platforms** — the canon worth knowing by name.

### 9.5 Matroids (the deep "why")
The greedy algorithm yields a global optimum **iff** the problem's independent sets form a **matroid** (Topic 23 §11.3). The **graphic matroid** → Kruskal's MST is the flagship example; matroid theory is the rigorous generalization of "greedy works."

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Provably safe local choice exists | **greedy** (sort or heap) |
| No safe local choice / overlapping decisions | **DP** (Topic 24) |
| Explore all solutions (constraints) | **backtracking** (Topic 26) |
| Fractional items | greedy by ratio |
| Indivisible items (0/1) | **DP** |
| Canonical coins | greedy; **arbitrary coins** → DP |
| Matroid structure (e.g., MST) | greedy is provably optimal |

---

## 10. Connections

```
GREEDY (Topic 25)  ── locally optimal choice, committed; prove it ──┐
   │                                                                 │
   ├── CONTRAST with DP (24): greedy = ONE choice (+ greedy-choice    │
   │     property); DP = ALL choices (optimal substructure only)      │
   │                                                                 │
   ├── CLASSIC greedy algorithms:                                     │
   │     Kruskal's / Prim's MST (23) — cut property = greedy          │
   │     Dijkstra shortest paths (22) — finalize the closest          │
   │     Huffman coding — min-Heap (10), merge two smallest           │
   │                                                                 │
   ├── PROOF tools: exchange argument; MATROIDS (graphic matroid → MST)│
   │                                                                 │
   └── vs Backtracking (26): greedy commits; backtracking explores all
```

**Mantra:** *Take the local best and commit — but only if the greedy-choice property holds (prove it by exchange). The sort key or the heap IS the algorithm. Greedy is faster than DP but narrower; 0/1 knapsack and arbitrary coin change look greedy but need DP.*

---

## 11. Mathematical Foundation

### 11.1 The greedy-choice property (formal)
A problem has the **greedy-choice property** if there exists a globally optimal solution that **includes the choice the greedy rule makes first**. Equivalently, the greedy first choice is **never a mistake**: it can always be extended to an optimum. This is strictly stronger than optimal substructure — it's the additional guarantee that lets you **commit** to one choice and recurse on a single subproblem, rather than (as in DP) keeping all choices open. Proving it is the heart of validating any greedy algorithm.

### 11.2 The exchange argument (proof template)
**Goal:** show the greedy solution `G` is optimal. **Method:** take any optimal solution `O`; locate the first index where `G` and `O` differ; argue you can **swap** `O`'s choice at that point for `G`'s choice, yielding `O'` that is **still feasible and no worse** than `O`. Since `O'` agrees with `G` in one more position and `val(O') ≥ val(O) = OPT`, `O'` is also optimal. Inducting, `O` can be transformed step-by-step into `G` without ever decreasing value, so **`val(G) = OPT`**. ∎ The creative part is the **exchange lemma** — showing the single swap doesn't hurt — which is specific to each problem.

### 11.3 Why interval scheduling by earliest-end is optimal
**Claim:** repeatedly choosing the **compatible interval with the earliest finish time** maximizes the count of non-overlapping intervals. **Proof (exchange):** let `G = g₁, g₂, …` be the greedy picks (by increasing finish) and `O = o₁, o₂, …` any optimal solution sorted by finish. Greedy chooses `g₁` to **finish no later than `o₁`** (it picks the earliest-finishing interval overall). So replacing `o₁` with `g₁` in `O` keeps it feasible (g₁ finishes ≤ o₁, leaving at least as much room) and the same size. Repeating for `g₂, g₃, …`, every `gᵢ` finishes no later than `oᵢ`, so `O` can be morphed into `G` with no loss in count — hence `|G| = |O| = OPT`. ∎ (Sorting by **start time** or **length** breaks this: a long early-starting interval can block several short ones.)

### 11.4 Why greedy fails for 0/1 knapsack
With **indivisible** items, the highest value/weight **ratio** choice can leave residual capacity that a different item set would have used better. Concretely (capacity 50; items A=(60,10), B=(100,20), C=(120,30)): the ratio-greedy picks A then B (used 30, value 160) but then **cannot fit C** (needs 30, only 20 left), missing the optimum B+C = 220. The integrality constraint means the **greedy-choice property does not hold** — taking the locally best ratio is sometimes a global mistake — so 0/1 knapsack requires **DP** (it has optimal substructure but not the greedy-choice property). *Fractional* knapsack restores the property (you can always top off with a fraction of the next-best item), so greedy is optimal there.

### 11.5 Matroids: the exact characterization
A **matroid** is a structure `(S, I)` where `I` is a family of "independent" subsets of `S` satisfying the hereditary and exchange axioms. **Theorem (Rado–Edmonds):** the greedy algorithm finds a maximum-weight independent set **for every weighting iff** `(S, I)` is a matroid. The **graphic matroid** (independent sets = forests of a graph) is why **Kruskal's algorithm** correctly builds an MST (Topic 23). Matroid theory thus gives the precise, general answer to "when is greedy optimal?" — it's optimal exactly on matroids.

---

## 12. Problem-Solving Framework

```
STEP 1 — COULD A LOCAL CHOICE BE GLOBALLY SAFE?
   "Maximum non-overlapping", "minimum to cover", "fewest/most with a clear best-next",
   "optimal merge/encode", "reach in one pass" → suspect GREEDY.
   (Overlapping decisions with no safe local choice → DP 24. Need all solutions → 26.)

STEP 2 — IDENTIFY THE GREEDY CRITERION
   What do you sort by, or what does the heap prioritize? (end time, value/weight ratio,
   deadline, frequency, farthest reach). THE KEY IS USUALLY THE WHOLE PROBLEM.

STEP 3 — TRY TO BREAK IT (counterexample first)
   Construct small cases to see if the local choice can fail. If you find a
   counterexample (e.g., 0/1 knapsack, coins {1,3,4}/6) → switch to DP.

STEP 4 — PROVE IT (if it survives)
   State the greedy-choice property and give an EXCHANGE ARGUMENT (or cite a matroid).
   Confirm optimal substructure for the remaining subproblem.

STEP 5 — IMPLEMENT & VERIFY
   sort (by the key) + linear sweep, or a heap of best-available. Handle empty/single,
   ties, global feasibility, boundaries. Confirm O(n log n) (sort) or O(n) (sweep).
```

---

## 13. Practice Problems

### Easy
1. **Assign Cookies.** *Why here:* sort-and-match greedy. *Key insight:* sort children and cookies; give the smallest sufficient cookie to the least greedy child.
2. **Lemonade Change.** *Why here:* greedy change-making. *Key insight:* always give back the largest bills first to preserve small change.
3. **Best Time to Buy and Sell Stock II.** *Why here:* local profit greedy. *Key insight:* sum every positive day-to-day increase.
4. **Maximum Subarray (greedy view).** *Why here:* reset-on-negative greedy. *Key insight:* drop a running prefix once it turns negative (Kadane).

### Medium
5. **Jump Game / Jump Game II.** *Why here:* farthest-reach greedy. *Key insight:* I = track reachable frontier; II = jump when you exhaust the current range.
6. **Gas Station.** *Why here:* greedy restart. *Key insight:* feasible iff total gas ≥ total cost; restart just past any deficit point.
7. **Non-overlapping Intervals / Minimum Arrows to Burst Balloons.** *Why here:* interval greedy. *Key insight:* sort by **end**; count/keep compatible intervals (the exchange-argument classic).
8. **Task Scheduler / Reorganize String.** *Why here:* frequency greedy with a heap. *Key insight:* always place the most frequent remaining item, respecting the cooldown/adjacency constraint.
9. **Partition Labels.** *Why here:* greedy window boundary. *Key insight:* extend the current part to the last occurrence of any char seen so far; cut when the window closes.

### Hard
10. **Candy.** *Why here:* two-pass greedy. *Key insight:* left-to-right then right-to-left passes satisfy both neighbor constraints with the minimum total.
11. **Course Schedule III.** *Why here:* greedy with a max-heap. *Key insight:* take courses by deadline; if over budget, drop the longest course taken so far.
12. **IPO / Maximize Capital.** *Why here:* two-heap greedy. *Key insight:* unlock affordable projects (by capital) into a max-heap by profit; repeatedly take the most profitable.
13. **Minimum Number of Refueling Stops.** *Why here:* greedy + max-heap (or DP). *Key insight:* drive as far as possible, then "retroactively" refuel at the largest passed station when you run dry.

**Difficulty progression:** Easy = sort-and-match and local-profit greedy → Medium = reach/restart sweeps, the interval (sort-by-end) classics, and frequency-heap scheduling → Hard = multi-pass greedy, heap-with-eviction scheduling, and two-heap project selection.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Greedy = make the **locally optimal choice** at each step and **never reconsider**.
- Correct **only** with the **greedy-choice property** (+ optimal substructure) — **prove it** (exchange argument).
- Usual form: **sort by the right key** (end time / ratio / deadline) + sweep, or a **heap** of best-available.
- **Fast** (`O(n log n)` or `O(n)`) but **narrower** than DP.
- **Fails** for **0/1 knapsack** and **non-canonical coin change** → use **DP**.

### ⏳ 5-Minute Revision
- **Two ingredients:** greedy-choice property (greedy first choice is in some optimum) + optimal substructure.
- **Exchange argument:** morph any optimal `O` into greedy `G` via swaps that never lose value ⇒ `G` optimal.
- **Interval scheduling:** sort by **end time** (earliest finish leaves the most room — proven by exchange); start-time/length keys fail.
- **Fractional knapsack:** sort by **value/weight ratio** (optimal). **0/1 knapsack:** greedy fails → DP.
- **Huffman:** min-heap, merge the two least-frequent → optimal prefix code, `O(n log n)`.
- **Reach greedy:** jump game / gas station — track the farthest reach / restart on deficit, `O(n)`.
- **Matroids:** greedy is optimal **iff** the structure is a matroid (graphic matroid → MST).
- **vs DP:** greedy commits to one choice (needs the property, faster); DP explores all (more general). **Counterexample first** before trusting greedy.
- **Traps:** no proof; wrong sort key; 0/1 knapsack greedily; arbitrary coins greedily; assuming local = global; ties/feasibility.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Max non-overlapping intervals | sort by **end time**, sweep. |
| Min removals / arrows to cover | sort by end, count conflicts. |
| Fractional / value-density | sort by **ratio** (fractional knapsack). |
| Optimal merge / prefix code | **heap**, merge two smallest (Huffman). |
| "Can you reach / min jumps / gas" | **farthest-reach** linear sweep. |
| Scheduling with deadlines/cooldown | sort or **heap** (drop the worst if over budget). |
| Prove correctness | greedy-choice property + **exchange argument**. |
| 0/1 knapsack / arbitrary coins | **DP**, not greedy. |
| Matroid structure (MST) | greedy is provably optimal. |
| Not sure greedy is right | build a **counterexample**; if found → DP. |

**Golden rules:**
1. Greedy = **commit to the locally optimal choice**, never reconsider.
2. Valid **only** with the **greedy-choice property** + optimal substructure — **prove it (exchange argument)**.
3. The **sort key or heap priority is the algorithm** — choose and justify it.
4. Greedy is **faster but narrower** than DP; **0/1 knapsack & non-canonical coins fail** → DP.
5. **Try to break greedy with a counterexample first**; matroids characterize exactly when greedy is optimal.

---

*End of Topic 25 — Greedy Algorithms. Type `CONTINUE` for Topic 26 — Backtracking: systematic exhaustive search with pruning (choose → explore → un-choose), the state-space tree, and the templates behind permutations, combinations, subsets, N-Queens, Sudoku, and word search.*
