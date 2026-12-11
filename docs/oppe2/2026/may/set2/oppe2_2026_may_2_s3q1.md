# S3Q1 · Website Traffic Analyzer

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type (no input, no print, just return)

    **Core idea:** One function, four commands. Pick the branch by `command`, and compute each answer from the list of `(user_id, page, time_spent)` tuples.

    ```python
    def traffic_analyzer(data, command, value=None):
        if command == "most_active_users":
            totals = {}
            for user, page, t in data:
                totals[user] = totals.get(user, 0) + t
            return [u for u, s in totals.items() if s > 100]
        if command == "page_views":
            return sum(p == value for _, p, _ in data)
        if command == "average_time":
            return sum(t for _, _, t in data) / len(data) if data else 0.0
        if command == "unique_users":
            return len({u for u, _, _ in data})
    ```

    **Key rules:**
    - `most_active_users`: total time **per user** must be strictly `> 100`, in order of first appearance
    - `page_views`: count visits where the page equals `value`
    - `average_time`: total time divided by the number of visits, `0.0` for empty data
    - `unique_users`: size of a `set` of user ids

---

## Problem Statement

!!! note "Problem"
    `data` is a list of tuples `(user_id, page, time_spent)`. Write `traffic_analyzer(data, command, value=None)` that supports four commands:

    - `'most_active_users'`: return the `user_id`s whose total `time_spent > 100`, in order of first appearance
    - `'page_views'`: return the number of visits to the page `value`
    - `'average_time'`: return the average time spent per visit (`0.0` if `data` is empty)
    - `'unique_users'`: return the number of distinct users

**Example:**

```python
data = [
    ("U1", "home", 50),
    ("U2", "about", 30),
    ("U1", "products", 60),
    ("U3", "home", 20)
]

traffic_analyzer(data, "most_active_users")   # ["U1"]
traffic_analyzer(data, "page_views", "home")  # 2
traffic_analyzer(data, "average_time")        # 40.0
traffic_analyzer(data, "unique_users")        # 3
```

---

## Understanding the problem

Trace the example, one command at a time:

| Command | Work | Result |
|---------|------|--------|
| `most_active_users` | U1: 50 + 60 = 110, U2: 30, U3: 20. Only U1 exceeds 100 | `["U1"]` |
| `page_views`, `"home"` | rows 1 and 4 have page `home` | `2` |
| `average_time` | (50 + 30 + 60 + 20) / 4 = 160 / 4 | `40.0` |
| `unique_users` | `{U1, U2, U3}` | `3` |

!!! insight "Total per user, not per visit"
    U1 never has a single visit over 100 (50 and 60), but the two visits **add up** to 110. The condition applies to the running total per user, so you need a dictionary `user -> total time`, built before you filter.

!!! insight "Dictionaries keep insertion order"
    Looping over the totals dictionary visits users in the order they first appeared in `data`. That gives "order of first appearance" for free, with no sorting.

!!! warning "Edge cases"
    - The condition is strictly `> 100`: a user with exactly `100` is **not** included
    - Empty `data` must return `0.0` for `average_time`, otherwise `len(data)` causes a `ZeroDivisionError`
    - `/` always gives a float, so `average_time` returns `40.0` and not `40`
    - A page nobody visited gives `0` for `page_views`

---

## Solution approaches

=== "Explanatory"

    ```python
    def traffic_analyzer(data, command, value=None):
        if command == "most_active_users":
            totals = {}
            for user, page, t in data:
                totals[user] = totals.get(user, 0) + t
            result = []
            for user in totals:
                if totals[user] > 100:
                    result.append(user)
            return result

        if command == "page_views":
            count = 0
            for user, page, t in data:
                if page == value:
                    count += 1
            return count

        if command == "average_time":
            if not data:
                return 0.0
            total = 0
            for user, page, t in data:
                total += t
            return total / len(data)

        if command == "unique_users":
            seen = set()
            for user, page, t in data:
                seen.add(user)
            return len(seen)
    ```

=== "Pythonic"

    ```python
    def traffic_analyzer(data, command, value=None):
        if command == "most_active_users":
            totals = {}
            for u, _, t in data:
                totals[u] = totals.get(u, 0) + t
            return [u for u, s in totals.items() if s > 100]
        if command == "page_views":
            return sum(p == value for _, p, _ in data)
        if command == "average_time":
            return sum(t for *_, t in data) / len(data) if data else 0.0
        if command == "unique_users":
            return len({u for u, _, _ in data})
    ```

    `sum(p == value ...)` adds up `True` values, so it counts the matching visits.

=== "Using lambda"

    ```python
    def traffic_analyzer(data, command, value=None):
        def active():
            totals = {}
            for u, _, t in data:
                totals[u] = totals.get(u, 0) + t
            return list(filter(lambda u: totals[u] > 100, totals))

        actions = {
            "most_active_users": active,
            "page_views": lambda: len(list(filter(lambda r: r[1] == value, data))),
            "average_time": lambda: sum(map(lambda r: r[2], data)) / len(data) if data else 0.0,
            "unique_users": lambda: len(set(map(lambda r: r[0], data))),
        }
        return actions[command]()
    ```

    A dictionary maps each command name to a zero-argument function, and the chosen one is called at the end (dispatch table).

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Aggregate first, filter second</h4>
<p>When a condition is about a total per key, build a <code>key -> total</code> dictionary with <code>d.get(k, 0) + x</code>, then filter its items. Checking single rows misses users like U1.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Dicts and sets do the heavy lifting</h4>
<p>A dictionary remembers first-appearance order, and a <code>set</code> removes duplicates, so <code>len(set(...))</code> counts distinct values in one line.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Guard every division</h4>
<p>Averages over a possibly empty collection need an explicit check. Return the value the problem names (<code>0.0</code>) before dividing.</p>
</div>

</div>
