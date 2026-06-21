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
| 24–25 | Dynamic Programming · Greedy | ✅ done |
| **26** | **Backtracking** | ✅ **this file** |
| 27 | Divide & Conquer | ⬜ next (type `CONTINUE`) |
| 28–37 | … (Bit Manipulation → Mathematical Algorithms) | ⬜ |

---

# Topic 26 — Backtracking

> **Try a choice, explore its consequences, and undo it if it leads nowhere.** Backtracking is systematic exhaustive search that builds candidate solutions incrementally and **abandons a branch the instant it can't lead to a valid solution**. Mechanically it's **DFS (Topic 19) over a state-space tree** with **pruning**, organized around one universal pattern — **choose → explore → un-choose**. Master that template plus the three decision shapes (**subsets, permutations, combinations**) and the constraint classics (**N-Queens, Sudoku, word search**), and a huge family of "generate/find all" problems becomes mechanical.

---

## 1. What Is It?

### Formal definition
**Backtracking** is an algorithmic technique that incrementally builds candidate solutions and **abandons** ("backtracks" from) a partial candidate as soon as it determines the candidate **cannot be completed** to a valid solution. Equivalently, it is a **depth-first traversal of a state-space tree** of partial solutions, with **pruning** that skips subtrees guaranteed to contain no valid (or optimal) solution.

### Intuition
**Make a choice; if it works, keep going; if it leads to a dead end, undo it and try the next.** Solving a maze, you walk down a corridor; at a dead end you back up to the last junction and try another. Filling a Sudoku, you pencil in a digit; if it makes the grid unsolvable you erase it and try the next digit. Backtracking formalizes this "explore, and reverse course on failure" search — exhaustive in principle, but **pruned** so you never explore obviously doomed branches.

### Real-world analogy
- **Maze solving** — try a path, back up at dead ends.
- **Crossword / Sudoku** — pencil in a candidate, erase it when it conflicts, try the next.
- **Packing a suitcase by trial** — try an arrangement; if it doesn't fit, remove the last item and try another.
- **Choosing a meal combination under a budget** — add a dish, and if the total exceeds the budget, drop it and try a different one.

### Why it exists
1. **Enumerate all valid configurations** — permutations, combinations, subsets, placements — systematically and without duplication.
2. **Solve constraint-satisfaction problems** — N-Queens, Sudoku, graph coloring — where you must find an assignment satisfying many rules.
3. **Smarter than brute force** — **pruning** cuts entire branches early, often turning an intractable search into a fast one in practice.
4. **A general fallback** — when no greedy choice is safe and there's no useful subproblem overlap to exploit, organized exhaustive search with pruning is the way (and adding memoization can turn it into DP).

---

## 2. Core Theory

### 2.1 Backtracking = DFS over a state-space tree
Picture a **state-space tree**: the root is the empty partial solution, each **edge is a choice**, each **node is a partial solution**, and **leaves** are complete candidates (or dead ends). Backtracking performs a **DFS** (Topic 19) of this tree — descending by making choices, ascending by undoing them. The tree is usually **implicit** (generated on the fly), exactly like an implicit graph (Topic 17).

### 2.2 The universal pattern: choose → explore → un-choose
Every backtracking algorithm has the same skeleton:
```
backtrack(state):
    if state is a complete solution:
        record it
        return
    for each candidate choice from state:
        if choice is valid (PRUNE here):
            make the choice          # choose
            backtrack(new state)     # explore
            undo the choice          # un-choose (backtrack)
```
The **un-choose** step — restoring state so the next sibling starts clean — is what gives the technique its name and what distinguishes it from plain recursion.

### 2.3 Pruning — the heart of the technique
**Pruning** abandons a branch the moment a partial solution can't be completed to a valid/optimal one. Before (or right after) making a choice, check the constraints; if they're violated, **don't recurse** — skipping that node skips its **entire subtree** (potentially exponential). Good pruning is the difference between backtracking and naive brute force, and it's where most of the real-world speedup lives.

### 2.4 The three canonical decision structures
| Structure | Decision at each step | # of leaves | How duplicates are avoided |
|---|---|---|---|
| **Subsets** | include or exclude each element | `2ⁿ` | a **start index** (process in increasing order) |
| **Permutations** | pick any **unused** element | `n!` | a `used[]` marker |
| **Combinations** (`k` of `n`) | pick the next element ≥ start | `C(n,k)` | a **start index** (no reuse, increasing order) |

