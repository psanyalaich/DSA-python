# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| #      | Topic                                | Status                   |
| ------ | ------------------------------------ | ------------------------ |
| 01     | Big-O Analysis                       | ✅ done                   |
| 02     | Recursion                            | ✅ done                   |
| 03     | Arrays                               | ✅ done                   |
| 04     | Strings                              | ✅ done                   |
| **05** | **Hashing**                          | ✅ **this file**          |
| 06     | Linked Lists                         | ⬜ next (type `CONTINUE`) |
| 07–37  | … (Stacks → Mathematical Algorithms) | ⬜                        |

---

# Topic 05 — Hashing

> The single highest-leverage idea in interview prep. A hash table replaces **searching** ("where is this?") with **computing** ("the key *tells* me where it is"), collapsing O(n) lookups to **O(1) average**. Master the `seen`-set and frequency-map reflexes here and you'll turn dozens of O(n²) brute forces into clean O(n) solutions across arrays, strings, and graphs.

---

## 1. What Is It?

### Formal definition
A **hash table** (a.k.a. hash map / dictionary) stores **key → value** pairs in an underlying array, using a **hash function** that converts each key into an array index. Insert, search, and delete are **O(1) on average**, independent of how many items are stored. A **hash set** is the same structure storing just keys (membership only).

> `index = hash(key) mod table_size` → go straight to that slot.

### Intuition
In an array you find an element by **scanning** (O(n)) or, if sorted, by **halving** (O(log n)). Hashing does neither — it **computes the location directly** from the key. You don't look for the book; a formula on the title hands you the exact shelf.

### Real-world analogy
- **A coat check:** you get tag #57; reclaiming your coat is instant — no searching every hook.
- **Apartment mailboxes:** unit 4B's mail goes in box 4B; the address *is* the location.
- **A library where a formula maps each title to one exact shelf** — no browsing.

### Why it exists
1. **O(1) average lookup/insert/delete** — the fastest practical way to answer "have I seen this?", "how many of these?", and "what's mapped to this key?"
2. **It dissolves quadratic patterns** — "find a pair/duplicate/complement" goes from O(n²) nested loops to a single O(n) pass with a hash set/map.
3. **Foundational glue** — memoization caches (DP), `visited` sets (graphs), adjacency lists (`dict`), frequency maps (strings) are all hashing.

---

## 2. Core Theory

