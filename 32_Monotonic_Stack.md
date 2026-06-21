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
| 29–31 | Sliding Window · Two Pointers · Binary Search | ✅ done |
| **32** | **Monotonic Stack** | ✅ **this file** |
| 33 | Monotonic Queue | ⬜ next (type `CONTINUE`) |
| 34–37 | … (Advanced Graph Algorithms → Mathematical Algorithms) | ⬜ |

---

# Topic 32 — Monotonic Stack

> **A stack you keep in sorted order so that every "who's the next bigger/smaller element?" question becomes O(n).** The brute force for *next greater element*, *largest rectangle in a histogram*, or *stock span* is a nested loop — O(n²). A monotonic stack pushes each index once and pops it once, paying **amortized O(1)** per element, because the moment an element gets popped you've *found its answer*. The whole skill is choosing the **direction** (increasing vs decreasing) and deciding whether you record the answer **when you pop** or **when you push**. Master four problems — Next Greater Element, Daily Temperatures, Largest Rectangle in Histogram, Trapping Rain Water — and you own the pattern.

---

## 1. What Is It?

### Formal definition
A **monotonic stack** is an ordinary LIFO stack with one added **invariant**: the values it holds are always **monotonic** — either entirely **non-increasing** or entirely **non-decreasing** from bottom to top. To preserve that invariant, before pushing a new element you **pop every element that would violate it**. Because each element is pushed once and popped at most once, processing an array of `n` elements costs **O(n)** total.

### Intuition
Imagine you're scanning left to right and, for each element, you want to know **the next element bigger than it** (the "next greater element", NGE). A monotonic-*decreasing* stack holds the indices of elements **still waiting** for their answer. When a new, larger value arrives, it is the answer for everyone smaller than it sitting on top of the stack — so you **pop them and resolve them**, then push the newcomer to wait for *its* answer. Elements that never get popped simply have no greater element to their right. The stack is exactly the set of "unanswered, and still in the running" candidates, kept in order.

### Real-world analogy
- **A "next taller building" lookout.** Standing on each rooftop, you look right for the first building taller than yours. Shorter buildings behind a tall one are blocked — once a tall building appears, every shorter pending building is resolved.
- **A stack of plates by size.** You only keep plates in decreasing size; a bigger plate arriving forces you to clear the smaller ones off the top first.
- **Stock span.** "How many consecutive days up to today had a price ≤ today's?" — a monotonic stack of previous higher-or-equal prices answers it in one pass.
- **Spectators standing up.** A person can see the stage only if no taller person stands between them and it — a "previous greater element" question.

### Why it exists
1. **Collapse O(n²) into O(n).** Every "nearest greater/smaller to the left/right" query, naively a nested scan, becomes a single amortized-linear pass.
2. **It's the engine behind histogram/area problems.** Largest Rectangle in Histogram and Maximal Rectangle reduce to *previous-smaller* and *next-smaller* boundaries — both monotonic-stack computations.
3. **It generalizes a stack's "matching" power.** Just as a plain stack matches brackets (Topic 07), a monotonic stack matches each element with the structural neighbor it's "waiting for".
4. **It's a top-tier interview pattern** with a tight family of templates: once you read the cue ("next/previous greater/smaller", "span", "rectangle"), the solution is mechanical.

---

## 2. Core Theory

### 2.1 The invariant and why one pass suffices
A monotonic stack maintains, at all times, that its contents are sorted (one direction). Each incoming element triggers a **while-pop loop** that removes violating elements, then a single push. The key accounting fact: an element is **pushed exactly once** and **popped at most once**, so across the whole array the total number of push/pop operations is `≤ 2n` → **O(n)** (amortized O(1) per element — §11.1). The inner `while` looks nested but is not: it's bounded by total pops, not by `n` per iteration.

### 2.2 The two directions (this is the whole decision)

| Stack you keep | What gets popped when `x` arrives | What `x` answers for the popped elements |
|---|---|---|
| **Decreasing** (top is smallest) | everything `< x` (or `≤ x`) | `x` is their **Next Greater Element** |
| **Increasing** (top is largest) | everything `> x` (or `≥ x`) | `x` is their **Next Smaller Element** |

> Mnemonic: a **decreasing** stack finds **greater** elements; an **increasing** stack finds **smaller** elements. (They feel backwards until you see why: a decreasing stack only *breaks* when something bigger shows up.)

### 2.3 The four questions and their templates
There are four "nearest" queries; all are one monotonic stack with a direction + scan-direction choice:

| Query | Scan | Stack | Resolve on |
|---|---|---|---|
| **Next Greater** (to the right) | left → right | decreasing | pop |
| **Next Smaller** (to the right) | left → right | increasing | pop |
| **Previous Greater** (to the left) | left → right | decreasing | the element left **on top** after popping |
| **Previous Smaller** (to the left) | left → right | increasing | the element left **on top** after popping |

**Crucial duality:** with a single left-to-right pass over a *decreasing* stack, when you pop element `i` because `x` arrived, `x` is `i`'s **next greater to the right** *and* the element that remains under `i` (its predecessor on the stack) is `i`'s **previous greater to the left**. One pass, two answers.

### 2.4 Strict vs non-strict (the `<` vs `≤` decision)
Whether you pop on `<` or `≤` controls how **equal values** are treated, which matters for problems where duplicates exist:
- Pop on **strictly less** (`stack_top < x`) → equal elements **stay** on the stack (you treat a later equal value as *not* "greater").
- Pop on **less-or-equal** (`stack_top ≤ x`) → equal elements get popped (a later equal value counts as a boundary).

Getting this right is the difference between counting an equal-height bar as part of a rectangle or as its boundary. **Pick the convention the problem demands and be consistent.**

### 2.5 Store indices, not values
Almost always **push indices**, not raw values. Indices let you (a) recover the value via `arr[i]`, and (b) compute **distances/widths** (`j - i`), which is what area, span, and "how many days" problems need. Storing values throws away the positional information those problems require.

### 2.6 The sentinel trick (avoid post-loop cleanup)
For histogram-style problems, elements left on the stack at the end still need resolving (they have no "next smaller" to the right). Two clean ways:
- **Append a sentinel** (e.g., a `0` height, or `+∞`/`−∞`) that forces every remaining element to pop.
- **Prepend a sentinel** to give every element a guaranteed left boundary.

A sentinel removes the special-case "drain the stack" code after the main loop — the loop handles everything uniformly.

---

## 3. Visual Understanding

### 3.1 Next Greater Element — `[2, 1, 2, 4, 3]`, decreasing stack of indices
```
i=0 val=2: stack empty → push 0.            stack(idx)=[0]      vals=[2]
i=1 val=1: 1<2, no pop → push 1.            stack=[0,1]         vals=[2,1]
i=2 val=2: 2>1 pop 1(ans=2); 2==2 no pop →  push 2. ans[1]=2    stack=[0,2] vals=[2,2]
i=3 val=4: 4>2 pop 2(ans=4); 4>2 pop 0(ans=4) → push 3.         ans[2]=4, ans[0]=4
i=4 val=3: 3<4, no pop → push 4.            stack=[3,4]         vals=[4,3]
end: indices 3,4 unresolved → ans = -1.     ans[3]=-1, ans[4]=-1
NGE = [4, 2, 4, -1, -1]
```

### 3.2 Why it's linear (the popping amortization)
```
each index is PUSHED once  ───────────────────────────► n pushes
each index is POPPED at most once ─────────────────────► ≤ n pops
the inner `while` pops are "paid for" by the one-time push
total stack operations ≤ 2n  ⇒  O(n)   (NOT O(n²) despite the nested look)
```

### 3.3 Largest Rectangle in Histogram — `heights = [2, 1, 5, 6, 2, 3]`
```
For each bar, the rectangle that uses it as the SHORTEST bar extends:
  left  until a bar strictly shorter (previous smaller)
  right until a bar strictly shorter (next smaller)
width = right_boundary - left_boundary - 1 ;  area = height * width

bar 5 (idx2): left stops at idx1(=1), right stops at idx4(=2)
              width = 4 - 1 - 1 = 2 ; area = 5*2 = 10
bar 6 (idx3): width 1 ; area 6
bar 5&6 region gives MAX area = 10
```

### 3.4 The "decreasing stack breaks on bigger" picture
```
decreasing stack (top = smallest):
   bottom [ 9   6   4   2 ] top
   incoming x = 5:
       pop 2 (5 is its NGE), pop 4 (5 is its NGE), 6 ≥ 5 stop
   → [ 9   6   5 ]   (invariant restored)
the popped elements are EXACTLY those whose next-greater is x
```

---

## 4. Python Implementation

### 4.1 Beginner — the four nearest-element templates