These three shapes underlie the vast majority of enumeration problems.

### 2.5 Avoiding duplicate solutions
With **duplicate input values**, sort first, then **skip an equal sibling at the same tree level**:
```python
if i > start and nums[i] == nums[i-1]:
    continue
```
This guarantees each *distinct* subset/permutation is generated exactly once (§11.5). Also: record a **copy** of the path (`result.append(path[:])`), since the path is mutated during the search.

### 2.6 Where backtracking sits (and when it becomes DP)
**Backtracking explores *all* valid configurations** (with pruning) — unlike **greedy** (Topic 25), which commits to one path, and unlike **DP** (Topic 24), which caches overlapping subproblems. Crucially, **if the state-space tree has overlapping subproblems** (the same state reached by different choice orders), **adding memoization turns backtracking into DP** — it collapses the search *tree* into a search *DAG*. (This is the bridge between Topics 24 and 26.)

---

## 3. Visual Understanding

### 3.1 The state-space tree (subsets of {1,2,3})
```
                       [ ]
              /         |         \
            [1]        [2]        [3]
           /    \        \
        [1,2]  [1,3]    [2,3]
          |
       [1,2,3]
each node = a partial solution ; DFS down, BACKTRACK up to try siblings
(here EVERY node is a valid subset → record at every node)
```

### 3.2 choose → explore → un-choose
```
path=[1]   --choose 2-->  path=[1,2]   (explore deeper...)
path=[1,2] --un-choose-->  path=[1]     --choose 3-->  path=[1,3]
the un-choose (path.pop()) RESTORES state so the next sibling starts clean
```

### 3.3 Pruning cuts whole subtrees
```
combination sum, target 7, candidates [2,3,5]:
  path=[2,2,2] sum=6 → try +2 → sum 8 > 7 → ✂ PRUNE (don't recurse)
  path=[2,2,3] sum=7 → ✅ RECORD
pruning skips entire subtrees that provably can't reach a valid solution
```

### 3.4 Subsets vs permutations vs combinations
```
SUBSETS       include/exclude each elem   → 2ⁿ  leaves (record every node)
PERMUTATIONS  pick any unused elem        → n!  leaves (record full-length)
COMBINATIONS  pick next ≥ start (k of n)  → C(n,k) leaves (record size-k)
```

### 3.5 N-Queens (4×4, one solution)
```
. Q . .    place a queen row by row; PRUNE columns & diagonals under attack
. . . Q    row0→col1, row1→col3, row2→col0, row3→col2
Q . . .    if a row has no safe column → backtrack to the previous row
. . Q .
```

---

## 4. Python Implementation

### 4.1 The universal template

```python
def backtracking_template(candidates):
    result = []
    path = []
    def backtrack(state):
        if is_complete(state):                 # base case → record a COPY
            result.append(path[:])
            return
        for choice in get_choices(state):
            if is_valid(choice, state):        # PRUNE invalid choices here
                make_choice(path, state, choice)   # choose
                backtrack(advance(state, choice))  # explore
                undo_choice(path, state, choice)   # un-choose (backtrack)
    backtrack(initial_state)
    return result
```

### 4.2 Interview — subsets, permutations, combinations (the three shapes)

```python
# SUBSETS — every node is a valid subset; start index keeps subsets increasing
def subsets(nums):
    result, path = [], []
    def backtrack(start):
        result.append(path[:])                 # record at EVERY node
        for i in range(start, len(nums)):
            path.append(nums[i])               # choose
            backtrack(i + 1)                    # explore (i+1 ⇒ no reuse)
            path.pop()                          # un-choose
    backtrack(0)
    return result

# SUBSETS WITH DUPLICATES — sort, then skip equal siblings at the same level
def subsets_with_dup(nums):
    nums.sort()
    result, path = [], []
    def backtrack(start):
        result.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue                       # skip duplicate at this level
            path.append(nums[i]); backtrack(i + 1); path.pop()
    backtrack(0)
    return result

# PERMUTATIONS — pick any unused element (n! leaves)
def permutations(nums):
    result, path, used = [], [], [False] * len(nums)
    def backtrack():
        if len(path) == len(nums):             # complete permutation
            result.append(path[:]); return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True; path.append(nums[i])   # choose
            backtrack()                             # explore
            path.pop(); used[i] = False             # un-choose
    backtrack()
    return result

# COMBINATIONS (k of n) — start index + a "not enough left" prune
def combinations(n, k):
    result, path = [], []
    def backtrack(start):
        if len(path) == k:
            result.append(path[:]); return
        need = k - len(path)
        for i in range(start, n - need + 2):   # PRUNE: stop if too few remain
            path.append(i); backtrack(i + 1); path.pop()
    backtrack(1)
    return result
```
**Why the start index vs `used[]`:** combinations/subsets use a **start index** so each set is produced once in increasing order (no permutations of the same set); permutations need **all** elements in every order, so they track which are **used** instead.

