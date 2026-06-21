# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06 | Linked Lists | ✅ done |
| **07** | **Stacks** | ✅ **this file** |
| 08 | Queues | ⬜ next (type `CONTINUE`) |
| 09–37 | … (Deques → Mathematical Algorithms) | ⬜ |

---

# Topic 07 — Stacks

> The **LIFO** structure: last in, first out. Conceptually tiny — push, pop, peek, all O(1) — but it quietly powers function calls (the *call stack*), expression evaluation, undo, backtracking, iterative DFS, and the **monotonic-stack** pattern that turns "next greater element" from O(n²) into O(n). A stack is an **ADT** (defined by behavior), implemented on top of an array or a linked list (Topics 03/06).

---

## 1. What Is It?

### Formal definition
A **stack** is an abstract data type that stores a collection with **Last-In-First-Out (LIFO)** access: insertions (**push**) and removals (**pop**) happen at the **same end**, called the **top**. The element most recently pushed is the first one popped. The core interface is:
- `push(x)` — add `x` to the top
- `pop()` — remove and return the top element
- `peek()` / `top()` — look at the top without removing
- `is_empty()`, `size()`

### Intuition
A **stack of plates**: you add a clean plate on top and take the top plate to use. You never pull from the middle or bottom. "Most recent thing first" is the entire idea.

### Real-world analogy
- **A pile of plates / trays** — add and remove from the top only.
- **Browser back button** — pages you visited stack up; "back" pops the most recent.
- **Undo (Ctrl+Z)** — each action is pushed; undo pops the last one.
- **A spring-loaded magazine** — the last bullet loaded is the first fired.

### Why it exists
1. **"Most recent first" is a recurring need** — undo, back navigation, nested-context tracking.
2. **Reversal & nesting fall out naturally** — pushing then popping reverses order, and balanced/nested structures (parentheses, tags, scopes) are checked with a stack.
3. **It *is* how function calls work** — the runtime call stack (Topic 02) is literally a stack; understanding stacks demystifies recursion and enables converting it to iteration.
4. **Deferred processing / backtracking** — remember where to return to (iterative DFS, parsers).

---

## 2. Core Theory

### 2.1 A stack is an ADT (behavior, not implementation)
An **Abstract Data Type** is defined by its **operations and their semantics**, independent of how it's stored. The stack ADT promises LIFO access via push/pop/peek; *how* those are realized (array vs linked list) is an implementation choice that doesn't change the contract. This separation is why the same stack code works whether backed by a Python `list` or a chain of nodes.

### 2.2 The LIFO invariant
At all times, `pop()` returns the element pushed **most recently** among those still present. Equivalently, if you push `a, b, c`, you pop `c, b, a`. This invariant is what makes stacks model **reversal** and **innermost-first** (nesting) processing.

### 2.3 Two standard implementations — both O(1)

| Backing | Top is… | push / pop |
|---|---|---|
| **Array (Python `list`)** | the **end** (`list[-1]`) | `append()` / `pop()` — O(1) amortized |
| **Linked list** | the **head** (front node) | prepend / remove head — O(1) always |

Both give **O(1)** push, pop, and peek. The array version is compact and cache-friendly (preferred in practice); the linked version never does a resize (true worst-case O(1) push). **Crucial Python detail:** use the **end** of a list as the top — `append`/`pop()` are O(1), whereas `insert(0)`/`pop(0)` (front) are O(n).

### 2.4 Overflow & underflow
- **Underflow:** popping/peeking an **empty** stack — guard with `is_empty()` (raise or return a sentinel).
- **Overflow:** exceeding capacity. Unbounded in Python lists, but **the recursion call stack overflows** at Python's ~1000-frame limit (`RecursionError`) — the practical "stack overflow" you'll actually hit (Topic 02 §4.4).

### 2.5 The call stack revisited (recursion *is* a stack)
Every function call pushes a frame (parameters, locals, return address); returning pops it (Topic 02 §2.3). So **recursion and an explicit stack are interchangeable**: any recursive algorithm can be rewritten iteratively by managing a stack yourself. This is exactly how **iterative DFS** (Topic 19) replaces recursive DFS to avoid deep-recursion limits.

