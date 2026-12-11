# S3Q2 · Largest Empty Seat Row

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Full I/O problem (file reading)

    **Core idea:** For each row, find the longest run of consecutive `_`. Keep the row with the largest run, and update only on a **strictly** larger value so ties keep the smallest row number.

    ```python
    best_row = 0
    best_len = -1
    with open(filename) as f:
        for i, line in enumerate(f, start=1):
            line = line.rstrip('\n')
            run = 0
            longest = 0
            for ch in line:
                if ch == '_':
                    run += 1
                    longest = max(longest, run)
                else:
                    run = 0
            if longest > best_len:
                best_len = longest
                best_row = i
    print(best_row)
    ```

    **Key rules:**
    - Rows are numbered from **1**, so use `enumerate(f, start=1)`
    - Reset the running count to `0` on every `'X'`
    - Update the best row only when `longest > best_len` (strict), so the earliest row wins ties
    - The file always has at least one row

---

## Problem Statement

!!! note "Problem"
    `seating.txt` has one theatre row per line, made of `'X'` (occupied) and `'_'` (empty). Print the 1-indexed row number with the longest stretch of consecutive empty seats. If several rows tie, print the smallest row number. The file path is in the variable `filename`.

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Input (file content)</span>
<pre><code>XX__X_
____XX
X_X___
XXXXXX</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>2</code></pre>
</div>
</div>

---

## Understanding the problem

| Row | Content | Longest empty stretch |
|-----|---------|-----------------------|
| 1 | `XX__X_` | 2 |
| 2 | `____XX` | **4** |
| 3 | `X_X___` | 3 |
| 4 | `XXXXXX` | 0 |

Row 2 has the largest value, so the output is `2`.

!!! insight "Longest run = longest piece between X's"
    Splitting a row on `'X'` leaves only the groups of empty seats: `"X_X___".split('X')` gives `['', '_', '___']`. The longest piece is the longest empty stretch, so `max(map(len, row.split('X')))` does the whole job in one line.

!!! insight "Strict comparison handles ties"
    Rows are read top to bottom. If the update condition is `longest > best_len` (not `>=`), a later row with an equal value never replaces the earlier one, so the smallest row number is kept automatically. Starting `best_len` at `-1` also makes the first row always become the initial best, even if it has `0` empty seats.

!!! warning "Edge cases"
    - A row with no empty seat has a longest stretch of `0`. If every row is like that, the answer is `1`
    - A stretch of empty seats must be **consecutive**: in `X_X___` the answer is `3`, not `4` (the total number of `_`)
    - Strip the trailing `'\n'` first, so it is never mistaken for a seat character

---

## Solution approaches

=== "Explanatory"

    ```python
    best_row = 0
    best_len = -1
    with open(filename) as f:
        for i, line in enumerate(f, start=1):
            line = line.rstrip('\n')
            run = 0          # current streak of empty seats
            longest = 0      # best streak in this row
            for ch in line:
                if ch == '_':
                    run += 1
                    longest = max(longest, run)
                else:
                    run = 0
            if longest > best_len:   # strict: earliest row wins ties
                best_len = longest
                best_row = i
    print(best_row)
    ```

=== "Pythonic"

    ```python
    with open(filename) as f:
        rows = [line.rstrip('\n') for line in f]
    longest = [max(map(len, row.split('X')), default=0) for row in rows]
    print(longest.index(max(longest)) + 1)
    ```

    `list.index` returns the **first** position of the maximum, so ties go to the smallest row automatically.

=== "Using lambda"

    ```python
    with open(filename) as f:
        rows = [line.rstrip('\n') for line in f]
    longest = list(map(lambda r: max(map(len, r.split('X'))), rows))
    print(min(range(len(rows)), key=lambda i: (-longest[i], i)) + 1)
    ```

    The key `(-longest[i], i)` sorts by largest stretch first, then by smallest row index.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Running counter with a reset</h4>
<p>For "longest consecutive run", grow a counter while the condition holds, reset it to <code>0</code> when it breaks, and track the maximum seen so far.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Split on the separator</h4>
<p><code>row.split('X')</code> turns runs of empty seats into separate strings, so the longest run is just the longest piece. A neat shortcut for any two-symbol string.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Strict vs non-strict for ties</h4>
<p>Scanning in order with <code>&gt;</code> keeps the first best, while <code>&gt;=</code> would keep the last. Choose the comparison that matches the tiebreak rule.</p>
</div>

</div>
