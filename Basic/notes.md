# 🐍 Python from Scratch — Complete Written Notes

A complete, beginner-to-intermediate written guide to Python. No prior programming experience required — start at **Chapter 0** and work forward, running the examples as you go.

> **Using this repo:**
> - Follow this file top-to-bottom to learn Python from zero.
> - Practice with the runnable starter modules in `Basic/`:
>   - [01. Variables & Types](./01_variables_and_types)
>   - [02. Control Flow](./02_control_flow)
>   - [03. Collections](./03_collections)
>   - [04. Functions & Scope](./04_functions_and_scope)
>   - [05. File I/O & Exceptions](./05_file_handling_and_exceptions)
> - Standalone scripts in `Basic/`: [hello.py](./hello.py) · [turtle_test.py](./turtle_test.py) · [chatbot.py](./chatbot.py)
> - Ready for internals, concurrency, design patterns, databases, and networking? Continue to [Advanced Python Notes](../Advanced/notes.md).

---

## 📚 Table of Contents

- [0. Getting Started](#0-getting-started)
- [1. Variables, Data Types & Type Casting](#1-variables-data-types--type-casting)
- [2. Input, Output & String Formatting](#2-input-output--string-formatting)
- [3. Operators & Expressions](#3-operators--expressions)
- [4. Strings in Depth](#4-strings-in-depth)
- [5. Control Flow (Conditionals & Loops)](#5-control-flow-conditionals--loops)
- [6. Data Structures (Lists, Tuples, Sets, Dictionaries)](#6-data-structures-lists-tuples-sets-dictionaries)
- [7. Functions, Scope & Lambda](#7-functions-scope--lambda)
- [8. Comprehensions, Iterators & Generators](#8-comprehensions-iterators--generators)
- [9. Modules, Packages & Standard Library](#9-modules-packages--standard-library)
- [10. File Handling, JSON & CSV](#10-file-handling-json--csv)
- [11. Error & Exception Handling](#11-error--exception-handling)
- [12. Object-Oriented Programming (OOP) from Scratch](#12-object-oriented-programming-oop-from-scratch)
- [13. Virtual Environments, PEP 8 & Common Mistakes](#13-virtual-environments-pep-8--common-mistakes)
- [14. Practice Projects & Next Steps](#14-practice-projects--next-steps)

---

## 0. Getting Started

### What is Python?
Python is a **high-level, dynamically typed, interpreted** programming language designed for readability. Instead of braces `{}` and semicolons `;`, Python uses **indentation** (4 spaces) and newlines.

### How Python runs your code
```text
your_script.py  ──▶  Compiler (parses to bytecode .pyc)  ──▶  Python Virtual Machine (PVM)  ──▶  Output
```
- **CPython** is the standard implementation of Python.
- Because Python executes bytecode at runtime, you don't run a separate compile step like C or Java.

### Checking your installation & running code
```bash
# Check Python version
python3 --version

# Run a Python script
python3 hello.py

# Start the interactive REPL (exit with exit() or Ctrl+D)
python3
```

### Your first program
```python
# This is a single-line comment (ignored by Python)
print("Hello, Python!")
```

### Indentation matters
```python
# Correct: 4 spaces per block
if True:
    print("Inside the block")
    print("Still inside")
print("Outside the block")
```
Mixing tabs and spaces or indenting inconsistently raises an `IndentationError`.

### Comments & Docstrings
```python
# Single-line comment

"""
Multi-line string literal.
When placed as the first statement of a module, class, or function,
it becomes a docstring accessible via help() or .__doc__.
"""
```

---

## 1. Variables, Data Types & Type Casting

A **variable** is a name bound to an object in memory. In Python, variables do **not** have fixed types — objects do.

### Creating variables & naming rules
```python
age = 21
price = 99.50
name = "Akshit"
is_student = True
middle_name = None   # Represents "no value"
```
**Rules:**
- Must start with a letter or underscore (`_`), never a digit (`1name` is invalid).
- Case-sensitive (`Name` and `name` are different variables).
- Cannot be a Python keyword (`if`, `for`, `class`, `def`, `return`, `True`, `None`, etc.).
- **Convention (PEP 8):** use `snake_case` for variables/functions, `PascalCase` for classes, `UPPER_SNAKE_CASE` for constants (`MAX_RETRIES = 3`).

### Multiple & swapped assignment
```python
x, y, z = 1, 2, 3      # Tuple unpacking
a = b = 0              # Both point to 0
x, y = y, x            # Swap without a temp variable
```

### Core Built-in Data Types

| Type | Name | Example | Mutable? |
| :--- | :--- | :--- | :--- |
| `int` | Integer (arbitrary size) | `42`, `-7`, `1_000_000` | No |
| `float` | Floating-point number | `3.14`, `1e-3` | No |
| `complex` | Complex number | `2 + 3j` | No |
| `str` | Text (Unicode) | `"hello"`, `'world'` | No |
| `bool` | Boolean | `True`, `False` | No |
| `NoneType` | Absence of value | `None` | No |
| `list` | Ordered sequence | `[1, 2, 3]` | Yes |
| `tuple` | Ordered sequence | `(1, 2, 3)` | No |
| `set` | Unique unordered items | `{1, 2, 3}` | Yes |
| `dict` | Key-value mapping | `{"a": 1, "b": 2}` | Yes |
| `bytes` | Raw byte sequence | `b"abc"` | No |

> **Note:** Use underscores in large numbers for readability: `population = 1_400_000_000`.

### Checking types & memory identity
```python
x = 42
print(type(x))              # <class 'int'>
print(isinstance(x, int))   # True
print(isinstance(x, (int, float)))  # True (checks multiple types)
print(id(x))                # Unique object identity (address in CPython)
```
Prefer `isinstance()` over `type(x) == ...` because it works properly with inheritance.

### Type Casting (Conversion)
```python
# Explicit conversion
int("42")       # 42
int(3.9)        # 3  (truncates toward zero, does NOT round)
float("3.14")   # 3.14
str(100)        # "100"
bool(1)         # True
list("abc")     # ['a', 'b', 'c']
tuple([1, 2])   # (1, 2)
set([1, 1, 2])  # {1, 2}

# Implicit conversion
result = 3 + 2.5   # 5.5 (int promoted to float)
```

### Truthy & Falsy values
Every Python value can be tested as a boolean:
- **Falsy:** `False`, `None`, `0`, `0.0`, `0j`, `""`, `[]`, `()`, `{}`, `set()`
- **Truthy:** Almost everything else (`"0"`, `"False"`, `[0]`, `-1`, `True`)

```python
items = []
if not items:
    print("List is empty")
```

### Floating-point gotcha
```python
print(0.1 + 0.2)           # 0.30000000000000004
print(round(0.1 + 0.2, 2)) # 0.3

import math
print(math.isclose(0.1 + 0.2, 0.3))  # True
```
For money/exact decimals, use `from decimal import Decimal`.

---

## 2. Input, Output & String Formatting

### `print()`
```python
print("Hello")
print("A", "B", "C")                    # A B C
print("A", "B", "C", sep=" - ")         # A - B - C
print("Loading", end="...")             # No newline at end
print("Done!")                          # Loading...Done!
```

### `input()`
`input()` **always returns a `str`**. Convert it when you need numbers:
```python
name = input("Your name: ")
age = int(input("Your age: "))
print(f"Hi {name}, next year you will be {age + 1}.")
```

### f-Strings (modern standard, Python 3.6+)
```python
name = "Akshit"
score = 93.4567
big_num = 1234567

print(f"Name: {name}, Score: {score:.2f}")   # Name: Akshit, Score: 93.46
print(f"Big: {big_num:,}")                   # Big: 1,234,567
print(f"Ratio: {0.875:.1%}")                 # Ratio: 87.5%
print(f"{'left':<10}|{'mid':^10}|{'right':>10}")
print(f"Debug: {score=:.2f}")                # Debug: score=93.46  (Python 3.8+)
```

### Older formatting styles (good to recognize)
```python
"Hello, {}".format("World")
"Hello, {name}".format(name="World")
"Value: %.2f" % 3.14159
```

---

## 3. Operators & Expressions

### Arithmetic Operators
| Operator | Meaning | Example | Result |
| :---: | :--- | :--- | :--- |
| `+` | Addition | `7 + 3` | `10` |
| `-` | Subtraction | `7 - 3` | `4` |
| `*` | Multiplication | `7 * 3` | `21` |
| `/` | True division (always `float`) | `7 / 2` | `3.5` |
| `//` | Floor division | `7 // 2`, `-7 // 2` | `3`, `-4` |
| `%` | Modulo (remainder) | `7 % 2` | `1` |
| `**` | Exponentiation | `2 ** 10` | `1024` |

### Comparison & Chained Comparisons
`==`, `!=`, `<`, `<=`, `>`, `>=` return `True` or `False`.
Python lets you chain comparisons naturally:
```python
x = 5
print(1 < x < 10)   # True  (same as 1 < x and x < 10)
```

### Logical Operators (with Short-Circuiting)
- `and`: returns the **first falsy** operand, or the **last** operand.
- `or`: returns the **first truthy** operand, or the **last** operand.
- `not`: returns a `bool` (`not True` -> `False`).

```python
user_input = ""
display_name = user_input or "Guest"   # "Guest"
```

### Assignment & Walrus (`:=`) Operators
```python
x = 10
x += 5   # x = 15  (also -=, *=, /=, //=, %=, **=, &=, |=, ^=)

# Walrus operator (assign inside an expression, Python 3.8+)
if (n := len([1, 2, 3, 4])) > 3:
    print(f"Too long: {n} items")
```

### Identity (`is`) vs Equality (`==`)
- `==` checks if two objects have the **same value**.
- `is` checks if two names refer to the **exact same object in memory**.

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)     # True  (same contents)
print(a is b)     # False (two different list objects)

val = None
print(val is None)  # ALWAYS use `is None` / `is not None`
```

### Membership Operators
```python
print("py" in "python")      # True
print(5 not in [1, 2, 3])    # True
```

### Bitwise Operators
| Operator | Meaning | Example (`a=6 (110)`, `b=3 (011)`) |
| :---: | :--- | :--- |
| `&` | AND | `a & b` -> `2` (`010`) |
| `\|` | OR | `a \| b` -> `7` (`111`) |
| `^` | XOR | `a ^ b` -> `5` (`101`) |
| `~` | NOT | `~a` -> `-7` (`-(a+1)`) |
| `<<` | Left shift | `1 << 4` -> `16` |
| `>>` | Right shift | `16 >> 2` -> `4` |

### Precedence (High to Low)
1. `()` (parentheses)
2. `**` (right-associative: `2 ** 3 ** 2` == `2 ** 9` == `512`)
3. Unary `+x`, `-x`, `~x`
4. `*`, `/`, `//`, `%`
5. `+`, `-`
6. `<<`, `>>`
7. `&`, `^`, `|`
8. Comparisons, `in`, `not in`, `is`, `is not`
9. `not`
10. `and`
11. `or`

When in doubt, use parentheses.

---

## 4. Strings in Depth

Strings are **ordered, immutable sequences of Unicode characters**.

### Indexing & Slicing: `s[start : stop : step]`
```text
 String:   P   y   t   h   o   n
 +index:   0   1   2   3   4   5
 -index:  -6  -5  -4  -3  -2  -1
```
- `start` is **inclusive**, `stop` is **exclusive**.

```python
s = "Python"
s[0]       # 'P'
s[-1]      # 'n'
s[0:3]     # 'Pyt'
s[2:]      # 'thon'
s[:4]      # 'Pyth'
s[::2]     # 'Pto'
s[::-1]    # 'nohtyP'  (reverses the string)
```

### Immutability
```python
s = "hello"
# s[0] = "H"   # TypeError: 'str' object does not support item assignment
s = "H" + s[1:]  # "Hello" (creates a NEW string)
```

### Essential String Methods
```python
text = "  Hello, Python World!  "

text.strip()                  # "Hello, Python World!" (also lstrip / rstrip)
text.lower()                  # "  hello, python world!  "
text.upper()                  # "  HELLO, PYTHON WORLD!  "
text.title()                  # "  Hello, Python World!  "
text.replace("World", "Dev")  # "  Hello, Python Dev!  "

"a,b,c".split(",")            # ['a', 'b', 'c']
"-".join(["a", "b", "c"])     # "a-b-c"

"python".find("th")           # 2  (returns -1 if not found)
"banana".count("a")           # 3
"file.py".endswith(".py")     # True
"https://x.com".startswith("https://")  # True

"123".isdigit()               # True
"abc".isalpha()               # True
"abc123".isalnum()            # True
"   ".isspace()               # True
```
> Use `"-".join(parts)` instead of `s += part` inside a loop for large strings — `join` is $O(n)$, repeated concatenation can be slower.

### Escape Sequences & Raw Strings
```python
print("Line 1\nLine 2\tTabbed\\Backslash")
path = r"C:\Users\new\test.txt"   # Raw string: backslashes stay literal
```

---

## 5. Control Flow (Conditionals & Loops)

### `if` / `elif` / `else`
```python
score = 82

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(grade)  # B
```

### Ternary (Conditional Expression)
```python
status = "Adult" if age >= 18 else "Minor"
```

### Structural Pattern Matching (`match` / `case`, Python 3.10+)
```python
command = "quit"

match command:
    case "start":
        print("Starting...")
    case "stop" | "quit":
        print("Shutting down...")
    case _:
        print("Unknown command")
```

### `for` Loops
```python
# range(stop), range(start, stop), range(start, stop, step)
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(10, 0, -2):  # 10, 8, 6, 4, 2
    print(i)

# Iterate directly over elements (Pythonic!)
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# Index + value with enumerate()
for idx, fruit in enumerate(fruits, start=1):
    print(f"{idx}. {fruit}")

# Iterate over two sequences together with zip()
names = ["Asha", "Rohan"]
scores = [91, 84]
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

### `while` Loops
```python
count = 3
while count > 0:
    print(count)
    count -= 1
print("Go!")
```

### `break`, `continue`, `pass`
- **`break`**: exits the nearest enclosing loop immediately.
- **`continue`**: skips the rest of the current iteration and jumps to the next.
- **`pass`**: does nothing (placeholder where syntax requires a statement).

```python
for n in range(10):
    if n % 2 == 0:
        continue       # skip even numbers
    if n > 7:
        break          # stop after 7
    print(n)           # prints 1, 3, 5, 7
```

### `for` / `else` and `while` / `else`
The `else` block runs **only if the loop finished normally (no `break`)**:
```python
target = 5
nums = [2, 4, 6, 8]

for n in nums:
    if n == target:
        print("Found!")
        break
else:
    print("Not found.")
```

---

## 6. Data Structures (Lists, Tuples, Sets, Dictionaries)

### Quick Comparison

| Type | Syntax | Ordered | Mutable | Duplicates | Typical Lookup |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `list` | `[1, 2]` | Yes | Yes | Yes | $O(n)$ |
| `tuple` | `(1, 2)` | Yes | No | Yes | $O(n)$ |
| `set` | `{1, 2}` | No | Yes | No | $O(1)$ avg |
| `dict` | `{"k": 1}` | Yes (3.7+) | Yes | Keys: No | $O(1)$ avg |

### 6.1 Lists (`list`)
```python
nums = [10, 20, 30]
nums.append(40)          # [10, 20, 30, 40]
nums.insert(1, 15)       # [10, 15, 20, 30, 40]
nums.extend([50, 60])    # adds multiple items

last = nums.pop()        # removes & returns 60
nums.remove(15)          # removes first matching value (ValueError if absent)
del nums[0]              # removes by index

nums.sort()              # sorts in place (returns None!)
nums.sort(reverse=True)
sorted_copy = sorted(nums)  # returns a NEW sorted list, original unchanged
nums.reverse()           # reverses in place
```
**Copying trap — aliasing vs shallow copy vs deep copy:**
```python
import copy

a = [[1, 2], [3, 4]]
alias = a                # SAME list object
shallow = a.copy()       # new outer list, inner lists still shared!
deep = copy.deepcopy(a)  # completely independent copy
```

### 6.2 Tuples (`tuple`)
```python
point = (10, 20)
single = (42,)    # Comma is REQUIRED for a 1-element tuple! (42) is just an int

# Unpacking
x, y = point
first, *middle, last = (1, 2, 3, 4, 5)  # first=1, middle=[2,3,4], last=5
```
Because tuples are immutable (when all their elements are hashable), they can be **dictionary keys** and **set elements**.

### 6.3 Sets (`set` & `frozenset`)
```python
empty_set = set()          # NOT {} — {} creates an empty dict!
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

a.add(10)
a.discard(99)              # safe remove (no error if missing)
# a.remove(99)             # raises KeyError if missing

print(a | b)   # Union: {1, 2, 3, 4, 5, 6, 10}
print(a & b)   # Intersection: {3, 4}
print(a - b)   # Difference: {1, 2, 10}
print(a ^ b)   # Symmetric difference: {1, 2, 5, 6, 10}

# Deduplicate a list (order not preserved with set alone)
unique = list(dict.fromkeys([3, 1, 2, 1, 3]))  # [3, 1, 2] (preserves order!)
```
`frozenset([1, 2, 3])` is an immutable set (hashable).

### 6.4 Dictionaries (`dict`)
```python
user = {"name": "Akshit", "age": 21, "city": "Delhi"}

user["name"]                 # "Akshit" (KeyError if missing)
user.get("email")            # None (safe!)
user.get("email", "N/A")     # "N/A"

user["role"] = "Developer"   # add / overwrite
user.setdefault("lang", "Python")  # set only if key is missing
removed = user.pop("city", None)

for key, value in user.items():
    print(f"{key}: {value}")

# Merging dicts (Python 3.9+)
defaults = {"theme": "dark", "font": 14}
custom = {"font": 16}
config = defaults | custom   # {"theme": "dark", "font": 16}
```

---

## 7. Functions, Scope & Lambda

Functions group reusable logic under a name.

### Defining, Calling & Returning
```python
def greet(name: str, greeting: str = "Hello") -> str:
    """Return a formatted greeting message."""
    return f"{greeting}, {name}!"

print(greet("Akshit"))                    # Hello, Akshit!
print(greet("Akshit", greeting="Hi"))     # Hi, Akshit!
```
- A function without a `return` statement returns `None`.
- Returning multiple values returns a tuple:
```python
def min_max(nums):
    return min(nums), max(nums)

lo, hi = min_max([4, 1, 9, 2])
```

### The Mutable Default Argument Trap ⚠️
```python
# BAD: default list is created ONCE and shared across every call!
def add_item_bad(item, target=[]):
    target.append(item)
    return target

# GOOD: use None as the default
def add_item(item, target=None):
    if target is None:
        target = []
    target.append(item)
    return target
```

### `*args`, `**kwargs`, `/` and `*`
```python
def summary(title, *args, verbose=False, **kwargs):
    print("Title:", title)
    print("Extra positional (tuple):", args)
    print("Verbose (keyword-only):", verbose)
    print("Extra keyword (dict):", kwargs)

summary("Report", 1, 2, 3, verbose=True, author="Akshit")
```
- Parameters **before `/`** are positional-only.
- Parameters **after `*`** are keyword-only.

### Variable Scope: the LEGB Rule
Python looks up names in this order:
1. **L**ocal — inside the current function
2. **E**nclosing — inside any outer nested function
3. **G**lobal — module top level
4. **B**uilt-in — `len`, `print`, `sum`, etc.

```python
count = 0

def increment():
    global count   # needed to rebind a global variable
    count += 1

def make_counter():
    n = 0
    def step():
        nonlocal n  # needed to rebind an enclosing variable
        n += 1
        return n
    return step
```

### Lambda, `sorted(key=...)`, `map()`, `filter()`
```python
square = lambda x: x * x
print(square(5))  # 25

students = [("Riya", 88), ("Aman", 95), ("Dev", 79)]
print(sorted(students, key=lambda s: s[1], reverse=True))

nums = [1, 2, 3, 4, 5]
evens = list(filter(lambda x: x % 2 == 0, nums))  # [2, 4]
doubled = list(map(lambda x: x * 2, nums))        # [2, 4, 6, 8, 10]
```
For readability, prefer list comprehensions over `map`/`filter` in most Python code.

### Recursion
A function that calls itself must always have a **base case** to stop:
```python
def factorial(n: int) -> int:
    if n <= 1:          # base case
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # 120
```

---

## 8. Comprehensions, Iterators & Generators

### Comprehensions
```python
# List comprehension
squares = [x ** 2 for x in range(6)]                 # [0, 1, 4, 9, 16, 25]
even_sq = [x ** 2 for x in range(10) if x % 2 == 0]  # [0, 4, 16, 36, 64]

# Dict comprehension
word_len = {w: len(w) for w in ["cat", "python"]}    # {'cat': 3, 'python': 6}

# Set comprehension
remainders = {x % 3 for x in range(10)}              # {0, 1, 2}

# Flattening a 2D list
matrix = [[1, 2], [3, 4], [5, 6]]
flat = [num for row in matrix for num in row]        # [1, 2, 3, 4, 5, 6]
```

### Iterators (`iter` / `next`)
```python
it = iter([10, 20])
print(next(it))        # 10
print(next(it))        # 20
print(next(it, None))  # None (default prevents StopIteration)
```

### Generators (`yield` & generator expressions)
Generators produce values **lazily** (one at a time), using almost zero memory even for huge streams:
```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for x in countdown(3):
    print(x)  # 3, 2, 1

# Generator expression (parentheses instead of brackets)
total = sum(x * x for x in range(1_000_000))
```

---

## 9. Modules, Packages & Standard Library

### Importing
```python
import math
import datetime as dt
from pathlib import Path
from random import randint, choice

print(math.sqrt(16))      # 4.0
print(randint(1, 6))      # random int 1..6 inclusive
```
Avoid `from module import *` — it pollutes your namespace and makes bugs harder to trace.

### `if __name__ == "__main__":`
Every file has a `__name__` variable:
- When run directly (`python3 app.py`), `__name__ == "__main__"`.
- When imported (`import app`), `__name__ == "app"`.

```python
def main():
    print("Running as a script")

if __name__ == "__main__":
    main()
```

### Package layout
```text
my_app/
├── __init__.py       # marks directory as a regular package
├── main.py
└── utils/
    ├── __init__.py
    └── helpers.py    # import via: from utils.helpers import ...
```

### Handy Standard Library Modules
| Module | Purpose |
| :--- | :--- |
| `math` / `statistics` | Math functions, trig, mean, median |
| `random` | Random numbers, shuffling, sampling |
| `datetime` | Dates, times, `timedelta` arithmetic |
| `pathlib` | Modern cross-platform file paths |
| `os` / `sys` / `shutil` | Environment vars, argv, copying/deleting files |
| `json` / `csv` | Structured text serialization |
| `re` | Regular expressions |
| `collections` | `Counter`, `defaultdict`, `deque`, `namedtuple` |
| `itertools` | `permutations`, `combinations`, `chain`, `groupby` |
| `functools` | `lru_cache`, `partial`, `reduce` |

```python
from collections import Counter, defaultdict

counts = Counter("banana")          # Counter({'a': 3, 'n': 2, 'b': 1})
groups = defaultdict(list)
groups["fruits"].append("apple")
```

---

## 10. File Handling, JSON & CSV

Always use `with open(...)` so Python closes the file automatically — even if an error happens.

### File Modes
| Mode | Meaning |
| :---: | :--- |
| `"r"` | Read (default; error if file missing) |
| `"w"` | Write (creates file or **overwrites** existing!) |
| `"a"` | Append (creates file or adds to end) |
| `"x"` | Exclusive create (error if file already exists) |
| `"b"` | Binary mode (e.g., `"rb"`, `"wb"` for images/PDFs) |

### Reading & Writing Text Files
```python
from pathlib import Path

# Writing
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("Line 1\n")
    f.write("Line 2\n")

# Reading line by line (memory safe for large files)
with open("notes.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())

# Modern shortcut with pathlib
p = Path("notes.txt")
content = p.read_text(encoding="utf-8")
```

### JSON
```python
import json

data = {"name": "Akshit", "skills": ["Python", "C", "Java"]}

# Write JSON file
with open("profile.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)

# Read JSON file
with open("profile.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)

# Convert to/from string
text = json.dumps(data)
parsed = json.loads(text)
```

### CSV
```python
import csv

rows = [{"name": "Asha", "score": 92}, {"name": "Rohan", "score": 85}]

with open("scores.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "score"])
    writer.writeheader()
    writer.writerows(rows)

with open("scores.csv", "r", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["name"], row["score"])
```

---

## 11. Error & Exception Handling

### Common Built-in Exceptions
- `SyntaxError`: invalid Python syntax (caught before running)
- `NameError`: variable name not defined
- `TypeError`: wrong type for operation (`"a" + 1`)
- `ValueError`: right type, bad value (`int("abc")`)
- `IndexError`: list/string index out of range
- `KeyError`: missing dictionary key
- `ZeroDivisionError`: dividing by `0`
- `FileNotFoundError`: opening a file that doesn't exist

### `try` / `except` / `else` / `finally`
```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num
except ValueError:
    print("Please enter a valid integer.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
except Exception as e:
    print(f"Unexpected error: {e}")
else:
    # Runs ONLY if no exception occurred
    print(f"Result = {result}")
finally:
    # Always runs (cleanup)
    print("Done.")
```
> Catch **specific** exceptions rather than bare `except:` so you don't silently hide bugs (like `KeyboardInterrupt`).

### Raising & Custom Exceptions
```python
class InsufficientFundsError(Exception):
    """Raised when a withdrawal exceeds the available balance."""

def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("Withdrawal amount must be positive.")
    if amount > balance:
        raise InsufficientFundsError(f"Short by {amount - balance}")
    return balance - amount
```

---

## 12. Object-Oriented Programming (OOP) from Scratch

OOP bundles **data (attributes)** and **behavior (methods)** into classes.

### Classes, Objects & `__init__`
```python
class BankAccount:
    bank_name = "PyBank"   # Class attribute (shared across all instances)

    def __init__(self, owner: str, balance: float = 0.0):
        self.owner = owner         # Instance attribute
        self._balance = balance    # Convention: single _ = internal use

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self._balance += amount

    @property
    def balance(self) -> float:    # Read-only computed/controlled attribute
        return self._balance

    def __repr__(self) -> str:     # Developer-friendly representation
        return f"BankAccount(owner={self.owner!r}, balance={self._balance})"

    def __str__(self) -> str:      # User-friendly representation
        return f"{self.owner}'s account: {self._balance:.2f}"

acc = BankAccount("Akshit", 500)
acc.deposit(250)
print(acc)          # Akshit's account: 750.00
print(acc.balance)  # 750
```

### Instance, Class & Static Methods
- **Instance method** (`self`): operates on a specific object.
- **`@classmethod`** (`cls`): operates on the class itself (great for alternative constructors).
- **`@staticmethod`**: plain utility function grouped inside the class.

### Inheritance & Polymorphism
```python
class Animal:
    def __init__(self, name: str):
        self.name = name

    def speak(self) -> str:
        return "..."

class Dog(Animal):
    def speak(self) -> str:
        return f"{self.name} says Woof!"

class Cat(Animal):
    def speak(self) -> str:
        return f"{self.name} says Meow!"

for pet in [Dog("Bruno"), Cat("Milo")]:
    print(pet.speak())   # Polymorphism: same method call, different behavior
```
Use `super().__init__(...)` when overriding `__init__` in a subclass.

### Abstraction with `abc`
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        pass

class Rectangle(Shape):
    def __init__(self, w: float, h: float):
        self.w = w
        self.h = h

    def area(self) -> float:
        return self.w * self.h
```

### Useful Magic (Dunder) Methods
| Method | Triggered by |
| :--- | :--- |
| `__init__` | Object creation `MyClass(...)` |
| `__str__` / `__repr__` | `print(obj)`, `str(obj)`, `repr(obj)` |
| `__len__` | `len(obj)` |
| `__eq__`, `__lt__` | `==`, `<` comparisons |
| `__add__` | `a + b` |
| `__enter__` / `__exit__` | `with obj:` context manager |

### `@dataclass` (less boilerplate for data containers)
```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p1 = Point(1, 2)
p2 = Point(1, 2)
print(p1)        # Point(x=1, y=2)
print(p1 == p2)  # True (auto-generated __eq__)
```

---

## 13. Virtual Environments, PEP 8 & Common Mistakes

### Virtual Environments (`venv`) & `pip`
Keep project dependencies isolated:
```bash
# Create virtual environment
python3 -m venv .venv

# Activate (macOS / Linux)
source .venv/bin/activate
# Activate (Windows PowerShell)
# .venv\Scripts\Activate.ps1

# Install & save dependencies
pip install requests
pip freeze > requirements.txt

# Recreate on another machine
pip install -r requirements.txt
```

### Common Beginner Mistakes
| Mistake | Fix |
| :--- | :--- |
| Using `=` instead of `==` in `if` | `if x == 5:` |
| Expecting `nums.sort()` to return a list | Use `sorted(nums)` for a new list; `nums.sort()` returns `None` |
| Modifying a list while iterating over it | Iterate over a copy (`for x in nums[:]:`) or build a new list |
| Mutable default argument (`def f(x=[]):`) | Use `None` and create the list inside the function |
| Using `== None` instead of `is None` | Always use `is None` / `is not None` |
| Creating an empty set with `{}` | Use `set()` (`{}` is an empty `dict`) |
| Shadowing built-ins (`list = [1, 2]`, `str = "hi"`) | Pick descriptive names like `items`, `text` |
| Not specifying `encoding="utf-8"` | Always pass `encoding="utf-8"` when opening text files |

### Quick PEP 8 Checklist
- 4 spaces per indentation level (no tabs)
- `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants
- 2 blank lines around top-level functions/classes
- Imports grouped at the top: standard library -> third-party -> local
- Keep lines readable (~79–100 chars) and names descriptive

---

## 14. Practice Projects & Next Steps

### Suggested Mini-Projects (in order)
1. **Number Guessing Game** — `random`, `input`, `while`, `if/elif/else`, `ValueError` handling.
2. **To-Do List CLI (JSON-backed)** — lists, dicts, functions, `json`, `try/except`.
3. **Expense Tracker (CSV export)** — `csv`, `datetime`, `collections.defaultdict`.
4. **Password Generator & Strength Checker** — `string`, `secrets`, comprehensions.
5. **Personal Quiz App (OOP)** — classes (`Question`, `Quiz`), reading questions from JSON.

### Where to go next in this repository
Once you're comfortable with Chapters 0–13, move on to the **[Advanced Python Notes](../Advanced/notes.md)** covering:
- C3 MRO, Metaclasses & Descriptors
- Decorators & Generators in depth
- Memory Management (`__slots__`, `weakref`, GC)
- Threading, Multiprocessing & `asyncio`
- Design Patterns, Testing & Logging
- Advanced Data Structures (`heapq`, `bisect`, `deque`)
- SQLite Transactions & Socket Networking
