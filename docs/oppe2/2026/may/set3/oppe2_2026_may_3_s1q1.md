# S1Q1 · Outer Pair Code

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type (no input, no print, just return)

    **Core idea:** Split the 3-digit number into its digits, build the two-digit number from the first and last digit, and test divisibility by the middle digit.

    ```python
    def outer_pair_code(n: int) -> bool:
        a = n // 100
        b = (n // 10) % 10
        c = n % 10
        return (a * 10 + c) % b == 0
    ```

    **Key rules:**
    - First digit: `n // 100`, middle digit: `(n // 10) % 10`, last digit: `n % 10`
    - Two-digit number = `first * 10 + last`
    - Divisible means `% middle == 0`
    - The middle digit is never `0`, so there is no division by zero

---

## Problem Statement

!!! note "Problem"
    Write `outer_pair_code(n)` for a 3-digit integer `n`. Form a two-digit number from the first digit (tens place) and the last digit (ones place) of `n`. Return `True` if this number is divisible by the middle digit, otherwise `False`. The middle digit is never `0`.

**Examples:**

```python
>>> outer_pair_code(624)
True    # 64 is divisible by 2

>>> outer_pair_code(135)
True    # 15 is divisible by 3

>>> outer_pair_code(842)
False   # 82 is not divisible by 4

>>> outer_pair_code(473)
False   # 43 is not divisible by 7
```

---

## Understanding the problem

| `n` | First | Middle | Last | Two-digit number | Divisible? |
|-----|-------|--------|------|------------------|------------|
| 624 | 6 | 2 | 4 | 64 | 64 % 2 = 0, `True` |
| 135 | 1 | 3 | 5 | 15 | 15 % 3 = 0, `True` |
| 842 | 8 | 4 | 2 | 82 | 82 % 4 = 2, `False` |
| 473 | 4 | 7 | 3 | 43 | 43 % 7 = 1, `False` |

!!! insight "Digit extraction with // and %"
    - `n // 100` drops the last two digits, leaving the first digit (`624 // 100 = 6`)
    - `(n // 10) % 10` drops the last digit, then keeps the new last digit, which is the middle one (`62 % 10 = 2`)
    - `n % 10` keeps only the last digit (`624 % 10 = 4`)

!!! warning "Skip the middle digit, not the number"
    The two-digit number uses the first and last digit only (`6` and `4` give `64`, not `62` or `24`). The middle digit is just the **divisor**.

---

## Solution approaches

=== "Explanatory"

    ```python
    def outer_pair_code(n: int) -> bool:
        a = n // 100          # first digit
        b = (n // 10) % 10    # middle digit
        c = n % 10            # last digit
        code = a * 10 + c     # two-digit number from outer digits
        return code % b == 0
    ```

=== "Pythonic"

    ```python
    def outer_pair_code(n: int) -> bool:
        s = str(n)
        return int(s[0] + s[-1]) % int(s[1]) == 0
    ```

    Working on the string: `s[0] + s[-1]` joins the outer digits into a two-character string, and `int()` turns it into the number.

=== "Using lambda"

    ```python
    outer_pair_code = lambda n: ((n // 100) * 10 + n % 10) % ((n // 10) % 10) == 0
    ```

    The whole check fits in one expression, since the function has no intermediate steps that need a name.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Digits with // and %</h4>
<p>Integer division removes digits from the right and <code>% 10</code> reads the last one. Combine them to reach any position of a number.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Rebuild a number from digits</h4>
<p>Placing digits back is just <code>tens * 10 + ones</code>. In string form, concatenate the digit characters and call <code>int()</code>.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Return the comparison</h4>
<p><code>return x % b == 0</code> already gives <code>True</code> or <code>False</code>, so an <code>if</code>/<code>else</code> wrapper is unnecessary.</p>
</div>

</div>
