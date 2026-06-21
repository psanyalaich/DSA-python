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
| 29 | Sliding Window | ✅ done |
| **30** | **Two Pointers** | ✅ **this file** |
| 31 | Binary Search | ⬜ next (type `CONTINUE`) |
| 32–37 | … (Monotonic Stack → Mathematical Algorithms) | ⬜ |

---

# Topic 30 — Two Pointers

> **Replace a nested loop with two coordinated indices.** Many array/string/list problems that *look* like they need `O(n²)` actually fall to two pointers moving intelligently in a single pass — **O(n)**. Three patterns cover almost everything: **converging** (start at both ends, move inward — sorted two-sum, palindrome, container with most water), **same-direction** (a read/write pair for in-place removal and partitioning), and **fast & slow** (Floyd's tortoise and hare for cycle detection and finding the middle). Sliding window (Topic 29) is the same-direction special case; this topic completes the family.

---

## 1. What Is It?

### Formal definition
The **two-pointers** technique uses **two index variables** that traverse a data structure in a coordinated way — based on a comparison or condition — to solve in a **single pass** problems that would otherwise need nested loops. By moving each pointer **monotonically** and never revisiting positions, it reduces time from `O(n²)` (or worse) to **O(n)**.

### Intuition
Instead of one index with an inner loop scanning the rest, keep **two** indices and let the **structure of the problem decide how each moves**. In a sorted array, comparing the pair at the two ends tells you unambiguously which pointer to advance; in an in-place edit, one pointer reads while the other writes; for a linked list, two pointers at different speeds reveal cycles. The cleverness is in the **movement rule**, which guarantees you never miss the answer while touching each position once.

### Real-world analogy
- **Two people scanning a sorted shelf from opposite ends**, meeting in the middle.
- **A tortoise and a hare on a circular track** — the faster one laps the slower if the track loops (Floyd's idea).
- **Reorganizing a bookshelf in place** — one hand marks where the next "keeper" goes, the other scans ahead.
- **Two fingers checking a word for a palindrome** — one at each end, moving inward.

### Why it exists
1. **Collapse `O(n²)` into `O(n)`.** Pair-finding, palindrome checks, partitioning, and many list problems avoid the inner loop by exploiting order or in-place structure.
2. **O(1) extra space.** Most two-pointer solutions modify in place or just track indices — no auxiliary data structure.
3. **It powers fundamental subroutines.** The partition step of quicksort (Topic 27), merging sorted runs (merge sort), Dutch-flag partitioning, and linked-list cycle detection (Topic 06) are all two pointers.
4. **It's a top interview pattern**, with three reusable templates covering a large problem family once you recognize the cues (sorted? in-place? linked list with a cycle/middle?).

---

## 2. Core Theory

### 2.1 The idea: coordinated indices, monotonic movement
Two pointers traverse the data, and **how they move is dictated by the problem**. The defining property that makes them O(n): each pointer moves **monotonically** (forward, or toward the center) and never backtracks, so the total number of moves is bounded by the input size.

### 2.2 Pattern 1 — converging (opposite ends)
`left = 0`, `right = n−1`; move them **toward each other**. This pattern usually needs a **sorted** array (or otherwise monotonic structure) so the comparison gives a clear direction:
- For a **target sum**: if `nums[left] + nums[right] < target`, the only way to *increase* the sum is `left += 1`; if `> target`, the only way to *decrease* it is `right -= 1`; if equal, found.
- **Correctness:** because the array is sorted, moving the pointer that would *worsen* the comparison can never reach the target, so **no valid pair is skipped** (§11.1).

Used for sorted two-sum, palindrome checks, container with most water, trapping rain water, in-place reversal.

### 2.3 Pattern 2 — same-direction (read/write, partition)
Both pointers move **forward**, typically a **slow** "write" pointer trailing a **fast** "read/scan" pointer. When `fast` finds an element to keep, write it at `slow` and advance `slow`. This does **in-place** removal/partitioning in **O(n)** time, **O(1)** space, and (for stable variants) preserves relative order. **Sliding window (Topic 29) is exactly this pattern**, with the two pointers bounding a contiguous range.

### 2.4 Pattern 3 — fast & slow (Floyd's tortoise and hare)
`slow` advances **1** step, `fast` advances **2**. Consequences:
- **Cycle detection:** if `fast` ever meets `slow`, there's a **cycle**; if `fast` hits the end (`null`), there's none.
- **Middle of a list:** when `fast` reaches the end, `slow` is at the **middle**.
- **Cycle start:** after they meet, reset one pointer to the head and advance **both by 1**; they meet at the **cycle's start** (the distance math in §11.3). Detailed in Linked Lists (Topic 06).

### 2.5 Composite: sort + converging for k-sum
For **3-sum / 4-sum**, **sort first** (`O(n log n)`), fix one (or two) elements, and run **converging two pointers** on the rest — `O(n²)` for 3-sum, `O(n³)` for 4-sum. **Skip duplicate** values at each level to avoid repeated tuples.

### 2.6 When NOT to use converging (the sorted requirement)
The converging two-sum logic **requires order**. For an **unsorted** array where you need pairs, a **hash map** (Topic 05) is usually better (unsorted two-sum in O(n) without sorting). Reach for converging two pointers only when the data is sorted or you can afford to sort.

---

## 3. Visual Understanding

### 3.1 Converging (sorted [1,3,5,7,9], target 12)
```
L→ 1  3  5  7  9 ←R     1 + 9 = 10 < 12 → move L up
   1 [3  5  7  9]       3 + 9 = 12 = 12 → FOUND (indices 1, 4)
the comparison tells you WHICH pointer to move; they meet in the middle
```

### 3.2 The movement rule (why you never miss a pair)
```
sorted array, pair sum vs target:
   sum < target → only LEFT++ can raise it   (RIGHT-- would lower it)
   sum > target → only RIGHT-- can lower it
   sum = target → found
moving the "wrong" pointer can never reach the target ⇒ no valid pair skipped
```

### 3.3 Same-direction read/write (remove duplicates from [1,1,2,2,3])
```
slow = write position ; fast = scanner
fast=1: nums[1]==nums[0] → skip
fast=2: nums[2]≠nums[0] → slow=1, nums[1]=2 → [1,2,_,_,_]
fast=3: skip ; fast=4: nums[4]≠nums[1] → slow=2, nums[2]=3 → [1,2,3,_,_]
unique length = slow + 1 = 3
```

### 3.4 Fast & slow (cycle detection)
```
1 → 2 → 3 → 4 → 5
        ▲___________|     (5 points back to 3 — a cycle)
slow: 1 2 3 4 5 3 4 …      (1 step)
fast: 1 3 5 4 3 5 …        (2 steps)
they MEET inside the cycle ⇒ cycle exists  (no cycle ⇒ fast reaches null)
```

---

## 4. Python Implementation

### 4.1 Converging — sorted two-sum, palindrome, container with most water

```python
# SORTED TWO-SUM — converge on the target
def two_sum_sorted(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        s = nums[left] + nums[right]
        if s == target:    return [left, right]
        elif s < target:   left += 1          # need a BIGGER sum
        else:              right -= 1          # need a SMALLER sum
    return []

# VALID PALINDROME — skip non-alphanumerics, compare inward
def is_palindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():  left += 1
        while left < right and not s[right].isalnum(): right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1; right -= 1
    return True

# CONTAINER WITH MOST WATER — move the SHORTER line inward
def max_area(height):
    left, right, best = 0, len(height) - 1, 0
    while left < right:
        best = max(best, min(height[left], height[right]) * (right - left))
        if height[left] < height[right]:
            left += 1                          # only moving the shorter side can help
        else:
            right -= 1
    return best
```
**Why move the shorter line:** the area is `min(heights) × width`; shrinking the width is unavoidable, so the *only* way to possibly gain is to replace the limiting (shorter) line — moving the taller one can never increase a height-capped area.

### 4.2 Composite — 3-sum (sort + converging + dedup)

```python
def three_sum(nums):
    nums.sort()                                # enables converging; groups duplicates
    res, n = [], len(nums)
    for i in range(n - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue                           # skip duplicate first elements
        left, right = i + 1, n - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if s == 0:
                res.append([nums[i], nums[left], nums[right]])
                left += 1; right -= 1
                while left < right and nums[left] == nums[left - 1]:  left += 1   # dedup
                while left < right and nums[right] == nums[right + 1]: right -= 1
            elif s < 0:
                left += 1                       # sum too small
            else:
                right -= 1                      # sum too big
    return res                                  # O(n²)
```

### 4.3 Same-direction — in-place removal & three-way partition

```python
# REMOVE DUPLICATES from a sorted array (slow = write, fast = scan)
def remove_duplicates(nums):
    if not nums: return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]            # write the next unique value
    return slow + 1                            # length of the unique prefix

# MOVE ZEROES to the end, keeping order of non-zeros
def move_zeroes(nums):
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1                          # zeros bubble to the back

# SORT COLORS — Dutch national flag (three pointers, one pass)
def sort_colors(nums):
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]; low += 1; mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:                                  # nums[mid] == 2
            nums[mid], nums[high] = nums[high], nums[mid]; high -= 1   # DON'T advance mid
    # invariant: [0,low)=0s  [low,mid)=1s  [mid,high]=unknown  (high,n)=2s
```
**Dutch-flag subtlety:** after swapping a `2` to the back, **don't advance `mid`** — the value swapped in from `high` is unprocessed and must be examined.

### 4.4 Fast & slow — linked-list cycle, cycle start, middle

```python
# CYCLE DETECTION
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next                       # 1 step
        fast = fast.next.next                  # 2 steps
        if slow is fast:                       # met → cycle
            return True
    return False

# CYCLE START — reset one pointer to head, advance both by 1
def detect_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next; fast = fast.next.next
        if slow is fast:                       # meeting point inside the cycle
            ptr = head
            while ptr is not slow:
                ptr = ptr.next; slow = slow.next
            return ptr                         # the cycle's entry node
    return None

# MIDDLE OF A LIST — when fast reaches the end, slow is the middle
def middle_node(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next; fast = fast.next.next
    return slow
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| converging needs **sorted** input ⚠️ | unsorted pairs → a **hash map** (Topic 05) is usually better |
| move the **shorter** line (container) | only that can increase a height-capped area |
| **skip duplicates** in k-sum ⚠️ | advance past equal values to avoid repeated tuples |
| Dutch flag: don't advance `mid` on a `2`-swap ⚠️ | the swapped-in value is unprocessed |
| same-direction = `slow` (write) + `fast` (scan) | in-place edits in O(1) space |
| fast/slow **null checks** ⚠️ | guard `while fast and fast.next` before `fast.next.next` |
| reverse in place | `left`/`right` swap inward (`while left < right`) |
| sorting cost | sorting first is O(n log n) — note it dominates k-sum |
| sliding window is two pointers | the same-direction, window-bounding case (Topic 29) |

---

## 5. Complexity Analysis

| Problem | Time | Space | Pattern |
|---|---|---|---|
| Sorted two-sum / palindrome / container | **O(n)** | O(1) | converging |
| Trapping rain water (two-pointer) | **O(n)** | O(1) | converging |
| 3-sum / 4-sum | **O(n²)** / O(n³) | O(1)–O(n) | sort + converging |
| Remove duplicates / move zeroes | **O(n)** | O(1) | same-direction |
| Sort colors (Dutch flag) | **O(n)** | O(1) | three pointers |
| Linked-list cycle / middle / cycle start | **O(n)** | O(1) | fast & slow |
| Merge two sorted arrays | **O(m + n)** | O(1)* | parallel across arrays |
| Brute force (for contrast) | O(n²)–O(n³) | — | nested loops |

**Why O(n):** in every pattern the pointers move **monotonically** and never revisit a position. **Converging**: `left` only increases and `right` only decreases, so `left + (n−1−right)` strictly grows each step until they cross → at most `n` total moves. **Same-direction**: `fast` scans `0..n−1` once while `slow` lags → O(n). **Fast & slow**: each pointer makes at most `O(n)` moves before meeting or reaching the end. The single-pass, no-backtrack movement is exactly what replaces the inner loop of a brute-force `O(n²)` solution. (*Merge in place may shift elements; the classic merge into a separate buffer is O(m+n) extra space, while merging two arrays from the back is O(1) extra.)

**Two pointers vs brute force:** brute force pairs every `i` with every `j` (`O(n²)`); two pointers use the structure (sortedness, in-place positions, speed difference) to decide each move, examining each element a constant number of times.

---

## 6. Dry Runs

### 6.1 Sorted two-sum — `nums = [2,7,11,15], target = 18`

```
L=0(2) R=3(15): 2+15=17 < 18 → L++
L=1(7) R=3(15): 7+15=22 > 18 → R--
L=1(7) R=2(11): 7+11=18 = 18 → FOUND indices (1,2)
```

### 6.2 Move zeroes — `[0,1,0,3,12]`

```
slow=0
fast=0 (0): skip
fast=1 (1): swap nums[0],nums[1] → [1,0,0,3,12]; slow=1
fast=2 (0): skip
fast=3 (3): swap nums[1],nums[3] → [1,3,0,0,12]; slow=2
fast=4 (12): swap nums[2],nums[4] → [1,3,12,0,0]; slow=3
result: [1,3,12,0,0]  (order of non-zeros preserved)
```

### 6.3 Fast & slow cycle start — list `1→2→3→4→5→3 (cycle back to 3)`

```
slow/fast advance; they meet at node 4 (say)
reset ptr=head(1); advance ptr and slow by 1 each:
  ptr=1, slow=4 → ptr=2, slow=5 → ptr=3, slow=3 → MEET at node 3
node 3 is the cycle's start ✓
```

---

## 7. Patterns Recognition

### 7.1 The two-pointer signals

| Pattern | Trigger / clue | Technique |
|---|---|---|
| **Pair with a target (sorted)** | "two numbers that sum to T" in a **sorted** array | converging |
| **Palindrome / reverse in place** | "is it a palindrome", "reverse the array/string" | converging |
| **Container / trapping water** | "most water", "trap rainwater between bars" | converging (move the shorter side) |
| **Triplet / k-sum** | "three/four numbers summing to T", "3-sum closest" | **sort** + converging |
| **In-place removal / partition** | "remove duplicates/element", "move zeroes", "partition" | same-direction (read/write) |
| **Three-way partition** | "sort 0s/1s/2s", "Dutch national flag" | three pointers |
| **Cycle / middle of a list** | "detect a cycle", "find the middle / cycle start", "happy number" | **fast & slow** |
| **Merge sorted sequences** | "merge two sorted arrays/lists" | parallel pointers |

### 7.2 Keywords & hidden clues
- "**pair / two numbers that sum to**" + **sorted** → **converging** (unsorted → hash map, Topic 05).
- "**palindrome**", "**reverse in place**" → converging from both ends.
- "**most water / max area**", "**trap rain water**" → converging (move the shorter side).
- "**triplet / 3-sum / 4-sum / k-sum / closest sum**" → **sort + converging** (skip duplicates).
- "**remove duplicates/element in place**", "**move zeroes**", "**partition by a pivot**" → **same-direction** read/write.
- "**sort 0s, 1s, 2s / Dutch national flag**" → **three-pointer** partition.
- "**cycle / loop**", "**middle of the linked list**", "**find where the cycle begins**", "**happy number**" → **fast & slow** (Floyd).
- "**merge two sorted**" → parallel pointers across both inputs.
- *Anti-signal:* unsorted pair-finding → prefer a **hash map**; non-contiguous selection → DP.

### 7.3 The golden two-pointer rules
> **Match the pattern to the cue.** Sorted + pair/triple → **converging** (the comparison dictates which pointer moves; sort first for k-sum, skip duplicates). In-place removal/partition → **same-direction** (slow writes, fast scans). Linked-list cycle/middle → **fast & slow** (Floyd). It's **O(n)** because pointers move monotonically and never backtrack. And for **unsorted** pair-finding, a hash map usually beats converging.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Two Sum II (sorted)** — converging two-sum.
- **3Sum / 3Sum Closest / 4Sum** — sort + converging with dedup.
- **Container With Most Water / Trapping Rain Water** — converging (move the shorter side / track left & right max).
- **Valid Palindrome / Reverse String** — converging from both ends.
- **Remove Duplicates from Sorted Array / Move Zeroes / Sort Colors** — same-direction & Dutch flag.
- **Linked List Cycle (I, II) / Middle of the Linked List / Palindrome Linked List** — fast & slow.

### 8.2 Follow-up questions to anticipate
- "Why must the array be **sorted** for converging?" → the comparison gives a unique safe direction; otherwise use a hash map.
- "How do you **avoid duplicate** triplets in 3-sum?" → skip equal values when advancing each pointer.
- "Prove the **fast/slow cycle start** math." → distance head→start equals meeting→start (mod cycle length) (§11.3).
- "Do it **in place / O(1) space**." → same-direction read/write or in-place swaps.
- "**Container**: why move the shorter line?" → moving the taller can't increase a height-capped area.
- "**Converging vs sliding window**?" → converging moves inward from both ends; sliding window moves both forward bounding a range.

### 8.3 Edge cases to handle proactively
- **Empty / single element** (no pair; trivial palindrome).
- **No valid pair / triplet** (return empty).
- **All duplicates** (k-sum dedup; remove-duplicates length).
- **Even vs odd length** (palindrome center; list middle — which of two middles).
- **Cycle vs no cycle** (fast reaches `null`); **null `head`** / single node.
- **Already sorted / reverse sorted** inputs.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Converging on an **unsorted** array | sort first, or use a **hash map** for pairs |
| **Skipping the dedup** in k-sum | advance past equal values at each pointer |
| Dutch flag: advancing `mid` after a `2`-swap | leave `mid` (the swapped-in value is unprocessed) |
| Fast/slow without **null checks** | guard `while fast and fast.next` |
| Moving the **taller** line (container) | move the **shorter** side |
| Off-by-one at the boundary (`left < right` vs `<=`) | use `left < right` for pair/palindrome scans |
| Writing at the wrong index (same-direction) | `slow` is the write position; advance it only after writing |
| Assuming a unique middle for **even-length** lists | decide first vs second middle per the spec |

### 8.5 Phrases that score points
- "The array is **sorted**, so I'll **converge** from both ends — the sum comparison tells me which pointer to move, O(n)."
- "For 3-sum I **sort**, fix one element, run converging two pointers, and **skip duplicates** to dedupe."
- "I'll use **fast and slow** pointers — if they meet there's a cycle; resetting one to the head finds the cycle's start."
- "This is an **in-place** edit, so a **slow write / fast scan** pair does it in O(1) space."

---

## 9. Variations

### 9.1 Converging (opposite ends)
Sorted two-sum, palindrome, reverse, container with most water, trapping rain water — the comparison drives inward movement. Needs order (or a monotonic structure).

### 9.2 Same-direction (read/write, partition)
A `slow` write pointer trailing a `fast` scanner for in-place removal, compaction (move zeroes), and partitioning — O(1) space, order-preserving. **Sliding window (Topic 29) is this pattern** bounding a range.

### 9.3 Fast & slow (Floyd)
Cycle detection, middle finding, cycle-start location (Linked Lists, Topic 06); also "happy number" and duplicate-number-as-cycle (Find the Duplicate Number treats the array as a functional graph).

### 9.4 k-sum (sort + converging)
3-sum, 4-sum, 3-sum closest — sort, fix outer elements, converge on the rest, dedup. `O(n^{k−1})`.

### 9.5 Three-way partition (Dutch national flag)
Three pointers split into `<`, `=`, `>` a pivot in one pass — the basis of **3-way quicksort** for many duplicates (Topic 27).

### 9.6 Parallel across two sequences
Merge two sorted arrays/lists (the merge step of merge sort, Topic 27), intersection of sorted arrays, and "merge sorted array in place from the back."

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Pair summing to T (sorted) | converging |
| Pair summing to T (unsorted) | **hash map** (Topic 05) |
| Palindrome / reverse | converging from ends |
| In-place removal / compaction | same-direction read/write |
| 0/1/2 partition | Dutch flag (three pointers) |
| Cycle / middle of a list | fast & slow (Floyd) |
| Triplets / k-sum | sort + converging |
| Merge sorted sequences | parallel pointers |

---

## 10. Connections

```
TWO POINTERS (Topic 30)  ── two coordinated, monotonically-moving indices; O(n) ──┐
   │                                                                               │
   ├── on Arrays (03) & Strings (04) — converging needs SORTED order               │
   │                                                                               │
   ├── SAME-DIRECTION pattern = Sliding Window (29) bounding a contiguous range     │
   │                                                                               │
   ├── FAST & SLOW (Floyd) → Linked List cycle / middle / cycle start (06)          │
   │                                                                               │
   ├── unsorted pair-finding → Hashing (05) instead of converging                  │
   │                                                                               │
   └── partition step of Quicksort & Dutch flag = two/three pointers (Divide&Conq. 27)
```

**Mantra:** *Two coordinated pointers replace a nested loop → O(n). Converging (sorted, move inward by comparison), same-direction (slow writes, fast scans), or fast & slow (Floyd's cycle/middle). Pointers move monotonically and never backtrack. Unsorted pairs? Use a hash map.*

---

## 11. Mathematical Foundation

### 11.1 Why converging two-sum is correct and complete
**Claim:** on a sorted array, the converging scan finds a pair summing to `target` if one exists, examining each index at most once. **Proof of completeness:** consider the step with pointers `(L, R)`. If `nums[L] + nums[R] < target`, then for **every** `j ≤ R`, `nums[L] + nums[j] ≤ nums[L] + nums[R] < target` (sortedness), so `L` cannot form a valid pair with any index at or below `R` — it's safe to discard `L` by `L += 1`, losing no solution. Symmetrically, if the sum `> target`, `R` cannot pair with any index at or above `L`, so `R -= 1` loses nothing. Each step eliminates one index from further consideration without skipping a valid pair, so when `L` and `R` cross, all viable pairs have been (implicitly) checked. **Termination/complexity:** `L` only increases and `R` only decreases, so the gap shrinks by 1 each step → at most `n` steps → **O(n)**.

### 11.2 Why all patterns are O(n) (monotonic movement)
In each two-pointer pattern the indices move **monotonically** and never reverse: converging (`L↑`, `R↓`), same-direction (`fast↑`, `slow↑`), fast & slow (`slow↑` by 1, `fast↑` by 2). Therefore the total number of pointer advances is bounded linearly — `≤ n` (converging), `≤ 2n` (same-direction / fast-slow) — and each advance does O(1) work. The absence of backtracking is precisely what removes the inner loop of an `O(n²)` brute force, yielding **O(n)** (or `O(n^{k−1})` for k-sum, where the outer fixed elements contribute the extra factors).

### 11.3 Floyd's cycle detection (the tortoise-and-hare math)
Suppose the list has a tail of length `T` (nodes before the cycle) and a cycle of length `C`. After `T` steps `slow` enters the cycle; thereafter `fast` gains 1 position per step on `slow` (it moves 2, slow moves 1), so within `C` steps `fast` closes the gap and they **meet** — proving a cycle exists when they meet (and `fast` hits `null` iff acyclic). **Finding the start:** let the meeting point be `k` steps into the cycle. One shows `slow` has traveled a distance that is a multiple of `C` from the entry plus `T`, which implies the distance from the **head to the cycle start (`T`)** equals the distance from the **meeting point to the cycle start (going forward)** modulo `C`. Hence resetting one pointer to the head and advancing **both by 1** makes them meet exactly at the **cycle's entry** after `T` steps. This gives cycle start in O(n) time, O(1) space (Topic 06).

### 11.4 The read/write partition invariant
For same-direction in-place algorithms, maintain the invariant: **everything in `[0, slow)` is finalized "kept" output**, while `fast` scans the unprocessed region `[fast, n)`. Each step either ignores `nums[fast]` (a non-keeper) or writes it at `slow` and advances `slow` (a keeper) — preserving the invariant. When `fast` reaches the end, `[0, slow)` is exactly the compacted result. Correctness and the O(1) space follow because writes only ever land at or before the read position (`slow ≤ fast`), so no unread data is overwritten.

### 11.5 The Dutch national flag invariant
Three pointers partition the array into four regions with the invariant: `[0, low)` are `0`s, `[low, mid)` are `1`s, `[mid, high]` are **unknown**, and `(high, n)` are `2`s. Processing `nums[mid]`: a `0` swaps into the `0`-region (`low++, mid++`); a `1` is already in place (`mid++`); a `2` swaps into the `2`-region (`high--`, **without** advancing `mid`, because the swapped-in element is still unknown). The unknown region `[mid, high]` shrinks by one each step, so the loop terminates in **O(n)** with all three colors correctly grouped — the same partition logic that makes 3-way quicksort efficient on duplicate-heavy inputs (Topic 27).

---

## 12. Problem-Solving Framework

```
STEP 1 — COULD TWO COORDINATED POINTERS REPLACE A NESTED LOOP?
   Pair/triple with a target? Palindrome/reverse? In-place removal/partition?
   Linked-list cycle/middle? Merge sorted? → TWO POINTERS.

STEP 2 — PICK THE PATTERN
   sorted + pair/area/palindrome      → CONVERGING (move inward by comparison)
   in-place removal / partition       → SAME-DIRECTION (slow writes, fast scans)
   0/1/2 partition                    → DUTCH FLAG (three pointers)
   linked-list cycle / middle         → FAST & SLOW (Floyd)
   triplets / k-sum                   → SORT + converging (dedup)
   merge sorted sequences             → PARALLEL pointers

STEP 3 — SET THE MOVEMENT RULE
   converging: sum<target→left++, sum>target→right--; container→move shorter side.
   same-direction: advance slow only after writing a keeper.
   fast/slow: slow+=1, fast+=2 (guard fast and fast.next).

STEP 4 — HANDLE DUPLICATES / IN-PLACE CORRECTLY
   k-sum: skip equal values at each pointer. Dutch flag: don't advance mid on a 2-swap.

STEP 5 — VERIFY & EDGE-CASE
   empty/single, no solution, all-equal, even/odd length, null head, sorted vs not.
   Confirm O(n) (monotonic, no backtracking); note any O(n log n) sort cost.
```

---

## 13. Practice Problems

### Easy
1. **Two Sum II – Input Array Is Sorted.** *Why here:* the canonical converging scan. *Key insight:* move `left`/`right` by the sum-vs-target comparison.
2. **Valid Palindrome.** *Why here:* converging from both ends. *Key insight:* skip non-alphanumerics; compare inward.
3. **Remove Duplicates from Sorted Array.** *Why here:* same-direction read/write. *Key insight:* `slow` writes the next unique; `fast` scans.
4. **Move Zeroes.** *Why here:* in-place compaction. *Key insight:* swap non-zeros forward with a write pointer; order preserved.

### Medium
5. **3Sum / 3Sum Closest.** *Why here:* sort + converging. *Key insight:* fix one element, converge on the rest, **skip duplicates**; track the closest sum for the closest variant.
6. **Container With Most Water.** *Why here:* converging with a greedy move. *Key insight:* area is height-capped → move the **shorter** line inward.
7. **Sort Colors.** *Why here:* Dutch national flag. *Key insight:* three pointers; don't advance `mid` after swapping a `2` to the back.
8. **Linked List Cycle II.** *Why here:* fast & slow + cycle start. *Key insight:* meet inside the cycle, then reset one pointer to the head and advance both by 1.
9. **Merge Sorted Array (in place from the back).** *Why here:* parallel pointers. *Key insight:* fill from the end to avoid overwriting unmerged elements.

### Hard
10. **Trapping Rain Water.** *Why here:* converging with left/right max. *Key insight:* move the side with the smaller running max; water at a bar = (that side's max − height).
11. **4Sum.** *Why here:* nested sort + converging. *Key insight:* two fixed loops + converging inner pair; dedup at every level → `O(n³)`.
12. **Palindrome Linked List.** *Why here:* fast/slow + in-place reverse. *Key insight:* find the middle with fast/slow, reverse the second half, compare with two pointers.
13. **Find the Duplicate Number.** *Why here:* fast & slow on an implicit functional graph. *Key insight:* treat values as "next" pointers; the duplicate is the cycle's entry (Floyd), O(1) space.

**Difficulty progression:** Easy = basic converging and same-direction edits → Medium = sort+converging k-sum, the greedy container move, Dutch flag, and cycle-start → Hard = trapping water, 4Sum, palindrome-list (compose fast/slow with reversal), and the array-as-cycle duplicate trick.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Two pointers = **two coordinated, monotonically-moving indices** → **O(n)** instead of `O(n²)`.
- **Converging:** start at both ends, move inward by a comparison (needs **sorted** input) — two-sum, palindrome, container.
- **Same-direction:** `slow` writes, `fast` scans — in-place removal/partition (this is sliding window's pattern).
- **Fast & slow (Floyd):** `slow`+1, `fast`+2 — cycle detection, middle, cycle start.
- **k-sum:** sort + converging + **skip duplicates**. Unsorted pairs → **hash map**.

### ⏳ 5-Minute Revision
- **Converging rule:** `sum<target → left++`, `sum>target → right--`; container → move the **shorter** side; correctness: moving the "wrong" pointer can't reach the target (sortedness).
- **Same-direction invariant:** `[0, slow)` finalized output; advance `slow` only after writing a keeper; O(1) space.
- **Dutch flag:** regions `0s | 1s | unknown | 2s`; **don't advance `mid`** after a `2`-swap.
- **Floyd:** meet ⇒ cycle; reset one pointer to head, advance both by 1 ⇒ cycle start; when fast hits the end ⇒ middle is `slow`.
- **k-sum:** sort (O(n log n)) then converge; `O(n^{k−1})`; dedup at each level.
- **O(n):** pointers move monotonically, never backtrack.
- **vs Sliding Window (29):** same-direction window-bounding case. **vs Hashing (05):** unsorted pairs prefer a map.
- **Traps:** converging on unsorted; missing dedup; Dutch-flag mid-advance; fast/slow null checks; moving the taller line; off-by-one (`left < right`).

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Pair summing to T (sorted) | **converging** (`left`/`right` by comparison). |
| Pair summing to T (unsorted) | **hash map** (Topic 05). |
| Palindrome / reverse | converging from both ends. |
| Most water / trap rain water | converging; **move the shorter side**. |
| Triplets / k-sum | **sort + converging**, skip duplicates. |
| In-place removal / move zeroes | **same-direction** (slow writes, fast scans). |
| Sort 0/1/2 | **Dutch flag** (three pointers; don't advance mid on a 2-swap). |
| Cycle / middle of a list | **fast & slow** (Floyd). |
| Cycle start | meet, then reset one to head, advance both by 1. |
| Merge sorted | **parallel** pointers (fill from the back in place). |

**Golden rules:**
1. Two coordinated, **monotonic** pointers replace a nested loop → **O(n)**.
2. **Converging** (sorted, comparison-driven), **same-direction** (read/write), **fast & slow** (Floyd) — pick by the cue.
3. For **k-sum**, sort then converge and **skip duplicates**; for **unsorted pairs**, use a hash map.
4. **Fast & slow** detects cycles and finds the middle/cycle start in O(1) space.
5. Pointers **never backtrack** — that's why it's linear; sliding window is the same-direction window case.

---

*End of Topic 30 — Two Pointers. Type `CONTINUE` for Topic 31 — Binary Search: the O(log n) workhorse, the exact-match and boundary (lower/upper-bound) templates, searching on the answer space, and the off-by-one pitfalls that make or break it.*
