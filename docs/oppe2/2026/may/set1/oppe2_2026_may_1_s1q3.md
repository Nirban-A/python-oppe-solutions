# S1Q3 · Deinterleave Even and Odd Indices in String

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `deinterleave(s: str) -> str`

    **Core idea:** Slice with a step of 2 twice: even indices (`s[::2]`) then odd indices (`s[1::2]`), and concatenate.

    ```python
    def deinterleave(s):
        return s[::2] + s[1::2]
    ```

    **Key rules:**
    - Even-index characters come first, odd-index characters second
    - Original order is preserved inside each group
    - Works for empty strings and single characters with no special case

---

## Problem Statement

!!! note "Problem"
    Write a function `deinterleave(s)` that returns a new string in which the characters at even indices of `s` are placed before the characters at odd indices.

!!! note "Evaluation"
    This question is graded by an evaluation script, not by the visible test cases. The visible cases are illustrative only, so the solution must be correct for every valid input.

!!! warning "One illustrative case is inconsistent"
    The statement lists `deinterleave("hello") -> "hlelo"`, but the rule gives `"hloel"`. Even indices `0, 2, 4` hold `h, l, o` and odd indices `1, 3` hold `e, l`, so the result is `"hloel"`. All six other listed cases agree with the rule, so treat `"hlelo"` as a typo in the illustration.

**Examples:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>deinterleave("abcdef")</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>"acebdf"</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>deinterleave("12345")</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>"13524"</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>deinterleave("programming")</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>"pormigrgamn"</code></pre>
</div>
</div>

---

## Understanding the problem

Trace `"programming"`:

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|-------|---|---|---|---|---|---|---|---|---|---|----|
| Char | p | r | o | g | r | a | m | m | i | n | g |
| Group | even | odd | even | odd | even | odd | even | odd | even | odd | even |

- Even group: `p o r m i g` → `"pormig"`
- Odd group: `r g a m n` → `"rgamn"`
- Result: `"pormig" + "rgamn"` = `"pormigrgamn"` ✅

!!! insight "Odd length strings put the extra character in the even group"
    For `"12345"` the even group has 3 characters (`1, 3, 5`) and the odd group has 2 (`2, 4`), giving `"135" + "24"`. Slicing handles this automatically because `s[::2]` simply takes one more element when the length is odd.

!!! insight "Edge cases need no special handling"
    `""[::2]` and `""[1::2]` are both `""`, and `"a"[1::2]` is `""`. Slices never raise `IndexError`, so the one-line solution is safe for the empty string and single characters.

---

## Solution approaches

=== "Explanatory"

    ```python
    def deinterleave(s: str) -> str:
        evens = ""
        odds = ""
        for i in range(len(s)):
            if i % 2 == 0:
                evens += s[i]    # even index goes to the first group
            else:
                odds += s[i]     # odd index goes to the second group
        return evens + odds
    ```

=== "Pythonic"

    ```python
    def deinterleave(s: str) -> str:
        return s[::2] + s[1::2]
    ```

=== "Using lambda"

    ```python
    deinterleave = lambda s: ''.join(c for i, c in enumerate(s) if i % 2 == 0) + \
                             ''.join(c for i, c in enumerate(s) if i % 2 == 1)
    ```

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Extended slicing: <code>s[start::step]</code></h4>
<p><code>s[::2]</code> takes every second character from index 0 (even positions) and <code>s[1::2]</code> takes every second character from index 1 (odd positions). Two slices replace an entire loop.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Slices are forgiving</h4>
<p>Out-of-range slice bounds never raise an error; they just return a shorter (or empty) result. That is why <code>""</code> and single-character inputs work without any <code>if</code> guard.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Trust the rule over a single example</h4>
<p>When one illustrative output contradicts the written rule and every other example, re-derive it by hand. Here the hand trace of <code>"hello"</code> shows the listed output is a typo, and the evaluation script grades against the rule.</p>
</div>

</div>
