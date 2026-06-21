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
| 29–33 | Sliding Window · Two Pointers · Binary Search · Monotonic Stack · Monotonic Queue | ✅ done |
| 34–36 | Advanced Graph Algorithms · String Algorithms · Computational Geometry | ✅ done |
| **37** | **Mathematical Algorithms** | ✅ **this file — roadmap complete! 🎉** |

---

# Topic 37 — Mathematical Algorithms

> **The number-theory toolkit every competitive programmer and interviewer leans on — and the capstone of this handbook.** A huge fraction of "math-y" problems reduce to a small set of techniques: the **Euclidean algorithm** (GCD/LCM and its extended form that solves `ax + by = g`), **modular arithmetic** for keeping numbers small under a prime, **fast modular exponentiation** (compute `aⁿ mod m` in O(log n)), **modular inverses** (division under a modulus, via Fermat or extended Euclid), the **Sieve of Eratosthenes** (all primes up to n in near-linear time), **prime factorization & primality testing** (trial division, Miller–Rabin), and **combinatorics under a modulus** (`nCr mod p` via precomputed factorials, with **Lucas' theorem** for huge `n`). The unifying ideas: **reduce work with number-theoretic structure** (factor, sieve, exploit periodicity) and **stay inside a modular field** so arithmetic never overflows.

---

## 1. What Is It?

### Formal definition
**Mathematical (number-theoretic) algorithms** compute with integers using divisibility, primes, and modular structure. The core operations:
- **GCD / LCM:** the greatest common divisor (via **Euclid's algorithm**, O(log min(a,b))) and least common multiple (`lcm = a·b / gcd`). The **extended Euclidean algorithm** also returns integers `x, y` with `a·x + b·y = gcd(a,b)` (Bézout's identity).
- **Modular arithmetic:** working in `ℤ_m` (integers mod `m`), where `+`, `−`, `×` are taken mod `m`; **division** requires a **modular inverse**.
- **Fast exponentiation:** `aⁿ mod m` in **O(log n)** by squaring (binary exponentiation).
- **Primes:** the **Sieve of Eratosthenes** (all primes ≤ n in O(n log log n)), **factorization** (trial division O(√n), Pollard's rho for big numbers), and **primality testing** (deterministic trial division, or **Miller–Rabin**).
- **Combinatorics mod p:** binomial coefficients `C(n, r) mod p` via factorials + inverse factorials, with **Lucas' theorem** for `n, r` larger than `p`.

### Intuition
Big computations on integers explode (factorials, powers), so two ideas keep them tractable. First, **modular arithmetic**: agree to keep only the remainder mod a fixed (usually prime) `m`; because `+`, `−`, `×` all "commute with taking the remainder", you can reduce at every step and never overflow — the answer mod `m` is preserved. Second, **structure beats brute force**: the GCD halves the problem each step (Euclid), exponentiation **squares** to cover the exponent in `log n` steps, and the sieve crosses off multiples instead of testing each number. Division is the one subtlety — in `ℤ_m` you don't divide, you **multiply by an inverse**, which exists exactly when the divisor is coprime to `m`.

### Real-world analogy
- **Clock arithmetic** — modular arithmetic *is* a clock: 10 o'clock + 5 hours = 3 o'clock (mod 12).
- **Cryptography** — RSA, Diffie–Hellman, and hashing all run on modular exponentiation and primes.
- **Hashing** (Topic 05) — polynomial/rolling hashes (Topic 35) live in a modular field for the same overflow-avoidance reason.
- **Gear ratios / repeating cycles** — GCD/LCM govern when two periodic processes realign (e.g., planetary alignments, scheduling).

### Why it exists
1. **Avoid overflow / huge numbers.** Counting problems produce astronomically large answers; the convention "report it mod 1e9+7" makes them computable with fixed-width arithmetic.
2. **Exponential speedups from structure.** O(log n) exponentiation, O(log) GCD, and near-linear sieves replace naive O(n) or O(n²) loops.
3. **Primes are everywhere.** Factorization, primality, and divisor counts underpin combinatorics, cryptography, and hashing.
4. **Combinatorics under a modulus** is the backbone of counting DP and probability problems in contests and interviews.

---

## 2. Core Theory

### 2.1 The Euclidean algorithm (GCD)
`gcd(a, b) = gcd(b, a mod b)`, with `gcd(a, 0) = a`. Each step replaces `(a, b)` with `(b, a mod b)`; the second argument shrinks fast (it at least **halves every two steps**, §11.1), giving **O(log min(a, b))**. Then `lcm(a, b) = a / gcd(a, b) · b` (divide first to avoid overflow).

### 2.2 Extended Euclidean & Bézout's identity
The **extended** version returns `(g, x, y)` with `a·x + b·y = g = gcd(a, b)`. The coefficients `x, y` solve **linear Diophantine equations** (`ax + by = c` is solvable iff `gcd(a,b) | c`) and give the **modular inverse**: if `gcd(a, m) = 1`, then `a·x ≡ 1 (mod m)`, so `x mod m` is `a⁻¹`.

### 2.3 Modular arithmetic rules
For a modulus `m`:
- `(a + b) mod m = ((a mod m) + (b mod m)) mod m`
- `(a − b) mod m = ((a mod m) − (b mod m) + m) mod m` (the `+ m` fixes negatives)
- `(a · b) mod m = ((a mod m) · (b mod m)) mod m`
- **Division** `a / b mod m = a · b⁻¹ mod m`, where `b⁻¹` is the modular inverse (exists iff `gcd(b, m) = 1`).

These let you reduce after every operation, so intermediate values stay below `m²` (well within 64-bit, and exact with Python big ints).

### 2.4 Fast (binary) exponentiation
To compute `aⁿ mod m`: write `n` in binary; square `a` repeatedly and multiply the result by the current square whenever the corresponding bit of `n` is 1. This covers all `log₂ n` bits → **O(log n)** multiplications. The same "square the operator" trick works for **matrix exponentiation** (linear recurrences like Fibonacci in O(log n)) and modular exponentiation in cryptography.

### 2.5 Modular inverse (two routes)
- **Fermat's little theorem** (when `m` is **prime** and `gcd(a, m) = 1`): `a^{m−1} ≡ 1 (mod m)`, so `a⁻¹ ≡ a^{m−2} (mod m)` — one fast exponentiation.
- **Extended Euclid** (works for any `m` with `gcd(a, m) = 1`): solve `a·x ≡ 1`. More general (no primality needed).
- To invert **many** numbers, precompute **inverse factorials** in O(n) from a single inverse.

### 2.6 Sieve of Eratosthenes & variants
Mark multiples of each prime `p` starting at `p²` (smaller multiples already marked). **O(n log log n)** time, O(n) space, yields all primes ≤ n. The **linear (Euler) sieve** computes each number's **smallest prime factor (SPF)** in O(n), enabling **O(log n) factorization** per query afterward. A **segmented sieve** handles ranges `[L, R]` with `R` huge but `R − L` manageable.

### 2.7 Factorization & primality
- **Trial division:** test divisors up to `√n` → **O(√n)** factorization / primality.
- **SPF table** (from the linear sieve): factor any `n ≤ N` in **O(log n)**.
- **Miller–Rabin:** a probabilistic primality test, made **deterministic** for `n < 3.3·10²⁴` with a fixed small set of bases — O(k log³ n).
- **Pollard's rho:** factor large semiprimes in ~O(n^{1/4}) expected.

### 2.8 Combinatorics under a modulus
`C(n, r) = n! / (r!·(n−r)!)`. Mod a prime `p`: precompute `fact[i]` and `inv_fact[i]` up to `n`, then `C(n, r) = fact[n]·inv_fact[r]·inv_fact[n−r] mod p` in **O(1)** per query after O(n) precomputation. For `n, r ≥ p`, use **Lucas' theorem**: `C(n, r) mod p = Π C(nᵢ, rᵢ) mod p` over the base-`p` digits of `n` and `r`. Related counts: **Catalan numbers** `C_n = C(2n, n)/(n+1)`, **Euler's totient** `φ(n)`, and the **inclusion–exclusion** principle.

---

## 3. Visual Understanding

### 3.1 Euclid's algorithm — gcd(48, 18)
```
gcd(48, 18): 48 mod 18 = 12  → gcd(18, 12)
gcd(18, 12): 18 mod 12 =  6  → gcd(12, 6)
gcd(12,  6): 12 mod  6 =  0  → gcd(6, 0) = 6
GCD = 6     (the remainder shrinks fast → O(log) steps)
```

### 3.2 Binary exponentiation — 3¹³ mod 1000
```
13 = 1101 in binary  (bits, from LSB: 1,0,1,1)
result=1, base=3
bit 1 (1): result = 1·3   = 3        ; base = 3²   = 9
bit 0 (0):                            base = 9²   = 81
bit 1 (1): result = 3·81  = 243      ; base = 81²  = 6561 → mod 1000 = 561
bit 1 (1): result = 243·561 mod 1000 = 323
3¹³ = 1594323 → mod 1000 = 323 ✓   (only 4 multiplications)
```

### 3.3 Sieve of Eratosthenes — primes ≤ 30
```
2  3  4  5  6  7  8  9 10 11 12 ... 30
mark multiples of 2 (from 4): 4 6 8 10 12 ...
mark multiples of 3 (from 9): 9 15 21 27 ...
mark multiples of 5 (from 25): 25
remaining unmarked = primes: 2 3 5 7 11 13 17 19 23 29
```

### 3.4 Modular inverse via Fermat (prime p)
```
want a⁻¹ mod p :  a^(p-1) ≡ 1  ⇒  a · a^(p-2) ≡ 1  ⇒  a⁻¹ = a^(p-2) mod p
compute a^(p-2) with binary exponentiation → O(log p)
(division a/b mod p  becomes  a · b^(p-2) mod p)
```

### 3.5 nCr mod p with precomputed factorials
```
precompute: fact[0..n], inv_fact[0..n]   (inv_fact via one Fermat inverse, then backward)
C(n, r) mod p = fact[n] · inv_fact[r] · inv_fact[n-r]  mod p     → O(1) per query
for n ≥ p:  Lucas → multiply C(digit_i(n), digit_i(r)) over base-p digits
```

---

## 4. Python Implementation

### 4.1 Beginner — GCD, LCM, extended Euclid, modular exponentiation

```python
def gcd(a, b):
    while b:
        a, b = b, a % b           # Euclid: replace (a,b) with (b, a mod b)
    return a

def lcm(a, b):
    return a // gcd(a, b) * b      # divide FIRST to avoid overflow

def extended_gcd(a, b):
    """Return (g, x, y) with a*x + b*y = g = gcd(a, b)."""
    if b == 0:
        return a, 1, 0
    g, x1, y1 = extended_gcd(b, a % b)
    return g, y1, x1 - (a // b) * y1     # back-substitute Bézout coefficients

def mod_pow(base, exp, mod):
    """a^exp mod m in O(log exp) — binary exponentiation."""
    result = 1
    base %= mod
    while exp > 0:
        if exp & 1:                # current bit set → multiply in the running square
            result = result * base % mod
        base = base * base % mod   # square for the next bit
        exp >>= 1
    return result
# Python builtin: pow(base, exp, mod) does exactly this, in C.
```

### 4.2 Interview — modular inverse and the sieve

```python
def mod_inverse_fermat(a, p):
    """a^(p-2) mod p — works when p is PRIME and gcd(a, p) == 1."""
    return pow(a, p - 2, p)

def mod_inverse_egcd(a, m):
    """Works for any modulus m with gcd(a, m) == 1."""
    g, x, _ = extended_gcd(a % m, m)
    if g != 1:
        raise ValueError("inverse does not exist (a, m not coprime)")
    return x % m

def sieve(n):
    """All primes ≤ n via the Sieve of Eratosthenes. O(n log log n)."""
    is_prime = bytearray([1]) * (n + 1)
    is_prime[0:2] = b'\x00\x00'
    for i in range(2, int(n ** 0.5) + 1):
        if is_prime[i]:
            is_prime[i * i : n + 1 : i] = b'\x00' * len(range(i * i, n + 1, i))
    return [i for i in range(2, n + 1) if is_prime[i]]

def smallest_prime_factors(n):
    """Linear sieve: spf[x] = smallest prime factor of x, for O(log x) factorization."""
    spf = list(range(n + 1))
    for i in range(2, int(n ** 0.5) + 1):
        if spf[i] == i:                       # i is prime
            for j in range(i * i, n + 1, i):
                if spf[j] == j:
                    spf[j] = i
    return spf

def factorize_with_spf(x, spf):
    """Factor x using a precomputed SPF table. O(log x)."""
    factors = {}
    while x > 1:
        p = spf[x]
        while x % p == 0:
            factors[p] = factors.get(p, 0) + 1
            x //= p
    return factors
```

### 4.3 Interview — factorization & primality (no precompute)

```python
def factorize(n):
    """Trial division up to √n → prime factorization. O(√n)."""
    factors = {}
    d = 2
    while d * d <= n:
        while n % d == 0:
            factors[d] = factors.get(d, 0) + 1
            n //= d
        d += 1 if d == 2 else 2               # skip even divisors after 2
    if n > 1:
        factors[n] = factors.get(n, 0) + 1    # leftover prime
    return factors

def is_prime_miller_rabin(n):
    """Deterministic for n < 3.3e24 with these fixed bases."""
    if n < 2:
        return False
    for p in (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37):
        if n % p == 0:
            return n == p
    d, r = n - 1, 0
    while d % 2 == 0:                          # write n-1 = d · 2^r with d odd
        d //= 2; r += 1
    for a in (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37):
        x = pow(a, d, n)
        if x == 1 or x == n - 1:
            continue
        for _ in range(r - 1):
            x = x * x % n
            if x == n - 1:
                break
        else:
            return False                      # composite witness found
    return True
```

### 4.4 Optimized — combinatorics mod p (factorials + Lucas)

```python
MOD = 10**9 + 7

def precompute_factorials(n, mod=MOD):
    """fact[i] and inv_fact[i] up to n, using ONE Fermat inverse. O(n)."""
    fact = [1] * (n + 1)
    for i in range(1, n + 1):
        fact[i] = fact[i - 1] * i % mod
    inv_fact = [1] * (n + 1)
    inv_fact[n] = pow(fact[n], mod - 2, mod)          # one inverse...
    for i in range(n, 0, -1):
        inv_fact[i - 1] = inv_fact[i] * i % mod       # ...the rest by recurrence
    return fact, inv_fact

def nCr(n, r, fact, inv_fact, mod=MOD):
    """C(n, r) mod p in O(1) after precompute (requires n < len(fact))."""
    if r < 0 or r > n:
        return 0
    return fact[n] * inv_fact[r] % mod * inv_fact[n - r] % mod

def nCr_lucas(n, r, p):
    """C(n, r) mod p for prime p, valid even when n, r ≥ p. O(log_p n) sub-binomials."""
    result = 1
    while n > 0 or r > 0:
        ni, ri = n % p, r % p                 # base-p digits
        if ri > ni:
            return 0                          # a digit of r exceeds that of n
        num = den = 1                          # small binomial C(ni, ri) mod p directly
        for k in range(ri):
            num = num * (ni - k) % p
            den = den * (k + 1) % p
        result = result * num % p * pow(den, p - 2, p) % p
        n //= p; r //= p
    return result

def euler_totient(n):
    """φ(n) = count of integers in [1, n] coprime to n. O(√n)."""
    result = n
    p = 2
    while p * p <= n:
        if n % p == 0:
            while n % p == 0:
                n //= p
            result -= result // p             # apply (1 − 1/p)
        p += 1
    if n > 1:
        result -= result // n
    return result
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| Use built-in **`pow(a, b, m)`** | C-speed modular exponentiation; don't hand-roll unless learning |
| Python ints are **arbitrary precision** | no overflow — but reduce mod `m` anyway to keep numbers small & fast |
| `%` of a **negative** number | Python's `%` returns a non-negative result for positive `m` (unlike C) ⚠️ |
| `lcm`: **divide before multiply** | `a // gcd * b`, not `a * b // gcd`, to limit size |
| Modular inverse needs **coprimality** ⚠️ | `a⁻¹ mod m` exists iff `gcd(a, m) = 1`; Fermat needs **prime** `m` |
| Sieve marking from `i*i` | smaller multiples already crossed off; saves work |
| `nCr` with `n ≥ p` | plain factorials fail (factors of `p` vanish); use **Lucas** |
| Inverse factorials in O(n) | compute one inverse (`inv_fact[n]`), then go **backward** with `inv_fact[i-1]=inv_fact[i]*i` |
| Trial division on a **prime** input | runs the full √n loop — fine, but Miller–Rabin is faster for big `n` |
| `math.gcd`, `math.lcm`, `math.comb`, `math.isqrt` exist | use them when allowed; `math.comb` is exact (not modular) |

---

## 5. Complexity Analysis

| Algorithm | Time | Space | Notes |
|---|---|---|---|
| GCD (Euclid) | **O(log min(a,b))** | O(1) iter | second arg halves every two steps |
| Extended Euclid | **O(log min(a,b))** | O(log) rec | also returns Bézout `x, y` |
| Modular exponentiation | **O(log n)** | O(1) | `log n` squarings |
| Modular inverse (Fermat) | **O(log p)** | O(1) | one exponentiation; needs prime `p` |
| Modular inverse (ext. Euclid) | **O(log m)** | O(1) | any coprime modulus |
| Sieve of Eratosthenes | **O(n log log n)** | O(n) | all primes ≤ n |
| Linear sieve (SPF) | **O(n)** | O(n) | smallest-prime-factor table |
| Factorize (trial division) | **O(√n)** | O(log n) | divisors up to √n |
| Factorize (with SPF table) | **O(log n)** | — | after O(n) sieve |
| Miller–Rabin primality | **O(k log³ n)** | O(1) | `k` bases; deterministic for n < 3.3e24 |
| `nCr mod p` (precompute) | **O(n)** build, **O(1)** query | O(n) | factorials + inverse factorials |
| Lucas' theorem | **O(log_p n · p)** | O(1) | for `n, r ≥ p` |
| Euler's totient φ(n) | **O(√n)** | O(1) | via prime factorization |

**Why those bounds hold (reasoning):**
- **Euclid = O(log min(a,b)):** consecutive remainders satisfy `a mod b < a/2` whenever `b ≤ a/2`, and otherwise the next step makes it so — so the smaller value at least **halves every two steps**, bounding the iteration count by `O(log)` (the worst case is **consecutive Fibonacci numbers**, §11.1).
- **Modular exponentiation = O(log n):** binary exponentiation does **one squaring per bit** of `n` plus at most one multiply per set bit → `Θ(log n)` modular multiplications.
- **Sieve = O(n log log n):** the work is `Σ_{p ≤ n, p prime} n/p`, and `Σ 1/p` over primes ≤ n is `≈ ln ln n` (Mertens' theorem) → `n·ln ln n`. The **linear sieve** drops this to O(n) by marking each composite exactly once (by its smallest prime factor).
- **`nCr mod p` = O(1) per query:** after an O(n) precompute of `fact` and `inv_fact` (the inverse factorials built from a single Fermat inverse via a backward recurrence), each binomial is three array lookups and two multiplications.
- **Miller–Rabin = O(k log³ n):** `k` rounds, each a modular exponentiation (O(log n) modular multiplications of O(log² n)-bit numbers) → the cube.

---

## 6. Dry Runs

### 6.1 Extended Euclid — `extended_gcd(30, 18)`
```
egcd(30,18) → egcd(18,12) → egcd(12,6) → egcd(6,0) = (6, 1, 0)
unwind:
  egcd(12,6):  g=6, x = 0, y = 1 - (12//6)*0 = 1    → (6, 0, 1)
  egcd(18,12): g=6, x = 1, y = 0 - (18//12)*1 = -1  → (6, 1, -1)
  egcd(30,18): g=6, x = -1, y = 1 - (30//18)*(-1) = 2 → (6, -1, 2)
check: 30·(-1) + 18·(2) = -30 + 36 = 6 = gcd ✓
```

### 6.2 Modular inverse of 3 mod 7 (Fermat)
```
3⁻¹ ≡ 3^(7-2) = 3⁵ mod 7
3¹=3, 3²=9≡2, 3³≡6, 3⁴≡18≡4, 3⁵≡12≡5  (mod 7)
so 3⁻¹ ≡ 5 ;  check 3·5 = 15 ≡ 1 (mod 7) ✓
```

### 6.3 C(5, 2) mod 1e9+7 (factorials)
```
fact = [1,1,2,6,24,120]
C(5,2) = fact[5] · inv_fact[2] · inv_fact[3]
       = 120 · (2⁻¹) · (6⁻¹)   (mod p)
       = 120 / (2·6) = 120 / 12 = 10
C(5,2) = 10 ✓
```

### 6.4 Lucas — C(10, 3) mod 3
```
10 in base 3 = (1 0 1)₃ ;  3 in base 3 = (0 1 0)₃
digit-wise: C(1,0)·C(0,1)·C(1,0) = 1 · 0 · 1 = 0
so C(10,3) ≡ 0 (mod 3)   (indeed C(10,3)=120, and 120 mod 3 = 0) ✓
```

---

## 7. Patterns Recognition

### 7.1 Which math tool?

| You need… | Tool |
|---|---|
| GCD / LCM / when cycles realign | **Euclid** |
| Solve `ax + by = c` / find a modular inverse | **extended Euclid** |
| `aⁿ`, `aⁿ mod m`, or a linear recurrence fast | **binary exponentiation** (matrix form for recurrences) |
| Divide under a modulus | **modular inverse** (Fermat if `m` prime) |
| All primes up to n / many factorizations | **sieve** (+ SPF table) |
| Factor one number / test primality | **trial division** / **Miller–Rabin** |
| Count combinations mod a prime | **factorials + inverse factorials** (+ **Lucas** for big n) |
| Count of coprime integers / multiplicative order | **Euler's totient** |
| Count with overlaps / "at least one" | **inclusion–exclusion** |
| Catalan structures (balanced parens, BSTs, paths) | **Catalan numbers** |

### 7.2 Keywords & hidden clues
- "**answer modulo 1e9+7 / 998244353**" → everything in **modular arithmetic**; division → **modular inverse**.
- "**gcd / lcm**", "**when do the cycles meet**", "**simplify the fraction**" → **Euclid**.
- "**aⁿ**", "**number of ways grows exponentially**", "**Fibonacci with huge n**", "**power**" → **fast exponentiation** (matrix for recurrences).
- "**primes up to N**", "**count primes**", "**smallest prime factor**", "**number of divisors**" → **sieve**.
- "**is it prime**", "**factor this number**" → **trial division** (small) / **Miller–Rabin / Pollard** (big).
- "**number of ways to choose / arrange**", "**binomial / Pascal / paths in a grid**" → **nCr mod p** (Lucas if `n ≥ p`).
- "**count divisible by some of …**", "**at least one property**" → **inclusion–exclusion** (with the **Euler totient** as a special case).
- *Anti-signal:* exact (non-modular) big integers → Python big ints / `math.comb` directly; geometry → Topic 36; pure counting DP → Topic 24 (but the arithmetic is modular).

### 7.3 The golden math-algorithm rules
> **Stay modular and exploit structure.** Reduce mod `m` after every `+`, `−`, `×` to avoid overflow; replace division by **multiplying with the modular inverse** (Fermat's `a^{p−2}` when `m` is prime). Compute powers with **binary exponentiation** (O(log n)) — and the same squaring solves linear recurrences via **matrix exponentiation**. For primes, **sieve once** then factor in O(log n) via the SPF table; for big numbers use **Miller–Rabin / Pollard**. For counting, **precompute factorials and inverse factorials** for O(1) `nCr`, and reach for **Lucas** when `n ≥ p`.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Pow(x, n)** — binary exponentiation (handle negative `n` and overflow).
- **GCD of Strings / GCD-based simplification** — Euclid on lengths/values.
- **Count Primes** — Sieve of Eratosthenes.
- **Unique Paths / Pascal's Triangle** — binomial coefficients (modular when asked).
- **Super Pow / large modular powers** — exponentiation with the exponent given as digits (+ Euler's theorem for the modulus).
- **Number of ways … modulo 1e9+7** — counting DP whose every step is modular, often with `nCr`.

### 8.2 Follow-up questions to anticipate
- "Why is **Euclid** logarithmic?" → the smaller value at least halves every two steps; worst case is consecutive Fibonacci numbers.
- "How do you **divide** under a modulus?" → multiply by the modular inverse; Fermat (`a^{p−2}`) for prime `p`, extended Euclid otherwise.
- "What if `n ≥ p` in `nCr mod p`?" → **Lucas' theorem** over base-`p` digits (plain factorials lose factors of `p`).
- "Make exponentiation handle **huge exponents / matrices**." → binary exponentiation generalizes; use **Euler's theorem** to reduce the exponent mod φ(m) when `gcd(a,m)=1`.
- "Why **sieve from `i*i`**?" → smaller multiples of `i` were already marked by smaller primes.
- "Test primality for a **64-bit** number." → **deterministic Miller–Rabin** with the known base set.

### 8.3 Edge cases to handle proactively
- **`gcd(0, 0)`** (define as 0), `gcd(a, 0) = a`; **negative** inputs (take absolute values).
- **Exponent 0** (`a⁰ = 1`, even `0⁰` by convention here) and **negative** exponents (need an inverse).
- **Modulus 1** (everything ≡ 0), and **non-prime** modulus (Fermat fails — use extended Euclid; inverse may not exist).
- **`nCr` with `r < 0` or `r > n`** (return 0); **`n` larger than the precomputed range** (extend or use Lucas).
- **Even number / 1 / 0** in primality and factorization (special-case 0, 1, 2).
- **Overflow in other languages** (Python is safe, but reduce anyway for speed; mention 64-bit overflow risk in interviews).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Dividing directly under a modulus | multiply by the **modular inverse** |
| Using Fermat with a **non-prime** modulus | use **extended Euclid** (or ensure primality) |
| `lcm = a*b // gcd` overflow (other langs) | compute `a // gcd * b` |
| `nCr mod p` with `n ≥ p` via factorials | use **Lucas' theorem** |
| Forgetting `+ m` after subtraction | `(a − b + m) % m` to avoid negatives |
| Sieve as a `list` of bools (slow/big) | use a `bytearray`; mark from `i*i` |
| Recomputing inverses one-by-one | precompute **inverse factorials** in O(n) |
| Trial-dividing a huge number | **Miller–Rabin / Pollard's rho** instead |
| Assyming `a^{p-2}` works when `gcd(a,p)≠1` | inverse exists only when **coprime** |

### 8.5 Phrases that score points
- "Since the answer is **mod 1e9+7**, I'll keep every intermediate value reduced and replace division with a **modular inverse** via Fermat (`a^{p−2}`)."
- "I'll compute the power with **binary exponentiation** in O(log n); for the recurrence I'd lift it to a **matrix and exponentiate** the matrix."
- "I'll **sieve** once for the smallest-prime-factor table, then each factorization is **O(log n)**."
- "For `nCr` I **precompute factorials and inverse factorials** for O(1) queries, and switch to **Lucas' theorem** when `n` exceeds the prime modulus."
- "Euclid is **logarithmic** because the smaller argument at least halves every two steps — the worst case is consecutive Fibonacci numbers."

---

## 9. Variations (Beyond the Basics)

### 9.1 The GCD family
**Euclid** (GCD), the **extended** form (Bézout `x, y` + modular inverse + linear Diophantine equations), **binary GCD** (Stein's algorithm — only shifts and subtractions, no division), and **GCD over arrays/ranges** (associative, so segment trees and sparse tables answer range-GCD queries — Topics 15, 31). `lcm` extends the same way.

### 9.2 Modular exponentiation & its generalizations
**Binary exponentiation** computes `aⁿ` for any associative operation: numbers (powers), **matrices** (linear recurrences like Fibonacci in O(log n)), and modular powers (cryptography). **Euler's theorem** (`a^φ(m) ≡ 1` when `gcd(a,m)=1`) reduces huge exponents mod φ(m); the **Chinese Remainder Theorem (CRT)** combines results from several moduli (and powers exponentiation over a composite modulus by factoring it).

### 9.3 Prime machinery
**Sieve** variants: classic Eratosthenes, **linear/Euler** sieve (SPF), **segmented** sieve (large ranges). **Primality:** trial division, **Miller–Rabin** (deterministic for 64-bit), and **AKS** (polynomial but impractical). **Factorization:** trial division, **Pollard's rho** (big semiprimes), and **wheel factorization**. Derived multiplicative functions: **number of divisors** `τ(n) = Π(eᵢ+1)`, **sum of divisors** `σ(n)`, and **Euler's totient** `φ(n)`.

### 9.4 Modular structure & CRT
The **Chinese Remainder Theorem** reconstructs `x` from its residues modulo pairwise-coprime moduli — essential when the working modulus isn't prime (factor it, solve per prime power, recombine) and for **modular `nCr`** with non-prime modulus (Lucas + CRT, a.k.a. Andrew Granville's generalization). **Discrete logarithm** (baby-step giant-step) inverts exponentiation, used in cryptanalysis.

### 9.5 Combinatorics toolbox
**Binomials** (`nCr`), **Pascal's identity** (`C(n,r)=C(n−1,r−1)+C(n−1,r)`), **stars and bars** (compositions), **Catalan numbers** (balanced parentheses, valid BSTs, monotonic lattice paths, Topics 11–12), **Stirling/Bell numbers** (partitions), the **binomial theorem**, and **inclusion–exclusion** (count unions / "at least one" by alternating sums). Most counting DPs (Topic 24) ultimately reduce to these under a modulus.

### 9.6 Beyond integers
**Matrix exponentiation** for linear recurrences and graph path-counting; **FFT/NTT** (Number-Theoretic Transform) for fast polynomial / big-integer multiplication in O(n log n); **Gaussian elimination** over `ℤ_p` for linear systems and XOR-basis problems (links to Bit Manipulation, Topic 28). These are the "next tier" once the core toolkit is fluent.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| GCD / LCM | **Euclid** (binary GCD if no division wanted) |
| Modular inverse, prime modulus | **Fermat** (`a^{p−2}`) |
| Modular inverse, any coprime modulus | **extended Euclid** |
| `aⁿ` / `aⁿ mod m` / recurrence | **binary exponentiation** (matrix form for recurrences) |
| All primes / many factorizations | **sieve** (+ SPF) |
| Factor / test one big number | **Miller–Rabin** / **Pollard's rho** |
| `nCr mod p`, `n < p` | **factorials + inverse factorials** |
| `nCr mod p`, `n ≥ p` | **Lucas' theorem** |
| Combine residues / composite modulus | **CRT** |
| Fast polynomial / big-int multiply | **FFT / NTT** |

---

## 10. Connections

```
MATHEMATICAL ALGORITHMS (Topic 37) ── number theory: GCD, primes, modular arithmetic ──┐
   │                                                                                     │
   ├── modular arithmetic underpins Hashing (05) & rolling hashes in Strings (35)        │
   │                                                                                     │
   ├── binary exponentiation = the squaring trick of Divide & Conquer (27) / Bits (28)   │
   │                                                                                     │
   ├── matrix exponentiation speeds linear recurrences from DP (24) to O(log n)          │
   │                                                                                     │
   ├── combinatorics (nCr, Catalan) counts structures from Trees (11–12) & Backtracking (26)│
   │                                                                                     │
   └── exact integer arithmetic keeps Computational Geometry (36) orientation tests exact
```

**Mantra:** *Stay inside the modular field so arithmetic never overflows, and let number-theoretic structure do the heavy lifting — Euclid halves, exponentiation squares, the sieve crosses off, factorials precompute. Division becomes multiplication by an inverse; counting becomes factorials and Lucas; huge powers become O(log n). This is the arithmetic layer beneath hashing, counting DP, cryptography, and geometry.*

---

## 11. Mathematical Foundation

### 11.1 Why Euclid is O(log) — the Fibonacci worst case
**Claim:** for `a > b > 0`, the remainder `a mod b < a/2`. *Proof:* if `b ≤ a/2`, then `a mod b < b ≤ a/2`. If `b > a/2`, then `a mod b = a − b < a/2` (since `b > a/2`). Either way the **larger** value drops below half within **two** steps, so after `2k` steps the values are below `a/2ᵏ`, bounding the number of steps by `O(log a)`. The **tightest** worst case is **consecutive Fibonacci numbers** `gcd(F_{n+1}, F_n)`: each step peels one Fibonacci index, taking exactly `n ≈ log_φ a` steps (where `φ` is the golden ratio) — which is why Euclid's complexity is `O(log min(a,b))` and Lamé's theorem ties it to Fibonacci. ∎

### 11.2 Bézout's identity and the modular inverse
**Bézout:** for integers `a, b` (not both 0), there exist integers `x, y` with `a·x + b·y = gcd(a, b)`; the extended Euclidean algorithm computes them by back-substitution. **Corollary (inverse):** if `gcd(a, m) = 1`, Bézout gives `a·x + m·y = 1`, so `a·x ≡ 1 (mod m)` — `x mod m` is the **modular inverse** `a⁻¹`. **Existence:** the inverse exists **iff** `gcd(a, m) = 1` (otherwise `a·x mod m` only ever hits multiples of `gcd(a,m) > 1`, never 1). This is exactly why division under a modulus needs coprimality. ∎

### 11.3 Fermat's little theorem (and Euler's generalization)
**Fermat:** if `p` is prime and `p ∤ a`, then `a^{p−1} ≡ 1 (mod p)`. *Proof sketch:* the nonzero residues `{1, 2, …, p−1}` form a group under multiplication mod `p`; multiplying them all by `a` permutes the set, so `Π(a·i) ≡ Π i`, i.e. `a^{p−1}·(p−1)! ≡ (p−1)!`, and cancelling `(p−1)!` (invertible mod `p`) gives `a^{p−1} ≡ 1`. Hence `a⁻¹ ≡ a^{p−2}`. **Euler's generalization:** for any `m` with `gcd(a, m) = 1`, `a^{φ(m)} ≡ 1 (mod m)`, where `φ(m)` counts integers in `[1, m]` coprime to `m` — used to reduce gigantic exponents mod `φ(m)`. ∎

### 11.4 The Sieve's O(n log log n) bound
The Sieve of Eratosthenes marks, for each prime `p ≤ n`, the multiples `p², p²+p, …` — about `n/p` numbers. Total work `≈ Σ_{p ≤ n} n/p = n · Σ_{p ≤ n} 1/p`. By **Mertens' theorem**, `Σ_{p ≤ n} 1/p = ln ln n + M + o(1)` (the reciprocals of primes diverge, but *extremely* slowly). Thus the sieve runs in **O(n log log n)** — effectively linear for practical `n`. The **linear sieve** improves this to O(n) by ensuring every composite is marked **exactly once**, by its smallest prime factor. ∎

### 11.5 Lucas' theorem
For a prime `p`, write `n` and `r` in base `p`: `n = Σ nᵢpⁱ`, `r = Σ rᵢpⁱ`. Then
`C(n, r) ≡ Π C(nᵢ, rᵢ) (mod p)` (with `C(nᵢ, rᵢ) = 0` whenever `rᵢ > nᵢ`).
*Idea:* expand `(1+x)ⁿ = Π (1+x)^{nᵢ pⁱ}` and use `(1+x)^p ≡ 1 + xᵖ (mod p)` (the **freshman's dream**, since `p` divides every middle binomial coefficient `C(p, k)`); matching coefficients of `xʳ` digit by digit yields the product. This makes `nCr mod p` computable even when `n` and `r` are astronomically larger than `p`, in `O(log_p n)` sub-binomials. ∎

---

## 12. Problem-Solving Framework

```
STEP 1 — IS THE ANSWER MODULAR / NUMBER-THEORETIC?
   "mod 1e9+7", counting/combinatorics, gcd/lcm, primes, powers, divisibility → MATH.

STEP 2 — IDENTIFY THE PRIMITIVE
   gcd/lcm/inverse → Euclid (+ extended). powers/recurrence → binary exponentiation.
   primes/factor → sieve / trial division / Miller–Rabin.
   choose/arrange → nCr (factorials + inverse factorials; Lucas if n ≥ p).

STEP 3 — SET UP MODULAR ARITHMETIC
   reduce after every +,−,× ; division → multiply by inverse (Fermat if p prime).
   precompute factorials/inverse factorials once if many nCr queries.

STEP 4 — EXPLOIT STRUCTURE FOR SPEED
   O(log n) exponentiation (matrix for recurrences); sieve once → O(log n) factorization;
   CRT for composite moduli; Euler's theorem to shrink exponents.

STEP 5 — VERIFY & EDGE-CASE
   gcd(0,0), exponent 0, negative inputs, modulus 1, non-prime modulus,
   r<0 / r>n, n beyond precompute. Confirm O(log)/O(√n)/O(n log log n) as claimed.
```

---

## 13. Practice Problems

### Easy
1. **Pow(x, n).** *Why here:* the exponentiation primitive. *Key insight:* binary exponentiation in O(log n); handle negative `n` via the reciprocal.
2. **Greatest Common Divisor of Strings.** *Why here:* Euclid on lengths. *Key insight:* a common divisor string exists iff `s+t == t+s`; its length is `gcd(|s|,|t|)`.
3. **Count Primes.** *Why here:* the sieve. *Key insight:* Sieve of Eratosthenes, marking from `i*i`.
4. **Add / Multiply two numbers mod m.** *Why here:* modular basics. *Key insight:* reduce each operand and fix negatives with `+ m`.

### Medium
5. **Pascal's Triangle / Unique Paths.** *Why here:* binomial coefficients. *Key insight:* `C(n,r)`; make it modular when the count is huge.
6. **Fraction to Recurring Decimal / Simplify Fraction.** *Why here:* gcd-based reduction. *Key insight:* divide numerator and denominator by their gcd; detect cycles with a remainder map.
7. **Super Pow.** *Why here:* exponent given as digits + composite-ish modulus. *Key insight:* fold digits with `pow(.., 10, mod)` and per-digit exponentiation (Euler's theorem when applicable).
8. **Distinct Prime Factors / Number of Divisors.** *Why here:* factorization + multiplicative functions. *Key insight:* `τ(n) = Π(eᵢ+1)` from the prime factorization.
9. **Nth Fibonacci (huge n) mod m.** *Why here:* matrix exponentiation. *Key insight:* `[[1,1],[1,0]]ⁿ` in O(log n); reduce mod m.

### Hard
10. **Count of nCr mod p (large n).** *Why here:* Lucas' theorem. *Key insight:* multiply digit-wise binomials over base-`p` digits.
11. **Number of Ways … mod 1e9+7 (counting DP).** *Why here:* modular combinatorics inside DP. *Key insight:* precompute factorials/inverse factorials; every transition is modular.
12. **Chinese Remainder Theorem reconstruction.** *Why here:* combine residues. *Key insight:* merge congruences pairwise using extended Euclid; needed for composite moduli.
13. **Largest prime factor / factor a big number.** *Why here:* Pollard's rho + Miller–Rabin. *Key insight:* test primality fast, then split composites probabilistically.
14. **Polynomial / big-integer multiplication (FFT/NTT).** *Why here:* the convolution capstone. *Key insight:* NTT works in a modular field with a suitable prime; O(n log n).

**Difficulty progression:** Easy = the core primitives (exponentiation, Euclid, sieve, modular basics) → Medium = binomials, fraction reduction, matrix-power recurrences, and multiplicative functions → Hard = Lucas, modular counting DP, CRT, big-number factorization, and NTT convolution.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **Stay modular:** reduce after every `+`,`−`,`×`; division → multiply by the **inverse**.
- **Euclid:** `gcd(a,b)=gcd(b,a%b)`, O(log); **extended** gives Bézout `x,y` and the inverse.
- **Binary exponentiation:** `aⁿ mod m` in **O(log n)** (matrix form for recurrences).
- **Inverse (prime modulus):** `a⁻¹ ≡ a^{p−2}` (Fermat).
- **Sieve** for primes (O(n log log n)); **nCr mod p** via factorials + inverse factorials (Lucas if `n ≥ p`).

### ⏳ 5-Minute Revision
- **GCD/LCM:** `lcm = a//gcd·b`; range-GCD via segment tree/sparse table.
- **Modular rules:** `(a−b+m)%m` for safe subtraction; everything stays below `m²`.
- **Inverse:** Fermat (`a^{p−2}`, prime `p`) or extended Euclid (any coprime `m`); exists iff `gcd(a,m)=1`.
- **Exponentiation:** square per bit; **Euler's theorem** `a^{φ(m)}≡1` shrinks huge exponents; **matrix power** for Fibonacci-style recurrences.
- **Primes:** sieve from `i*i`; **linear sieve** → SPF → O(log n) factorization; **Miller–Rabin** deterministic for 64-bit; **Pollard's rho** for big factors.
- **Combinatorics:** precompute `fact`/`inv_fact` (one Fermat inverse + backward recurrence) → O(1) `nCr`; **Lucas** for `n ≥ p`; **Catalan** `= C(2n,n)/(n+1)`; **inclusion–exclusion** for unions; **Euler totient** `φ(n)=n·Π(1−1/p)`.
- **Composite modulus:** factor + per-prime-power + **CRT**.
- **Traps:** dividing under a modulus; Fermat on non-prime `m`; `nCr` with `n ≥ p`; missing `+ m`; slow list-sieve; per-call inverses.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "answer mod 1e9+7" | reduce every step; division → **modular inverse** (Fermat). |
| gcd / lcm / realigning cycles | **Euclid** (`lcm = a//gcd·b`). |
| solve `ax + by = c` / inverse, any modulus | **extended Euclid**. |
| `aⁿ` / `aⁿ mod m` / Fibonacci(huge n) | **binary exponentiation** (matrix for recurrences). |
| primes up to N / many factorizations | **sieve** (+ SPF table → O(log n) factor). |
| is-prime / factor a big number | **Miller–Rabin** / **Pollard's rho**. |
| choose / arrange, `n < p` | **factorials + inverse factorials**, O(1) per query. |
| choose, `n ≥ p` | **Lucas' theorem** (base-`p` digits). |
| composite modulus | factor + **CRT**. |
| Euclid complexity? | O(log); worst case = consecutive Fibonacci numbers. |

**Golden rules:**
1. **Reduce mod `m` after every operation**; never let numbers grow — division is **multiply by the inverse**.
2. **Euclid** is O(log) (Fibonacci worst case); its **extended** form gives Bézout coefficients and the modular inverse.
3. **Binary exponentiation** (square per bit) gives O(log n) powers — and **matrix exponentiation** gives O(log n) linear recurrences.
4. **Sieve once**, then factor in O(log n) via the smallest-prime-factor table; use **Miller–Rabin / Pollard** for big numbers.
5. **Precompute factorials + inverse factorials** for O(1) `nCr mod p`, and switch to **Lucas' theorem** when `n ≥ p`.

---

*End of Topic 37 — Mathematical Algorithms.* 🎉 **That completes the 37-topic roadmap of The Complete DSA Handbook — Python-First.** From Big-O Analysis (01) through the data structures (arrays, hashing, trees, heaps, tries, segment/Fenwick trees), the graph algorithms (traversal, shortest paths, MST, advanced decomposition and flow), the algorithmic paradigms (DP, greedy, backtracking, divide & conquer, bit manipulation), the patterns (sliding window, two pointers, binary search, monotonic stack/queue), and the specialized toolkits (string algorithms, computational geometry, and this number-theory capstone) — you now have the full map. Revisit the **Connections** sections to see how the pieces interlock, and the **Revision Notes** before any interview. Happy problem-solving!
