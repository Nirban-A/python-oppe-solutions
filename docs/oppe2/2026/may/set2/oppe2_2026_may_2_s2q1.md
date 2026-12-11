# S2Q1 · Sum of Inner Lists

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `sum_of_inner_lists(lst: list) -> int`

    **Core idea:** Walk the outer list, keep only the items that are lists, and add up everything inside them.

    ```python
    def sum_of_inner_lists(lst):
        return sum(sum(item) for item in lst if isinstance(item, list))
    ```

    **Key rules:**
    - `isinstance(item, list)` tells an inner list from an outer-level integer
    - Outer-level integers are ignored completely
    - No inner lists (or an empty `lst`) gives `0`
    - Inner lists hold plain integers, so one level of looping is enough

---

## Problem Statement

!!! note "Problem"
    Write `sum_of_inner_lists(lst)` where `lst` contains integers and/or lists of integers. Return the sum of the elements that sit **inside inner lists**, and ignore every integer at the outer level.

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>sum_of_inner_lists([1, [2, 3], 4, [5]])</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>10</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>sum_of_inner_lists([[1, 2], 3, [4, 5, 6]])</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>18</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>sum_of_inner_lists([1, 2, 3])</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>0</code></pre>
</div>
</div>

---

## Understanding the problem

Trace `[1, [2, 3], 4, [5]]`:

| Item | A list? | Contribution | Running total |
|------|---------|--------------|---------------|
| `1` | no, ignored | 0 | 0 |
| `[2, 3]` | ✅ | `2 + 3 = 5` | 5 |
| `4` | no, ignored | 0 | 5 |
| `[5]` | ✅ | `5` | 10 |

Result: `10`.

!!! insight "You need a type test"
    The outer list mixes two kinds of items, so the code has to decide which is which. `isinstance(item, list)` is `True` for `[2, 3]` and `False` for `4`. Calling `sum(lst)` directly would not work at all: it raises `TypeError: unsupported operand type(s) for +: 'int' and 'list'` as soon as it tries to add an integer and a list.

!!! insight "Empty cases come out right without extra code"
    `sum([])` is `0`, so an empty `lst`, a list with no inner lists, and empty inner lists like `[[], [], 5]` all give `0` automatically.

---

## Solution approaches

=== "Explanatory"

    ```python
    def sum_of_inner_lists(lst: list) -> int:
        total = 0
        for item in lst:
            if isinstance(item, list):   # only inner lists count
                for x in item:
                    total += x           # add each element inside it
        return total
    ```

=== "Pythonic"

    ```python
    def sum_of_inner_lists(lst: list) -> int:
        return sum(sum(item) for item in lst if isinstance(item, list))
    ```

    The inner `sum(item)` adds up one inner list, and the outer `sum(...)` adds those subtotals together.

=== "Using lambda"

    ```python
    sum_of_inner_lists = lambda lst: sum(map(sum, filter(lambda item: isinstance(item, list), lst)))
    ```

    `filter` keeps only the inner lists, `map(sum, ...)` turns each into its subtotal, and the outer `sum` adds the subtotals.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4><code>isinstance()</code> to branch on type</h4>
<p>When a list can hold different kinds of items, <code>isinstance(item, list)</code> separates them cleanly. It is the standard check for "is this an int or a list?" in nested-data questions.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>A sum of sums</h4>
<p>Summing a list of lists is just <code>sum(sum(inner) for inner in ...)</code>: subtotal per inner list, then a grand total. Each <code>sum</code> only ever sees one kind of item, so it never hits a type error.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Match the nesting depth in the statement</h4>
<p>The problem says inner lists contain integers, so one loop level is enough. Recursion would only be needed if lists could be nested inside lists, which is a different problem.</p>
</div>

</div>