```python
# NEXT GREATER ELEMENT to the right (decreasing stack of indices)
def next_greater_right(arr):
    n = len(arr)
    ans = [-1] * n
    stack = []                                   # indices, values DECREASING bottom→top
    for i in range(n):
        while stack and arr[stack[-1]] < arr[i]:  # x bigger than top → top's NGE is x
            ans[stack.pop()] = arr[i]
        stack.append(i)
    return ans                                    # leftover indices keep -1

# NEXT SMALLER ELEMENT to the right (increasing stack)
def next_smaller_right(arr):
    n = len(arr)
    ans = [-1] * n
    stack = []                                    # values INCREASING bottom→top
    for i in range(n):
        while stack and arr[stack[-1]] > arr[i]:
            ans[stack.pop()] = arr[i]
        stack.append(i)
    return ans

# PREVIOUS GREATER ELEMENT to the left (answer = what remains on top)
def previous_greater_left(arr):
    n = len(arr)
    ans = [-1] * n
    stack = []                                    # decreasing
    for i in range(n):
        while stack and arr[stack[-1]] <= arr[i]:  # pop ≤ so top is strictly greater
            stack.pop()
        ans[i] = arr[stack[-1]] if stack else -1   # nearest strictly-greater on the left
        stack.append(i)
    return ans

# PREVIOUS SMALLER ELEMENT to the left
def previous_smaller_left(arr):
    n = len(arr)
    ans = [-1] * n
    stack = []                                    # increasing
    for i in range(n):
        while stack and arr[stack[-1]] >= arr[i]:
            stack.pop()
        ans[i] = arr[stack[-1]] if stack else -1
        stack.append(i)
    return ans
```

### 4.2 Interview — the classics

```python
# DAILY TEMPERATURES — days until a warmer temperature (distance, so store indices)
def daily_temperatures(temps):
    n = len(temps)
    ans = [0] * n
    stack = []                                    # decreasing temperatures
    for i, t in enumerate(temps):
        while stack and temps[stack[-1]] < t:
            j = stack.pop()
            ans[j] = i - j                        # number of days waited
        stack.append(i)
    return ans

# NEXT GREATER ELEMENT II — circular array (go around twice with modulo)
def next_greater_circular(nums):
    n = len(nums)
    ans = [-1] * n
    stack = []                                    # indices, decreasing values
    for k in range(2 * n):                        # two passes simulate the wrap-around
        i = k % n
        while stack and nums[stack[-1]] < nums[i]:
            ans[stack.pop()] = nums[i]
        if k < n:                                 # only PUSH during the first pass
            stack.append(i)
    return ans

# STOCK SPAN — consecutive previous days with price ≤ today's
def stock_span(prices):
    spans, stack = [], []                         # stack holds (price, span); decreasing prices
    for p in prices:
        span = 1
        while stack and stack[-1][0] <= p:        # absorb all ≤ p days
            span += stack.pop()[1]
        stack.append((p, span))
        spans.append(span)
    return spans
```

### 4.3 Optimized — the two area workhorses

