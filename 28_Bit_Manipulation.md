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
| 24–27 | DP · Greedy · Backtracking · Divide & Conquer | ✅ done |
| **28** | **Bit Manipulation** | ✅ **this file** |
| 29 | Sliding Window | ⬜ next (type `CONTINUE`) |
| 30–37 | … (Two Pointers → Mathematical Algorithms) | ⬜ |

---

# Topic 28 — Bit Manipulation

> **Treat a number as a row of switches and flip them directly.** Bit manipulation operates on the **binary representation** of integers with the bitwise operators (**AND, OR, XOR, NOT, shifts**), enabling computations that are extremely fast, memory-compact, and sometimes startlingly elegant. Master the handful of **single-bit operations**, the two power identities (`x & -x`, `x & (x-1)`), and the **XOR-pairing** trick, and a whole class of problems — single number, power-of-two, bit counting, subset enumeration — collapses to a line or two. (This is the engine behind Fenwick trees (16) and bitmask DP (24).)

---

## 1. What Is It?

### Formal definition
**Bit manipulation** is computing directly on the **binary representation** of integers using **bitwise operators** — AND (`&`), OR (`|`), XOR (`^`), NOT (`~`), and left/right shifts (`<<`, `>>`) — rather than treating numbers only as abstract values. It lets you **test, set, clear, toggle, and combine individual bits** to perform tasks efficiently or to encode compact state.

### Intuition
A number *is* a sequence of bits — a row of on/off switches. Bit manipulation flips and tests those switches directly. Where ordinary arithmetic asks "what is this value?", bit tricks ask "which bits are on, and how do two patterns combine?" — and because hardware does these operations in a **single instruction**, they're as fast as computation gets.

### Real-world analogy
- **A row of light switches** — each bit is one switch, independently on or off.
- **Unix file permissions** — read/write/execute as three bits (`rwx` = `111` = 7); combine with OR, test with AND.
- **A panel of feature toggles / flags** — pack many booleans into one integer.
- **A subset checklist** — bit `i` on means "item `i` is included."

### Why it exists
1. **Speed.** Bitwise ops are single CPU instructions — O(1) on a machine word — far faster than equivalent arithmetic or branching.
2. **Compactness.** A 64-bit integer stores 64 booleans (a **bitset**); a subset of `n` items fits in `n` bits — huge memory and cache savings.
3. **Elegance.** XOR-pairing finds the unique element in O(1) space; `x & (x-1)` counts bits; `1 << i` builds masks — clean solutions to otherwise fiddly problems.
4. **It underpins other structures/techniques** — Fenwick trees (the `i & -i` low-bit trick, Topic 16), bitmask DP (Topic 24), subset backtracking (Topic 26), hashing/bitsets (Topic 05).

---

## 2. Core Theory

### 2.1 Binary representation
A non-negative integer is `x = Σ bᵢ · 2ⁱ` with each `bᵢ ∈ {0,1}` — **base-2 positional notation**. Bit `i` (counting from 0 at the least-significant end) is the coefficient of `2ⁱ`. So `13 = 8+4+1 = 1101₂`.

### 2.2 Two's complement (signed integers)
Most systems store signed integers in **two's complement**: the negative of `x` is `~x + 1` (invert all bits, add one), and the most-significant bit is the **sign**. This representation makes addition uniform across signs — and it's exactly **why `x & -x` isolates the lowest set bit** (§11.3).

### 2.3 The six operators
| Op | Name | Bit rule | Typical use |
|---|---|---|---|
| `&` | AND | 1 iff **both** are 1 | masking (keep bits), testing a bit |
| `\|` | OR | 1 iff **either** is 1 | setting bits, combining flags |
| `^` | XOR | 1 iff bits **differ** | toggling, finding differences, **unique-element** |
| `~` | NOT | invert all bits | complement (`~x = −x−1`) |
| `<<` | left shift | `x << k = x · 2ᵏ` | build masks (`1 << i`), multiply by powers of 2 |
| `>>` | right shift | `x >> k = x // 2ᵏ` | divide by powers of 2, iterate bits |

### 2.4 The single-bit operations (memorize these)
For the `i`-th bit (0-indexed from the least significant):
```
get    (x >> i) & 1          # value of bit i (0 or 1)
test   x & (1 << i)          # nonzero iff bit i is set
set    x | (1 << i)          # turn bit i on
clear  x & ~(1 << i)         # turn bit i off
toggle x ^ (1 << i)          # flip bit i
```

