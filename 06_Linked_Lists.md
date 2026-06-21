# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01 | Big-O Analysis | ✅ done |
| 02 | Recursion | ✅ done |
| 03 | Arrays | ✅ done |
| 04 | Strings | ✅ done |
| 05 | Hashing | ✅ done |
| **06** | **Linked Lists** | ✅ **this file** |
| 07 | Stacks | ⬜ next (type `CONTINUE`) |
| 08–37 | … (Queues → Mathematical Algorithms) | ⬜ |

---

# Topic 06 — Linked Lists

> The array's mirror image. Where an array gives **O(1) access but O(n) edits**, a linked list gives **O(1) edits at a known node but O(n) access** — because elements live scattered in memory, **chained by pointers** instead of packed contiguously. Linked lists are also the conceptual seed of trees and graphs (nodes + references), and they back stacks, queues, deques, hash-table chaining, and LRU caches. Two techniques — **iterative reversal** and **fast/slow pointers** — unlock most interview questions here.

---

## 1. What Is It?

### Formal definition
A **linked list** is a linear collection of **nodes**, where each node stores **data** plus one or more **references (pointers)** to other nodes. Unlike an array, the nodes are **not** stored in contiguous memory — they can be anywhere, stitched together by the pointers. Access begins at a **head** reference and proceeds by **following pointers** node to node.

### Intuition
Think of a **scavenger hunt**: you start at the first clue (`head`), and each clue tells you *only* where the next clue is. To reach the 5th clue you must visit clues 1–4 first — there's no way to jump straight there. That "follow the chain" access is exactly why linked lists are O(n) to index but O(1) to splice.

### Real-world analogy
- **Train cars coupled together** — each car is linked to the next; to add/remove a car you just re-couple two joints (O(1)), but to reach car #20 you walk through cars 1–19.
- **A conga line** — each dancer holds the next; insert someone by having two people re-grip.
- **A chain of paperclips** — open one joint to insert/remove a clip anywhere.