### 2.1 The hash function
A hash function maps a key to an integer **hash code**, which is then **compressed** to a valid bucket index (commonly `mod m`, the table size).
```
key  ──hash()──▶  large integer (hash code)  ──mod m──▶  bucket index 0..m−1
```
A **good** hash function is:
- **Deterministic** — same key → same code every time.
- **Uniform** — spreads keys evenly across buckets (minimizes collisions).
- **Fast** — O(key size) to compute.
- **Avalanche-y** — small key changes scatter the output (so `"ab"` and `"ac"` don't land adjacent).

### 2.2 Collisions are inevitable (pigeonhole)
Two different keys can hash to the same bucket. This is **guaranteed** when there are more keys than buckets (**pigeonhole principle**), and happens *surprisingly early* even when there aren't (**birthday paradox**, §11.2). So a hash table isn't "how to avoid collisions" — it's "**how to resolve collisions cheaply**."

### 2.3 Collision resolution — two schools

**(A) Separate chaining** — each bucket holds a small **list** (linked list or dynamic array) of entries that hashed there. Lookup = hash to the bucket, then scan that short list.
- Buckets can hold many items (load factor may exceed 1).
- Easy deletion; simple to reason about.
- Downside: pointer-chasing → weaker cache behavior.

**(B) Open addressing** — all entries live **in the array itself**; on collision you **probe** for the next free slot by a rule:
- **Linear probing:** try `i+1, i+2, …` (great cache locality, but causes **primary clustering** — long runs).
- **Quadratic probing:** try `i+1², i+2², …` (reduces primary clustering; **secondary clustering** remains).
- **Double hashing:** step size set by a *second* hash (best distribution).
- Must keep load factor **< 1**; deletion needs **tombstones** (markers) so probe chains don't break.

> **Python's `dict` and `set` use open addressing** (with a perturbation-based probe sequence), kept under ~2/3 full, and a **compact, insertion-ordered** layout (a dense entries array + a sparse index array). That's why iteration order = insertion order since Python 3.7.

### 2.4 Load factor & resizing (rehashing)
The **load factor** `α = n / m` (entries ÷ buckets) governs speed:
- **Chaining:** expected entries per bucket ≈ α → expected lookup ≈ **O(1 + α)**. Keep α modest (e.g., < 0.75).
- **Open addressing:** probes blow up as α → 1; keep α well below 1 (Python: 2/3).

When α crosses the threshold, the table **resizes**: allocate a larger array (≈ 2×) and **rehash every entry** into it. A single resize is O(n), but resizes are **geometrically rare**, so insertion stays **O(1) amortized** — exactly the dynamic-array argument from Topic 03 §11.2.

### 2.5 Why O(1) average but O(n) worst
- **Average (uniform hashing assumption):** keys spread evenly → each bucket holds ≈ α = O(1) items → expected O(1) per operation.
- **Worst case:** an adversary (or a terrible hash) makes **all keys collide into one bucket** → that bucket degenerates into a length-`n` list → **O(n)** per operation, O(n²) for `n` ops. (This is the basis of **hash-collision DoS** attacks; Python randomizes string hashing per process — `PYTHONHASHSEED` — to defend against it.)

### 2.6 The hashability requirement (Python-critical)
A key must be **hashable**: it implements `__hash__` and `__eq__`, and its hash **must not change over its lifetime** — so keys must be **immutable**.
- **Hashable:** `int`, `float`, `str`, `bytes`, `bool`, `None`, and `tuple`/`frozenset` **of hashable items**.
- **Not hashable:** `list`, `dict`, `set` (mutable) — can't be keys or set elements. Use a `tuple` or `frozenset` instead.
- **The contract:** if `a == b` then `hash(a) == hash(b)`. Violating it corrupts lookups.

---

## 3. Visual Understanding

### 3.1 The hash function maps key → bucket
```
"apple"  ──hash()──▶  3,829,481  ──% 8──▶  bucket 1
"banana" ──hash()──▶  9,182,733  ──% 8──▶  bucket 5
"grape"  ──hash()──▶  7,441,209  ──% 8──▶  bucket 1   ← collides with "apple"
                       (hash code)          (index)
```

### 3.2 Separate chaining (Python-independent mental model)
```
buckets (m = 8)
 0 │→
 1 │→ ["apple",3] → ["grape",9]      ← two keys share bucket 1 (chained)
 2 │→
 3 │→ ["kiwi",1]
 4 │→
 5 │→ ["banana",5]
 6 │→
 7 │→ ["mango",2] → ["lemon",7] → ["lime",4]
lookup "grape": hash→1, scan list [apple≠, grape✓]  → O(1 + chain length)
```

### 3.3 Open addressing with linear probing
```
apple→slot1, grape→slot1(taken, probe +1→2), kiwi→slot3
idx:  0      1        2        3       4
    [ — ]  [apple]  [grape]  [kiwi]  [ — ]
                ▲ grape wanted 1, found it full, moved to 2
search grape: slot1(apple≠) → slot2(grape✓).  delete needs a TOMBSTONE
              so the probe from slot1 still reaches slot2.
```

### 3.4 Load factor controls everything
```
α = n / m
α small (0.25): [a][ ][ ][b][ ][ ][c][ ]   short probes, fast, wastes space
α high  (0.9):  [a][b][c][d][e][f][ ][g]   long probe runs, slow
α > threshold → RESIZE (double m, rehash all) → keeps α low → amortized O(1)
```

---

## 4. Python Implementation

### 4.1 Beginner — `dict` and `set` (your everyday hash structures)

```python
# dict = hash MAP (key → value)
ages = {"alice": 30, "bob": 25}
ages["carol"] = 28           # O(1) insert
ages["alice"]                # O(1) lookup → 30
"bob" in ages                # O(1) membership
ages.get("dan", 0)           # O(1) lookup with default (no KeyError)
del ages["bob"]              # O(1) delete
for k, v in ages.items(): ...# O(n) iterate (insertion order, Py 3.7+)

# set = hash SET (membership only, no duplicates)
seen = set()
seen.add(5)                  # O(1)
5 in seen                    # O(1)
seen.discard(5)              # O(1) (no error if absent)
{1, 2, 3} & {2, 3, 4}        # set intersection → {2, 3}
```

### 4.2 Interview — implement a hash map **from scratch** (separate chaining)

```python
class HashMap:
    """Separate-chaining hash map — exposes hashing, collisions, and resizing."""

    def __init__(self, capacity=8):
        self._capacity = capacity
        self._size = 0
        self._buckets = [[] for _ in range(capacity)]   # each bucket: list of [k, v]

    def _index(self, key):
        return hash(key) % self._capacity                # hash code → bucket index

    def put(self, key, value):
        bucket = self._buckets[self._index(key)]
        for pair in bucket:                              # scan the (short) chain
            if pair[0] == key:
                pair[1] = value                          # key exists → update
                return
        bucket.append([key, value])                      # new key → append
        self._size += 1
        if self._size / self._capacity > 0.75:           # load factor too high?
            self._resize()                               # grow + rehash

    def get(self, key, default=None):
        for k, v in self._buckets[self._index(key)]:
            if k == key:
                return v
        return default

    def remove(self, key):
        bucket = self._buckets[self._index(key)]
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket.pop(i)
                self._size -= 1
                return
        raise KeyError(key)

    def _resize(self):
        old = self._buckets
        self._capacity *= 2                              # geometric growth
        self._buckets = [[] for _ in range(self._capacity)]
        self._size = 0
        for bucket in old:
            for k, v in bucket:
                self.put(k, v)                           # rehash every entry
```
**Why each piece matters:** `_index` shows the hash→bucket compression; the **scan inside a bucket** is the collision handling; the **load-factor check + `_resize`** keeps chains short and gives amortized O(1); rehashing recomputes indices because they depend on `_capacity`.

### 4.3 Optimized — the built-ins that win interviews

```python
from collections import defaultdict, Counter

# defaultdict — auto-creates the default value; kills "if key not in d" boilerplate
graph = defaultdict(list)
graph[1].append(2)           # no KeyError; bucket auto-initialized to []
freq  = defaultdict(int)
for c in "banana": freq[c] += 1     # {'b':1,'a':3,'n':2}

# Counter — frequency map with superpowers
cnt = Counter("mississippi")        # {'i':4,'s':4,'p':2,'m':1}
cnt.most_common(2)                  # [('i',4), ('s',4)]
Counter("aab") == Counter("aba")   # True  → anagram check

# frozenset — an IMMUTABLE (hashable) set → usable as a dict key / set element
seen_states = set()
seen_states.add(frozenset({1, 2, 3}))   # works; a plain set would raise TypeError

# dict.setdefault — get-or-initialize in one call
groups = {}
groups.setdefault(key, []).append(item)
```

### 4.4 Python tricks & gotchas (high-frequency)

| Pattern / pitfall | Note |
|---|---|
| `seen = set()` "have I seen it?" | the universal dedup / cycle / complement reflex |
| `Counter(iterable)` | one-line frequency map; `==` compares multisets (anagrams) |
| `defaultdict(list/int/set)` | groups & counts without `KeyError` guards |
| `d.get(k, default)` / `d.setdefault(k, default)` | safe lookup / get-or-create |
| `{k: v for ...}` / `{x for ...}` | dict / set comprehensions |
| tuple as a key | `dp[(r, c)]`, `seen.add((x, y))` — tuples are hashable |
| **`list` as a key** ⚠️ | `TypeError: unhashable type` — use a `tuple`/`frozenset` |
| **mutating a key after insertion** ⚠️ | corrupts the table — keys must be immutable |
| relying on order before Py 3.7 ⚠️ | insertion order only guaranteed from 3.7 |
| `set`/`dict` are **unordered logically** ⚠️ | don't assume sorted; sort explicitly if needed |
| huge memory overhead vs array ⚠️ | hashing trades space for speed; a plain array/`Counter`-of-26 may be leaner |

---

## 5. Complexity Analysis

| Operation | Average | Worst | Space | Why |
|---|---|---|---|---|
| Insert / `put` | **O(1)** | O(n) | O(n) | hash to bucket; worst = all collide / resize |
| Lookup / `get` / `in` | **O(1)** | O(n) | — | expected chain length ≈ α |
| Delete / `remove` | **O(1)** | O(n) | — | find in bucket, then remove |
| Iterate all entries | O(n) | O(n) | — | visit every stored entry |
| Resize / rehash | O(n) (amortized away) | O(n) | — | rare, geometric → O(1) amortized insert |
| Build a frequency map | O(n) | O(n) | O(σ) | one pass; σ = #distinct keys |

**The key sentences:** average operations are **O(1)** under the uniform-hashing assumption (each bucket holds O(1) items); the **worst case is O(n)** when hashing degenerates so everything lands in one bucket. Space is **O(n)** for the entries plus slack from the load factor.

**Chaining vs open addressing:**

| | Separate chaining | Open addressing |
|---|---|---|
| Where entries live | buckets + lists | the array itself |
| Load factor | may exceed 1 | must stay < 1 |
| Cache locality | weaker (pointers) | **stronger** (contiguous) |
| Deletion | trivial | needs **tombstones** |
| Clustering | none | primary/secondary |
| Used by Python | — | ✅ `dict`/`set` |

---

## 6. Dry Runs

### 6.1 Chained inserts with a collision (`m = 4`, keys → hash%4 shown)

```
put("a", 1):  hash%4 = 1 → bucket1 = [["a",1]]
put("b", 2):  hash%4 = 3 → bucket3 = [["b",2]]
put("c", 3):  hash%4 = 1 → bucket1 already has "a" → append → [["a",1],["c",3]]   (collision!)
put("a", 9):  hash%4 = 1 → scan bucket1, find "a" → UPDATE to 9 → [["a",9],["c",3]]

table:
 0: []
 1: [["a",9], ["c",3]]      ← chain of length 2
 2: []
 3: [["b",2]]
get("c"): bucket1 → scan ["a"≠, "c"✓] → 3   (O(1 + chain length))
```

### 6.2 Linear-probing insert + search (open addressing, `m = 5`)

```
insert apple (h=1): slot1 free → [_, apple, _, _, _]
insert grape (h=1): slot1 taken → probe slot2 free → [_, apple, grape, _, _]
insert mango (h=2): slot2 taken → probe slot3 free → [_, apple, grape, mango, _]
search grape: start slot1 (apple≠) → slot2 (grape✓) → found
delete apple: slot1 → TOMBSTONE (not empty!), else search grape would stop early
```

### 6.3 Resize trace (chaining, threshold 0.75, start `m = 4`)

```
after 3 inserts: n=3, m=4, α=0.75 (at threshold)
4th insert → n=4, α=1.0 > 0.75 → RESIZE:
   m: 4 → 8 ; allocate 8 empty buckets ; rehash all 4 entries (indices recomputed % 8)
result: shorter chains, α back to 0.5.  One O(n) rehash amortized over many O(1) inserts.
```

---

## 7. Patterns Recognition

### 7.1 The hashing reflexes (recognize → reach for a set/map)

| Clue in the problem | Use | Turns |
|---|---|---|
| "have I **seen** this?", "**duplicate**", "**cycle**" | a `set` (`seen`) | O(n²) → O(n) |
| "**count** / **frequency** / **how many times**" | `dict` / `Counter` | O(n) |
| "**two numbers that sum to** / **complement**" | `dict` of value→index | O(n²) → O(n) |
| "**group** by / categorize" | `defaultdict(list)` keyed by canonical form | O(n·k) |
| "**distinct** / **unique** elements" | `set` | O(n) |
| "**O(1) lookup** / fast membership" | `set` / `dict` (not `list`) | O(n)→O(1) per check |
| "**anagram** / same multiset" | `Counter` equality / count tuple key | O(n) |
| "**intersection / union / difference**" of collections | `set` algebra | O(n) |
| graph **visited** tracking, **memo** cache | `set` / `dict` | enables DFS/DP |

### 7.2 Keywords & hidden clues
- "**already exists / seen before / repeated**" → `set`.
- "**most/least frequent**, top-k by count" → `Counter.most_common`.
- "**pair/triple summing to target**" → complement lookup in a `dict`.
- "**subarray/substring with property X** (counts)" → sliding window **+** a hash map (Topics 29/04).
- "**deduplicate**" / "**unique**" → `set` or `dict.fromkeys` (order-preserving).
- "constant-time get/put", "design a cache/map" → hash map (+ a list/linked list for LRU).

### 7.3 The golden hashing rule
> **If you're about to write a nested loop to find/compare/count something, ask: "Can a hash set/map remember what I've already seen and make this one pass?"** Usually the answer is yes — that's the O(n²) → O(n) move.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **"How does a `dict` get O(1) lookup?"** → hash the key to an index and go straight there; collisions resolved by probing/chaining; resizes keep load factor low.
- **"What's a collision and how is it handled?"** → two keys → same bucket; resolve by **chaining** (list per bucket) or **open addressing** (probe to another slot).
- **"What's the worst case and when?"** → **O(n)** when all keys collide (bad hash / adversarial input) — then it degenerates to a linear scan.
- **"What can be a key?"** → any **hashable, immutable** object; `list`/`dict`/`set` cannot (use `tuple`/`frozenset`).

### 8.2 Follow-up questions to anticipate
- "What's the **load factor**, and what happens when it's exceeded?" (resize + rehash, amortized O(1)).
- "**Chaining vs open addressing** — trade-offs?" (cache vs deletion vs clustering; see §5 table).
- "Is iteration **ordered**?" (insertion-ordered in CPython ≥3.7; logically don't depend on sorting — use a BST/sorted structure if you need order, Topic 12).
- "How do you guard against **hash-collision DoS**?" (randomized hashing / a keyed hash for untrusted input).
- "Memory cost vs an array?" (hashing trades space for speed).

### 8.3 Edge cases to handle proactively
- **Empty** map/set; **single** element.
- **Collisions / duplicate keys** (update vs insert semantics).
- **Hashing `None`, `0`, `False`** — note `hash(0)==hash(False)` and `0 == False`, so `{0, False}` collapses to one element (a classic gotcha).
- **Mutable would-be keys** — convert to `tuple`/`frozenset`.
- **Counting with defaults** — `defaultdict`/`Counter` to avoid `KeyError`.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Using `list` (or other mutable) as a key | use `tuple`/`frozenset` (hashable) |
| Mutating a key after insertion | keys must stay immutable — copy to an immutable form |
| `x in my_list` thinking it's O(1) | lists are O(n); use a `set`/`dict` for O(1) |
| Assuming `dict`/`set` are **sorted** | they're not; sort explicitly or use an ordered structure |
| Relying on order pre-Python 3.7 | only guaranteed 3.7+ |
| `KeyError` from missing keys | `dict.get`, `setdefault`, `defaultdict`, `Counter` |
| `{0, False}` / `{1, True}` collapsing | `0==False`, `1==True` and equal hashes → same slot |
| Forgetting worst-case O(n) exists | mention it for adversarial/untrusted input |
| Overusing hashing where a 26-array suffices | for tiny fixed alphabets, an array is leaner & cache-friendly |

### 8.5 Phrases that score points
- "I'll keep a **`seen` set** and do this in **one pass, O(n)**, instead of the O(n²) nested loop."
- "Average **O(1)**, worst **O(n)** if hashing degenerates — for untrusted input I'd use a randomized/keyed hash."
- "Keys must be **hashable**, so I'll use a **tuple** `(row, col)` as the key."
- "`Counter` makes the anagram check **O(n)** versus sorting's O(n log n)."

---

## 9. Variations

### 9.1 Hash set vs hash map
Same machinery; a **set** stores keys only (membership/uniqueness), a **map** stores key→value. Choose a set when you only need "is it present?"

### 9.2 Probing schemes (open addressing)

| Scheme | Step rule | Pro / Con |
|---|---|---|
| Linear | `+1, +2, +3…` | best cache locality / **primary clustering** |
| Quadratic | `+1², +2², +3²…` | less primary clustering / **secondary clustering** |
| Double hashing | step = `h₂(key)` | best spread / two hashes to compute |

### 9.3 Advanced table designs (name-drop with one-line whys)
- **Cuckoo hashing:** two tables/hashes; **worst-case O(1) lookup** by relocating on insert.
- **Robin Hood hashing:** equalizes probe distances → low variance lookups.
- **Perfect hashing:** for a *static* key set, a collision-free hash → guaranteed O(1).
- **Consistent hashing:** distributes keys across servers with minimal reshuffling on add/remove (distributed caches, sharding).
- **Bloom filter:** probabilistic membership in tiny space — **no false negatives, some false positives**; great as a pre-filter.

### 9.4 Python's hashing toolkit

| Tool | Use |
|---|---|
| `dict` | general key→value, insertion-ordered |
| `set` / `frozenset` | uniqueness/membership; `frozenset` is hashable (usable as a key) |
| `collections.defaultdict` | auto-default values (groups, counts, adjacency lists) |
| `collections.Counter` | frequency map + `most_common`, multiset arithmetic |
| `collections.OrderedDict` | explicit ordering ops (`move_to_end`) — handy for LRU caches |

### 9.5 Trade-offs at a glance

| Want | Choose |
|---|---|
| Fast unordered lookup | hash table (O(1) avg) |
| Ordered keys / range queries | balanced BST / sorted structure (O(log n), Topic 12) |
| String-prefix queries | trie (Topic 14) |
| Tiny fixed alphabet counts | a plain array (e.g., size-26) |
| Membership in huge space, tiny memory | Bloom filter (probabilistic) |

---

## 10. Connections

```
HASHING (Topic 05)  ── compute the location instead of searching ──┐
   │                                                                │
   ├── built ON an Array (03): the bucket array + amortized resize  │
   │                                                                │
   ├── POWERS the big speedups:                                     │
   │     Two Sum / pair-complement (Arrays 03)   O(n²) → O(n)       │
   │     Sliding Window with counts (29) + Strings (04)             │
   │     Dedup / cycle detection (seen set)                         │
   │     Memoization caches → Dynamic Programming (24)              │
   │     Graph `visited` sets + adjacency `dict` (17–19)            │
   │     Rabin–Karp rolling hash → String Algorithms (35)           │
   │                                                                │
   ├── CONTRASTS with ordered structures:                           │
   │     hash table  = O(1) avg, UNORDERED                          │
   │     BST / balanced tree (12,13) = O(log n), ORDERED (ranges)   │
   │     trie (14) = key-by-prefix for strings                      │
   └────────────────────────────────────────────────────────────────
```

**Mantra:** *Need "seen it?", "how many?", or "what maps to this?" in O(1)? Reach for a `set`/`dict`. Need keys in sorted order or range queries instead? That's a tree, not a hash.*

---

## 11. Mathematical Foundation

### 11.1 Pigeonhole principle (collisions must happen)
If you place `n` keys into `m < n` buckets, **at least one bucket holds ≥ 2 keys**. More generally, some bucket holds `≥ ⌈n/m⌉` keys. Collisions aren't bad luck; they're arithmetic — which is why resolution, not avoidance, is the design goal.

### 11.2 Birthday paradox (collisions come *early*)
With `m` equally likely buckets, the expected number of random insertions before the **first** collision is only about `√(πm/2) ≈ 1.25·√m`. For a 50% chance of *some* collision among `k` keys, `k ≈ 1.177·√m`. (With 365 "buckets," just 23 people give >50% chance of a shared birthday.) **Takeaway:** even a lightly loaded table sees collisions, so the resolution scheme must be cheap.

### 11.3 Expected cost under uniform hashing
Assume each key is equally likely to land in any bucket (the **simple uniform hashing assumption**). With load factor `α = n/m`:
- **Separate chaining:** expected chain length = α, so expected search ≈ **1 + α**. If `m` grows with `n` (kept proportional), α = O(1) → **expected O(1)**.
- **Open addressing (linear probing):** expected probes for a successful search ≈ `½(1 + 1/(1−α))`, for unsuccessful ≈ `½(1 + 1/(1−α)²)`. These explode as α → 1 — the quantitative reason to resize before the table fills.

### 11.4 Compression by modular arithmetic
`index = hash_code mod m` maps an arbitrary integer to `0…m−1`. Choosing `m` well matters: a **prime** table size spreads patterned keys better with simple `mod`; power-of-two sizes pair with bit-masking (`& (m−1)`) and a good avalanche hash (Python's approach).

### 11.5 String hashing (polynomial / rolling) — see Topic 35
A string is hashed as a base-`b` number mod a prime `q`:
```
h(s) = ( s[0]·b^(m−1) + s[1]·b^(m−2) + … + s[m−1] )  mod q
```
A **rolling** update (drop the front char, add the next) is **O(1)**, enabling Rabin–Karp substring search in **O(n + m)** average. This is hashing applied to *sequences*, and it's why hashing and string matching are intertwined.

---

## 12. Problem-Solving Framework

```
STEP 1 — SPOT THE HASHING SIGNAL
   "seen / duplicate / count / frequency / complement / group / distinct /
    O(1) lookup" → a hash set or hash map is almost certainly involved.

STEP 2 — SET OR MAP?
   Only need presence/uniqueness → set.
   Need an associated value (index, count, list) → map (dict / Counter / defaultdict).

STEP 3 — DESIGN THE KEY
   What uniquely identifies an item? Make it HASHABLE:
   number, string, or a tuple/frozenset (never a list).
   For "same letters" → sorted string or count tuple as the key.

STEP 4 — ONE PASS, REMEMBERING AS YOU GO
   Iterate once; for each element, query the structure ("seen the complement?"),
   then update it. This replaces the inner loop.

STEP 5 — VERIFY COMPLEXITY & EDGES
   Average O(1) ops → overall O(n); note worst-case O(n) per op for adversarial input.
   Edges: empty, duplicates, None/0/False collisions, mutable-key conversion.
```

---

## 13. Practice Problems

### Easy
1. **Contains Duplicate.** *Why here:* the purest `seen`-set reflex. *Key insight:* add while scanning; a repeat means you've seen it.
2. **Two Sum.** *Why here:* complement lookup — the canonical O(n²)→O(n). *Key insight:* store `value → index`; check `target − x` as you go.
3. **Valid Anagram.** *Why here:* frequency map equality. *Key insight:* `Counter(s) == Counter(t)` (O(n)).
4. **First Unique Character / Majority Element.** *Why here:* count then re-scan. *Key insight:* one frequency pass answers "unique"/"majority" (or use Boyer–Moore voting for majority).

### Medium
5. **Group Anagrams.** *Why here:* hashing by a **canonical key**. *Key insight:* `defaultdict(list)` keyed by sorted string / count tuple.
6. **Top K Frequent Elements.** *Why here:* `Counter` + selection (heap or bucket sort). *Key insight:* count, then take the k largest by count (O(n) with bucket sort).
7. **Longest Substring Without Repeating Characters.** *Why here:* sliding window **+** last-seen map. *Key insight:* the map tells the window where to jump.
8. **Subarray Sum Equals K.** *Why here:* **prefix-sum counts in a hash map** — a top interview pattern. *Key insight:* `count[prefix − k]` gives subarrays ending here; store prefix-sum frequencies.
9. **Longest Consecutive Sequence (O(n)).** *Why here:* a `set` enables O(1) neighbor checks. *Key insight:* only start counting at sequence *starts* (no `x−1` in the set).

### Hard
10. **LRU Cache.** *Why here:* hash map **+** doubly linked list / `OrderedDict` for O(1) get/put with eviction. *Key insight:* the map gives O(1) access; the list gives O(1) recency reordering (Topics 06/09).
11. **Insert Delete GetRandom O(1).** *Why here:* hash map **+** array combo. *Key insight:* dict maps value→index into a list; swap-with-last for O(1) delete; random index for O(1) random.
12. **Substring with Concatenation of All Words / Minimum Window Substring.** *Why here:* multi-count windows driven by hash maps. *Key insight:* track required vs current counts; expand/contract while the count condition holds.

**Difficulty progression:** Easy = a single `seen` set or one frequency pass → Medium = hashing-by-canonical-key, prefix-sum-frequency maps, and window+map combos → Hard = composite designs (hash map + list/linked list) achieving O(1) on multiple operations at once.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Hash table = **compute the index from the key** → **O(1) average** insert/lookup/delete.
- **Collisions are inevitable** (pigeonhole/birthday) → resolve via **chaining** or **open addressing**.
- **Load factor α = n/m**; cross the threshold → **resize + rehash** (amortized O(1)).
- **Worst case O(n)** when everything collides; keys must be **hashable/immutable**.
- Reflexes: **`set` = seen/dedup; `Counter`/`dict` = frequency; `dict` = complement (Two Sum)**.

### ⏳ 5-Minute Revision
- **Pipeline:** key → `hash()` → mod m → bucket; resolve collisions; resize when α too high.
- **Chaining** (lists per bucket, α can exceed 1, easy delete) vs **open addressing** (in-array probing, α<1, needs tombstones, better cache). **Python `dict`/`set` = open addressing, insertion-ordered (3.7+).**
- **Costs:** avg O(1) ops → O(n) overall; worst O(n)/op (adversarial); space O(n) + slack.
- **Hashable keys only:** int/str/bytes/bool/None/tuple/frozenset; **not** list/dict/set. Contract: `a==b ⇒ hash(a)==hash(b)`. Watch `0==False`, `1==True`.
- **Tools:** `defaultdict` (auto-defaults), `Counter` (freq + most_common + multiset math), `frozenset` (hashable set → key), `setdefault`/`get`.
- **Patterns:** seen-set; complement map (Two Sum); prefix-sum-frequency (Subarray Sum = K); group by canonical key (anagrams); window + count map.
- **vs ordered:** hash = O(1) unordered; **BST = O(log n) ordered/ranges**; trie = string prefixes.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| About to write a nested loop | Ask: can a **`seen` set/map** make it one pass O(n)? |
| "Find a pair summing to target" | `dict` of value→index; check the complement. |
| "Count / most frequent" | `Counter`; `most_common(k)`. |
| "Group by similarity" | `defaultdict(list)` keyed by sorted string / count tuple. |
| "Subarray sum = k" | hash map of **prefix-sum frequencies**. |
| Key is a coordinate/pair | use a **tuple** `(r, c)` (hashable). |
| Need O(1) get/put + eviction | hash map **+** linked list / `OrderedDict` (LRU). |
| Asked for worst case | **O(n)** if all keys collide (adversarial/bad hash). |
| Need ordered keys / ranges | not a hash — use a **balanced BST** (Topic 12). |
| `x in list` is slow | convert to a **`set`** for O(1) membership. |

**Golden rules:**
1. **Hashing computes the location** — O(1) average insert/lookup/delete.
2. **Collisions are guaranteed** (pigeonhole/birthday); chaining or open addressing resolves them.
3. **Resize on load factor** keeps it O(1) amortized; **worst case is O(n)**.
4. **Keys must be hashable/immutable** — use tuples/frozensets, never lists.
5. **The reflex:** nested-loop search → replace with a **set/map** for O(n²) → O(n).

---

*End of Topic 05 — Hashing. Type `CONTINUE` for Topic 06 — Linked Lists (nodes & pointers, singly/doubly/circular, the runner/two-pointer and reversal techniques, why O(1) insertion costs O(n) search, and the array-vs-list trade-off in full).*