### 2.5 The two power identities
- **`x & -x`** = the **lowest set bit** (as a value). E.g., `12 (1100) & -12 = 0100 = 4`. (Fenwick-tree core, Topic 16.)
- **`x & (x - 1)`** = `x` with its **lowest set bit cleared**. Subtracting 1 flips the trailing zeros and the lowest 1; ANDing removes exactly that bit. From this: **`x` is a power of two iff `x > 0 and x & (x-1) == 0`** (exactly one set bit), and repeatedly clearing the lowest set bit **counts** the set bits (Kernighan, §2.6).

### 2.6 Popcount (number of set bits)
- **Brian Kernighan's algorithm:** `while x: x &= x - 1; count += 1` → O(number of set bits) (each step removes one set bit).
- **Pythonic:** `bin(x).count('1')`, or **`x.bit_count()`** (Python 3.10+).

### 2.7 XOR — the workhorse
XOR is **addition mod 2** (over GF(2), §11.5) with the magic properties:
- `x ^ x = 0`, `x ^ 0 = x`, and it's **commutative** and **associative**.

Consequences: XOR-ing a whole list is **order-independent**, and **pairs cancel** — so the XOR of a list where every element appears twice except one leaves **just the unique element** (the *Single Number* trick), in O(n) time and **O(1) space**.

### 2.8 Masks and subset enumeration
A **mask** is a bit pattern used to extract or modify a range: `x & 0xFF` keeps the low byte; `x & ((1 << k) - 1)` keeps the low `k` bits. **Subset enumeration:** for `n` items, iterate `mask` over `0 .. 2ⁿ-1` — bit `i` set means item `i` is in the subset. (Submasks of a mask: `sub = (sub - 1) & mask`.) This is the bridge to **bitmask DP** (Topic 24) and **subset generation** (Topic 26).

---

## 3. Visual Understanding

### 3.1 Binary representation
```
13 in binary:
   bit i :  3   2   1   0
   2^i   :  8   4   2   1
   value :  1   1   0   1   →  8 + 4 + 0 + 1 = 13
   13 = 1101₂
```

### 3.2 The operators on a = 1100 (12), b = 1010 (10)
```
   a   = 1100 (12)
   b   = 1010 (10)
   a&b = 1000 (8)    keep bits set in BOTH
   a|b = 1110 (14)   bits set in EITHER
   a^b = 0110 (6)    bits that DIFFER
   a<<1= 11000 (24)  · 2      a>>1 = 110 (6)   // 2
   ~a  = …0011 = −13          (~x = −x − 1 in two's complement)
```

### 3.3 Lowest set bit and clearing it
```
x = 1100 (12)
x & -x    = 0100 (4)              ← ISOLATES the lowest set bit
x & (x-1) = 1100 & 1011 = 1000 (8) ← CLEARS the lowest set bit
repeat 'x &= x-1' until 0 ⇒ counts set bits (Kernighan): 12 → 8 → 0  (2 bits)
```

### 3.4 XOR cancellation (Single Number)
```
nums = [4, 1, 2, 1, 2]
4 ^ 1 ^ 2 ^ 1 ^ 2
  = 4 ^ (1^1) ^ (2^2)     (reorder — XOR is commutative & associative)
  = 4 ^   0   ^   0  = 4   ← pairs cancel, the unique element survives
```

### 3.5 Subsets via a bitmask (n = 3, items [a,b,c])
```
mask  bits   subset            mask  bits   subset
 0    000     {}                4    100     {c}
 1    001     {a}               5    101     {a,c}
 2    010     {b}               6    110     {b,c}
 3    011     {a,b}             7    111     {a,b,c}
bit i set ⟺ item i included → enumerates all 2³ = 8 subsets
```

---

## 4. Python Implementation

### 4.1 Single-bit operations & power tricks

```python
def get_bit(x, i):    return (x >> i) & 1            # value of bit i
def test_bit(x, i):   return (x & (1 << i)) != 0     # is bit i set?
def set_bit(x, i):    return x | (1 << i)            # turn bit i on
def clear_bit(x, i):  return x & ~(1 << i)           # turn bit i off
def toggle_bit(x, i): return x ^ (1 << i)            # flip bit i

def is_power_of_two(x):
    return x > 0 and (x & (x - 1)) == 0              # exactly one set bit

def lowest_set_bit(x):
    return x & -x                                    # value of the lowest set bit

def popcount(x):                                     # Brian Kernighan — O(set bits)
    count = 0
    while x:
        x &= x - 1                                   # clear the lowest set bit
        count += 1
    return count
# Pythonic: bin(x).count('1')  /  x.bit_count()  (3.10+)
```

