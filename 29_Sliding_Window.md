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
| **29** | **Sliding Window** | ✅ **this file** |
| 30 | Two Pointers | ⬜ next (type `CONTINUE`) |
| 31–37 | … (Binary Search → Mathematical Algorithms) | ⬜ |

---

# Topic 29 — Sliding Window

> **A moving frame over your data that updates as it slides.** When a problem is about **contiguous** subarrays or substrings — "longest/shortest/max/min range satisfying some condition" — a sliding window maintains a range `[left, right]` and **incrementally** adjusts its state as it moves, instead of recomputing each range from scratch. That turns an `O(n·k)` or `O(n²)` brute force into **O(n)**, because each element enters and leaves the window at most once. Master the two flavors — **fixed-size** (add/remove) and **variable-size** (expand/contract) — and the classic substring problems become mechanical.

---

## 1. What Is It?

### Formal definition
The **sliding window** technique solves problems over **contiguous** subarrays/substrings by maintaining a window — a range `[left, right]` — together with some **window state** (a sum, a count, a frequency map, a running max/min) that is **updated incrementally** as the window slides across the input, rather than recomputed from scratch for each range.

### Intuition
Picture a **frame moving across the data**. As the frame's right edge advances, you **add** the element entering; as the left edge advances, you **remove** the element leaving. Because each move only adjusts the state by one element, sliding the window is cheap — and since you never recompute the overlap between consecutive windows, the whole sweep is linear.

### Real-world analogy
- **A moving average** over a data stream — recompute by adding the new value and dropping the oldest.
- **A camera panning across a scene** — a fixed-width view that shifts smoothly.
- **A train of fixed length on a track** — as it moves one tie forward, one car enters the new section and one leaves the old.
- **A highlighter sweeping a line of text**, growing or shrinking to cover exactly the phrase you want.

### Why it exists
1. **Eliminate redundant recomputation.** Brute-forcing every contiguous range is `O(n·k)` (fixed) or `O(n²)` (variable); reusing the previous window's state makes it **O(n)**.
2. **It's the natural fit for "contiguous range" questions** — max sum of size `k`, longest substring without repeats, minimum window containing a target — all are window problems.
3. **The state plugs into other tools.** Window state can be a hash map (Topic 05), a count, or a monotonic deque (Topics 09/33) for max/min — composing cleanly.
4. **It's a top interview pattern**, with a single expand/contract template covering a large family of problems once you internalize it.

---

## 2. Core Theory

### 2.1 Scope: contiguous ranges only
Sliding window applies to **contiguous** subarrays/substrings — a window is always an unbroken range `[left, right]`. **⚠️ It does *not* apply to subsequences** (non-contiguous selections); those need DP or other techniques. Confusing "subarray/substring" (contiguous) with "subsequence" (not) is the most common misapplication.

### 2.2 The window and its state
The window is the range `[left, right]`; the **window state** summarizes exactly the elements inside it — a running **sum** (numeric windows), a **frequency map / Counter** (distinct-count, anagram, replacement problems; Hashing, Topic 05), a **count of satisfied constraints**, or a **monotonic deque** (window max/min; Deques/Monotonic Queue, Topics 09/33). The state is updated by O(1) work whenever an element enters or leaves.

### 2.3 Flavor 1 — fixed-size window
For "**subarray/substring of size `k`**" problems: build the first window, then **slide one step** repeatedly — **add `nums[right]`, remove `nums[left]`**. The window always has size `k`, and each slide is O(1):
```
window_state = state(nums[0:k])
for right in range(k, n):
    add nums[right]; remove nums[right - k]
    update answer
```

### 2.4 Flavor 2 — variable-size window (expand/contract)
For "**longest/shortest range satisfying a condition**" problems, the window grows and shrinks. Two sub-patterns:
- **Longest valid window:** expand `right` greedily; whenever the window becomes **invalid**, contract `left` until it's valid again; track the **maximum** length.
- **Shortest valid window:** expand `right` until the window is **valid**; then contract `left` while it **stays** valid, tracking the **minimum** length.

The longest-window template:
```
left = 0
for right in range(n):
    include nums[right] in the window state
    while window is INVALID:
        exclude nums[left]; left += 1
    answer = max(answer, right - left + 1)
```

