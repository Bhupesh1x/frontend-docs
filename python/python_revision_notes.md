# Python Revision Notes 📘

> A comprehensive guide covering Python fundamentals with examples and practical tips.

---

## Table of Contents

1. [Variables](#1-variables)
2. [Functions](#2-functions)
   - [Basic Functions](#basic-functions)
   - [Parameters & Arguments](#parameters--arguments)
   - [Return Statement](#return-statement)
   - [Type Hints](#type-hints)
   - [Default Parameters](#default-parameters)
3. [Operators](#3-operators)
   - [Comparison Operators](#comparison-operators)
   - [Logical Operators](#logical-operators)
4. [Conditionals](#4-conditionals)
   - [If Statement](#if-statement)
   - [If-Else Statement](#if-else-statement)
   - [If-Elif-Else Statement](#if-elif-else-statement)
   - [Truthy & Falsy Values](#truthy--falsy-values)
5. [Loops](#5-loops)
   - [While Loop](#while-loop)
   - [For Loop](#for-loop)
   - [Nested Loops](#nested-loops)
   - [Loop Control (break, continue, pass)](#loop-control-break-continue-pass)
6. [Strings](#6-strings)
   - [String Basics](#string-basics)
   - [String Indexing](#string-indexing)
   - [String Concatenation](#string-concatenation)
   - [String Slicing](#string-slicing)
   - [Reverse a String](#reverse-a-string)
   - [String Immutability](#string-immutability)
   - [String Formatting](#string-formatting)
7. [Lists](#7-lists)
   - [List Basics](#list-basics)
   - [List Operations](#list-operations)
   - [Looping Through Lists](#looping-through-lists)
   - [Built-in List Functions](#built-in-list-functions)
   - [List Methods (append, pop, insert)](#list-methods-append-pop-insert)
   - [Finding Elements](#finding-elements)
   - [List Slicing](#list-slicing)
   - [Negative Indexing](#negative-indexing)
8. [Tuples](#8-tuples)
9. [Sets](#9-sets)
10. [Dictionaries](#10-dictionaries)
    - [Dictionary Basics](#dictionary-basics)
    - [Dictionary Operations](#dictionary-operations)
    - [Looping Through Dictionaries](#looping-through-dictionaries)
11. [User Input](#11-user-input)
12. [Error Handling](#12-error-handling)
13. [Quick Reference Cheat Sheet](#13-quick-reference-cheat-sheet)

---

## 1. Variables

Variables store data values. Python has no command for declaring a variable — it's created the moment you assign a value.

```python
message = "Hello world"
name = "Alice"
age = 25
price = 19.99
is_active = True

print(message)  # Hello world
```

**Key Points:**
- No need to declare variable type
- Python infers the type automatically
- Variable names are case-sensitive (`name` ≠ `Name`)

---

## 2. Functions

### Basic Functions

Functions are reusable blocks of code defined using the `def` keyword.

```python
def greet():
    print("Hello world")

def say_goodbye():
    print("Goodbye!")

# Calling functions
greet()        # Hello world
say_goodbye()  # Goodbye!
```

> ⚠️ **Important:** Functions must be defined before they are called!

```python
# This will cause an error:
# print_numbers(10)  # ❌ Error - function not defined yet

def print_numbers(n):
    print(n)

print_numbers(10)  # ✅ Works
```

---

### Parameters & Arguments

**Parameter**: Variable in the function definition  
**Argument**: Actual value passed when calling the function

```python
def farewell(name):  # 'name' is a parameter
    print("Goodbye " + name)

farewell("Alice")  # "Alice" is an argument
farewell("Bob")
```

**Multiple Parameters:**

```python
def two_sum(a, b):
    print(a + b)

def three_sum(a, b, c):
    print(a + b + c)

two_sum(1, 2)      # 3
three_sum(1, 2, 5) # 8
```

---

### Return Statement

Use `return` to send a value back from the function.

```python
def product(a, b):
    return a * b

result = product(5, 3)
print(result)         # 15
print(product(8, 2))  # 16
```

---

### Type Hints

Type hints improve code readability. They're **optional** and Python doesn't enforce them.

```python
def product(a: int, b: int) -> int:
    return a * b

def print_value(text: str) -> None:
    print(text)

# Python won't throw an error even if types don't match
print_value(4)        # 4 (works, but not recommended)
print_value("Hello")  # Hello
```

**Common Type Hints:**
| Type | Example |
|------|---------|
| `int` | `age: int = 25` |
| `float` | `price: float = 19.99` |
| `str` | `name: str = "Alice"` |
| `bool` | `is_active: bool = True` |
| `None` | `-> None` (function returns nothing) |
| `List[int]` | `nums: List[int] = [1, 2, 3]` |

---

### Default Parameters

Provide default values for parameters that can be optionally overridden.

```python
def greet(name, punctuation="!"):
    print("Hello " + name + punctuation)

greet("World", "!")  # Hello World!
greet("World")       # Hello World! (uses default)
greet("World", "?")  # Hello World?
```

---

## 3. Operators

### Comparison Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `==` | Equal to | `5 == 5` → `True` |
| `!=` | Not equal to | `5 != 3` → `True` |
| `<` | Less than | `3 < 5` → `True` |
| `>` | Greater than | `5 > 3` → `True` |
| `<=` | Less than or equal | `5 <= 5` → `True` |
| `>=` | Greater than or equal | `5 >= 3` → `True` |

```python
def check_equal(a, b):
    return a == b

def check_less_than(a, b):
    return a < b

print(check_equal(5, 5))     # True
print(check_less_than(3, 5)) # True
```

### Logical Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `and` | Both conditions true | `True and False` → `False` |
| `or` | At least one true | `True or False` → `True` |
| `not` | Negation | `not True` → `False` |

```python
x = 5
if x > 0 and x < 10:
    print("Single digit positive")
```

---

## 4. Conditionals

### If Statement

Execute code only when a condition is `True`.

```python
def is_balance_low(balance: int) -> None:
    if balance <= 100:
        print("Warning: Low balance.")

is_balance_low(99)   # Warning: Low balance.
is_balance_low(100)  # Warning: Low balance.
is_balance_low(101)  # (nothing printed)
```

**Scope:** Variables inside `if` statements follow the scope they're defined in.

```python
message = "Hello"

if message:
    message = "Changed"

print(message)  # Changed (global scope modified)
```

---

### If-Else Statement

```python
def get_min(a: int, b: int) -> int:
    if a <= b:
        return a
    else:
        return b

print(get_min(10, 11))  # 10
print(get_min(5, -7))   # -7
print(get_min(20, 20))  # 20
```

---

### If-Elif-Else Statement

Handle multiple conditions with `elif` (else if).

```python
def check_range(num: int) -> str:
    if num < 0:
        return "Negative"
    elif num == 0:
        return "Zero"
    elif num > 0 and num < 10:
        return "Positive single digit"
    else:
        return "Positive multi digit"

print(check_range(-10))   # Negative
print(check_range(0))     # Zero
print(check_range(9))     # Positive single digit
print(check_range(1000))  # Positive multi digit
```

---

### Truthy & Falsy Values

Python evaluates non-boolean values as boolean in conditional contexts.

**Falsy Values (evaluate to `False`):**
| Value | Type |
|-------|------|
| `False` | Boolean |
| `None` | NoneType |
| `0` | Integer |
| `0.0` | Float |
| `""` | Empty string |
| `[]` | Empty list |
| `{}` | Empty dict |
| `set()` | Empty set |
| `()` | Empty tuple |

**Truthy Values (evaluate to `True`):**
- `True`
- Any non-zero number
- Any non-empty string
- Any non-empty collection

```python
x = 1
if x:
    print("Truthy!")  # Prints

x = ""
if x:
    print("Truthy!")  # Does NOT print (empty string is falsy)

# Practical use
items = []
if not items:
    print("List is empty")
```

---

## 5. Loops

### While Loop

Repeats while condition is `True`.

```python
# Print 0 to 9
i = 0
while i < 10:
    print(i)
    i = i + 1  # or i += 1

# Print multiples of 10 (10 to 90)
i = 10
while i <= 90:
    print(i)
    i += 10
```

---

### For Loop

Iterate over a sequence using `range()`.

```python
# Basic: 0 to 12
for i in range(13):
    print(i)

# Start and end: 10 to 20
for i in range(10, 21):
    print(i)

# With step: 0, 2, 4, 6, 8
for i in range(0, 10, 2):
    print(i)

# Reverse: 10 to 1
for i in range(10, 0, -1):
    print(i)

# Using reversed()
for i in reversed(range(10, 21)):
    print(i)  # 20 to 10
```

**`range()` Syntax:**
```python
range(stop)              # 0 to stop-1
range(start, stop)       # start to stop-1
range(start, stop, step) # start to stop-1, incrementing by step
```

---

### Nested Loops

```python
for i in range(4):        # 0 to 3
    for j in range(4):    # 0 to 3 for each i
        print(i, j)

# Output: (0,0), (0,1), (0,2), (0,3), (1,0), ..., (3,3)
```

---

### Loop Control (break, continue, pass)

| Statement | Effect |
|-----------|--------|
| `break` | Exit the loop entirely |
| `continue` | Skip to next iteration |
| `pass` | Do nothing (placeholder) |

```python
for i in range(8):
    if i == 3:
        continue  # Skip 3
    if i == 5:
        break     # Stop at 5
    print(i)

# Output: 0, 1, 2, 4

# pass example - placeholder for empty loop
for i in range(4):
    pass  # TODO: implement later
```

---

## 6. Strings

### String Basics

```python
text = "Hello"
print(len(text))  # 5
```

**Get longer word:**
```python
def get_longer_word(str1, str2):
    if len(str1) >= len(str2):
        return str1
    else:
        return str2

print(get_longer_word("yellow", "orange"))  # yellow
```

---

### String Indexing

Access individual characters using indices (0-based).

```python
my_str = "Hello"
print(my_str[0])  # H
print(my_str[1])  # e
print(my_str[4])  # o

# Get last character
last_index = len(my_str) - 1
print(my_str[last_index])  # o

# Or use negative indexing
print(my_str[-1])  # o
```

**Loop through characters:**
```python
# Method 1: Using range
for i in range(len(my_str)):
    print(my_str[i])

# Method 2: Direct iteration (preferred)
for char in my_str:
    print(char)
```

---

### String Concatenation

Use `+` to join strings (creates a new string).

```python
str1 = "Hello"
str2 = "World!"
print(str1 + " " + str2)  # Hello World!
```

---

### String Slicing

Extract substrings using `[start:end]` syntax.

```python
text = "Hello, World!"

print(text[1:5])   # ello (index 1 to 4)
print(text[:5])    # Hello (start to 4)
print(text[7:])    # World! (7 to end)
print(text[:])     # Hello, World! (copy)
```

**Practical functions:**
```python
def first_n_characters(s: str, n: int) -> str:
    return s[:n]

def last_n_characters(s: str, n: int) -> str:
    return s[-n:]  # Using negative index

print(first_n_characters("LeetCode", 4))  # Leet
print(last_n_characters("LeetCode", 4))   # Code
```

---

### Reverse a String

Use slice with step `-1`.

```python
text = "Hello"

print(text[::-1])   # olleH
print(text[::1])    # Hello (normal)

def reverse_string(s: str) -> str:
    return s[::-1]

print(reverse_string("Python"))  # nohtyP
```

**Slice with step:** `string[start:end:step]`

---

### String Immutability

Strings **cannot be modified** in place. Operations create new strings.

```python
text = "Hello"
# text[0] = "J"  # ❌ TypeError: 'str' object does not support item assignment

# Instead, create a new string
text = "J" + text[1:]
print(text)  # Jello
```

**Remove a character:**
```python
def remove_fourth_char(s):
    return s[:3] + s[4:]

print(remove_fourth_char("LeetCode"))  # LeeCde
```

---

### String Formatting

**Method 1: `.format()`**
```python
name = "Alice"
age = 28

# Basic
text = "Hi {}, You are {} years old".format(name, age)

# With position
text = "Hi {1}, You are {0} years old".format(age, name)
```

**Method 2: f-strings (Recommended)** ⭐
```python
name = "Alice"
age = 28

text = f"Hi {name}, You are {age} years old"
print(text)  # Hi Alice, You are 28 years old

# Can include expressions
print(f"Next year: {age + 1}")
```

**Method 3: `join()` for lists**
```python
words = ["ab", "cd", "ef"]
print("".join(words))   # abcdef
print("-".join(words))  # ab-cd-ef
```

---

## 7. Lists

### List Basics

Lists are ordered, mutable collections (like arrays in other languages).

```python
my_list = [1, 2, 3, 4]
print(len(my_list))  # 4
print(my_list[0])    # 1
print(my_list[2])    # 3

# Mixed types allowed
mixed = [1, "hello", True, None, [1, 2]]
```

---

### List Operations

**Check membership with `in`:**
```python
my_list = [1, 2, 3, 4]

if 4 in my_list:
    print("Found!")

if 5 not in my_list:
    print("Not found!")

# Functions
def is_empty(lst):
    return len(lst) == 0

def contains(lst, element):
    return element in lst
```

---

### Looping Through Lists

```python
my_list = [1, 2, 4, 3, 5]

# Method 1: Using range (when you need index)
for i in range(len(my_list)):
    print(i, my_list[i])

# Method 2: Direct iteration (preferred)
for item in my_list:
    print(item)

# Method 3: enumerate (index + value)
for i, item in enumerate(my_list):
    print(i, item)
```

**Count occurrences:**
```python
def count_x(nums, x):
    count = 0
    for num in nums:
        if num == x:
            count += 1
    return count

print(count_x([1, 2, 5, 4, 5], 5))  # 2
```

---

### Built-in List Functions

```python
nums = [1, 2, 4, 3, 5]

print(sum(nums))  # 15 (total)
print(min(nums))  # 1 (minimum)
print(max(nums))  # 5 (maximum)
print(len(nums))  # 5 (length)
```

**Manual implementations:**
```python
def get_sum(nums):
    total = 0
    for num in nums:
        total += num
    return total

def get_max(nums):
    max_num = nums[0]
    for num in nums:
        if num > max_num:
            max_num = num
    return max_num

def get_min(nums):
    min_num = nums[0]
    for num in nums:
        if num < min_num:
            min_num = num
    return min_num
```

---

### List Methods (append, pop, insert)

```python
my_list = [1, 2, 3, 4]

# append: Add to end
my_list.append(5)
print(my_list)  # [1, 2, 3, 4, 5]

# pop: Remove from end (default) or specific index
my_list.pop()     # Removes 5 → [1, 2, 3, 4]
my_list.pop(0)    # Removes at index 0 → [2, 3, 4]

# insert: Add at specific index
my_list.insert(1, 7)  # Insert 7 at index 1 → [2, 7, 3, 4]
```

| Method | Action | Returns |
|--------|--------|---------|
| `append(x)` | Add x to end | `None` |
| `pop()` | Remove & return last | Removed item |
| `pop(i)` | Remove & return at index i | Removed item |
| `insert(i, x)` | Insert x at index i | `None` |
| `remove(x)` | Remove first occurrence of x | `None` |
| `reverse()` | Reverse in place | `None` |
| `sort()` | Sort in place | `None` |

---

### Finding Elements

```python
my_list = [1, 2, 3, 4, 3]

# index() - returns first occurrence (raises ValueError if not found)
print(my_list.index(3))  # 2
# print(my_list.index(10))  # ❌ ValueError

# Safe find function
def find_index(nums, target):
    for i in range(len(nums)):
        if nums[i] == target:
            return i
    return -1

print(find_index(my_list, 3))   # 2
print(find_index(my_list, 10))  # -1
```

---

### List Slicing

Same syntax as strings: `list[start:end:step]`

```python
my_list = [1, 2, 3, 4, 5]

print(my_list[1:3])   # [2, 3]
print(my_list[:3])    # [1, 2, 3]
print(my_list[2:])    # [3, 4, 5]
print(my_list[::-1])  # [5, 4, 3, 2, 1] (reversed)
```

---

### Negative Indexing

Access elements from the end.

```python
my_list = [1, 2, 3, 4, 5]

print(my_list[-1])  # 5 (last)
print(my_list[-2])  # 4 (second last)
print(my_list[-3:]) # [3, 4, 5] (last 3)

def get_last_three(nums):
    return nums[-3:]
```

---

### Sorting & Reversing

```python
nums = [5, 4, 7, 3, 8]

# In-place reverse
nums.reverse()
print(nums)  # [8, 3, 7, 4, 5]

# Sorting
nums.sort()              # Ascending: [3, 4, 5, 7, 8]
nums.sort(reverse=True)  # Descending: [8, 7, 5, 4, 3]

# Non-mutating alternatives
reversed_copy = nums[::-1]
sorted_copy = sorted(nums)
```

---

### Unpacking (Destructuring)

```python
a, b, c = [1, 2, 3]
print(a, b, c)  # 1 2 3

# Multiple assignment
x, y = 10, 20
x, y = y, x  # Swap!
```

---

### Create List of Fixed Size

```python
# List of 4 zeros
arr = [0] * 4
print(arr)  # [0, 0, 0, 0]

# List of 3 empty strings
arr = [""] * 3
print(arr)  # ["", "", ""]
```

---

## 8. Tuples

Tuples are **immutable** ordered collections. Use `()` to define them.

```python
my_tuple = (4, 5, 6)
print(my_tuple)     # (4, 5, 6)
print(my_tuple[0])  # 4
print(my_tuple[1])  # 5

# Cannot modify!
# my_tuple[0] = 3  # ❌ TypeError
```

**Use cases:**
- Store related data that shouldn't change
- Return multiple values from functions
- Dictionary keys (since they're immutable)

```python
def create_pair(name: str, age: int):
    return (name, age)

person = create_pair("Alice", 25)
print(person)  # ("Alice", 25)

# Unpacking
name, age = create_pair("Bob", 30)
```

**Tuple vs List:**
| Feature | Tuple | List |
|---------|-------|------|
| Syntax | `()` | `[]` |
| Mutable | ❌ No | ✅ Yes |
| Use for | Fixed data | Dynamic data |
| Performance | Faster | Slower |

---

## 9. Sets

Sets are **unordered** collections of **unique** elements.

```python
my_set = {1, 2, 3}
print(my_set)  # {1, 2, 3}

# Duplicates ignored
my_set = {1, 2, 2, 3, 3, 3}
print(my_set)  # {1, 2, 3}

# Empty set (NOT {} - that's an empty dict!)
my_set = set()
```

**Set Operations:**
```python
my_set = {1, 2, 3}

# Add element
my_set.add(4)
print(my_set)  # {1, 2, 3, 4}

# Remove element (raises KeyError if not found)
my_set.remove(2)
print(my_set)  # {1, 3, 4}

# Check membership (very fast - O(1))
print(1 in my_set)  # True
print(5 in my_set)  # False
```

**Convert between list and set:**
```python
# Remove duplicates from list
my_list = [1, 2, 3, 1, 4, 5, 3, 2]
unique = list(set(my_list))
print(unique)  # [1, 2, 3, 4, 5]
```

**Practical: Check for duplicates**
```python
def has_duplicates(words):
    seen = set()
    for word in words:
        if word in seen:
            return True
        seen.add(word)
    return False

print(has_duplicates(["a", "b", "a"]))  # True
print(has_duplicates(["a", "b", "c"]))  # False
```

---

## 10. Dictionaries

### Dictionary Basics

Dictionaries store **key-value pairs**. Similar to objects in JavaScript.

```python
# Method 1: Direct initialization
my_dict = {"Alice": 25, "Bob": 13, "Charlie": 33}

# Method 2: Empty dict then add
my_dict = {}
my_dict["Alice"] = 25
my_dict["Bob"] = 13

# Access values
print(my_dict["Alice"])  # 25
```

**Creating dictionaries from data:**
```python
def list_to_dict(words):
    result = {}
    for i in range(len(words)):
        result[words[i]] = i
    return result

print(list_to_dict(["a", "b", "c"]))  # {"a": 0, "b": 1, "c": 2}
```

---

### Dictionary Operations

```python
my_dict = {"a": 1, "b": 2, "c": 3}

# Access value
print(my_dict["a"])  # 1

# Update value (or add new key)
my_dict["a"] = 10
my_dict["d"] = 4

# Check if key exists
print("a" in my_dict)  # True
print("z" in my_dict)  # False

# Remove key
my_dict.pop("a")       # Removes "a", returns 1
my_dict.pop("z", None) # Safe remove (no error if missing)

# Get with default
value = my_dict.get("z", 0)  # Returns 0 if "z" not found
```

**Values can be any type:**
```python
my_dict = {
    "numbers": [1, 2, 3],
    "nested": {"x": 1, "y": 2},
    "unique": {4, 5, 6}
}
```

---

### Looping Through Dictionaries

```python
my_dict = {"a": 1, "b": 2, "c": 3}

# Loop through keys
for key in my_dict:
    print(key, my_dict[key])

# Loop through key-value pairs (preferred)
for key, value in my_dict.items():
    print(key, value)

# Loop through values only
for value in my_dict.values():
    print(value)

# Get all keys/values as lists
keys = list(my_dict.keys())     # ["a", "b", "c"]
values = list(my_dict.values()) # [1, 2, 3]
```

**Character frequency counter:**
```python
def count_chars(word: str) -> dict:
    count = {}
    for char in word:
        if char not in count:
            count[char] = 1
        else:
            count[char] += 1
    return count

print(count_chars("hello"))  # {"h": 1, "e": 1, "l": 2, "o": 1}
```

---

## 11. User Input

### Reading Input

```python
# Basic input (always returns string)
name = input("Enter your name: ")
print(f"Hello, {name}!")

# Convert to other types
age = int(input("Enter your age: "))
price = float(input("Enter price: "))
```

### Parsing Multiple Values

```python
# Split comma-separated input
values = input("Enter numbers: ").split(",")
# Input: "1,2,3" → ["1", "2", "3"]

# Convert to integers
def read_integers():
    text = input("Enter numbers (comma-separated): ")
    parts = text.split(",")
    
    numbers = []
    for part in parts:
        numbers.append(int(part))
    
    return numbers

# Using list comprehension (advanced)
numbers = [int(x) for x in input().split(",")]
```

---

## 12. Error Handling

Use `try-except` to handle exceptions gracefully.

```python
def divide(a: str, b: str) -> None:
    try:
        a_int = int(a)
        b_int = int(b)
        result = a_int / b_int
        print(result)
    except ZeroDivisionError:
        print("Cannot divide by zero!")
    except ValueError:
        print("Invalid number format!")
    except Exception as error:
        print(f"An error occurred: {error}")

divide("10", "2")           # 5.0
divide("10", "0")           # Cannot divide by zero!
divide("10", "not a num")   # Invalid number format!
```

**Common Exceptions:**
| Exception | When it occurs |
|-----------|----------------|
| `ValueError` | Invalid value conversion |
| `ZeroDivisionError` | Division by zero |
| `IndexError` | Index out of range |
| `KeyError` | Dict key not found |
| `TypeError` | Wrong type operation |

---

## 13. Quick Reference Cheat Sheet

### Data Types
```python
integer    = 42
floating   = 3.14
string     = "hello"
boolean    = True
none_type  = None
my_list    = [1, 2, 3]
my_tuple   = (1, 2, 3)
my_set     = {1, 2, 3}
my_dict    = {"a": 1}
```

### Common Operations
```python
# Length
len("hello")     # 5
len([1, 2, 3])   # 3

# Type conversion
int("42")        # 42
str(42)          # "42"
float("3.14")    # 3.14
list("abc")      # ["a", "b", "c"]
set([1, 1, 2])   # {1, 2}

# String operations
"hello".upper()          # "HELLO"
"HELLO".lower()          # "hello"
"  hi  ".strip()         # "hi"
"a,b,c".split(",")       # ["a", "b", "c"]
"-".join(["a", "b"])     # "a-b"
"hello".replace("l", "x")# "hexxo"
"hello".startswith("he") # True
"hello".endswith("lo")   # True

# List operations
[1, 2] + [3, 4]          # [1, 2, 3, 4]
[0] * 3                  # [0, 0, 0]
sorted([3, 1, 2])        # [1, 2, 3]
```

### Control Flow Templates
```python
# If-elif-else
if condition1:
    pass
elif condition2:
    pass
else:
    pass

# For loop
for item in collection:
    pass

for i in range(start, stop, step):
    pass

# While loop
while condition:
    pass

# Try-except
try:
    risky_operation()
except SpecificError:
    handle_error()
```

### Useful Patterns
```python
# Swap variables
a, b = b, a

# Check empty
if not my_list:
    print("Empty!")

# Get with default
value = my_dict.get("key", default_value)

# List comprehension
squares = [x**2 for x in range(10)]

# Dict comprehension
square_dict = {x: x**2 for x in range(5)}

# Enumerate (index + value)
for i, item in enumerate(my_list):
    print(i, item)
```

---

## 📌 Tips & Common Pitfalls

1. **Indentation matters!** Use consistent 4 spaces (not tabs).

2. **Strings are immutable** - operations create new strings.

3. **Lists are mutable** - methods like `append()` modify in place.

4. **`range(n)` goes from 0 to n-1**, not n.

5. **Empty dict is `{}`, empty set is `set()`** (not `{}`).

6. **Use `in` to check membership** - it's readable and efficient.

7. **f-strings are the modern way** to format strings.

8. **`is` vs `==`**: Use `==` for value comparison, `is` for identity (None check).
   ```python
   if x is None:    # Correct
   if x == None:    # Works but not preferred
   ```

9. **Loop directly over items** when you don't need the index:
   ```python
   # Preferred
   for item in my_list:
       print(item)
   
   # Only when you need index
   for i in range(len(my_list)):
       print(i, my_list[i])
   ```

10. **Use `enumerate()` when you need both index and value**.

---

*Happy Coding! 🐍*