### 4.2 Interview — the XOR family (single number I/II/III, missing number)

```python
# SINGLE NUMBER — every element appears twice except one; XOR cancels the pairs
def single_number(nums):
    result = 0
    for x in nums:
        result ^= x                                  # x^x=0, x^0=x → the unique survives
    return result                                    # O(n) time, O(1) space

# MISSING NUMBER (0..n with one missing) — XOR all indices AND values
def missing_number(nums):
    result = len(nums)                               # include the top index n
    for i, x in enumerate(nums):
        result ^= i ^ x                              # everything cancels but the missing
    return result

# SINGLE NUMBER III — exactly TWO elements appear once; the rest twice
def single_number_iii(nums):
    xor_all = 0
    for x in nums:
        xor_all ^= x                                 # = a ^ b (the two uniques)
    diff = xor_all & -xor_all                        # a bit where a and b DIFFER
    a = b = 0
    for x in nums:
        if x & diff: a ^= x                          # group: that bit set
        else:        b ^= x                          # group: that bit clear
    return [a, b]                                     # each group XORs to one unique

# SINGLE NUMBER II — every element appears 3× except one (bit-count mod 3)
def single_number_ii(nums):
    result = 0
    for i in range(32):                              # 32-bit assumption
        bit_sum = sum((x >> i) & 1 for x in nums)
        if bit_sum % 3:
            result |= (1 << i)
    return result - (1 << 32) if result >= (1 << 31) else result   # sign-fix
```

### 4.3 Interview — bit counting, subsets, and a sum without `+`

```python
# COUNTING BITS for 0..n — DP using the bit trick
def count_bits(n):
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)                 # bits(i) = bits(i//2) + last bit
    return dp                                        # (also: dp[i] = dp[i & (i-1)] + 1)

# ALL SUBSETS via bitmask enumeration (small n)
def all_subsets(nums):
    n = len(nums)
    out = []
    for mask in range(1 << n):                       # 0 .. 2^n − 1
        out.append([nums[i] for i in range(n) if mask & (1 << i)])
    return out

# SUM OF TWO INTEGERS without '+' (32-bit simulation in Python)
def get_sum(a, b):
    mask = 0xFFFFFFFF
    while b & mask:
        carry = (a & b) << 1                         # carry bits (both 1)
        a, b = a ^ b, carry                          # sum-without-carry, then carry
    a &= mask
    return a if a <= 0x7FFFFFFF else ~(a ^ mask)     # interpret the sign bit
```

### 4.4 Optimized — submask enumeration & Gray code