```python
# LARGEST RECTANGLE IN HISTOGRAM — increasing stack + sentinel, O(n)
def largest_rectangle(heights):
    stack = []                                    # indices, increasing heights
    best = 0
    heights = heights + [0]                        # sentinel forces a full drain
    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] > h:    # h is the next-smaller for the top
            top = stack.pop()
            height = heights[top]
            # width spans from just-after the new left boundary to just-before i
            width = i if not stack else i - stack[-1] - 1
            best = max(best, height * width)
        stack.append(i)
    return best

# TRAPPING RAIN WATER — decreasing stack; water fills between walls layer by layer
def trap_rain_water(height):
    stack, water = [], 0                           # indices, decreasing heights
    for i, h in enumerate(height):
        while stack and height[stack[-1]] < h:
            bottom = stack.pop()                   # the floor of a basin
            if not stack:
                break                              # no left wall → nothing trapped
            left = stack[-1]
            width = i - left - 1
            bounded = min(height[left], h) - height[bottom]
            water += width * bounded               # add this horizontal layer
        stack.append(i)
    return water
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| Use a plain `list` as the stack | `append` / `pop()` are **O(1) amortized**; no need for `deque` here |
| **Store indices**, not values ⚠️ | needed for widths/distances (`i - j`) and to look up `arr[i]` |
| `<` vs `≤` controls **duplicates** ⚠️ | strict keeps equals; non-strict pops them — match the problem |
| Forgetting to **resolve leftovers** ⚠️ | elements left on the stack have no boundary → set default (`-1`/`0`) or use a **sentinel** |
| **Circular** array | iterate `2*n` with `% n`, but **push only in the first pass** |
| Decreasing finds **greater**, increasing finds **smaller** | counterintuitive — re-derive from "the stack breaks on the opposite" |
| Histogram width math | `i - stack[-1] - 1` after popping (or `i` if the stack emptied) |
| `stack[-1]` on empty | always guard `while stack and …` / `if stack` |

---

## 5. Complexity Analysis

| Problem | Time | Space | Pattern |
|---|---|---|---|
| Next/Previous Greater/Smaller | **O(n)** | O(n) | one monotonic pass |
| Daily Temperatures | **O(n)** | O(n) | decreasing stack of indices |
| Next Greater Element II (circular) | **O(n)** | O(n) | `2n` pass, push once |
| Stock Span | **O(n)** | O(n) | decreasing stack with merged spans |
| Largest Rectangle in Histogram | **O(n)** | O(n) | increasing stack + sentinel |
| Trapping Rain Water (stack) | **O(n)** | O(n) | decreasing stack, layered fill |
| Maximal Rectangle (m×n grid) | **O(m·n)** | O(n) | histogram per row |
| Brute force (for contrast) | O(n²) | O(1) | nested scan |

**Why O(n) despite the nested `while`:** the inner loop only ever pops, and each index can be popped **at most once** over the entire run (after which it's gone). So the total pop count across all iterations is `≤ n`, and total pushes `= n`; the work is `O(pushes + pops) = O(n)`. This is a textbook **amortized** argument (§11.1) — per-element cost is O(1) *on average over the sequence*, even though a single step may pop many elements.

**Space** is O(n) for the stack in the worst case (a strictly monotonic input never pops until the end — e.g., a sorted array fills the stack completely).

---

## 6. Dry Runs

### 6.1 Daily Temperatures — `[73, 74, 75, 71, 69, 72, 76, 73]`
```
i=0 t=73: push 0                                  stack=[0]
i=1 t=74: 74>73 pop0 ans[0]=1; push 1             stack=[1]   ans=[1,..]
i=2 t=75: 75>74 pop1 ans[1]=1; push 2             stack=[2]   ans=[1,1,..]
i=3 t=71: 71<75 push 3                            stack=[2,3]
i=4 t=69: 69<71 push 4                            stack=[2,3,4]
i=5 t=72: 72>69 pop4 ans[4]=1; 72>71 pop3 ans[3]=2; 72<75 push 5
i=6 t=76: 76>72 pop5 ans[5]=1; 76>75 pop2 ans[2]=4; push 6
i=7 t=73: 73<76 push 7
end: indices 6,7 unresolved → ans=0
ans = [1, 1, 4, 2, 1, 1, 0, 0]
```

### 6.2 Largest Rectangle — `heights = [2, 1, 5, 6, 2, 3]` (+ sentinel 0)
```
push 0(h2)
i=1 h1 < 2 → pop0: width=1, area=2*1=2 ; push 1            best=2
push 2(h5); push 3(h6)
i=4 h2 < 6 → pop3: width=4-2-1=1, area=6 ; best=6
       h2 < 5 → pop2: width=4-1-1=2, area=10 ; best=10
       h2 > 1 → push 4
push 5(h3)
i=6 sentinel 0 < 3 → pop5: width=6-4-1=1, area=3
                   0 < 2 → pop4: width=6-1-1=4, area=8
                   0 < 1 → pop1: width=6, area=6
MAX area = 10  (the 5,6 pair spanning width 2)
```

### 6.3 Trapping Rain Water — `[4, 2, 0, 3, 2, 5]`
```
i=0 push0(4)
i=1 2<4 push1(2)
i=2 0<2 push2(0)
i=3 3>0 pop2(bottom0), left=1, width=3-1-1=1, bounded=min(2,3)-0=2 → +2
       3>2 pop1(bottom2), left=0, width=3-0-1=2, bounded=min(4,3)-2=1 → +2  (total 4)
       3<4 push3(3)
i=4 2<3 push4(2)
i=5 5>2 pop4(bottom2), left=3, width=1, bounded=min(3,5)-2=1 → +1
       5>3 pop3(bottom3), left=0, width=5-0-1=4, bounded=min(4,5)-3=1 → +4  (total 9)
