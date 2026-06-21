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
| 29–34 | Sliding Window · Two Pointers · Binary Search · Monotonic Stack · Monotonic Queue · Advanced Graphs | ✅ done |
| **35** | **String Algorithms** | ✅ **this file** |
| 36 | Computational Geometry | ⬜ next (type `CONTINUE`) |
| 37 | Mathematical Algorithms | ⬜ |

---

# Topic 35 — String Algorithms

> **The specialized machinery for searching, matching, and analyzing strings in linear time.** Naive substring search is O(n·m) — it re-compares from scratch after every mismatch. The classic string algorithms each find a way to **reuse the work already done**: **KMP** precomputes a *failure function* so a mismatch jumps the pattern forward without rescanning the text; the **Z-function** computes, for every position, how far it matches the prefix; **Rabin–Karp** turns substrings into **rolling hashes** so a window comparison is O(1); **Manacher's** finds the longest palindrome in O(n) by mirroring around centers; and **suffix arrays/automata** preprocess a string so countless substring queries become fast. The unifying theme is **avoid redundant comparison by exploiting the string's own structure** (its borders, periods, and palindromic symmetry).

---

## 1. What Is It?

### Formal definition
**String algorithms** are techniques that operate on the combinatorial structure of sequences of characters. The core problems:
- **Pattern matching:** given a **text** `T` (length `n`) and a **pattern** `P` (length `m`), find all positions where `P` occurs in `T`. **KMP** and the **Z-function** solve this in **O(n + m)**; **Rabin–Karp** in **O(n + m)** expected via hashing.
- **Palindromic structure:** find the **longest palindromic substring** (or count all palindromic substrings). **Manacher's algorithm** does it in **O(n)**.
- **Suffix-based preprocessing:** build a **suffix array** (the sorted order of all suffixes) plus its **LCP array**, or a **suffix automaton/tree**, to answer many substring questions (distinct substrings, longest repeated substring, pattern search) efficiently.

A **border** of a string is a proper prefix that is also a suffix; a **period** is a shift `p` with `s[i] = s[i+p]` everywhere defined. Borders and periods are the theoretical backbone (§11) — KMP's failure function is exactly the longest border of each prefix.

### Intuition
After a partial match fails, the **already-matched characters tell you something**: they form a known substring, so you don't need to recheck the parts you've confirmed. KMP encodes "how much of the pattern is still valid" in a precomputed table, so on mismatch it slides the pattern by the largest safe amount instead of by one. The Z-function flips the view: for each start position it records how long the match with the prefix runs, reusing a previously computed match window to skip ahead. Hashing replaces character-by-character comparison with a single number comparison; palindrome algorithms reuse the **mirror symmetry** of palindromes to avoid recomputing radii.

### Real-world analogy
- **Ctrl+F / grep** — substring search is the everyday application of pattern matching.
- **Plagiarism / diff tools** — rolling hashes (Rabin–Karp) detect shared passages by comparing fingerprints of windows.
- **DNA sequence search** — finding a gene motif in a genome is large-scale pattern matching; suffix structures index the genome for repeated queries.
- **Autocomplete & spell-check** — tries (Topic 14) and suffix structures index a dictionary for prefix/substring lookups.

### Why it exists
1. **Linear-time search.** Text is huge; O(n·m) is unaffordable on a genome or a log file. KMP/Z/Rabin–Karp make a single pass.
2. **Reuse, not redo.** Every algorithm here is an instance of "don't recompare what you already confirmed" — borders, the Z-box, the palindrome mirror, the rolling hash.
3. **Preprocess once, query many.** Suffix arrays/automata amortize a one-time build over thousands of substring queries.
4. **Foundations for more.** Rolling hashes underpin deduplication and randomized algorithms; the failure function underlies Aho–Corasick (multi-pattern search); periodicity theory (the periodicity lemma) is a classical result.

---

## 2. Core Theory

### 2.1 The naive baseline and its waste
Naive search aligns `P` at each of the `n − m + 1` positions and compares up to `m` characters → **O(n·m)** worst case (e.g., `T = "aa…a"`, `P = "aa…ab"`). The waste: after a mismatch at offset `j`, it throws away the `j` characters it just confirmed and restarts one position over. Every smarter algorithm recovers that lost information.

### 2.2 KMP — the failure (prefix) function
For pattern `P`, define `lps[i]` = length of the **longest proper prefix** of `P[0..i]` that is also a **suffix** of `P[0..i]` (a *border*). Build `lps` in O(m) with two pointers. During search, keep a pointer `j` into `P`: on `T[i] == P[j]` advance both; on mismatch with `j > 0`, set `j = lps[j−1]` (slide the pattern by the largest safe amount **without rescanning the text**); on mismatch with `j == 0`, advance `i`. When `j == m`, a match ends at `i`; continue with `j = lps[m−1]`. Total **O(n + m)** because `i` never moves backward and each `lps` fallback strictly decreases `j`.