```python
# SUBMASK ENUMERATION — iterate every submask of `mask` (used in bitmask DP, Topic 24)
def submasks(mask):
    sub = mask
    while sub:
        yield sub
        sub = (sub - 1) & mask                       # next-smaller submask
    # (the empty submask 0 can be handled separately if needed)

# GRAY CODE — consecutive values differ by exactly one bit
def gray_code(n):
    return [i ^ (i >> 1) for i in range(1 << n)]     # gray(i) = i XOR (i>>1)
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `1 << i` builds a single-bit mask | the foundation of get/set/clear/toggle |
| **`x & -x`** / **`x & (x-1)`** | lowest set bit / clear lowest set bit (memorize) |
| `bin(x).count('1')` / `x.bit_count()` | popcount in Python (3.10+ for `bit_count`) |
| **arbitrary precision** ⚠️ | Python ints have **no fixed width / no overflow** |
| **32-bit simulation** ⚠️ | mask with `& 0xFFFFFFFF` and fix the sign manually |
| **`~x == -x - 1`** in Python ⚠️ | `~` flips an *infinite* bit pattern (not a fixed width) |
| **operator precedence** ⚠️ | `&`/`^`/`\|` bind **looser** than `==` — parenthesize! (`(x & 1) == 0`) |
| XOR for swap | `a ^= b; b ^= a; a ^= b` (no temp) |
| subset loop | `for mask in range(1 << n)`; bit `i` set ⟺ item `i` in |
| `x.bit_length()` | number of bits needed to represent `x` |

---

## 5. Complexity Analysis

| Operation | Time (machine word) | Note |
|---|---|---|
| `&`, `\|`, `^`, `~`, `<<`, `>>` | **O(1)** | single CPU instruction |
| get / set / clear / toggle bit | **O(1)** | one shift + one op |
| Popcount (Kernighan) | **O(#set bits)** | or O(1) via `bit_count()` |
| Power-of-two check | **O(1)** | `x & (x-1)` |
| XOR over a list (Single Number) | **O(n)** time, **O(1)** space | the headline win |
| All-subset enumeration | **O(2ⁿ · n)** | `n` work to build each subset |
| Submask enumeration (over all masks) | **O(3ⁿ)** total | each element is in/out/neither across mask-submask pairs |
| Bitmask DP | **O(2ⁿ · …)** | state = a subset (Topic 24) |

**Why bit ops are fast:** on real hardware, `&`, `|`, `^`, shifts, etc. each execute in **one cycle** on a full machine word, processing all bits in parallel — there's no loop. That's why a bitset packs 64 booleans into one word and operates on all of them at once, and why XOR-pairing beats a hash set for *Single Number* (O(1) space vs O(n)).

**The Python caveat:** Python integers are **arbitrary precision**, so an operation on a `k`-bit integer is technically **O(k)**, not strictly O(1). For typical problem sizes `k` is tiny (32–64 bits), so it's effectively constant — but for **very large** integers (big bitsets, cryptographic sizes) the per-op cost scales with the number of words. Also, because there's **no fixed width and no overflow**, fixed-width behaviors (32-bit wraparound, sign bits) must be **simulated** with masks.

---

## 6. Dry Runs

### 6.1 Lowest set bit & Kernighan popcount of `x = 13 (1101)`

```
x & -x : 1101 & (…0011) = 0001 → lowest set bit value = 1
popcount:
  x=1101 → x &= x-1 (1100) count 1
  x=1100 → x &= x-1 (1000) count 2
  x=1000 → x &= x-1 (0000) count 3
  x=0 → stop ; popcount = 3  (1101 has three 1s ✓)
