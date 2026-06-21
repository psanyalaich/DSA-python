# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| **14** | **Tries (Prefix Trees)** | ✅ **this file** |
| 15 | Segment Trees | ⬜ next (type `CONTINUE`) |
| 16–37 | … (Fenwick Trees → Mathematical Algorithms) | ⬜ |

---

# Topic 14 — Tries (Prefix Trees)

> A tree indexed by **characters**, where every root-to-node path spells a **prefix** and shared prefixes are stored **once**. The payoff is **O(L) operations by key length** — *independent of how many words you've stored* — and, crucially, **fast prefix queries** that a hash table simply can't do: autocomplete, "starts with," spell-check, longest-common-prefix, and (in binary form) max-XOR. A trie is a specialized n-ary tree (Topic 11) over strings (Topic 04).

---

## 1. What Is It?

### Formal definition
A **trie** (a.k.a. **prefix tree** / digital tree; from re**trie**val) is a tree in which:
- each **edge** is labeled by a **character**,
- each **node** represents the **prefix** spelled by the path from the root to it,
- a node carries an **`is_end_of_word`** flag marking whether that prefix is a **complete stored word**.

The root represents the **empty string**. Words sharing a prefix share the same path down to their point of divergence.

### Intuition
Imagine a dictionary organized so that you walk **one letter at a time**: from the root you follow the edge for the first letter, then the second, and so on. Because "cat," "car," and "card" all begin with "ca," they **walk the same first two steps** and only branch afterward — the shared prefix is stored a single time. Looking a word up costs as many steps as the word is long, no matter how many words the trie holds.

### Real-world analogy
- **Autocomplete / search suggestions** — type a prefix, get all completions.
- **T9 / predictive text** on old phones.
- **A dictionary's thumb-index** — narrow by leading letters.
- **IP routing tables** — longest-prefix matching of an address against routes.