### 4.3 Interview — combination sum & generate parentheses (pruning by constraint)

```python
# COMBINATION SUM — reuse allowed (pass i, not i+1); prune when remaining < 0
def combination_sum(candidates, target):
    result, path = [], []
    def backtrack(start, remaining):
        if remaining == 0:
            result.append(path[:]); return
        if remaining < 0:                      # PRUNE: overshot the target
            return
        for i in range(start, len(candidates)):
            path.append(candidates[i])
            backtrack(i, remaining - candidates[i])   # i ⇒ the same item may repeat
            path.pop()
    backtrack(0, target)
    return result

# GENERATE PARENTHESES — prune by the open/close invariant (only valid prefixes)
def generate_parentheses(n):
    result, path = [], []
    def backtrack(open_used, close_used):
        if len(path) == 2 * n:
            result.append("".join(path)); return
        if open_used < n:                      # can always add '(' while opens remain
            path.append("("); backtrack(open_used + 1, close_used); path.pop()
        if close_used < open_used:             # add ')' only if it has a match
            path.append(")"); backtrack(open_used, close_used + 1); path.pop()
    backtrack(0, 0)
    return result
```

### 4.4 Optimized — constraint satisfaction with in-place mutation (N-Queens, word search)

```python
# N-QUEENS — O(1) attack checks via column/diagonal sets; mutate-and-undo
def solve_n_queens(n):
    result, board = [], []
    cols, diag1, diag2 = set(), set(), set()   # diag1 = r−c, diag2 = r+c
    def backtrack(row):
        if row == n:
            result.append(["." * c + "Q" + "." * (n - c - 1) for c in board])
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue                       # PRUNE: this square is attacked
            cols.add(col); diag1.add(row - col); diag2.add(row + col); board.append(col)
            backtrack(row + 1)                 # explore the next row
            cols.discard(col); diag1.discard(row - col); diag2.discard(row + col); board.pop()
    backtrack(0)
    return result

# WORD SEARCH — DFS on a grid; mark a cell, recurse, restore (no extra visited set)
def exist(board, word):
    rows, cols = len(board), len(board[0])
    def backtrack(r, c, i):
        if i == len(word):
            return True
        if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[i]:
            return False                       # PRUNE: out of bounds or mismatch
        tmp, board[r][c] = board[r][c], '#'    # mark visited (choose)
        found = (backtrack(r + 1, c, i + 1) or backtrack(r - 1, c, i + 1) or
                 backtrack(r, c + 1, i + 1) or backtrack(r, c - 1, i + 1))
        board[r][c] = tmp                      # restore (un-choose)
        return found
    return any(backtrack(r, c, 0) for r in range(rows) for c in range(cols))
```
**In-place over copying:** for board/grid problems, **mutate then undo** (mark `'#'`, restore) instead of copying the whole board at each node — copying would blow up time and memory.

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| **`result.append(path[:])`** ⚠️ | record a **copy**; `path` is mutated during the search |
| **always un-choose** ⚠️ | the `pop()` / unmark after recursing is mandatory — forgetting it corrupts siblings |
| **start index** (subsets/combinations) | generates each set once, in increasing order (no permutation dupes) |
| `used[]` (permutations) | track which elements are already placed |
| **sort + skip equal siblings** | `if i>start and nums[i]==nums[i-1]: continue` to dedupe duplicate inputs |
| **prune early** ⚠️ | check constraints *before* recursing; no pruning often means TLE |
| in-place mutation + undo (boards) | mark/restore instead of copying the grid |
| sets for O(1) constraint checks | N-Queens columns/diagonals; visited cells |
| **+ memoization → DP** | if states overlap, cache them (Topic 24) |
| recursion depth | usually bounded by solution length; deep cases → mind the limit |