```

### 6.2 Single Number — `nums = [2,3,5,3,2]`

```
acc=0
^2 → 2
^3 → 1
^5 → 4
^3 → 7
^2 → 5
result = 5   (2,3 cancel their pairs; 5 is unique ✓)
```

### 6.3 Single Number III — `nums = [1,2,1,3,2,5]`

```
xor_all = 1^2^1^3^2^5 = 3^5 = 6 (0110)  (= a ^ b where {a,b}={3,5})
diff = 6 & -6 = 0010                     (a bit where 3 and 5 differ)
group with bit set (x & 0010): 2,3,2 → 2^3^2 = 3
group without:                 1,1,5  → 1^1^5 = 5
answer = [3, 5] ✓
```

---

## 7. Patterns Recognition

### 7.1 The bit-manipulation signals

| Pattern | Trigger / clue | Bit technique |
|---|---|---|
| **Unique among pairs** | "every element twice except one", "find the single number" | **XOR** all (pairs cancel) |
| **Two uniques / missing / duplicate** | "two appear once", "missing number 0..n", "find the duplicate" | XOR + isolating bit / index XOR |
| **Power of two / single bit** | "is it a power of two", "only one bit set" | `x & (x-1) == 0` |
| **Count set bits** | "number of 1 bits", "bits in 0..n", "Hamming weight/distance" | Kernighan / `bit_count` / DP |
| **All subsets (small n)** | "enumerate subsets", "all combinations" (n ≤ ~20) | bitmask `0..2ⁿ-1` |
| **State = set of booleans** | "visited set", "which items used", TSP/assignment | **bitmask DP** (Topic 24) |
| **Flags / toggles / permissions** | "set/clear/check a flag", "feature bits" | set/clear/test bit |
| **No arithmetic operators** | "add without +", "multiply with shifts" | XOR/carry, shift-add |

### 7.2 Keywords & hidden clues
- "**appears once / twice / odd number of times**", "**single number**", "**find the unique**" → **XOR-pairing**.
- "**power of two**", "**exactly one bit**", "**single bit set**" → `x & (x-1) == 0`.
- "**number of 1 bits / set bits / Hamming weight / Hamming distance**", "**counting bits**" → popcount.
- "**all subsets / subsets of size ≤ 20 / enumerate combinations**" → **bitmask** enumeration.
- "**state as a set / visited mask / which items chosen**" (small universe) → **bitmask DP**.
- "**without using + / - / arithmetic operators**", "**multiply/divide by powers of two**" → shift/XOR/carry tricks.
- "**reverse bits / swap bits / Gray code / bitwise AND of a range**" → direct bit manipulation.
- *Python cue:* anything fixed-width (32-bit) needs **`& 0xFFFFFFFF`** and manual sign handling.

### 7.3 The golden bit-manipulation rules
> **Reach for XOR when pairs cancel** (single number, missing number, swap) — it's O(1) space. Memorize the two identities — **`x & -x`** (lowest set bit) and **`x & (x-1)`** (clear it / power-of-two test / Kernighan popcount). Use a **bitmask** to represent a subset of a small set (enumeration and bitmask DP). And in Python, remember integers are **arbitrary precision** — simulate fixed width with `& 0xFFFFFFFF` and watch that `&/^/|` bind **looser** than `==`.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Single Number (I, II, III)** — XOR-pairing and its bit-count / isolating-bit variants.
- **Number of 1 Bits / Counting Bits / Hamming Distance** — popcount and bit DP.
- **Power of Two / Power of Four** — single-bit checks.
- **Missing Number / Find the Duplicate** — index-vs-value XOR.
- **Reverse Bits / Sum of Two Integers (no `+`) / Bitwise AND of Numbers Range** — direct manipulation.
- **Subsets (bitmask) / Maximum XOR of Two Numbers** — enumeration / binary-trie (Topic 14).

### 8.2 Follow-up questions to anticipate
- "Do it in **O(1) space**." → XOR (no hash set) for the single-number family.
- "How does `x & -x` / `x & (x-1)` **work**?" → two's-complement reasoning (§11.3–11.4).
- "Handle a **32-bit** constraint in Python." → mask `& 0xFFFFFFFF`, interpret the sign bit.
- "**Count** bits for all `0..n` in O(n)." → DP `dp[i] = dp[i>>1] + (i&1)`.
- "Generalize to elements appearing **k times**." → per-bit count mod `k` (Single Number II style).
- "Use bits to encode **state**." → **bitmask DP** (TSP, assignment), Topic 24.

### 8.3 Edge cases to handle proactively
- **Zero** (`popcount(0)=0`, not a power of two).
- **Negative numbers** — two's complement; in Python `~`/`>>` behave on infinite-width ints.
- **Overflow** — *not* in Python (big ints), but matters when simulating fixed width.
- **Single bit / all bits set**.
- **Operator precedence** — always parenthesize bitwise ops in comparisons.
- **Large `n`** for subset enumeration (`2ⁿ` blows up beyond ~20–25).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Assuming **fixed width** in Python | ints are arbitrary precision; mask `& 0xFFFFFFFF` to simulate 32-bit |
| **Precedence** bug (`x & 1 == 0`) | parenthesize: `(x & 1) == 0` (`==` binds tighter than `&`) |
| `~x` surprises | in Python `~x = −x − 1` (infinite-width flip), not a fixed-width NOT |
| Signed **right shift** confusion | `>>` floors toward −∞ for negatives in Python |
| Power-of-two test missing `x > 0` | `x & (x-1) == 0` is also true for `x = 0` — guard it |
| XOR when elements appear **3×** | use per-bit count **mod 3**, not plain XOR |
| Subset enumeration for **large n** | `2ⁿ` is infeasible beyond ~20–25 items |
| Forgetting the **sign-fix** in 32-bit sims | reinterpret the top bit (`~(a ^ mask)`) |

### 8.5 Phrases that score points
- "Every element appears twice except one, so **XOR them all** — pairs cancel, O(1) space."
- "**`x & (x-1) == 0`** (with `x > 0`) checks a power of two; clearing the lowest bit repeatedly (**Kernighan**) counts set bits."
- "I'll simulate **32-bit** with `& 0xFFFFFFFF` and reinterpret the sign bit, since Python ints are arbitrary precision."
- "For 'which items are used' with small `n`, I'll encode the set as a **bitmask** and run bitmask DP."

---

## 9. Variations

### 9.1 Single-bit operations
Get / test / set / clear / toggle via `1 << i` and the appropriate operator — the primitives behind flags, bitsets, and state encoding.

### 9.2 XOR techniques
The single-number family (one unique, two uniques, missing/duplicate), **swap without a temp**, finding the **differing bit** (`(a^b) & -(a^b)`), and **Maximum XOR of two numbers** via a **binary trie** (Topic 14). XOR's self-inverse + associativity is the common thread.

### 9.3 Bitset / bitmask
Pack many booleans into an integer for compact sets (membership, union via `|`, intersection via `&`, difference via `& ~`). Great for dense small-universe sets and fast set algebra.

### 9.4 Bitmask DP (Topic 24)
Encode a subset of up to ~20 items in the bits of an integer and DP over masks: **TSP** (`dp[mask][i]`), assignment, "minimum cost to cover," "shortest path visiting all nodes." `O(2ⁿ · …)`.

### 9.5 Submask enumeration
`sub = (sub - 1) & mask` walks every submask of `mask` — used in subset-sum-over-subsets DP and partition problems; the total over all masks is `O(3ⁿ)`.

### 9.6 Gray code & bit reversal
**Gray code** (`i ^ (i >> 1)`) lists numbers so consecutive ones differ by one bit (encoders, error correction); **bit reversal** powers FFT index permutations and "reverse bits" problems.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Find the unique among pairs | XOR (O(1) space) |
| Test power of two / single bit | `x & (x-1) == 0` |
| Count set bits | Kernighan / `bit_count()` |
| Compact small-universe set | bitset / bitmask |
| State = subset (small n) | bitmask DP (24) |
| Max XOR pair | binary trie (14) |
| Fixed-width behavior in Python | mask `& 0xFFFFFFFF` + sign-fix |

---

## 10. Connections

```
BIT MANIPULATION (Topic 28)  ── operate on binary; bitwise operators ──┐
   │                                                                    │
   ├── binary / two's complement is the basis of integer representation │
   │                                                                    │
   ├── x & -x (lowest set bit) → POWERS Fenwick Trees (16)              │
   │                                                                    │
   ├── bitmask (subset of bits) → bitmask DP (24) & subset backtracking (26)
   │                                                                    │
   ├── bitsets → compact sets / membership (Hashing 05)                 │
   │                                                                    │
   ├── XOR + binary TRIE (14) → Maximum XOR of two numbers              │
   │                                                                    │
   └── shift/XOR/carry → arithmetic without operators; FFT bit-reversal (27/37)