### Why it exists
1. **O(L) by key length, independent of `n`** — insert/search/prefix all cost only the length of the key, not a function of how many keys are stored (unlike a BST's O(L·log n) string comparisons).
2. **Prefix queries are native** — "does any word start with X?", "list all completions of X" — operations a hash table cannot do efficiently.
3. **Shared-prefix storage** — common prefixes are stored once, and the structure yields words in **sorted order** via DFS.
4. **No hash collisions / worst-case blowups** — traversal is deterministic O(L); great for dictionaries, spell-checkers, word games, and routing.

---

## 2. Core Theory

### 2.1 Node structure
Each trie node holds:
- **`children`** — a map from **character → child node** (a `dict`, most Pythonic) or a fixed **array of size `ALPHABET_SIZE`** (e.g., 26 for `a–z`),
- **`is_end_of_word`** — a boolean: *does a complete word end here?*

The **root** is the empty-string node. The label on the *edge* (or the dict key) is the character; the node itself represents the accumulated prefix.

### 2.2 The defining idea: shared prefixes, stored once
Inserting "cat," "car," "card" creates the path `c → a`, then branches to `t` (cat), `r` (car), and `r → d` (card). The prefix **"ca" exists as a single path** reused by all three words. This is what makes tries compact for prefix-rich data and what enables prefix queries.

### 2.3 The operations (all O(L))

| Operation | How | Cost |
|---|---|---|
| **insert(word)** | walk/create one node per character; mark the last `is_end` | O(L) |
| **search(word)** | walk the path; succeed iff it exists **and** the final node's `is_end` is True | O(L) |
| **startsWith(prefix)** | walk the path; succeed iff it **exists** (no `is_end` check) | O(L) |
| **delete(word)** | walk to the word, unset `is_end`, optionally prune empty nodes | O(L) |
| **collect(prefix)** (autocomplete) | walk to the prefix, then **DFS** the subtree gathering words | O(L + subtree size) |

`L` = length of the key. **None of these depend on `n`**, the number of stored words.

### 2.4 The critical distinction: `search` vs `startsWith`
- **`search(word)`** requires reaching the final node **and** that node's `is_end_of_word == True` (the path must spell a *complete stored word*).
- **`startsWith(prefix)`** only requires that the **path exists** — it doesn't matter whether `prefix` is itself a stored word.

So with only "card" inserted: `search("car") → False` (path exists but `r` isn't an end), while `startsWith("car") → True`. Mixing these up is the #1 trie bug.

### 2.5 Trie vs hash table (when to prefer which)
A hash table (Topic 05) gives **O(1) average** *exact* lookup (after hashing the whole key, itself O(L)), but it **cannot** answer prefix queries, cannot iterate keys in sorted order, and can degrade to O(n) on collisions. A trie gives **deterministic O(L)** exact lookup **plus** native **prefix queries** and **sorted traversal** — at the cost of **more memory** (a node per character, with per-node child pointers). **Rule:** need prefix/ordered operations → trie; need only membership/exact lookup → hash table.

### 2.6 Memory: the trade-off and its fixes
A naive **array-of-26** node wastes space (most slots empty) — `O(ALPHABET × #nodes)`. A **dict-based** node stores only existing children, far leaner for sparse alphabets. **Compressed tries** (radix/Patricia, §9.2) merge chains of single-child nodes into one edge labeled with a substring, slashing node count — the version used in IP routing.

---

## 3. Visual Understanding

### 3.1 A trie storing several words (shared prefixes)
```
Insert: "cat", "car", "card", "dog"        (* = is_end_of_word)

               (root)
              /      \
            c          d
            |          |
            a          o
           / \         |
          t*  r*       g*
              |
              d*

shared once:  "ca" reused by cat / car / card
"cat"  = c → a → t*       "car"  = c → a → r*
"card" = c → a → r → d*   "dog"  = d → o → g*
```

### 3.2 Insert "card" on top of "car"
```
before (has cat, car, dog):       insert "card":
        a                              a
       / \                            / \
      t*  r*                         t*  r*       walk c→a→r (all exist),
                                          |        then ADD the 'd' node,
                                          d*       mark d.is_end = True
only ONE new node created (the rest of the path was shared).
```

### 3.3 `search` vs `startsWith` (words: cat, car, card, dog)
```
search("car")     : path c→a→r exists AND r.is_end ⇒ True
search("ca")      : path c→a exists BUT a.is_end is False ⇒ FALSE (prefix, not a word)
startsWith("ca")  : path c→a exists ⇒ True
startsWith("cab") : edge a→b missing ⇒ False
search("care")    : edge r→e missing ⇒ False
```

### 3.4 Autocomplete: collect all completions of "car"
```
walk to node for "car" (the r* node), then DFS its subtree gathering is_end nodes:
   r* (car itself)  → "car"
   r → d* (card)    → "card"
result: ["car", "card"]   (DFS in sorted child order → lexicographic output)
```

---

## 4. Python Implementation

### 4.1 Beginner / Interview — the standard dict-based Trie

```python
class TrieNode:
    def __init__(self):
        self.children = {}          # char -> TrieNode  (dict = sparse, any alphabet)
        self.is_end = False         # True if a complete word ends here

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):                 # O(L)
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()   # create the path as needed
            node = node.children[ch]
        node.is_end = True                  # mark the final node as a word end

    def search(self, word):                 # O(L): full word must exist AND be marked
        node = self._walk(word)
        return node is not None and node.is_end

    def starts_with(self, prefix):          # O(L): the PATH just needs to exist
        return self._walk(prefix) is not None

    def _walk(self, s):                     # follow s; return the final node or None
        node = self.root
        for ch in s:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node
```
**Why dict children:** a `dict` stores only the children that actually exist, so it's memory-efficient for sparse alphabets and works for *any* character set (Unicode, mixed case) with no fixed-size array. The `search` vs `starts_with` split is exactly the `is_end` check.

### 4.2 Optimized — wildcard search & autocomplete (the common follow-ups)

```python
# (A) "Add and Search Word" — '.' is a wildcard matching ANY single character
class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def add(self, word):
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_end = True

    def search(self, word):
        def dfs(node, i):
            if i == len(word):
                return node.is_end
            ch = word[i]
            if ch == '.':                                   # wildcard → try ALL children
                return any(dfs(child, i + 1) for child in node.children.values())
            return ch in node.children and dfs(node.children[ch], i + 1)
        return dfs(self.root, 0)

# (B) Autocomplete — collect every stored word that begins with `prefix`
def autocomplete(trie, prefix):
    node = trie._walk(prefix)
    if node is None:
        return []
    out = []
    def dfs(node, suffix):
        if node.is_end:
            out.append(prefix + suffix)
        for ch, child in sorted(node.children.items()):     # sorted → lexicographic
            dfs(child, suffix + ch)
    dfs(node, "")
    return out

# (C) Delete a word (unmark; prune dead nodes on the way back up)
def delete(trie, word):
    def helper(node, i):
        if i == len(word):
            node.is_end = False                              # unmark the word
            return len(node.children) == 0                   # prune if now childless
        ch = word[i]
        child = node.children.get(ch)
        if not child:
            return False
        if helper(child, i + 1) and not child.is_end:
            del node.children[ch]                            # remove dead leaf
            return len(node.children) == 0
        return False
    helper(trie.root, 0)
```

### 4.3 Optimized — binary trie for **maximum XOR** (bits as the alphabet)

```python
# Store integers bit-by-bit (MSB→LSB); greedily pick OPPOSITE bits to maximize XOR.
class BinaryTrie:
    def __init__(self, bits=32):
        self.root = {}
        self.bits = bits

    def insert(self, num):
        node = self.root
        for i in range(self.bits - 1, -1, -1):
            bit = (num >> i) & 1
            node = node.setdefault(bit, {})

    def max_xor(self, num):                 # find x in the trie maximizing num ^ x
        node, xor = self.root, 0
        for i in range(self.bits - 1, -1, -1):
            bit = (num >> i) & 1
            want = 1 - bit                  # opposite bit sets this position in the XOR
            if want in node:
                xor |= (1 << i)
                node = node[want]
            else:
                node = node[bit]
        return xor                          # O(bits) per query
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| **dict children** | sparse, any alphabet; `setdefault(ch, TrieNode())` to get-or-create |
| nested-dict trie | `{}` per node with a sentinel key (e.g. `'#'`) for end-of-word — ultra concise |
| **`search` vs `startsWith`** ⚠️ | search needs `is_end`; startsWith needs only the path |
| array-of-26 vs dict | array is faster but wastes space; dict is leaner for sparse data |
| wildcard `.` | branch into **all** children via DFS |
| deleting shared nodes ⚠️ | only prune nodes with no children **and** not an end-of-word |
| alphabet assumption ⚠️ | lowercase-only? case-sensitive? Unicode? a dict handles all |
| memory for huge dictionaries ⚠️ | consider a **compressed/radix** trie or a DAWG |

---

## 5. Complexity Analysis

| Operation | Time | Space | Why |
|---|---|---|---|
| Insert | **O(L)** | O(L) new nodes (worst) | one node per character of the key |
| Search (exact) | **O(L)** | O(1) | walk L characters, check `is_end` |
| startsWith (prefix) | **O(L)** | O(1) | walk the prefix path |
| Delete | **O(L)** | O(1) | walk down, unmark, prune up |
| Collect words with prefix | **O(L + size of subtree)** | O(output) | walk to prefix, DFS the subtree |
| Total space | **O(N · A)** array / **O(total chars)** dict | — | N nodes ≤ Σ word lengths; A = alphabet size |

**Why O(L):** every operation walks **one character per level**, so it touches at most `L` nodes — `L` being the key's length, **not** the number of stored words `n`. This is the trie's defining advantage: searching a million-word dictionary for a 5-letter word is **5 steps**.

**Trie vs hash table:**

| | **Trie** | **Hash table (05)** |
|---|---|---|
| Exact lookup | O(L) deterministic | O(L) average (must hash the key) |
| **Prefix query / autocomplete** | **O(L)** ✅ native | ❌ not supported |
| Ordered / sorted iteration | ✅ via DFS | ❌ |
| Longest common prefix | ✅ easy | ❌ |
| Worst case | O(L) (no collisions) | O(n) (all collide) |
| Memory | **higher** (per-node child pointers) | lower |
| Best for | prefixes, dictionaries, routing, word games | pure membership/exact lookup |

---

## 6. Dry Runs

### 6.1 Insert "to", "tea", "ted", "ten", "in", "inn"

```
"to" : root→t→o*                              t
"tea": t exists → e → a*                     / \
"ted": t→e exists → d*                      o*  e
"ten": t→e exists → n*                          /|\
"in" : root→i→n*                              a* d* n*
"inn": i→n exists → n*                    i
                                           \
                                            n* → n*
shared: "te" reused by tea/ted/ten ; "in"→ second n makes "inn"
```

### 6.2 Search after the inserts above

```
search("tea") : t→e→a , a.is_end ⇒ True
search("te")  : t→e exists but e.is_end is False ⇒ FALSE
search("ted") : t→e→d , d.is_end ⇒ True
search(" to") : t→o , o.is_end ⇒ True
search("ton") : t→o→n? edge o→n missing ⇒ False
```

### 6.3 startsWith vs search on the boundary

```
startsWith("te") : path t→e exists ⇒ True
search("te")     : path exists, e.is_end False ⇒ False   ← the key distinction
startsWith("ten"): path t→e→n exists ⇒ True
startsWith("ter"): edge e→r missing ⇒ False
```

### 6.4 Autocomplete("te")

```
walk to the 'e' node (prefix "te"), DFS its subtree for is_end nodes:
   e → a* → "tea"
   e → d* → "ted"
   e → n* → "ten"
result (sorted): ["tea", "ted", "ten"]
```

---

## 7. Patterns Recognition

### 7.1 The trie signals

| Pattern | Trigger / clue | Why a trie |
|---|---|---|
| **Prefix / autocomplete** | "starts with", "autocomplete", "search suggestions", "prefix count" | prefix queries are native O(L) |
| **Dictionary membership at scale** | "given a set of words", "is this a valid word", repeated lookups | O(L) per query, independent of dictionary size |
| **Word search in a grid** | "Word Search II", "Boggle", "find all words on a board" | a trie prunes DFS branches that no word extends |
| **Longest common prefix** | "longest common prefix of an array of strings" | walk while a single child exists |
| **Replace / map by prefix** | "replace words with their root", "shortest prefix" | match the shortest stored prefix |
| **Max XOR / bitwise** | "maximum XOR of two numbers", "max XOR with constraints" | a **binary trie** over bits |
| **Streaming/prefix counts** | "count words with a given prefix", "magic dictionary" | per-node counters + prefix walk |

### 7.2 Keywords & hidden clues
- "**prefix / starts with / autocomplete / suggestions**" → **trie** (a hash map can't do this).
- "**dictionary of words / word set / spell-check / valid word**" + many queries → trie for O(L) lookups.
- "**word search on a board / Boggle**" → trie to prune the DFS (the killer optimization).
- "**longest common prefix**" → trie (or vertical scanning).
- "**maximum XOR / two numbers with max XOR**" → **binary trie** over bits (Topic 28).
- "**replace words / root word / shortest prefix**" → trie storing roots.

### 7.3 The golden trie rules
> See **"prefix / starts with / autocomplete"** → trie. Distinguish **`search` (needs `is_end`)** from **`startsWith` (path only)**. For **grid word-search**, build a trie of the word list and **DFS the board through the trie** to prune dead branches. For **max-XOR**, use a **binary trie** of bits.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Implement Trie (insert / search / startsWith)** — the baseline.
- **Add and Search Word** (with `.` wildcard) — DFS branching at wildcards.
- **Word Search II** — trie + board DFS; the trie prunes impossible paths (turns a brutal backtracking into a feasible one).
- **Replace Words** — store roots, replace each word by its shortest matching prefix.
- **Longest Word in Dictionary** / **Implement Magic Dictionary** / **Design Search Autocomplete System**.
- **Maximum XOR of Two Numbers** — binary trie.

### 8.2 Follow-up questions to anticipate
- "Support **wildcards**." → DFS into all children at a `.`.
- "Support **delete**." → unmark `is_end`; prune nodes that are childless and not word-ends.
- "**Memory** is too high — optimize." → dict children, a **compressed/radix** trie, or a DAWG.
- "**Trie or hash map** here?" → trie if prefix/ordered ops are needed; hash map for pure exact lookup.
- "Return completions in **sorted order**." → DFS visiting children in sorted key order.
- "Count words with a prefix in **O(L)**." → keep a **count** field per node.

### 8.3 Edge cases to handle proactively
- **Empty string** (mark the root's `is_end`), **single character**.
- **A word that is a prefix of another** ("car" and "card") — `is_end` distinguishes them.
- **Searching a prefix that isn't a word** — must return False for `search`, True for `startsWith`.
- **Duplicate inserts** (idempotent), **case sensitivity**, **non-alphabetic characters**.
- **Deletion of a word whose nodes are shared** — don't remove shared prefixes.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| `search` returning True for a prefix that isn't a word | require the final node's **`is_end`** |
| `startsWith` checking `is_end` | only check that the **path exists** |
| Deleting shared prefix nodes | prune only nodes that are **childless and not word-ends** |
| Assuming a fixed lowercase alphabet | use a **dict** for arbitrary/Unicode/case |
| Forgetting to mark `is_end` on insert | set it on the **final** node |
| Brute-force grid word search without a trie | build a trie of the words and **DFS through it** to prune |
| Memory blow-up with array-of-26 nodes | switch to dict children / compressed trie |
| Wildcard search not branching | at `.`, recurse into **all** children |

### 8.5 Phrases that score points
- "I'll use a **trie** because the problem needs **prefix queries**, which a hash map can't do — operations are **O(L)** regardless of dictionary size."
- "`search` checks the **`is_end`** flag; `startsWith` only checks that the **path exists**."
- "For the board, I'll build a **trie of the word list and DFS the grid through it**, pruning any path no word extends."
- "For max-XOR I'll insert the numbers into a **binary trie** and greedily follow **opposite bits**."

---

## 9. Variations

### 9.1 Standard trie
One character per edge, dict or array children — the version above. Simple, O(L), prefix-friendly.

### 9.2 Compressed trie / Radix tree / Patricia trie
Merge chains of **single-child** nodes into one edge labeled with a **substring**, drastically reducing node count and memory. Used in **IP routing** (longest-prefix match) and as space-efficient string indexes.

### 9.3 Ternary search tree (TST)
Each node has three children (`<`, `=`, `>`) — a BST-of-characters hybrid that uses **far less memory** than an array-trie while keeping prefix support, at a small speed cost.

### 9.4 Suffix trie / suffix tree (→ String Algorithms, 35)
Insert **all suffixes** of a string → enables substring search, longest repeated substring, and more. The compressed form (**suffix tree**) supports many string queries in linear time.

### 9.5 Binary trie (→ Bit Manipulation, 28)
Bits (0/1) as the alphabet, MSB→LSB. Powers **maximum-XOR** and related bitwise-range queries in O(bits).

### 9.6 DAWG (Directed Acyclic Word Graph)
Like a trie but also **merges shared suffixes**, collapsing equivalent subtrees → minimal storage for large word sets (used in spell-checkers and word games).

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Prefix/autocomplete on a word set | standard trie |
| Memory-tight prefix index | compressed/radix trie, TST, or DAWG |
| Substring queries on one string | suffix tree (35) |
| Max-XOR / bitwise range | binary trie (28) |
| Pure exact membership | hash set (05) — O(1), less memory |

---

## 10. Connections

```
TRIES (Topic 14)  ── n-ary tree keyed by characters; path = prefix ──┐
   │                                                                   │
   ├── IS a Tree (11) (multiway) built over Strings (04)               │
   │                                                                   │
   ├── vs Hashing (05): trie = O(L) + PREFIX queries + sorted order;   │
   │                    hash  = O(1) exact, NO prefixes, NO order      │
   │                                                                   │
   ├── + DFS / Backtracking (19/26): trie-pruned grid word search      │
   │                                                                   │
   ├── Binary trie → Bit Manipulation (28): maximum-XOR queries        │
   │                                                                   │
   ├── Suffix trie/tree → String Algorithms (35): substring search     │
   │                                                                   │
   └── Compressed/radix trie → IP routing (longest-prefix match)       │
```

**Mantra:** *Prefix or autocomplete? Trie. Operations are O(L), independent of how many words you store. `search` needs `is_end`; `startsWith` needs only the path. Grid word search → trie + DFS to prune. Max-XOR → binary trie. Pure membership → hash set.*

---

## 11. Mathematical Foundation

### 11.1 Why operations are Θ(L)
A trie places **one character per level**, so the node representing a length-`L` key sits at **depth `L`**. Insert/search/prefix each follow this single path of length `L`, doing O(1) work per node (a dict/array lookup) → **Θ(L)** time. Critically, this bound has **no `n` term**: the number of stored words doesn't affect the cost of one operation — the structural reason tries beat comparison structures (BST: O(L·log n)) for string keys.

### 11.2 Node count and space
The number of nodes is **at most `1 + Σ(length of each word)`** (the root plus one node per character, before any prefix sharing — sharing only reduces it). With **array** children, space is `Θ(A · #nodes)` where `A` is the alphabet size (much of it empty); with **dict** children, space is `Θ(total stored characters)` (only real edges). Shared prefixes cut both the node count and per-operation work, which is why prefix-rich data sets are especially efficient in a trie.

### 11.3 Why prefix collection is O(L + output)
`collect(prefix)` first walks the prefix path (`O(L)`), then **DFS-traverses the subtree** rooted at that prefix. The DFS visits exactly the nodes that spell the matching words, so its cost is proportional to the **size of that subtree** = the total characters across the matched words. Hence **O(L + size of matching subtree)** — output-sensitive, as good as possible.

### 11.4 Binary-trie XOR is greedy-optimal
To maximize `num ^ x` over stored `x`, process bits from **most significant to least**: at each bit, the XOR is 1 exactly when the two bits differ, and a higher bit dominates all lower bits combined (`2^k > 2^k − 1 = Σ_{i<k} 2^i`). So **greedily choosing the opposite bit whenever it exists** maximizes the result — a clean exchange-argument proof of optimality, in O(bits) per query.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A PREFIX / DICTIONARY PROBLEM?
   "starts with / autocomplete / prefix"? A set of words queried repeatedly?
   Grid word search? Max-XOR? → a trie (standard or binary) is likely the tool.
   (Pure exact membership with no prefixes → a hash set is simpler.)

STEP 2 — CHOOSE THE FLAVOR
   words + prefixes        → standard trie (dict children)
   words + wildcards       → trie + DFS branching at '.'
   words on a grid         → trie of words + DFS the board through it (prune!)
   integers + max XOR      → binary trie over bits
   huge dictionary / memory→ compressed/radix trie or DAWG

STEP 3 — DESIGN THE NODE
   children: dict (sparse/any alphabet) or array[ALPHABET] (dense/fast).
   flags/fields: is_end; optionally a prefix COUNT, the word itself, etc.

STEP 4 — IMPLEMENT WITH THE RIGHT DISTINCTION
   insert: create path, mark is_end. search: path AND is_end.
   startsWith: path only. delete: unmark + prune dead nodes.

STEP 5 — VERIFY COMPLEXITY & EDGES
   O(L) per op (independent of n). Edges: empty string, word-as-prefix-of-another,
   prefix-not-a-word, duplicates, case/alphabet, shared-node deletion.
```

---

## 13. Practice Problems

### Easy
1. **Implement Trie (Prefix Tree).** *Why here:* the foundational structure. *Key insight:* `search` checks `is_end`; `startsWith` checks only the path.
2. **Longest Common Prefix.** *Why here:* a trie (or vertical scan) over the words. *Key insight:* walk down while exactly one child exists and no word ends.
3. **Index Pairs of a String / Replace Words.** *Why here:* prefix/root matching. *Key insight:* store roots; for each word, follow until the first `is_end` (shortest root).
4. **Longest Word in Dictionary.** *Why here:* buildable-word check via the trie. *Key insight:* a word is valid only if every prefix is also a stored word.

### Medium
5. **Add and Search Word (Data Structure Design).** *Why here:* wildcard search. *Key insight:* at `.`, DFS into all children; otherwise follow the single edge.
6. **Map Sum Pairs / Prefix and Suffix Search.** *Why here:* per-node aggregates and combined prefix/suffix keys. *Key insight:* store a value/sum per node; for suffix support, index `suffix#word` style keys.
7. **Design Search Autocomplete System.** *Why here:* prefix collection with ranking. *Key insight:* trie walk to the prefix + collect/sort completions by frequency.
8. **Implement Magic Dictionary.** *Why here:* "exactly one character changed" search. *Key insight:* DFS the trie allowing a single mismatch budget.

### Hard
9. **Word Search II.** *Why here:* the flagship trie + board DFS. *Key insight:* build a trie of the words; DFS the grid through the trie, pruning any path no word extends (and prune found nodes).
10. **Maximum XOR of Two Numbers in an Array.** *Why here:* the binary-trie pattern. *Key insight:* insert numbers bit-by-bit; for each, greedily follow opposite bits → O(n·bits).
11. **Concatenated Words / Word Break II (with a trie).** *Why here:* segmentation using prefix lookups + memo. *Key insight:* a trie answers "is this substring a word?" in O(len) while DP/DFS segments.
12. **Stream of Characters / Palindrome Pairs.** *Why here:* reversed-suffix tries and clever key construction. *Key insight (stream):* store words **reversed** and match the incoming stream backward; (palindrome pairs): trie of reversed words + palindromic-remainder checks.

**Difficulty progression:** Easy = the basic trie and simple prefix/root matching → Medium = wildcard/aggregate/autocomplete variations → Hard = trie-pruned grid search, the binary-trie XOR pattern, and reversed/suffix trie constructions.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Trie = tree keyed by **characters**; path = **prefix**; shared prefixes stored **once**; nodes carry **`is_end`**.
- **All ops are O(L)** (key length), **independent of the number of words**.
- **`search` needs `is_end`; `startsWith` needs only the path** — the #1 distinction.
- **Native prefix queries / autocomplete / sorted order** — things a hash map can't do.
- Grid word-search → **trie + DFS to prune**; max-XOR → **binary trie**.

### ⏳ 5-Minute Revision
- **Node:** `children` (dict or array[A]) + `is_end`. Root = empty string.
- **Ops:** insert (create path, mark end) · search (path **and** is_end) · startsWith (path) · delete (unmark + prune) · collect (walk + DFS) — all **O(L)**; collect is O(L + subtree).
- **vs hash:** trie = O(L) deterministic + prefixes + sorted + LCP; hash = O(1) exact, no prefixes/order, collisions possible. Trie uses **more memory**.
- **Memory:** ≤ `1 + Σ|word|` nodes; array children waste space (O(A·nodes)), **dict children** are lean.
- **Variations:** compressed/radix (IP routing), TST, **binary trie** (XOR, bits MSB→LSB), suffix trie/tree (substrings), DAWG (shared suffixes).
- **Wildcard:** branch into all children at `.`. **Word Search II:** trie of words + board DFS pruning.
- **Traps:** is_end vs path; pruning shared nodes on delete; alphabet assumptions; forgetting to mark is_end.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "prefix / starts with / autocomplete" | **trie**, O(L) per op, independent of n. |
| search vs startsWith | search checks **`is_end`**; startsWith checks **path only**. |
| wildcard `.` | DFS into **all** children at the wildcard. |
| grid word search (Boggle) | **trie of words + DFS the board through it** (prune dead paths). |
| longest common prefix | trie: walk while a single child exists. |
| maximum XOR | **binary trie** over bits; greedily follow opposite bits. |
| delete a word | unmark `is_end`; prune childless non-end nodes. |
| memory too high | dict children → compressed/radix trie / DAWG. |
| sorted completions | DFS children in **sorted key order**. |
| pure membership, no prefixes | a **hash set** (O(1)) is simpler. |

**Golden rules:**
1. Trie = character-keyed tree; **path = prefix**, shared prefixes stored once.
2. **Every operation is O(L)** — independent of the number of stored words.
3. **`search` requires `is_end`; `startsWith` requires only the path.**
4. Tries give **prefix queries, autocomplete, and sorted order** — a hash map cannot.
5. **Grid word-search → trie + DFS pruning; max-XOR → binary trie.**

---

*End of Topic 14 — Tries. Type `CONTINUE` for Topic 15 — Segment Trees (range queries + point/range updates in O(log n), lazy propagation, and the build/query/update recursion that makes "sum/min/max over [l, r] with updates" efficient).*