### 2.3 Z-function — match length against the prefix
`z[i]` = length of the longest substring starting at `i` that **equals a prefix** of `s` (`z[0]` is conventionally 0 or `n`). Compute in O(n) using a **Z-box** `[l, r]` — the interval of the rightmost match found so far: if `i < r`, initialize `z[i]` from the **mirror** position `i − l` (capped by `r − i`), then extend by direct comparison; update `[l, r]` when you extend past `r`. For **pattern matching**, run the Z-function on `P + sep + T`; positions where `z[i] == m` mark occurrences.

### 2.4 Rabin–Karp — rolling hash
Treat a length-`m` substring as a number in base `b` modulo a large prime `M`: `hash = (s[0]·b^{m−1} + s[1]·b^{m−2} + … + s[m−1]) mod M`. Sliding the window right is **O(1)**: subtract the leaving char's contribution, multiply by `b`, add the entering char. Compare the window hash to the pattern hash; on a hash match, **verify** character-by-character (hashes can collide). Expected **O(n + m)**; worst case O(n·m) if an adversary forces collisions — mitigated by a **random base** and/or **double hashing** (§11.4).

### 2.5 Manacher's algorithm — all palindromes in O(n)
Insert separators (e.g., `^#a#b#a#$`) so every palindrome has **odd** length and centers align to characters. Maintain, per center, the **palindrome radius** `p[i]`, and a current rightmost palindrome `(center C, right boundary R)`. For `i < R`, initialize `p[i]` from its **mirror** `2C − i` (capped by `R − i`), then expand; update `(C, R)` when a palindrome reaches past `R`. The largest `p[i]` gives the longest palindromic substring; `Σ⌈p[i]/2⌉`-style counting gives the number of palindromic substrings. **O(n)** because the right boundary `R` only moves forward.

### 2.6 Suffix arrays and LCP (preprocessing the whole string)
The **suffix array** `SA` is the permutation of starting indices that sorts all suffixes lexicographically. Construction: O(n log² n) by repeated doubling (sort by first `2^k` chars using previous ranks), O(n log n) with radix sort, or O(n) with SA-IS. The **LCP array** (`lcp[i]` = longest common prefix of `SA[i]` and `SA[i−1]`) is built in O(n) via **Kasai's algorithm**. Together they answer: **pattern search** (binary search over suffixes, O(m log n)), **number of distinct substrings** (`n(n+1)/2 − Σ lcp`), and **longest repeated substring** (`max(lcp)`). A **suffix automaton** is an alternative linear-size structure for the same query family.

---

## 3. Visual Understanding

### 3.1 KMP failure function — `P = "ABABAC"`
```
index:  0  1  2  3  4  5
char :  A  B  A  B  A  C
lps  :  0  0  1  2  3  0
                 ▲ "ABA" has border "A" (len 1) ... "ABABA" has border "ABA" (len 3)
on mismatch after matching "ABABA", jump j = lps[4] = 3 → reuse "ABA", no text rescan
```

### 3.2 KMP search slide (text rescanning avoided)
```
T: A B A B A B A C ...
P: A B A B A C
matched ABABA, mismatch at C vs A (text pos 5):
   instead of restarting, j = lps[4] = 3 → P slides so "ABA" realigns
T: A B A B A B A C
P:     A B A B A C       (pattern moved 2, text pointer i stays put)
```

### 3.3 Z-function — `s = "aabxaab"`
```
i :  0 1 2 3 4 5 6
s :  a a b x a a b
z :  - 1 0 0 3 1 0
        ▲ z[4]=3: "aab" at index 4 matches the prefix "aab"
the Z-box [l,r] lets z[5] start from its mirror instead of recomparing
```

### 3.4 Rolling hash slide (O(1) per step)
```
window "abc": h = a·b² + b·b¹ + c·b⁰   (mod M)
slide to "bcd":
   h = ( h − a·b² ) · b + d            (drop 'a', shift, add 'd')   → O(1)
compare h to pattern hash; on a HASH match, VERIFY chars (collisions exist)
```

### 3.5 Manacher mirror trick
```
transformed:  ^ # a # b # a # b # a # $
centers expand; for i inside the current right boundary R:
   p[i] starts at min( p[mirror], R − i )   (reuse symmetry)
   then expand by direct comparison; move (C, R) forward when you pass R
```

---

## 4. Python Implementation

### 4.1 Beginner — KMP (failure function + search)

```python
def build_lps(pattern):
    """lps[i] = length of the longest proper prefix of pattern[:i+1]
    that is also a suffix (the longest border)."""
    m = len(pattern)
    lps = [0] * m
    length = 0                                  # length of the current border
    i = 1
    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        elif length > 0:
            length = lps[length - 1]            # fall back to the next shorter border
        else:
            lps[i] = 0
            i += 1
    return lps

def kmp_search(text, pattern):
    """Return all start indices where pattern occurs in text. O(n + m)."""
    if not pattern:
        return list(range(len(text) + 1))
    lps = build_lps(pattern)
    res, j = [], 0                              # j = number of chars matched so far
    for i, ch in enumerate(text):
        while j > 0 and ch != pattern[j]:
            j = lps[j - 1]                      # slide pattern, DON'T rescan text
        if ch == pattern[j]:
            j += 1
        if j == len(pattern):
            res.append(i - j + 1)               # full match ends at i
            j = lps[j - 1]                       # continue to find overlapping matches
    return res
```

