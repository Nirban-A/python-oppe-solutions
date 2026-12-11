# S3Q2 · Filter Passed Students to File

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type with file I/O (read one file, **write** another, no printing inside the function)

    **Core idea:** Read `input_file` line by line, skip blank lines, split each line on `,`, and write the line to `output_file` when `int(marks) >= 40`.

    ```python
    def filter_passed_students(input_file, output_file):
        with open(input_file) as fin, open(output_file, "w") as fout:
            for line in fin:
                line = line.strip()
                if not line:
                    continue
                name, marks = line.split(",")
                if int(marks) >= 40:
                    fout.write(name + "," + marks + "\n")
    ```

    **Key rules:**
    - Pass mark is `>= 40` (exactly 40 passes)
    - Skip blank lines before splitting, otherwise `split(",")` gives one piece and the unpacking fails
    - Open the output file with mode `"w"` and end every record with `"\n"`
    - Never `print` inside the function, the grader reads `output_file`

---

## Problem Statement

!!! note "Problem"
    Write `filter_passed_students(input_file, output_file)`. Each line of `input_file` is `name,marks`. Write only the students with marks `>= 40` into `output_file`, one `name,marks` per line. Blank lines in the input are ignored, and marks are always valid integers.

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">input_file (marks.txt)</span>
<pre><code>Alice,75
Bob,32
Charlie,40
David,28</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">output_file (passed.txt)</span>
<pre><code>Alice,75
Charlie,40</code></pre>
</div>
</div>

---

## Understanding the problem

| Line | Name | Marks | `>= 40`? | Written? |
|------|------|-------|----------|----------|
| `Alice,75` | Alice | 75 | yes | `Alice,75` |
| `Bob,32` | Bob | 32 | no | skipped |
| `Charlie,40` | Charlie | 40 | yes (equal counts) | `Charlie,40` |
| `David,28` | David | 28 | no | skipped |

!!! insight "Two files open at once"
    One `with` statement can open both files: `with open(input_file) as fin, open(output_file, "w") as fout:`. Both are closed automatically, and the written data is flushed to disk before the grader reads it.

!!! insight "Why the test harness shows no extra prints"
    The harness calls your function and then prints the contents of `output_file` by itself. If your function also printed something, the output would be duplicated and the check would fail.

!!! warning "Edge cases"
    - **Blank lines:** `line.strip()` turns `"\n"` or `"   \n"` into `""`, which is falsy, so `if not line: continue` skips it
    - **Trailing newline:** after `strip()` the line has no `\n`, so add it back when writing, or the records would run together on one line
    - **Marks as a string:** `marks` is text after `split`, so compare `int(marks) >= 40`, never `marks >= 40`
    - **No passed students:** the output file is simply empty, which is correct

---

## Solution approaches

=== "Explanatory"

    ```python
    def filter_passed_students(input_file, output_file):
        with open(input_file) as fin, open(output_file, "w") as fout:
            for line in fin:
                line = line.strip()          # remove newline and spaces
                if not line:                 # blank line, ignore
                    continue
                name, marks = line.split(",")
                if int(marks) >= 40:         # passing condition
                    fout.write(name + "," + marks + "\n")
    ```

=== "Pythonic"

    ```python
    def filter_passed_students(input_file, output_file):
        with open(input_file) as fin:
            records = [line.strip().split(",") for line in fin if line.strip()]
        with open(output_file, "w") as fout:
            fout.writelines(f"{n},{m}\n" for n, m in records if int(m) >= 40)
    ```

    `if line.strip()` inside the comprehension drops blank lines, and `writelines` writes every generated string in one call.

=== "Using lambda"

    ```python
    def filter_passed_students(input_file, output_file):
        with open(input_file) as fin:
            lines = filter(None, map(str.strip, fin))
            passed = filter(lambda l: int(l.split(",")[1]) >= 40, lines)
            result = "".join(map(lambda l: l + "\n", passed))
        with open(output_file, "w") as fout:
            fout.write(result)
    ```

    `filter(None, ...)` removes empty strings, the next `filter` keeps passing students, and `map` adds the newline back to each record.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Read with "r", write with "w"</h4>
<p>Opening <code>output_file</code> with <code>"w"</code> creates or overwrites it. Write each record with its own <code>"\n"</code>, because <code>write</code> never adds one for you.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Clean the line before using it</h4>
<p><code>strip()</code> removes the newline and surrounding spaces, and an empty result signals a blank line. Do this before <code>split</code>.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Convert text to numbers before comparing</h4>
<p>Fields from <code>split</code> are strings. Compare <code>int(marks) &gt;= 40</code>, and keep the original text for the output line.</p>
</div>

</div>
