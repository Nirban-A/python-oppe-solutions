# S1Q3 · Square the Last Three Numbers in a List

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `square_last_three(l)` (modifies `l` in place, returns nothing)

    **Core idea:** If the list has at least 3 elements, replace its last three with their squares using slice assignment.

    ```python
    def square_last_three(l):
        if len(l) >= 3:
            l[-3:] = [x * x for x in l[-3:]]
    ```

    **Key rules:**
    - Modify the **same list object**; do not build and return a new one
    - Guard with `len(l) >= 3`, because `l[-3:]` on a short list returns the whole list
    - Slice assignment `l[-3:] = ...` writes back into the original list
    - Fewer than three elements: leave the list untouched

---

## Problem Statement

!!! note "Problem"
    Write `square_last_three(l)` that squares the last three numbers of the list `l`. The list must be modified **in place**. If `l` has fewer than three elements, do not modify it.

!!! note "Evaluation"
    This question is graded by an evaluation script, not by the visible test cases. The visible cases are illustrative only, so the solution must be correct for every valid input.

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Before</span>
<pre><code>l = [1, 2, 3, 4, 5]</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">After the call</span>
<pre><code>[1, 2, 9, 16, 25]</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Before</span>
<pre><code>l = [10, 20, 30, 40]</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">After the call</span>
<pre><code>[10, 400, 900, 1600]</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Before</span>
<pre><code>l = [5, 1, 2]</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">After the call</span>
<pre><code>[25, 1, 4]</code></pre>
</div>
</div>

---

## Understanding the problem

For `l = [1, 2, 3, 4, 5]` the last three positions are indexes `2, 3, 4`, which hold `3, 4, 5`:

| Index | 0 | 1 | 2 | 3 | 4 |
|-------|---|---|---|---|---|
| Before | 1 | 2 | 3 | 4 | 5 |
| In last three? | no | no | ✅ | ✅ | ✅ |
| After | 1 | 2 | 9 | 16 | 25 |

Lists with fewer than three elements stay exactly as they are:

| `l` | After the call |
|-----|----------------|
| `[]` | `[]` |
| `[4]` | `[4]` |
| `[4, 5]` | `[4, 5]` |

!!! warning "Why the length guard is needed"
    Slicing never raises an error, so `[4, 5][-3:]` is just `[4, 5]`, the whole list. Without a guard, the code would square both elements and turn `[4, 5]` into `[16, 25]`, which breaks the "do not modify" rule. Always check `len(l) >= 3` first.

!!! warning "In place means the caller's list must change"
    The statement says the list is modified in place, so the **same list object** has to change. This version does nothing useful:

    ```python
    def square_last_three(l):
        l = l[:-3] + [x * x for x in l[-3:]]   # builds a NEW list and rebinds the local name
    ```

    The assignment only rebinds the local variable `l`; the caller's list is untouched. Writing through the slice (`l[-3:] = ...`) or through an index (`l[i] = ...`) changes the original object.

!!! insight "No return statement is needed"
    An in-place function changes its argument and returns `None`, like `list.sort()` or `list.append()`. The evaluation script will inspect the list itself after the call.

---

## Solution approaches

=== "Explanatory"

    ```python
    def square_last_three(l):
        if len(l) < 3:
            return                          # too short, leave it alone
        for i in range(len(l) - 3, len(l)): # indexes of the last three elements
            l[i] = l[i] ** 2                # write back into the same list
    ```

=== "Pythonic"

    ```python
    def square_last_three(l):
        if len(l) >= 3:
            l[-3:] = [x * x for x in l[-3:]]
    ```

    The right side builds the three squares, and slice assignment writes them over the last three positions of the original list.

=== "Using lambda"

    ```python
    def square_last_three(l):
        if len(l) >= 3:
            l[-3:] = map(lambda x: x * x, l[-3:])
    ```

    Slice assignment accepts any iterable, so the `map` object can be assigned directly with no `list()` call.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Slice assignment edits in place</h4>
<p><code>l[-3:] = [...]</code> replaces those positions inside the existing list object. This is how you modify a list in place while using a comprehension, since a bare <code>l = ...</code> would only rebind the name.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Slices are forgiving, so guard the length</h4>
<p>A slice on a short list quietly returns what exists instead of failing. That makes the <code>len(l) >= 3</code> check your responsibility: without it, short lists get modified when they should not.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Know the in-place contract</h4>
<p>"Modify in place" means change the argument and return <code>None</code>. If a problem asks for a new list instead, it will say "return". Reading that one phrase correctly decides whether the solution works.</p>
</div>

</div>