---

## 5. Complexity Analysis

| Problem | State-space size | Work per recorded leaf | Total |
|---|---|---|---|
| **Subsets** | `2ⁿ` nodes | O(n) to copy | **O(2ⁿ · n)** |
| **Permutations** | `n!` leaves | O(n) to copy | **O(n! · n)** |
| **Combinations** `C(n,k)` | `C(n,k)` leaves | O(k) | **O(C(n,k) · k)** |
| **Combination sum** | exponential | O(target / min) depth | **exponential** |
| **N-Queens** | ≤ `n!` (heavily pruned) | O(n) per solution | **O(n!)** worst, far less in practice |
| **Sudoku** | exponential | O(1) per cell try | **exponential** (pruning makes it fast) |
| **Word search** | O(4ᴸ) per start cell | O(1) | **O(m·n·4ᴸ)** (`L` = word length) |

**Why it's exponential — and why that's expected:** backtracking is **exhaustive search**, so its worst-case cost is the **size of the state-space tree**, which is inherently exponential (`2ⁿ` subsets, `n!` permutations). This is unavoidable when you must *enumerate* all solutions, or when the underlying problem is **NP-hard** (generalized Sudoku, graph coloring, SAT). **Pruning doesn't change the worst-case complexity class**, but in practice it **slashes the effective tree size** by skipping doomed subtrees — often the difference between milliseconds and timeout. **Space** is `O(depth)` for the recursion stack plus the current path (and any constraint sets).

**Backtracking vs the neighbors:**

| | **Backtracking** | **Greedy (25)** | **DP (24)** | **DFS (19)** |
|---|---|---|---|---|
| Explores | **all** valid configs (pruned) | **one** committed path | all, but **caches** overlaps | a traversal |
| Goal | enumerate / find / count | optimize fast | optimize w/ overlap | visit / search |
| Cost | exponential (pruned) | usually O(n log n) | states × transition | O(V+E) |
| Undoes choices | **yes** (un-choose) | no | n/a | n/a |
| + memoization | **becomes DP** | — | — | — |

---

## 6. Dry Runs

### 6.1 Subsets of `[1,2]`

```
backtrack(start=0): record []          path=[]
  i=0: choose 1 → path=[1]
    backtrack(1): record [1]
      i=1: choose 2 → path=[1,2]
        backtrack(2): record [1,2]      (no i ≥ 2)
      un-choose → path=[1]
  un-choose → path=[]
  i=1: choose 2 → path=[2]
    backtrack(2): record [2]
  un-choose → path=[]
result: [], [1], [1,2], [2]   (2² = 4 subsets ✓)
```

### 6.2 Permutations of `[1,2,3]` (first branch)

```
path=[] → choose 1 (used[0]) → path=[1]
  choose 2 (used[1]) → path=[1,2]
    choose 3 (used[2]) → path=[1,2,3]  → RECORD ; un-choose back to [1,2]
  un-choose → [1] ; choose 3 → [1,3]
    choose 2 → [1,3,2] → RECORD
... continues: [2,1,3],[2,3,1],[3,1,2],[3,2,1]  (3! = 6 total)
```

### 6.3 N-Queens 4×4 — pruning at work

```
row0: try col0 → place (cols{0}, diag1{0}, diag2{0})
  row1: col0 attacked(col), col1 attacked(diag1: 1−1=0), col2 ok → place
    row2: col0(col),col1(diag2:2+1=3? no; col1 ok? diag1 2−1=1 no, ok)… eventually
    no safe col in some row → BACKTRACK, try next col in the previous row
first solution found: row0=1, row1=3, row2=0, row3=2
pruning skips all placements that share a column or diagonal — most of the n⁴ grid
```

---

## 7. Patterns Recognition

### 7.1 The backtracking signals

