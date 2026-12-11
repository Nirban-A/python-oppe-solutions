# S3Q2 · Count Error Lines in Log File

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Full I/O problem (file handling)

    **Core idea:** Open the file at `filename`, count the **lines** that contain `"ERROR"`, and print the count.

    ```python
    def count_errors(filename):
        with open(filename) as f:
            return sum("ERROR" in line for line in f)

    print(count_errors(filename))
    ```

    **Key rules:**
    - The path is already in the variable `filename`, so do not hard-code `log.txt`
    - Matching is case-sensitive: `error` and `Error` do not count, only `ERROR`
    - Count **lines**, not occurrences: a line with `ERROR` twice still counts once
    - Print the result; the function alone prints nothing

---

## Problem Statement

!!! note "Problem"
    A text file contains one log message per line. Write `count_errors` to read the file and return the number of lines containing the word `ERROR`. Matching is case-sensitive, so only the exact uppercase `ERROR` counts. The path to the file is available in the variable `filename`; read it, count the matching lines, and print the result.

!!! note "Provided template"
    The exam supplies this code at the top. It saves standard input to a temporary file and puts its path in `filename`. Your code goes **below** it.

    ```python
    import tempfile, sys
    _, filename = tempfile.mkstemp(prefix="log_")
    with open(filename, "w") as f:
        f.write(sys.stdin.read())
    ```

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">log.txt</span>
<pre><code>INFO Server started
ERROR Database failed
WARNING Low memory
ERROR Timeout occurred</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>2</code></pre>
</div>
</div>

---

## Understanding the problem

Check each line against `"ERROR"`:

| Line | Contains `ERROR`? | Running count |
|------|-------------------|---------------|
| `INFO Server started` | no | 0 |
| `ERROR Database failed` | ✅ | 1 |
| `WARNING Low memory` | no | 1 |
| `ERROR Timeout occurred` | ✅ | 2 |

Output: `2`.

!!! insight "Lines, not occurrences"
    The task counts lines. A line like `ERROR then ERROR again` is one line, so it adds 1. Using `text.count("ERROR")` on the whole file would count it twice, which is wrong here. Test each line with `in` instead.

!!! insight "Iterate the file object directly"
    `for line in f` reads one line at a time, so it needs no `readlines()` and no splitting on `\n`. Empty files give a count of `0` and a missing final newline needs no special handling.

!!! warning "Substring match versus whole word"
    The solutions use `"ERROR" in line`, which matches the uppercase text anywhere in the line, including `[ERROR]` and `ERROR:`. It would also match `ERRORS` or `NOERROR`. If the problem were meant to require a standalone word, use a regex word boundary instead:

    ```python
    import re
    sum(bool(re.search(r"\bERROR\b", line)) for line in f)
    ```

    This still accepts `[ERROR]` and `ERROR:` but rejects `ERRORS` and `NOERROR`. Splitting with `"ERROR" in line.split()` is stricter and rejects `[ERROR]` and `ERROR:` too. The statement's example only has `ERROR` as a separate first word, so the plain substring test is the natural reading of "lines containing".

---

## Solution approaches

=== "Explanatory"

    ```python
    def count_errors(filename):
        count = 0
        with open(filename) as f:        # closes the file automatically
            for line in f:
                if "ERROR" in line:      # case-sensitive substring test
                    count += 1
        return count

    print(count_errors(filename))
    ```

=== "Pythonic"

    ```python
    def count_errors(filename):
        with open(filename) as f:
            return sum("ERROR" in line for line in f)

    print(count_errors(filename))
    ```

    `True` counts as `1` in `sum()`, so each matching line adds one.

=== "Using lambda"

    ```python
    count_errors = lambda filename: len(list(filter(lambda line: "ERROR" in line, open(filename))))

    print(count_errors(filename))
    ```

    `filter` keeps only the lines containing `ERROR`, and `len` counts them. This version leaves the file to be closed when the program exits, which is fine for a short script.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Use the given <code>filename</code> variable</h4>
<p>The exam stores the input in a temporary file and hands you its path. Open <code>filename</code>, never a hard-coded name like <code>"log.txt"</code>, or the program will not find the data.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4><code>with open(...)</code> and line iteration</h4>
<p><code>with</code> closes the file for you, and <code>for line in f</code> streams one line at a time. It handles empty files, blank lines and a missing final newline without extra code.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Counting booleans with <code>sum()</code></h4>
<p><code>sum(cond for x in items)</code> counts how many items satisfy a condition, since <code>True</code> adds 1 and <code>False</code> adds 0. It is the shortest way to count matching lines.</p>
</div>

</div>
