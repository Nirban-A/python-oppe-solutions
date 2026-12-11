# S1Q1 · Bike Ride Eligibility

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `ride_eligibility(age, has_license, helmet) -> str`

    **Core idea:** Three conditions checked in strict priority order -- each is an early return.

    ```python
    def ride_eligibility(age, has_license, helmet):
        if age < 18:        return "Underage"
        if not has_license: return "License Required"
        if not helmet:      return "Helmet Required"
        return "Ride Allowed"
    ```

    **Key rules (in order):**
    - Age < 18 → `"Underage"`
    - No license → `"License Required"`
    - No helmet → `"Helmet Required"`
    - All pass → `"Ride Allowed"`

---

## Problem Statement

!!! note "Problem"
    Write a function `ride_eligibility(age, has_license, helmet)` that checks three eligibility conditions in order and returns the result of the first failing condition, or `"Ride Allowed"` if all pass.

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>ride_eligibility(20, True, True)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>'Ride Allowed'</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>ride_eligibility(16, True, True)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>'Underage'</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>ride_eligibility(22, False, True)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>'License Required'</code></pre>
</div>
</div>

---

## Understanding the problem

The three conditions form a priority chain -- each is only checked if the previous one passed:

```
age >= 18?  ──No──▶  "Underage"
    │
   Yes
    │
has_license?  ──No──▶  "License Required"
    │
   Yes
    │
helmet?  ──No──▶  "Helmet Required"
    │
   Yes
    │
"Ride Allowed"
```

!!! insight "Order decides the output for multiple failures"
    A 16-year-old without a license and no helmet still gets `"Underage"` -- the age check fires first. The problem statement explicitly says "checked in order", so the code must reflect that exact sequence.

**Tracing all combinations that differ from "Ride Allowed":**

| Age | License | Helmet | First failing check | Result |
|-----|---------|--------|---------------------|--------|
| 16 | True | True | age < 18 | `"Underage"` |
| 17 | False | False | age < 18 | `"Underage"` |
| 22 | False | True | not has_license | `"License Required"` |
| 25 | True | False | not helmet | `"Helmet Required"` |
| 18 | True | True | (none) | `"Ride Allowed"` |

---

## Solution approaches

=== "Explanatory"

    ```python
    def ride_eligibility(age: int, has_license: bool, helmet: bool) -> str:
        # Rule 1: must be at least 18
        if age < 18:
            return "Underage"

        # Rule 2: must have a license
        if not has_license:
            return "License Required"

        # Rule 3: must wear a helmet
        if not helmet:
            return "Helmet Required"

        # All checks passed
        return "Ride Allowed"
    ```

=== "Pythonic"

    ```python
    def ride_eligibility(age: int, has_license: bool, helmet: bool) -> str:
        checks = [
            (age < 18,        "Underage"),
            (not has_license, "License Required"),
            (not helmet,      "Helmet Required"),
        ]
        for condition, message in checks:
            if condition:
                return message
        return "Ride Allowed"
    ```

=== "Using lambda"

    ```python
    def ride_eligibility(age: int, has_license: bool, helmet: bool) -> str:
        rules = [
            (lambda a, l, h: a < 18,    "Underage"),
            (lambda a, l, h: not l,     "License Required"),
            (lambda a, l, h: not h,     "Helmet Required"),
        ]
        for condition, message in rules:
            if condition(age, has_license, helmet):
                return message
        return "Ride Allowed"
    ```

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Early returns enforce strict priority</h4>
<p>Returning immediately on the first failing condition means later checks never run. This matches the "checked in order" requirement exactly and avoids nested <code>if/elif/else</code> trees.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4><code>not bool_var</code> for negative boolean checks</h4>
<p><code>if not has_license</code> reads naturally as "if the person does not have a license". Prefer this over <code>if has_license == False</code> -- it's more idiomatic and less error-prone.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>List of (condition, result) pairs for rule tables</h4>
<p>The Pythonic approach stores each rule as a tuple, then iterates until a match is found. Adding or reordering rules is a one-line change in the list -- no restructuring of the conditional logic needed.</p>
</div>

</div>
