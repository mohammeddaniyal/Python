# CODE IMPACT ACADEMY
# Python Programming — Day 01
## Introduction to Python, Syntax, Variables & Data Types

**Course:** Python & Django Backend Development  
**Phase:** Python Fundamentals  
**Lecture:** Day 01  
**Topic:** Understanding Python's Syntax and Core Language Features

---

# 1. Introduction to Python

Python is a high-level, general-purpose programming language known for its simple syntax and readability.

It is widely used in:

- Backend web development
- Artificial Intelligence and Machine Learning
- Automation and scripting
- Data Science
- Software development
- API development

### Why Python?

You have already worked with C, C++ and JavaScript. Python introduces a different approach to writing programs.

Consider the following example:

**C:**
```c
#include <stdio.h>

int main() {
    int age = 21;
    printf("%d", age);
    return 0;
}
```

**JavaScript:**
```javascript
let age = 21;
console.log(age);
```

**Python:**
```python
age = 21
print(age)
```

Notice how Python requires less syntax to accomplish the same task.

### Important characteristics of Python

1. **High-level language:** Provides abstractions that make programming easier.
2. **Dynamically typed:** Variables do not require explicit type declarations.
3. **Interpreted execution model:** Python programs are executed through a Python implementation, which handles compilation to bytecode and execution.
4. **Object-oriented:** Supports classes and objects.
5. **Cross-platform:** Python programs can run on different operating systems with an appropriate Python environment.
6. **Extensive libraries:** Provides many built-in modules and third-party packages.

---

# 2. Setting Up the Python Environment

Before writing Python programs, we need a Python interpreter.

### What is a Python interpreter?

A Python interpreter is the software responsible for executing Python code.

We write our programs in `.py` files, and the Python interpreter executes them.

### Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

During Windows installation, select the option:

**Add Python to PATH**

### Step 2: Verify installation

Open your terminal or command prompt.

Check the Python version:

```bash
python --version
```

On some systems, use:

```bash
python3 --version
```

### Step 3: Create your first Python file

Create a file named:

```text
day01.py
```

Write:

```python
print("Hello, Python!")
```

### Step 4: Execute the program

Run the following command:

```bash
python day01.py
```

Output:

```text
Hello, Python!
```

### Two ways to work with Python

**1. Interactive mode (REPL)**

You can execute Python instructions directly in the terminal.

```python
>>> 10 + 20
30

>>> print("Hello")
Hello
```

REPL stands for Read-Eval-Print Loop.

It reads an instruction, evaluates it, displays the result and waits for the next instruction.

**2. Script mode**

You write multiple instructions in a `.py` file and execute the complete file.

We will primarily use script mode during this course.

---

# 3. Understanding Python Syntax

Python syntax refers to the rules that define how Python programs must be written.

Although you already understand programming syntax, Python has some important differences.

## 3.1 No mandatory semicolons

In C and C++, statements generally end with a semicolon.

```c
int age = 21;
printf("%d", age);
```

In JavaScript, semicolons are commonly used but can often be omitted.

In Python, semicolons are generally unnecessary.

```python
age = 21
print(age)
```

Python automatically recognizes the end of a statement based on line structure.

## 3.2 Indentation

One of Python's most important features is indentation.

In C and C++, curly braces `{}` define code blocks.

```c
if (age >= 18) {
    printf("Adult");
}
```

Python uses indentation to define blocks.

```python
age = 21

if age >= 18:
    print("Adult")
```

Notice two important things:

- A colon `:` indicates the beginning of a block.
- The indented statement belongs to that block.

Incorrect indentation can produce an `IndentationError`.

Example:

```python
age = 21

if age >= 18:
print("Adult")
```

This program produces an indentation error because the statement inside the `if` block is not indented.

**Important:** Use consistent indentation. Four spaces are the standard convention in Python.

## 3.3 Python is case-sensitive

Python distinguishes between uppercase and lowercase letters.

```python
name = "Daniyal"

print(name)
print(Name)
```

The first statement works.

The second produces a `NameError` because `name` and `Name` are different identifiers.

## 3.4 Comments

Comments are notes written inside source code. They are ignored during normal program execution.

Python supports single-line comments using `#`.

```python
# This is a comment

name = "Daniyal"

print(name)
```

