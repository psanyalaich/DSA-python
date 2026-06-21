# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01 | Big-O Analysis | ✅ done |
| 02 | Recursion | ✅ done |
| 03 | Arrays | ✅ done |
| **04** | **Strings** | ✅ **this file** |
| 05 | Hashing | ⬜ next (type `CONTINUE`) |
| 06–37 | … (Linked Lists → Mathematical Algorithms) | ⬜ |

---

# Topic 04 — Strings

> A string is just an **array of characters** — but one with a personality-defining twist: in Python (and Java, C#, JavaScript) it is **immutable**. That single fact explains the most common string bug (`+=` in a loop → O(n²)), the most common fix (`''.join`), and half the design of string algorithms. This topic also nails the **encoding** knowledge (ASCII / Unicode / UTF-8) interviewers love to probe, and sets up the heavyweight String Algorithms in Topic 35.

---

## 1. What Is It?

### Formal definition
A **string** is a finite, ordered **sequence of characters** drawn from an alphabet. Physically it is stored like an array — characters in sequence, accessible by index. In Python 3, a `str` is specifically an **immutable sequence of Unicode code points**; a `bytes` object is an **immutable sequence of integers 0–255** (raw bytes).

### Intuition
Picture **beads threaded on a wire in a fixed order** — you can *read* any bead by position, but you cannot pop one out and slot another in without **re-threading a whole new wire**. That "make a new wire" cost is the essence of immutability and the source of most string performance traps.

### Real-world analogy
- **A printed word** — to "change" a typo you don't edit the ink; you reprint the word.
- **A DNA sequence** (`ACGT…`) — an ordered chain of symbols you read along.
- **A license plate** — fixed slots, each a character, read left to right.

### Why it exists
1. **Text is everything** — names, files, JSON, URLs, source code, DNA. Strings are how computers hold human- and machine-readable text.
2. **Immutability buys safety & speed elsewhere** — immutable strings can be **shared freely** (no defensive copying), **hashed once** (so they're great `dict`/`set` keys), and **interned** (deduplicated). The cost is that *edits* make new objects.
3. **A specialized array** — strings get text-aware operations (case, search, split, encode) on top of array indexing.

---

## 2. Core Theory

### 2.1 A string is a character array (with O(1) indexed access)
Like any array (Topic 03), `s[i]` is **O(1)** — direct address arithmetic into a contiguous block of characters/code units. Length is stored, so `len(s)` is O(1).

### 2.2 Immutability — the defining property
In Python you **cannot** change a string in place:
```python
s = "cat"
s[0] = "b"          # ✗ TypeError: 'str' object does not support item assignment
```
Every "modification" **creates a brand-new string**:
```python
s = "b" + s[1:]     # ✓ builds a new "bat"; the old "cat" is untouched
```
**Consequences that drive real code:**
- **`s += c` inside a loop is O(n²)** — each `+=` copies all characters accumulated so far (§2.3, §6.1).
- Strings are **hashable** → usable as `dict`/`set` keys; their hash is computed once and cached.
- Strings can be **safely shared** between parts of a program with no risk of mutation.
- To "edit" efficiently, **collect pieces in a list and `''.join()` once**, or use a mutable `bytearray`.

### 2.3 Why concatenation in a loop is quadratic
Because the result string is rebuilt every time:
```
result = ""                  # build "abcd" char by char
+= 'a': copy 0 chars → "a"
+= 'b': copy 1 char  → "ab"
+= 'c': copy 2 chars → "abc"
+= 'd': copy 3 chars → "abcd"
total copies = 0+1+2+3 = n(n−1)/2 = Θ(n²)
```
> 🔧 **The fix is universal:** accumulate in a `list` (O(1) amortized append) and call `''.join(parts)` once → **O(n)**.
> *Honest footnote:* CPython has a fragile optimization that **sometimes** makes `s += c` amortized O(n) (when `s`'s refcount is 1 and it can resize in place), but it's an implementation detail, isn't guaranteed, and breaks on PyPy/Jython or with extra references. **Treat `+=`-in-a-loop as O(n²) and use `join`.**

### 2.4 Character encodings (the part people fumble)
Characters are ultimately **numbers**. How those numbers map to bits is the encoding:

| Encoding | Range / width | Notes |
|---|---|---|
| **ASCII** | 0–127, 7 bits | English letters, digits, punctuation. `'A'=65`, `'a'=97`, `'0'=48`. |
| **Latin-1 / extended ASCII** | 0–255, 8 bits | adds accented Western European chars. |
| **Unicode** (the *character set*) | code points `U+0000`–`U+10FFFF` | a universal numbering of ~every character, emoji, script. |
| **UTF-8** (an *encoding* of Unicode) | 1–4 bytes/char, **ASCII-compatible** | dominant on the web; variable width. |
| **UTF-16 / UTF-32** | 2 or 4 bytes/char | fixed-ish widths; used internally by some platforms. |

Key distinctions:
- **Code point ≠ byte ≠ visible character.** In UTF-8 one emoji can be 4 bytes; some "characters" you see (e.g., an emoji with a skin-tone modifier) are several code points (a *grapheme cluster*).
- **Python 3:** `str` is a sequence of **code points** (`len("café") == 4`); `bytes` is raw bytes. Convert with `s.encode('utf-8')` → `bytes` and `b.decode('utf-8')` → `str`.
- **`ord(c)` ↔ `chr(i)`** map a single character to/from its code point: `ord('a') == 97`, `chr(97) == 'a'`.

### 2.5 Lexicographic comparison
`<`, `==`, `>` compare **character by character by code point**, like dictionary order: at the first differing position, the smaller code point wins; if one is a prefix of the other, the shorter is smaller. `"apple" < "apply"` because `'e'(101) < 'y'(121)` at index 4.

### 2.6 String interning (Python optimization — don't rely on it)
CPython **interns** some strings (short literals, identifiers) so identical ones share one object; then `is` *happens* to work. **Never use `is` to compare string values** — use `==`. Interning is an internal memory optimization, not a semantic guarantee.

### 2.7 Substring vs subsequence (a constant source of confusion)
- **Substring (contiguous):** a slice — characters in a row. `"bcd"` is a substring of `"abcde"`.
- **Subsequence (order kept, gaps allowed):** delete some characters, keep the rest in order. `"bce"` is a subsequence of `"abcde"` but **not** a substring.
- **Prefix / suffix:** substrings anchored at the start / end.
This distinction picks your technique: **contiguous → sliding window / string-matching**; **subsequence → DP** (Topic 24).

---

## 3. Visual Understanding

### 3.1 String as an indexed character array
```
s = "HELLO"
index:     0    1    2    3    4
         ┌────┬────┬────┬────┬────┐
         │ H  │ E  │ L  │ L  │ O  │
         └────┴────┴────┴────┴────┘
neg idx:  -5   -4   -3   -2   -1        s[-1] = 'O',  len(s) = 5
```

### 3.2 Immutability — edits create new objects
```
s = "cat"
s[0] = "b"           ✗  TypeError (no in-place item assignment)

s = "b" + s[1:]      ✓  builds a NEW string
   ┌───────┐             ┌───────┐
   │ "cat" │  (old,      │ "bat" │  (new — s now refers here)
   └───────┘   untouched)└───────┘
```

### 3.3 The `+=` blowup vs the `join` fix
```
✗ QUADRATIC                          ✓ LINEAR
result = ""                          parts = []
for c in word:                       for c in word:
    result += c   # copies all           parts.append(c)   # O(1) amortized
                  # → O(n²)           result = "".join(parts)  # one pass O(n)
```

### 3.4 Encoding: character → number → bits
```
char   code point   binary (8-bit)
 'A'      65         0100 0001
 'a'      97         0110 0001     ← 'a' = 'A' + 32  (the case bit)
 '0'      48         0011 0000
 ' '      32         0010 0000

ord('c') - ord('a') = 2    →  used to index a size-26 frequency array
```

### 3.5 Substring vs subsequence
```
S = "a b c d e"      (indices 0..4)
substring  (contiguous):  "bcd" ✓     "bce" ✗  (skips index 3)
subsequence(order, gaps): "bce" ✓     "ace" ✓  "eca" ✗ (order broken)

# substrings  = n(n+1)/2 = 15      # subsequences = 2ⁿ = 32
```

---

## 4. Python Implementation

### 4.1 Beginner — core operations & methods

```python
s = "Hello, World"

s[0]                 # 'H'         O(1) access
s[-1]                # 'd'         negative index from the end
s[7:12]              # 'World'     O(k) slice (new string)
s[::-1]              # reverse     O(n) (new string)
len(s)               # 12          O(1)
"World" in s         # True        substring search
s.lower(); s.upper() # case (new strings)
s.split(", ")        # ['Hello', 'World']
"  hi ".strip()      # 'hi'        trim whitespace
s.replace("l", "L")  # 'HeLLo, WorLd'  (new string)
s.startswith("He")   # True
"a1".isalnum(), "a".isalpha(), "1".isdigit()   # text predicates
ord('a'), chr(97)    # 97, 'a'     char ↔ code point
"-".join(["a","b","c"])   # 'a-b-c'   the builder
f"{s} has {len(s)} chars"  # f-string formatting
```

### 4.2 Interview — the patterns you reuse constantly

```python
from collections import Counter

# (a) BUILD strings the right way (never += in a loop)
def build_upper(word):
    parts = []
    for c in word:
        parts.append(c.upper())
    return "".join(parts)            # O(n) total

# (b) ANAGRAM check — frequency count, O(n) (beats sorting's O(n log n))
def is_anagram(s, t):
    if len(s) != len(t):
        return False
    return Counter(s) == Counter(t)  # one pass each; dict-equality compare

# alt with a fixed 26-array (lowercase a–z) — O(n), O(1) space, no hashing:
def is_anagram_arr(s, t):
    if len(s) != len(t):
        return False
    cnt = [0] * 26
    for cs, ct in zip(s, t):
        cnt[ord(cs) - ord('a')] += 1     # 'a'..'z' → index 0..25
        cnt[ord(ct) - ord('a')] -= 1
    return all(x == 0 for x in cnt)

# (c) PALINDROME — two pointers, O(n) time, O(1) space (no reversed copy)
def is_palindrome(s):
    i, j = 0, len(s) - 1
    while i < j:
        if s[i] != s[j]:
            return False
        i += 1
        j -= 1
    return True
# (s == s[::-1] also works but uses O(n) extra space for the reversed copy)

# (d) CHARACTER FREQUENCY map
freq = Counter("mississippi")        # {'i':4, 's':4, 'p':2, 'm':1}
```

### 4.3 Optimized — mutable buffers, fast mappings, encoding

```python
# (1) bytearray = MUTABLE string-like buffer (edit in place, O(1) per char)
buf = bytearray(b"cat")
buf[0] = ord('b')                    # ✓ in-place → bytearray(b'bat')
result = buf.decode()                # back to str when done

# (2) str.translate — fastest bulk char remapping (vowel strip, ROT, cleanup)
table = str.maketrans("aeiou", "*****")
"education".translate(table)         # 'ed*c*t**n'

# (3) Encoding round-trip (str ↔ bytes)
b = "café".encode("utf-8")           # b'caf\xc3\xa9'  (é = 2 bytes in UTF-8)
b.decode("utf-8")                    # 'café'
len("café"), len(b)                  # 4 code points, 5 bytes — they differ!

# (4) Sorted string (anagram canonical form / grouping key)
"".join(sorted("dcba"))              # 'abcd'   (sorted returns a list of chars)
```

### 4.4 Python tricks & gotchas (high-frequency)

| Pattern / pitfall | Note |
|---|---|
| `''.join(parts)` | **the** way to build strings; O(total length) |
| `s[::-1]` | reverse (new string); two pointers if you need O(1) space |
| `Counter(s)` | one-line frequency map; `Counter(s) == Counter(t)` for anagrams |
| `ord(c) - ord('a')` | map `'a'..'z'` → `0..25` for a size-26 count array |
| f-strings `f"{x}"` | clearest, fastest formatting |
| `str.split()` (no arg) | splits on **any** whitespace and drops empties |
| `str.translate` + `maketrans` | bulk replace/delete chars in one pass |
| `s += c` in a loop ⚠️ | **O(n²)** — use a list + join |
| assuming **ASCII only** ⚠️ | breaks on Unicode; `len`/indexing are by **code point**, not byte |
| `s is t` for equality ⚠️ | wrong — use `==`; interning is not a guarantee |
| slicing **copies** ⚠️ | a slice inside a loop hides O(n²) |
| case/whitespace not normalized ⚠️ | `.lower()`, `.strip()` before comparing when the problem implies it |

---

## 5. Complexity Analysis

| Operation | Time | Space | Why |
|---|---|---|---|
| Access `s[i]` | O(1) | O(1) | indexed code-point access |
| `len(s)` | O(1) | O(1) | length stored |
| Slice `s[a:b]` (size k) | O(k) | O(k) | builds a new string |
| Reverse `s[::-1]` | O(n) | O(n) | new string |
| Concatenate `s + t` | O(n+m) | O(n+m) | new string |
| **`s += c` in a loop (n×)** | **O(n²)** | O(n) | each step copies all so far |
| `''.join(list)` (total len L) | O(L) | O(L) | single allocation |
| Substring search `t in s` / `find` | ~O(n·m) worst, fast typ. | O(1) | Python uses an optimized matcher |
| `replace` / `split` | O(n) | O(n) | scan + build new strings |
| Compare `s == t` | O(min(n,m)) | O(1) | char-by-char, early exit |
| `sorted(s)` | O(n log n) | O(n) | returns a list of chars |
| Frequency `Counter(s)` | O(n) | O(σ) | one pass; σ = alphabet size |
| `ord` / `chr` | O(1) | O(1) | integer ↔ char |

**Why immutability shows up everywhere:** any operation that "changes" a string is really *constructing* one → its cost is proportional to the new string's length. That's why concatenation is O(n+m), why repeated `+=` is O(n²), and why the `list`+`join` idiom exists.

---

## 6. Dry Runs

### 6.1 `+=` quadratic blowup (`build "abcd"`)

```
result=""                       copies this step    total copies
+= 'a' → "a"     (copy "")             0                  0
+= 'b' → "ab"    (copy "a")            1                  1
+= 'c' → "abc"   (copy "ab")           2                  3
+= 'd' → "abcd"  (copy "abc")          3                  6
                                            = 0+1+2+3 = n(n−1)/2 → Θ(n²)
```
vs `parts=['a','b','c','d']; ''.join(parts)` → one pass, **Θ(n)**.

### 6.2 Anagram via 26-count array (`s="anagram", t="nagaram"`)

```
zip walks pairs; cnt[ord(c)-ord('a')] += for s, -= for t
(a,n): cnt[a]+1, cnt[n]-1
(n,a): cnt[n]+1, cnt[a]-1
(a,g): cnt[a]+1, cnt[g]-1
(g,a): cnt[g]+1, cnt[a]-1
(r,r): cnt[r]+1, cnt[r]-1   → net 0
(a,a): net 0
(m,m): net 0
final cnt = all zeros  → True (anagram), in O(n) time, O(1) space
```

### 6.3 Palindrome two-pointer (`s="racecar"`)

```
i→                 ←j
r a c e c a r   s[0]=r == s[6]=r ✓ → i=1, j=5
  a c e c a       s[1]=a == s[5]=a ✓ → i=2, j=4
    c e c         s[2]=c == s[4]=c ✓ → i=3, j=3
      e           i ≥ j → stop → True     (O(n) time, O(1) space)
```

---

## 7. Patterns Recognition

### 7.1 The big string patterns (and what triggers them)

| Pattern | Trigger words / clues | Technique | Complexity |
|---|---|---|---|
| **Anagram / permutation** | "anagram", "rearrange to form", "same letters" | frequency count (Counter / 26-array) or sort | O(n) / O(n log n) |
| **Palindrome** | "palindrome", "reads same forwards/backwards" | two pointers; or expand-around-center for *longest* | O(n) / O(n²) |
| **Substring search / window** | "contiguous substring", "longest/smallest substring with…", "without repeating" | sliding window (Topic 29) + hash map/set | O(n) |
| **Pattern matching** | "find pattern in text", "occurrences of P in S" | KMP / Z / Rabin-Karp (Topic 35) | O(n+m) |
| **Subsequence / edit** | "subsequence", "edit/transform", "common subsequence", "delete to make equal" | **DP** (Topic 24): LCS, edit distance | O(n·m) |
| **Prefix queries / autocomplete** | "starts with", "prefix", "dictionary of words" | **Trie** (Topic 14) | O(len) per op |
| **Grouping** | "group anagrams", "categorize words" | hash map keyed by canonical form (sorted / count tuple) | O(n·k) |

### 7.2 Keywords & hidden clues
- "**contiguous substring**" → sliding window (**not** subsequence → that's DP).
- "**without repeating characters / at most k distinct**" → sliding window + counts.
- "**anagram / permutation**" → frequency map; equal length is a quick pre-check.
- "**palindrome**" → two pointers (check) or expand-around-center (longest).
- "**starts with / prefix / autocomplete**" → trie.
- "**pattern occurrences / matching**" → KMP / Rabin-Karp.
- "**lexicographically smallest/largest**" → greedy + comparison, sometimes a stack (Topic 32).

### 7.3 The golden string rule
> **Build, don't concatenate.** Whenever you assemble a string piece-by-piece, push to a `list` and `''.join` at the end. This one habit eliminates the most common string performance failure.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"Why are strings immutable?"** → safe sharing (no defensive copies), hashable (great `dict`/`set` keys, hash cached), enable interning; the cost is that edits allocate new strings.
- **"Reverse a string."** → `s[::-1]` (O(n) space) or two-pointer on a list/`bytearray` (O(1) extra). Note you can't reverse a `str` in place.
- **"Check anagram."** → frequency count O(n) (preferred) or `sorted(s)==sorted(t)` O(n log n).
- **"What's wrong with `+=` in a loop?"** → O(n²) from repeated copying; use `''.join`.

### 8.2 Follow-up questions to anticipate
- "Is your solution **case-sensitive**? Unicode-safe? What about whitespace/punctuation?"
- "What's the **alphabet**? Lowercase a–z (→ size-26 array) or full Unicode (→ hash map)?"
- "Can you do it in **O(1) extra space**?" (two pointers / in-place on a mutable buffer.)
- "Bytes vs characters — what does `len` count?" (code points, not bytes.)
- "Can you avoid re-scanning?" (sliding window / rolling hash.)

### 8.3 Edge cases to handle proactively
- **Empty string** (`""`) and **single character**.
- **Case sensitivity** and **leading/trailing/inner whitespace** — normalize if the problem implies it.
- **Non-ASCII / Unicode** input — don't assume 256 chars.
- **Duplicate characters**, **all-same**, **already a palindrome/anagram**.
- **Off-by-one** in slice/loop bounds (`s[i:j]` excludes `j`).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| `s += c` in a loop (O(n²)) | accumulate in a `list`, then `''.join` |
| Trying `s[i] = x` (in-place) | strings are immutable — rebuild, or use `bytearray`/list |
| Assuming **ASCII-only** / 256 chars | use a `dict` for general alphabets; `len`/index are by code point |
| Confusing **bytes vs str** | encode/decode explicitly; `len(bytes) ≠ len(str)` for non-ASCII |
| `s is t` to test equality | use `==`; never rely on interning |
| Slicing inside a loop | each slice **copies** → hidden O(n²); use indices |
| Forgetting case/whitespace normalization | `.lower()`, `.strip()`, filter non-alphanumerics first |
| Substring vs subsequence mix-up | contiguous → window/matching; gaps allowed → DP |
| Sorting to check anagrams when O(n) needed | use a frequency count instead |

### 8.5 Phrases that score points
- "I'll **build a list and `join`** to keep it O(n) instead of the O(n²) of repeated `+=`."
- "Lowercase-only alphabet → I'll use a **size-26 count array** for O(1) space; for Unicode I'd switch to a hash map."
- "Since strings are immutable, an in-place answer needs a **`bytearray`** or a list of chars."
- "This is a **subsequence** problem, so it's DP, not a sliding window."

---

## 9. Variations

### 9.1 Mutable text: `bytes` vs `bytearray` vs `str`

| Type | Mutable? | Elements | Use for |
|---|---|---|---|
| `str` | ❌ | Unicode code points | text |
| `bytes` | ❌ | ints 0–255 | raw/binary data, encoded text |
| `bytearray` | ✅ | ints 0–255 | **in-place** byte/char editing |

### 9.2 The "StringBuilder" idea
Other languages give a `StringBuilder`/`StringBuffer` for amortized-O(1) appends. Python's idiomatic equivalent is **`list` + `''.join`** (or `io.StringIO` for streaming/incremental writes).

### 9.3 Rope (for huge, heavily-edited text)
A **rope** stores text as a balanced tree of small chunks, giving **O(log n)** insert/delete/concat in the middle of *gigantic* documents (text editors) — trading away O(1) indexing. Niche but worth naming.

### 9.4 Canonical forms for grouping
To group/compare by "same letters," map each string to a **canonical key**: the **sorted string** (`O(k log k)`) or a **character-count tuple** (`O(k)`). Equal keys ⇒ anagrams. This is the engine of "Group Anagrams."

### 9.5 Trade-offs at a glance

| Want | Choose |
|---|---|
| Read by index, share safely, hash as key | immutable `str` |
| Edit characters in place | `bytearray` (or list of chars + join) |
| Build incrementally | `list` + `''.join` / `io.StringIO` |
| Edit the middle of huge text | rope |
| O(1) anagram key | count tuple over sorted string |

---

## 10. Connections

```
STRINGS (Topic 04)  ── an (immutable) array of characters ──┐
   │                                                         │
   ├── IS an Array (03): O(1) index, but edits build anew    │
   │                                                         │
   ├── + Hashing (05): frequency maps (anagrams, windows),   │
   │                   Rabin–Karp rolling hash, grouping     │
   ├── + Two Pointers (30): palindrome check, reversal       │
   ├── + Sliding Window (29): longest/shortest substring,    │
   │                          no-repeat, at-most-k-distinct  │
   ├── + Dynamic Programming (24): edit distance, LCS,       │
   │                               palindromic subsequence   │
   ├── → Tries (14): prefixes, autocomplete, word dictionaries│
   └── → String Algorithms (35): KMP, Z-function, Rabin–Karp,│
                                  suffix arrays/automata      │
```

**Mantra:** *A string is an array you can't edit in place. Ask: contiguous (window / matching) or with gaps (DP)? counts/grouping (hashing)? prefixes (trie)? — and always build with `join`.*

---

## 11. Mathematical Foundation

### 11.1 Characters are integers (base/offset arithmetic)
Encodings make `'a'..'z'` a contiguous integer block, so:
- `ord(c) - ord('a')` ∈ `0..25` → index into a size-26 frequency array (the cheapest possible counting structure).
- `'a' = 'A' + 32` → the single **case bit**; `chr(ord('A') + 32) == 'a'`.
- Caesar/ROT ciphers and digit parsing (`ord(d) - ord('0')`) are just modular arithmetic on these integers.

### 11.2 Counting strings, substrings, subsequences
- **Distinct strings** of length `k` over an alphabet of size `σ`: `σ^k`. (26⁵ five-letter lowercase words ≈ 11.9M.)
- **Non-empty contiguous substrings** of a length-`n` string: choose a start ≤ end → `n(n+1)/2 = Θ(n²)`. (Why brute-force substring enumeration is quadratic.)
- **Subsequences** (each char in or out): `2ⁿ` including the empty one → why subsequence search without DP is exponential.

### 11.3 Permutations & anagrams (multinomial)
- An `n`-char string of **distinct** characters has `n!` anagrams.
- With **repeats** (counts `c₁,…,c_k`), distinct anagrams = `n! / (c₁!·c₂!·…·c_k!)` (the multinomial coefficient). E.g. `"aab"` → `3!/2! = 3`.

### 11.4 Polynomial / rolling hash (Rabin–Karp preview, Topic 35)
Treat a string as a number in base `b`:
```
hash(s) = ( s[0]·b^(m−1) + s[1]·b^(m−2) + … + s[m−1]·b^0 )  mod q
```
A **rolling** update removes the leading char and appends the next in **O(1)**, letting you compare an `m`-length pattern against every window of an `n`-text in **O(n + m)** average — the math that powers substring search by hashing.

### 11.5 Lexicographic order is a total order
Comparing by code point at the first differing index defines a **total order** on strings (the basis of sorting words, ordering trie children, and "lexicographically smallest" greedy problems).

---

## 12. Problem-Solving Framework

```
STEP 1 — CLASSIFY
   Contiguous substring or subsequence? Counts/anagram/grouping?
   Matching a pattern? Prefix queries? Palindrome?

STEP 2 — PIN DOWN THE ALPHABET & RULES
   a–z only (→ size-26 array, O(1) space) or full Unicode (→ dict)?
   Case-sensitive? Whitespace/punctuation? Bytes vs characters?

STEP 3 — MATCH TO A TECHNIQUE
   contiguous + "longest/shortest/no-repeat" → sliding window
   counts/anagram/group                      → hash map / count array
   palindrome                                → two pointers / expand-center
   pattern occurrences                       → KMP / Rabin–Karp (Topic 35)
   subsequence / edit / transform            → DP (Topic 24)
   prefixes / autocomplete                   → trie (Topic 14)

STEP 4 — BUILD CAREFULLY & HANDLE EDGES
   Assemble output with a list + ''.join (never += in a loop).
   Edges: "", single char, case, whitespace, duplicates, Unicode.

STEP 5 — VERIFY COMPLEXITY
   Confirm no hidden O(n²) (slicing/concat in loops). State time & space;
   note O(1) space if using a 26-array / two pointers.
```

---

## 13. Practice Problems

### Easy
1. **Valid Anagram.** *Why here:* the frequency-count primitive. *Key insight:* equal length + equal counts; O(n) beats sorting.
2. **Valid Palindrome (ignore non-alphanumeric, case).** *Why here:* two pointers + normalization. *Key insight:* skip non-alnum, compare lowercased ends.
3. **Reverse String / Reverse Words.** *Why here:* immutability → reverse on a list/`bytearray`. *Key insight:* `str` can't reverse in place; use two pointers on a mutable buffer.
4. **First Unique Character.** *Why here:* a single frequency pass + a second scan. *Key insight:* count, then find the first count-1.

### Medium
5. **Longest Substring Without Repeating Characters.** *Why here:* the canonical **sliding window** + last-seen map. *Key insight:* expand right, jump left past the last duplicate.
6. **Group Anagrams.** *Why here:* hashing by a **canonical key**. *Key insight:* sorted string or count tuple as the dict key.
7. **Longest Palindromic Substring.** *Why here:* expand-around-center, O(n²); intro to Manacher's (Topic 35). *Key insight:* each index (and gap) is a possible center.
8. **String to Integer (atoi) / Multiply Strings / Add Strings.** *Why here:* careful char↔digit arithmetic and edge handling, no built-in conversion. *Key insight:* `ord(d) - ord('0')`, carry, sign, overflow rules.
9. **Find All Anagrams in a String / Permutation in String.** *Why here:* **fixed-size sliding window** with a running count match. *Key insight:* slide a window of `len(p)`, keep counts equal.

### Hard
10. **Minimum Window Substring.** *Why here:* the hardest **variable window** — expand to satisfy, contract to minimize. *Key insight:* track how many required chars are satisfied; shrink while valid.
11. **Edit Distance / Longest Common Subsequence.** *Why here:* the flagship **string DP** problems. *Key insight:* `dp[i][j]` from `dp[i−1][j−1]`, `dp[i−1][j]`, `dp[i][j−1]` (Topic 24).
12. **Implement strStr / KMP — pattern matching in O(n+m).** *Why here:* beat naive O(n·m) using the failure function. *Key insight:* precompute longest proper prefix-suffix to avoid re-matching (Topic 35).

**Difficulty progression:** Easy = single passes with a count map / two pointers → Medium = sliding windows and hashing-by-canonical-key, plus careful char arithmetic → Hard = variable-window optimization, 2-D string DP, and linear-time pattern matching.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- A string is an **(immutable) array of characters** → `s[i]` O(1), but every edit **builds a new string**.
- **`s += c` in a loop = O(n²)** → fix with `list` + **`''.join`** (O(n)).
- **`str` = Unicode code points; `bytes` = raw bytes** → `len` counts code points, not bytes.
- **Anagram** = frequency count (O(n)); **palindrome** = two pointers (O(n), O(1) space).
- **Contiguous → window/matching; gaps allowed → DP.**

### ⏳ 5-Minute Revision
- **Immutability consequences:** no in-place edit; hashable (great keys); safe sharing; use `bytearray`/list+join to "edit."
- **Encodings:** ASCII (0–127), Unicode code points, **UTF-8** (1–4 bytes, ASCII-compatible). `ord`/`chr` convert char↔int; `'a' = 'A'+32`.
- **Costs:** access O(1); slice/reverse/concat O(len); `+=` loop O(n²); `join` O(L); compare O(min len); `sorted(s)` O(n log n); `Counter` O(n).
- **Pattern map:** anagram→counts; palindrome→two pointers/expand-center; substring→sliding window; matching→KMP/Rabin-Karp; subsequence/edit→DP; prefix→trie; grouping→hash by canonical key.
- **Math:** `ord(c)-ord('a')` → 0–25 array; substrings n(n+1)/2; subsequences 2ⁿ; anagrams n!/(∏cᵢ!); rolling hash for O(n+m) search.
- **Top traps:** `+=` quadratic; assuming ASCII-only; `is` for equality; slicing in loops; forgetting case/whitespace normalization; substring vs subsequence.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Building a string | `list` + `''.join` — **never** `+=` in a loop (O(n²)). |
| "Reverse / edit in place" | strings are immutable → use `bytearray` or a list of chars. |
| Anagram | frequency count (O(n)); size-26 array if lowercase-only. |
| Palindrome | two pointers, O(n) time, **O(1) space**. |
| Longest/shortest substring with a constraint | **sliding window** + counts/last-seen map. |
| Pattern occurrences | KMP / Rabin–Karp → O(n+m). |
| Subsequence / edit distance | **DP** (`dp[i][j]`), not a window. |
| Prefix / autocomplete | **trie** (Topic 14). |
| Group by "same letters" | hash map keyed by sorted string / count tuple. |
| bytes vs chars asked | `len(str)` = code points; `len(bytes)` = bytes; they differ for non-ASCII. |

**Golden rules:**
1. **Strings are immutable** — every "change" makes a new string (proportional cost).
2. **Build with `join`, never `+=` in a loop** (O(n) vs O(n²)).
3. **Know your alphabet:** a–z → size-26 array (O(1) space); Unicode → hash map.
4. **Contiguous → window/matching; gaps → DP; counts → hashing; prefixes → trie.**
5. **Characters are integers** — `ord`/`chr` and `ord(c)-ord('a')` are your levers.

---

*End of Topic 04 — Strings. Type `CONTINUE` for Topic 05 — Hashing (hash functions, collision resolution via chaining vs open addressing, load factor & resizing, why `dict`/`set` give O(1) average, and the worst-case adversary) — the technique that quietly turns dozens of O(n²) problems into O(n).*