### 2.5 Why it's O(n) (amortized)
Both `left` and `right` **only ever move forward**, each from `0` to `n`. So even though there's a nested `while` loop, the **total** number of inner iterations across the entire run is at most `n` (every element is added once by `right` and removed at most once by `left`). The combined work is therefore **O(n)**, not `O(n²)` — a textbook **amortized analysis** (Topic 01). *The nested loop is not nested cost.*

### 2.6 The two question shapes
Almost every sliding-window problem is one of:
- **"Longest/largest window such that …"** → expand greedily, **contract when invalid**, maximize length.
- **"Shortest/smallest window such that …"** → expand until valid, **contract while still valid**, minimize length.

Identifying which shape you're in tells you exactly when to grow vs shrink.

---

## 3. Visual Understanding

### 3.1 A fixed window sliding (size 3 over [1,3,2,6,5,4])
```
[1 3 2] 6 5 4     sum 6
1 [3 2 6] 5 4     sum 11   (+6 enters, −1 leaves)
1 3 [2 6 5] 4     sum 13   (+5 enters, −3 leaves)
1 3 2 [6 5 4]     sum 15   (+4 enters, −2 leaves)
each slide is O(1) — only the entering/leaving elements change the sum
```

### 3.2 Fixed-window add/remove
```
window [l..r] of size k slides right by one:
   window_sum += nums[r+1]      ← element entering on the right
   window_sum -= nums[l]        ← element leaving on the left
   l += 1 ; r += 1
```

### 3.3 Variable window — expand/contract (longest substring without repeats, "abcabcbb")
```
right expands:  a → ab → abc        (all unique, window grows; best=3)
right=3 'a':    duplicate! contract left past the first 'a' → window "bca"
right=4 'b':    duplicate! contract → "cab"  …
EXPAND right always ; CONTRACT left only when the window is invalid
```

### 3.4 Frequency-map maintenance (at most 2 distinct)
```
window "aab": count {a:2, b:1} → 2 distinct → VALID
add 'c':     count {a:2, b:1, c:1} → 3 distinct → INVALID
contract left: remove 'a' → {a:1,b:1,c:1} (still 3) → remove 'a' → {b:1,c:1} → 2 → VALID
the map tells you exactly when to stop shrinking
```

---

## 4. Python Implementation

### 4.1 Fixed-size window — maximum sum of a size-k subarray

```python
def max_sum_subarray(nums, k):
    window = sum(nums[:k])                     # first window
    best = window
    for right in range(k, len(nums)):
        window += nums[right] - nums[right - k]   # +entering, −leaving (O(1) slide)
        best = max(best, window)
    return best
```

### 4.2 Variable window — longest substring without repeating characters

```python
from collections import defaultdict

def length_of_longest_substring(s):
    count = defaultdict(int)
    left = best = 0
    for right in range(len(s)):
        count[s[right]] += 1
        while count[s[right]] > 1:             # window INVALID: a duplicate exists
            count[s[left]] -= 1                # contract from the left
            left += 1
        best = max(best, right - left + 1)     # current window is valid
    return best
```
**Why this is the canonical template:** expand `right` every iteration; the `while` contracts `left` *only* when the just-added element broke the constraint — and because `left` never retreats, it's O(n).

### 4.3 Variable window (shortest) — minimum window substring

```python
from collections import Counter

def min_window(s, t):
    if not s or not t:
        return ""
    need = Counter(t)
    missing = len(t)                           # total chars still needed (with multiplicity)
    left = 0
    best_len, best_start = float('inf'), 0
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1                       # matched a needed character
        need[ch] -= 1
        while missing == 0:                    # window is VALID → shrink to minimize
            if right - left + 1 < best_len:
                best_len, best_start = right - left + 1, left
            need[s[left]] += 1
            if need[s[left]] > 0:              # removing a needed char breaks validity
                missing += 1
            left += 1
    return "" if best_len == float('inf') else s[best_start:best_start + best_len]
```

### 4.4 Variable window — longest substring with at most k distinct

```python
from collections import defaultdict

def longest_k_distinct(s, k):
    count = defaultdict(int)
    left = best = 0
    for right in range(len(s)):
        count[s[right]] += 1
        while len(count) > k:                  # too many distinct → contract
            count[s[left]] -= 1
            if count[s[left]] == 0:
                del count[s[left]]             # drop keys at zero so len(count) is exact
            left += 1
        best = max(best, right - left + 1)
    return best
```

### 4.5 Window max via a monotonic deque (Topics 09 / 33)