### Why it exists
1. **O(1) insertion/deletion at a known position** — no shifting of other elements (the array's pain point), just pointer rewiring.
2. **Truly dynamic size** — grows/shrinks one node at a time; **no resizing, no amortized copies** ever.
3. **The opposite trade-off from arrays** — choose it when you do many splices and few random accesses, or when element count is wildly unpredictable.
4. **Foundational shape** — "node holding data + references" generalizes directly to **trees** (Topic 11) and **graphs** (Topic 17).

---

## 2. Core Theory

### 2.1 The node — the atom of a linked list
- **Singly linked node:** `data` + `next` (reference to the following node, or `None` at the end).
- **Doubly linked node:** `data` + `next` + `prev` (reference to the preceding node) → lets you walk **both directions** and delete a known node in O(1).

A **head** reference marks the first node; an optional **tail** reference marks the last (enabling O(1) append). The last node's `next` is `None` (or, for circular lists, points **back to the head**).

### 2.2 The fundamental trade-off (the list's personality)
- **No contiguous memory ⇒ no address arithmetic ⇒ no O(1) random access.** Reaching index `i` means traversing `i` pointers → **O(n)**.
- **But editing at a node you already hold is O(1)** — you rewire a constant number of pointers; nothing shifts.

| | Array (Topic 03) | Linked list |
|---|---|---|
| Access by index | **O(1)** | O(n) |
| Insert/delete at a **known** position | O(n) (shift) | **O(1)** (rewire) |

This is the single most important comparison in the topic — they optimize **opposite** operations.

### 2.3 Why linked lists are slower than their Big-O suggests
- **Memory overhead:** every element carries one (or two) extra pointer(s) — more memory than a packed array.
- **Cache hostility:** nodes are scattered, so traversal is **pointer chasing** — frequent cache misses. An array scan of the same length can be **many times faster** in wall-clock despite identical O(n) (Topic 03 §2.3). *In practice, prefer arrays/`deque` unless you specifically need cheap middle splicing.*

### 2.4 The variants

| Type | Each node has | Enables |
|---|---|---|
| **Singly** | `next` | forward traversal; minimal memory |
| **Doubly** | `next` + `prev` | bidirectional traversal; **O(1) delete of a known node**; O(1) tail removal |
| **Circular (singly/doubly)** | last `next` → head | round-robin / cyclic iteration; no `None` terminator |

### 2.5 Sentinel / dummy nodes (the edge-case eliminator)
A **dummy head** (and sometimes a dummy tail) is a placeholder node *before* the real first node. It means the "first node" is never a special case — insertion/deletion at the front uses the **same** code as the middle. This single trick removes a huge class of `None`/head bugs. (Doubly linked lists with dummy head **and** tail are the cleanest to implement.)

### 2.6 Invariants worth stating
- `head` points to the first node, or is `None` for an empty list.
- Following `next` from `head` eventually reaches `None` — **unless there's a cycle** (which is itself a thing you detect, §6.2/§11.1).
- For a doubly linked list: `node.next.prev is node` and `node.prev.next is node` for every interior node (the back-pointers stay consistent).

---

## 3. Visual Understanding

### 3.1 A node, and a singly linked list
```
one node:        ┌──────┬──────┐
                 │ data │ next │
                 │  7   │  •───┼──▶ (next node or None)
                 └──────┴──────┘

singly list:
head
 │
 ▼
┌───┬───┐   ┌───┬───┐   ┌───┬───┐   ┌───┬──────┐
│ 7 │ •─┼──▶│ 3 │ •─┼──▶│ 9 │ •─┼──▶│ 5 │ None │
└───┴───┘   └───┴───┘   └───┴───┘   └───┴──────┘
```

### 3.2 Doubly linked list (back-pointers in both directions)
```
        ┌────┬───┬────┐    ┌────┬───┬────┐    ┌────┬───┬────┐
None ◀──┤prev│ 7 │next├───▶│prev│ 3 │next├───▶│prev│ 9 │next├──▶ None
        │    │   │    │◀───┤    │   │    │◀───┤    │   │    │
        └────┴───┴────┘    └────┴───┴────┘    └────┴───┴────┘
```

### 3.3 Circular linked list
```
┌───┬───┐   ┌───┬───┐   ┌───┬───┐
│ 7 │ •─┼──▶│ 3 │ •─┼──▶│ 9 │ •─┼──┐
└───┴───┘   └───┴───┘   └───┴───┘  │
  ▲                                │
  └────────────────────────────────┘   (last.next → head; no None)
```

### 3.4 Insertion — order of pointer assignment is everything
```
insert value 4 AFTER the node holding 7, in  [7|•]──▶[3|•]──▶…

  1) create new node:        [4|•]
  2) new.next = cur.next     [4|•]──▶[3]      ← FIRST link new to the rest
  3) cur.next  = new          [7|•]──▶[4|•]──▶[3|•]──▶…

⚠ If you do step 3 before step 2, you OVERWRITE 7.next and lose [3]→… forever.
```

### 3.5 Deletion — splice the node out
```
delete the node after 7 in  [7|•]──▶[4|•]──▶[3|•]

  cur.next = cur.next.next        [7|•]──────────▶[3|•]
                                          (the [4] node is now unreachable → GC'd)
```

### 3.6 Array vs linked list, at a glance
```
ARRAY (contiguous)              LINKED LIST (scattered + pointers)
┌──┬──┬──┬──┐                   [7|•]→ … →[3|•]→ … →[9|•]→ … →[5|∅]
│7 │3 │9 │5 │                   (nodes anywhere in memory)
└──┴──┴──┴──┘
base+i → O(1) access            walk from head → O(n) access
insert middle → shift O(n)      insert at known node → O(1) rewire
great cache locality            poor cache locality (pointer chasing)
```

---

## 4. Python Implementation

> Python has **no built-in linked list type**. You define a `Node`/`ListNode` class. (For queue/stack/deque needs, `collections.deque` is a doubly-linked list of fixed-size blocks — O(1) at both ends, but O(n) to index.)

### 4.1 Beginner — node + a singly linked list with core ops

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class LinkedList:
    def __init__(self):
        self.head = None
        self.size = 0

    def push_front(self, val):           # O(1): new node becomes head
        self.head = ListNode(val, self.head)
        self.size += 1

    def push_back(self, val):            # O(n) without a tail pointer
        node = ListNode(val)
        if not self.head:
            self.head = node
        else:
            cur = self.head
            while cur.next:              # walk to the last node
                cur = cur.next
            cur.next = node
        self.size += 1

    def find(self, val):                 # O(n): linear traversal
        cur = self.head
        while cur:
            if cur.val == val:
                return cur
            cur = cur.next
        return None

    def delete(self, val):               # O(n): dummy node kills the head special-case
        dummy = ListNode(0, self.head)
        prev, cur = dummy, self.head
        while cur:
            if cur.val == val:
                prev.next = cur.next     # unlink cur
                self.head = dummy.next
                self.size -= 1
                return True
            prev, cur = cur, cur.next
        return False

    def __iter__(self):                  # Pythonic traversal
        cur = self.head
        while cur:
            yield cur.val
            cur = cur.next
```

### 4.2 Interview — the two must-know techniques

```python
# (A) REVERSE a singly linked list — iterative, O(n) time, O(1) space  ★the classic★
def reverse(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next      # 1) SAVE the next node before we clobber the link
        cur.next = prev     # 2) reverse this node's pointer
        prev = cur          # 3) advance prev
        cur = nxt           # 4) advance cur
    return prev             # prev is the new head

# (A') Reverse — recursive (O(n) time, O(n) stack)
def reverse_rec(head):
    if not head or not head.next:
        return head
    new_head = reverse_rec(head.next)
    head.next.next = head   # the node ahead now points back to us
    head.next = None        # we become the new tail
    return new_head

# (B) FAST/SLOW pointers (Floyd's): cycle detection
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next            # tortoise: 1 step
        fast = fast.next.next       # hare: 2 steps
        if slow is fast:            # they meet ⇒ cycle
            return True
    return False                    # fast hit None ⇒ no cycle

# (B') Find the START of the cycle (Floyd, phase 2)
def cycle_start(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:                 # meeting point
            slow = head                  # reset one pointer to head
            while slow is not fast:      # advance both 1 step → meet at cycle start
                slow, fast = slow.next, fast.next
            return slow
    return None

# (B'') Middle node, and Nth-from-end — one pass each
def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    return slow                          # for even length, the 2nd middle

def nth_from_end(head, n):
    fast = slow = head
    for _ in range(n):                   # advance fast n steps ahead...
        fast = fast.next
    while fast:                          # ...then move both until fast falls off
        fast, slow = fast.next, slow.next
    return slow                          # slow is now n from the end
```

### 4.3 Optimized — dummy-node merge & `deque`

```python
# Merge two SORTED lists — dummy head + tail pointer (clean, O(n+m))
def merge_sorted(l1, l2):
    dummy = tail = ListNode()            # dummy avoids head special-casing
    while l1 and l2:
        if l1.val <= l2.val:
            tail.next, l1 = l1, l1.next  # splice the smaller node
        else:
            tail.next, l2 = l2, l2.next
        tail = tail.next
    tail.next = l1 or l2                 # attach whatever remains
    return dummy.next

# When you really just need O(1) ends, use the stdlib doubly-linked deque
from collections import deque
dq = deque([1, 2, 3])
dq.appendleft(0)    # O(1) front insert
dq.append(4)        # O(1) back insert
dq.popleft()        # O(1) front remove
# (dq[i] is O(n) — deque is NOT for random access)
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| **Dummy/sentinel node** | `dummy = ListNode(0, head)` → front insert/delete uses the same code as the middle |
| `prev, cur = cur, cur.next` | simultaneous (tuple) assignment — safe pointer advancement, no temp needed |
| **Save `cur.next` before rewiring** ⚠️ | the #1 reversal bug — lose it and you orphan the rest of the list |
| `is` vs `==` for nodes | use `is` to compare **node identity** (same object), not `==` |
| Fast/slow loop guard `while fast and fast.next` | prevents `None.next` errors on even/odd lengths |
| `collections.deque` | doubly-linked, O(1) ends; **O(n) indexing** — don't use for random access |
| no built-in list type | you implement `Node`; interviewers expect this |
| recursion depth on long lists ⚠️ | recursive list ops are O(n) stack → `RecursionError` past ~1000; prefer iterative |

---

## 5. Complexity Analysis

| Operation | Singly | Doubly | Array (compare) | Why |
|---|---|---|---|---|
| Access / search by index | O(n) | O(n) | **O(1)** access | must traverse from head |
| Insert at **head** | **O(1)** | **O(1)** | O(n) | rewire head pointer |
| Insert at **tail** (with tail ptr) | **O(1)** | **O(1)** | O(1) amort. | rewire tail |
| Insert at tail (no tail ptr) | O(n) | O(n) | O(1) amort. | walk to the end |
| Insert **after a known node** | **O(1)** | **O(1)** | O(n) | constant pointer rewiring |
| Delete **head** | **O(1)** | **O(1)** | O(n) | move head forward |
| Delete a **known node** | O(n)* | **O(1)** | O(n) | *singly: must find `prev`; doubly has it |
| Delete **tail** | O(n) | **O(1)**† | O(1) | †doubly with tail+prev; singly must find prev |
| Reverse | O(n) | O(n) | O(n) | one pass rewiring |

**Space:** O(n) for `n` nodes, with **O(1) overhead per node** for the pointer(s) (doubly = 2 pointers).

**Why the asymmetry mirrors arrays:** with no contiguity there's no formula to jump to index `i`, so *finding* anything is O(n); but once you *hold* a node, splicing touches only a constant number of pointers, so *editing* is O(1). The one subtlety: deleting a **known node in a singly list** is O(n) because you need its predecessor (a doubly linked list stores `prev`, making it O(1)).

**Singly vs doubly:**

| | Singly | Doubly |
|---|---|---|
| Memory/node | 1 pointer | 2 pointers |
| Traverse | forward only | both directions |
| Delete known node | O(n) (find prev) | **O(1)** |
| Use when | memory-tight, forward-only | frequent deletes / bidirectional (LRU, deque) |

---

## 6. Dry Runs

### 6.1 Iterative reversal of `1 → 2 → 3 → None`

```
prev=None, cur=1
step1: nxt=2 ; 1.next=None ; prev=1 ; cur=2     state:  None←1     2→3→None
step2: nxt=3 ; 2.next=1    ; prev=2 ; cur=3     state:  None←1←2   3→None
step3: nxt=None;3.next=2   ; prev=3 ; cur=None  state:  None←1←2←3
loop ends (cur is None) → return prev=3
result: 3 → 2 → 1 → None        (O(n) time, O(1) space)
```

### 6.2 Floyd's cycle detection on `1→2→3→4→5→(back to 3)`

```
move slow +1, fast +2 each step:
       slow:  1   2   3   4   5   3 ...
       fast:  1   3   5   4   3   5 ...
step where slow=fast inside the loop ⇒ CYCLE exists.
(If the list ended, fast or fast.next would hit None first ⇒ no cycle.)

Phase 2 (find start): on meeting, reset slow=head; advance both by 1;
they re-meet exactly at node 3 — the cycle's entry point (proof in §11.1).
```

### 6.3 Insertion rewiring (`insert 4 after 7` in `7→3`)

```
start:           7 → 3
new = [4]
new.next = 7.next    →  4 → 3      (link new node to the remainder FIRST)
7.next   = new       →  7 → 4 → 3  (now redirect 7)
done:            7 → 4 → 3
```

---

## 7. Patterns Recognition

### 7.1 The signature linked-list techniques

| Technique | Trigger / use | How |
|---|---|---|
| **Fast/slow (runner) pointers** | "cycle?", "middle", "nth from end", "is it a palindrome" | two pointers at different speeds/offsets, one pass |
| **In-place reversal** | "reverse", "reorder", "swap in groups of k", "palindrome check" | rewire `next` pointers with a `prev`/`cur` walk |
| **Dummy/sentinel node** | any insert/delete that might touch the head; "merge", "remove nodes" | a placeholder before head unifies edge cases |
| **Two-pointer merge** | "merge two sorted lists", "merge k lists" | dummy + tail, splice the smaller head each step |
| **Gap/offset two pointers** | "remove nth from end", "find intersection" | advance one pointer `k` ahead, then move together |

### 7.2 Keywords & hidden clues
- "**cycle / loop / does it terminate**" → fast & slow pointers (Floyd's).
- "**middle of the list**" → fast/slow (fast hits end as slow hits middle).
- "**nth node from the end**" → gap pointers (advance one `n` ahead).
- "**reverse / reorder / swap pairs / k-group**" → in-place reversal.
- "**merge / sort a linked list**" → dummy-node merge (merge sort fits lists perfectly — no random access needed).
- "**O(1) space**, can't use an array copy" → pointer manipulation, not conversion to a list.
- "**palindrome linked list**" → find middle (fast/slow) → reverse second half → compare.

### 7.3 The golden linked-list rules
> **Use a dummy node** whenever the head might change — it deletes the special case. **Always save `next` before you rewire it.** And when you see "cycle / middle / nth-from-end," reach for **two pointers** before anything else.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Reverse a linked list"** (iterative *and* recursive) — the most common linked-list question; know both, and that iterative is O(1) space.
- **"Detect a cycle"** / **"find the cycle's start"** — Floyd's tortoise-and-hare; be ready to *explain why it works*.
- **"Find the middle node"** — fast/slow in one pass.
- **"Merge two sorted lists"** — dummy + tail splicing.
- **"Remove the nth node from the end"** — gap pointers, single pass.

### 8.2 Follow-up questions to anticipate
- "Do it in **O(1) extra space**" → in-place pointer work, not array conversion.
- "Do it **recursively** / **iteratively**" → know the other form.
- "What if it's **doubly linked** / **circular**?" → deletion becomes O(1); circular changes the termination check.
- "Why does **Floyd's** meeting point + head find the cycle start?" → the distance argument (§11.1).
- "**Array or linked list** for this use case?" → access-heavy → array; splice-heavy/unknown size → list.

### 8.3 Edge cases to handle proactively
- **Empty list** (`head is None`) and **single node**.
- **Two nodes** (off-by-one in fast/slow and reversal).
- **Operating on the head/tail** — where dummy nodes save you.
- **Even vs odd length** (which "middle" do you return?).
- **A cycle present** when you assumed termination (guard your loops).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Overwriting `cur.next` before saving it (reversal) | `nxt = cur.next` **first**, then rewire |
| Special-casing the head everywhere | use a **dummy node** |
| `None.next` / `None.val` dereference | guard loops: `while fast and fast.next` |
| Singly-list "delete a node" needing `prev` you don't have | traverse for `prev` (O(n)), or use the copy-next-value trick (not valid for the tail) |
| Off-by-one in nth-from-end | advance the lead pointer **exactly `n`** steps |
| Infinite loop on a circular/cyclic list | detect cycles or bound the traversal |
| Using `==` to compare nodes | use `is` (identity) |
| Recursion on a very long list | O(n) stack → `RecursionError`; go iterative |

### 8.5 Phrases that score points
- "I'll use a **dummy head** so head insertion/deletion isn't a special case."
- "Reversal is **O(n) time, O(1) space** — I just rewire `next` with a `prev`/`cur` walk."
- "**Fast and slow pointers** detect the cycle; resetting one to the head finds its start."
- "For a **doubly linked** list, deleting a known node is **O(1)** because we have `prev`."

---

## 9. Variations

### 9.1 Singly vs doubly vs circular — when to pick which
- **Singly:** least memory, forward-only; default for stacks and simple queues.
- **Doubly:** bidirectional + O(1) delete of a known node; the basis of **deques** and **LRU caches**.
- **Circular:** round-robin schedulers, ring buffers, "next player" turn logic.

### 9.2 With / without a tail pointer
Keeping a **tail** reference makes `push_back` O(1) instead of O(n) — essential for queue-like use.

### 9.3 Sentinel nodes (head and tail)
A doubly linked list with **both** a dummy head and dummy tail has *no* `None`-edge cases at all — every insert/delete is uniform. This is the cleanest production implementation.

### 9.4 Skip list (probabilistic, O(log n)) — a bridge to balanced trees
A **skip list** layers multiple linked lists with "express lanes" that skip many nodes, giving **expected O(log n)** search/insert/delete — a simpler-to-implement alternative to balanced BSTs (Topic 13). Redis sorted sets use them.

### 9.5 XOR linked list (memory micro-trick)
A doubly linked list that stores `prev XOR next` in one field instead of two pointers — halves pointer memory at the cost of clarity and language support. Niche, but a fun "can you save memory?" answer.

### 9.6 Trade-offs at a glance

| Want | Choose |
|---|---|
| O(1) random access | **array** (not a linked list) |
| Cheap insert/delete in the middle (holding the node) | linked list |
| O(1) both ends | doubly linked list / `deque` |
| Ordered + O(log n) search, simple to code | skip list |
| Round-robin iteration | circular list |

---

## 10. Connections

```
LINKED LISTS (Topic 06)  ── nodes + pointers, the array's mirror image ──┐
   │                                                                      │
   ├── CONTRASTS with Arrays (03): O(1) edit / O(n) access  (vice versa)  │
   │                                                                      │
   ├── + Two Pointers (30): fast/slow (Floyd), gap pointers, reversal     │
   │                                                                      │
   ├── BACKS other structures:                                            │
   │     Stacks (07) / Queues (08) / Deques (09) — list-based versions    │
   │     Hash-table CHAINING (05) — buckets are linked lists              │
   │     LRU cache — hash map + doubly linked list                        │
   │     Graph ADJACENCY LISTS (17) — each vertex → list of neighbors     │
   │                                                                      │
   ├── GENERALIZES to:                                                    │
   │     Trees (11): a node with multiple child pointers                  │
   │     Graphs (17): nodes with arbitrary reference sets                 │
   │                                                                      │
   └── Skip list → Balanced Trees (13): probabilistic O(log n) ordering   │
```

**Mantra:** *Holding the node and need to splice? O(1) — linked list shines. Need the i-th element fast? O(n) — you wanted an array. See "cycle / middle / nth-from-end / reverse"? Two pointers.*

---

## 11. Mathematical Foundation

### 11.1 Floyd's cycle detection — *why* it works (the proof)
**Detection.** Slow moves 1 node/step, fast moves 2. If there's a cycle, fast enters it and then **gains one node on slow every step**; the gap shrinks by 1 each step, so it must hit 0 — they **meet** inside the cycle. (If there's no cycle, fast reaches `None`.) This terminates in **O(n)** steps.

**Finding the cycle's start.** Let:
- `a` = number of nodes from `head` to the cycle's entry,
- `L` = cycle length,
- the pointers meet `b` nodes into the cycle (measured from the entry).

When they meet, slow has traveled `a + b`; fast has traveled `a + b + kL` for some `k ≥ 1` (it lapped the cycle `k` extra times). Since fast moved exactly twice as far:
```
2(a + b) = a + b + kL   ⟹   a + b = kL   ⟹   a = kL − b
```
Now reset one pointer to `head` and advance **both by 1**:
- From `head`, after `a` steps you're at the **cycle entry**.
- From the meeting point (`b` into the cycle), after `a = kL − b` steps you're at position `b + (kL − b) = kL ≡ 0 (mod L)` — also the **cycle entry**.

So they re-meet exactly at the entry. ∎ This is why the two-phase tortoise-and-hare pinpoints the cycle start in O(n) time and **O(1) space**.

### 11.2 Reference semantics (the mental model for pointer code)
A variable holding a node is a **reference** to a heap object, not the object itself. `b = a` makes `b` point to the *same* node; `a.next = x` mutates that shared node. Reversal/merge code is just **disciplined reassignment of these references** — which is why "save `next` before overwriting it" matters: once you overwrite the only reference to the rest of the list, those nodes become unreachable (and get garbage-collected).

### 11.3 Why access is Θ(n) (no closed-form jump)
An array gets O(1) access from `addr = base + i·size`. A linked list has **no such formula** — nodes are scattered, so the only way to reach index `i` is to dereference `i` pointers in sequence: a sum of `i` constant steps → **Θ(i)**, worst case **Θ(n)**. That missing arithmetic *is* the entire difference between the two structures.

### 11.4 Traversal counting
Visiting every node is exactly `n` pointer-follows → **Θ(n)**. Most list algorithms (length, search, reverse, merge of total length `n`) are a single such pass, hence Θ(n) time; the clever ones (fast/slow) still make O(n) total moves but answer questions (middle, cycle, nth-from-end) in **one** pass with **O(1)** extra space.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS A LINKED LIST RIGHT (OR GIVEN)?
   Many splices / unknown, fluctuating size, no random access needed → list.
   Need indexed access → an array/deque is probably better. (Often the input
   is a list and the challenge is doing it in O(1) space.)

STEP 2 — RECOGNIZE THE PATTERN
   cycle / middle / nth-from-end / palindrome → fast/slow or gap pointers
   reverse / reorder / k-group            → in-place reversal
   merge / sort                           → dummy-node splicing
   front/head edits                       → add a dummy node

STEP 3 — SET UP POINTERS & A DUMMY
   Create `dummy = ListNode(0, head)` if the head can change.
   Decide your pointers (prev/cur, slow/fast, lead/trail) and their start offsets.

STEP 4 — WALK & REWIRE CAREFULLY
   Always SAVE `cur.next` before reassigning it.
   Guard loops against None: `while fast and fast.next`.
   Advance with tuple assignment: `prev, cur = cur, cur.next`.

STEP 5 — HANDLE EDGES & VERIFY
   Empty / single / two nodes / even-odd length / cycle present.
   Re-derive time and SPACE (aim O(1) extra for pointer problems). Return the
   right head (often `dummy.next` or `prev`).
```

---

## 13. Practice Problems

### Easy
1. **Reverse Linked List.** *Why here:* the foundational pointer-rewiring drill. *Key insight:* `prev`/`cur` walk, save `next` first; O(1) space.
2. **Middle of the Linked List.** *Why here:* the simplest fast/slow application. *Key insight:* fast moves 2× → slow lands at the middle.
3. **Linked List Cycle.** *Why here:* introduces Floyd's tortoise-and-hare. *Key insight:* a faster pointer laps a slower one iff there's a cycle.
4. **Merge Two Sorted Lists.** *Why here:* the dummy-node + tail splicing template. *Key insight:* attach the smaller head each step; a dummy removes the head special case.
5. **Remove Duplicates from Sorted List.** *Why here:* basic in-place unlinking. *Key insight:* skip a node by `cur.next = cur.next.next`.

### Medium
6. **Remove Nth Node From End.** *Why here:* the gap two-pointer + dummy. *Key insight:* lead pointer goes `n` ahead, then move both; dummy handles removing the head.
7. **Add Two Numbers (digits in lists).** *Why here:* simultaneous traversal with carry — classic. *Key insight:* dummy head, propagate carry, handle unequal lengths and a final carry.
8. **Reorder List / Palindrome Linked List.** *Why here:* composes find-middle + reverse-second-half + merge/compare. *Key insight:* three known techniques chained together.
9. **Odd–Even Linked List / Partition List.** *Why here:* maintaining two sublists and stitching them. *Key insight:* build separate chains with dummies, then join.
10. **Swap Nodes in Pairs.** *Why here:* careful local rewiring (often recursive). *Key insight:* relink each adjacent pair; a dummy anchors the new head.

### Hard
11. **Reverse Nodes in k-Group.** *Why here:* in-place reversal generalized to fixed blocks with leftover handling. *Key insight:* reverse each k-block, reconnecting boundaries; verify k nodes remain before reversing.
12. **Merge k Sorted Lists.** *Why here:* combines list merging with a **min-heap** (Topic 10). *Key insight:* heap of the k current heads → repeatedly pop the smallest, push its successor → O(N log k).
13. **Copy List with Random Pointer / LRU Cache.** *Why here:* hashing + linked lists together. *Key insight (copy):* map original→clone to wire up `random`; *(LRU):* hash map for O(1) access + doubly linked list for O(1) recency updates.

**Difficulty progression:** Easy = a single technique (one reversal, one fast/slow pass, one splice) → Medium = a dummy plus offset pointers, or *composing* two techniques → Hard = block-wise reversal, list+heap, and list+hash-map composite designs.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Linked list = **nodes + pointers**, scattered in memory → **O(1) edit at a known node, O(n) access** (the array's mirror image).
- **Singly** (`next`) vs **doubly** (`next`+`prev`, O(1) known-node delete) vs **circular**.
- **Two techniques rule:** **iterative reversal** (O(1) space) and **fast/slow pointers** (cycle, middle, nth-from-end).
- **Dummy node** removes head edge cases; **always save `next` before rewiring**.
- Python: no built-in list type; `deque` is a doubly-linked list (O(1) ends, O(n) index).

### ⏳ 5-Minute Revision
- **Trade-off:** no contiguity ⇒ no O(1) index (must traverse), but splicing rewires O(1) pointers. Poor cache locality → slower than arrays in practice.
- **Costs:** access/search O(n); insert/delete at head O(1), at tail O(1) *with* tail ptr; delete known node O(1) doubly / O(n) singly (needs prev). Space O(n) + O(1)/node.
- **Reversal:** `prev=None,cur=head; while cur: nxt=cur.next; cur.next=prev; prev=cur; cur=nxt; return prev`.
- **Floyd's:** slow+1/fast+2 meet ⇒ cycle; reset one to head, step both → meet at cycle start (because `a = kL − b`).
- **Patterns:** fast/slow (cycle/middle/nth) · in-place reversal (reorder/k-group/palindrome) · dummy-node merge (sorted lists) · gap pointers (nth-from-end).
- **Traps:** clobbering `next`; head special cases (use dummy); `None.next` (guard `while fast and fast.next`); `==` vs `is`; recursion depth on long lists.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Head may change (insert/delete front, merge, remove) | use a **dummy node**. |
| Reverse | `prev`/`cur` walk; **save `next` first**; O(1) space. |
| Cycle? / cycle start? | **Floyd's** fast/slow; reset to head to find the start. |
| Middle node | fast/slow, one pass. |
| Nth from end | lead pointer `n` ahead, then move both. |
| Palindrome list | find middle → reverse 2nd half → compare. |
| Merge sorted lists | dummy + tail, splice smaller head. |
| Merge k lists | min-**heap** of heads → O(N log k). |
| Delete a known node | doubly → O(1) (`prev` available); singly → O(n) (find prev). |
| Need random access | it's an **array** you want, not a linked list. |

**Golden rules:**
1. **O(1) edit at a known node, O(n) access** — the exact opposite of an array.
2. **Save `cur.next` before you overwrite it** (or orphan the list).
3. **Dummy nodes** eliminate head/tail special cases.
4. **Two pointers** (fast/slow, gap) solve cycle / middle / nth-from-end in one O(1)-space pass.
5. **Doubly linked** buys O(1) known-node deletion (and powers deques/LRU).

---

*End of Topic 06 — Linked Lists. Type `CONTINUE` for Topic 07 — Stacks (LIFO, array vs linked-list backing, the call stack revisited, and the monotonic-stack pattern that cracks "next greater element" problems) — the first of the linear ADTs built directly on Topics 03 and 06.*
