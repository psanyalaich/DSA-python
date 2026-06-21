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
| 24–28 | DP · Greedy · Backtracking · Divide & Conquer · Bit Manipulation | ✅ done |
| 29–32 | Sliding Window · Two Pointers · Binary Search · Monotonic Stack | ✅ done |
| **33** | **Monotonic Queue** | ✅ **this file** |
| 34 | Advanced Graph Algorithms | ⬜ next (type `CONTINUE`) |
| 35–37 | … (String Algorithms → Mathematical Algorithms) | ⬜ |

---

# Topic 33 — Monotonic Queue

> **A deque kept in sorted order so the maximum (or minimum) of a sliding window is always at the front — read in O(1), maintained in amortized O(1) per element.** The brute force for *"max of every window of size k"* rescans each window — O(n·k). A heap drops it to O(n log k). A **monotonic deque** does it in **O(n)**: it discards window elements that can *never again* be the max (a smaller value that arrived earlier is permanently dominated) and evicts indices that slide out of the window. It's the monotonic stack's sibling — same "kept sorted, popped once" idea, but using **both ends** of a deque so we can also drop stale front elements. It's also the key to optimizing a whole class of **DP recurrences** (`dp[i] = max over a window + cost`) from O(n·k) to O(n).

---

## 1. What Is It?

### Formal definition
A **monotonic queue** (a.k.a. monotonic deque) is a **double-ended queue** whose contents are maintained in **monotonic order** (non-increasing for a *max-queue*, non-decreasing for a *min-queue*). It supports, over a moving window: **`push`** (add a new element, popping smaller/larger violators **off the back** first), **`pop_expired`** (remove the **front** index once it leaves the window), and **`max`/`min`** (read the **front** in O(1)). Across `n` elements it runs in **O(n)** because every element enters and leaves at most once.

### Intuition
For "maximum of the current window", keep only the **candidates that could still be the maximum** of some future window, in **decreasing order**. The front is the current maximum. When a new value `x` arrives, any pending value **smaller than `x`** is now useless — `x` is both larger *and* newer (it stays in the window at least as long), so the smaller one can never be the max again → drop it off the **back**. Then push `x`. Separately, when the window's left edge advances past the index at the **front**, that index has expired → drop it off the **front**. What remains is always a clean, decreasing list of "live, still-relevant" candidates.

