# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01 | Big-O Analysis | ✅ done |
| **02** | **Recursion** | ✅ **this file** |
| 03 | Arrays | ⬜ next (type `CONTINUE`) |
| 04 | Strings | ⬜ |
| 05–37 | … (Hashing → Mathematical Algorithms) | ⬜ |

---

# Topic 02 — Recursion

> The art of solving a problem by **assuming you've already solved a smaller version of it**. Recursion is the executable form of mathematical induction, and it is the engine underneath tree traversal, graph DFS, divide & conquer, backtracking, and dynamic programming. Master it once here; reuse it in a dozen later topics.

---

## 1. What Is It?

### Formal definition
A **recursive function** is one that calls **itself** — directly or indirectly — to solve **smaller instances** of the same problem, terminating at one or more **base cases** whose answers are known outright. The full answer is assembled from the answers to the smaller instances.

A problem is **recursively defined** when its solution for size `n` is expressed in terms of its solution for sizes `< n`:
```
factorial(n) = n × factorial(n−1),   factorial(0) = 1
```

### Intuition
You don't solve the whole thing at once. You **delegate the smaller part to a clone of yourself**, trust that the clone returns the right answer (the *recursive leap of faith*), and only handle **one step** of combining. The recursion bottoms out at a case so small the answer is obvious.

### Real-world analogy
- **Matryoshka dolls** — open one to find a smaller identical doll, repeat until the tiny solid one (base case).
- **Two mirrors facing each other** — each reflection contains a smaller copy of the scene.
- **A manager delegating:** "Sort these 100 files" → "You two each sort 50" → … → "You, sort these 2" (trivial), then merge results back up.
- **Dictionary lookup:** a word's definition uses other words, which you look up, which use other words… until you hit words you already know.

### Why it exists
1. **Self-similar structures are everywhere** — trees, file systems, nested lists, grammars, fractals — and recursion mirrors their shape exactly.
2. **Divide & conquer** — break a problem into independent subproblems, solve, combine (merge sort, quicksort, FFT).
3. **It makes induction executable** — anything you can prove by induction, you can usually compute by recursion.
4. **Clarity** — many algorithms are dramatically shorter and clearer recursively (tree traversal in 3 lines vs an explicit-stack loop).

---

## 2. Core Theory

### 2.1 The two mandatory parts

| Part | Role | If missing… |
|---|---|---|
| **Base case** | The smallest input(s) answered **without** recursing — the anchor that stops the descent. | infinite recursion → `RecursionError` (stack overflow) |
| **Recursive case** | Reduces the problem toward the base case and calls itself on the smaller input. | it isn't recursion at all |

### 2.2 The Three Laws of Recursion (your checklist)
1. **A recursive function must have a base case.**
2. **A recursive function must change its state and move *toward* the base case** (the input must get strictly "smaller" in some well-founded sense).
3. **A recursive function must call itself.**

> If you can't tick all three, your function will either loop forever or fail to recurse. The most common bug is violating #2 — recursing on an input that *doesn't actually shrink*.

### 2.3 The call stack (activation records)
Every function call pushes a **stack frame** (activation record) holding its **parameters, local variables, and return address**. A recursive call pushes a *new* frame on top — the caller's frame waits, frozen, beneath it. When a call returns, its frame is **popped** and control resumes in the caller.

- **Winding phase (descent):** calls pile up as you head toward the base case.
- **Unwinding phase (return):** frames pop one by one, combining results on the way back up.
- The **maximum number of frames alive simultaneously = recursion depth = the function's space cost.**

> 🔑 This is why **recursion and the stack data structure (Topic 07) are the same idea**: the runtime *is* using a stack on your behalf. Converting recursion to iteration means managing that stack yourself.

### 2.4 Recursion = induction in code
The correspondence is exact and worth internalizing:

| Mathematical induction | Recursion |
|---|---|
| Base case `P(0)` is true | Base case returns the correct answer |
| Inductive hypothesis: assume `P(k)` for `k < n` | The "leap of faith": assume the recursive call on smaller input is correct |
| Inductive step: prove `P(n)` from `P(n−1)` | Combine the recursive result into the answer for `n` |

The **recursive leap of faith**: when writing the recursive case, *assume the recursive call already works correctly* for the smaller input. Don't trace it in your head — trust it, and just write the one combining step. This single mental habit makes recursion easy.

### 2.5 The taxonomy of recursion