trapped water = 9
```

---

## 7. Patterns Recognition

### 7.1 The monotonic-stack signals

| Pattern | Trigger / clue | Direction |
|---|---|---|
| **Next/previous greater** | "next warmer/taller", "first element to the right that is larger" | decreasing |
| **Next/previous smaller** | "first element smaller than", left/right boundary of a value | increasing |
| **Span / streak** | "consecutive days ≤ today", "stock span", "how long until…" | decreasing |
| **Histogram / rectangle** | "largest rectangle", "maximal rectangle in a binary matrix" | increasing + sentinel |
| **Trapping / containers** | "trap rain water" (stack variant), water between bars | decreasing |
| **Remove to make smallest/largest** | "remove k digits", "smallest subsequence", lexicographic with a stack | depends on goal |
| **Circular nearest greater** | array "wraps around" | `2n` pass, push once |

### 7.2 Keywords & hidden clues
- "**next greater / next warmer / first taller to the right**" → **decreasing** stack, resolve on pop.
- "**previous greater / can see the stage / nearest larger to the left**" → **decreasing** stack, answer = top after popping.
- "**next/previous smaller**", "**boundaries where the value is the minimum**" → **increasing** stack.
- "**largest rectangle / maximal rectangle / skyline area**" → histogram via increasing stack (per-row for a grid).
- "**span / consecutive / streak ending here**" → monotonic stack with merged counts.
- "**remove k**, **smallest/largest subsequence keeping order**" → greedy monotonic stack (pop while the top is worse and you still have budget).
- *Anti-signal:* you need the **max/min of a sliding window** (not "next greater") → that's a **monotonic *queue*** (Topic 33), not a stack.

### 7.3 The golden monotonic-stack rules
> **Pick the direction from the question, push indices, resolve on the right event.** *Next greater/smaller* resolves elements **as they're popped** (the arriving value is their answer); *previous greater/smaller* reads the **element still on top after popping**. A **decreasing** stack answers "greater" queries; an **increasing** stack answers "smaller" queries. Use a **sentinel** to drain leftovers and tune `<` vs `≤` for duplicates. It's O(n) because each index is pushed and popped once.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Next Greater Element I & II** — base pattern; II adds the circular `2n` pass.
- **Daily Temperatures** — next-greater reframed as a distance (store indices).
- **Largest Rectangle in Histogram** — the canonical increasing-stack area problem.
- **Maximal Rectangle** — build a histogram per row, apply the histogram solver.
- **Trapping Rain Water** — both the two-pointer (Topic 30) and the monotonic-stack solutions.
- **Remove K Digits / Remove Duplicate Letters / Smallest Subsequence** — greedy monotonic stack for lexicographic optimization.
- **Sum of Subarray Minimums** — contribution counting via previous/next smaller boundaries.

### 8.2 Follow-up questions to anticipate
- "Why is this **O(n)** and not O(n²)?" → each index pushed once, popped at most once; amortized O(1).
- "How do you handle **duplicates**?" → choose `<` vs `≤` for the pop test; explain which boundary equals belong to.
- "Make it **circular**." → iterate `2n` times with `% n`, push only in the first half.
- "Do it **without the post-loop drain**." → append a `0`/`±∞` sentinel.
- "Why **indices** not values?" → to compute widths/distances and recover values.
- "Compare to the **two-pointer** trap-water solution." → both O(n); stack fills basins in horizontal layers, two-pointer tracks running left/right maxima.

### 8.3 Edge cases to handle proactively
- **Empty array** / single element (answer is the default `-1`/`0`).
- **Strictly increasing** input (NGE all to the right; stack drains only at the end) and **strictly decreasing** (NGE all `-1`; stack fills fully → O(n) space).
- **All equal** values (the `<` vs `≤` choice decides everything).
- **Histogram with zero-height bars** (natural boundaries) and a **single tall bar**.
- **Circular wrap** producing an answer that's "behind" the start.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using O(n²) nested loops for "next greater" | one monotonic pass → O(n) |
| Picking the **wrong direction** | decreasing→greater, increasing→smaller; re-derive from "breaks on the opposite" |
| Storing **values** when you need widths | store **indices** |
| Wrong `<` vs `≤` for duplicates | pick the convention that puts equals on the correct side |
| Forgetting **leftover** elements on the stack | default answer or **sentinel** |
| Circular: pushing during **both** passes | push only in the first `n` iterations |
| Histogram width off-by-one | `i - stack[-1] - 1` (or `i` when the stack empties) |
| Reaching into an **empty** stack | guard with `while stack` / `if stack` |

### 8.5 Phrases that score points
- "This is a **next-greater** query, so I'll keep a **decreasing** monotonic stack of indices and resolve each element the moment a larger value pops it — O(n)."
- "For the histogram I keep an **increasing** stack; the bar being popped uses the new index and the element under it as its right/left boundaries, and I append a **zero sentinel** to drain the stack."
- "Each index is pushed once and popped once, so despite the inner `while` it's **amortized O(1)** per element."
- "I'll store **indices** because the answer is a **width** (`j − i`), not just the neighboring value."

---

## 9. Variations (Beyond the Basic Pattern)

### 9.1 Next/previous greater & smaller (the four cores)
The base family. One left-to-right pass over a decreasing stack yields both *next-greater-right* (on pop) and *previous-greater-left* (the remaining top); the increasing-stack mirror yields the "smaller" pair.

### 9.2 Distance / span variants
Daily Temperatures and Stock Span store **indices or counts** so the answer is a gap or streak length rather than a value. Spans can be **merged** as you pop (stock span sums the popped spans).

### 9.3 Histogram & rectangle family
Largest Rectangle in Histogram (increasing stack), and **Maximal Rectangle** in a binary matrix (run the histogram solver on the cumulative heights of each row). Both hinge on previous-smaller/next-smaller boundaries.

### 9.4 Contribution counting (Sum of Subarray Minimums/Maximums)
For each element, count how many subarrays it is the minimum (or maximum) of, using **previous-smaller** and **next-smaller** boundaries: `count = (i − prev_smaller) × (next_smaller − i)`. Multiply by the value and sum — a classic monotonic-stack-meets-combinatorics trick.

### 9.5 Greedy lexicographic stack
**Remove K Digits**, **Remove Duplicate Letters**, **Smallest Subsequence of Distinct Characters**, **132 Pattern**: maintain a monotonic stack and pop the top while it's "worse" than the incoming character and you still have removal budget (or the popped char appears later). This builds the lexicographically optimal result greedily.

### 9.6 Monotonic stack in 2D / on trees
The histogram-per-row idea extends to **skyline** and grid problems; on a tree, the **"previous greater ancestor"** style query can be answered with a monotonic stack along a DFS path.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Next/previous greater or smaller | monotonic stack (direction by query) |
| Max/min over a **sliding window** | monotonic **queue** (Topic 33) |
| Area under a histogram | increasing stack + sentinel |
| Water trapped between bars | decreasing stack **or** two pointers (Topic 30) |
| Lexicographically smallest result | greedy monotonic stack with a removal budget |
| Count subarrays where x is the min | previous/next-smaller boundaries + product |

---

## 10. Connections

```
MONOTONIC STACK (Topic 32) ── a stack kept sorted; nearest-greater/smaller in O(n) ──┐
   │                                                                                  │
   ├── IS a Stack (07) with an invariant; matching power like bracket matching        │
   │                                                                                  │
   ├── amortized O(1) per element = the Big-O (01) accounting / push-once-pop-once    │
   │                                                                                  │
   ├── replaces a nested loop, like Two Pointers (30) & Sliding Window (29)           │
   │                                                                                  │
   ├── sibling: MONOTONIC QUEUE (33) → sliding-window max/min (deque, Topic 09)       │
   │                                                                                  │
   └── feeds Histogram/area DP & contribution counting (Dynamic Programming 24)