Python does not have a dedicated multiline comment syntax.

For longer comments, use multiple `#` lines:

```python
# This program stores
# student information
# and displays it.

name = "Ali"
age = 21
```

---

# 4. Output Using print()

The `print()` function is used to display information on the screen.

### Basic example

```python
print("Hello World")
print(100)
print(25.5)
```

Output:

```text
Hello World
100
25.5
```

### Printing multiple values

Python allows us to pass multiple values to `print()`.

```python
name = "Daniyal"
age = 21

print(name, age)
```

Output:

```text
Daniyal 21
```

By default, Python separates multiple values with a space.

## 4.1 The sep parameter

The `sep` parameter controls the separator between multiple values.

```python
print("Code", "Impact", "Academy")
```

Output:

```text
Code Impact Academy
```

Now use `sep`:

```python
print("Code", "Impact", "Academy", sep="-")
```

Output:

```text
Code-Impact-Academy
```

Another example:

```python
print(10, 20, 30, sep=" | ")
```

Output:

```text
10 | 20 | 30
```

## 4.2 The end parameter

By default, `print()` moves to a new line after displaying the output.

The `end` parameter changes what happens at the end.

```python
print("Hello")
print("World")
```

Output:

```text
Hello
World
```

Using `end`:

```python
print("Hello", end=" ")
print("World")
```

Output:

```text
Hello World
```

Another example:

```python
print("Loading", end="...")
print("Completed")
```

Output:

```text
Loading...Completed
```

**Remember:**

- `sep` controls separation between values.
- `end` controls what is printed after the final value.

---

# 5. Variables in Python

A variable is a name that refers to an object in memory.

In Python, we do not need to declare a variable's data type explicitly.

### Comparison

**C:**
```c
int age = 21;
float percentage = 85.5;
```

**JavaScript:**
```javascript
let age = 21;
let percentage = 85.5;
```

**Python:**
```python
age = 21
percentage = 85.5
```

Python determines the type of the object assigned to the variable.

## 5.1 Creating variables

```python
name = "Daniyal"
age = 21
height = 6.0
is_student = True
```

We can display these variables:

```python
print(name)
print(age)
print(height)
print(is_student)
```

Output:

```text
Daniyal
21
6.0
True
```

## 5.2 Dynamic typing

Python is dynamically typed.

This means we can assign objects of different types to the same variable at different times.

```python
value = 100

print(value)
print(type(value))

value = "Hello"

print(value)
print(type(value))
```

Output:

```text
100
<class 'int'>
Hello
<class 'str'>
```

Notice that the variable `value` first refers to an integer and later refers to a string.

This is different from statically typed languages such as C and C++, where a declared variable has a fixed declared type.

**Important:** Python is dynamically typed, not untyped. Every object still has a type.

## 5.3 Multiple assignment

Python allows us to assign values to multiple variables in one statement.

```python
name, age, city = "Ali", 21, "Ujjain"

print(name)
print(age)
print(city)
```

We can also assign the same value to multiple variables:

```python
a = b = c = 10

print(a, b, c)
```

## 5.4 Variable naming rules

Python variable names must follow certain rules.

**Valid variable names:**

```python
name = "Ali"
student_age = 21
total_marks = 450
age2 = 20
_private = 100
```

**Invalid variable names:**

```python
2age = 21
student-age = "Ali"
first name = "Ali"
class = 10
```

Why are they invalid?

1. A variable cannot start with a digit.
2. Spaces are not allowed.
3. Hyphens cannot be used in identifiers.
4. Python reserved keywords cannot be used as variable names.

### Python naming convention

Python commonly uses `snake_case` for variables.

```python
student_name = "Ali"
total_marks = 450
account_balance = 5000
```

This is the recommended naming style.

---

# 6. Data Types in Python

A data type defines the kind of value represented by an object.

Python provides several built-in data types.

For now, we will focus on six important types.

## 6.1 Integer — int

An integer represents a whole number without a decimal component.

Examples:

```python
age = 21
quantity = 100
temperature = -5
```

Check the type:

```python
print(type(age))
```

Output:

```text
<class 'int'>
```

## 6.2 Floating-point — float

A float represents a number containing a fractional or decimal component.

Examples:

