# S1Q3 · Absolute Difference Between Sum and Sum of Squares

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type (evaluated by a script, so it must be correct for **all** valid inputs)

    **Core idea:** Compute the sum `a + b` and the sum of squares `a*a + b*b`, subtract, and take `abs()` of the result.

    ```python
    def abs_diff_between_sum_and_sum_of_squares(a, b):
        return abs((a + b) - (a * a + b * b))
    ```

    **Key rules:**
    - Sum of squares is `a**2 + b**2`, **not** `(a + b)**2`
    - The sum of the numbers uses `a + b`, with the sign kept (negative inputs give a negative sum)
    - `abs()` goes around the whole difference, after subtracting
    - Return the value, do not print it

---

## Problem Statement

!!! note "Problem"
    Write `abs_diff_between_sum_and_sum_of_squares(a, b)` that takes two integers and returns the absolute difference between their sum and the sum of their squares. The solution is judged by an evaluation script, so the shown test cases are only illustrations.

**Example:** `a = 2`, `b = 3`: sum is `5`, sum of squares is `4 + 9 = 13`, so the answer is `|5 - 13| = 8`.

| `a` | `b` | Output |
|-----|-----|--------|
| 1 | 2 | 2 |
| -1 | 2 | 4 |
| 2 | 3 | 8 |
| 0 | 5 | 20 |
| -3 | -4 | 32 |
| 5 | 5 | 40 |

---

## Understanding the problem

Trace a few rows of the table:

| `a`, `b` | Sum `a + b` | Sum of squares | Difference | `abs` |
|----------|-------------|----------------|------------|-------|
| 1, 2 | 3 | 1 + 4 = 5 | 3 - 5 = -2 | **2** |
| -1, 2 | 1 | 1 + 4 = 5 | 1 - 5 = -4 | **4** |
| -3, -4 | -7 | 9 + 16 = 25 | -7 - 25 = -32 | **32** |
| 5, 5 | 10 | 25 + 25 = 50 | 10 - 50 = -40 | **40** |

!!! insight "Why abs is needed"
    For most inputs the sum of squares is the larger value, so the plain difference comes out negative (`-2`, `-4`, ...). `abs()` makes it positive. The order of subtraction therefore does not matter once `abs()` is applied.

!!! warning "Negative inputs and squares"
    A square is never negative, so `(-3)**2 = 9`. In `-3**2` Python reads the minus as applying **after** the power and gives `-9`, but here `a` is a variable holding `-3`, so `a**2` and `a * a` are safe. Keep the minus sign inside the variable, not in a hand-written literal.

!!! insight "The function is symmetric"
    Swapping `a` and `b` changes neither the sum nor the sum of squares, so the result is the same. Because the grader uses a script, this is a quick check: `f(a, b) == f(b, a)` must always hold.

---

## Solution approaches

=== "Explanatory"

    ```python
    def abs_diff_between_sum_and_sum_of_squares(a, b):
        total = a + b                  # sum of the numbers
        squares = a * a + b * b        # sum of their squares
        return abs(total - squares)    # absolute difference
    ```

=== "Pythonic"

    ```python
    def abs_diff_between_sum_and_sum_of_squares(a, b):
        return abs((a + b) - (a**2 + b**2))
    ```

=== "Using lambda"

    ```python
    abs_diff_between_sum_and_sum_of_squares = lambda a, b: abs(
        sum((a, b)) - sum(map(lambda x: x * x, (a, b)))
    )
    ```

    `sum((a, b))` adds the pair, and `map(lambda x: x * x, (a, b))` squares each number before the second `sum`.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Read the definition twice</h4>
<p>"Sum of squares" (<code>a² + b²</code>) and "square of the sum" (<code>(a + b)²</code>) are different quantities. Translate the wording into an expression before typing.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>abs() wraps the whole difference</h4>
<p>Compute the signed difference first, then take <code>abs()</code> of it. Applying it to each part separately would change the answer for negative inputs.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Test beyond the samples</h4>
<p>When a script grades you, try negatives, zeros, equal values and swapped arguments yourself. A symmetric function must return the same result both ways.</p>
</div>

</div>
