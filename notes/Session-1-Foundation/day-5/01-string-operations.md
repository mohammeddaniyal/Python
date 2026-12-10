# CODE IMPACT
# Python Programming — Day 05
## String Operations
### Student Reference Guide

**Course:** Python & Django Backend Development  
**Topic:** String Methods, Searching, Splitting & Joining

---

# 1. Introduction

Python provides built-in string methods to manipulate and process text.

A string method performs an operation on a string and generally returns a new string or another result without modifying the original string.

```python
name = "daniyal"

print(name.upper())
```

Output:

```text
DANIYAL
```

**Remember:** Strings are immutable in Python.

---

# 2. Case Conversion Methods

These methods change the capitalization of strings.

| Method | Purpose |
|---|---|
| `upper()` | Converts all letters to uppercase. |
| `lower()` | Converts all letters to lowercase. |
| `title()` | Capitalizes the first letter of each word. |
| `capitalize()` | Capitalizes the first character of the string. |
| `swapcase()` | Reverses the case of alphabetic characters. |

### Example

```python
text = "python programming"

print(text.upper())
print(text.lower())
print(text.title())
print(text.capitalize())
```

Output:

```text
PYTHON PROGRAMMING
python programming
Python Programming
Python programming
```

---

# 3. Removing Whitespace

Whitespace includes spaces, tabs and newline characters.

| Method | Purpose |
|---|---|
| `strip()` | Removes whitespace from both ends. |
| `lstrip()` | Removes whitespace from the left side. |
| `rstrip()` | Removes whitespace from the right side. |

### Example

```python
name = "   Daniyal   "

print(name.strip())
print(name.lstrip())
print(name.rstrip())
```

Output:

```text
Daniyal
Daniyal   
   Daniyal
```

**Remember:** `strip()` does not remove spaces between words.

---

# 4. Replacing Text

### replace()

Replaces occurrences of one substring with another.

**Syntax:**

```python
string.replace(old, new)
```

Example:

```python
text = "I love Java"

result = text.replace("Java", "Python")

print(result)
```

Output:

```text
I love Python
```

We can also limit the number of replacements:

```python
text = "Java Java Java"

print(text.replace("Java", "Python", 2))
```

Output:

```text
Python Python Java
```

---

# 5. Searching Methods

Python provides methods to search for characters and substrings.

| Method | Purpose |
|---|---|
| `find()` | Returns the first matching position, or `-1` if not found. |
| `index()` | Returns the first matching position, but raises `ValueError` if not found. |
| `count()` | Counts occurrences of a substring. |
| `startswith()` | Checks whether a string starts with a given substring. |
| `endswith()` | Checks whether a string ends with a given substring. |

### Example

```python
text = "Python is easy. Python is powerful."

print(text.find("Python"))
print(text.index("easy"))
print(text.count("Python"))
print(text.startswith("Python"))
print(text.endswith("powerful."))
```

Output:

```text
0
10
2
True
True
```

### Important interview distinction

**find() vs index()**

Both return the position of a matching substring.

- `find()` returns `-1` when no match exists.
- `index()` raises a `ValueError` when no match exists.

---

# 6. Splitting Strings — split()

The `split()` method divides a string into smaller parts and returns a list.

**Syntax:**

```python
string.split(separator)
```

### Example 1: Splitting by spaces

```python
text = "Python is easy to learn"

words = text.split()

print(words)
```

Output:

```text
['Python', 'is', 'easy', 'to', 'learn']
```

When no separator is specified, Python splits on whitespace.

### Example 2: Splitting by comma

```python
students = "Ali,Ahmed,Sara"

result = students.split(",")

print(result)
```

Output:

```text
['Ali', 'Ahmed', 'Sara']
```

### Example 3: Limiting splits

```python
text = "Python is easy to learn"

print(text.split(" ", 2))
```

Output:

```text
['Python', 'is', 'easy to learn']
```

The second argument specifies the maximum number of splits.

---

# 7. Joining Strings — join()

The `join()` method combines multiple strings into one string using a separator.

**Syntax:**

```python
separator.join(iterable)
```

### Example

```python
students = ["Ali", "Ahmed", "Sara"]

result = ", ".join(students)

print(result)
```

Output:

```text
Ali, Ahmed, Sara
```

Other examples:

```python
words = ["Python", "is", "powerful"]

print(" ".join(words))
print("-".join(words))
```

Output:

```text
Python is powerful
Python-is-powerful
```

### split() vs join()

| split() | join() |
|---|---|
| Divides a string into parts. | Combines strings into one. |
| Returns a list. | Returns a string. |
| Uses a separator to divide. | Uses a separator to combine. |

---

# 8. Other Useful String Checks

Python provides additional methods to check the contents of a string.

| Method | Purpose |
|---|---|
| `isalpha()` | Returns True if all characters are alphabetic and the string is non-empty. |
| `isdigit()` | Returns True if all characters are digits and the string is non-empty. |
| `isalnum()` | Returns True if all characters are alphanumeric and the string is non-empty. |
| `isspace()` | Returns True if all characters are whitespace and the string is non-empty. |
| `islower()` | Checks whether all cased letters are lowercase. |
| `isupper()` | Checks whether all cased letters are uppercase. |

### Example

```python
print("Python".isalpha())
print("12345".isdigit())
print("Python123".isalnum())
print("   ".isspace())
print("hello".islower())
print("HELLO".isupper())
```

Output:

```text
True
True
True
True
True
True
```

**Important:** `isdigit()` is not a general-purpose validator for signed or decimal numbers. For example, `"-25".isdigit()` and `"25.5".isdigit()` both return `False`.

---

# 9. Important Points to Remember

1. String methods generally return results without changing the original string.
2. `strip()` removes whitespace only from the beginning and end.
3. `find()` returns `-1` if a substring is not found.
4. `index()` raises an error if a substring is not found.
5. `split()` converts a string into a list.
6. `join()` combines strings into a single string.
7. String searches are case-sensitive by default.
8. `replace()` returns a new string; save the result if you need to use it later.

---

# 10. Quick Interview Questions

1. What is the difference between `find()` and `index()`?
2. What is the difference between `split()` and `join()`?
3. What is the difference between `strip()`, `lstrip()` and `rstrip()`?
4. Does `replace()` modify the original string?
5. What does `count()` return?
6. What is the difference between `upper()` and `capitalize()`?
7. What does `isalnum()` check?
8. What happens when `find()` cannot locate a substring?
9. Why does `isdigit()` return False for `"12.5"`?
10. Are Python string methods case-sensitive?

---

# END OF DAY 05 — STRING OPERATIONS

**Code Impact**

*Learn. Build. Understand.*

**Next File:** String Formatting — f-strings and formatted output.