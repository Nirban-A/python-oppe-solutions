# S2Q1 · Pair Sum Closest to Target

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `pair_sum_closest(nums: list, target: int)`

    **Core idea:** Generate every pair, rank each by `(distance to target, sum)`, and take the minimum. Return it as a sorted tuple.

    ```python
    from itertools import combinations

    def pair_sum_closest(nums, target):
        if len(nums) < 2:
            return None
        pairs = (tuple(sorted(p)) for p in combinations(nums, 2))
        return min(pairs, key=lambda p: (abs(sum(p) - target), sum(p), p))
    ```

    **Key rules:**
    - Fewer than 2 numbers → `None`
    - Primary key: `abs(sum - target)` (closest wins)
    - Tiebreak: smaller `sum` wins
    - Pair is returned as a sorted tuple
    - Pairs are formed from two different positions, so `[3, 3]` can give `(3, 3)`

---

## Problem Statement

!!! note "Problem"
    Write a function `pair_sum_closest(nums, target)` that returns the pair of numbers from `nums` whose sum is closest to `target`.

    - Return the pair as a sorted tuple
    - If several pairs are equally close, return the pair with the smaller sum
    - Return `None` if `nums` has fewer than 2 numbers

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>pair_sum_closest([1, 2, 3, 4], 7)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>(3, 4)</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>pair_sum_closest([1, 5, 10], 8)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>(1, 5)</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>pair_sum_closest([2], 4)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>None</code></pre>
</div>
</div>

---

## Understanding the problem

Trace `[1, 5, 10]` with `target = 8`:

| Pair | Sum | Distance `abs(sum - 8)` |
|------|-----|-------------------------|
| `(1, 5)` | 6 | 2 ← closest |
| `(1, 10)` | 11 | 3 |
| `(5, 10)` | 15 | 7 |

The closest pair is `(1, 5)`.

**A tie on distance** (target `5`, pairs with sums 4 and 6, both distance 1):

| Pair | Sum | Distance | Rank key `(distance, sum)` |
|------|-----|----------|----------------------------|
| `(1, 3)` | 4 | 1 | `(1, 4)` ← wins |
| `(1, 5)` | 6 | 1 | `(1, 6)` |

The rule "smaller sum wins" is exactly the second element of the key, so comparing tuples handles it.

!!! insight "Rank with a tuple key"
    Python compares tuples element by element, so `key=lambda p: (abs(sum(p) - target), sum(p))` means "closest first, and among equally close, the smaller sum". Two rules become one `min()` call with no `if` chain.

!!! warning "A case the statement does not cover"
    Two different pairs can have the same sum and so the same distance, for example `(1, 4)` and `(2, 3)` with target `5`. The problem only says to prefer the smaller sum, which does not separate them. Without a further rule, the answer would depend on the order of `nums`. The solutions here add the pair itself as a last tiebreak, so the lexicographically smaller sorted pair wins (`(1, 4)`), and the result no longer depends on input order. If the real exam gives an example for this case, follow it.

---

## Solution approaches

=== "Explanatory"

    ```python
    def pair_sum_closest(nums: list, target: int):
        if len(nums) < 2:
            return None

        best_key = None
        best_pair = None
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):      # j > i: two different positions
                pair = tuple(sorted((nums[i], nums[j])))
                s = nums[i] + nums[j]
                key = (abs(s - target), s, pair)   # closest, then smaller sum, then pair
                if best_key is None or key < best_key:
                    best_key, best_pair = key, pair
        return best_pair
    ```

=== "Pythonic"

    ```python
    from itertools import combinations

    def pair_sum_closest(nums: list, target: int):
        if len(nums) < 2:
            return None
        pairs = (tuple(sorted(p)) for p in combinations(nums, 2))
        return min(pairs, key=lambda p: (abs(sum(p) - target), sum(p), p))
    ```

=== "Using lambda"

    ```python
    from itertools import combinations

    pair_sum_closest = lambda nums, target: None if len(nums) < 2 else min(
        (tuple(sorted(p)) for p in combinations(nums, 2)),
        key=lambda p: (abs(sum(p) - target), sum(p), p)
    )
    ```

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Tuple keys encode priority rules</h4>
<p>A <code>key</code> that returns a tuple ranks by the first element, then breaks ties with the second, and so on. "Closest, then smaller sum" becomes <code>(abs(sum - target), sum)</code>, and <code>min()</code> does the rest.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4><code>itertools.combinations(nums, 2)</code></h4>
<p>It yields every pair of two different positions exactly once, which is the nested <code>for j in range(i + 1, n)</code> loop in one call. Equal values at different positions still pair, so <code>[3, 3]</code> works.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Guard small inputs first</h4>
<p><code>min()</code> raises <code>ValueError</code> on an empty sequence. With fewer than 2 numbers there are no pairs at all, so return <code>None</code> before building them.</p>
</div>

</div>