```

**Mantra:** *XOR cancels pairs (single number, swap) in O(1) space. `x & -x` = lowest set bit; `x & (x-1)` clears it (power-of-two test, Kernighan popcount). A bitmask is a subset of a small set. In Python: arbitrary precision — simulate fixed width with masks, and parenthesize bitwise ops.*

---

## 11. Mathematical Foundation

### 11.1 Binary as base-2 positional notation
Every non-negative integer has a **unique** representation `x = Σ_{i≥0} bᵢ 2ⁱ` with `bᵢ ∈ {0,1}` — base-2 numerals. Left-shifting by `k` multiplies by `2ᵏ` (appending `k` zeros), right-shifting divides by `2ᵏ` (dropping the low `k` bits); these are the bitwise echoes of place-value arithmetic, and they're exact for non-negative integers.

### 11.2 Two's complement arithmetic
In `w`-bit **two's complement**, the value of a bit pattern is `−b_{w-1}2^{w-1} + Σ_{i<w-1} bᵢ2ⁱ`, and **`−x = ~x + 1`**. This makes a single adder work for both signed and unsigned addition (subtraction is "add the negative"), which is why hardware uses it. (Python has no fixed `w`: its integers behave like infinite-width two's complement, so `~x = −x − 1` exactly, and fixed-width effects must be masked in.)

### 11.3 Why `x & -x` isolates the lowest set bit
Write `x` with its lowest set bit at position `k`: `x = …1 0…0` (a `1` at bit `k`, zeros below). Then `−x = ~x + 1`: inverting `x` makes bits below `k` all `1` and bit `k` a `0`; adding `1` carries through those low `1`s, flipping them back to `0` and setting bit `k` to `1`, while leaving bits **above** `k` as the inversion of `x`'s. ANDing `x` and `−x`, only **bit `k`** agrees (both `1`); every other position has one operand `0`. Hence `x & -x = 2ᵏ` — the lowest set bit's value. (This is precisely the Fenwick-tree `lowbit`, Topic 16.)

### 11.4 Why `x & (x − 1)` clears the lowest set bit
With the lowest set bit at position `k`, subtracting `1` borrows through the trailing zeros: bits below `k` become `1`, bit `k` becomes `0`, and bits above `k` are unchanged. ANDing with `x`: bits above `k` match `x`, bit `k` is now `0` (cleared), and the freshly-set low bits were `0` in `x` so they stay `0`. Result: `x` **minus its lowest set bit**. Repeating until `0` therefore performs **one iteration per set bit** — Kernighan's `O(popcount)` algorithm — and `x & (x-1) == 0` (with `x>0`) means `x` had **exactly one** set bit, i.e., a **power of two**.

### 11.5 XOR as addition in GF(2)
Bitwise XOR is **componentwise addition modulo 2** over the field `GF(2)`: `0⊕0=0, 1⊕1=0, 0⊕1=1`. Thus every element is **its own inverse** (`x ⊕ x = 0`), `0` is the identity (`x ⊕ 0 = x`), and the operation is **associative** and **commutative**. Consequently, XOR-ing a multiset is independent of order and **cancels even multiplicities**: if all values pair up except one, `⨁ values = the unique value`. This algebraic structure is what makes the *Single Number* trick (and linear-algebra-over-GF(2) techniques like XOR bases) work.

### 11.6 Counting subsets
An `n`-element set has exactly **`2ⁿ`** subsets, because each element is independently **in or out** — a bijection between subsets and `n`-bit strings (`mask` `0..2ⁿ-1`). This is why bitmask enumeration covers all subsets and why bitmask DP has `2ⁿ` states; it also caps the technique's practicality at `n ≈ 20–25` before `2ⁿ` becomes infeasible.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS BIT MANIPULATION THE TOOL?
   "Unique among pairs", "power of two", "count set bits", "all subsets (small n)",
   "state = set of booleans", "no arithmetic operators"? → bit tricks / bitmask.

STEP 2 — PICK THE TECHNIQUE
   pairs cancel               → XOR (single number / missing / swap)
   single-bit / power of two  → 1<<i ops ; x & (x-1) == 0
   count bits                 → Kernighan / bit_count / DP (dp[i]=dp[i>>1]+(i&1))
   enumerate subsets (n small)→ mask in 0..2^n-1 ; bit i ⟺ item i
   state = subset             → bitmask DP (Topic 24)

STEP 3 — WATCH THE PYTHON SEMANTICS
   Arbitrary precision (no overflow). Fixed-width? mask with & 0xFFFFFFFF and fix
   the sign. Parenthesize bitwise ops in comparisons. ~x = −x − 1.

STEP 4 — IMPLEMENT WITH THE IDENTITIES
   lowest set bit x & -x ; clear it x & (x-1) ; get/set/clear/toggle via 1<<i.
   For 3×-appearance variants, count bits mod 3.

STEP 5 — VERIFY EDGES & COMPLEXITY
   zero, negatives, single/all bits, large n (2^n blows up). Bit ops O(1) per word
   (O(k) for k-bit Python ints); subset enumeration O(2^n).
```