```python
price = 99.50
percentage = 85.75
temperature = -2.5
```

Check the type:

```python
print(type(price))
```

Output:

```text
<class 'float'>
```

Unlike C and C++, Python does not use separate ordinary `float` and `double` types for its standard floating-point numbers. Python's built-in `float` is generally implemented using double precision.

## 6.3 Complex — complex

Complex numbers contain a real part and an imaginary part.

Python uses `j` to represent the imaginary component.

```python
number = 10 + 5j

print(number)
print(type(number))
```

Output:

```text
(10+5j)
<class 'complex'>
```

Complex numbers are useful in mathematical and scientific computing.

For this course, simply understand their representation.

## 6.4 String — str

A string represents textual data.

Strings can be written using:

Single quotes:

```python
name = 'Daniyal'
```

Double quotes:

```python
city = "Ujjain"
```

Triple quotes:

```python
message = """Welcome
to Code Impact Academy"""
```

All three examples represent strings.

Check the type:

```python
print(type(name))
```

Output:

```text
<class 'str'>
```

### Important: String vs Number

```python
a = 100
b = "100"

print(type(a))
print(type(b))
```

Output:

```text
<class 'int'>
<class 'str'>
```

Although both contain the characters `100` when displayed, they are different types.

```python
print(a + 50)
print(b + "50")
```

Output:

```text
150
10050
```

The first performs numerical addition.

The second performs string concatenation.

## 6.5 Boolean — bool

Boolean values represent logical states.

Python has only two Boolean values:

```python
True
False
```

Notice that their first letters are uppercase.

Example:

```python
is_active = True
is_logged_in = False

print(type(is_active))
```

Output:

```text
<class 'bool'>
```

Boolean values are commonly used in conditions and decision-making.

## 6.6 None — NoneType

`None` represents the absence of a value.

Example:

```python
result = None

print(result)
print(type(result))
```

Output:

```text
None
<class 'NoneType'>
```

It is similar in purpose to `null` in JavaScript, although the language semantics are different.

**Important:** `None` is not the same as zero, an empty string or `False`.

---

# 7. Checking Data Types

Python provides two useful tools for checking types.

## 7.1 type()

The `type()` function returns the type of an object.

```python
age = 21
price = 99.5
name = "Ali"
is_active = True

print(type(age))
print(type(price))
print(type(name))
print(type(is_active))
```

Output:

```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

## 7.2 isinstance()

The `isinstance()` function checks whether an object belongs to a particular type or class.

It returns either `True` or `False`.

```python
age = 21

print(isinstance(age, int))
print(isinstance(age, str))
```

Output:

```text
True
False
```

Another example:

```python
price = 99.50

if isinstance(price, float):
    print("Price is a floating-point number")
```

Output:

```text
Price is a floating-point number
```

### Difference between type() and isinstance()

| type() | isinstance() |
|---|---|
| Returns an object's type | Checks whether an object belongs to a type |
| Useful for inspecting types | Useful for type validation |
| `type(10)` returns `int` | `isinstance(10, int)` returns `True` |

For normal Python programming, `isinstance()` is often preferable when checking types, particularly when inheritance is involved.

---

# 8. Type Conversion

Type conversion means converting a value from one data type into another.

Python provides built-in functions for common conversions.

## 8.1 int()

Converts suitable values into integers.

```python
a = int(10.8)
b = int("100")

print(a)
print(b)
```

Output:

```text
10
100
```

Notice that converting a float to an integer removes the fractional part. It does not round to the nearest integer.

Invalid conversion:

```python
age = int("hello")
```

This produces a `ValueError`.

## 8.2 float()

Converts suitable values into floating-point numbers.

```python
a = float(10)
b = float("25.5")

print(a)
print(b)
```

Output:

```text
10.0
25.5
```

## 8.3 str()

Converts a value into its string representation.

```python
age = 21

message = "My age is " + str(age)

print(message)
```

Output:

```text
My age is 21
```

Without `str()`, Python does not allow direct concatenation of a string and an integer.

## 8.4 bool()

Converts a value into a Boolean value.

```python
print(bool(1))
print(bool(0))
print(bool(""))
print(bool("Hello"))
```

Output:

```text
True
False
False
True
```

Some important rules:

- Zero is considered false.
- Empty strings are considered false.
- Non-empty strings are considered true.
- Non-zero numbers are considered true.

Do not confuse this with converting the text `"False"` into a Boolean:

```python
print(bool("False"))
```

Output:

```text
True
```

Why? Because `"False"` is a non-empty string.

---

# 9. Complete Practical Example

Let's combine what we have learned.

### Program: Student Information

```python
# Student information program

