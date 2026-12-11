# S3Q1 · Password Strength Checker

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type (five small functions, each one building on the previous)

    **Core idea:** Build bottom-up. `password_strength` calls `has_at_least_one_digit`, the average and the weak list call `password_strength`, and `check_passwords_strength` combines the last two.

    ```python
    def has_at_least_one_digit(password: str) -> bool:
        return any(ch.isdigit() for ch in password)

    def password_strength(password: str) -> int:
        return (len(password) >= 8) + has_at_least_one_digit(password)

    def average_password_strength(password_list: list) -> float:
        if not password_list:
            return 0.0
        return round(sum(map(password_strength, password_list)) / len(password_list), 2)

    def get_weak_passwords(password_list: list) -> list:
        return [p for p in password_list if password_strength(p) < 2]

    def check_passwords_strength(password_list: list) -> dict:
        return {
            "average_strength": average_password_strength(password_list),
            "weak_passwords": get_weak_passwords(password_list),
        }
    ```

    **Key rules:**
    - Strength = (length `>= 8`) + (has a digit), a score from 0 to 2
    - Weak means strength `< 2` (strictly less)
    - Average is rounded to **2** decimals
    - Reuse the earlier functions instead of repeating their logic

---

## Problem Statement

!!! note "Problem"
    Implement five functions on a list of password strings:

    - `has_at_least_one_digit(password)`: `True` if the password contains a digit `0-9`
    - `password_strength(password)`: number of conditions met (length `>= 8`, has a digit), from 0 to 2
    - `average_password_strength(password_list)`: mean strength, rounded to 2 decimals
    - `get_weak_passwords(password_list)`: passwords with strength `< 2`
    - `check_passwords_strength(password_list)`: dictionary with `"average_strength"` and `"weak_passwords"`

    This is a function type question: no input, no printing.

---

## Understanding the problem

Take `["abc", "password1", "longpassword", "12345678", "a1"]`:

| Password | Length >= 8 | Has digit | Strength | Weak? |
|----------|-------------|-----------|----------|-------|
| `abc` | no | no | 0 | yes |
| `password1` | yes | yes | 2 | no |
| `longpassword` | yes | no | 1 | yes |
| `12345678` | yes | yes | 2 | no |
| `a1` | no | yes | 1 | yes |

Average = (0 + 2 + 1 + 2 + 1) / 5 = `1.2`, weak list = `["abc", "longpassword", "a1"]`, so:

```python
{"average_strength": 1.2, "weak_passwords": ["abc", "longpassword", "a1"]}
```

!!! insight "Booleans are numbers"
    `True` is `1` and `False` is `0`, so `(len(password) >= 8) + has_at_least_one_digit(password)` is already the score as an `int`. No `if` chain is needed.

!!! insight "Build in layers"
    Each function does one small job and reuses the one before it. If a bug shows up, it is easy to find which layer is wrong, and the grader can test each function on its own.

!!! warning "Edge cases"
    - A digit means the characters `0` to `9`. `str.isdigit()` works for these, and spaces or symbols do not count
    - A password of exactly 8 characters satisfies the length condition (`>= 8`)
    - The weak list keeps the **original order** of `password_list`, and repeated passwords appear repeatedly
    - For an empty list the average would divide by `0`, so the code returns `0.0` first (the statement does not define this case)

---

## Solution approaches

=== "Explanatory"

    ```python
    def has_at_least_one_digit(password: str) -> bool:
        for ch in password:
            if ch in "0123456789":
                return True
        return False

    def password_strength(password: str) -> int:
        score = 0
        if len(password) >= 8:
            score += 1
        if has_at_least_one_digit(password):
            score += 1
        return score

    def average_password_strength(password_list: list) -> float:
        if not password_list:
            return 0.0
        total = 0
        for p in password_list:
            total += password_strength(p)
        return round(total / len(password_list), 2)

    def get_weak_passwords(password_list: list) -> list:
        weak = []
        for p in password_list:
            if password_strength(p) < 2:
                weak.append(p)
        return weak

    def check_passwords_strength(password_list: list) -> dict:
        return {
            "average_strength": average_password_strength(password_list),
            "weak_passwords": get_weak_passwords(password_list),
        }
    ```

=== "Pythonic"

    ```python
    def has_at_least_one_digit(password: str) -> bool:
        return any(ch.isdigit() for ch in password)

    def password_strength(password: str) -> int:
        return (len(password) >= 8) + has_at_least_one_digit(password)

    def average_password_strength(password_list: list) -> float:
        if not password_list:
            return 0.0
        return round(sum(map(password_strength, password_list)) / len(password_list), 2)

    def get_weak_passwords(password_list: list) -> list:
        return [p for p in password_list if password_strength(p) < 2]

    def check_passwords_strength(password_list: list) -> dict:
        return {
            "average_strength": average_password_strength(password_list),
            "weak_passwords": get_weak_passwords(password_list),
        }
    ```

=== "Using lambda"

    ```python
    has_at_least_one_digit = lambda password: bool(list(filter(str.isdigit, password)))
    password_strength = lambda password: sum(map(int, [len(password) >= 8, has_at_least_one_digit(password)]))
    average_password_strength = lambda password_list: (
        round(sum(map(password_strength, password_list)) / len(password_list), 2)
        if password_list else 0.0
    )
    get_weak_passwords = lambda password_list: list(
        filter(lambda p: password_strength(p) < 2, password_list)
    )
    check_passwords_strength = lambda password_list: {
        "average_strength": average_password_strength(password_list),
        "weak_passwords": get_weak_passwords(password_list),
    }
    ```

    `filter(str.isdigit, password)` keeps only the digit characters, so a non-empty result means the password has a digit.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Small functions that call each other</h4>
<p>Write one helper per idea and let the next function reuse it. The result is shorter, easier to test, and matches how multi-function questions are graded.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Count conditions with booleans</h4>
<p>Adding comparison results (<code>True + True == 2</code>) counts how many conditions hold. <code>any()</code> answers "is at least one true?".</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Round at the end only</h4>
<p>Compute the exact mean first and apply <code>round(..., 2)</code> once to the final value. Guard the division for an empty list.</p>
</div>

</div>
