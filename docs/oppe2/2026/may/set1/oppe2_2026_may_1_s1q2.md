# S1Q2 · Rainfall Alert

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `rainfall_alert(rainfall: list) -> str`

    **Core idea:** Four rules checked in order. Use `any()` for the flood check and `all()` for the dry check.

    ```python
    def rainfall_alert(rainfall):
        if not rainfall:
            return "No Rainfall Data"
        if any(r > 200 for r in rainfall):
            return "Flood Alert"
        if all(r == 0 for r in rainfall):
            return "Dry Week"
        return "Normal Rainfall"
    ```

    **Key rules (in order):**
    - Empty list → `"No Rainfall Data"`
    - Any value `> 200` → `"Flood Alert"`
    - Every value `== 0` → `"Dry Week"`
    - Otherwise → `"Normal Rainfall"`

---

## Problem Statement

!!! note "Problem"
    Write a function `rainfall_alert(rainfall)` where `rainfall` is a list of rainfall values in mm (int or float, never negative). Check the rules in order and return the matching condition.

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>rainfall_alert([10, 25, 40])</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>'Normal Rainfall'</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>rainfall_alert([0, 0, 0])</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>'Dry Week'</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>rainfall_alert([50, 220, 30])</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>'Flood Alert'</code></pre>
</div>
</div>

---

## Understanding the problem

| Input | Empty? | Any > 200? | All == 0? | Result |
|-------|--------|-----------|-----------|--------|
| `[]` | ✅ | -- | -- | `"No Rainfall Data"` |
| `[50, 220, 30]` | no | ✅ (220) | -- | `"Flood Alert"` |
| `[0, 0, 0]` | no | no | ✅ | `"Dry Week"` |
| `[10, 25, 40]` | no | no | no | `"Normal Rainfall"` |
| `[200, 10]` | no | no (200 is not above 200) | no | `"Normal Rainfall"` |

!!! insight "The empty-list check must come first"
    `all(r == 0 for r in [])` returns `True` for an empty list (vacuous truth: there is no element that breaks the condition). If the "Dry Week" check ran before the empty check, `rainfall_alert([])` would wrongly return `"Dry Week"`. The problem lists the empty check first for exactly this reason.

!!! insight "Boundary: above 200, not 200 or above"
    The flood condition is strictly `> 200`. A reading of exactly `200` does not trigger the alert.

---

## Solution approaches

=== "Explanatory"

    ```python
    def rainfall_alert(rainfall: list) -> str:
        # Rule 1: no data at all
        if len(rainfall) == 0:
            return "No Rainfall Data"

        # Rule 2: any single reading above 200 mm
        for r in rainfall:
            if r > 200:
                return "Flood Alert"

        # Rule 3: every reading is zero
        all_zero = True
        for r in rainfall:
            if r != 0:
                all_zero = False
        if all_zero:
            return "Dry Week"

        # Rule 4: everything else
        return "Normal Rainfall"
    ```

=== "Pythonic"

    ```python
    def rainfall_alert(rainfall: list) -> str:
        if not rainfall:
            return "No Rainfall Data"
        if any(r > 200 for r in rainfall):
            return "Flood Alert"
        if all(r == 0 for r in rainfall):
            return "Dry Week"
        return "Normal Rainfall"
    ```

=== "Using lambda"

    ```python
    rainfall_alert = lambda rainfall: (
        "No Rainfall Data" if not rainfall else
        "Flood Alert"      if max(rainfall) > 200 else
        "Dry Week"         if max(rainfall) == 0 else
        "Normal Rainfall"
    )
    ```

    Since values are never negative, `max(rainfall) == 0` is equivalent to "all values are 0".

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4><code>any()</code> and <code>all()</code> for collection checks</h4>
<p><code>any(cond for x in L)</code> is <code>True</code> if at least one element satisfies the condition; <code>all(...)</code> needs every element to. Both short-circuit, so they stop as soon as the answer is known.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4><code>all()</code> on an empty list is <code>True</code></h4>
<p>With no elements, nothing can violate the condition, so <code>all([])</code> is vacuously <code>True</code> (and <code>any([])</code> is <code>False</code>). Always handle the empty case before using <code>all()</code>.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Truthiness: <code>if not lst</code></h4>
<p>An empty list is falsy, so <code>if not rainfall</code> is the idiomatic empty check. It is shorter than <code>len(rainfall) == 0</code> and works for any container.</p>
</div>

</div>