| Pattern | Trigger / clue | Structure |
|---|---|---|
| **Enumerate all subsets** | "all subsets / the power set" | subsets (start index) |
| **Enumerate all orderings** | "all permutations / arrangements" | permutations (`used[]`) |
| **Choose k of n** | "all combinations", "k elements that…" | combinations (start index) |
| **Find combos summing to a target** | "combination sum", "subsets that add to T" | combination sum (+ prune on overshoot) |
| **Place items under constraints** | "N-Queens", "Sudoku", "graph coloring" | constraint satisfaction (prune on conflict) |
| **Partition into valid pieces** | "palindrome partitioning", "restore IP addresses", "word break (all ways)" | partition (try each prefix) |
| **Search a grid for a pattern** | "word search", "path that spells…" | grid DFS + mark/undo (+ trie for many words) |
| **Generate valid strings** | "generate parentheses", "letter combinations of a phone number" | build a prefix, prune invalid |

### 7.2 Keywords & hidden clues
- "**generate / find / list / return ALL** …" → backtracking (you must enumerate).
- "**all permutations / combinations / subsets / arrangements / ways**" → the three decision shapes.
- "**combination sum / subsets that sum to / partition into**" → backtracking with a target/validity prune.
- "**place N … so that no two …**", "**solve the board / puzzle**", "**color the map**" → constraint satisfaction.
- "**all palindrome partitions / valid IP addresses / valid parentheses / phone-letter combinations**" → build-and-prune.
- "**word search / path spelling a word in a grid**" → grid backtracking (mark/undo; **trie** for word lists, Topic 14).
- *Decision cue:* need **one optimum fast** with a safe local rule → **greedy** (25); **overlapping** subproblems → add **memoization** → **DP** (24); need **all** valid configurations → **backtracking**.

### 7.3 The golden backtracking rules
> **"Generate/find all valid configurations" → backtracking.** Use the **choose → explore → un-choose** template over the right decision shape (**subsets/permutations/combinations**), and **prune aggressively** — check constraints before recursing to cut whole subtrees. **Record copies** of the path, **un-choose** after every recursion, and **sort + skip equal siblings** to dedupe. If states overlap, **add memoization** and you've got DP.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Subsets / Subsets II** and **Permutations / Permutations II** — the four enumeration templates (with duplicate handling).
- **Combinations / Combination Sum / Combination Sum II** — start-index combinations and target pruning.
- **N-Queens / N-Queens II / Sudoku Solver** — constraint satisfaction with conflict pruning.
- **Word Search / Word Search II** — grid backtracking (II adds a **trie**, Topic 14).
- **Generate Parentheses / Letter Combinations of a Phone Number / Restore IP Addresses / Palindrome Partitioning** — build-and-prune string problems.

### 8.2 Follow-up questions to anticipate
- "**Prune** more aggressively." → add stronger feasibility checks (e.g., remaining-sum bounds, "not enough left," forward checking).
- "**Avoid duplicate** solutions." → sort + skip equal siblings (`i > start`), or a `used` rule for permutations with dupes.
- "**Count** instead of **enumerate**." → return a counter (and you can often add **memoization** → DP).
- "**Backtracking or DP**?" → DP if subproblems **overlap** (cache them); backtracking if you truly need all configs / no overlap.
- "Make it **iterative**." → an explicit stack (less common; recursion is natural here).
- "Search a grid for **many** words." → build a **trie** of the words and prune the DFS by trie edges (Word Search II).

### 8.3 Edge cases to handle proactively
- **Empty input** (`[]`, `""`) → typically one empty solution (`[[]]`) or none, per the spec.
- **Duplicate** elements → dedupe at the same level.
- **Single element / k = 0 / target = 0** → base-case results.
- **No valid solution** → return empty / `False`.
- **All choices invalid early** → pruning returns quickly.
- **Reusing vs not reusing** elements (combination sum I vs II) → pass `i` vs `i+1`.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| **Forgetting to un-choose** | always `pop()` / unmark after recursing (state leaks otherwise) |
| Recording the **live path** (no copy) | `result.append(path[:])` |
| **No pruning** → TLE | check constraints **before** recursing |
| **Duplicate** solutions | sort + skip equal siblings (`i > start`) |
| Reuse confusion (combination sum) | pass `i` to reuse, `i+1` to not reuse |
| Copying the whole **board** each node | mutate in place and **restore** |
| Wrong decision shape | subsets/combinations → **start index**; permutations → **`used[]`** |
| Mutating shared structures without undo | every change must be reversed on the way up |

