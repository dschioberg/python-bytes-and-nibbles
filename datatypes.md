### **Python Data Structures & Utilities Cheat Sheet**

#### **Overview: Mutability**
*   **Mutable (Changeable):** Lists, Dictionaries, Sets.
*   **Immutable (Unchangeable):** Tuples, Strings, Integers, Floats, Booleans.

---

### **1. Lists (`list`)**
*Ordered, mutable sequences of objects.*

**Creation**
*   **Empty:** `my_list = []` or `list()`
*   **Literal:** `my_list = [1, 2, "a"]`
*   **Conversion:** `list('cat')` $\rightarrow$ `['c', 'a', 't']`

**Modifying Items**
*   **Append:** `list.append(item)` (Adds to end)
*   **Insert:** `list.insert(index, item)` (Adds at specific position)
*   **Extend:** `list.extend(other_list)` or `list + other_list` (Merges lists)
*   **Update:** `list[index] = new_value`
*   **Remove by Index:** `del list[index]` or `list.pop(index)` (pop returns the item)
*   **Remove by Value:** `list.remove(value)` (Removes first occurrence)
*   **Clear:** `list.clear()` (Removes all items)

**Access & Slicing**
*   **Index:** `list` (First item), `list[-1]` (Last item)
*   **Slice:** `list[start:stop:step]`
    *   `list[1:5]` (Index 1 up to 5)
    *   `list[::-1]` (Reverses list)
    *   `list[::2]` (Every other element)

**Sorting & Search**
*   `list.sort()`: Sorts **in-place** (modifies original).
*   `sorted(list)`: Returns a **new** sorted copy.
*   `list.reverse()`: Reverses **in-place**.
*   `value in list`: Returns `True` if exists.
*   `list.index(value)`: Returns index of first occurrence.
*   `list.count(value)`: Counts occurrences.

---

### **2. Tuples (`tuple`)**
*Ordered, immutable sequences. Uses less memory than lists.*

**Creation**
*   **Literal:** `tup = (1, 2)` or `tup = 1, 2`
*   **Singleton:** `tup = (1,)` (Comma required for single item)
*   **Conversion:** `tuple()`

**Usage**
*   **Unpacking:** `a, b = (1, 2)`
*   **Swap Variables:** `a, b = b, a`
*   **Extended Unpacking:** `a, b, *rest = (1, 2, 3, 4)` $\rightarrow$ `rest` is ``
*   **Immutability:** Items cannot be changed (`tup = 5` raises Error), but mutable objects *inside* a tuple (like a list) can be modified.

---

### **3. Dictionaries (`dict`)**
*Key-Value pairs. Keys must be unique and hashable (immutable).*

**Creation**
*   **Literal:** `d = {'key': 'val', 'a': 1}`
*   **Constructor:** `d = dict(a=1, b=2)`
*   **From Sequence:** `dict([('a', 1), ('b', 2)])` (List of tuples)
*   **Zip:** `dict(zip(keys_list, values_list))`

**Access**
*   `d['key']`: Raises error if missing.
*   `d.get('key', default)`: Returns default (or None) if missing.
*   `key in d`: Checks for existence of key.

**Modification**
*   **Add/Update:** `d['key'] = value`
*   **Merge:** `d.update(other_dict)` or `d | other_dict` (Python 3.9+)
*   **Delete:** `del d['key']` or `d.pop('key')` (Returns value)
*   **Set Default:** `d.setdefault(key, default)` (Sets value only if key missing)

**Iteration**
*   `d.keys()`: Iterate keys.
*   `d.values()`: Iterate values.
*   `d.items()`: Iterate `(key, value)` tuples.

---

### **4. Sets (`set`)**
*Unordered collection of unique elements. Useful for math operations and removing duplicates.*

**Creation**
*   **Literal:** `s = {1, 2, 3}`
*   **Empty:** `s = set()` (Note: `{}` creates an empty dict)
*   **Conversion:** `set()` $\rightarrow$ `{1, 2}` (Duplicates removed)
*   **Frozen:** `frozenset()` (Immutable set)

**Operations**
*   **Add:** `s.add(item)`
*   **Remove:** `s.remove(item)` (Error if missing), `s.discard(item)` (No error)
*   **Union:** `a | b` or `a.union(b)` (All items)
*   **Intersection:** `a & b` or `a.intersection(b)` (Common items)
*   **Difference:** `a - b` (In A but not B)
*   **Symmetric Difference:** `a ^ b` (In A or B, but not both)
*   **Subset/Superset:** `a <= b`, `a >= b`

---

### **5. Comprehensions**
*Concise syntax for creating collections from iterables.*

*   **List Comprehension:**
    ```python
    [expression for item in iterable if condition]
    # Example: [x.upper() for x in names if len(x) > 2]
    ```
*   **Dictionary Comprehension:**
    ```python
    {key_expr: val_expr for item in iterable}
    # Example: {word: len(word) for word in words}
    ```
*   **Set Comprehension:**
    ```python
    {expr for item in iterable}
    ```
*   **Generator Expression:**
    ```python
    (expr for item in iterable) # Returns a generator object, not a tuple
    ```

---

### **6. Functions & Iteration Tools**

**Functions**
*   **Define:** `def name(arg, kwarg=default):`
*   **Return Multiple:** `return a, b` (Returns a tuple)
*   **Lambda:** `lambda x: x * 2` (Anonymous single-line function)
*   **Generators:** Use `yield` to return values one at a time (lazy evaluation).

**Built-in Helpers**
*   `enumerate(seq)`: Yields `(index, value)`.
*   `zip(seq1, seq2)`: Combines sequences into tuples `(a, b)`. Stops at shortest.
*   `itertools.zip_longest`: Zips but fills missing values with `None` (or fillvalue).
*   `reversed(seq)`: Iterates in reverse.

---

### **7. Strings & Formatting**

**Methods**
*   `s.split(delim)`: Breaks string into list.
*   `s.join(iterable)`: Joins list into string (`", ".join(list)`).
*   `s.strip()`: Removes whitespace.
*   `s.upper()`, `s.lower()`, `s.title()`.
*   `s.find(sub)`: Returns index or -1.

**Formatting**
*   **f-strings:** `f"Value is {x}"` (Most modern).
*   **Format method:** `"Value is {}".format(x)`.
*   **Template:** `Template("Hi $name").substitute(name="Bob")`.

---

### **8. Files & JSON**

**File Handling**
*   **Open:** `f = open("path", "r", encoding="utf-8")`
    *   Modes: `'r'` (read), `'w'` (write/overwrite), `'a'` (append), `'x'` (create), `'b'` (binary).
*   **Context Manager (Best Practice):**
    ```python
    with open("path") as f:
        data = f.read()
    # Automatically closes file
    ```

**JSON (`import json`)**
*   **Read from file:** `data = json.load(f)`
*   **Read from string:** `data = json.loads(json_string)`
*   **Write to file:** `json.dump(data, f)`
*   **Write to string:** `json_string = json.dumps(data)`

---

### **9. Copying**
*   **Assignment (`=`):** Copies reference only (changes affect both).
*   **Shallow Copy:** `list.copy()`, `list[:]`, or `copy.copy()`. Copies structure, but inner mutable objects are still shared.
*   **Deep Copy:** `copy.deepcopy()`. Recursively copies all objects (truly independent).
