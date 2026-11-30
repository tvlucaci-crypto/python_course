# Collections: cheat sheet

One page for the module, for when you need it. To read it in VS Code, open it and press Ctrl+Shift+V (Markdown preview). The mentor adds a part after each session.

## Lists and Tuples

### Which one?

| You have… | Use | Written as |
|---|---|---|
| many values of the same kind, in order, that can change | **list** | `[320.5, 185.0]` |
| the fields of one row | **tuple** | `("S07", "Brasov")`, one item: `("S07",)` |
| a small table | **list of tuples** | `[("S03", 1240.5), ("S07", 980.0)]` |

**Create a list:** `[320.5, 185.0]`, the empty list `[]`, or `list()` from any iterable: `list(range(1, 6))`, `list("S07")`, `list(store)`. **Create a tuple from a list:** `tuple(items)`.

### Change a list

| You want to… | Use | It returns |
|---|---|---|
| replace an item | `items[1] = 195.0` | |
| add one item at the end | `items.append(x)` | `None` |
| add one item at an index (the next items move to the right) | `items.insert(0, x)` | `None` |
| add each item of an iterable | `items.extend(iterable)` | `None` |
| remove the first item equal to a value | `items.remove(x)` (`ValueError` if there is none) | `None` |
| remove an item and use it | `items.pop()`, `items.pop(0)` | the item |
| make a copy | `backup = items.copy()` | a new list |
| keep only some items | a new list: a loop, an `if`, `append()` | |

### Answer a question

| You want… | Use |
|---|---|
| a part of the list | `items[:3]`, `items[-2:]` (the end is not included) |
| the number of items, the total | `len(items)`, `sum(items)` |
| the average | `sum(items) / len(items)` (check that the list is not empty) |
| the smallest, the largest | `min(items)`, `max(items)` |
| a sorted new list, the original unchanged | `sorted(items)`, `sorted(items, reverse=True)` |
| to sort the list itself | `items.sort()`, on its own line (it returns `None`) |
| the top 3 | `sorted(items, reverse=True)[:3]` |
| how many times a value appears | `items.count(x)` |
| the index of the first match | `items.index(x)`, after a check with `in` |

### Tuples, unpacking and `zip`

```python
store = ("S07", "Brasov", "Center")
store_id, city, region = store                 # unpacking: one variable per item

for store_id, revenue_eur in store_revenues:   # unpack each row of a list of tuples
    print(store_id, revenue_eur)

rows = list(zip(revenues_eur, store_ids, strict=True))   # two lists become rows, revenue first
top_3_rows = sorted(rows, reverse=True)[:3]              # sort by the first item, then take a slice
best_eur, best_store = max(rows)                         # max() and min() compare tuples too
```

Python compares tuples item by item, from the left. The second item decides only when the first items are equal. `reverse=True` reverses the whole comparison.

### Pitfalls

- `list(1, 2, 3)` raises a `TypeError`: `list()` takes one iterable. Write `[1, 2, 3]`.
- `items.insert(-1, x)` adds `x` before the last item, not at the end. To add at the end, use `append()`.
- `b = a` is not a copy: two variables refer to the same list. Use `b = a.copy()`.
- `copy()` is a shallow copy: with a list of lists, the inner lists are shared.
- `result = items.sort()` gives `None`. The same is true for `append()`, `insert()`, `extend()` and `remove()`.
- `items.append(["S02", "S03"])` adds **one** item, a list. `items.extend("S05")` adds `'S'`, `'0'`, `'5'`.
- Do not add or remove items while a `for` loop goes through the list: build a new list.
- `max([])` and `min([])` raise a `ValueError`. The average of an empty list raises a `ZeroDivisionError`.
- `sum()`, `min()` and `max()` raise a `TypeError` on a list with numbers and `None`, and `len()` counts `None`: remove the missing values first.
- Text sorts in lexicographic order: `"S10"` comes before `"S2"`.
- A slice takes exactly N rows, so a top-N can cut a tie.
- On a tie, `max()` of tuples returns the row with the larger second item.
- `("S07")` is a string. A tuple with one item needs a comma: `("S07",)`.
- `zip` without `strict=True` stops at the shortest list, with no error. `zip` pairs by position: a value missing in the middle moves the next values to the wrong rows, and `strict=True` detects this only when the lengths differ.
- `strict=True` raises the error when `zip` reaches the end of the shorter list: a loop has already processed the rows before it.

## Git: a new repository for each module

Clone it once into your `python_course` folder, **next to** `python_intro` (not inside it): **Clone Repository** with `https://gitlab.com/wantsome/python/mastery_data_2026_series_3/collections.git`. Create your branch with the same name as before, and **Publish Branch**. The routine of each session is the same as in `python_intro` (`git_basics.ipynb`, section 7.1, and `python_intro_cheatsheet.md`).