### 8.5 Phrases that score points
- "This asks for **all** valid configurations, so I'll **backtrack** with **choose → explore → un-choose**."
- "I'll **prune** by checking the constraint before recursing — that skips whole subtrees."
- "To avoid duplicates I **sort** and **skip equal siblings** at the same level."
- "If states overlap, I'd **memoize** and this becomes a DP; here I need every configuration, so plain backtracking is right."

---

## 9. Variations

### 9.1 Enumeration (subsets / permutations / combinations)
The three core shapes: include/exclude (subsets), pick-unused (permutations), pick-from-start (combinations). Most "generate all" problems reduce to one of these plus a validity check.

### 9.2 Constraint satisfaction (CSP)
**N-Queens, Sudoku, graph coloring, crosswords** — assign values to variables subject to constraints, pruning on the first conflict. Techniques like **forward checking** and **most-constrained-variable ordering** strengthen pruning.

### 9.3 Branch and bound (optimization backtracking)
For optimization, keep the **best solution so far** and prune any branch whose **optimistic bound** (best possible completion) can't beat it. Used for TSP, knapsack (exact), and assignment problems — the optimization sibling of plain backtracking.

### 9.4 Backtracking + memoization → DP
When different choice orders reach the **same state**, cache results per state — the search tree collapses to a DAG and you have **DP** (Topic 24). Recognizing this turns exponential backtracking into polynomial DP (e.g., word break *count*, partition problems).

### 9.5 Trie-pruned backtracking
For grid searches over **many** target words, build a **trie** (Topic 14) and let the DFS follow trie edges only — pruning the instant the current prefix isn't in any word (Word Search II).

### 9.6 Iterative deepening / bidirectional
**IDDFS** (Topic 19) bounds depth and increases it — low memory with shortest-solution behavior; **bidirectional** search meets in the middle. Useful for huge state spaces (puzzles, AI search).

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| All valid configurations | **backtracking** |
| One optimum, safe local rule | **greedy** (25) |
| Optimum with overlapping subproblems | **DP** (24) |
| Optimization with bounds | **branch and bound** |
| Grid search over many words | trie-pruned backtracking (14) |
| Huge state space, low memory | IDDFS / bidirectional |

---

## 10. Connections

```
BACKTRACKING (Topic 26)  ── exhaustive search + pruning; choose/explore/un-choose ──┐
   │                                                                                 │
   ├── IS DFS (19) over a state-space TREE; built on Recursion (02)                  │
   │                                                                                 │
   ├── CONTRAST: Greedy (25) commits to one path; DP (24) caches overlap;            │
   │             backtracking explores ALL (with pruning)                            │
   │                                                                                 │
   ├── + memoization ⇒ DP (24): the search tree collapses to a DAG                   │
   │                                                                                 │
   ├── Trie (14) prunes grid word search (Word Search II)                            │
   │                                                                                 │
   └── Branch and Bound = backtracking for OPTIMIZATION (prune by bounds);
       many CSPs (Sudoku, coloring, SAT) are NP-hard → pruning is the practical key
```

**Mantra:** *Generate/find all valid configurations → backtracking: choose, explore, un-choose, over a state-space tree, pruning doomed branches. Record copies, always un-choose, dedupe by skipping equal siblings. If states overlap, memoize and it's DP. If one safe choice suffices, it's greedy.*

---

## 11. Mathematical Foundation

### 11.1 The state-space tree and its size
Backtracking traverses a tree whose **leaves are candidate solutions**. Its size is what makes the method exponential: the **subset** tree has `2ⁿ` nodes (each element in or out); the **permutation** tree has `n!` leaves (a shrinking choice of unused elements: `n · (n−1) · … · 1`); the **combination** tree has `C(n,k) = n!/(k!(n−k)!)` leaves. Because backtracking visits each tree node `O(1)` times (plus the work to copy a solution at a leaf), its cost is `Θ(tree size × leaf work)` in the worst case — the formulas in §5.

### 11.2 Why pruning helps (cutting subtrees)
When a partial solution violates a constraint, **its entire subtree contains no valid solution**, so skipping it removes `Θ(branching^remaining_depth)` nodes at once. Pruning therefore attacks the **exponent**: even though the worst case is unchanged (an adversarial instance may prune nothing), realistic instances prune most branches, shrinking the explored tree by orders of magnitude. The earlier and stronger the constraint check, the larger the subtrees removed — which is why "**prune as early as possible**" is the central efficiency rule.

