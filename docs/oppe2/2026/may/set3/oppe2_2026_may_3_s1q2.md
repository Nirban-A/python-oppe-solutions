# S1Q2 · Repeat First Half of a Tuple

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type (no input, no print, just return)

    **Core idea:** The first half has `(len(t) + 1) // 2` elements (the middle element goes in for odd lengths). Slice it and add it to the end of the tuple.

    ```python
    def repeat_first_half(t: tuple) -> tuple:
        half = (len(t) + 1) // 2
        return t + t[:half]
    ```

    **Key rules:**
    - Tuples are immutable: build a **new** tuple with `+`
    - Even length `n`: first half is `n // 2` elements. Odd length: `n // 2 + 1`, both written as `(n + 1) // 2`
    - Slicing a tuple gives a tuple, and `tuple + tuple` gives a tuple
    - Works for elements of any type

---

## Problem Statement

!!! note "Problem"
    Write `repeat_first_half(t)` that returns a new tuple: the original tuple followed by its first half. If the length is odd, the middle element belongs to the first half. `t` has at least two elements, of any type.

**Examples:**

```python
>>> repeat_first_half((1, 2, 3, 4, 5))
(1, 2, 3, 4, 5, 1, 2, 3)

>>> repeat_first_half((10, 20, 30, 40))
(10, 20, 30, 40, 10, 20)

>>> repeat_first_half(('a', 'b', 'c', 'd', 'e', 'f'))
('a', 'b', 'c', 'd', 'e', 'f', 'a', 'b', 'c')

>>> repeat_first_half((1, 2, 3))
(1, 2, 3, 1, 2)
```

---

## Understanding the problem

| Tuple | Length | First half size | First half | Result |
|-------|--------|-----------------|------------|--------|
| `(1, 2, 3, 4, 5)` | 5 | 3 | `(1, 2, 3)` | `(1, 2, 3, 4, 5, 1, 2, 3)` |
| `(10, 20, 30, 40)` | 4 | 2 | `(10, 20)` | `(10, 20, 30, 40, 10, 20)` |
| `(1, 2, 3)` | 3 | 2 | `(1, 2)` | `(1, 2, 3, 1, 2)` |
| `(1, 2)` | 2 | 1 | `(1,)` | `(1, 2, 1)` |

!!! insight "One formula for both parities"
    Floor division `n // 2` gives the right size for even lengths but is one too small for odd ones. Rounding **up** fixes this, and `(n + 1) // 2` is the standard way: `(5 + 1) // 2 = 3`, `(4 + 1) // 2 = 2`.

!!! warning "Immutable, and mind the types"
    - `t.append(...)` or `t[len(t):] = ...` do not exist for tuples. Use `t + t[:half]`
    - You can only add a tuple to a tuple. `t + t[0]` or `t + [1, 2]` raises a `TypeError`, so keep the slice (not a single element or a list)

---

## Solution approaches

=== "Explanatory"

    ```python
    def repeat_first_half(t: tuple) -> tuple:
        half = (len(t) + 1) // 2   # rounds up, so the middle element is included
        first = t[:half]           # first half as a tuple
        return t + first           # new tuple: original, then first half
    ```

=== "Pythonic"

    ```python
    def repeat_first_half(t: tuple) -> tuple:
        return t + t[:(len(t) + 1) // 2]
    ```

=== "Using lambda"

    ```python
    repeat_first_half = lambda t: t + tuple(map(lambda i: t[i], range((len(t) + 1) // 2)))
    ```

    `range((len(t) + 1) // 2)` gives the first-half indexes, `map` looks up each element, and `tuple` makes it a tuple again.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Round up with (n + 1) // 2</h4>
<p>When the middle element belongs to the first half, the half size is the length divided by 2, rounded up. Add 1 before the floor division.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Tuples: slice and concatenate</h4>
<p>You cannot change a tuple, but <code>t[:k]</code> and <code>t + other</code> both return new tuples. Both operands of <code>+</code> must be tuples.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Type-agnostic by default</h4>
<p>Slicing and concatenation never look at the elements, so the same code works for numbers, strings, or mixed contents.</p>
</div>

</div>
