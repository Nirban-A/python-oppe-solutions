# S2Q1 · Aggregate Expenses by Category

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set3" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Type:** Function type (no input, no print, just return)

    **Core idea:** For each category, pull out the list of costs, compute the total, and keep the category only if `total > limit`. Then build the nested stats dictionary.

    ```python
    def aggregate_expenses(data, limit):
        result = {}
        for entry in data:
            costs = [e["cost"] for e in entry["expenses"]]
            total = sum(costs)
            if total > limit:
                result[entry["category"]] = {
                    "total": total,
                    "count": len(costs),
                    "average": round(total / len(costs), 1) if costs else 0.0,
                    "max": max(costs, default=0),
                }
        return result
    ```

    **Key rules:**
    - Filter on `total > limit` (strictly greater, so a total equal to the limit is excluded)
    - `average` = `round(total / count, 1)`
    - Costs sit inside nested dictionaries: `entry["expenses"][i]["cost"]`
    - The result is a dict of dicts: `{category: {"total", "count", "average", "max"}}`

---

## Problem Statement

!!! note "Problem"
    `data` is a list of dictionaries, each with a `"category"` and an `"expenses"` list of dictionaries holding a `"cost"`. For every category compute `total`, `count`, `average` (rounded to 1 decimal) and `max`. Return a dictionary with only the categories whose total is **greater than** `limit`, each mapped to its statistics dictionary. Each category appears once in `data`.

**Example:**

```python
data = [
    {"category": "Food", "expenses": [{"cost": 50}, {"cost": 30}]},
    {"category": "Travel", "expenses": [{"cost": 20}]}
]

aggregate_expenses(data, 60)
# {'Food': {'total': 80, 'count': 2, 'average': 40.0, 'max': 50}}
```

---

## Understanding the problem

| Category | Costs | Total | `total > 60`? | Kept? |
|----------|-------|-------|---------------|-------|
| Food | 50, 30 | 80 | yes | included |
| Travel | 20 | 20 | no | skipped |

For `Food`: count = 2, average = 80 / 2 = `40.0`, max = `50`.

!!! insight "Peel the nesting in one step"
    Each category holds a list of dictionaries, so a comprehension flattens it into plain numbers: `[e["cost"] for e in entry["expenses"]]`. After that, `sum`, `len` and `max` apply directly to the list.

!!! warning "Edge cases"
    - The limit is strict: with `limit = 80`, `Food` (total 80) is **not** included
    - Averages are rounded **after** dividing: a total of 34 over 3 entries gives `round(11.333..., 1) = 11.3`
    - Costs may be floats, so the total can be a float too. No conversion is needed
    - A category with an empty `expenses` list has total `0`. It only passes if `limit` is negative, and then `total / 0` and `max([])` would crash. The guards `if costs else 0.0` and `default=0` avoid that

---

## Solution approaches

=== "Explanatory"

    ```python
    def aggregate_expenses(data, limit):
        result = {}
        for entry in data:
            costs = []
            for exp in entry["expenses"]:
                costs.append(exp["cost"])      # collect all costs
            total = sum(costs)
            if total > limit:                   # strict comparison
                count = len(costs)
                result[entry["category"]] = {
                    "total": total,
                    "count": count,
                    "average": round(total / count, 1) if count else 0.0,
                    "max": max(costs, default=0),
                }
        return result
    ```

=== "Pythonic"

    ```python
    def aggregate_expenses(data, limit):
        out = {}
        for d in data:
            costs = [e["cost"] for e in d["expenses"]]
            if sum(costs) > limit:
                out[d["category"]] = {
                    "total": sum(costs),
                    "count": len(costs),
                    "average": round(sum(costs) / len(costs), 1) if costs else 0.0,
                    "max": max(costs, default=0),
                }
        return out
    ```

=== "Using lambda"

    ```python
    def aggregate_expenses(data, limit):
        stats = lambda costs: {
            "total": sum(costs),
            "count": len(costs),
            "average": round(sum(costs) / len(costs), 1) if costs else 0.0,
            "max": max(costs, default=0),
        }
        pairs = map(lambda d: (d["category"], [e["cost"] for e in d["expenses"]]), data)
        return {c: stats(costs) for c, costs in filter(lambda p: sum(p[1]) > limit, pairs)}
    ```

    `map` turns each record into `(category, costs)`, `filter` keeps those whose total exceeds the limit, and `stats` builds the nested dictionary.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Flatten nested data first</h4>
<p>Turn the list of cost dictionaries into a plain list of numbers with one comprehension. Every statistic then becomes a built-in: <code>sum</code>, <code>len</code>, <code>max</code>.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Build dict-of-dicts directly</h4>
<p><code>result[key] = {...}</code> creates the nested statistics dictionary in one assignment, with the category name as the outer key.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Strict filters and safe division</h4>
<p>"Greater than" excludes equality, so use <code>&gt;</code> and not <code>&gt;=</code>. Guard divisions and <code>max</code> against empty lists with <code>if costs</code> and <code>default=</code>.</p>
</div>

</div>