### 4.2 Interview — Z-function (and Z-based search)

```python
def z_function(s):
    """z[i] = length of the longest substring starting at i equal to a prefix of s."""
    n = len(s)
    z = [0] * n
    z[0] = n
    l = r = 0                                    # [l, r] = rightmost match window (Z-box)
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])          # reuse the mirror value
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1                            # extend by direct comparison
        if i + z[i] > r:
            l, r = i, i + z[i]                   # push the window forward
    return z

def z_search(text, pattern):
    """Pattern matching via the Z-function on pattern + sep + text. O(n + m)."""
    sep = '\x00'                                 # a char not in the alphabet
    combined = pattern + sep + text
    z = z_function(combined)
    m = len(pattern)
    return [i - m - 1 for i in range(m + 1, len(combined)) if z[i] >= m]
```

### 4.3 Interview — Rabin–Karp (rolling hash, with verification)

```python
def rabin_karp(text, pattern, base=257, mod=(1 << 61) - 1):
    """Find all occurrences of pattern in text via a polynomial rolling hash.
    Expected O(n + m); verify on hash hits to avoid false positives."""
    n, m = len(text), len(pattern)
    if m == 0 or m > n:
        return [] if m > n else list(range(n + 1))

    high = pow(base, m - 1, mod)                 # weight of the leading char
    p_hash = t_hash = 0
    for i in range(m):                           # hash the pattern and the first window
        p_hash = (p_hash * base + ord(pattern[i])) % mod
        t_hash = (t_hash * base + ord(text[i])) % mod

    res = []
    for i in range(n - m + 1):
        if t_hash == p_hash and text[i:i + m] == pattern:   # verify to dodge collisions
            res.append(i)
        if i < n - m:                            # roll the window forward in O(1)
            t_hash = (t_hash - ord(text[i]) * high) % mod
            t_hash = (t_hash * base + ord(text[i + m])) % mod
    return res
```

### 4.4 Optimized — Manacher's longest palindromic substring

```python
def longest_palindrome(s):
    """Longest palindromic substring in O(n) via Manacher's algorithm."""
    if not s:
        return ""
    t = '^#' + '#'.join(s) + '#$'                # sentinels + separators → all odd lengths
    n = len(t)
    p = [0] * n                                  # p[i] = palindrome radius at center i
    center = right = 0
    for i in range(1, n - 1):
        if i < right:
            p[i] = min(right - i, p[2 * center - i])   # mirror reuse
        while t[i + p[i] + 1] == t[i - p[i] - 1]:      # expand (sentinels stop overruns)
            p[i] += 1
        if i + p[i] > right:                     # extend the rightmost palindrome
            center, right = i, i + p[i]
    max_len = max(p)
    center_index = p.index(max_len)
    start = (center_index - max_len) // 2        # map back to the original string
    return s[start:start + max_len]

def count_palindromic_substrings(s):
    """Total number of palindromic substrings, also O(n)."""
    t = '^#' + '#'.join(s) + '#$'
    n = len(t); p = [0] * n; center = right = 0
    for i in range(1, n - 1):
        if i < right:
            p[i] = min(right - i, p[2 * center - i])
        while t[i + p[i] + 1] == t[i - p[i] - 1]:
            p[i] += 1
        if i + p[i] > right:
            center, right = i, i + p[i]
    return sum((r + 1) // 2 for r in p)          # each center contributes ⌈radius/2⌉
```

### 4.5 Optimized — suffix array (doubling) + LCP (Kasai)

```python
def suffix_array(s):
    """O(n log^2 n) suffix array via prefix doubling."""
    n = len(s)
    sa = list(range(n))
    rank = [ord(c) for c in s]
    tmp = [0] * n
    k = 1
    while k < n:
        sa.sort(key=lambda i: (rank[i], rank[i + k] if i + k < n else -1))
        tmp[sa[0]] = 0
        for i in range(1, n):                    # re-rank by the sorted (rank, rank+k) pairs
            a, b = sa[i - 1], sa[i]
            prev = (rank[a], rank[a + k] if a + k < n else -1)
            cur  = (rank[b], rank[b + k] if b + k < n else -1)
            tmp[b] = tmp[a] + (cur != prev)
        rank = tmp[:]
        if rank[sa[-1]] == n - 1:                # all suffixes already distinct
            break
        k <<= 1
    return sa

def kasai_lcp(s, sa):
    """LCP array in O(n): lcp[i] = LCP(suffix sa[i-1], suffix sa[i])."""
    n = len(s)
    rank = [0] * n
    for i, suf in enumerate(sa):
        rank[suf] = i
    lcp = [0] * n
    h = 0
    for i in range(n):
        if rank[i] > 0:
            j = sa[rank[i] - 1]
            while i + h < n and j + h < n and s[i + h] == s[j + h]:
                h += 1
            lcp[rank[i]] = h
            if h:
                h -= 1                            # reuse: LCP drops by at most 1 next step
        else:
            h = 0
    return lcp
```

