# S2Q2 · Word Frequency in Lowercase

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Full I/O problem

    **Core idea:** Lowercase every word, count in a dictionary, and print in insertion order, which is the order of first appearance.

    ```python
    n = int(input())
    freq = {}
    for _ in range(n):
        for word in input().split():
            w = word.lower()
            freq[w] = freq.get(w, 0) + 1
    for w, c in freq.items():
        print(w, c)
    ```

    **Key rules:**
    - Convert to lowercase **before** counting, so `Hello` and `hello` are the same word
    - Use `.split()` with no argument so any run of whitespace separates words
    - Dictionaries keep insertion order, which gives "order of first appearance" for free
    - Print `word count` separated by one space, one word per line

---

## Problem Statement

!!! note "Problem"
    Read `n`, then `n` lines of text. Compare words case-insensitively by converting each to lowercase. Print every distinct word with its frequency, one per line, in the order each word first appears. Words are alphanumeric and separated by whitespace, with no punctuation to handle.

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Input</span>
<pre><code>2
Hello hello
World HELLO</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>hello 3
world 1</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Input</span>
<pre><code>2
zeta Alpha 42
alpha ZETA 42 42</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>zeta 2
alpha 2
42 3</code></pre>
</div>
</div>

---

## Understanding the problem

Trace the first example, word by word:

| Line | Word | Lowercase | `freq` after |
|------|------|-----------|--------------|
| 1 | `Hello` | `hello` | `{hello: 1}` |
| 1 | `hello` | `hello` | `{hello: 2}` |
| 2 | `World` | `world` | `{hello: 2, world: 1}` |
| 2 | `HELLO` | `hello` | `{hello: 3, world: 1}` |

`hello` entered the dictionary first and `world` second, so that is the print order.

!!! insight "Dictionaries remember insertion order"
    Since Python 3.7, a `dict` iterates in the order its keys were first added. Updating an existing key (`freq[w] += 1`) does not move it. So printing `freq.items()` gives words in order of first appearance with no extra bookkeeping. Sorting the output would be wrong here.

!!! insight "Use split() with no argument"
    `"a   B\tb".split()` gives `['a', 'B', 'b']`: any run of spaces or tabs counts as one separator, and a blank line gives an empty list. `split(' ')` would instead produce empty-string "words" for repeated spaces and count them.

---

## Solution approaches

=== "Explanatory"

    ```python
    n = int(input())
    freq = {}                         # word -> count, keeps first-appearance order
    for _ in range(n):
        line = input()
        for word in line.split():
            w = word.lower()          # case-insensitive comparison
            if w in freq:
                freq[w] += 1
            else:
                freq[w] = 1
    for w in freq:
        print(w, freq[w])
    ```

=== "Pythonic"

    ```python
    from collections import Counter

    n = int(input())
    words = [w.lower() for _ in range(n) for w in input().split()]
    for w, c in Counter(words).items():
        print(w, c)
    ```

    `Counter` is a `dict` subclass, so it also keeps first-appearance order.

=== "Using lambda"

    ```python
    n = int(input())
    words = list(map(str.lower, ' '.join(input() for _ in range(n)).split()))
    print('\n'.join(f"{w} {words.count(w)}" for w in dict.fromkeys(words)))
    ```

    `dict.fromkeys(words)` removes duplicates while keeping first-appearance order.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Normalize before you count</h4>
<p>Calling <code>.lower()</code> on each word before touching the dictionary makes <code>Hello</code>, <code>hello</code> and <code>HELLO</code> a single key. Lowercasing afterwards would leave three separate entries.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>The <code>.get(key, 0) + 1</code> counting idiom</h4>
<p><code>freq[w] = freq.get(w, 0) + 1</code> handles both the first sighting and every later one in a single line. <code>Counter</code> does the same job and is worth knowing for longer problems.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Insertion order is a feature</h4>
<p>"Order of first appearance" needs no sorting or extra list because a <code>dict</code> already remembers it. <code>dict.fromkeys(items)</code> is the quick way to de-duplicate a list while keeping that order.</p>
</div>

</div>