```python
from collections import deque

def max_sliding_window(nums, k):
    """Maximum of every size-k window in O(n) using a decreasing deque of indices."""
    dq = deque()                               # holds indices; values are DECREASING
    out = []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                           # x dominates smaller trailing elements
        dq.append(i)
        if dq[0] <= i - k:                     # front index slid out of the window
            dq.popleft()
        if i >= k - 1:                         # window is full
            out.append(nums[dq[0]])            # front index = current window maximum
    return out
```
**Why a deque (not a heap):** the monotonic deque gives the window max in **O(1) amortized** — each index is pushed and popped once → O(n) overall — whereas a heap would cost O(n log k) (covered in depth in Topic 33).

### 4.6 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `Counter` / `defaultdict(int)` for window state | the idiomatic frequency map (Hashing, Topic 05) |
| **expand right, contract left** | the universal variable-window loop |
| **delete zero-count keys** ⚠️ | `len(count)` must reflect *distinct* chars — `del` when it hits 0 |
| **contiguous only** ⚠️ | sliding window ≠ subsequence — don't apply it to non-contiguous selections |
| amortized O(n) | the inner `while` runs ≤ n times *total*, not per iteration |
| fixed window: `nums[right] - nums[right-k]` | slide the running sum in O(1) |
| **monotonic deque** for max/min | O(1) amortized window extreme (Topics 09/33) |
| "missing"/match counter (min window) | track how many needed chars remain, not the whole map each step |
| off-by-one in window size | size `= right - left + 1`; fixed windows start at `k-1` |

---

## 5. Complexity Analysis

| Problem | Time | Space | Why |
|---|---|---|---|
| Fixed-size sum / max | **O(n)** | O(1) | running sum, O(1) per slide |
| Longest without repeating | **O(n)** | O(min(n, Σ)) | frequency map (Σ = alphabet) |
| Minimum window substring | **O(n + m)** | O(m) | counter of `t` (length `m`) |
| At most k distinct | **O(n)** | O(k) | frequency map of ≤ k+1 keys |
| Sliding window maximum | **O(n)** | O(k) | monotonic deque (each index in/out once) |
| Brute force (for contrast) | O(n·k) or **O(n²)** | — | recompute every range from scratch |

**Why O(n) despite a nested loop:** in the variable-window template, `left` and `right` are both monotonically non-decreasing indices bounded by `n`. The inner `while` only advances `left`, and `left` can advance at most `n` times **over the entire algorithm** — so the inner loop's total iteration count is `≤ n`, giving `O(n)` combined, **not** `O(n²)`. Each element is **added once** (when `right` passes it) and **removed at most once** (when `left` passes it). This **amortized** bound (Topic 01) is the whole point — and the reason sliding window beats the `O(n·k)`/`O(n²)` brute force, which redundantly re-examines the overlap between consecutive windows.

**Sliding window vs brute force:** the window reuses the previous range's computation; brute force throws it away. For "max sum of size k," brute force re-sums `k` elements per window (`O(n·k)`); the window adds/removes one each (`O(n)`).

---

## 6. Dry Runs

### 6.1 Fixed window — max sum of size 3 over `[2,1,5,1,3,2]`

```
window [2,1,5] = 8 ; best 8
+1 −2 → [1,5,1] = 7 ; best 8
+3 −1 → [5,1,3] = 9 ; best 9
+2 −5 → [1,3,2] = 6 ; best 9
answer: 9  (subarray [5,1,3])
```

### 6.2 Longest substring without repeating — `"pwwkew"`

```
r=0 'p': count{p:1} window "p" best 1
r=1 'w': count{p,w} "pw" best 2
r=2 'w': count{p,w:2} → dup! shrink: remove 'p'(left0), remove 'w'(left1) → left=2, count{w:1} "w"
r=3 'k': "wk" best 2
r=4 'e': "wke" best 3
r=5 'w': dup! shrink remove 'w'(left2) → left=3, "kew" best 3
answer: 3  ("wke" or "kew")
```

### 6.3 Minimum window substring — `s="ADOBECODEBANC", t="ABC"`

```
need{A:1,B:1,C:1} missing 3
expand right until valid: "ADOBEC" → missing 0 (A,B,C all matched), best "ADOBEC"(6)
shrink while valid: remove 'A' → missing 1 (A needed) → invalid, left advanced past A
… continue expanding/shrinking …
eventually finds "BANC" (length 4) as the minimum window
answer: "BANC"
```