---

## 13. Practice Problems

### Easy
1. **Single Number.** *Why here:* the flagship XOR trick. *Key insight:* XOR all elements — pairs cancel, the unique remains (O(1) space).
2. **Number of 1 Bits (Hamming Weight).** *Why here:* popcount. *Key insight:* `x &= x-1` clears the lowest set bit; count iterations (Kernighan).
3. **Power of Two.** *Why here:* single-bit test. *Key insight:* `x > 0 and (x & (x-1)) == 0`.
4. **Missing Number.** *Why here:* index-vs-value XOR. *Key insight:* XOR all indices `0..n` and all values; the missing number survives.

### Medium
5. **Counting Bits.** *Why here:* bit DP. *Key insight:* `dp[i] = dp[i >> 1] + (i & 1)` → O(n).
6. **Single Number III.** *Why here:* split by a differing bit. *Key insight:* XOR all → `a^b`; isolate a set bit with `& -`; partition and XOR each group.
7. **Sum of Two Integers (no `+`).** *Why here:* shift/XOR/carry. *Key insight:* sum = `a ^ b`, carry = `(a & b) << 1`; loop (mask for 32-bit in Python).
8. **Subsets (via bitmask).** *Why here:* subset enumeration. *Key insight:* iterate `mask` `0..2ⁿ-1`; include item `i` iff `mask & (1<<i)`.
9. **Reverse Bits / Bitwise AND of Numbers Range.** *Why here:* direct manipulation. *Key insight:* build the result bit by bit (reverse), or strip differing low bits (range AND = common prefix).

