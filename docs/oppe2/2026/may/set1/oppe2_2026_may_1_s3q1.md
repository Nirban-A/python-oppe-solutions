# S3Q1 · Server Network Analysis

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set1" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `network_analysis(data: dict, task: str) -> set`

    **Core idea:** Each task is one threshold test on one field of the inner dictionary. Look up the right test, then keep the servers that pass it.

    ```python
    def network_analysis(data, task):
        rules = {
            'high_cpu':       lambda s: s['cpu'] >= 80,
            'stable_servers': lambda s: s['uptime'] >= 99,
            'busy_servers':   lambda s: s['active_users'] >= 1000,
            'idle_servers':   lambda s: s['active_users'] < 100,
        }
        test = rules[task]
        return {name for name, stats in data.items() if test(stats)}
    ```

    **Key rules:**
    - `high_cpu`: `cpu >= 80`
    - `stable_servers`: `uptime >= 99`
    - `busy_servers`: `active_users >= 1000`
    - `idle_servers`: `active_users < 100` (strictly less, unlike the others)
    - Return a **set** of server names

---

## Problem Statement

!!! note "Problem"
    `data` maps each server name to a dictionary with the keys `'uptime'`, `'cpu'` and `'active_users'`. Write `network_analysis(data, task)` that returns the set of server names matching `task`:

    - `'high_cpu'`: CPU usage `>= 80`
    - `'stable_servers'`: uptime `>= 99`
    - `'busy_servers'`: active users `>= 1000`
    - `'idle_servers'`: active users `< 100`

**Example data:**

```python
data = {
    "Server1": {"uptime": 99.9, "cpu": 85, "active_users": 1200},
    "Server2": {"uptime": 97.5, "cpu": 45, "active_users": 80},
    "Server3": {"uptime": 99.2, "cpu": 70, "active_users": 600}
}
```

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>network_analysis(data, 'high_cpu')</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>{'Server1'}</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>network_analysis(data, 'stable_servers')</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>{'Server1', 'Server3'}</code></pre>
</div>
</div>

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>network_analysis(data, 'idle_servers')</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>{'Server2'}</code></pre>
</div>
</div>

---

## Understanding the problem

This is a **nested dictionary**: `data[name]` is itself a dictionary, so a field is reached with `data[name]['cpu']`. Looping with `.items()` hands you both the name and the inner dictionary at once.

Every task is a single comparison on one field. Full trace of the example:

| Server | uptime | cpu | active_users | high_cpu | stable | busy | idle |
|--------|--------|-----|--------------|----------|--------|------|------|
| Server1 | 99.9 | 85 | 1200 | ✅ | ✅ | ✅ | |
| Server2 | 97.5 | 45 | 80 | | | | ✅ |
| Server3 | 99.2 | 70 | 600 | | ✅ | | |

!!! insight "Server3 is neither busy nor idle"
    With 600 users, Server3 is not `>= 1000` and not `< 100`. The two user-based tasks leave a gap in the middle, so a server can legitimately appear in neither result.

!!! insight "Watch the one strict comparison"
    Three tasks use `>=` and `idle_servers` uses `<`. A server with exactly `100` users is **not** idle, and a server with exactly `1000` users **is** busy. Exact boundary values are the usual place a hidden test hits.

---

## Solution approaches

=== "Explanatory"

    ```python
    def network_analysis(data: dict, task: str) -> set:
        result = set()
        for name, stats in data.items():      # stats is the inner dictionary
            if task == 'high_cpu':
                if stats['cpu'] >= 80:
                    result.add(name)
            elif task == 'stable_servers':
                if stats['uptime'] >= 99:
                    result.add(name)
            elif task == 'busy_servers':
                if stats['active_users'] >= 1000:
                    result.add(name)
            elif task == 'idle_servers':
                if stats['active_users'] < 100:
                    result.add(name)
        return result
    ```

=== "Pythonic"

    ```python
    def network_analysis(data: dict, task: str) -> set:
        rules = {
            'high_cpu':       lambda s: s['cpu'] >= 80,
            'stable_servers': lambda s: s['uptime'] >= 99,
            'busy_servers':   lambda s: s['active_users'] >= 1000,
            'idle_servers':   lambda s: s['active_users'] < 100,
        }
        test = rules[task]
        return {name for name, stats in data.items() if test(stats)}
    ```

=== "Using lambda"

    ```python
    def network_analysis(data: dict, task: str) -> set:
        return {n for n, s in data.items() if {
            'high_cpu':       s['cpu'] >= 80,
            'stable_servers': s['uptime'] >= 99,
            'busy_servers':   s['active_users'] >= 1000,
            'idle_servers':   s['active_users'] < 100,
        }[task]}
    ```

    This builds a small dictionary of the four results per server and picks the one for `task`. It is compact, though it evaluates all four conditions each time.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Nested dictionaries: chain the keys</h4>
<p>With <code>for name, stats in data.items()</code>, the value <code>stats</code> is the inner dictionary, so <code>stats['cpu']</code> reads one field. Equivalent to <code>data[name]['cpu']</code> but shorter and faster.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Dispatch table of lambdas</h4>
<p>Mapping each task name to a small test function replaces an <code>if/elif</code> chain. Adding a fifth task is one new line, and the filtering loop never changes.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Read each inequality separately</h4>
<p>Do not assume all tasks share the same operator. Here <code>idle_servers</code> is <code>&lt; 100</code> while the rest are <code>&gt;=</code>, so a value of exactly <code>100</code> falls on opposite sides depending on the task.</p>
</div>

</div>
