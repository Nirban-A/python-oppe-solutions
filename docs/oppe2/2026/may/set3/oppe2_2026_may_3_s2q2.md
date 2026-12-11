# S2Q2 · Snakes and Ladders Next Position

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Full I/O problem

    **Core idea:** Store every snake and ladder in one dictionary `start -> end`. Move by the dice value (unless it overshoots `100`), then look the new square up in the dictionary.

    ```python
    pos, dice, n = map(int, input().split())
    jumps = {}
    for _ in range(n):
        kind, start, end = input().split()
        jumps[int(start)] = int(end)
    new = pos + dice
    if new > 100:
        print(pos)
    else:
        print(jumps.get(new, new))
    ```

    **Key rules:**
    - Overshoot rule: `pos + dice > 100` means the player stays at `pos`. Landing **exactly** on `100` is allowed
    - Ladders (`L bottom top`) and snakes (`S head tail`) work the same way: `start -> end`, so the letter can be ignored
    - Apply **one** jump only, on the new square
    - `jumps.get(new, new)` returns the jump target, or `new` itself when there is no snake or ladder

---

## Problem Statement

!!! note "Problem"
    Read the current position (1 to 99), the dice value (1 to 6) and `n`, the number of snakes and ladders. The next `n` lines are either `L bottom top` or `S head tail`. If `current + dice` exceeds `100`, the player does not move. Otherwise move by the dice value, then if the new square is a ladder bottom go to its top, and if it is a snake head go to its tail. Print the final position.

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Input</span>
<pre><code>14 3 2
L 17 40
S 25 5</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>40</code></pre>
</div>
</div>

---

## Understanding the problem

Trace the example: `pos = 14`, `dice = 3`, `n = 2`.

| Step | Value |
|------|-------|
| New square | 14 + 3 = 17 |
| `17 > 100`? | no, the move is allowed |
| `jumps` | `{17: 40, 25: 5}` |
| `jumps.get(17, 17)` | `40` (ladder) |

Output: `40`.

!!! insight "One dictionary for both"
    A snake and a ladder differ only in direction, and both mean "if you land on `start`, you end up on `end`". A single dictionary `{start: end}` covers both, so the `L` or `S` letter can be read and ignored. The problem guarantees that no square is both a ladder bottom and a snake head, so no key is overwritten.

!!! warning "Edge cases"
    - **Exactly 100 is a valid move.** `97 + 3` lands on `100`. Only `> 100` blocks the move, not `>= 100`
    - **A blocked move ignores the jumps.** If the player overshoots, the answer is simply the old position, with no dictionary lookup
    - **Only the landing square matters.** The square the player started from is never looked up
    - **No chaining.** After a ladder or a snake the player stays on the end square, even if that square starts another jump (the statement describes a single jump)
    - **`n = 0`** is possible: the loop does not run, and the answer is `pos + dice` or `pos`

---

## Solution approaches

=== "Explanatory"

    ```python
    pos, dice, n = map(int, input().split())
    jumps = {}
    for _ in range(n):
        kind, start, end = input().split()   # kind is 'L' or 'S', unused
        jumps[int(start)] = int(end)
    new = pos + dice
    if new > 100:
        print(pos)                           # overshoot: stay in place
    else:
        print(jumps.get(new, new))           # jump if snake/ladder, else new
    ```

=== "Pythonic"

    ```python
    pos, dice, n = map(int, input().split())
    jumps = {int(a): int(b) for _, a, b in (input().split() for _ in range(n))}
    new = pos + dice
    print(pos if new > 100 else jumps.get(new, new))
    ```

=== "Using lambda"

    ```python
    pos, dice, n = map(int, input().split())
    jumps = dict(map(lambda r: (int(r[1]), int(r[2])), map(str.split, (input() for _ in range(n)))))
    move = lambda p, d: p if p + d > 100 else jumps.get(p + d, p + d)
    print(move(pos, dice))
    ```

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Dictionary as a lookup table</h4>
<p>When "if X, then Y, otherwise unchanged" repeats for many values, store the pairs in a dictionary and use <code>d.get(x, x)</code> instead of a chain of <code>if</code> statements.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Unify cases that behave the same</h4>
<p>Snakes and ladders both map a start square to an end square. Spotting this removes the need to branch on <code>L</code> and <code>S</code>.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Check the boundary wording</h4>
<p>"Exceeds 100" means <code>&gt; 100</code>, so exactly <code>100</code> is a valid landing square. Convert the wording to the exact comparison before coding.</p>
</div>

</div>