### Real-world analogy
- **A line of people where only the tallest matters, and shorter people who arrived earlier give up.** When a tall person joins the back, everyone shorter ahead-but-behind them in usefulness leaves — they'll always be overshadowed.
- **Leaderboard within a time window.** Old scores expire off the front; a new high score knocks out every lower score that came before it (they can't reclaim the lead).
- **Pruning a to-do queue.** A newer, strictly-better task makes older, worse tasks irrelevant, so you discard them from the back.

### Why it exists
1. **O(n) sliding-window extremes.** "Max/min of every window of size k" drops from O(n·k) (rescan) or O(n log k) (heap) to **O(n)**.
2. **It removes provably-dead candidates.** A value dominated by a newer, better value can never win again — so we delete it permanently, which is exactly what makes the pass linear.
3. **It optimizes DP.** Recurrences of the form `dp[i] = best(dp[j] for j in [i−k, i−1]) + a[i]` become O(n) by sliding a monotonic queue over the `dp` values (Constrained Subsequence Sum, Jump Game VI).
4. **It's a high-signal interview pattern**, the natural follow-up to "can you beat the heap?" on Sliding Window Maximum.

---

## 2. Core Theory

### 2.1 Why a *deque* (both ends are needed)
A monotonic **stack** (Topic 32) only ever touches one end, because "nearest greater/smaller" never needs to forget old elements from the *other* side. A sliding window does: as the window moves right, its **left edge advances** and the element that was the front-most candidate may **expire**. So we need to remove from the **front** (expiry) *and* from the **back** (maintaining monotonicity) — i.e., a **double-ended queue** (`collections.deque`, Topic 09), which gives O(1) at both ends.

### 2.2 The two operations that keep it monotonic
For a **max-queue** holding **indices** with **decreasing** values:
- **Push `i`:** while the back's value `≤ a[i]`, **pop the back** (those are dominated), then append `i`.
- **Expire:** if the **front** index `< i − k + 1` (outside the window), **pop the front**.
- **Query:** `a[front]` is the window maximum.

A **min-queue** is the mirror image: pop the back while its value `≥ a[i]`; the front is the minimum.

### 2.3 Store indices, not values
As with monotonic stacks, push **indices**. Indices are what let you test the **expiry** condition (`front < i − k + 1`) — you cannot tell whether a *value* has slid out of the window, only whether its *position* has.

### 2.4 Strict vs non-strict (`<` vs `≤`) for ties
For a max-queue, popping the back on `≤` (pop equal values too) keeps **one** representative of each maximal run and is simplest; popping only on `<` keeps duplicates. For pure max/min queries either works, but **`≤` for max / `≥` for min** keeps the deque shortest. (If a problem needs to count duplicates or break ties by index, choose deliberately.)

### 2.5 The invariant (what the deque always means)
At every step the deque holds a **subset of the current window's indices**, in **increasing index order** (front = oldest) and simultaneously **decreasing value order** (front = largest). Both orders hold at once *because* we evict dominated elements: anything between two kept elements was smaller and older, hence dropped. The front is therefore the window's max; the rest are "next in line should the front expire".

### 2.6 Monotonic queue vs heap vs the others

| Approach | Window max time | Note |
|---|---|---|
| Re-scan each window | O(n·k) | brute force |
| **Max-heap of (value, index)** | O(n log n) (lazy delete) | simple; over-retains, prunes the stale top on query |
| **Two heaps / multiset** | O(n log k) | supports arbitrary deletes |
| **Monotonic deque** | **O(n)** | optimal; only keeps live candidates |
| Sparse table / segment tree | O(n log n) build, O(1)/O(log n) query | for **static** arrays / arbitrary ranges, not a moving window |

---

## 3. Visual Understanding

### 3.1 Sliding Window Maximum — `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3`
```
deque holds INDICES; values decreasing front→back; front = window max
i=0 (1): push → dq[0]                            window not full yet
i=1 (3): 3≥1 pop back0; push1 → dq[1]
i=2 (-1): -1<3 push2 → dq[1,2]   window[0..2] max = nums[1] = 3   → 3
i=3 (-3): push3 → dq[1,2,3]; front1 in window    window[1..3] max = 3 → 3
i=4 (5): 5≥-3 pop3, 5≥-1 pop2, 5≥3 pop1; push4 → dq[4]  window max = 5 → 5
i=5 (3): 3<5 push5 → dq[4,5]                      window max = 5 → 5
i=6 (6): 6≥3 pop5, 6≥5 pop4; push6 → dq[6]        window max = 6 → 6
i=7 (7): 7≥6 pop6; push7 → dq[7]                  window max = 7 → 7
maxima = [3, 3, 5, 5, 6, 7]
```

### 3.2 The two evictions (back vs front)
```
              ┌──────────── window of size k ───────────┐
   ... a[i-k]   a[i-k+1]  ...        ...        a[i-1]   a[i]  →
                 ▲ FRONT expires when its index < i-k+1
   BACK pops while a[back] ≤ a[i]   (dominated by the newer, bigger a[i])
```

### 3.3 Why dominated elements die forever
```
deque values (decreasing):  [ 9   5   2 ]   incoming a[i] = 6
   6 ≥ 2 → pop 2   (6 is bigger AND newer ⇒ 2 never wins again)
   6 ≥ 5 → pop 5
   9 > 6 → stop
   push 6 → [ 9   6 ]
2 and 5 are gone for good: any window that still contains them also contains 6.
```

### 3.4 Linear-time accounting (same as the stack)
```
each index ENTERS the deque once        ──────────► n appends
each index LEAVES once (back OR front)  ──────────► ≤ n pops
total deque ops ≤ 2n ⇒ O(n)   (the inner while is amortized, not nested)
```

---

## 4. Python Implementation

### 4.1 Beginner — Sliding Window Maximum (the canonical pattern)

```python
from collections import deque

def max_sliding_window(nums, k):
    dq = deque()          # holds INDICES; nums[dq] is DECREASING front→back
    out = []
    for i, x in enumerate(nums):
        # 1) maintain monotonicity: drop smaller values off the BACK
        while dq and nums[dq[-1]] <= x:
            dq.pop()
        dq.append(i)
        # 2) expire the FRONT if it slid out of the window
        if dq[0] <= i - k:
            dq.popleft()
        # 3) record the answer once the first full window is formed
        if i >= k - 1:
            out.append(nums[dq[0]])   # front is the current maximum
    return out
```

### 4.2 Interview — a reusable MonotonicQueue class (max and min)

```python
from collections import deque

class MonotonicQueue:
    """Max-queue by default; pass is_max=False for a min-queue.
    Stores (index, value) so callers can expire by position."""
    def __init__(self, is_max=True):
        self.dq = deque()        # (index, value), monotonic by value
        self.is_max = is_max

    def _dominates(self, incoming, existing):
        # for a max-queue, incoming wipes out existing values <= it
        return incoming >= existing if self.is_max else incoming <= existing

    def push(self, index, value):
        while self.dq and self._dominates(value, self.dq[-1][1]):
            self.dq.pop()
        self.dq.append((index, value))

    def expire(self, min_valid_index):
        while self.dq and self.dq[0][0] < min_valid_index:
            self.dq.popleft()

    def best(self):
        return self.dq[0][1]      # max (or min) of the live window

# Sliding-window minimum using the class
def min_sliding_window(nums, k):
    mq, out = MonotonicQueue(is_max=False), []
    for i, x in enumerate(nums):
        mq.push(i, x)
        mq.expire(i - k + 1)
        if i >= k - 1:
            out.append(mq.best())
    return out
```

### 4.3 Optimized — DP recurrences sped up by a monotonic queue

```python
from collections import deque

# CONSTRAINED SUBSEQUENCE SUM (LeetCode 1425)
# dp[i] = nums[i] + max(0, best dp[j] with i-k <= j < i)
# Slide a max-queue over dp values → O(n) instead of O(n*k).
def constrained_subset_sum(nums, k):
    n = len(nums)
    dp = [0] * n
    dq = deque()                      # indices with DECREASING dp values
    best = float('-inf')
    for i in range(n):
        if dq and dq[0] < i - k:      # expire window [i-k, i-1]
            dq.popleft()
        take = dp[dq[0]] if dq else 0
        dp[i] = nums[i] + max(0, take)
        best = max(best, dp[i])
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()                  # drop dominated dp values
        dq.append(i)
    return best

# SHORTEST SUBARRAY WITH SUM AT LEAST K (LeetCode 862, negatives allowed)
# Monotonic INCREASING deque over prefix sums.
def shortest_subarray(nums, K):
    from itertools import accumulate
    pre = [0] + list(accumulate(nums))   # prefix sums, pre[0..n]
    dq = deque()                         # indices with INCREASING prefix sums
    ans = len(nums) + 1
    for i, s in enumerate(pre):
        while dq and s - pre[dq[0]] >= K:        # found a valid (shortest-so-far) end
            ans = min(ans, i - dq.popleft())
        while dq and pre[dq[-1]] >= s:           # keep prefix sums increasing
            dq.pop()
        dq.append(i)
    return ans if ans <= len(nums) else -1
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| Use `collections.deque` | O(1) at **both** ends; a `list` has O(n) `pop(0)` (Topic 09) |
| **Store indices** ⚠️ | needed to test expiry (`front < i − k + 1`); values can't tell you position |
| Two pops per step: **back** (monotonic) + **front** (expiry) | don't conflate them — different ends, different conditions |
| Max-queue pops back on `≤`; min-queue on `≥` | mirror conditions; `≤`/`≥` keep the deque shortest |
| Record answer only after the **first full window** (`i ≥ k−1`) | otherwise you emit partial-window results |
| Expiry uses `< i − k + 1` (or `≤ i − k`) ⚠️ | off-by-one here is the #1 bug |
| `dq[0]` / `dq[-1]` on empty | guard with `while dq` |
| Confusing with a **monotonic stack** | stack = nearest greater/smaller (one end); queue = window max/min (both ends) |

---

## 5. Complexity Analysis

| Problem | Time | Space | Pattern |
|---|---|---|---|
| Sliding Window Maximum/Minimum | **O(n)** | O(k) | max/min monotonic deque |
| First negative / first ≥ x in each window | **O(n)** | O(k) | monotonic deque |
| Constrained Subsequence Sum (DP) | **O(n)** | O(n) | max-queue over `dp` |
| Jump Game VI (DP) | **O(n)** | O(n) | max-queue over `dp` |
| Shortest Subarray With Sum ≥ K | **O(n)** | O(n) | increasing deque over prefix sums |
| Heap-based window max (for contrast) | O(n log k) | O(k) | lazy-delete heap |
| Brute-force window max (for contrast) | O(n·k) | O(1) | rescan each window |

**Why O(n):** each index is **appended once** (one push per iteration → `n` total) and **removed at most once** — either popped off the **back** when dominated, or off the **front** when it expires. The total number of removals is therefore `≤ n`, so the two inner `while` loops contribute `≤ n` operations *across the whole run*, not per element. Total work = `O(pushes + pops) = O(n)`. This is the **same amortized argument** as the monotonic stack (Topic 32 §11.1), with the only addition being front-eviction, which also fires at most once per element.

**Space** is `O(k)` for a fixed window (the deque can hold at most `k` live indices) and `O(n)` for the DP/prefix-sum variants whose tables are themselves `O(n)`.

---

## 6. Dry Runs

### 6.1 Sliding Window Minimum — `nums = [4, 2, 12, 11, -5]`, `k = 3`
```
min-queue: values INCREASING front→back; front = window min
i=0 (4): push → dq[0]
i=1 (2): 2≤4 pop0; push1 → dq[1]
i=2 (12): 12>2 push2 → dq[1,2]      window[0..2] min = nums[1] = 2 → 2
i=3 (11): 11>12? no, 11<12 pop2; 11>2 push3 → dq[1,3]; front1, i-k+1=1, in window
                                    window[1..3] min = nums[1] = 2 → 2
i=4 (-5): -5≤11 pop3, -5≤2 pop1; push4 → dq[4]
          front4, i-k+1=2, ok        window[2..4] min = nums[4] = -5 → -5
minima = [2, 2, -5]
```

### 6.2 Expiry firing on the front — `nums = [8, 1, 1, 1]`, `k = 2`
```
max-queue: decreasing values
i=0 (8): push → dq[0]
i=1 (1): 1<8 push1 → dq[0,1]   front0 in window[0..1]   max = 8 → 8
i=2 (1): 1<1? pop back? 1≤1 → pop1; push2 → dq[0,2]
         EXPIRE: front0 < i-k+1 = 1 → popleft → dq[2]
                                window[1..2] max = nums[2] = 1 → 1
i=3 (1): 1≤1 pop2; push3 → dq[3]; front3 ok   window[2..3] max = 1 → 1
maxima = [8, 1, 1]
```
The big value `8` is correctly **dropped off the front** the moment the window leaves it.

### 6.3 Constrained Subsequence Sum — `nums = [10, 2, -10, 5, 20]`, `k = 2`
```
dp[i] = nums[i] + max(0, best dp in [i-2, i-1])
i=0: dq=[] take=0 dp[0]=10        dq:[0]
i=1: front0 in [−1,0] take=dp[0]=10 dp[1]=2+10=12  pop0(dp0=10≤12) dq:[1]
i=2: take=dp[1]=12 dp[2]=-10+12=2  dp2=2≤dp1? keep; dq:[1,2]
i=3: expire? front1≥i-k=1 ok; take=dp[1]=12 dp[3]=5+12=17; pop2(2≤17),pop1(12≤17) dq:[3]
i=4: take=dp[3]=17 dp[4]=20+17=37; dq:[3,4]
best dp = 37
```

---

## 7. Patterns Recognition

### 7.1 The monotonic-queue signals

| Pattern | Trigger / clue | Queue |
|---|---|---|
| **Max of every window** | "maximum in each window of size k", "sliding maximum" | **max** (decreasing) |
| **Min of every window** | "minimum in each window", "sliding minimum" | **min** (increasing) |
| **First element in window > / < x** | "first negative in window", "first ≥ x" | monotonic deque |
| **Window DP** | `dp[i] = max/min(dp[j], j∈[i−k,i−1]) + cost` | max/min over `dp` |
| **Bounded-length subarray sum** | "subarray of length ≤ k with max sum", "at least K" | deque over **prefix sums** |
| **Max(a[i] + a[j]) with j − i ≤ k** | "two elements within distance k" | max-queue over a transformed value |

### 7.2 Keywords & hidden clues
- "**sliding window**" + "**maximum / minimum**" → **monotonic deque**, not a heap (beat O(n log k)).
- "**every window of size k**", "**each contiguous block of length k**" → window extreme.
- "**within distance k**", "**at most k apart**", a DP **transition over a fixed-width window** → slide a monotonic queue over the `dp`/prefix array.
- "**shortest / longest subarray with sum ≥ / ≤ …**" (with **negatives**, so two pointers fail) → **increasing deque over prefix sums**.
- *Anti-signal:* you need the **nearest greater/smaller** of each element (not a window aggregate) → **monotonic stack** (Topic 32). You need **arbitrary-range** max on a **static** array → **sparse table / segment tree** (Topic 15). You need the **k-th largest** or **median** in a window → **heaps / multiset** (Topic 10), not a monotonic deque.

### 7.3 The golden monotonic-queue rules
> **Keep only the live candidates that could still win, in monotonic order, using both ends of a deque.** Push an element by popping dominated values **off the back** (max: pop while `≤`; min: pop while `≥`); evict the **front** when its **index** leaves the window. The front is the window's max/min in O(1). Store **indices** so you can test expiry. It's O(n) because each index enters and leaves the deque at most once.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Sliding Window Maximum** — the defining problem; "beat the heap" → O(n).
- **Sliding Window Minimum** — the mirror image.
- **Shortest Subarray with Sum at Least K** — increasing deque over prefix sums (handles negatives, where two pointers break).
- **Constrained Subsequence Sum** / **Jump Game VI** — DP transition over a window, sped up to O(n).
- **Max Value of Equation** (`y_i + y_j + |x_i − x_j|` with `|x_i − x_j| ≤ k`) — max-queue over `y − x`.
- **Sum of Subarray Ranges** (`max − min`) — combine a max-queue and a min-queue (or monotonic stacks).

### 8.2 Follow-up questions to anticipate
- "Why **O(n)** and not O(n log k)?" → only live candidates are kept; each index enters/leaves once → amortized O(1).
- "Why a **deque** and not a stack?" → need to evict expired elements from the **front** as the window slides.
- "Why **indices**, not values?" → to detect when an element leaves the window.
- "Make it a **min** instead of max." → flip the back-pop comparison (`≥` instead of `≤`); front is the min.
- "Handle **negatives** in the sum problem." → prefix sums + increasing deque (two pointers assume monotone prefix sums).
- "Compare to a **heap** / **multiset**." → heap is simpler and supports k-th/median but is O(n log k); deque is O(n) but only gives the single extreme.

### 8.3 Edge cases to handle proactively
- **`k = 1`** (every element is its own window max) and **`k ≥ n`** (one window = whole array).
- **All equal** values (the `≤`/`≥` choice decides how many stay).
- **Strictly increasing** input (max-queue holds ≤ 1 useful element; min-queue fills) and the reverse.
- **Negatives** (matters for prefix-sum variants and "max(0, …)" in DP).
- **Empty array** / window forming exactly at the last index.
- **Off-by-one** in the expiry test (`front < i − k + 1`).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using a **heap** when O(n) is expected | monotonic deque keeps only live candidates → O(n) |
| Using a **list** with `pop(0)` | O(n) per eviction; use `collections.deque` |
| Storing **values** instead of indices | can't detect expiry; store **indices** |
| Forgetting the **front eviction** | window keeps stale maxima → wrong answers |
| Recording before the **first full window** | guard with `i ≥ k − 1` |
| Expiry **off-by-one** | `dq[0] <= i - k` (i.e., `< i − k + 1`) |
| Confusing with a **monotonic stack** | window aggregate ≠ nearest greater/smaller |
| Two-pointers on a sum problem **with negatives** | prefix-sum monotonic deque instead |

### 8.5 Phrases that score points
- "I'll keep a **decreasing** monotonic deque of **indices**; the front is the window max in O(1), and I evict the front once it slides out — overall **O(n)**, beating the heap's O(n log k)."
- "A new value pops every smaller pending value off the **back**, because those are dominated and can never be the max again."
- "For the bounded-sum problem with negatives I slide an **increasing** deque over **prefix sums** — two pointers would fail because prefix sums aren't monotone."
- "This DP transition is a **max over a fixed-width window** of `dp`, so a max-queue turns O(n·k) into **O(n)**."

---

## 9. Variations (Beyond the Basic Pattern)

### 9.1 Max-queue and min-queue (the two cores)
Decreasing deque → window **maximum**; increasing deque → window **minimum**. Both read the front in O(1). Running **both at once** gives the window **range** (`max − min`), used for "Longest Subarray with Absolute Diff ≤ Limit".

### 9.2 First-in-window-satisfying-a-predicate
"First negative number in each window", "first element ≥ x" — keep a deque of indices of candidates that haven't expired; the front is the earliest qualifying one. A lighter variant that doesn't even need full monotonicity.

### 9.3 Monotonic-queue DP optimization
The headline use beyond raw windows: `dp[i] = a[i] + max(dp[j] : i−k ≤ j ≤ i−1)` (or `min`). Slide a max/min queue over the `dp` array → **O(n)**. Examples: **Jump Game VI**, **Constrained Subsequence Sum**, **Largest Sum of Averages**-style bounded transitions, and **multiple-knapsack** via the monotonic-queue trick.

### 9.4 Prefix-sum deque for bounded subarray sums
"Shortest/longest subarray with sum ≥/≤ K" (negatives allowed) uses a **monotonic deque over prefix sums** rather than two pointers (which require monotone prefix sums). The deque keeps prefix sums increasing so the best left endpoint for each right endpoint is at the front.

### 9.5 Implementing a stack/queue's min or max in O(1)
A **min-stack** (Topic 07) and a **queue with O(1) max** (the "MaxQueue" interview problem) are built from monotonic structures — the queue version uses an auxiliary monotonic deque so `max()` is O(1) amortized while supporting `push_back`/`pop_front`.

### 9.6 Sliding-window aggregates that a monotonic queue can't do
For **k-th largest**, **median**, or **arbitrary-rank** statistics in a window you need a **balanced BST / two heaps / order-statistics structure** (Topics 10, 13), not a monotonic queue — the queue only tracks a single extreme. For **arbitrary fixed ranges** on a static array, use a **sparse table or segment tree** (Topic 15).

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Max/min of every fixed window | **monotonic deque** — O(n) |
| Max/min + supports arbitrary deletes | **heap (lazy)** / **multiset** — O(n log k) |
| k-th largest / median in a window | **two heaps / balanced BST** |
| DP transition over a window | **monotonic queue** over `dp` — O(n) |
| Bounded subarray sum (negatives) | **increasing deque over prefix sums** |
| Arbitrary range max on a static array | **sparse table / segment tree** |
| Nearest greater/smaller per element | **monotonic stack** (Topic 32) |

---

## 10. Connections

```
MONOTONIC QUEUE (Topic 33) ── a deque kept sorted; window max/min in O(n) ──┐
   │                                                                         │
   ├── IS a Deque (09): O(1) at BOTH ends is exactly what expiry+monotonic need│
   │                                                                         │
   ├── SIBLING of the Monotonic Stack (32): same "popped once" amortization, │
   │      but uses the FRONT too (to evict expired window elements)          │
   │                                                                         │
   ├── the O(n) upgrade of Sliding Window (29) extremes; beats a Heap (10)   │
   │                                                                         │
   ├── speeds up DP (24) windowed transitions: O(n·k) → O(n)                 │
   │                                                                         │
   └── alternatives for other window stats: Heaps (10), Segment Tree (15)
```

**Mantra:** *Keep only the candidates that could still win, in monotonic order, in a deque. New value clears dominated values off the back; the front expires when its index leaves the window; the front is the answer. Store indices. Enter once, leave once ⇒ O(n).*

---

## 11. Mathematical Foundation

### 11.1 The amortized O(1) argument (with front eviction)
**Claim:** sliding a monotonic deque across `n` elements is **O(n)** total, hence **amortized O(1)** per element. **Aggregate proof:** each index is `append`ed **exactly once** (one push per loop iteration) → `n` appends. An index can be removed in only two ways — popped from the **back** (when a newer, dominating value arrives) or popped from the **front** (when it expires) — and once removed it never returns. Therefore total removals `≤ n`. The two `while` loops perform only removals, so summed over all `n` iterations they execute `≤ n` times *in total*. Total work `= n` appends `+ ≤ n` removals `+ O(n)` comparisons `= O(n)`. **Accounting view:** give each element **2 credits** at push — 1 pays for its push, 1 pre-pays its single eventual removal (back *or* front). Every removal is pre-paid, so amortized cost is O(1). (This extends the monotonic-stack proof of Topic 32 §11.1 by a single extra "remove from the front" event per element.)

### 11.2 Correctness — the dominated-element lemma
**Lemma:** if `j < i` and `a[j] ≤ a[i]` (for a max-queue), then `a[j]` is **never** the maximum of any window that contains `i`. **Proof:** any window containing index `j` and ending at or after `i` also contains `i` (windows are contiguous and `j < i`), and `a[i] ≥ a[j]`, so the window's maximum is `≥ a[i] ≥ a[j]` — `a[j]` cannot be the unique max, and we may safely discard it. This justifies popping the back on `≤`. **Front correctness:** the deque is kept in increasing index order, so the front is the **oldest** live candidate; we evict it precisely when its index falls outside `[i−k+1, i]`. Since all remaining elements have larger values **and** valid indices, the front is the true window maximum. ∎

### 11.3 Why the deque is simultaneously sorted two ways
After every push, the deque's **indices increase** front→back (we only ever append the newest index to the back and remove from the ends). Its **values decrease** front→back because the push step removed every back element `≤` the incoming value, so each kept neighbor pair `(x_prev, x_next)` satisfies `a[x_prev] > a[x_next]`. The two orderings coexist because the eviction rule deletes exactly the elements that would violate the value ordering — the surviving subsequence is the **set of left-to-right prefix maxima of the current window read from the right**, which is both index-increasing and value-decreasing. This dual monotonicity is what lets the single front pointer answer the query.

### 11.4 Optimality (the Ω(n) lower bound)
Any algorithm reporting the maximum of each of the `n−k+1` windows must **read every element at least once** (an unread element could change the answer of the window it belongs to), giving an `Ω(n)` lower bound. The monotonic deque matches it at `O(n)`, so it is **asymptotically optimal** for sliding-window extremes — no comparison-based method can do better. (Contrast the heap's O(n log k): the extra `log k` is the price of a structure that *also* supports arbitrary deletion, which the window problem doesn't need.)

---

## 12. Problem-Solving Framework

```
STEP 1 — IS THIS A SLIDING-WINDOW EXTREME (OR A WINDOWED DP/SUM)?
   "max/min of every window of size k", "best dp over the last k",
   "first element in window satisfying P", "bounded-length subarray sum" → MONOTONIC QUEUE.
   (Nearest greater/smaller per element → monotonic STACK, Topic 32.
    k-th/median in a window → heaps/BST. Arbitrary static range → segment tree.)

STEP 2 — MAX OR MIN?  →  PICK THE DEQUE DIRECTION
   window MAX → DECREASING deque (pop back while a[back] ≤ x).
   window MIN → INCREASING deque (pop back while a[back] ≥ x).

STEP 3 — RUN THE THREE OPERATIONS EACH STEP
   (a) push i: pop dominated values off the BACK, then append i.
   (b) expire: popleft while dq[0] is outside [i-k+1, i].
   (c) query: read a[dq[0]] (only after i ≥ k-1).

STEP 4 — STORE INDICES; CHOOSE `<` vs `≤`
   indices enable the expiry test; `≤`/`≥` keep the deque shortest (ties dropped).

STEP 5 — VERIFY & EDGE-CASE
   k=1, k≥n, all-equal, negatives, expiry off-by-one, first-full-window guard.
   Confirm O(n): enter once, leave once.
```

---

## 13. Practice Problems

### Easy
1. **Sliding Window Maximum (small k).** *Why here:* the base template. *Key insight:* decreasing deque of indices; front = max; evict expired front.
2. **First Negative Number in Every Window.** *Why here:* a lighter monotonic-queue / index-queue variant. *Key insight:* keep indices of negatives; front is the earliest still in the window.
3. **Moving Average from Data Stream (contrast).** *Why here:* a plain window without an extreme. *Key insight:* highlights when you *don't* need monotonicity.
4. **Maximum of all subarrays of size k (same as #1).** *Why here:* reinforce the eviction logic. *Key insight:* answer emitted only once a full window exists.

### Medium
5. **Sliding Window Minimum.** *Why here:* the mirror of the max. *Key insight:* flip the back-pop comparison to `≥`.
6. **Longest Continuous Subarray With Abs Diff ≤ Limit.** *Why here:* run a max-queue **and** a min-queue together. *Key insight:* shrink the window while `max − min > limit`.
7. **Jump Game VI.** *Why here:* DP over a fixed-width window. *Key insight:* `dp[i] = nums[i] + max(dp[i−k..i−1])` via a max-queue → O(n).
8. **Max Value of Equation.** *Why here:* transform then slide. *Key insight:* maximize `y_j − x_j` over `x_i − x_j ≤ k` with a max-queue, add `y_i + x_i`.
9. **Sum of Subarray Ranges.** *Why here:* combine max and min contributions. *Key insight:* total = Σ(max contributions) − Σ(min contributions) via monotonic structures.

### Hard
10. **Constrained Subsequence Sum.** *Why here:* DP with a "skip" option over a window. *Key insight:* `dp[i] = nums[i] + max(0, max dp in [i−k, i−1])`; slide a max-queue → O(n).
11. **Shortest Subarray with Sum at Least K.** *Why here:* prefix-sum monotonic deque (negatives allowed). *Key insight:* keep prefix sums **increasing**; pop the front while `pre[i] − pre[front] ≥ K`.
12. **Constrained / bounded knapsack via monotonic queue.** *Why here:* the monotonic-queue optimization of grouped DP. *Key insight:* within each residue class, the transition is a windowed max — slide a deque.
13. **Maximum Number of Robots Within Budget.** *Why here:* sliding window + window max of running costs. *Key insight:* expand right, track the window's max charge time with a max-queue, shrink when over budget.

**Difficulty progression:** Easy = the base window-max template and its expiry logic → Medium = window-min, dual max+min for ranges, transform-then-slide, and the first windowed-DP speedups → Hard = DP with skip options, prefix-sum deques for signed sums, and the monotonic-queue knapsack optimization.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **Monotonic queue = a deque kept sorted** so the window **max/min is at the front** in O(1).
- **Max → decreasing deque** (pop back while `≤ x`); **min → increasing** (pop back while `≥ x`).
- **Evict the front** when its **index** leaves the window; **push** to the back after pruning.
- **Store indices** (to test expiry). Emit the answer only after the **first full window** (`i ≥ k−1`).
- O(n) because each index **enters once, leaves once** (back-pop or front-evict).

### ⏳ 5-Minute Revision
- **Three ops per step:** (1) pop dominated off the **back**, (2) `popleft` expired **front**, (3) read `a[dq[0]]`.
- **Why a deque, not a stack:** the window's left edge advances, so we must drop **stale front** elements — a monotonic stack only uses one end.
- **Dominated lemma:** a smaller, older value can never be the max again once a bigger, newer one arrives → delete it forever (this is what makes it linear).
- **DP speedup:** `dp[i] = a[i] + max/min(dp[j], j∈[i−k,i−1])` → slide a monotonic queue over `dp` → **O(n)** (Jump Game VI, Constrained Subsequence Sum).
- **Signed-sum subarrays:** increasing **deque over prefix sums** (two pointers fail with negatives).
- **vs heap:** deque O(n) (single extreme) vs heap O(n log k) (supports deletes, k-th, median).
- **vs monotonic stack (32):** window aggregate vs nearest greater/smaller.
- **Traps:** values-not-indices, missing front eviction, expiry off-by-one, `pop(0)` on a list, emitting before the first full window.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Max of every window of size k" | **decreasing** deque of indices; front = max; O(n). |
| "Min of every window" | **increasing** deque (pop back on `≥`). |
| "Beat the heap's O(n log k)" | monotonic deque keeps only live candidates → **O(n)**. |
| "DP transition over the last k" | slide a **max/min queue over `dp`** → O(n). |
| "Shortest/longest subarray, sum ≥/≤ K, negatives" | **increasing deque over prefix sums**. |
| "Window range (max − min)" | run a **max-queue and a min-queue** together. |
| "k-th largest / median in a window" | **two heaps / balanced BST**, not a deque. |
| "Why a deque, not a stack?" | need to **evict the expired front** as the window slides. |
| "Why indices?" | to test **expiry** (position, not value). |
| "Why O(n)?" | each index **enters once, leaves once** → amortized O(1). |

**Golden rules:**
1. **Max → decreasing deque; min → increasing deque** (pop the back on `≤` / `≥`).
2. **Evict the front by index** when it leaves the window; **read the front** as the answer.
3. **Store indices**, and emit only after the **first full window**.
4. Each index **enters once and leaves once** ⇒ **O(n)**, optimal (matches the Ω(n) bound).
5. It's the **monotonic stack's sibling** (both ends) and the **O(n) upgrade** of heap-based window extremes; it also turns windowed **DP** from O(n·k) into O(n).

---

*End of Topic 33 — Monotonic Queue. Type `CONTINUE` for Topic 34 — Advanced Graph Algorithms: strongly connected components (Kosaraju & Tarjan), bridges and articulation points via low-link values, and maximum flow / minimum cut (Ford–Fulkerson, Edmonds–Karp, Dinic).*