### 11.3 Branch and bound (pruning by bounds)
For **optimization**, maintain the value `B` of the best complete solution found so far. At each node compute an **optimistic bound** `U` on the best achievable in that subtree (an upper bound for maximization, lower for minimization). If `U` can't beat `B`, **prune** the node. Correct because no completion of that partial solution can exceed `U ≤ B`. Branch and bound is exactly backtracking augmented with this bound-based pruning, and its effectiveness hinges on **tight bounds** and a **good incumbent** found early.

### 11.4 Relationship to exhaustive search and NP-hardness
Backtracking is **organized exhaustive search**: it enumerates the solution space but skips provably empty regions. Many problems it solves — **generalized Sudoku, graph k-coloring, SAT, Hamiltonian path** — are **NP-hard**, meaning no known polynomial algorithm exists, so exponential search with strong pruning (and heuristics) is the practical state of the art. This is the formal reason "just backtrack" is sometimes genuinely the best available approach.

### 11.5 Why duplicate-skipping is correct
With sorted input, the rule "**skip `nums[i]` if `i > start` and `nums[i] == nums[i−1]`**" enforces that, among equal values available at a given tree level, **only the first is used to start a branch**; subsequent equal values are only ever appended *deeper* (after the first was chosen). This makes each multiset of choices reachable by **exactly one** path in the tree, so every *distinct* subset/permutation is generated **once** — eliminating duplicates without an expensive post-hoc dedup. (The `i > start` guard is essential: it skips duplicates **across siblings** while still allowing the same value to appear **within** a single combination when reuse is permitted.)

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT "ENUMERATE / FIND ALL VALID CONFIGURATIONS"?
   "All subsets/permutations/combinations", "place N under constraints",
   "partition into valid pieces", "generate all valid X" → BACKTRACKING.
   (One optimum + safe local rule → GREEDY 25. Overlapping subproblems → DP 24.)

STEP 2 — DEFINE THE STATE-SPACE TREE
   What is a partial solution (the path)? What are the choices at each step?
   What makes a solution COMPLETE (the base case)? Pick the shape:
   subsets/combinations → START INDEX ;  permutations → used[].

STEP 3 — IDENTIFY THE PRUNING / CONSTRAINTS
   What invalidates a partial solution (overshoot, conflict, out of bounds,
   not enough left)? Check it BEFORE recursing to cut whole subtrees.

STEP 4 — APPLY THE TEMPLATE
   base case → record path[:] ;  for each valid choice: choose → recurse → un-choose.
   Dedupe duplicates: sort + skip equal siblings. Boards: mutate in place, then restore.

STEP 5 — VERIFY & OPTIMIZE
   Edges: empty, duplicates, single, no solution, reuse vs no-reuse. If states OVERLAP,
   add MEMOIZATION (→ DP). For optimization, add BRANCH-AND-BOUND pruning. Confirm the
   state-space size and that un-choose restores state correctly.
