# S1Q1 · Balanced Digits

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `is_balanced_digits(n: int) -> bool`

    **Core idea:** Split the 3-digit number into `a`, `b`, `c` with `//` and `%`, then test `a + c == 2 * b`.

    ```python
    def is_balanced_digits(n):
        a = n // 100          # first digit
        b = (n // 10) % 10    # middle digit
        c = n % 10            # last digit
        return a + c == 2 * b
    ```

    **Key rules:**
    - First digit: `n // 100`
    - Middle digit: `(n // 10) % 10`
    - Last digit: `n % 10`
    - Return the comparison itself; it is already a `bool`

---

## Problem Statement

!!! note "Problem"
    Write `is_balanced_digits(n)` for a 3-digit integer `n`. Let `a`, `b`, `c` be its first, middle and last digits. Return `True` if `a + c == 2 * b`, otherwise `False`.

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>is_balanced_digits(123)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>True</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>is_balanced_digits(246)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>True</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>is_balanced_digits(137)</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>False</code></pre>
</div>
</div>

---

## Understanding the problem

Extract the digits, then compare both sides:

| `n` | `a` | `b` | `c` | `a + c` | `2 * b` | Result |
|-----|-----|-----|-----|---------|---------|--------|
| 123 | 1 | 2 | 3 | 4 | 4 | ✅ `True` |
| 246 | 2 | 4 | 6 | 8 | 8 | ✅ `True` |
| 137 | 1 | 3 | 7 | 8 | 6 | `False` |
| 482 | 4 | 8 | 2 | 6 | 16 | `False` |

!!! insight "Why `(n // 10) % 10` gives the middle digit"
    For `n = 482`, `n // 10` drops the last digit and gives `48`. Then `48 % 10` keeps only the last digit of that, which is `8`, the middle digit of the original. Dropping a digit with `//` and isolating one with `%` are the two moves behind every digit-extraction problem.

!!! insight "What the condition really says"
    `a + c == 2 * b` means `b` is the average of `a` and `c`, so the three digits are evenly spaced: `1 2 3`, `2 4 6`, `2 1 0` and `1 1 1` all qualify. In total 45 of the 900 three-digit numbers are balanced.

---

## Solution approaches

=== "Explanatory"

    ```python
    def is_balanced_digits(n: int) -> bool:
        a = n // 100          # 482 // 100 = 4
        b = (n // 10) % 10    # 482 // 10 = 48, 48 % 10 = 8
        c = n % 10            # 482 % 10 = 2
        return a + c == 2 * b
    ```

=== "Pythonic"

    ```python
    def is_balanced_digits(n: int) -> bool:
        a, b, c = map(int, str(n))     # "482" -> 4, 8, 2
        return a + c == 2 * b
    ```

    Converting to a string makes each digit directly unpackable.

=== "Using lambda"

    ```python
    is_balanced_digits = lambda n: (lambda a, b, c: a + c == 2 * b)(n // 100, n // 10 % 10, n % 10)
    ```

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Digit extraction with <code>//</code> and <code>%</code></h4>
<p><code>n // 100</code> is the hundreds digit, <code>n // 10 % 10</code> the tens digit, and <code>n % 10</code> the ones digit. No string conversion is needed, and the same pattern extends to any number of digits.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Return the comparison directly</h4>
<p><code>a + c == 2 * b</code> already evaluates to <code>True</code> or <code>False</code>. Writing <code>if ...: return True else: return False</code> only adds noise.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Tuple unpacking from a string</h4>
<p><code>a, b, c = map(int, str(n))</code> converts each character to an integer and unpacks three of them at once. It only works when the digit count is known, which is why the 3-digit guarantee matters here.</p>
</div>

</div>