### 4.6 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| KMP fallback uses `lps[j−1]`, not `lps[j]` ⚠️ | the table is over the **already-matched** prefix |
| Z-search **separator** must be outside the alphabet | use `'\x00'` (or any unused char) to prevent cross-boundary matches |
| Rabin–Karp **must verify** on a hash hit ⚠️ | hashes collide; `text[i:i+m] == pattern` confirms |
| Use a **large prime** modulus and a **random base** | reduces collisions and defeats adversarial inputs |
| Python big-int hashing is exact but slower | mod arithmetic keeps numbers small; `(1<<61)-1` is a common Mersenne prime |
| Manacher's **sentinels** prevent index overrun | `^ … $` stop the `while` without bounds checks |
| Mapping Manacher center back to the original | `start = (center − radius) // 2` |
| Suffix array doubling is O(n log²n) | fine up to ~1e5–1e6; use SA-IS for the largest inputs |
| Python's built-in `str.find` / `in` | already fast (a tuned algorithm); reach for KMP/Z when you need the **structure** (all matches, borders, periods) |

---

## 5. Complexity Analysis

| Algorithm | Preprocess | Search / Query | Space | Notes |
|---|---|---|---|---|
| Naive search | — | **O(n·m)** | O(1) | re-compares after each mismatch |
| **KMP** | O(m) | **O(n)** | O(m) | failure function; no text rescanning |
| **Z-function** | O(n+m) | **O(n+m)** | O(n+m) | run on `P + sep + T` |
| **Rabin–Karp** | O(m) | **O(n+m)** expected | O(1) | worst O(n·m) on collisions; verify hits |
| **Manacher** | — | **O(n)** | O(n) | all palindromic radii |
| Suffix array (doubling) | **O(n log²n)** | O(m log n) per pattern | O(n) | binary search over suffixes |
| Suffix array (SA-IS) | **O(n)** | O(m log n) | O(n) | linear construction |
| LCP (Kasai) | **O(n)** | — | O(n) | enables distinct-substring / LRS |
| Aho–Corasick (multi-pattern) | O(Σ\|Pᵢ\|) | O(n + #matches) | O(Σ\|Pᵢ\|·σ) | KMP generalized to many patterns |

**Why those bounds hold (reasoning):**
- **KMP = O(n+m):** the text pointer `i` only **increases**; each character is examined once. Mismatches trigger `j = lps[j−1]`, which strictly **decreases** `j`; total decreases are bounded by total increases of `j` (≤ n) → amortized O(1) per text char. The `lps` build is the same argument on the pattern.
- **Z-function = O(n):** the right boundary `r` only moves forward, and inner-loop comparisons either extend `r` (charged to its forward movement, ≤ n total) or are skipped via the mirror; so the work is linear.
- **Rabin–Karp expected O(n+m):** each window hash is O(1) to roll; with a good hash, the expected number of **spurious** matches needing verification is O(1) overall, so verification doesn't dominate (§11.4).
- **Manacher = O(n):** identical to the Z-function — the right boundary `R` is monotone, so total expansion work is linear.
- **Suffix array:** doubling does O(log n) rounds, each an O(n log n) sort → O(n log²n) (radix sort or SA-IS removes the extra log/all logs).

---

## 6. Dry Runs

### 6.1 KMP search — `T = "ababcabcab"`, `P = "abcab"`
```
lps("abcab") = [0,0,0,1,2]
i scans T; j tracks matched length:
  match a,b  → j=2; mismatch c vs T='a' → j=lps[1]=0
  realign, match a,b,c,a,b → j=5 == m → MATCH at i-5+1
continues with j=lps[4]=2 to catch overlaps
occurrence found at index 2 ("abcab" inside "ab|abcab|cab")
```

### 6.2 Z-function — `s = "aaaaa"`
```
i=1: i<r? no → expand: matches a,a,a,a → z[1]=4 ; set [l,r]=[1,5]
i=2: i<r(5) → z[2]=min(5-2, z[1])=min(3,4)=3 ; expand none → z[2]=3
i=3: z[3]=min(5-3, z[2])=2
i=4: z[4]=min(5-4, z[3])=1
z = [5,4,3,2,1]   (every suffix matches the prefix as far as it can)
```

### 6.3 Manacher — `s = "babad"`
```
t = ^#b#a#b#a#d#$
expanding radii find palindromes centered at each #/char:
  center at the middle 'a' (the 2nd a) expands to "bab"? "aba"? radius gives "aba" (len 3)
  center at 1st 'a' gives "bab" (len 3)
max radius = 3 → longest palindrome length 3 → "bab" (or "aba", either is valid)
```

---

## 7. Patterns Recognition

### 7.1 Which string algorithm?

| You need… | Tool |
|---|---|
| All occurrences of one pattern in a text | **KMP** or **Z-function** (O(n+m)) |
| Match length to the prefix at every position | **Z-function** |
| Borders / periods / "shortest repeated unit" | **KMP failure function** (`m − lps[m−1]`) |
| Compare many substrings / detect duplicates | **Rabin–Karp** rolling hash |
| Longest / count of palindromic substrings | **Manacher** (O(n)) |
| Many patterns in one text at once | **Aho–Corasick** (trie + KMP links) |
| Repeated substring queries on a fixed string | **suffix array + LCP** / **suffix automaton** |
| Distinct substrings / longest repeated substring | **suffix array + LCP** |
| Prefix dictionary / autocomplete | **trie** (Topic 14) |

### 7.2 Keywords & hidden clues
- "**find pattern / all occurrences / substring search**" → **KMP** or **Z** (linear).
- "**shortest repeating unit**", "**string period**", "**is it a rotation/repetition**" → **failure function** (`n − lps[n−1]` is the smallest period if it divides `n`).
- "**longest palindrome / count palindromes / palindromic substring**" → **Manacher** (or expand-around-center for O(n²) if `n` is small).
- "**compare substrings in O(1)**", "**duplicate substring**", "**Karp–Rabin / fingerprint**", "**plagiarism**" → **rolling hash**.
- "**match a dictionary of words simultaneously**", "**multiple patterns**" → **Aho–Corasick**.
- "**number of distinct substrings**", "**longest repeated substring**", "**substring queries on a static string**" → **suffix array + LCP / suffix automaton**.
- *Anti-signal:* simple prefix lookups → **trie** (Topic 14); edit distance / LCS / palindromic *subsequence* → **DP** (Topic 24); two-pointer palindrome **check** → Topic 30.

### 7.3 The golden string-algorithm rules
> **Reuse confirmed matches instead of recomparing.** For single-pattern search, **KMP** (failure function slides the pattern without rescanning the text) or the **Z-function** (match-to-prefix lengths) gives O(n+m). For substring **equality at scale**, use a **rolling hash** (verify hits). For **palindromes**, **Manacher** exploits mirror symmetry for O(n). For **repeated queries** on a fixed string, build a **suffix array + LCP** (or suffix automaton) once. The failure function also reveals **borders and periods** — the deep structure these algorithms exploit.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Implement strStr() / Find the Index of the First Occurrence** — KMP or Z (interviewers love the O(n+m) explanation).
- **Repeated Substring Pattern** — failure function: `n % (n − lps[n−1]) == 0`.
- **Shortest Palindrome** — KMP on `s + sep + reverse(s)` (longest palindromic prefix).
- **Longest Palindromic Substring** — Manacher (O(n)) or expand-around-center (O(n²)).
- **Longest Happy Prefix** — directly the failure function (`lps[n−1]`).
- **Distinct Substrings / Longest Duplicate Substring** — suffix array + LCP, or binary search + rolling hash.

### 8.2 Follow-up questions to anticipate
- "Why is KMP **O(n+m)** and not O(n·m)?" → text pointer never moves back; `lps` fallbacks are amortized.
- "What does `lps[i]` **mean**?" → the longest proper prefix that is also a suffix (the longest **border**).
- "How do you avoid **hash collisions** in Rabin–Karp?" → verify on a hit; use a large prime modulus and a random base, or **double hashing**.
- "Compute the **period** of a string." → `period = n − lps[n−1]`; it's the smallest period if it divides `n`.
- "Why is **Manacher** linear?" → the right boundary is monotone; reuse mirror radii.
- "When prefer a **suffix array** over KMP?" → many queries on a **fixed** string (preprocess once, query fast).

### 8.3 Edge cases to handle proactively
- **Empty pattern / empty text** (define behavior; empty pattern matches everywhere).
- **Pattern longer than text** (no match).
- **Overlapping matches** (KMP continues with `lps[m−1]` — e.g., `"aa"` in `"aaaa"`).
- **All-equal strings** (KMP/Z worst case for naive; these stay linear).
- **Unicode / large alphabet** (hashing by code point; trie/automaton memory grows with σ).
- **Case sensitivity and whitespace** (normalize first if required).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| KMP falling back with `lps[j]` instead of `lps[j−1]` | use the value for the **already-matched** length |
| Re-scanning the **text** on mismatch | only the **pattern** pointer falls back; `i` never decreases |
| Rabin–Karp without **verification** | always confirm a hash match with a char compare |
| Tiny modulus / fixed base in hashing | large prime + random base (or double hash) |
| Z-search without a **separator** | insert an unused char between `P` and `T` |
| Expand-around-center forgetting **even** centers | check both `(i,i)` and `(i,i+1)`; Manacher's `#`s unify them |
| Suffix array O(n²) naive sort of suffix **strings** | sort by ranks (doubling) — comparing full suffixes is O(n) each |
| Confusing palindromic **substring** (contiguous) with **subsequence** (DP) | substring → Manacher; subsequence → DP (Topic 24) |

### 8.5 Phrases that score points
- "I'll use **KMP**: the failure function lets a mismatch slide the pattern by its longest border, so the text pointer never backtracks — **O(n+m)**."
- "`lps[i]` is the longest proper prefix that's also a suffix; the string's **period** is `n − lps[n−1]`."
- "For substring equality at scale I'll use a **polynomial rolling hash** and **verify** matches to handle collisions, with a random base for safety."
- "Palindromes have mirror symmetry, so **Manacher** reuses radii around the current center for **O(n)**."
- "Since there are many queries on a fixed string, I'll build a **suffix array + LCP** once and answer each query fast."

---

## 9. Variations (Beyond the Basics)

### 9.1 The single-pattern trio (KMP / Z / Rabin–Karp)
Three lenses on the same problem. **KMP** slides the pattern using borders; the **Z-function** measures match-to-prefix lengths (and doubles as a KMP alternative via `P+sep+T`); **Rabin–Karp** compares fingerprints. KMP and Z are deterministic O(n+m); Rabin–Karp is expected O(n+m) but trivially extends to 2D and to "compare arbitrary substrings".

### 9.2 Borders, periods, and the failure function's other uses
`lps` exposes deep structure: the **smallest period** of `s` is `n − lps[n−1]` (the smallest period if it divides `n`); **"is `s` a repetition of a shorter unit?"** is `n % period == 0`; the **set of all borders** is the chain `lps[n−1], lps[lps[n−1]−1], …`. The **periodicity lemma** (Fine and Wilf) bounds how two periods interact — classical string combinatorics.

### 9.3 Aho–Corasick (multi-pattern matching)
Generalizes KMP to **many patterns at once**: build a **trie** (Topic 14) of all patterns, then add **failure links** (the KMP fallback, but on the trie) so a single pass over the text reports every occurrence of every pattern in **O(n + total pattern length + #matches)**. The engine behind virus scanners and keyword filters.

### 9.4 Rolling hashes everywhere
Beyond search: **longest duplicate substring** (binary search the length + hash all windows), **Rabin fingerprinting** for deduplication, **2D pattern matching** (hash rows then columns), **palindrome checks in O(1)** (prefix hashes of `s` and `reverse(s)`), and randomized **string equality** in distributed systems. Double hashing makes collisions astronomically unlikely.

### 9.5 Palindrome family
**Manacher** for the longest/count of palindromic substrings; **expand-around-center** (O(n²)) when `n` is tiny; **palindromic tree (Eertree)** to store all distinct palindromic substrings in O(n); and **DP** for the longest palindromic *subsequence* (a different, non-contiguous problem — Topic 24).

### 9.6 Suffix structures (the heavy artillery)
**Suffix array + LCP** answers distinct-substring counts, longest repeated substring, and pattern search by binary search. **Suffix automaton** (linear size, online construction) recognizes all substrings and counts occurrences/distinct substrings elegantly. **Suffix tree** (Ukkonen, O(n)) is the classic but memory-heavy structure. Choose by query type and memory budget.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| One pattern, all occurrences, deterministic | **KMP** or **Z-function** |
| Match length to prefix at each index | **Z-function** |
| Period / border / shortest repeat | **KMP failure function** |
| Substring equality at scale / dedup / 2D | **rolling hash** (verify) |
| Many patterns simultaneously | **Aho–Corasick** |
| Longest / count palindromic substrings | **Manacher** |
| Repeated substring queries on a fixed string | **suffix array + LCP** / **suffix automaton** |
| Prefix dictionary / autocomplete | **trie** (Topic 14) |

---

## 10. Connections

```
STRING ALGORITHMS (Topic 35) ── reuse confirmed matches; linear-time text processing ──┐
   │                                                                                    │
   ├── operate on Strings (04) = immutable char arrays; build with join                 │
   │                                                                                    │
   ├── Rabin–Karp = Hashing (05) applied to substrings (rolling, verify on hit)         │
   │                                                                                    │
   ├── Aho–Corasick = Trie (14) + KMP failure links → multi-pattern search              │
   │                                                                                    │
   ├── failure function / Z reuse confirmed work like DP (24) overlap-elimination       │
   │                                                                                    │
   └── suffix array build leans on sorting / Divide & Conquer (27); periods → Math (37)
```

**Mantra:** *Never recompare what you've already confirmed. KMP slides by borders; the Z-function measures match-to-prefix; Rabin–Karp fingerprints windows; Manacher mirrors around palindrome centers; suffix arrays preprocess once for many queries. The string's borders, periods, and symmetry are the structure every one of these exploits.*

---

## 11. Mathematical Foundation

### 11.1 Borders and the failure function
A **border** of a string `w` is a string that is both a proper prefix and a proper suffix of `w`. KMP's `lps[i]` is the length of the **longest border** of the prefix `w = P[0..i]`. **Key lemma:** the set of all borders of `w` is exactly `{ lps[i], lps[lps[i]−1], lps[lps[lps[i]−1]−1], … }` down to 0 — i.e., the longest border of a border is the next-longest border of `w`. *Proof idea:* if `b` is a border of `w` and `c` is a border of `b`, then `c` is a prefix and suffix of `w` too (transitivity of prefix/suffix through `b`), so `c` is a border of `w`; conversely any shorter border of `w` is a border of the longest border. This chain is what makes the KMP fallback (`j = lps[j−1]`) correct: on mismatch you try successively shorter confirmed borders.

### 11.2 Periods, and why `period = n − lps[n−1]`
A **period** of `w` (length `n`) is an integer `p` with `w[i] = w[i+p]` for all valid `i`. **Border–period duality:** `w` has a border of length `b` **iff** `w` has a period `p = n − b`. *Proof:* a border of length `b` means `w[0..b−1] = w[n−b..n−1]`; setting `p = n − b`, this says `w[i] = w[i+p]` on the overlap, i.e. `p` is a period; the converse reverses the argument. Hence the **longest border** corresponds to the **smallest period** `p = n − lps[n−1]`. The string is a **repetition** of a unit of length `p` iff `p` divides `n`. (This single identity solves "Repeated Substring Pattern" and "shortest repeating unit" in O(n).)

### 11.3 Why KMP runs in linear time (amortized potential)
Track the pattern pointer `j` as a **potential** `Φ = j ≥ 0`. Each text character is processed once (`i` strictly increases, n steps). A successful comparison **increases** `j` by 1; the failure step `j = lps[j−1]` **decreases** `j` by at least 1 and does no other work. Since `j` increases at most `n` times total (once per text char at most) and starts/stays ≥ 0, the **total number of decreases is ≤ the total number of increases ≤ n**. Therefore the number of `while`-loop iterations across the whole search is O(n), giving **O(n + m)** including the O(m) `lps` build (same argument on the pattern). ∎

### 11.4 Rabin–Karp collision probability
Model the polynomial hash with a **random base** `b` modulo a prime `M`. Two distinct length-`m` strings collide iff their difference polynomial (degree < m) vanishes at `b`. A nonzero polynomial of degree < m has at most `m − 1` roots in the field `Z_M`, so for a uniformly random `b ∈ {0,…,M−1}` the collision probability is **≤ (m−1)/M**. Over a text with `n − m + 1` windows, the expected number of **spurious** (hash-equal but string-unequal) matches is `≤ n·(m−1)/M`, which is `o(1)` for `M ≫ n·m`. Each spurious match costs O(m) to verify, so expected total verification work is O(n + m), preserving the linear expected bound. **Double hashing** (two independent moduli) squares the safety: collision probability `≈ ((m−1)/M)²`. ∎

### 11.5 Suffix-array identities
With suffix array `SA` and LCP array, two classic counts:
- **Number of distinct substrings** `= n(n+1)/2 − Σᵢ lcp[i]`. *Reason:* `n(n+1)/2` is the count of all substrings (= all prefixes of all suffixes); sorting suffixes groups equal prefixes adjacently, and `lcp[i]` counts the prefixes the `i`-th suffix shares with its predecessor — i.e., the **duplicates** to subtract.
- **Longest repeated substring** `= max(lcp)`, occurring at the two adjacent suffixes achieving it. *Reason:* a repeated substring is a common prefix of two suffixes; the longest common prefix between **adjacent** sorted suffixes maximizes it (any pair's LCP is the minimum LCP along the range between them, which is ≤ an adjacent LCP).

---

## 12. Problem-Solving Framework

```
STEP 1 — WHAT STRING TASK IS IT?
   one-pattern search / all occurrences        → KMP or Z-function.
   period / border / shortest repeating unit   → KMP failure function.
   substring equality at scale / duplicates    → rolling hash (Rabin–Karp).
   longest / count of palindromic substrings   → Manacher.
   many patterns at once                        → Aho–Corasick.
   repeated queries on a fixed string          → suffix array + LCP / automaton.

STEP 2 — CHECK CONSTRAINTS → PICK ALGORITHM
   n, m sizes; one query vs many; deterministic vs randomized OK; alphabet size.
   small n + palindromes → expand-around-center; large → Manacher.

STEP 3 — BUILD THE STRUCTURE
   KMP: build lps. Z: run on P+sep+T. Hash: choose large prime + random base.
   suffix array: doubling/SA-IS, then Kasai LCP.

STEP 4 — RUN & EXTRACT
   search → list of indices; failure function → period/borders;
   Manacher → radii → longest/count; suffix array → distinct count / LRS / search.

STEP 5 — VERIFY & EDGE-CASE
   empty pattern/text, m > n, overlapping matches, hash verification,
   even/odd palindrome centers, Unicode. Confirm O(n+m) / build cost.
```

---

## 13. Practice Problems

### Easy
1. **Implement strStr() / first occurrence.** *Why here:* the base pattern-matching task. *Key insight:* KMP/Z gives O(n+m); explain why the text pointer never backtracks.
2. **Longest Common Prefix (array of strings).** *Why here:* warm-up on prefixes. *Key insight:* vertical scan or trie; sets up border thinking.
3. **Repeated Substring Pattern.** *Why here:* failure-function classic. *Key insight:* `n % (n − lps[n−1]) == 0`.
4. **Valid Anagram / Group Anagrams.** *Why here:* hashing of character content. *Key insight:* count vectors as hash keys (bridges to rolling hashes).

### Medium
5. **Longest Happy Prefix.** *Why here:* directly the failure function. *Key insight:* the answer is `lps[n−1]`.
6. **Shortest Palindrome.** *Why here:* KMP on `s + '#' + reverse(s)`. *Key insight:* the longest palindromic **prefix** is `lps` of the combined string.
7. **Longest Palindromic Substring.** *Why here:* Manacher (or expand-around-center). *Key insight:* mirror symmetry → O(n); remember even centers.
8. **Find All Anagrams / Permutation in String.** *Why here:* fixed-window matching (sliding window + counts). *Key insight:* a frequency window, not literal matching (Topic 29 crossover).
9. **Repeated DNA Sequences / Longest Duplicate Substring.** *Why here:* rolling hash. *Key insight:* hash all length-k windows; binary search k for the longest duplicate.

### Hard
10. **Stream of Characters (multi-pattern).** *Why here:* Aho–Corasick. *Key insight:* trie + failure links match a dictionary against a stream.
11. **Distinct Subsequences / Number of Distinct Substrings.** *Why here:* suffix array + LCP. *Key insight:* `n(n+1)/2 − Σ lcp` for distinct substrings.
12. **Sum of Scores of Built Strings / prefix-suffix matching.** *Why here:* the Z-function in anger. *Key insight:* `z[i]` sums give per-prefix match scores.
13. **Concatenated Substring / substring with all words.** *Why here:* hashing + sliding window over word-length blocks. *Key insight:* fingerprint words; slide aligned windows.
14. **Minimum String Rotation (Booth's / least rotation).** *Why here:* periodicity + clever matching. *Key insight:* run a KMP/Z-style scan over `s + s` to find the lexicographically least rotation.

**Difficulty progression:** Easy = the base search and prefix/period facts → Medium = failure-function applications, Manacher palindromes, frequency-window matching, and rolling-hash duplicate detection → Hard = multi-pattern Aho–Corasick, suffix-array substring counting, Z-function scoring, and rotation/periodicity problems.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **Naive search is O(n·m)**; the classics reuse confirmed matches to hit **O(n+m)**.
- **KMP:** `lps[i]` = longest border; on mismatch `j = lps[j−1]` (slide pattern, never rescan text).
- **Z-function:** `z[i]` = match length to the prefix; a Z-box reuses mirror values.
- **Rabin–Karp:** rolling hash, **verify** on a hit; random base + big prime.
- **Manacher:** longest/count of palindromic substrings in **O(n)** via mirror symmetry.
- **Suffix array + LCP:** preprocess once → distinct substrings, longest repeated substring, search.

### ⏳ 5-Minute Revision
- **KMP build:** two pointers; `lps[i]` from the previous border, falling back via `lps[length−1]`.
- **Period:** `period = n − lps[n−1]`; `s` is a repetition iff `period | n`. **Borders** form the chain `lps[n−1] → lps[lps[n−1]−1] → …`.
- **Z-search:** run `z` on `P + sep + T`; `z[i] == m` marks an occurrence.
- **Rolling hash:** `h = h·b + c` to extend, `h = (h − leave·b^{m−1})·b + enter` to slide; verify; double-hash for safety; collision ≤ (m−1)/M.
- **Manacher:** transform with `#`/sentinels (all-odd), reuse `min(R−i, p[mirror])`, expand, move `(C,R)`; O(n) because `R` is monotone.
- **Suffix array:** doubling O(n log²n) (SA-IS O(n)); **Kasai** LCP O(n); distinct substrings `= n(n+1)/2 − Σ lcp`; LRS `= max(lcp)`.
- **Multi-pattern:** **Aho–Corasick** = trie + KMP failure links.
- **Traps:** `lps[j−1]` not `lps[j]`; rescanning text; missing hash verification; tiny modulus; missing Z separator; even palindrome centers; substring vs subsequence.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Find pattern / all occurrences | **KMP** or **Z** (O(n+m)); text pointer never backtracks. |
| Shortest repeating unit / period | **failure function**: `period = n − lps[n−1]`. |
| Longest happy prefix | answer = `lps[n−1]`. |
| Shortest palindrome | KMP on `s + '#' + reverse(s)`. |
| Longest / count palindromic substrings | **Manacher** (O(n)); expand-around-center for tiny n. |
| Duplicate / repeated substring at scale | **rolling hash** (+ verify, + binary search length). |
| Many patterns at once | **Aho–Corasick** (trie + failure links). |
| Distinct substrings / longest repeated | **suffix array + LCP**. |
| Match-length-to-prefix per index | **Z-function**. |
| Why O(n+m)? | reuse confirmed matches; pointer never rescans; amortized fallbacks. |

**Golden rules:**
1. **Reuse, don't recompare** — the failure function (borders), the Z-box, the palindrome mirror, the rolling hash.
2. **KMP:** fall back with **`lps[j−1]`**; the **text pointer never backtracks** ⇒ O(n+m).
3. **Rabin–Karp:** rolling hash is O(1) per slide, but **always verify** a hash hit; randomize the base.
4. **Manacher** is O(n) because the right boundary is **monotone**; map the center back with `(center − radius)//2`.
5. **Preprocess once for many queries** — suffix array + LCP (or suffix automaton) on a fixed string.

---

*End of Topic 35 — String Algorithms. Type `CONTINUE` for Topic 36 — Computational Geometry: points and vectors, the cross product and orientation test, convex hull (Andrew's monotone chain / Graham scan), segment intersection, line sweep, and the closest-pair-of-points algorithm.*