| Type | Description | Example |
|---|---|---|
| **Linear** | Each call makes **one** recursive call | factorial, list sum |
| **Binary / tree** | Each call makes **two** recursive calls | naive Fibonacci, Tower of Hanoi |
| **Multiple** | Each call makes **k** recursive calls | generating permutations |
| **Tail** | The recursive call is the **last** action (nothing happens after it returns) | tail-factorial |
| **Head** | Work happens **after** the recursive call returns | print-after-recurse |
| **Mutual / indirect** | `f` calls `g`, `g` calls `f` | `is_even`/`is_odd` |
| **Nested** | A recursive call's **argument** is itself a recursive call | Ackermann function |

### 2.6 Cost is described by a recurrence
The running time of a recursive function satisfies a **recurrence relation** (Topic 01, §11.3). Two numbers determine everything:
- **Time** = total number of nodes in the **recursion tree** (how many calls happen overall).
- **Space** = the **height** of the recursion tree (how many frames are stacked at the deepest point) — **not** the number of nodes.

This distinction is the most-missed point in interviews: a binary-recursive function may make `O(2ⁿ)` calls but use only `O(n)` stack space, because only one root-to-leaf path is on the stack at any instant.

---

## 3. Visual Understanding

### 3.1 Linear recursion — the call stack winding & unwinding (`factorial(4)`)

```
WINDING (push)                         UNWINDING (pop, combine)
─────────────                          ────────────────────────
factorial(4)                           factorial(4) = 4*6 = 24  ◄── final
  └ 4 * factorial(3)                      ▲
      └ 3 * factorial(2)                  │ returns 6
          └ 2 * factorial(1)              │   ▲
              └ 1 * factorial(0)          │   │ returns 2
                  └ returns 1  ───────────┘   │   ▲
                    (base case)               │   │ returns 1
                                              └───┘
Stack depth grows 1→2→3→4→5, then shrinks 5→4→3→2→1.
Max depth = n+1 frames  ⇒  O(n) space.
```

### 3.2 Tree recursion — exponential calls, linear stack (`fib(5)`)

```
                          fib(5)
                _________/      \_________
             fib(4)                      fib(3)
           __/    \__                   __/   \__
       fib(3)     fib(2)            fib(2)     fib(1)
       /   \       /   \            /   \         |
   fib(2) fib(1) fib(1) fib(0)  fib(1) fib(0)     1
    /  \     |     |     |         |     |
fib(1)fib(0) 1     1     0         1     0
  |     |
  1     0
```
- **# of nodes (calls) ≈ 2ⁿ** → **time O(2ⁿ)** (precisely Θ(φⁿ), φ≈1.618).
- **Stack at any moment = one path from root to a leaf** = depth ≤ `n` → **space O(n)**.
- Notice `fib(3)` computed twice, `fib(2)` three times — **redundant recomputation** is what memoization (§9.5 / Topic 24) kills.

### 3.3 Winding vs unwinding determines output order
```python
def down(n):                  def up(n):
    if n == 0: return             if n == 0: return
    print(n)    # BEFORE          up(n - 1)
    down(n - 1)                   print(n)   # AFTER
# down(3): 3 2 1               # up(3):   1 2 3   (reversed!)
```
Work **before** the call happens on the way down; work **after** the call happens on the way up. This is the entire secret behind preorder vs postorder tree traversal (Topic 11).

---

## 4. Python Implementation

### 4.1 Beginner — the canonical first recursion