---

## 7. Patterns Recognition

### 7.1 The sliding-window signals

| Pattern | Trigger / clue | Window type |
|---|---|---|
| **Subarray/substring of size k** | "of length k", "every window of size k", "k consecutive" | **fixed-size** |
| **Longest range with a constraint** | "longest substring with…", "max length such that…" | **variable (longest)**: expand, contract when invalid |
| **Shortest range with a constraint** | "minimum window containing…", "smallest subarray with sum ≥ S" | **variable (shortest)**: expand to valid, contract while valid |
| **Distinct / anagram / replacement** | "at most k distinct", "anagrams", "k replacements" | variable + **frequency map** |
| **Max/min of each window** | "maximum in each window of size k", "sliding window maximum/minimum" | fixed + **monotonic deque** |
| **Count of valid windows** | "number of subarrays with exactly k…", "count substrings where…" | variable (often "at most k" minus "at most k−1") |

### 7.2 Keywords & hidden clues
- "**contiguous / consecutive / subarray / substring**" + "**sum / max / min / distinct / anagram**" → sliding window.
- "**of size k / length k / k consecutive**" → **fixed-size** window.
- "**longest / maximum-length** substring/subarray **with/such that**" → **variable, longest** (expand-then-shrink-on-invalid).
- "**shortest / minimum-length / minimum window** containing/with" → **variable, shortest** (shrink-while-valid).
- "**at most k distinct / k replacements / k flips**", "**find all anagrams / permutation in string**" → variable + **frequency map** (Topic 05).
- "**maximum/minimum in each window of size k**" → fixed + **monotonic deque** (Topics 09/33).
- "**number of subarrays with exactly k …**" → "at most k" − "at most (k−1)" (two windows).
- *Critical anti-signal:* "**subsequence**" (non-contiguous) → **not** sliding window (use DP).

### 7.3 The golden sliding-window rules
> **"Contiguous range + a condition" → sliding window.** Fixed size? **add the entering element, remove the leaving one** each step. Variable? **expand `right` always, contract `left`** — when *invalid* (for the longest window) or *while still valid* (for the shortest). Keep the right **window state** (sum, frequency map, or monotonic deque). It's **O(n)** because both pointers only move forward. And never apply it to **subsequences**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Maximum Average Subarray I / Maximum Sum of size k** — fixed window.
- **Longest Substring Without Repeating Characters** — the canonical variable window.
- **Minimum Window Substring** — the hardest shortest-window template (match counter).
- **Longest Substring with At Most K Distinct / Fruit Into Baskets** — frequency-map window.
- **Find All Anagrams in a String / Permutation in String** — fixed window + char counts.
- **Longest Repeating Character Replacement** — window + "most frequent char" bookkeeping.
- **Sliding Window Maximum** — monotonic deque (Topic 33).

### 8.2 Follow-up questions to anticipate
- "**Fixed or variable** window here?" → fixed for size-`k`; variable for "longest/shortest with a condition."
- "Why is it **O(n)** with a nested loop?" → amortized: both pointers only move forward, ≤ `n` total inner steps.
- "What **window state** do you keep?" → sum / Counter / match-count / monotonic deque, per the constraint.
- "Compute the window **max/min** efficiently." → **monotonic deque**, O(1) amortized (Topic 33).
- "Count subarrays with **exactly** k …?" → "at most k" minus "at most k−1."
- "What if it were a **subsequence**?" → sliding window doesn't apply; switch to DP.

### 8.3 Edge cases to handle proactively
- **Empty** array/string; **`k = 0`** or **`k > n`** (window larger than input).
- **All identical** elements / all distinct.
- **Target longer than source** (minimum window → `""`).
- **Single element** windows.
- **Negative numbers** (a fixed-size *sum* window still works; "shortest subarray with sum ≥ S" with negatives needs a deque/prefix approach, not a naive window).
- **Unicode / large alphabet** — frequency map vs fixed-size array.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Applying it to a **subsequence** | sliding window is **contiguous-only** → use DP |
| Forgetting to **contract** the window | add the `while` (longest) / shrink loop (shortest) |
| `len(count)` wrong (stale zero keys) | **delete** keys when their count hits 0 |
| Off-by-one in window **size** | size `= right - left + 1`; fixed windows finalize at `right ≥ k-1` |
| Recomputing the window state each step | update **incrementally** (the whole point) |
| Heap for window max | use a **monotonic deque** (O(n) vs O(n log k)) |
| Naive window for "min subarray sum ≥ S" with **negatives** | needs a deque/prefix-sum method, not a plain window |
| Mis-tracking the **match counter** (min window) | adjust `missing` only when crossing the *needed* threshold |

