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
| 29–35 | Sliding Window · Two Pointers · Binary Search · Mono Stack · Mono Queue · Adv. Graphs · Strings | ✅ done |
| **36** | **Computational Geometry** | ✅ **this file** |
| 37 | Mathematical Algorithms | ⬜ next (type `CONTINUE`) |

---

# Topic 36 — Computational Geometry

> **Algorithms for points, lines, and shapes — built on one tiny primitive: the cross product.** Geometry problems feel scary because of slopes, angles, and floating-point pain, but almost everything reduces to the **orientation test** (does the path A→B→C turn left, right, or go straight?), which is a single subtraction-and-multiply with **no division and no trigonometry**. From that one primitive you get **segment intersection**, **point-in-polygon**, **polygon area** (the shoelace formula), the **convex hull** (the smallest enclosing polygon, in O(n log n) via Andrew's monotone chain), and **line sweep** techniques that find the **closest pair of points** or count intersections in O(n log n). The recurring lesson: **use integer/rational cross products to avoid floating-point error**, and **sort + sweep** to turn "check every pair" (O(n²)) into O(n log n).

---

## 1. What Is It?

### Formal definition
**Computational geometry** studies algorithms for geometric objects — points, segments, polygons — in the plane (and higher dimensions). The core toolkit:
- **Vector primitives:** the **dot product** (`a·b = aₓbₓ + a_yb_y`, gives angle/projection) and the **cross product** (`a×b = aₓb_y − a_ybₓ`, gives signed area / orientation).
- **Orientation test:** for three points, the sign of the cross product `(B−A)×(C−A)` tells whether `A→B→C` is **counter-clockwise (CCW, >0)**, **clockwise (CW, <0)**, or **collinear (=0)**.
- **Convex hull:** the smallest convex polygon containing a set of points; computed in **O(n log n)**.
- **Sweep-line algorithms:** process events in sorted order to solve problems like **closest pair of points** and **segment-intersection detection** in **O(n log n)**.

### Intuition
The cross product `(B−A)×(C−A)` is **twice the signed area** of triangle `ABC`. Its **sign** answers "which side of line `AB` is `C` on?" — left (positive), right (negative), or exactly on the line (zero). That single question is enough to decide turns, test intersections, and build hulls, all **without computing any slope** (which would risk division by zero) **or any angle** (which would risk floating-point error). For "all pairs" problems, geometry obeys a powerful structure: things that are close in the answer are close in **sorted order**, so sorting once and sweeping a line across the plane avoids the quadratic blowup.

### Real-world analogy
- **Orientation test** → standing at `A` facing `B`, is `C` to your **left or right**? (Navigation, robotics path planning.)
- **Convex hull** → stretch a **rubber band** around a set of nails; it snaps to the outermost points — the hull. (Collision bounds, outlier shape.)
- **Line sweep** → a **scanner bar** moving across a page, processing items as it reaches them. (Event simulation, VLSI design rule checks.)
- **Closest pair** → the two nearest stars in a sky map, or two devices most likely to interfere.

### Why it exists
1. **Robustness without trig.** Slopes divide (∞ for verticals) and angles drift (floating point); cross products are exact on integers and never divide.
2. **Kill the quadratic.** "Check every pair of points/segments" is O(n²); sorting + sweeping makes it O(n log n).
3. **Foundational shapes.** Convex hulls, polygon area/containment, and intersection tests are building blocks for graphics, GIS, robotics, and physics.
4. **Interview & contest staple.** A small set of primitives (cross product, hull, sweep) covers a large fraction of geometry questions.

---

## 2. Core Theory

### 2.1 Points and vectors
Represent a point/vector as a pair `(x, y)`. A vector from `A` to `B` is `B − A = (Bₓ−Aₓ, B_y−A_y)`. Basic operations: addition, subtraction, scalar multiply, and the two **products** below. **Keep coordinates as integers** whenever inputs allow — all the core tests are then exact.

### 2.2 The dot product (angle and projection)
`a · b = aₓbₓ + a_yb_y = |a||b|cos θ`. Sign tells the angle: **positive** = acute (vectors point "together"), **zero** = perpendicular, **negative** = obtuse. Uses: test perpendicularity, project one vector onto another, and find the angle between segments.

### 2.3 The cross product (the workhorse)
In 2D, `a × b = aₓb_y − a_ybₓ` (a scalar, the z-component of the 3D cross product). It equals `|a||b|sin θ` and is **twice the signed area** of the triangle formed by `a` and `b`. The **orientation** of three points `A, B, C`:
```
cross(A, B, C) = (Bₓ−Aₓ)(C_y−A_y) − (B_y−A_y)(Cₓ−Aₓ)
   > 0  →  CCW  (left turn)
   < 0  →  CW   (right turn)
   = 0  →  COLLINEAR
```
This single sign powers turn tests, hull construction, intersection, and point-in-triangle.

### 2.4 Signed area & the shoelace formula
The area of a simple polygon `P₀, P₁, …, P_{n−1}` is
```
Area = ½ |Σᵢ (xᵢ · y_{i+1} − x_{i+1} · yᵢ)|   (indices mod n)
```
The **signed** sum (without `| |`) is **positive iff the vertices are in CCW order** — a handy orientation check. The formula is exact on integer coordinates (the area is a half-integer).

### 2.5 Segment intersection
Two segments `p1p2` and `p3p4` **properly intersect** iff the endpoints of each straddle the other's line — i.e., `orient(p1,p2,p3)` and `orient(p1,p2,p4)` have **opposite signs**, *and* likewise for the other segment. **Collinear/touching** cases (a zero orientation) need explicit **on-segment** checks (is the point within the bounding box of the segment?). Handling these special cases carefully is the bulk of the work.

### 2.6 Point in polygon
Two standard methods:
- **Ray casting:** shoot a ray from the point (e.g., to the right) and count how many polygon edges it crosses; **odd ⇒ inside**, even ⇒ outside. O(n) per query. Handle vertices/horizontal edges carefully.
- **Winding number:** sum the signed angles subtended by edges; nonzero ⇒ inside. More robust for self-intersecting polygons.
For a **convex** polygon, binary search on the fan of triangles from one vertex gives **O(log n)** per query.

### 2.7 Convex hull — Andrew's monotone chain
Sort points by `(x, y)`. Build the **lower hull** left-to-right, then the **upper hull** right-to-left; at each step, **pop** the last point while it does **not** make a CCW turn with the new point (`cross ≤ 0`). Concatenate (dropping the duplicated endpoints). **O(n log n)** (dominated by the sort); the scan itself is linear. (Graham scan is the angular-sort variant; monotone chain avoids the angle sort and is simpler to get right.)

### 2.8 Sweep-line paradigm
Process **events** (points, segment endpoints) in sorted order of one coordinate, maintaining an **active set** in a balanced structure (sorted by the other coordinate). Two flagship results:
- **Closest pair of points:** O(n log n) by **divide-and-conquer** (Topic 27) — split by `x`, solve halves, then check a thin **strip** around the dividing line (only a constant number of candidates per point).
- **Segment intersection (Bentley–Ottmann):** detect/report all `k` intersections among `n` segments in **O((n + k) log n)** by sweeping a vertical line and checking only **adjacent** segments in the active set.

---

## 3. Visual Understanding

### 3.1 Orientation test (which side is C on?)
```
        C (left, CCW, cross > 0)
        •
A •─────────────• B      cross(A,B,C) = (B−A) × (C−A)
        •
        C (right, CW, cross < 0)
collinear (cross = 0): C lies exactly on line AB
```

### 3.2 Cross product = twice the signed triangle area
```
   B
   •
   |\          area(ABC) = ½ · |cross(A,B,C)|
   | \         sign(cross) = +CCW / −CW
   |  \
A •───• C
```

### 3.3 Convex hull via monotone chain
```
points sorted by x:
        •            upper hull (right→left): keep CCW turns
   •        •
 •     •        •     pop a point when A→B→C is NOT a left turn (cross ≤ 0)
   •        •
        •            lower hull (left→right)
the rubber-band outline = lower hull + upper hull (endpoints dropped once)
```

### 3.4 Closest pair — the strip after divide
```
        |  split line at median x
  • •   |   • •
   •    |  •          dL = closest in left,  dR = closest in right
  •  •  |    •        d  = min(dL, dR)
   • •  |  • •
        |←  2d strip  →|   only points within d of the line can beat d;
                           each needs to compare to ≤ 7 neighbors by y
```

### 3.5 Ray casting for point-in-polygon
```
            ___________
           /           \
   P •────/──×───────×──\────→   ray crosses 2 edges → EVEN → OUTSIDE
         /               \
   Q •──/──×──────────────\─→    Q's ray crosses 1 edge → ODD → INSIDE
        \_________________/
```

---

## 4. Python Implementation

### 4.1 Beginner — vector primitives and orientation

```python
def sub(a, b):                      # vector a - b
    return (a[0] - b[0], a[1] - b[1])

def dot(a, b):                      # |a||b| cos θ  → angle / projection
    return a[0] * b[0] + a[1] * b[1]

def cross(o, a, b):
    """Twice the signed area of triangle o,a,b.
    >0 CCW (left turn), <0 CW (right turn), =0 collinear."""
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

def orientation(o, a, b):
    c = cross(o, a, b)
    return (c > 0) - (c < 0)        # 1 = CCW, -1 = CW, 0 = collinear

def dist2(a, b):                    # squared distance (avoids sqrt / float error)
    dx, dy = a[0] - b[0], a[1] - b[1]
    return dx * dx + dy * dy

def polygon_area(pts):
    """Shoelace formula; returns the (non-negative) area of a simple polygon."""
    n = len(pts)
    s = 0
    for i in range(n):
        x1, y1 = pts[i]
        x2, y2 = pts[(i + 1) % n]
        s += x1 * y2 - x2 * y1
    return abs(s) / 2               # signed s > 0 ⇒ vertices are CCW
```

### 4.2 Interview — segment intersection & point in polygon

```python
def on_segment(p, a, b):
    """True if p lies on segment ab, ASSUMING p,a,b are collinear."""
    return (min(a[0], b[0]) <= p[0] <= max(a[0], b[0]) and
            min(a[1], b[1]) <= p[1] <= max(a[1], b[1]))

def segments_intersect(p1, p2, p3, p4):
    """Do segments p1p2 and p3p4 intersect (including touching/collinear)?"""
    d1 = orientation(p3, p4, p1)
    d2 = orientation(p3, p4, p2)
    d3 = orientation(p1, p2, p3)
    d4 = orientation(p1, p2, p4)
    if d1 != d2 and d3 != d4:       # proper intersection (each straddles the other)
        return True
    # collinear-touch special cases
    if d1 == 0 and on_segment(p1, p3, p4): return True
    if d2 == 0 and on_segment(p2, p3, p4): return True
    if d3 == 0 and on_segment(p3, p1, p2): return True
    if d4 == 0 and on_segment(p4, p1, p2): return True
    return False

def point_in_polygon(pt, poly):
    """Ray casting: odd crossings ⇒ inside. O(n) per query."""
    x, y = pt
    n = len(poly)
    inside = False
    j = n - 1
    for i in range(n):
        xi, yi = poly[i]
        xj, yj = poly[j]
        # does the edge (i,j) straddle the horizontal ray, and where does it cross x?
        if (yi > y) != (yj > y):
            x_cross = xi + (y - yi) * (xj - xi) / (yj - yi)
            if x < x_cross:
                inside = not inside
        j = i
    return inside
```

### 4.3 Optimized — convex hull (Andrew's monotone chain)

```python
def convex_hull(points):
    """Andrew's monotone chain. Returns hull vertices in CCW order.
    O(n log n). Collinear points on edges are excluded (use < 0 to keep them)."""
    pts = sorted(set(points))       # sort by (x, y); dedup
    if len(pts) <= 2:
        return pts

    def build(seq):
        hull = []
        for p in seq:
            # pop while the last turn is not strictly counter-clockwise
            while len(hull) >= 2 and cross(hull[-2], hull[-1], p) <= 0:
                hull.pop()
            hull.append(p)
        return hull

    lower = build(pts)              # left → right
    upper = build(reversed(pts))    # right → left
    return lower[:-1] + upper[:-1]  # drop the shared endpoints
```

### 4.4 Optimized — closest pair of points (divide & conquer, O(n log n))

```python
def closest_pair(points):
    """Smallest distance between any two points, in O(n log n).
    Returns the squared distance to stay in integer arithmetic."""
    P = sorted(points)              # by x, then y

    def rec(pts):
        n = len(pts)
        if n <= 3:                  # base case: brute force
            best = float('inf')
            for i in range(n):
                for j in range(i + 1, n):
                    best = min(best, dist2(pts[i], pts[j]))
            return best
        mid = n // 2
        midx = pts[mid][0]
        d = min(rec(pts[:mid]), rec(pts[mid:]))     # closest in each half
        # build the strip of points within sqrt(d) of the divide line
        strip = [p for p in pts if (p[0] - midx) ** 2 < d]
        strip.sort(key=lambda p: p[1])              # sort the strip by y
        for i in range(len(strip)):
            j = i + 1
            # only the next few points by y can be closer than d (≤ 7 of them)
            while j < len(strip) and (strip[j][1] - strip[i][1]) ** 2 < d:
                d = min(d, dist2(strip[i], strip[j]))
                j += 1
        return d

    return rec(P)
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| **Use integer cross products** ⚠️ | exact orientation; **never compute slopes** (division, vertical-line ∞) |
| Compare **squared** distances | avoid `sqrt` (slow + float error) unless the actual length is needed |
| Hull collinear handling: `<= 0` vs `< 0` ⚠️ | `<= 0` drops collinear edge points; `< 0` keeps them |
| **Dedup** points before the hull | duplicates break the turn logic |
| Ray casting **introduces float** division | for exact answers, prefer integer winding-number or careful edge rules |
| Polygon must be a **simple** polygon for shoelace | self-intersections give a meaningless area |
| Degenerate inputs ⚠️ | all-collinear points, < 3 points, duplicate points, zero-length segments |
| Floating epsilon | if floats are unavoidable, compare with a small `EPS` (e.g., `abs(c) < 1e-9`) |
| Strip check is **O(n)**, not O(n²) | each point compares to ≤ 7 others (the packing bound, §11.4) |

---

## 5. Complexity Analysis

| Problem | Time | Space | Notes |
|---|---|---|---|
| Orientation / cross product | **O(1)** | O(1) | one subtract-multiply |
| Polygon area (shoelace) | **O(n)** | O(1) | exact on integers |
| Segment intersection (one pair) | **O(1)** | O(1) | orientation + on-segment |
| Point in polygon (ray casting) | **O(n)** | O(1) | per query; convex → O(log n) |
| **Convex hull** (monotone chain) | **O(n log n)** | O(n) | sort-dominated; scan is O(n) |
| **Closest pair** (divide & conquer) | **O(n log n)** | O(n) | strip check is O(n) per level |
| All segment intersections (Bentley–Ottmann) | **O((n + k) log n)** | O(n) | `k` = number of intersections |
| Brute-force closest pair / all pairs | O(n²) | O(1) | the baseline these beat |
| Rotating calipers (diameter/width) | **O(n)** | O(1) | on an already-built hull |

**Why those bounds hold (reasoning):**
- **Convex hull = O(n log n):** the initial **sort** costs O(n log n); the two monotone scans are each **O(n)** because every point is pushed once and popped at most once (the same amortized argument as a monotonic stack, Topic 32). So the sort dominates.
- **Closest pair = O(n log n):** the recurrence is `T(n) = 2T(n/2) + O(n)` — two halves plus a **linear** strip-merge — which is **Case 2 of the Master Theorem** (Topic 27), giving O(n log n). The strip merge is O(n) because of the **packing bound**: at most a constant (≤ 7) points can lie within distance `d` of any point inside a `d`-wide strip (§11.4).
- **Bentley–Ottmann = O((n+k) log n):** the sweep processes O(n + k) events, each a O(log n) balanced-BST operation, because intersections can only occur between segments **adjacent** in the active set.

---

## 6. Dry Runs

### 6.1 Orientation — `A=(0,0), B=(4,0), C=(2,3)` and `C'=(2,−3)`
```
cross(A,B,C)  = (4−0)(3−0) − (0−0)(2−0) = 12 − 0 = 12  > 0 → CCW (C above AB)
cross(A,B,C') = (4)(−3) − (0)(2)        = −12         < 0 → CW  (C' below AB)
cross(A,B,(2,0)) = (4)(0) − (0)(2) = 0  → collinear (on line AB)
```

### 6.2 Convex hull — points `(0,0),(1,1),(2,2),(2,0),(0,2)`
```
sorted: (0,0),(0,2),(1,1),(2,0),(2,2)
lower hull (L→R): start (0,0)(0,2); add (1,1): cross((0,0),(0,2),(1,1))? = -2 ≤0 → pop (0,2)
   → (0,0)(1,1); add (2,0): cross((0,0),(1,1),(2,0)) = -2 ≤0 → pop (1,1) → (0,0)(2,0)
   add (2,2): (0,0)(2,0)(2,2) ok → lower = (0,0)(2,0)(2,2)
upper hull (R→L): (2,2)(2,0)?... build symmetrically → upper = (2,2)(0,2)(0,0)
hull = (0,0)(2,0)(2,2)(0,2)   (the bounding square; (1,1) is interior, dropped)
```

### 6.3 Closest pair — `(0,0),(3,4),(1,1),(5,5),(2,2)`
```
sort by x: (0,0),(1,1),(2,2),(3,4),(5,5)
split at (2,2): left {(0,0),(1,1)} d=2 ; right {(2,2),(3,4),(5,5)} brute → min dist²
  right pairs: (2,2)-(3,4)=5, (3,4)-(5,5)=5, (2,2)-(5,5)=18 → dR=5
d = min(2, 5) = 2  (between (0,0) and (1,1))
strip around x=2 within √2: check (1,1),(2,2): dist²=2 → no improvement
closest squared distance = 2
```

---

## 7. Patterns Recognition

### 7.1 Which geometry tool?

| You need… | Tool |
|---|---|
| "Which side / left or right turn" | **orientation** (cross product sign) |
| Area of a polygon | **shoelace** formula |
| Do two segments cross | **orientation** straddle + on-segment |
| Is a point inside a polygon | **ray casting** / winding number (convex → binary search) |
| Smallest enclosing polygon | **convex hull** (monotone chain) |
| Farthest pair of points | hull + **rotating calipers** |
| Closest pair of points | **divide & conquer** sweep |
| All intersections among many segments | **Bentley–Ottmann** sweep |
| Points within a distance / nearest neighbor | **k-d tree** / grid bucketing |
| Angle between vectors / perpendicular | **dot product** |

### 7.2 Keywords & hidden clues
- "**left/right turn**", "**clockwise / counter-clockwise**", "**collinear**", "**which side of the line**" → **cross-product orientation**.
- "**area of polygon / triangle**", "**enclosed region**" → **shoelace**.
- "**do segments intersect**", "**line crossing**", "**boundary overlap**" → **orientation straddle test**.
- "**inside / outside a polygon**", "**contained region**" → **ray casting / winding**.
- "**outer boundary**", "**rubber band**", "**smallest convex shape**", "**fence the points**" → **convex hull**.
- "**closest / nearest pair**", "**minimum distance between any two**" → **divide-and-conquer closest pair** (or grid/k-d tree).
- "**farthest pair / diameter / width**" → **hull + rotating calipers**.
- *Anti-signal:* axis-aligned **rectangle/interval** problems → sweep + interval trees (often simpler than full geometry); **grid/lattice** distances → BFS (Topic 18).

### 7.3 The golden geometry rules
> **Reduce everything to the cross product and avoid floating point.** The orientation sign (`(B−A)×(C−A)`) answers turn/side/intersection questions exactly on integers — **never use slopes or angles**. Compare **squared** distances to dodge `sqrt`. For "smallest enclosing shape", build the **convex hull** (monotone chain, O(n log n)). For "all pairs / nearest pair / intersections", **sort and sweep** (or divide and conquer) to get O(n log n) instead of O(n²). Treat **degenerate cases** (collinear, duplicate, vertical) explicitly — they're where geometry code breaks.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Erect the Fence / Convex Hull** — monotone chain; decide whether collinear boundary points are included.
- **Max Points on a Line** — collinearity via cross product (avoid slope division/precision).
- **Check if It Is a Straight Line** — all points collinear with the first two (cross == 0).
- **Valid Boomerang / Triangle area > 0** — orientation ≠ 0.
- **Minimum Area Rectangle / Largest Triangle Area** — hull + enumeration or rotating calipers.
- **Closest pair / K Closest Points to Origin** — divide-and-conquer or heap (Topic 10) for the origin variant.

### 8.2 Follow-up questions to anticipate
- "Why **cross product** instead of slope?" → no division (no vertical-line ∞), exact on integers, no float error.
- "How do you handle **collinear** points on the hull?" → choose `<` (keep) vs `≤` (drop) in the turn test; state the convention.
- "Why is the closest-pair strip check **O(n)** and not O(n²)?" → the packing bound: ≤ 7 points within `d` in a `d`-wide strip.
- "Make point-in-polygon **exact**." → integer winding number / careful ray rules instead of float division.
- "Convex vs non-convex point-in-polygon?" → convex → O(log n) binary search on the fan; general → O(n) ray cast.
- "Extend to **3D**?" → cross products become vectors; hulls use gift-wrapping/QuickHull; complexity changes.

### 8.3 Edge cases to handle proactively
- **Fewer than 3 points** (hull is the points themselves; no polygon area).
- **All collinear** points (degenerate hull = a segment).
- **Duplicate / coincident** points (dedup first).
- **Vertical or horizontal** segments (slopes would fail; cross products don't).
- **Point exactly on an edge/vertex** in point-in-polygon (define inclusive vs exclusive).
- **Self-intersecting** polygon (shoelace and ray casting assume *simple* polygons; use winding number).
- **Floating inputs** (use an epsilon; prefer integers when possible).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Computing **slopes** (division, vertical ∞, float error) | use the **integer cross product** |
| Using `sqrt` to compare distances | compare **squared** distances |
| Wrong **collinear** convention on the hull | pick `<` (keep) vs `≤` (drop) deliberately |
| Forgetting hull endpoint **deduplication** | drop the shared first/last points when concatenating chains |
| Ignoring **collinear/touching** in segment intersection | add explicit **on-segment** checks |
| Ray casting through a **vertex** double-counts | use the half-open rule `(yi > y) != (yj > y)` |
| Shoelace on a **non-simple** polygon | only valid for simple polygons; use winding number otherwise |
| Closest-pair strip compared to **all** strip points | only the next few by `y` (≤ 7) — keep the `while` bound |

### 8.5 Phrases that score points
- "I'll decide turns with the **cross product** — `(B−A)×(C−A)` — which is **exact on integers** and avoids slope/precision problems entirely."
- "For the smallest enclosing polygon I'll use **Andrew's monotone chain**: sort, then build lower and upper hulls, popping non-CCW turns — **O(n log n)**."
- "Closest pair is **divide and conquer**: split by x, recurse, then a **linear strip merge** because at most a constant number of points can be within `d` in the strip — overall **O(n log n)**."
- "Point-in-polygon by **ray casting**: odd crossings means inside; I use the half-open edge rule to avoid double-counting vertices."

---

## 9. Variations (Beyond the Basics)

### 9.1 The cross-product family
One primitive, many uses: **orientation** (turn direction), **signed area** (shoelace), **point-on-segment**, **point-in-triangle** (three consistent orientations), **angular sorting** (sort points around a center by half-plane then cross product, no `atan2`), and **convex-polygon containment** in O(log n). Master the cross product and most planar tests fall out.

### 9.2 Convex hull algorithms
**Andrew's monotone chain** (sort by coordinate, two scans) and **Graham scan** (sort by angle around the lowest point) are the O(n log n) classics. **Gift wrapping / Jarvis march** is O(n·h) (output-sensitive, good when the hull size `h` is tiny). **QuickHull** is the geometric analog of quicksort. **Chan's algorithm** achieves the optimal **O(n log h)**.

### 9.3 Rotating calipers
With a convex hull in hand, "rotate" a pair of parallel support lines around it to solve, in **O(n)**: the **diameter** (farthest pair), the **width** (minimum over directions), the **minimum-area / minimum-perimeter enclosing rectangle**, and the **maximum distance between two convex polygons**. The hull plus calipers is a powerful one-two punch.

### 9.4 Sweep-line problems
Beyond closest pair and Bentley–Ottmann: **measure of union of rectangles** (sweep + segment tree on the y-coordinate), **skyline problem** (sweep building edges with a heap), **rectangle overlap detection**, and **nearest-point queries**. The pattern: events sorted by `x`, an active set keyed by `y`, processed in O(log n) each.

### 9.5 Spatial data structures
For repeated proximity queries, preprocess: a **k-d tree** (O(log n) average nearest-neighbor), a **uniform grid / spatial hashing** (O(1) average when points are evenly spread), an **R-tree** (for rectangles/regions), or a **Voronoi diagram / Delaunay triangulation** (the dual structures that answer nearest-neighbor and triangulation problems, built in O(n log n)).

### 9.6 Robustness and exact arithmetic
Floating point causes **wrong orientation signs** near-collinear, breaking hulls and intersections. Defenses: **integer/rational arithmetic** (Python's big ints are exact), **epsilon comparisons** when floats are forced, and **exact predicates** (adaptive-precision orientation). The single best habit: **keep coordinates integer and use squared distances**.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Turn / side / collinear | **cross-product orientation** |
| Polygon area | **shoelace** |
| Smallest enclosing polygon | **monotone chain** (O(n log n)), Chan's for O(n log h) |
| Farthest pair / min enclosing rectangle | hull + **rotating calipers** |
| Closest pair | **divide & conquer** (or grid / k-d tree) |
| All segment intersections | **Bentley–Ottmann** sweep |
| Repeated nearest-neighbor queries | **k-d tree** / grid / Voronoi |
| Exactness near-degenerate | **integer arithmetic** / exact predicates |

---

## 10. Connections

```
COMPUTATIONAL GEOMETRY (Topic 36) ── points/lines/shapes built on the cross product ──┐
   │                                                                                   │
   ├── orientation/area are exact via Math (37) integer arithmetic (no slopes/trig)    │
   │                                                                                   │
   ├── convex-hull scan = a Monotonic Stack (32): push once, pop non-CCW turns         │
   │                                                                                   │
   ├── closest pair = Divide & Conquer (27): T(n)=2T(n/2)+O(n) → O(n log n)            │
   │                                                                                   │
   ├── sweep line keeps an active set in a Balanced BST (13) / Heap (10), sorted by y   │
   │                                                                                   │
   └── proximity queries → k-d trees / grids (spatial Hashing, 05); sorting (27) first
```

**Mantra:** *Everything is the cross product. Use it (on integers) for turns, areas, and intersections — never slopes or angles. Compare squared distances. Build the convex hull for "outer boundary" questions, and sort-and-sweep (or divide and conquer) for "all pairs / nearest pair" — turning O(n²) into O(n log n). Always handle the degenerate cases.*

---

## 11. Mathematical Foundation

### 11.1 The cross product as signed area
For vectors `u = (uₓ, u_y)` and `v = (vₓ, v_y)`, the scalar **cross product** `u × v = uₓv_y − u_yvₓ` equals `|u||v| sin θ`, where `θ` is the angle from `u` to `v`. Geometrically it is the **signed area of the parallelogram** spanned by `u` and `v`; half of it is the signed area of the triangle. **Why the orientation test works:** placing `u = B − A` and `v = C − A`, the sign of `(B−A)×(C−A)` is the sign of `sin θ` where `θ` is the directed angle from `AB` to `AC` — **positive** when `C` is to the **left** of the directed line `A→B` (CCW), **negative** to the right, **zero** when collinear (`sin θ = 0`). No division and no transcendental function appear, so on integer inputs the sign is computed **exactly**.

### 11.2 The shoelace formula (Green's theorem, discretized)
For a simple polygon with vertices `(x₀,y₀), …, (x_{n−1},y_{n−1})` in order, the signed area is
`A = ½ Σᵢ (xᵢ y_{i+1} − x_{i+1} yᵢ)` (indices mod n).
**Why:** by the **trapezoid / triangle-fan decomposition**, the polygon's area is the sum of signed areas of triangles `(O, Pᵢ, P_{i+1})` from any origin `O`; choosing `O` at the origin, each triangle's signed area is `½(xᵢ y_{i+1} − x_{i+1} yᵢ)`, and the signed contributions of regions outside the polygon **cancel**. The sum is **positive iff the traversal is CCW** (a discrete form of Green's theorem / the divergence theorem in 2D). It is exact on integer coordinates because each term is an integer and the total is a half-integer.

### 11.3 Why the monotone-chain hull is correct and O(n log n)
After sorting by `(x, y)`, the **lower hull** is the maximal sequence of points making only **left (CCW) turns** from the leftmost to the rightmost point; the **upper hull** is the symmetric sequence on the way back. **Correctness:** any point that lies on the non-left side of a chain segment is **inside** the hull (a right turn means the previous point is "cut off"), so popping non-CCW turns leaves exactly the extreme points. **Complexity:** the sort is O(n log n); each point is **appended once** and **popped at most once** across both scans (a vertex removed from the hull never returns) — the **amortized O(1)** argument from the monotonic stack (Topic 32 §11.1) — so the scans are O(n) and the sort dominates. ∎

### 11.4 Closest pair: the packing bound (≤ 7 strip neighbors)
After recursively finding the minimum half-distance `d`, only points within horizontal distance `d` of the dividing line (the **strip**) can possibly form a closer pair across the divide. **Claim:** sorting the strip by `y`, each point needs to be compared with **at most 7** subsequent points. *Proof:* partition the `2d × d` region around any strip point into a grid of `d/2 × d/2` cells. Each cell can contain **at most one** point (two points in a `d/2 × d/2` cell would be within `d/2·√2 < d` of each other — contradicting that `d` is the minimum within each half). The relevant region (a `2d`-wide, `d`-tall band ahead in `y`) spans at most **8 such cells**, including the point's own — so at most **7 other** points. Hence the strip merge is **O(n)** per recursion level, giving `T(n) = 2T(n/2) + O(n) = O(n log n)` by the Master Theorem (Topic 27). ∎

### 11.5 Angular order without trigonometry
To sort points around a center `c` by angle, **avoid `atan2`** (float, slow): first split points by **half-plane** (e.g., is the point above/below `c`, with a tie-break), then within a half-plane compare two points `a, b` by the sign of `cross(c, a, b)` — **CCW means `a` precedes `b`**. This is a total order on directions, computed with **exact integer cross products**, and is the standard comparator inside Graham scan and angular-sweep algorithms.

---

## 12. Problem-Solving Framework

```
STEP 1 — WHAT GEOMETRIC QUESTION IS IT?
   turn / side / collinear        → cross-product orientation.
   area / enclosed region          → shoelace.
   segments cross?                 → orientation straddle + on-segment.
   point inside polygon?           → ray casting / winding (convex → binary search).
   outer boundary / smallest shape → convex hull (monotone chain).
   closest / farthest / all pairs  → divide & conquer / sweep / hull + calipers.

STEP 2 — STAY EXACT
   keep coordinates INTEGER; use cross products (no slopes); compare SQUARED distances.
   if floats are forced, define an EPS and compare |value| < EPS.

STEP 3 — PICK THE ALGORITHM & STRUCTURE
   hull: sort + monotone chain. closest pair: sort by x + recurse + strip.
   intersections: sweep line + balanced BST active set keyed by y.

STEP 4 — HANDLE DEGENERATE CASES EXPLICITLY
   < 3 points, all collinear, duplicates, vertical/horizontal, point on edge,
   self-intersecting polygon. These are where geometry code fails.

STEP 5 — VERIFY COMPLEXITY
   hull / closest pair / sweep = O(n log n); brute force = O(n²).
   confirm the strip check is O(n) and the sort dominates.
```

---

## 13. Practice Problems

### Easy
1. **Check If It Is a Straight Line.** *Why here:* the orientation primitive. *Key insight:* every point is collinear with the first two (`cross == 0`).
2. **Valid Boomerang.** *Why here:* non-degenerate triangle. *Key insight:* three points form a triangle iff orientation ≠ 0.
3. **Area of a Polygon (shoelace).** *Why here:* the area workhorse. *Key insight:* signed sum, then halve and take absolute value.
4. **Minimum Time to Visit All Points (Chebyshev).** *Why here:* grid geometry warm-up. *Key insight:* diagonal moves → `max(|dx|, |dy|)` per step.

### Medium
5. **Erect the Fence (Convex Hull).** *Why here:* the canonical hull problem. *Key insight:* monotone chain; decide whether to keep collinear edge points.
6. **Max Points on a Line.** *Why here:* collinearity at scale. *Key insight:* cross product (not slopes) to group collinear points; handle duplicates.
7. **K Closest Points to Origin.** *Why here:* distance comparison + selection. *Key insight:* heap / quickselect on **squared** distance (Topic 10).
8. **Minimum Area Rectangle.** *Why here:* pairing points / diagonal detection. *Key insight:* hash point set; for each diagonal pair, check the other two corners.
9. **Largest Triangle Area.** *Why here:* enumerate over hull points. *Key insight:* the maximum-area triangle has vertices on the convex hull.

### Hard
10. **Closest Pair of Points.** *Why here:* divide-and-conquer sweep. *Key insight:* recurse by `x`, then a linear strip merge (≤ 7 neighbors by `y`).
11. **The Skyline Problem.** *Why here:* sweep line + heap. *Key insight:* process building edges left-to-right; the current max height changes the outline.
12. **Rectangle Area II / Union of Rectangles.** *Why here:* sweep + segment tree. *Key insight:* sweep `x`-events, maintain covered `y`-length with a segment tree (Topic 15).
13. **Minimum Area Rectangle II (rotated) / Convex Polygon Diameter.** *Why here:* hull + rotating calipers. *Key insight:* rotate support lines around the hull in O(n).
14. **Number of Segment Intersections (Bentley–Ottmann).** *Why here:* the flagship sweep. *Key insight:* only **adjacent** active segments can intersect; report in O((n+k) log n).

**Difficulty progression:** Easy = the cross-product/shoelace primitives and grid geometry → Medium = convex hull, collinearity at scale, distance selection, and corner/diagonal enumeration → Hard = divide-and-conquer closest pair, sweep-line skyline/union, and hull-plus-calipers extremal problems.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **Everything reduces to the cross product** `(B−A)×(C−A)`: `>0` CCW, `<0` CW, `=0` collinear — **exact on integers, no slopes**.
- **Shoelace:** polygon area `= ½|Σ(xᵢy_{i+1} − x_{i+1}yᵢ)|`; signed `>0` ⇒ CCW.
- **Convex hull:** sort + monotone chain (pop non-CCW turns) → **O(n log n)**.
- **Closest pair:** divide by `x`, recurse, **linear strip** merge → **O(n log n)**.
- **Compare squared distances**; handle degenerate cases (collinear, duplicate, vertical).

### ⏳ 5-Minute Revision
- **Primitives:** `dot` (angle/projection), `cross` (orientation/signed area). Orientation sign = which side of `AB` is `C`.
- **Segment intersection:** opposite orientations on both straddle tests; plus **on-segment** checks for collinear touch.
- **Point in polygon:** ray casting with the half-open rule `(yi>y)!=(yj>y)`; odd crossings ⇒ inside; convex → O(log n) binary search.
- **Convex hull (monotone chain):** sort by `(x,y)`, build lower then upper, pop while `cross ≤ 0` (use `< 0` to keep collinear), drop shared endpoints; scan is amortized O(n).
- **Closest pair:** `T(n)=2T(n/2)+O(n)` → O(n log n); strip merge O(n) by the **packing bound** (≤ 7 neighbors by `y`).
- **Hull + rotating calipers:** O(n) diameter, width, min enclosing rectangle.
- **Sweep line:** events by `x`, active set keyed by `y` in a balanced BST/heap; closest pair, skyline, segment intersections, rectangle union.
- **Robustness:** integer arithmetic, squared distances, exact predicates / epsilon.
- **Traps:** slopes (division/∞/float), `sqrt` comparisons, collinear convention, vertex double-count, non-simple polygons.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Turn / side / collinear | **cross-product** sign (integers, no slopes). |
| Polygon area | **shoelace** (signed `>0` ⇒ CCW). |
| Do segments cross | **orientation straddle** + on-segment. |
| Point inside polygon | **ray casting** (odd ⇒ inside); convex → O(log n). |
| Smallest enclosing polygon | **monotone chain** convex hull (O(n log n)). |
| Farthest pair / min rectangle | hull + **rotating calipers**. |
| Closest pair | **divide & conquer** + strip (O(n log n)). |
| All intersections | **Bentley–Ottmann** sweep. |
| Distances | compare **squared** values (no `sqrt`). |
| Precision worries | **integer arithmetic** / epsilon / exact predicates. |

**Golden rules:**
1. **The cross product is everything** — turns, areas, intersections, angular order — and it's **exact on integers** (never use slopes or angles).
2. **Compare squared distances** to avoid `sqrt` and floating-point error.
3. **Convex hull** (monotone chain) is the tool for "outer boundary / smallest enclosing" — O(n log n), scan amortized O(n).
4. **Sort and sweep** (or divide and conquer) turns "all pairs / nearest pair / intersections" from O(n²) into **O(n log n)**.
5. **Handle degenerate cases explicitly** (collinear, duplicate, vertical, on-edge) — that's where geometry code breaks.

---

*End of Topic 36 — Computational Geometry. Type `CONTINUE` for Topic 37 — Mathematical Algorithms: GCD/LCM and the extended Euclidean algorithm, modular arithmetic and fast modular exponentiation, modular inverses, the Sieve of Eratosthenes and prime factorization, and combinatorics (nCr mod p) — the number-theory capstone of the handbook.*