### Hard
10. **Single Number II.** *Why here:* generalized counting. *Key insight:* for each bit position, the count mod 3 reveals the unique element's bit.
11. **Maximum XOR of Two Numbers in an Array.** *Why here:* XOR + **binary trie** (Topic 14). *Key insight:* insert bits into a trie; for each number, greedily walk toward the opposite bit to maximize XOR.
12. **Shortest Path Visiting All Nodes / Partition to K Equal-Sum Subsets (bitmask DP).** *Why here:* state = subset of visited/used. *Key insight:* `dp[mask][…]` over `2ⁿ` masks; transitions add one bit (Topic 24).
13. **Gray Code / Minimum Flips.** *Why here:* bit-difference structure. *Key insight:* `gray(i) = i ^ (i >> 1)`; count differing bits via XOR + popcount.

**Difficulty progression:** Easy = XOR-pairing, popcount, power-of-two, missing number → Medium = bit DP, two-unique splitting, operator-free arithmetic, and subset enumeration → Hard = generalized bit-count problems, XOR + binary trie, and bitmask DP over subsets.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Bit manipulation = work on **binary** with `& | ^ ~ << >>` — fast (O(1) per word) and compact.
- **XOR cancels pairs** → Single Number, missing number, swap-without-temp (O(1) space).
- **`x & -x`** = lowest set bit; **`x & (x-1)`** clears it → power-of-two test + Kernighan popcount.
- **Bitmask** = a subset of a small set → enumeration (`0..2ⁿ-1`) and **bitmask DP** (Topic 24).
- **Python:** arbitrary precision (no overflow); simulate 32-bit with `& 0xFFFFFFFF`; parenthesize bitwise ops.

### ⏳ 5-Minute Revision
- **Single-bit ops:** get `(x>>i)&1`, set `x|(1<<i)`, clear `x&~(1<<i)`, toggle `x^(1<<i)`.
- **Identities:** `x & -x` (lowest bit), `x & (x-1)` (clear lowest), power of two = `x>0 and x&(x-1)==0`.
- **Popcount:** Kernighan (`while x: x&=x-1; c+=1`), `bin(x).count('1')`, `x.bit_count()`.
- **XOR (GF(2)):** `x^x=0`, `x^0=x`, commutative/associative → unique element, missing number; two uniques → split by `(a^b)&-(a^b)`; 3× appearances → per-bit count mod 3.
- **Subsets:** `for mask in range(1<<n)`; submasks `sub=(sub-1)&mask`; `2ⁿ` subsets (cap ~20).
- **Bitmask DP:** state = subset (TSP `dp[mask][i]`), O(2ⁿ·…).
- **Two's complement:** `-x = ~x+1`; why `x & -x` isolates the lowest set bit.
- **Python traps:** infinite precision; `~x=-x-1`; signed `>>`; `&/^/|` precedence; mask + sign-fix for 32-bit.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Unique among pairs | **XOR** all → the single number (O(1) space). |
| Two uniques / missing / duplicate | XOR + isolate a **differing bit** / index XOR. |
| Power of two / single bit | `x > 0 and (x & (x-1)) == 0`. |
| Count set bits | **Kernighan** / `x.bit_count()` / DP. |
| All subsets (small n) | bitmask `0..2ⁿ-1`; item i ⟺ `mask & (1<<i)`. |
| State = set of booleans | **bitmask DP** (Topic 24). |
| Max XOR pair | **binary trie** (Topic 14). |
| Add without `+` | sum `a^b`, carry `(a&b)<<1`, loop. |
| 32-bit in Python | mask `& 0xFFFFFFFF` + sign-fix. |
| Lowest set bit | **`x & -x`** (Fenwick `lowbit`). |

**Golden rules:**
1. **XOR cancels pairs** — the go-to for unique/missing elements and swaps, in O(1) space.
2. Memorize **`x & -x`** (lowest set bit) and **`x & (x-1)`** (clear it → power-of-two test, popcount).
3. A **bitmask** encodes a subset of a small set — enumeration and bitmask DP.
4. **Two's complement** explains the tricks; XOR is **addition mod 2** (GF(2)).
5. **Python ints are arbitrary precision** — simulate fixed width with masks and **parenthesize** bitwise ops.

---

*End of Topic 28 — Bit Manipulation. Type `CONTINUE` for Topic 29 — Sliding Window: the fixed- and variable-size window technique that turns nested-loop subarray/substring scans into O(n), with the expand/contract pattern and its classic problems.*
