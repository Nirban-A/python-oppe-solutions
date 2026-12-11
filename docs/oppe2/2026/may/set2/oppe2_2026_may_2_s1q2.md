# S1Q2 · Analyze Containers

<div class="pb-downloads">
  <a class="pb-btn pb-btn-repo" href="https://github.com/Nirban-A/python-oppe-solutions/tree/main/docs/oppe2/2026/may/set2" target="_blank">📁 GitHub</a>
</div>

???+ abstract "⚡ Quick Reference"
    **Function:** `analyze_containers(text, nums, flags, pair) -> dict`

    **Core idea:** One small operation per container type, collected into a dictionary with the six required keys.

    ```python
    def analyze_containers(text, nums, flags, pair):
        return {
            "suffix": text[-3:],
            "total_nums": sum(nums),
            "has_py": "py" in text,
            "set_size": len(flags),
            "second_in_tuple": pair[1],
            "middle_nums": nums[1:-1],
        }
    ```

    **Key rules:**
    - Last three characters: `text[-3:]`
    - Middle of the list: `nums[1:-1]` (a slice, so it is safe on short lists)
    - `"py" in text` is a case-sensitive substring test
    - Sets have no order or index, so use `len(flags)` for their size
    - Use the exact key names from the statement

---

## Problem Statement

!!! note "Problem"
    Write `analyze_containers(text, nums, flags, pair)` where `text` is a string, `nums` a list of integers, `flags` a set of strings and `pair` a tuple. Return a dictionary with these keys:

    - `"suffix"`: the last three characters of `text`
    - `"total_nums"`: the sum of `nums`
    - `"has_py"`: whether `"py"` occurs in `text` (boolean)
    - `"set_size"`: the number of elements in `flags`
    - `"second_in_tuple"`: the second value of `pair`
    - `"middle_nums"`: every element of `nums` except the first and the last

    `text` has at least 3 characters, `pair` has exactly 2 elements, and `nums` may be empty.

**Example:**

<div class="pb-io">
<div class="pb-io-block input">
<span class="pb-io-label">Call</span>
<pre><code>analyze_containers("pythonic", [5, 10, 15], {"on", "off"}, ("x", 9))</code></pre>
</div>
<div class="pb-io-block output">
<span class="pb-io-label">Output</span>
<pre><code>{
    "suffix": "nic",
    "total_nums": 30,
    "has_py": True,
    "set_size": 2,
    "second_in_tuple": 9,
    "middle_nums": [10]
}</code></pre>
</div>
</div>

---

## Understanding the problem

Each key is one operation on one container. Trace the example:

| Key | Container | Operation | Result |
|-----|-----------|-----------|--------|
| `suffix` | `"pythonic"` | `text[-3:]` | `"nic"` |
| `total_nums` | `[5, 10, 15]` | `sum(nums)` | `30` |
| `has_py` | `"pythonic"` | `"py" in text` | `True` |
| `set_size` | `{"on", "off"}` | `len(flags)` | `2` |
| `second_in_tuple` | `("x", 9)` | `pair[1]` | `9` |
| `middle_nums` | `[5, 10, 15]` | `nums[1:-1]` | `[10]` |

!!! insight "Why the empty list is safe"
    `nums` may be empty, and that breaks any approach based on indexing: `nums[1]` or `nums[-1]` raises `IndexError`. Slicing never raises, so `nums[1:-1]` gives `[]` for lists of length 0, 1 and 2 alike, and `sum([])` is `0`. The statement's warning about an empty list is a hint to use a slice.

| `nums` | `nums[1:-1]` | `sum(nums)` |
|--------|--------------|-------------|
| `[]` | `[]` | `0` |
| `[7]` | `[]` | `7` |
| `[7, 8]` | `[]` | `15` |
| `[1, 2, 3, 4, 5]` | `[2, 3, 4]` | `15` |

!!! insight "The `"py"` check is case-sensitive"
    `"py" in "pythonic"` is `True`, but `"py" in "Python"` is `False` because the capital `P` differs from `p`. The statement asks for `"py"` exactly, so do not lowercase the text first.

---

## Solution approaches

=== "Explanatory"

    ```python
    def analyze_containers(text: str, nums: list, flags: set, pair: tuple) -> dict:
        suffix = text[-3:]            # last three characters
        total_nums = sum(nums)        # 0 for an empty list
        has_py = "py" in text         # substring test, case-sensitive
        set_size = len(flags)         # sets have no index, only a size
        second_in_tuple = pair[1]     # index 1 is the second element
        middle_nums = nums[1:-1]      # drop first and last, safe for short lists

        return {
            "suffix": suffix,
            "total_nums": total_nums,
            "has_py": has_py,
            "set_size": set_size,
            "second_in_tuple": second_in_tuple,
            "middle_nums": middle_nums,
        }
    ```

=== "Pythonic"

    ```python
    def analyze_containers(text: str, nums: list, flags: set, pair: tuple) -> dict:
        return {
            "suffix": text[-3:],
            "total_nums": sum(nums),
            "has_py": "py" in text,
            "set_size": len(flags),
            "second_in_tuple": pair[1],
            "middle_nums": nums[1:-1],
        }
    ```

=== "Using lambda"

    ```python
    def analyze_containers(text: str, nums: list, flags: set, pair: tuple) -> dict:
        ops = {
            "suffix":          lambda: text[-3:],
            "total_nums":      lambda: sum(nums),
            "has_py":          lambda: "py" in text,
            "set_size":        lambda: len(flags),
            "second_in_tuple": lambda: pair[1],
            "middle_nums":     lambda: nums[1:-1],
        }
        return {key: compute() for key, compute in ops.items()}
    ```

    Each key maps to a small function that is called to fill in the value.

---

## Key takeaways

<div class="pb-cards">

<div class="pb-card">
<div class="pb-card-num">01</div>
<h4>Negative slices count from the end</h4>
<p><code>text[-3:]</code> starts three characters from the end and runs to the end, and <code>nums[1:-1]</code> starts at index 1 and stops before the last element. Both work on any length without checking it first.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">02</div>
<h4>Slices are safe, indexes are not</h4>
<p>Indexing past the end raises <code>IndexError</code>, but an out-of-range slice quietly returns a shorter or empty result. Prefer a slice whenever the container might be empty or short.</p>
</div>

<div class="pb-card">
<div class="pb-card-num">03</div>
<h4>Know what each container supports</h4>
<p>Strings, lists and tuples are ordered, so they can be indexed and sliced. Sets are unordered, so there is no <code>flags[0]</code>; use <code>len()</code>, <code>in</code>, or iteration instead.</p>
</div>

</div>