### 2.6 What stacks are *for* (three theoretical roles)
1. **Matching/nesting** — innermost-first structure (parentheses, HTML tags, function scopes): push openers, pop on closers.
2. **Reversal** — push all, pop all → reversed order.
3. **Deferred state** — remember "where I was" to come back to it later (backtracking, parsing, DFS).

---

## 3. Visual Understanding

### 3.1 Push and pop happen at the top (LIFO)
```
     push 4                    pop  → returns 4
   ┌──────┐                  ┌──────┐
   │  4   │ ← top            │  3   │ ← top
   ├──────┤                  ├──────┤
   │  3   │                  │  9   │
   ├──────┤        ===>      ├──────┤
   │  9   │                  │  7   │
   ├──────┤                  └──────┘
   │  7   │
   └──────┘
LIFO: the last pushed (4) is the first popped.
```

### 3.2 Array-backed vs linked-list-backed
```
ARRAY-BACKED (top = end)            LINKED-BACKED (top = head)
index 0  1  2  3                    head
     [7][3][9][4]                    │
              ▲ top                  ▼
                                   [4|•]→[9|•]→[3|•]→[7|∅]
push/pop at the END  → O(1)          ▲ top
                                   push/pop at the HEAD → O(1)
```

### 3.3 Balanced-parentheses check, `"([])"`
```
read '(' → push '('        stack: [ (              ]
read '[' → push '['        stack: [ (  [           ]
read ']' → pop '[', match? ✓   stack: [ (          ]
read ')' → pop '(', match? ✓   stack: [            ]
end: stack empty ✓ → VALID
```

### 3.4 Monotonic (decreasing) stack — next greater element, `[2, 1, 3]`
```
keep a stack of INDICES whose values are decreasing:
i=0 v=2: stack empty → push 0           stack:[0]      res:[-1,-1,-1]
i=1 v=1: 1 > nums[0]=2? no → push 1     stack:[0,1]    res:[-1,-1,-1]
i=2 v=3: 3 > nums[1]=1? yes → pop 1, res[1]=3
         3 > nums[0]=2? yes → pop 0, res[0]=3
         push 2                          stack:[2]      res:[3, 3, -1]
result = [3, 3, -1]   (each index pushed once, popped once → O(n))
```

---

## 4. Python Implementation

### 4.1 Beginner — a Python `list` *is* a stack

```python
stack = []
stack.append(7)     # push   → [7]
stack.append(3)     # push   → [7, 3]
stack.append(9)     # push   → [7, 3, 9]
stack[-1]           # peek   → 9   (no removal)
stack.pop()         # pop    → 9   (stack now [7, 3])
len(stack) == 0     # is_empty?
# ⚠ ALWAYS use the END: append()/pop() are O(1); insert(0)/pop(0) are O(n).
```

### 4.2 Interview — implement the Stack ADT (array & linked)

```python
class ArrayStack:
    """Stack backed by a Python list; top = end of the list."""
    def __init__(self):
        self._data = []
    def push(self, item):                 # O(1) amortized
        self._data.append(item)
    def pop(self):                        # O(1)
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._data.pop()
    def peek(self):                       # O(1)
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._data[-1]
    def is_empty(self):
        return not self._data
    def __len__(self):
        return len(self._data)


class LinkedStack:
    """Stack backed by a singly linked list; top = head (front)."""
    class _Node:
        __slots__ = ("val", "next")       # __slots__ trims per-node memory
        def __init__(self, val, nxt):
            self.val, self.next = val, nxt
    def __init__(self):
        self._head = None
        self._size = 0
    def push(self, item):                 # O(1): prepend at head
        self._head = self._Node(item, self._head)
        self._size += 1
    def pop(self):                        # O(1): remove head
        if self.is_empty():
            raise IndexError("pop from empty stack")
        node = self._head
        self._head = node.next
        self._size -= 1
        return node.val
    def peek(self):                       # O(1)
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._head.val
    def is_empty(self):
        return self._size == 0
    def __len__(self):
        return self._size
```
**Why these choices:** array-backed uses the list's **end** so push/pop stay O(1); linked-backed pushes/pops at the **head** because that's the O(1) end of a singly linked list (Topic 06). Both guard against underflow.

