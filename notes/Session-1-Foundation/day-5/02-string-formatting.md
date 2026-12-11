# CODE IMPACT
# Python Programming — Day 05
## String Formatting
### Student Reference Guide — Part 2

**Course:** Python & Django Backend Development  
**Phase:** Python Fundamentals  
**Topic:** String Formatting and f-Strings

---

# 1. Introduction to String Formatting

String formatting means inserting variables and values into a string in a readable and structured way.

For example, suppose we have:

```python
name = "Daniyal"
age = 81
course = "Python"
```

We want to display:

```text
My name is Daniyal. I am 90 years old and learning Python.
```

Python provides different ways to format strings.

The most commonly used modern approach is **f-strings**.

---

# 2. f-Strings (Formatted String Literals)

An f-string allows us to insert variables and expressions directly inside a string.

### Syntax

```python
f"Text {variable}"
```

We write `f` before the opening quotation mark and put variables inside curly braces `{}`.

### Example

```python
name = "Daniyal"
age = 90

message = f"My name is {name} and I am {age} years old."

print(message)
```

Output:

```text
My name is Daniyal and I am 90 years old.
```

### Important points

- Use `f` before the quotation mark.
- Place variables inside `{}`.
- Python automatically converts supported values into their string representation.
- The original variables remain unchanged.

---

# 3. Expressions Inside f-Strings

We can perform calculations and write expressions directly inside curly braces.

### Example 1: Mathematical expression

```python
a = 10
b = 20

print(f"Sum: {a + b}")
print(f"Product: {a * b}")
```

Output:

```text
Sum: 30
Product: 200
```

### Example 2: Conditional expression

```python
age = 90

print(f"Status: {'Adult' if age >= 18 else 'Minor'}")
```

Output:

```text
Status: Adult
```

**Remember:** Expressions inside f-strings are evaluated when the string is created.

---

# 4. Formatting Decimal Numbers

Sometimes we want to control how many decimal places a number displays.

Python supports format specifications inside f-strings.

### Syntax

```python
f"{value:.2f}"
```

Here:

- `.` indicates decimal precision.
- `2` specifies two decimal places.
- `f` specifies fixed-point formatting.

### Example

```python
price = 99.5678

print(f"Price: {price:.2f}")
```

Output:

```text
Price: 99.57
```

### More examples

```python
number = 45.67891

print(f"{number:.1f}")
print(f"{number:.2f}")
print(f"{number:.3f}")
```

Output:

```text
45.7
45.68
45.679
```

Python rounds the displayed value to the specified precision.

---

# 5. Formatting Percentages

We can display a decimal value as a percentage using `%`.

### Example

```python
percentage = 0.8567

print(f"Percentage: {percentage:.2%}")
```

Output:

```text
Percentage: 85.67%
```

Here:

- `.2` specifies two decimal places.
- `%` converts the decimal value into a percentage representation.

Another example:

```python
percentage = 0.75

print(f"{percentage:.0%}")
```

Output:

```text
75%
```

---

# 6. Formatting Numbers with Commas

Large numbers can be difficult to read.

We can use the comma formatting option to separate thousands.

### Example

```python
amount = 1500000

print(f"Amount: {amount:,}")
```

Output:

```text
Amount: 1,500,000
```

We can also combine comma formatting with decimal precision.

```python
amount = 1256789.567

print(f"Amount: {amount:,.2f}")
```

Output:

```text
Amount: 1,256,789.57
```

---

# 7. Width and Alignment

Python allows us to control the width and alignment of formatted values.

| Symbol | Meaning |
|---|---|
| `<` | Left alignment |
| `>` | Right alignment |
| `^` | Center alignment |

### Example

```python
name = "Python"

print(f"{name:<15}")
print(f"{name:>15}")
print(f"{name:^15}")
```

Output (spaces shown conceptually):

```text
Python
         Python
    Python
```

Each field occupies 15 character positions.

### Example: Formatted table

```python
print(f"{'Name':<15}{'Age':>5}")
print(f"{'Ali':<15}{90:>5}")
print(f"{'Ahmed':<15}{22:>5}")
```

Output:

```text
Name            Age
Ali              90
Ahmed            22
```

This is useful when displaying simple aligned text reports.

---

# 8. Formatting Values with Leading Zeros

Sometimes we want numbers to have a fixed width by adding zeros at the beginning.

### Example

```python
number = 7

print(f"{number:03d}")
```

Output:

```text
007
```

Here:

- `3` means the total width is three characters.
- `0` means empty positions are filled with zeros.
- `d` represents an integer.

Another example:

```python
roll_number = 25

print(f"CI-{roll_number:05d}")
```

Output:

```text
CI-00025
```

This is useful for displaying formatted identification numbers.

---

# 9. Other String Formatting Methods

Python also supports other formatting approaches.

For modern Python development, f-strings are generally preferred.

## 9.1 format() Method

The `format()` method inserts values into placeholders.

```python
name = "Daniyal"
age = 90

message = "My name is {} and I am {} years old.".format(name, age)

print(message)
```

Output:

```text
My name is Daniyal and I am 90 years old.
```

We can also use named placeholders:

```python
message = "Name: {name}, Age: {age}".format(name="Ali", age=90)

print(message)
```

Output:

```text
Name: Ali, Age: 90
```

## 9.2 Percentage Formatting

Python also supports older percentage-style formatting.

```python
name = "Ali"
age = 90

print("Name: %s, Age: %d" % (name, age))
```

Output:

```text
Name: Ali, Age: 90
```

Common format symbols:

| Symbol | Purpose |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating-point number |

This is an older formatting style. Students should recognize it, but prefer f-strings in new Python code.

---

# 10. Comparison of Formatting Methods

| Method | Example | Recommendation |
|---|---|---|
| Concatenation | `"Age: " + str(age)` | Basic use |
| `format()` | `"Age: {}".format(age)` | Understand existing code |
| `%` formatting | `"Age: %d" % age` | Recognize legacy syntax |
| f-strings | `f"Age: {age}"` | Preferred for modern Python |

---

# 11. Important Points to Remember

1. An f-string starts with `f` before the quotation mark.
2. Variables and expressions are placed inside `{}`.
3. `:.2f` displays two decimal places.
4. `:.2%` displays a percentage with two decimal places.
5. `:,` adds thousands separators.
6. `<`, `>` and `^` control alignment.
7. `:05d` formats an integer using five positions with leading zeros.
8. f-strings are generally the preferred formatting approach in modern Python.

---

# 12. Quick Interview Questions

1. What is string formatting?
2. What is an f-string?
3. Why do we use curly braces inside f-strings?
4. Can we perform calculations inside f-strings?
5. What does `:.2f` mean?
6. How do we format a decimal value as a percentage?
7. How can we display a large number with commas?
8. What is the purpose of `<`, `>` and `^` in formatting?
9. What is the difference between f-strings and `format()`?
10. Which string formatting approach is generally preferred in modern Python?

---

# END OF DAY 05 — STRING FORMATTING

**Code Impact**

*Learn. Build. Understand.*

**Next File:** Day 05 — String Practical Programs.