### 8.5 Phrases that score points
- "It's a **contiguous** range with a condition, so I'll use a **sliding window** — O(n)."
- "I **expand `right`** every step and **contract `left`** when the window becomes invalid; the window state is a **frequency map**."
- "It's O(n) by **amortized analysis** — both pointers only move forward, so the inner loop runs at most n times total."
- "For the per-window maximum I'd keep a **monotonic deque**, giving O(1) amortized instead of a heap's O(log k)."

---

## 9. Variations

### 9.1 Fixed-size window
Window of a constant size `k`; slide by adding the entering element and removing the leaving one. For "size-k" sums, averages, and (with a deque) max/min.

### 9.2 Variable-size window
Grows/shrinks by a condition — **longest** (expand, contract on invalid) or **shortest** (expand to valid, contract while valid). The workhorse for substring constraints.

### 9.3 Frequency-map window
Window state is a `Counter` (Hashing, Topic 05): distinct-count limits, anagram/permutation detection, character replacement. Maintain counts and (for distinct counts) drop zero keys.

### 9.4 Monotonic-deque window
A decreasing/increasing deque (Topics 09/33) yields the window **max/min** in O(1) amortized — the right tool for "sliding window maximum/minimum" and many DP-window optimizations.

### 9.5 "Exactly k" via two windows
"Number of subarrays with **exactly** k distinct/odd/etc." = `atMost(k) − atMost(k−1)`, each an O(n) window — a common counting trick.

### 9.6 Relationship to two pointers (Topic 30)
A sliding window **is** a two-pointer pattern where both pointers move forward and bound a contiguous range; opposite-direction two pointers (converging from both ends) are the sibling pattern in Topic 30.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Size-k aggregate | fixed window |
| Longest range with a constraint | variable window (contract on invalid) |
| Shortest range with a constraint | variable window (contract while valid) |
| Distinct/anagram/replacement | window + frequency map |
| Per-window max/min | window + monotonic deque (33) |
| Count "exactly k" | atMost(k) − atMost(k−1) |
| Non-contiguous selection | **DP**, not a window |

---

## 10. Connections

```
SLIDING WINDOW (Topic 29)  ── contiguous range [left,right] updated incrementally ──┐
   │                                                                                 │
   ├── operates on Arrays (03) & Strings (04); contiguous ranges only                │
   │                                                                                 │
   ├── window STATE: running sum · frequency map (Hashing 05) · count ·              │
   │      monotonic deque (Deques 09 / Monotonic Queue 33) for max/min               │
   │                                                                                 │
   ├── O(n) via AMORTIZED analysis (Big-O 01): both pointers only move forward       │
   │                                                                                 │
   └── a special case of TWO POINTERS (30) — both pointers advance, bounding a range
```

**Mantra:** *Contiguous range + a condition → sliding window. Fixed size: add the entering element, remove the leaving one. Variable: expand right, contract left (when invalid for longest, while valid for shortest). O(n) because both pointers only move forward. Never for subsequences.*

---

## 11. Mathematical Foundation

### 11.1 Why the amortized cost is O(n)
Let `left` and `right` be the window boundaries. Throughout the algorithm, **both are non-decreasing** and bounded above by `n`. The outer loop advances `right` exactly `n` times; the inner loop advances `left`, and since `left` starts at `0` and never exceeds `right ≤ n`, it advances **at most `n` times in total across all outer iterations**. Hence the combined number of pointer moves is `≤ 2n`, and each move does O(1) state work → **O(n)** overall. This is **amortized analysis** (Topic 01): the inner loop is expensive on some iterations but cheap on average, because total work is charged once per element rather than per `(left, right)` pair. The naïve `O(n²)` bound (assuming the inner loop runs fully each time) **overcounts** — `left` cannot reset.