```

---

## 13. Practice Problems

### Easy
1. **Subsets.** *Why here:* the canonical include/exclude template. *Key insight:* record at every node; a start index keeps subsets in increasing order.
2. **Combinations.** *Why here:* choose-k via a start index. *Key insight:* prune when too few elements remain to reach `k`.
3. **Letter Combinations of a Phone Number.** *Why here:* a small branching backtrack. *Key insight:* map each digit to letters; extend the prefix one digit at a time.
4. **Binary Watch / generate simple combinations.** *Why here:* enumerate under a count constraint. *Key insight:* choose bits/positions, prune by the required count.

### Medium
5. **Subsets II / Permutations II.** *Why here:* duplicate handling. *Key insight:* sort + skip equal siblings (`i > start`) so each distinct result appears once.
6. **Combination Sum / Combination Sum II.** *Why here:* target pruning + reuse rules. *Key insight:* prune on overshoot; pass `i` (reuse) vs `i+1` (no reuse).
7. **Generate Parentheses.** *Why here:* prune by an invariant. *Key insight:* add `(` while opens remain, `)` only when it has a match — only valid prefixes are explored.
8. **Palindrome Partitioning / Restore IP Addresses.** *Why here:* partition backtracking. *Key insight:* try each valid prefix (palindrome / 0–255 octet), recurse on the rest.
9. **Word Search.** *Why here:* grid DFS with mark/undo. *Key insight:* match letters along a path; restore each cell on backtrack (no extra visited set).

### Hard
10. **N-Queens / N-Queens II.** *Why here:* the constraint-satisfaction classic. *Key insight:* place one queen per row; prune with column/diagonal sets for O(1) conflict checks.
11. **Sudoku Solver.** *Why here:* heavy-pruning CSP. *Key insight:* fill the next empty cell with each valid digit (row/col/box constraints); backtrack on dead ends.
12. **Word Search II.** *Why here:* **trie-pruned** grid backtracking. *Key insight:* build a trie of the words; DFS follows trie edges, pruning the instant the prefix leaves the trie.
13. **Expression Add Operators / Partition to K Equal Sum Subsets.** *Why here:* backtracking with strong pruning (and bucket symmetry). *Key insight:* try operator/bucket placements, prune by running value/remaining capacity; memoize bucket states where possible.

**Difficulty progression:** Easy = the basic enumeration templates → Medium = duplicate handling, target/invariant pruning, partitioning, and grid DFS → Hard = full constraint satisfaction (N-Queens, Sudoku), trie-accelerated search, and pruning-heavy assignment problems.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Backtracking = **exhaustive search + pruning**; it's **DFS over a state-space tree**.
- The pattern is **choose → explore → un-choose** (always undo after recursing).
- Three shapes: **subsets** & **combinations** (start index), **permutations** (`used[]`).
- **Prune** before recursing to cut whole subtrees; **record copies** of the path; **sort + skip equal siblings** to dedupe.
- If states **overlap**, add **memoization** → it becomes **DP**.

### ⏳ 5-Minute Revision
- **State-space tree:** node = partial solution, edge = choice, leaf = candidate; DFS down, backtrack up.
- **Template:** base case → `result.append(path[:])`; for each valid choice → choose, recurse, un-choose.
- **Decision shapes & sizes:** subsets `2ⁿ`, permutations `n!`, combinations `C(n,k)`.
- **Pruning** is the key efficiency lever (attacks the exponent); worst case stays exponential (many CSPs are NP-hard).
- **Duplicates:** sort, then `if i>start and nums[i]==nums[i-1]: continue`. **Reuse:** pass `i` vs `i+1`.
- **Boards/grids:** mutate in place + restore; sets for O(1) constraint checks (N-Queens diagonals).
- **Branch and bound** = backtracking for optimization (prune by bounds). **Trie** prunes multi-word grid search.
- **vs greedy/DP/DFS:** greedy commits (one path); DP caches overlap; DFS is the traversal; backtracking explores all with pruning, and **+memo = DP**.
- **Traps:** no un-choose; live-path (no copy); no pruning (TLE); duplicate solutions; reuse confusion; copying boards.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Generate/find ALL …" | **backtracking** (choose → explore → un-choose). |
| All subsets / power set | include/exclude, **start index**. |
| All permutations | pick unused, **`used[]`**. |
| Choose k of n | combinations, **start index** + "not enough left" prune. |
| Combos summing to target | combination sum; prune on **overshoot**; `i` vs `i+1` for reuse. |
| Place under constraints | CSP; prune on **first conflict** (N-Queens/Sudoku). |
| Partition into valid pieces | try each valid prefix, recurse on the rest. |
| Grid word search | DFS + **mark/undo**; **trie** for many words. |
| Avoid duplicates | sort + **skip equal siblings**. |
| Optimization w/ pruning | **branch and bound** (best-bound prune). |
| States overlap | **memoize** → DP. |

**Golden rules:**
1. Backtracking = **DFS over a state-space tree** with **pruning** — for enumerating/finding all valid configurations.
2. The universal pattern is **choose → explore → un-choose** (always undo).
3. **Prune early and hard** — it skips whole subtrees and is where the real speedup lives.
4. Pick the **right decision shape** (start index vs `used[]`); **dedupe** by skipping equal siblings; **record copies**.
5. **+ memoization → DP**; **branch and bound** for optimization; greedy commits while backtracking explores all.

---

*End of Topic 26 — Backtracking. Type `CONTINUE` for Topic 27 — Divide & Conquer: split → solve → combine, the Master Theorem for recurrences, and classics like merge sort, quickselect, counting inversions, and fast exponentiation.*
