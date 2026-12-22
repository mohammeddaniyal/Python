# Day 09 – Python Modules
## Student Reference Guide

## 1. What is a Module?

A **module** is a Python file containing reusable code such as functions, variables and classes.

Modules help us organize code and reuse functionality without writing everything again.

For example, instead of writing calculator functions in every program, we can create one module and import it whenever required.

## 2. Built-in Modules

Python provides several built-in modules that we can use directly.

### A. Math Module

The `math` module provides mathematical functions.

```python
import math

print(math.sqrt(25))
print(math.factorial(5))
print(math.pi)
```

**Output:**

```text
5.0
120
3.141592653589793
```

### B. Random Module

The `random` module helps generate random values.

```python
import random

print(random.randint(1, 100))

print(random.choice(["Red", "Blue", "Green"]))
```

Useful functions:

- `randint(a, b)` – generates a random integer between a and b, including both.
- `choice()` – selects a random item from a sequence.
- `shuffle()` – shuffles a list in place.

### C. Datetime Module

The `datetime` module helps us work with dates and time.

```python
import datetime

today = datetime.date.today()

print(today)
```

To get the current date and time:

```python
import datetime

now = datetime.datetime.now()

print(now)
```

### D. OS Module

The `os` module provides functions for interacting with the operating system.

```python
import os

print(os.getcwd())
```

This displays the current working directory.

## 3. Different Ways to Import Modules

Python provides different ways to import modules.

### A. Import the Complete Module

```python
import math

print(math.sqrt(16))
```

We use the module name followed by a dot to access its functionality.

### B. Import a Specific Function

```python
from math import sqrt

print(sqrt(16))
```

Now we can use `sqrt()` directly without writing `math.`.

### C. Import Using an Alias

We can give a module a shorter name using `as`.

```python
import math as m

print(m.sqrt(25))
```

Here, `m` is the alias of the `math` module.

## 4. Creating Our Own Modules

We can create our own Python modules simply by creating Python files.

Let's understand with an example.

**Project Structure:**

```text
my_project/
│
├── main.py
└── calculator.py
```

### Step 1: Create calculator.py

```python
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def multiply(a, b):
    return a * b
```

### Step 2: Import it inside main.py

```python
import calculator

print(calculator.add(10, 20))
print(calculator.subtract(20, 5))
print(calculator.multiply(5, 4))
```

**Output:**

```text
30
15
20
```

Here, `calculator.py` is our custom module, and `main.py` imports and uses its functions.

**Important:** Keep both files in the same directory for this simple example.

## 5. What is a Package?

A **package** is a way to organize related Python modules inside a directory.

For example:

```text
my_project/
│
├── main.py
│
└── calculations/
    ├── __init__.py
    ├── addition.py
    └── multiplication.py
```

Here:

- `calculations` is the package.
- `addition.py` and `multiplication.py` are modules.
- `__init__.py` is commonly used to mark a regular Python package and can also contain package initialization code.

We can import a function from a module inside a package:

```python
from calculations.addition import add
```

## 6. What is pip?

**pip** is Python's package installer.

It allows us to install external libraries and packages that are not included in Python's standard library.

For example, to install the `pyjokes` library:

```bash
pip install pyjokes
```

After installation, we can use it:

```python
import pyjokes

print(pyjokes.get_joke())
```

Other useful pip commands:

```bash
pip list
```

Displays installed packages.

```bash
pip show pyjokes
```

Displays information about an installed package.

```bash
pip uninstall pyjokes
```

Uninstalls a package.

**Remember:** Installing a package and importing it are two different operations. `pip install` installs the library, while `import` makes it available inside our Python program.

## 7. What is a Virtual Environment?

A virtual environment is an isolated Python environment for a particular project.

It helps keep project dependencies separate so that different projects can use different package versions without interfering with each other.

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

Install packages inside it:

```bash
pip install pyjokes
```

Deactivate it:

```bash
deactivate
```

Virtual environments are especially useful when working on multiple Python projects.

## 8. Important Points to Remember

1. A module is a Python file containing reusable code.
2. Python provides built-in modules such as `math`, `random` and `datetime`.
3. We use `import` to access modules.
4. We can create our own modules using `.py` files.
5. A package organizes related modules.
6. pip is used to install external packages.
7. A virtual environment keeps project dependencies isolated.

## 9. Quick Revision Questions

1. What is a Python module?
2. What is the difference between a module and a package?
3. What is the purpose of the `import` statement?
4. What is the difference between `import math` and `from math import sqrt`?
5. How can we create our own Python module?
6. What is pip?
7. What is the purpose of a virtual environment?