### 11.2 The contiguous-window invariant
At every step the window `[left, right]` is a **contiguous** range, and the window **state exactly summarizes** the multiset `{nums[left], …, nums[right]}`. Each element transition preserves this invariant: adding `nums[right]` updates the state to include it; removing `nums[left]` updates it to exclude it. Correctness of the answer follows because the state always reflects precisely the current window, so the validity check and the length/aggregate computed are accurate for that contiguous range. (This is exactly why the technique is restricted to contiguous ranges — a non-contiguous "window" can't be maintained by single add/remove updates.)

### 11.3 Why a frequency map suffices for distinct/anagram constraints
For constraints that depend only on **how many of each value** the window contains — number of distinct elements, anagram equality, "at most k of each" — the **order** of elements inside the window is irrelevant; only the **multiset** matters. A frequency map (`Counter`) captures the multiset exactly and supports O(1) add/remove. Thus the validity predicate ("≤ k distinct," "counts match `t`") is a function of the map alone, and maintaining the map as the window slides maintains correctness. (Constraints that depend on *order or position* within the window — e.g., the maximum — need a richer structure like a monotonic deque.)

### 11.4 The monotonic-deque invariant for window max
For sliding-window maximum, maintain a deque of **indices** whose corresponding values are **strictly decreasing** front-to-back. **Invariant:** the deque holds, in order, the indices that could still be the maximum of some current-or-future window — any index with a smaller value than a later one is permanently dominated and discarded. Two operations preserve it: on insertion, **pop from the back** all indices with values `≤` the new value (they can never again be the max while the new one is in window); on each step, **pop from the front** if its index has slid out of the window. The **front is therefore always the current window's maximum**. Each index is pushed once and popped once → **O(n)** total. (Full treatment in Topic 33.)

### 11.5 Fixed vs variable correctness
For a **fixed-size** window, the loop maintains exactly `k` elements (`right − left + 1 = k`), so every position of the size-`k` window is examined once and its aggregate is correct by the incremental-update invariant (§11.2). For a **variable-size** window, the expand/contract discipline guarantees that for each `right`, `left` is moved to the **smallest index** keeping the window valid (longest case) or the **largest index** keeping it valid (shortest case) — so the length recorded at each `right` is optimal *for windows ending at `right`*, and the global optimum is the best over all `right`. Because `left` is monotonic, no valid window is skipped and none is double-counted.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A CONTIGUOUS-RANGE PROBLEM?
   "Subarray / substring / consecutive" + "sum / max / min / distinct / anagram /
   longest / shortest"? → SLIDING WINDOW. (If it's a SUBSEQUENCE → DP, not a window.)

STEP 2 — FIXED OR VARIABLE?
   "Of size k" → FIXED (add entering, remove leaving).
   "Longest/shortest with a condition" → VARIABLE (expand/contract).

STEP 3 — CHOOSE THE WINDOW STATE
   numeric sum → running sum ; distinct/anagram/replacement → frequency map (05) ;
   "valid so far?" → a match/missing counter ; per-window max/min → monotonic deque (33).

STEP 4 — APPLY THE TEMPLATE
   fixed: build first window, slide; update answer.
   variable-longest: expand right; while INVALID contract left; max length.
   variable-shortest: expand right to valid; while VALID contract left; min length.

STEP 5 — VERIFY & EDGE-CASE
   Empty, k=0, k>n, all-equal, target longer than source, negatives (sum windows),
   stale zero keys in the map. Confirm O(n) (both pointers forward-only).
```

---

## 13. Practice Problems

### Easy
1. **Maximum Average Subarray I.** *Why here:* the canonical fixed window. *Key insight:* maintain a running sum; slide by `+nums[right] − nums[right−k]`.
2. **Contains Duplicate II.** *Why here:* fixed window of indices. *Key insight:* keep a set/last-index map of the last `k` elements; check on insert.
3. **Defuse the Bomb / size-k sums.** *Why here:* fixed-window aggregation. *Key insight:* precompute one window, then slide in O(1).
4. **Longest Substring Without Repeating Characters.** *Why here:* the entry-point variable window. *Key insight:* expand right; contract left while a duplicate exists; track max length.

### Medium
5. **Longest Substring with At Most K Distinct / Fruit Into Baskets.** *Why here:* frequency-map window. *Key insight:* shrink while `len(count) > k`; delete zero-count keys.
6. **Find All Anagrams in a String / Permutation in String.** *Why here:* fixed window + char counts. *Key insight:* slide a size-`len(p)` window; compare counts (or a single match counter).
7. **Longest Repeating Character Replacement.** *Why here:* window + "most frequent char." *Key insight:* a window is valid if `(window size − max char count) ≤ k`; shrink otherwise.
8. **Max Consecutive Ones III.** *Why here:* variable window with a flip budget. *Key insight:* keep at most `k` zeros in the window; shrink when zeros exceed `k`.
9. **Minimum Size Subarray Sum (positives).** *Why here:* shortest-window template. *Key insight:* expand to reach sum ≥ S, then contract while still ≥ S, minimizing length.

### Hard
10. **Minimum Window Substring.** *Why here:* the hardest shortest-window problem. *Key insight:* a `need` counter + a `missing` count; expand to valid, then contract while valid to minimize.
11. **Sliding Window Maximum.** *Why here:* monotonic-deque window. *Key insight:* a decreasing deque of indices; front = max; pop smaller tails and out-of-window fronts (Topic 33).
12. **Subarrays with K Different Integers.** *Why here:* the "exactly k" trick. *Key insight:* `atMost(k) − atMost(k−1)`, each a linear distinct-count window.
13. **Longest Substring with At Most Two Distinct / Count Number of Nice Subarrays.** *Why here:* distinct-count and parity windows. *Key insight:* same expand/contract with a tailored state (distinct count, odd-count) and the at-most trick for counting.

**Difficulty progression:** Easy = fixed-window aggregates and the basic variable window → Medium = frequency-map windows (distinct, anagram, replacement) and the shortest-window template → Hard = minimum window substring, monotonic-deque maxima, and "exactly k" counting via two windows.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Sliding window = a **contiguous range `[left, right]`** with **incrementally updated** state; **O(n)**.
- **Fixed size:** slide by **adding the entering** element and **removing the leaving** one.
- **Variable size:** **expand `right`, contract `left`** — when *invalid* (longest) or *while valid* (shortest).
- **Window state:** running sum · frequency map (Hashing) · match counter · monotonic deque (max/min).
- **Contiguous only** — never for subsequences.

### ⏳ 5-Minute Revision
- **Longest template:** `for right: add; while invalid: remove, left++; best=max(best, right−left+1)`.
- **Shortest template:** `for right: add; while valid: best=min(...); remove, left++`.
- **O(n) by amortized analysis:** both pointers only move forward → inner loop ≤ n total iterations.
- **State choice:** sum (numeric) · `Counter`/`defaultdict` (distinct/anagram — **delete zero keys**) · missing/match counter (min window) · **monotonic deque** (per-window max/min, Topic 33).
- **"Exactly k"** = `atMost(k) − atMost(k−1)` (two windows).
- **Negatives caveat:** size-k *sum* windows are fine; "min subarray sum ≥ S" with negatives needs a deque/prefix method.
- **vs Two Pointers (30):** a window is a forward-only two-pointer pattern bounding a range.
- **Traps:** subsequence misuse; forgetting to contract; stale zero keys; off-by-one in size; heap instead of deque for max.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Size-k subarray aggregate | **fixed window**: `+nums[r] − nums[r−k]`. |
| Longest substring with a constraint | **variable**: expand, **contract while invalid**. |
| Shortest/minimum window with a constraint | **variable**: expand to valid, **contract while valid**. |
| Distinct / anagram / replacement | window + **frequency map** (delete zero keys). |
| Per-window max/min | **monotonic deque** (O(1) amortized, Topic 33). |
| Count "exactly k …" | **atMost(k) − atMost(k−1)**. |
| Why O(n)? | both pointers **forward-only** (amortized). |
| Min window substring | `need` counter + `missing` count. |
| Subsequence (non-contiguous) | **not** a window → use DP. |
| Window larger than array | guard `k > n`. |

**Golden rules:**
1. Sliding window = **contiguous range**, state updated **incrementally** → **O(n)**.
2. **Fixed:** add entering, remove leaving. **Variable:** expand right, contract left.
3. **Longest** → contract when invalid; **shortest** → contract while valid.
4. Pick the **window state** (sum / frequency map / match counter / monotonic deque) to fit the constraint.
5. It's **contiguous-only** and **O(n) by amortization** — never apply it to subsequences.

---

*End of Topic 29 — Sliding Window. Type `CONTINUE` for Topic 30 — Two Pointers: the converging, parallel, and fast/slow pointer patterns that solve sorted-array, palindrome, partitioning, and cycle problems in O(n).*
