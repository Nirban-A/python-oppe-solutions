# S2Q2 · Transaction Net Balance

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Full I/O problem

    **Core idea:** Read each transaction once, add credits and subtract debits for the net balance, and count every amount divisible by 5.

    ```python
    n = int(input())
    net = 0
    count = 0
    for _ in range(n):
        kind, amount = input().split()
        amount = int(amount)
        net += amount if kind == "credit" else -amount
        if amount % 5 == 0:
            count += 1
    print(net)
    print(count)
    ```

    **Key rules:**
    - Net balance = total credit minus total debit, so a debit is added as a negative number
    - The divisible-by-5 count covers **all** transactions, credits and debits alike
    - Output order: net balance on line 1, count on line 2
    - Convert `amount` with `int()` after splitting

---

## Problem Statement

!!! note "Problem"
    Read `n`, then `n` lines of the form `type amount`, where `type` is `"credit"` or `"debit"` and `amount` is an integer. Print the net balance (total credit minus total debit) on the first line, and on the second line the number of transactions whose amount is divisible by 5.

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Input</span>
<pre><code>5
credit 100
debit 40
credit 55
debit 25
credit 10</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>100
5</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Input</span>
<pre><code>2
credit 3
debit 10</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>-7
1</code></pre>
</div>
</div>

---

## Understanding the problem

Trace the first example:

| Transaction | Effect on net | Net so far | Divisible by 5? | Count so far |
|-------------|---------------|------------|-----------------|--------------|
| `credit 100` | +100 | 100 | ✅ | 1 |
| `debit 40` | -40 | 60 | ✅ | 2 |
| `credit 55` | +55 | 115 | ✅ | 3 |
| `debit 25` | -25 | 90 | ✅ | 4 |
| `credit 10` | +10 | 100 | ✅ | 5 |

Output: `100` and `5`.

!!! insight "The count is separate from the balance"
    Whether a transaction is a credit or a debit decides only how the **balance** changes. The divisibility count looks at the amount alone, so debits count too. In the second example, `debit 10` is divisible by 5 and gives a count of `1` even though it lowered the balance.

!!! insight "Edge cases that come out right on their own"
    - The net balance can be negative (`credit 3`, `debit 10` gives `-7`), and `print` handles that with no extra work
    - An amount of `0` is divisible by 5 (`0 % 5 == 0`), so it is counted
    - With `n = 0` the loop never runs and the output is `0` then `0`

---

## Solution approaches

=== "Explanatory"

    ```python
    n = int(input())
    net = 0
    count = 0
    for _ in range(n):
        kind, amount = input().split()   # e.g. "credit", "100"
        amount = int(amount)
        if kind == "credit":
            net += amount                # money in
        else:
            net -= amount                # money out
        if amount % 5 == 0:              # counts credits and debits
            count += 1
    print(net)
    print(count)
    ```

=== "Pythonic"

    ```python
    n = int(input())
    txns = [(t, int(a)) for t, a in (input().split() for _ in range(n))]
    print(sum(a if t == "credit" else -a for t, a in txns))
    print(sum(a % 5 == 0 for _, a in txns))
    ```

    The transactions are read once into a list of `(type, amount)` pairs, then each output line is a single `sum`.

=== "Using lambda"

    ```python
    n = int(input())
    txns = [(t, int(a)) for t, a in map(str.split, (input() for _ in range(n)))]
    signed = lambda t, a: a if t == "credit" else -a
    print(sum(map(lambda p: signed(*p), txns)))
    print(len(list(filter(lambda p: p[1] % 5 == 0, txns))))
    ```

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Turn a label into a sign</h4>
<p>"Credit minus debit" is the same as adding every amount with a sign: <code>+amount</code> for credits and <code>-amount</code> for debits. One running total then replaces two separate totals.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Unpack while splitting</h4>
<p><code>kind, amount = input().split()</code> splits the line and names both parts at once. Remember that <code>amount</code> is still a string until you wrap it in <code>int()</code>.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Two independent tallies in one pass</h4>
<p>The balance and the count do not depend on each other, so a single loop can update both. Check what each quantity is based on (type and amount versus amount only) before deciding which transactions it includes.</p>
</div>

</div>