### 4.3 Optimized — the four canonical stack algorithms

```python
from collections import deque

# (1) Valid parentheses — matching/nesting
def is_valid(s):
    stack = []
    match = {')': '(', ']': '[', '}': '{'}
    for c in s:
        if c in '([{':
            stack.append(c)                       # opener → push
        elif c in match:
            if not stack or stack.pop() != match[c]:
                return False                      # mismatch / nothing to close
    return not stack                              # leftover openers ⇒ invalid

# (2) Min Stack — O(1) push/pop/top AND O(1) minimum
class MinStack:
    def __init__(self):
        self._st = []                             # store (value, min_so_far)
    def push(self, x):
        cur_min = x if not self._st else min(x, self._st[-1][1])
        self._st.append((x, cur_min))
    def pop(self):   return self._st.pop()[0]
    def top(self):   return self._st[-1][0]
    def getMin(self):return self._st[-1][1]       # O(1)

# (3) Evaluate Reverse Polish Notation (postfix)
def eval_rpn(tokens):
    st, ops = [], {'+', '-', '*', '/'}
    for t in tokens:
        if t in ops:
            b, a = st.pop(), st.pop()             # order matters for - and /
            if   t == '+': st.append(a + b)
            elif t == '-': st.append(a - b)
            elif t == '*': st.append(a * b)
            else:          st.append(int(a / b))  # truncate toward zero
        else:
            st.append(int(t))
    return st[0]

# (4) Monotonic stack — next greater element to the right (O(n))
def next_greater(nums):
    res = [-1] * len(nums)
    st = []                                       # indices; values decreasing
    for i, v in enumerate(nums):
        while st and v > nums[st[-1]]:            # v resolves everything smaller
            res[st.pop()] = v
        st.append(i)
    return res

# (optional) deque as a stack — guaranteed O(1), handy when you also want O(1) front
dq = deque(); dq.append(1); dq.pop()             # push/pop at the right end
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `list.append` / `list.pop()` | the idiomatic O(1) stack; top = end |
| `list[-1]` | peek without removing |
| **`insert(0)` / `pop(0)`** ⚠️ | O(n) — never use these for a stack |
| `if not stack` | the clean empty-check before pop/peek |
| `__slots__` on nodes | reduces per-node memory in a linked stack |
| `deque` as a stack | guaranteed O(1) (no resize); slightly slower than list for pure stack use |
| popping an empty stack ⚠️ | `IndexError` — guard with `is_empty()` |
| forgetting the **final empty check** in parentheses ⚠️ | leftover openers must fail → `return not stack` |
| storing values vs indices in a monotonic stack | store **indices** when you need positions/distances |

---

## 5. Complexity Analysis

| Operation | Array-backed | Linked-backed | Space | Why |
|---|---|---|---|---|
| `push` | **O(1)** amortized | **O(1)** | — | append end / prepend head |
| `pop` | **O(1)** | **O(1)** | — | remove end / head |
| `peek` / `top` | **O(1)** | **O(1)** | — | read end / head |
| `is_empty` / `size` | **O(1)** | **O(1)** | — | size tracked |
| search / contains | O(n) | O(n) | — | must scan (stacks aren't for search) |
| total storage | — | — | **O(n)** | n elements (+ pointers if linked) |

**Array-backed vs linked-backed:**

| | Array-backed (`list`) | Linked-backed |
|---|---|---|
| Memory | compact, contiguous | extra pointer per node |
| Cache locality | **excellent** | poor (pointer chasing) |
| Worst-case `push` | O(n) on resize (amortized O(1)) | **O(1)** always |
| Default choice | ✅ usually | when you need guaranteed O(1) / no resize |

**Why everything is O(1):** all stack operations touch only **one end**. There's no shifting (unlike middle array edits) and no traversal (unlike indexing a list) — just an append/remove at the top. The only caveat is the array's occasional resize, which amortizes to O(1) (Topic 03 §11.2). **Monotonic-stack algorithms are O(n) overall** despite a nested `while`, because each element is pushed and popped **at most once** (§11.3).

---

## 6. Dry Runs

### 6.1 Valid parentheses, `"{[()]}"` and a failing case `"([)]"`

```
"{[()]}"                                "([)]"  (interleaved → invalid)
{ → push {     [ {                      ( → push (     [ (
[ → push [     [ {, [                   [ → push [     [ (, [
( → push (     [ {, [, (                ) → pop [ ; match '(' ? '[' ≠ '(' → FALSE
) → pop (  ✓   [ {, [                   (stops immediately)
] → pop [  ✓   [ {
} → pop {  ✓   [ ]
empty ✓ → VALID
```

### 6.2 Reverse a sequence via a stack (`[1, 2, 3]`)

```
push 1, push 2, push 3       stack (top→bottom): 3, 2, 1
pop → 3   pop → 2   pop → 1   output: 3, 2, 1   (reversed)
```

### 6.3 Evaluate postfix `["2","1","+","3","*"]`  (= (2+1)*3 = 9)

```
"2" → push 2        st: [2]
"1" → push 1        st: [2, 1]
"+" → b=1,a=2 → 3   st: [3]
"3" → push 3        st: [3, 3]
"*" → b=3,a=3 → 9   st: [9]
result = 9
```

### 6.4 Monotonic stack, next greater of `[4, 5, 2, 10]`

```
i=0 v=4 : push 0                     st:[0]       res:[-1,-1,-1,-1]
i=1 v=5 : 5>4 → pop0,res[0]=5; push1 st:[1]       res:[5,-1,-1,-1]
i=2 v=2 : 2>5? no → push2            st:[1,2]     res:[5,-1,-1,-1]
i=3 v=10: 10>2→pop2,res[2]=10;
          10>5→pop1,res[1]=10; push3 st:[3]       res:[5,10,10,-1]
result = [5, 10, 10, -1]
```

---

## 7. Patterns Recognition

### 7.1 The stack signals

| Pattern | Trigger / clue | Why a stack |
|---|---|---|
| **Matching / nesting** | "valid parentheses", "balanced brackets", "well-formed tags" | innermost opener must close first → LIFO |
| **Reversal** | "reverse", "process in reverse order" | push all, pop all |
| **Expression evaluation** | "evaluate RPN/postfix", "basic calculator", "infix→postfix" | operands stack; operators pop & apply |
| **Monotonic stack** | "next greater/smaller element", "daily temperatures", "largest rectangle in histogram", "stock span" | maintain increasing/decreasing order; resolve on violation |
| **Backtracking / undo** | "undo", "previous state", "explore then revert" | remember and restore recent state |
| **Iterative DFS** | "traverse a tree/graph without recursion" | the stack replaces the call stack |
| **String simplification** | "remove adjacent duplicates", "simplify path", "decode string" | push chars/segments; pop on cancellation |

### 7.2 Keywords & hidden clues
- "**balanced / matching / valid** brackets, tags, parentheses" → stack.
- "**next greater / next smaller / nearest larger**" → **monotonic stack**.
- "**largest rectangle**, **trapping rain water** (one approach), **stock span**" → monotonic stack.
- "**evaluate / calculator / postfix / prefix**" → operand/operator stack.
- "**undo / back / most recent**" → stack.
- "**without recursion** (DFS)" → explicit stack.
- "**remove adjacent / simplify / decode nested**" → stack of segments.

### 7.3 The golden stack rules
> See **nesting or "innermost first"** → push on open, pop on close. See **"next greater/smaller"** → **monotonic stack** (push indices, pop while the new value beats the top). See **reversal or deferred return** → a stack remembers it.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Valid Parentheses"** — the canonical matching problem; remember the **final empty check**.
- **"Min Stack"** — O(1) `getMin` by storing `(value, min_so_far)` pairs (or a second stack).
- **"Evaluate Reverse Polish Notation"** — operand stack; mind operand order for `-` and `/`.
- **"Implement Queue using Stacks"** (and the reverse) — two stacks, amortized O(1) (Topic 08).
- **"Next Greater Element" / "Daily Temperatures"** — the monotonic-stack starter.

### 8.2 Follow-up questions to anticipate
- "Make `getMin` **O(1)**." → auxiliary min-stack / paired values.
- "Do DFS **iteratively**." → explicit stack instead of recursion.
- "What's the complexity of the monotonic-stack solution?" → **O(n)** (each element pushed/popped once) — be ready to justify the amortization.
- "Array-backed or linked-backed — trade-offs?" → cache & compactness vs guaranteed O(1) push.
- "How does this relate to the **call stack**?" → recursion is a stack; you can convert between them.

### 8.3 Edge cases to handle proactively
- **Empty stack** pop/peek → guard.
- **Single element**; **all openers** or **all closers** (parentheses).
- **Unbalanced / interleaved** brackets (`"([)]"` must fail).
- **Division/zero/negatives** in expression eval; truncation direction.
- **Monotonic stack:** elements with **no** greater element (default `-1`); **ties** (use `>` vs `≥` deliberately).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using `insert(0)`/`pop(0)` as a stack | use `append`/`pop()` (the **end**) — O(1) |
| Popping an empty stack | check `if not stack` first |
| Parentheses: forgetting the final empty check | `return not stack` (leftover openers are invalid) |
| Wrong operand order in `-` / `/` (RPN) | `b = pop(); a = pop()` then `a − b`, `a / b` |
| Monotonic stack: storing values when you need indices | push **indices** for positions/distances |
| `>` vs `≥` in monotonic loops | decide how to treat equal values (affects duplicates) |
| Deep recursive DFS hitting the limit | convert to an **iterative** stack-based DFS |
| Assuming a stack can search efficiently | it can't (O(n)) — pick the right structure |

### 8.5 Phrases that score points
- "I'll push openers and **check the stack is empty at the end** — leftover openers mean it's unbalanced."
- "Min Stack: store `(value, running_min)` pairs so `getMin` is **O(1)**."
- "This is a **monotonic stack** — each index is pushed and popped once, so it's **O(n)** overall."
- "I can make DFS **iterative** with an explicit stack to avoid the recursion-depth limit."

---

## 9. Variations

### 9.1 Min / Max stack (O(1) extremum)
Track the running min/max alongside each element (paired values) or in a parallel stack, so `getMin`/`getMax` is O(1) without scanning.

### 9.2 Monotonic stack (the heavyweight pattern → Topic 32)
A stack kept **strictly increasing or decreasing**. On each new element, pop everything it "dominates," resolving those popped elements' answers. Solves **next greater/smaller**, **largest rectangle in histogram**, **trapping rain water**, **stock span**, **remove k digits** — all in **O(n)**.

### 9.3 Two stacks make a queue (and vice versa) — Topic 08 bridge
- **Queue from two stacks:** an `in` stack for pushes and an `out` stack for pops; transfer when `out` empties → **amortized O(1)** dequeue.
- **Stack from queues:** rotate the queue on each push (or pop) — O(n) one way.

### 9.4 Array-backed vs linked-backed (recap)
Array (Python `list`): compact, cache-friendly, occasional resize. Linked: no resize, guaranteed O(1) push, more memory. Pick array by default.

### 9.5 Bounded / capacity stack
A fixed-capacity stack (e.g., over a preallocated array) raises **overflow** when full — used in embedded/real-time systems and to model the call stack's finite size.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| Simple LIFO, fast & compact | array-backed (`list`) |
| Guaranteed O(1) push, no resize | linked-backed / `deque` |
| O(1) min/max alongside | min/max stack (paired values) |
| Next greater/smaller in O(n) | monotonic stack |
| FIFO behavior | a queue (Topic 08), possibly from two stacks |

---

## 10. Connections

```
STACKS (Topic 07)  ── LIFO ADT, all ops O(1) ──┐
   │                                            │
   ├── IMPLEMENTED on Arrays (03, top=end) or Linked Lists (06, top=head)
   │                                            │
   ├── IS the call stack → Recursion (02) ⇄ iterative conversion
   │       └── powers iterative DFS (19) and Backtracking (26)
   │                                            │
   ├── Monotonic Stack (32): next greater/smaller, histogram, rain water — O(n)
   │                                            │
   ├── Expression parsing: infix ⇄ postfix/prefix, calculators (Catalan/Dyck, §11)
   │                                            │
   └── pairs with Queues (08) / Deques (09): two stacks → a queue; deque = stack+queue
```

**Mantra:** *Innermost-first or "most recent"? Stack. "Next greater/smaller"? Monotonic stack. Recursion you must flatten? An explicit stack does it.*

---

## 11. Mathematical Foundation

### 11.1 LIFO = reversal
Pushing a sequence and popping it yields the **reverse** sequence — a clean bijection. This is the formal reason stacks implement reversal and why a stack can undo the order produced by another stack (two reversals = identity), the trick behind "queue from two stacks."

### 11.2 Balanced parentheses, the Dyck language, and Catalan numbers
A string of balanced parentheses is a **Dyck word**: at every prefix, closers never exceed openers, and totals match at the end — *exactly* the stack invariant (never pop when empty; empty at the end). The number of distinct balanced sequences with `n` pairs is the **n-th Catalan number**:
```
C_n = (1 / (n + 1)) · C(2n, n)        →  1, 1, 2, 5, 14, 42, 132, …
```
Catalan numbers also count binary-tree shapes, valid stack push/pop sequences, and triangulations — all structurally "balanced/nested," all stack-flavored.

### 11.3 Why a monotonic stack is **amortized O(n)**
The inner `while` makes it *look* O(n²), but use **aggregate analysis**: over the whole run, each element is **pushed exactly once** and **popped at most once**, so total push+pop operations ≤ `2n`. The outer loop does `n` iterations of O(1) work plus these `≤ 2n` stack operations → **O(n)** total. (Same amortized spirit as dynamic-array append, Topic 01 §9.1.)

### 11.4 Expression notations & precedence
- **Infix** (`a + b * c`) — human-readable but needs parentheses/precedence rules.
- **Postfix / Reverse Polish** (`a b c * +`) — **no parentheses needed**; evaluate left-to-right with an operand stack.
- **Prefix / Polish** (`+ a * b c`) — evaluate right-to-left.
**Shunting-yard** (Dijkstra) converts infix → postfix using an **operator stack** plus precedence/associativity — a direct application of stacks to parsing.

---

## 12. Problem-Solving Framework

```
STEP 1 — SPOT THE STACK SIGNAL
   Nesting/matching? Reversal? "Most recent"/undo? Expression eval?
   "Next greater/smaller"? Iterative DFS? → a stack is likely the tool.

STEP 2 — PICK THE FLAVOR
   plain stack        → matching, reversal, eval, DFS
   monotonic stack    → next greater/smaller, histogram, rain water, spans
   min/max stack      → need O(1) extremum alongside
   two stacks         → build a queue (amortized O(1))

STEP 3 — DECIDE WHAT TO STORE
   characters/brackets, operands, or INDICES (when you need positions/distances).
   For monotonic: maintain increasing or decreasing order — choose >, ≥ carefully.

STEP 4 — PROCESS WITH PUSH/POP RULES
   push on "open"/each element; pop on "close"/while-the-invariant-breaks.
   Use a Python list (append/pop) — never insert(0)/pop(0).

STEP 5 — HANDLE EDGES & VERIFY
   Empty pops, the FINAL empty check (parentheses), no-answer defaults (-1),
   operand order, ties. Confirm O(n) for monotonic (push/pop once each).
```

---

## 13. Practice Problems

### Easy
1. **Valid Parentheses.** *Why here:* the canonical matching/nesting problem. *Key insight:* push openers, pop+match on closers, **stack must end empty**.
2. **Baseball Game / Backspace String Compare.** *Why here:* simple "process most-recent" stack simulation. *Key insight:* push/pop based on the current token; compare resulting stacks.
3. **Remove All Adjacent Duplicates in String.** *Why here:* cancellation via stack top. *Key insight:* pop when the incoming char equals the top, else push.
4. **Min Stack.** *Why here:* augmenting a stack for O(1) min. *Key insight:* store `(value, min_so_far)` pairs.

### Medium
5. **Evaluate Reverse Polish Notation.** *Why here:* operand-stack evaluation. *Key insight:* on an operator, pop two operands (mind order), apply, push result.
6. **Daily Temperatures / Next Greater Element II.** *Why here:* the monotonic-stack starter (with the circular variant). *Key insight:* keep a decreasing stack of indices; resolve on a larger value.
7. **Decode String (`3[a2[c]]`).** *Why here:* nested structure → stacks of counts and partial strings. *Key insight:* push context on `[`, pop and expand on `]`.
8. **Simplify Path / Basic Calculator II.** *Why here:* parsing with a stack (path segments / pending terms). *Key insight:* push segments or numbers; handle operators/precedence as you scan.
9. **Asteroid Collision.** *Why here:* stack simulation with directional rules. *Key insight:* resolve collisions against the top before pushing.

### Hard
10. **Largest Rectangle in Histogram.** *Why here:* the flagship monotonic-stack problem. *Key insight:* keep an increasing stack of bar indices; when a shorter bar appears, pop and compute width spans.
11. **Trapping Rain Water (stack approach).** *Why here:* monotonic stack accumulating trapped water layer by layer. *Key insight:* pop a "valley," water bounded by `min(left, right) − height`.
12. **Basic Calculator (with parentheses).** *Why here:* full expression evaluation with sign/paren handling via a stack. *Key insight:* push the running result and sign on `(`, restore on `)`.
13. **Implement Queue using Stacks.** *Why here:* the two-stack amortized trick (Topic 08). *Key insight:* push to `in`; when popping, transfer to `out` once and serve from there → amortized O(1).

**Difficulty progression:** Easy = plain push/pop simulations and one augmentation (Min Stack) → Medium = monotonic stacks and stack-based parsing of nested structure → Hard = histogram/rain-water monotonic reasoning and full expression evaluation with parentheses.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Stack = **LIFO**; `push`/`pop`/`peek` all **O(1)**; it's an **ADT** over an array or linked list.
- Python: a **`list` is a stack** — `append`/`pop()` (the **end**); never `insert(0)`/`pop(0)`.
- **Three roles:** matching/nesting, reversal, deferred state (undo/DFS).
- **Monotonic stack** → "next greater/smaller", histogram, rain water — **O(n)** (each element pushed/popped once).
- **Recursion is a stack** → convert to iterative DFS with an explicit stack.

### ⏳ 5-Minute Revision
- **Ops & costs:** push/pop/peek/is_empty O(1); search O(n); space O(n). Array-backed (compact, occasional resize) vs linked-backed (no resize, guaranteed O(1)).
- **Parentheses:** push openers, pop+match on closers, **end empty** ⇒ valid (Dyck words; counts = **Catalan** `C_n`).
- **Postfix eval:** operands stack; operator → pop two (order matters), apply, push.
- **Monotonic stack:** maintain increasing/decreasing order; pop while the new element dominates; store **indices** for positions; amortized **O(n)**.
- **Min stack:** store `(value, min_so_far)` for O(1) `getMin`.
- **Two stacks → a queue** (amortized O(1) dequeue). **Call stack** ⇄ recursion ⇄ iterative DFS.
- **Traps:** empty pop; missing final empty check; operand order; `>` vs `≥`; using front of a list.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Balanced brackets | push openers, pop+match closers, **return `not stack`**. |
| "Next greater/smaller" | **monotonic stack** of indices; O(n). |
| Largest rectangle / rain water | monotonic stack; pop to compute spans/valleys. |
| Evaluate postfix | operand stack; `b=pop(); a=pop()`; apply; push. |
| O(1) minimum | store `(value, running_min)` pairs. |
| Iterative DFS | explicit stack replaces recursion. |
| Build a queue | two stacks (`in`/`out`), amortized O(1). |
| Python stack | `list.append` / `list.pop()` — the end, O(1). |
| Decode/simplify nested | stack of contexts; pop on the closing token. |

**Golden rules:**
1. **LIFO, all ops O(1)** — push/pop/peek at one end.
2. **Python `list` is your stack** — use the **end** (`append`/`pop()`), never the front.
3. **Matching/nesting → push on open, pop on close, end empty.**
4. **"Next greater/smaller" → monotonic stack**, O(n) by push-once/pop-once.
5. **Recursion ⇄ stack** — flatten deep recursion into an explicit stack-based loop.

---

*End of Topic 07 — Stacks. Type `CONTINUE` for Topic 08 — Queues (FIFO, why a naive list is O(n) and `deque`/circular buffers fix it, the two-stack queue, and the gateway to BFS in Topic 18).*