student_name = "Daniyal"
student_age = 21
student_percentage = 85.5
is_enrolled = True
student_result = None

print("STUDENT INFORMATION")
print("-------------------")

print("Name:", student_name)
print("Age:", student_age)
print("Percentage:", student_percentage)
print("Enrolled:", is_enrolled)
print("Result:", student_result)

print("-------------------")
print("DATA TYPES")

print(type(student_name))
print(type(student_age))
print(type(student_percentage))
print(type(is_enrolled))
print(type(student_result))
```

### Expected output

```text
STUDENT INFORMATION
-------------------
Name: Daniyal
Age: 21
Percentage: 85.5
Enrolled: True
Result: None
-------------------
DATA TYPES
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'NoneType'>
```

### What did we use?

- Variables to store information.
- Different Python data types.
- `print()` to display output.
- `type()` to inspect data types.
- Comments to explain code.

---

# 10. Common Mistakes

| Mistake | Incorrect | Correct |
|---|---|---|
| Lowercase Boolean | `true` | `True` |
| Lowercase None | `none` | `None` |
| Missing indentation | No indentation inside blocks | Indent block statements |
| Invalid variable name | `2name = "Ali"` | `name2 = "Ali"` |
| Mixing strings and integers | `"Age: " + 21` | `"Age: " + str(21)` |
| Using a reserved keyword | `class = 10` | `class_name = 10` |
| Wrong variable case | `Name` instead of `name` | Use consistent spelling |

---

# 11. Practice Exercises

Try solving these exercises independently before looking for help.

## Exercise 1 — Personal Information

Create variables to store:

- Your full name
- Your age
- Your city
- Your height
- Whether you are a student

Display all information using `print()`.

## Exercise 2 — Data Type Identification

Create five variables containing:

- An integer
- A floating-point number
- A string
- A Boolean
- A None value

Display their values and data types.

## Exercise 3 — Variable Reassignment

Create a variable called `value`.

1. Initially assign an integer.
2. Print its value and type.
3. Reassign it with a string.
4. Print its value and type again.
5. Explain what happened.

## Exercise 4 — Type Conversion

Create a string variable containing `"250"`.

Convert it into an integer and add 50.

Expected output:

```text
300
```

## Exercise 5 — Student Marks

Create variables for three subjects:

- Mathematics
- Physics
- Computer Science

Calculate and display the total marks and average.

Assume each subject is out of 100.

## Exercise 6 — Output Formatting

Use `print()` with `sep` and `end` to produce:

```text
Code | Impact | Academy
Welcome to Python!
```

Do not use string concatenation for the first line.

---

# 12. Quick Revision Questions

1. What is Python?
2. What is the role of the Python interpreter?
3. What is the difference between interactive mode and script mode?
4. Why does Python not require explicit variable declarations?
5. What is dynamic typing?
6. Why is indentation important?
7. Is Python case-sensitive?
8. What is the difference between `100` and `"100"`?
9. What is the difference between `type()` and `isinstance()`?
10. What does `None` represent?
11. What is the difference between `sep` and `end` in `print()`?
12. What happens when we convert `10.8` into an integer?

---

# 13. Day 01 Learning Checklist

By the end of this lecture, you should be able to:

- [ ] Install and verify Python.
- [ ] Create and execute `.py` files.
- [ ] Understand Python syntax and indentation.
- [ ] Display output using `print()`.
- [ ] Use `sep` and `end`.
- [ ] Create and assign variables.
- [ ] Understand dynamic typing.
- [ ] Identify Python's built-in data types.
- [ ] Check types using `type()` and `isinstance()`.
- [ ] Convert values using built-in conversion functions.
- [ ] Complete the assigned practical exercises.

---

**END OF DAY 01**

**Code Impact Academy**  
*Learn. Build. Understand.*

**Next Lecture:** Day 02 — Input, Output and Operators in Python