```python
def factorial(n):
    # BASE CASE: smallest input with a known answer
    if n == 0:
        return 1
    # RECURSIVE CASE: shrink toward base, combine one step
    return n * factorial(n - 1)
```
- `if n == 0: return 1` — the **anchor**. Without it, `factorial(-1)` recurses forever.
- `n * factorial(n - 1)` — one multiplication (this call's job) wrapped around the *trusted* answer for `n−1`. Don't trace the inside; trust the leap of faith.

### 4.2 Interview — a portfolio of patterns to recognize instantly

```python
# (a) Reduce a sequence — linear recursion
def list_sum(arr):
    if not arr:                 # base: empty list sums to 0
        return 0
    return arr[0] + list_sum(arr[1:])   # head + sum(tail)
# NOTE: arr[1:] copies the tail → O(n) extra space here (see §8 trap).

# (b) Reverse via recursion
def reverse(s):
    if len(s) <= 1:
        return s
    return reverse(s[1:]) + s[0]        # reverse(tail) then prepend head at the end

# (c) Fast exponentiation — divide & conquer, O(log n)
def power(x, n):
    if n == 0:
        return 1
    half = power(x, n // 2)             # ONE recursive call on n/2
    return half * half * (x if n % 2 else 1)
# T(n) = T(n/2) + O(1)  →  O(log n)   (vs naive x*power(x,n-1) which is O(n))

# (d) Tree recursion — and why it's a trap without memo
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)      # TWO calls → O(2^n). Memoize it (below).

# (e) Generate all subsets (power set) — multiple recursion / "include or exclude"
def subsets(nums):
    res = []
    def build(i, current):
        if i == len(nums):
            res.append(current[:])      # copy! current is mutated in place
            return
        build(i + 1, current)                  # branch 1: exclude nums[i]
        current.append(nums[i])
        build(i + 1, current)                  # branch 2: include nums[i]
        current.pop()                          # UNDO (backtracking, Topic 26)
    build(0, [])
    return res                          # 2^n subsets → O(2^n)
```

### 4.3 Optimized — the three production-grade transforms

```python
# (1) MEMOIZATION (top-down DP): cache results → collapse exponential to linear
from functools import lru_cache

@lru_cache(maxsize=None)                # or functools.cache on Python 3.9+
def fib_memo(n):
    if n < 2:
        return n
    return fib_memo(n - 1) + fib_memo(n - 2)
# Each distinct n computed once → O(n) time, O(n) space. (See Topic 24.)

# (2) RECURSION → ITERATION via an EXPLICIT STACK (avoids RecursionError on deep input)
def factorial_iter(n):
    result = 1
    stack = list(range(1, n + 1))       # we control the "stack" ourselves
    while stack:
        result *= stack.pop()
    return result
# Equivalent logic, O(1) call-stack depth — safe for huge n.

# (3) TAIL-RECURSIVE FORM → trivially a loop (because CPython has NO TCO, see below)
def factorial_tail(n, acc=1):
    if n == 0:
        return acc
    return factorial_tail(n - 1, acc * n)   # nothing happens after the call
# CPython will STILL overflow for large n — so hand-convert to a loop:
def factorial_loop(n):
    acc = 1
    for k in range(2, n + 1):
        acc *= k
    return acc
```

### 4.4 Python-specific realities (these matter in real interviews)

| Fact | Consequence |
|---|---|
| **Default recursion limit ≈ 1000** (`sys.getrecursionlimit()`) | Deep recursion (e.g., a linked list / skewed tree of length 10⁴) raises `RecursionError`. |
| `sys.setrecursionlimit(10**6)` raises the ceiling | …but risks a real **C-stack** segfault; prefer converting to iteration for truly deep cases. |
| **CPython does NOT optimize tail calls (no TCO)** | A tail-recursive function still uses O(n) stack. Tail form is *not* free in Python — rewrite as a loop. |
| Each Python frame is **heavy** | Recursion is slower & more memory-hungry than iteration; fine for O(log n)/O(n) depth, dangerous for O(n) depth at large n. |
| `functools.lru_cache` / `cache` | One-line memoization — turns exponential recursion into linear. Args must be hashable. |
| Slicing `arr[1:]` in the recursive call | **copies** → adds O(n) time & space per level; pass **indices** instead for O(1) per level. |
| Generators + `yield from` | Enable lazy recursive traversal (e.g., flatten/inorder) without building the whole result in memory. |

> **The single most important Python recursion sentence:** *"CPython has no tail-call optimization and a ~1000-frame limit, so for deep recursion I'd convert to an explicit-stack loop."* Saying this signals real production awareness.

---

## 5. Complexity Analysis

### 5.1 Cost by recursion shape

| Pattern | Recurrence | Time | Space (stack) | Example |
|---|---|---|---|---|
| Linear, O(1) work/level | `T(n)=T(n−1)+O(1)` | **O(n)** | O(n) | factorial, list sum |
| Linear, O(n) work/level | `T(n)=T(n−1)+O(n)` | **O(n²)** | O(n) | recursive selection sort |
| Halving, O(1) work | `T(n)=T(n/2)+O(1)` | **O(log n)** | O(log n) | binary search, fast power |
| Binary, O(1) work/level | `T(n)=2T(n−1)+O(1)` | **O(2ⁿ)** | O(n) | naive fib, Tower of Hanoi |
| Halving ×2, O(n) work | `T(n)=2T(n/2)+O(n)` | **O(n log n)** | O(log n) | merge sort |
| `k`-way, depth `n` | `T(n)=k·T(n−1)+O(1)` | **O(kⁿ)** | O(n) | permutations (k≈n → O(n·n!)) |
| Memoized (`s` states, `t` per state) | each state once | **O(s·t)** | O(depth)+O(s) | fib+memo → O(n) |

### 5.2 The two rules — and *why*
- **Time = number of nodes in the recursion tree.** Count how many calls happen in total. Linear recursion → a "stick" of `n` nodes → O(n). Binary recursion of depth `n` → ~2ⁿ nodes → O(2ⁿ). Halving → `log n` deep → O(log n).
- **Space = height of the recursion tree** (max frames stacked at once), **plus** any auxiliary memory. The classic mistake: claiming naive `fib` is O(2ⁿ) *space* — it's **O(n)** space because the stack only ever holds one root-to-leaf path; the 2ⁿ is the *time*.
- **Don't forget the implicit stack in space.** Even `factorial` — which allocates nothing — is **O(n) space** due to `n` stacked frames. An iterative version is O(1) space.

---

## 6. Dry Runs

### 6.1 `factorial(4)` — frame-by-frame stack

```
CALL              STACK (top → bottom)                 ACTION
factorial(4)      [f(4)]                               needs f(3)
factorial(3)      [f(3), f(4)]                         needs f(2)
factorial(2)      [f(2), f(3), f(4)]                   needs f(1)
factorial(1)      [f(1), f(2), f(3), f(4)]             needs f(0)
factorial(0)      [f(0), f(1), f(2), f(3), f(4)]       base → return 1
return 1          [f(1), f(2), f(3), f(4)]             f(1)=1*1=1
return 1          [f(2), f(3), f(4)]                   f(2)=2*1=2
return 2          [f(3), f(4)]                          f(3)=3*2=6
return 6          [f(4)]                                f(4)=4*6=24
return 24         []                                    DONE → 24
```
Max depth 5 (= n+1) → O(n) space; 5 multiplications → O(n) time.

### 6.2 `fib(5)` — call order (DFS, left subtree first)

```
fib(5)
├─ fib(4)
│  ├─ fib(3)
│  │  ├─ fib(2)
│  │  │  ├─ fib(1) → 1
│  │  │  └─ fib(0) → 0      fib(2)=1
│  │  └─ fib(1) → 1         fib(3)=2
│  └─ fib(2)
│     ├─ fib(1) → 1
│     └─ fib(0) → 0         fib(2)=1     fib(4)=3
└─ fib(3)
   ├─ fib(2)
   │  ├─ fib(1) → 1
   │  └─ fib(0) → 0         fib(2)=1
   └─ fib(1) → 1            fib(3)=2     fib(5)=5
```
Total calls = 15 = `2·fib(6) − 1`. `fib(2)` evaluated **3×**, `fib(1)` **5×** — the redundancy memoization removes (`fib_memo(5)` makes just 6 distinct calls).

### 6.3 `power(2, 10)` — logarithmic descent

```
power(2,10): half = power(2,5)
  power(2,5): half = power(2,2)
    power(2,2): half = power(2,1)
      power(2,1): half = power(2,0)
        power(2,0) = 1                      (base)
      half=1 → 1*1*2 = 2        (n odd)
    half=2 → 2*2   = 4          (n even)
  half=4 → 4*4*2  = 32          (n odd, 5)
half=32 → 32*32   = 1024        (n even, 10)
```
Only **4 calls** for n=10 (`⌊log₂10⌋+1`) → O(log n). Compare naive `x*power(x,n-1)` which would make 11 calls.

---

## 7. Patterns Recognition

### 7.1 When a problem *wants* recursion

| Signal | Why recursion fits |
|---|---|
| The input is a **tree / nested / hierarchical** structure | the structure is self-similar — recurse on children/sublists |
| "Generate **all** subsets / permutations / combinations" | each element = a branching choice → multiple recursion (Topic 26) |
| "Explore **all paths** / possibilities" | DFS over a decision tree |
| The problem is **defined by a recurrence** (`f(n)` in terms of `f(n−1)`) | translate the recurrence directly |
| "Divide into halves, solve, combine" | divide & conquer (Topic 27) |
| **Overlapping** subproblems + optimal substructure | recursion + memoization = DP (Topic 24) |
| Backtracking words: "place", "valid arrangement", "constraint satisfaction" | choose → explore → unchoose |

### 7.2 Keywords & hidden clues
- "**all** ways / arrangements / combinations" → recursive enumeration.
- "**nested**", "**tree**", "**hierarchy**", "**parent/child**" → recurse on substructure.
- "**generate / produce / list every**" → build via branching recursion.
- A definition like `T(n) = T(n−1) + something` → write it as a function verbatim.
- "Find/Count paths in a grid/graph" → recursive DFS (often + memo).

### 7.3 The two reusable recursion templates

```python
# TEMPLATE A — "compute and combine" (divide & conquer / reductions)
def solve(problem):
    if is_base(problem):
        return base_answer(problem)
    subproblems = split(problem)
    sub_answers = [solve(s) for s in subproblems]
    return combine(sub_answers)

# TEMPLATE B — "choose / explore / unchoose" (backtracking, Topic 26)
def backtrack(state):
    if is_complete(state):
        record(state)
        return
    for choice in choices(state):
        make(choice)        # choose
        backtrack(state)    # explore the rest
        undo(choice)        # un-choose (restore state)
```

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"What's the space complexity?"** — the recursion **stack** is O(depth); say it explicitly. This is the #1 thing candidates forget.
- **"Can you do it iteratively?"** — show the explicit-stack conversion (§4.3) or a simple loop for tail/linear recursion.
- **"This recursion recomputes work — optimize it."** — add memoization (`lru_cache`) → top-down DP.
- **"What's the recurrence and its solution?"** — write `T(n)=…`, solve via Master Theorem / recursion tree (Topic 01).

### 8.2 Follow-up questions to anticipate
- "What's the maximum recursion depth, and will Python's limit be a problem?" (Know: ~1000, no TCO.)
- "Is this tail-recursive? Does that help in Python?" (Trap: **no**, CPython doesn't optimize it.)
- "How would you convert this to constant stack space?" (Iterate / explicit stack / Morris traversal for trees.)
- "What's the base case for the empty / single-element input?"

### 8.3 Edge cases to handle proactively
- **Missing/incorrect base case** → infinite recursion.
- **`n = 0`, `n = 1`, empty collection, single element** — verify the base case covers them.
- **Negative or unexpected inputs** — does the input still shrink toward the base? Guard if needed.
- **Very deep input** (long linked list, skewed tree) — recursion may overflow; mention iteration.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| No base case / base never reached | Ensure a base case **and** that every path shrinks toward it (Law #2). |
| Recursing on input that doesn't shrink | Pass a strictly smaller problem (e.g., `n−1`, `arr[1:]`, `i+1`). |
| **Exponential recomputation** (naive fib) | Memoize → O(n). |
| Claiming tree recursion is O(2ⁿ) **space** | It's O(n) space (one path on the stack); 2ⁿ is the **time**. |
| Forgetting the **call stack** in space analysis | Even allocation-free recursion is O(depth) space. |
| In backtracking, mutating shared state **without undoing** | Always `undo`/`pop` after exploring (Template B). |
| Appending a mutable `current` without copying | Store `current[:]` — otherwise all results alias one list. |
| Slicing in the recursive call (`arr[1:]`) | Pass an **index**; slicing is O(n) per level → hidden O(n²). |
| Relying on Python TCO | It doesn't exist; convert deep tail recursion to a loop. |

### 8.5 Phrases that score points
- "Time is O(2ⁿ) but **space is only O(n)** — the stack holds one root-to-leaf path."
- "These subproblems **overlap**, so I'll memoize and bring it down to O(n)."
- "CPython has no TCO and a ~1000-frame limit, so for deep input I'd use an **explicit stack**."

---

## 9. Variations (Beyond the Basic Pattern)

### 9.1 Tail recursion
The recursive call is the **last** operation — no pending work after it returns, so an optimizing compiler *could* reuse the frame (turning it into a loop). **CPython does not do this**, so in Python tail recursion is a conceptual aid, not a performance win; hand-convert to a loop for deep cases. (Languages like Scheme/Scala *do* optimize it.)

### 9.2 Head vs tail
- **Head** recursion: work **after** the recursive call (e.g., print on the way *up*) → output reversed relative to descent.
- **Tail** recursion: work **before** the call (carry an accumulator).
- This head/tail distinction *is* preorder vs postorder traversal (Topic 11).

### 9.3 Mutual / indirect recursion
```python
def is_even(n): return True  if n == 0 else is_odd(n - 1)
def is_odd(n):  return False if n == 0 else is_even(n - 1)
```
Two functions calling each other. Useful for parsers (grammar rules), state machines.

### 9.4 Nested recursion (grows insanely fast)
```python
def ackermann(m, n):           # argument of one call is itself a recursive call
    if m == 0:        return n + 1
    if n == 0:        return ackermann(m - 1, 1)
    return ackermann(m - 1, ackermann(m, n - 1))
```
The **Ackermann function** is the classic example of a total computable function that is **not primitive recursive** — it outgrows every exponential. (Its inverse `α(n)` appears in Union-Find complexity, Topic 21.)

### 9.5 Memoization = recursion + cache (top-down DP)
Store each subproblem's answer the first time you compute it; reuse on repeats. This converts a tree-recursive `O(kⁿ)` into `O(#states)`. It's the bridge from recursion to **Dynamic Programming (Topic 24)**.

### 9.6 Recursion → iteration
Any recursion can be rewritten iteratively with an **explicit stack** (you simulate the call stack manually). Benefits: no `RecursionError`, often faster, constant *call*-stack depth. Cost: more code, less clarity. Do it when depth can be large.

### 9.7 Trade-offs summary

| Choice | Pro | Con |
|---|---|---|
| Recursion | Concise, matches structure, easy to prove correct | Stack space O(depth); Python overhead & depth limit |
| Iteration (loop) | O(1) call-stack, fast | Awkward for trees/branching |
| Iteration (explicit stack) | Handles deep/branching safely | Verbose, manual bookkeeping |
| + Memoization | Kills redundant work (exp→poly) | Extra O(#states) memory |

---

## 10. Connections

```
Recursion (Topic 02)
   │  cost described by ↘
   ├── RECURRENCE RELATIONS → Big-O / Master Theorem (Topic 01)
   │
   ├── is the ENGINE of:
   │     Divide & Conquer (27)  ← split / solve / combine  (merge sort, quicksort)
   │     Dynamic Programming (24) ← recursion + memoization (top-down)
   │     Backtracking (26)      ← choose / explore / unchoose
   │     Tree traversals (11,12) ← recurse on left/right subtrees (pre/in/post-order)
   │     Graph DFS (19)         ← recurse on neighbors
   │     many String (35) & Math (37) algorithms (gcd, exponentiation, parsing)
   │
   ├── IS a Stack (07): the call stack is a stack; manual conversion uses an explicit stack
   │
   └── Fibonacci/factorial/Hanoi → closed forms & induction proofs (Topic 11 math, below)
```

**Mantra:** *If the data is self-similar or the answer is defined in terms of smaller answers, reach for recursion — then ask whether the subproblems overlap (→ memoize) or are independent (→ divide & conquer).*

---

## 11. Mathematical Foundation

### 11.1 Mathematical induction (the theory behind correctness)
To prove a property `P(n)` for all `n ≥ n₀`:
1. **Base:** prove `P(n₀)`.
2. **Hypothesis:** assume `P(k)` holds for all `k` with `n₀ ≤ k < n`.
3. **Step:** prove `P(n)` using the hypothesis.

**Proving `factorial` correct** (that it returns `n!`):
- *Base:* `factorial(0)=1=0!`. ✔
- *Hypothesis:* assume `factorial(n−1)=(n−1)!`.
- *Step:* `factorial(n)=n·factorial(n−1)=n·(n−1)!=n!`. ∎
The proof structure **mirrors the code**: base case ↔ base, recursive call ↔ hypothesis, combining step ↔ inductive step. This is why induction is *the* tool for verifying recursion.

### 11.2 Solving the recurrences (recap, applied)
- `T(n)=T(n−1)+c` → `T(n)=Θ(n)` (a stick of `n` nodes).
- `T(n)=T(n−1)+cn` → `T(n)=Θ(n²)` (`c·(1+2+…+n)`).
- `T(n)=2T(n−1)+c` → `T(n)=Θ(2ⁿ)` (doubling each level).
- `T(n)=T(n/2)+c` → `T(n)=Θ(log n)` (halving) — Master Theorem Case 2.
- `T(n)=2T(n/2)+cn` → `T(n)=Θ(n log n)` (merge sort) — Master Theorem Case 2.

### 11.3 Closed forms worth knowing
- **Factorial:** `n! = n·(n−1)·…·1`; grows faster than any exponential (Stirling: `n! ≈ √(2πn)(n/e)ⁿ`).
- **Fibonacci (Binet's formula):** `F(n) = (φⁿ − ψⁿ)/√5`, where `φ=(1+√5)/2 ≈ 1.618` (golden ratio) and `ψ=(1−√5)/2 ≈ −0.618`. Since `|ψ|<1`, `F(n) ≈ φⁿ/√5`. **This is why naive recursive Fibonacci is Θ(φⁿ) ⊂ O(2ⁿ):** the number of calls is itself ~Fibonacci.

### 11.4 Tower of Hanoi — derive the move count
Moving `n` disks needs: move top `n−1` aside, move the big disk, move `n−1` back:
> `T(n) = 2·T(n−1) + 1`, with `T(1) = 1`.

Unrolling: `T(n) = 2ⁿ − 1`. *(Proof by induction: `T(1)=2¹−1=1` ✔; `T(n)=2(2ⁿ⁻¹−1)+1=2ⁿ−1` ✔.)* So the puzzle is inescapably **exponential** — 64 disks = `2⁶⁴−1 ≈ 1.8×10¹⁹` moves.

```python
def hanoi(n, src, aux, dst):
    if n == 0:
        return
    hanoi(n - 1, src, dst, aux)        # move n-1 off the source
    print(f"move disk {n}: {src} → {dst}")
    hanoi(n - 1, aux, src, dst)        # move n-1 onto the destination
```

### 11.5 Combinatorics tie-ins (why enumeration is exponential)
- **Subsets:** each of `n` elements is in or out → `2ⁿ` subsets → recursion that branches twice per element is `O(2ⁿ)`.
- **Permutations:** `n!` orderings → recursion choosing one of the remaining `k` items per level is `O(n·n!)`.
- These **output-size** bounds (Topic 01, §2.6) cap how fast any enumeration can be — recursion just realizes the count.

---

## 12. Problem-Solving Framework

A reusable 5-step routine for designing any recursion:

```
STEP 1 — DEFINE THE CONTRACT
   State precisely what the function returns for a given input.
   ("solve(i) returns the number of ways to ... starting at index i")

STEP 2 — IDENTIFY THE BASE CASE(S)
   The smallest input(s) you can answer with no recursion.
   Make sure they cover empty / single-element / n=0 / n=1.

STEP 3 — WRITE THE RECURSIVE CASE (leap of faith)
   ASSUME the recursive call already solves smaller inputs correctly.
   Express the answer for n using answers for < n. Combine ONE step.

STEP 4 — GUARANTEE PROGRESS (Law #2)
   Confirm each recursive call is on a strictly smaller problem,
   so the base case is always eventually reached.

STEP 5 — ANALYZE & OPTIMIZE
   Write the recurrence → get time & space (incl. stack).
   Subproblems overlap?  → memoize (top-down DP).
   Depth too large for Python? → convert to explicit-stack iteration.
   Tail-recursive? → in Python, rewrite as a loop.
```

**Verification habit:** trace the **smallest** non-trivial case by hand (e.g., `n=2`), confirm it hits the base case, then trust induction for the rest.

---

## 13. Practice Problems

### Easy
1. **Factorial / Sum of digits / Power of a number.** *Why here:* pure linear recursion — base case + one combining step. *Key insight:* identify "the answer for `n` = (this step) ∘ (answer for `n−1`)."
2. **Reverse a string / linked list (recursively).** *Why here:* introduces "work on the way up" (head recursion). *Key insight:* `reverse(tail) + head`; for lists, the unwinding phase relinks pointers.
3. **Fibonacci (naive, then memoized).** *Why here:* the canonical demonstration of exponential blowup → memoization. *Key insight:* overlapping subproblems ⇒ cache.
4. **Sum / max of a (possibly nested) list.** *Why here:* recursion on a self-similar structure. *Key insight:* recurse into sublists, combine.

### Medium
5. **Tower of Hanoi.** *Why here:* the archetypal `2T(n−1)+1` recurrence; prove `2ⁿ−1`. *Key insight:* solve `n−1` twice around one move.
6. **Generate all subsets (power set) & all permutations.** *Why here:* multiple/branching recursion; the bridge to backtracking. *Key insight:* each element is a binary (in/out) choice; permutations pick one of the remaining each level — remember to **copy** and **undo**.
7. **Merge Sort.** *Why here:* divide & conquer; recurrence `2T(n/2)+O(n)` → O(n log n). *Key insight:* trust the two sorted halves; the work is in `merge`.
8. **Climbing Stairs / Decode Ways / Unique Paths.** *Why here:* recurrence-defined counting → recursion + memo = DP. *Key insight:* `f(n)=f(n−1)+f(n−2)`-style relations.
9. **Flatten a nested list / deeply nested dictionary.** *Why here:* real-world recursion on arbitrary depth. *Key insight:* recurse when an element is itself a container.

### Hard
10. **N-Queens / Sudoku Solver.** *Why here:* backtracking — choose/explore/unchoose with constraint pruning (Topic 26 preview). *Key insight:* prune invalid branches early; undo on backtrack.
11. **Word Break / Regular Expression Matching / Wildcard Matching.** *Why here:* recursion over string positions with overlapping subproblems → memoization essential. *Key insight:* define `solve(i,j)` and memoize on the index pair.
12. **Ackermann function / Permutations II (with duplicates).** *Why here:* nested recursion's explosive growth; dedup logic in branching recursion. *Key insight:* for dedup, sort and skip equal siblings at the same level.

**Difficulty progression:** Easy = *one* recursive call, combine a step → Medium = *multiple* calls (branching) and divide & conquer, plus the memoization reflex → Hard = constrained branching (backtracking with pruning/undo) and 2-D memoized recursion.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Recursion = **base case** + **recursive case that shrinks toward it**; obey the **Three Laws**.
- **Leap of faith:** assume the recursive call works on smaller input; just write the combine step.
- **Time = # of calls (tree nodes); Space = recursion depth (tree height) — they differ!**
- Naive fib is **O(2ⁿ) time but O(n) space**; memoize → **O(n)**.
- **CPython: no TCO, ~1000-frame limit** → convert deep recursion to an explicit-stack loop.

### ⏳ 5-Minute Revision
- **Two parts, three laws:** base case; move toward it; call yourself.
- **Recursion ↔ induction:** base ↔ base, recursive-call-is-correct ↔ hypothesis, combine ↔ step. Prove correctness by induction.
- **Taxonomy:** linear (O(n)) · binary/tree (O(2ⁿ)) · halving (O(log n)) · divide&conquer 2T(n/2)+n (O(n log n)) · multiple/permutations (O(n·n!)) · tail · mutual · nested (Ackermann).
- **Cost rules:** time = nodes; space = height **+** auxiliary; never forget the call stack.
- **Optimize:** overlapping subproblems → **memoize** (top-down DP); deep → **explicit stack**; tail → **loop** (Python has no TCO); slicing in calls → pass **indices**.
- **Backtracking template:** choose → explore → **undo**; store **copies** of mutable state.
- **Closed forms:** `n!` (Stirling), Fibonacci ≈ `φⁿ/√5` (φ=1.618), Hanoi = `2ⁿ−1`.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Designing a recursion | State the **contract**, then base case, then recursive case (leap of faith), then prove progress. |
| Asked for space | "**O(depth)** for the call stack" — always mention it. |
| Tree-recursive solution | "O(2ⁿ) time but **O(n) space**; subproblems overlap so I'll **memoize** → O(n)." |
| "Do it iteratively" | Explicit-stack conversion, or a loop for linear/tail recursion. |
| Deep input (long list/skewed tree) | "Python's ~1000 limit + no TCO → I'd iterate to avoid `RecursionError`." |
| Backtracking | choose → explore → **undo**; append **copies** of the partial solution. |
| Recurrence asked | Write `T(n)=…`, solve via Master Theorem / recursion tree (Topic 01). |
| Slicing inside recursion | Replace `arr[1:]` with an index to avoid hidden O(n²). |

**Golden rules:**
1. **Base case + shrink toward it** (Three Laws).
2. **Trust the recursion** (leap of faith) — write only the combining step.
3. **Time = calls, space = depth** — and the stack always counts.
4. **Overlapping subproblems ⇒ memoize** (recursion → DP).
5. **In Python, deep or tail recursion ⇒ go iterative.**

---

*End of Topic 02 — Recursion. Type `CONTINUE` for Topic 03 — Arrays (memory layout & cache locality, static vs dynamic arrays, amortized resizing, the core operations, and the gateway to Prefix Sums → Sliding Window → Two Pointers).*