```

**Mantra:** *Keep the stack sorted so the element being popped has just met its answer. Decreasing → next/previous greater; increasing → next/previous smaller. Push indices, drain with a sentinel, tune `<`/`≤` for ties. Pushed once, popped once ⇒ O(n).*

---

## 11. Mathematical Foundation

### 11.1 The amortized O(1) argument (accounting / aggregate method)
**Claim:** processing `n` elements with a monotonic stack costs **O(n)** total, i.e., **amortized O(1)** per element. **Aggregate proof:** count operations. Each element is `append`ed to the stack **exactly once** over the entire run (one push per loop iteration) → `n` pushes. Each element can be `pop`ped **at most once**, because once removed it never returns → `≤ n` pops. The inner `while` performs only pops, so summed over all iterations the inner loop runs `≤ n` times *in total* (not per element). Total work = `n` pushes + `≤ n` pops + `n` constant-time comparisons = `O(n)`. **Accounting view:** charge each element **2 credits** at push time — 1 to pay for the push, 1 saved to pre-pay its eventual pop. Every pop is then "already paid for", so no operation costs more than its stored credit → amortized O(1). (Same machinery as the dynamic-array append proof in Topic 01 §9.1.)

### 11.2 Correctness of next-greater (the monotonic invariant)
**Invariant:** at the start of each iteration, the stack holds indices whose values are **strictly decreasing** bottom→top, and these are exactly the elements **to the left of `i`** that have **not yet** found a greater element to their right. **Maintenance:** when `arr[i]` arrives, every stack element with a smaller value cannot be the answer for any future element smaller than `arr[i]` *and* has now found its own next-greater (`arr[i]` itself, since nothing between them was larger — they'd have been popped earlier). Popping them resolves them correctly; pushing `i` preserves the decreasing order. **Termination:** elements never popped have no greater element to the right (every later value was ≤ them or got blocked by something larger that's still pending), so their answer is the default. Hence each element receives its correct next-greater value. ∎

### 11.3 Why the histogram boundaries are previous/next smaller
A maximal rectangle whose **height equals bar `i`** must stop horizontally exactly where a **shorter** bar appears on each side (a taller-or-equal bar could only extend it, not bound it). Thus its left edge is just **after the previous strictly-smaller bar** and its right edge just **before the next strictly-smaller bar**: `width = (next_smaller(i) − 1) − (prev_smaller(i) + 1) + 1 = next_smaller(i) − prev_smaller(i) − 1`. The increasing stack computes both boundaries in one pass — when bar `i` is popped by a shorter bar `j`, `j` is its next-smaller and the element beneath it on the stack is its previous-smaller. Taking `max(arr[i] × width)` over all bars gives the answer; the lower bound `Ω(n)` (every bar must be inspected) confirms the linear solution is optimal.

### 11.4 Contribution counting identity (subarray minimums)
For element `arr[i]`, the number of subarrays in which it is the **minimum** is `L × R`, where `L = i − prev_smaller(i)` is the count of choices for the left endpoint and `R = next_smaller(i) − i` the count for the right endpoint (using strict on one side and non-strict on the other to avoid double-counting equal minimums). Then `Σ_subarrays min = Σ_i arr[i] · L_i · R_i`. This converts an `O(n²)`-or-worse enumeration into an `O(n)` monotonic-stack computation — a direct application of the multiplication principle from combinatorics (Topic 37 §11).

---

## 12. Problem-Solving Framework

```
STEP 1 — IS THIS A "NEAREST GREATER/SMALLER" QUESTION?
   "next/previous warmer/taller/larger/smaller", "span/streak",
   "largest rectangle", "trap water", "remove k to optimize" → MONOTONIC STACK.
   (If it's "max/min of a sliding window" → MONOTONIC QUEUE, Topic 33.)

STEP 2 — CHOOSE DIRECTION
   greater queries → DECREASING stack ; smaller queries → INCREASING stack.
   (Re-derive: the stack "breaks" only on the opposite relation.)

STEP 3 — DECIDE WHEN YOU RECORD THE ANSWER
   next-greater/smaller  → resolve on POP (arriving value answers the popped one).
   previous-greater/smaller → answer = element left ON TOP after popping.

STEP 4 — PICK CONVENTIONS
   store INDICES (for widths/distances); choose `<` vs `≤` for duplicates;
   add a SENTINEL (0 / ±∞) to drain leftovers and avoid post-loop code.

STEP 5 — VERIFY & EDGE-CASE
   empty/single, strictly mono input (O(n) space), all-equal, circular wrap.
   Confirm O(n): pushed once, popped once.
```

---

## 13. Practice Problems

### Easy
1. **Next Greater Element I.** *Why here:* the base template. *Key insight:* decreasing stack of indices; resolve on pop; map results back.
2. **Final Prices With a Special Discount (next ≤ element).** *Why here:* next-smaller-or-equal variant. *Key insight:* increasing stack with `≥` pop.
3. **Remove All Adjacent Duplicates in String.** *Why here:* a plain stack as a warm-up for stack-based reduction. *Key insight:* pop on a match with the top.
4. **Baseball Game / Evaluate stack ops.** *Why here:* stack mechanics. *Key insight:* push/pop discipline (foundation for monotonic logic).

### Medium
5. **Daily Temperatures.** *Why here:* next-greater as a **distance**. *Key insight:* store indices; `ans = i − j` on pop.
6. **Next Greater Element II (circular).** *Why here:* the wrap-around trick. *Key insight:* iterate `2n` with `% n`, push only in the first pass.
7. **Online Stock Span.** *Why here:* span with merged counts. *Key insight:* pop `≤` prices and **sum** their spans.
8. **Sum of Subarray Minimums.** *Why here:* contribution counting. *Key insight:* `count = (i − prev_smaller)(next_smaller − i)`; mind strict vs non-strict to avoid double counting.
9. **Remove K Digits / Remove Duplicate Letters.** *Why here:* greedy lexicographic stack. *Key insight:* pop the worse top while you have budget / it reappears later.
10. **132 Pattern.** *Why here:* a clever decreasing stack scanning right-to-left. *Key insight:* maintain the best "third" value (the `2`) via popped maxima.

### Hard
11. **Largest Rectangle in Histogram.** *Why here:* the canonical area problem. *Key insight:* increasing stack + sentinel; width from boundaries.
12. **Maximal Rectangle (binary matrix).** *Why here:* histogram per row. *Key insight:* build cumulative column heights, run the histogram solver each row → O(m·n).
13. **Trapping Rain Water.** *Why here:* layered basin filling. *Key insight:* decreasing stack; on pop, add `width × (min(left,right)−bottom)`.
14. **Maximum of Minimum for Every Window Size.** *Why here:* combines next/previous smaller with bucketing. *Key insight:* each element's "reign width" updates the answer for that window size, then suffix-propagate.

**Difficulty progression:** Easy = plain stack and the base next-greater template → Medium = distances, circular wrap, spans, contribution counting, and greedy lexicographic stacks → Hard = histogram/rectangle areas, water trapping, and window-size aggregation that fuse the monotonic stack with combinatorics.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **Monotonic stack = a stack kept sorted** so "next/previous greater/smaller" is **O(n)**.
- **Decreasing stack → greater** queries; **increasing stack → smaller** queries.
- **Resolve on pop** for *next*; **read the top after popping** for *previous*.
- **Push indices** (for widths/distances); add a **sentinel** to drain leftovers.
- O(n) because each index is **pushed once, popped once** (amortized O(1)).

### ⏳ 5-Minute Revision
- **Four cores:** next-greater (dec, on pop), next-smaller (inc, on pop), previous-greater (dec, top after pop), previous-smaller (inc, top after pop). One dec pass gives next-greater-right **and** previous-greater-left together.
- **Histogram:** increasing stack; on pop, `width = i − stack[-1] − 1` (or `i` if empty), `area = h × width`; append a `0` sentinel.
- **Trap water:** decreasing stack; on pop a `bottom`, add `width × (min(left,right) − height[bottom])`.
- **Circular:** loop `2n` with `% n`, **push only in the first pass**.
- **Duplicates:** `<` keeps equals, `≤` pops them — choose per problem.
- **Contribution counting:** `(i − prev_smaller)(next_smaller − i)` subarrays have `x` as min.
- **vs Monotonic Queue (33):** stack = nearest greater/smaller; queue = sliding-window max/min.
- **Traps:** wrong direction; storing values not indices; leftover elements; off-by-one widths; empty-stack access.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Next greater/warmer/taller" | **decreasing** stack of indices, resolve on **pop**. |
| "Next smaller / first below" | **increasing** stack, resolve on **pop**. |
| "Previous greater/smaller" | same stack; answer = **top after popping**. |
| "How many days until…" (distance) | store **indices**; `ans = i − j`. |
| "Stock span / streak" | decreasing stack, **sum** popped spans. |
| "Largest / maximal rectangle" | **increasing** stack + **sentinel**; width from boundaries. |
| "Trap rain water" | **decreasing** stack, layered fill (or two pointers). |
| "Remove k / smallest subsequence" | **greedy** monotonic stack with a removal budget. |
| "Circular array" | `2n` pass, `% n`, push once. |
| "Why O(n)?" | pushed once, popped once → amortized O(1). |

**Golden rules:**
1. **Decreasing → greater, increasing → smaller** (the stack breaks on the opposite relation).
2. **Resolve on pop** for *next*; **read the surviving top** for *previous*.
3. **Push indices**, add a **sentinel**, tune `<`/`≤` for duplicates.
4. Each index is **pushed once, popped once** ⇒ **O(n)** despite the inner `while`.
5. Sliding-window **max/min** is a **monotonic queue** (Topic 33), not this.

---

*End of Topic 32 — Monotonic Stack. Type `CONTINUE` for Topic 33 — Monotonic Queue: maintaining a deque in sorted order to answer sliding-window maximum/minimum in amortized O(1) per element, and the "max of every window" family.*
