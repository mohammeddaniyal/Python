
# Day 08 – Python Functions

## 1. Introduction to Functions

A **Function** is a reusable block of code that performs a particular task.

Instead of writing the same code repeatedly, we can create a function and call it whenever needed.

**Example without a function:**

```python
print("Welcome, Ali!")
print("Welcome, Sara!")
print("Welcome, John!")
```

**Using a function:**

```python
def welcome():
    print("Welcome to Python!")

welcome()
welcome()
welcome()
```

Output:

```text
Welcome to Python!
Welcome to Python!
Welcome to Python!
```

The main benefit of functions is **code reusability**.

## 2. Types of Functions

Python functions are commonly divided into two categories.

### A. Built-in Functions

These are functions already provided by Python.

Examples:

```python
print("Hello")
len("Python")
sum([10, 20, 30])
max([10, 20, 30])
type(100)
```

### B. User-defined Functions

These are functions created by programmers to perform their own tasks.

```python
def greet():
    print("Hello, welcome!")

greet()
```

Here, `greet()` is a user-defined function.

## 3. Defining and Calling a Function

We use the `def` keyword to define a function.

**Syntax:**

```python
def function_name():
    # Code to execute
```

**Example:**

```python
def say_hello():
    print("Hello Students!")

say_hello()
```

Understanding the code:

- `def` defines a function.
- `say_hello` is the function name.
- `()` contains parameters, if required.
- The indented block contains the function's code.
- `say_hello()` calls or executes the function.

**Important:** Defining a function does not execute it. We must call it to run its code.

## 4. Parameters and Arguments

Parameters and arguments allow us to pass information into functions.

**Example:**

```python
def greet(name):
    print("Hello", name)

greet("Ali")
greet("Sara")
```

Output:

```text
Hello Ali
Hello Sara
```

Here:
- `name` is a parameter.
- `"Ali"` and `"Sara"` are arguments.

**Parameter:** A variable written inside the function definition.

**Argument:** The actual value passed when calling the function.

### Multiple Parameters

A function can accept multiple parameters.

```python
def student_info(name, course):
    print("Name:", name)
    print("Course:", course)

student_info("Ali", "BCA")
```

Output:

```text
Name: Ali
Course: BCA
```

## 5. Return Statement

The `return` statement sends a result back from a function.

**Example:**

```python
def add(a, b):
    result = a + b
    return result

answer = add(10, 20)

print(answer)
```

Output:

```text
30
```

Here:
1. The function receives two values.
2. It calculates their sum.
3. `return` sends the result back.
4. The returned value is stored in `answer`.

### Returning Multiple Values

Python allows a function to return multiple values.

```python
def calculate(a, b):
    total = a + b
    difference = a - b

    return total, difference

result = calculate(20, 10)

print(result)
```

Output:

```text
(30, 10)
```

Python returns these values together as a tuple.

## 6. Difference Between print() and return

This is one of the most important concepts in functions.

| `print()` | `return` |
|---|---|
| Displays information on the screen | Sends a value back to the caller |
| Used for displaying output | Used for further processing |
| Does not send a result back | Provides a result that can be stored or reused |

**Example using print():**

```python
def add(a, b):
    print(a + b)

result = add(10, 20)

print(result)
```

Output:

```text
30
None
```

Why does `None` appear?

Because the function only displays the result. It does not return anything.

**Example using return:**

```python
def add(a, b):
    return a + b

result = add(10, 20)

print(result)
```

Output:

```text
30
```

The returned value can also be reused:

```python
total = add(10, 20)

final_result = total * 2

print(final_result)  # 60
```

## 7. Default Arguments

A default argument is a value assigned to a parameter in the function definition.

If the caller does not provide that argument, Python uses the default value.

```python
def greet(name="Guest"):
    print("Welcome", name)

greet("Ali")
greet()
```

Output:

```text
Welcome Ali
Welcome Guest
```

Here, `"Guest"` is the default value.

## 8. Positional and Keyword Arguments

Python allows us to pass arguments in different ways.

### A. Positional Arguments

Values are assigned to parameters based on their position.

```python
def student(name, course):
    print(name, course)

student("Ali", "BCA")
```

Here, `"Ali"` is assigned to `name`, and `"BCA"` is assigned to `course`.

### B. Keyword Arguments

We can pass values using parameter names.

```python
def student(name, course):
    print(name, course)

student(course="BCA", name="Ali")
```

Output:

```text
Ali BCA
```

The order does not matter when using keyword arguments.

## 9. Local and Global Variables

Variables have different scopes depending on where they are created.

### A. Local Variables

A variable created inside a function is called a local variable.

It can normally be accessed only inside that function.

```python
def show():
    message = "Hello Python"
    print(message)

show()
```

Here, `message` is a local variable.

### B. Global Variables

A variable created outside a function is called a global variable.

It can be accessed inside functions.

```python
name = "Daniyal"

def welcome():
    print("Welcome", name)

welcome()
```

### Using the global Keyword

If we want to modify a global variable inside a function, we can use the `global` keyword.

```python
count = 10

def update():
    global count
    count = 20

update()

print(count)
```

Output:

```text
20
```

**Remember:** Use local variables whenever possible. Avoid modifying global variables unnecessarily.

## 10. Docstrings

A docstring is a short description written inside a function to explain what it does.

It is written using triple quotes.

```python
def add(a, b):
    """Returns the sum of two numbers."""
    return a + b

print(add.__doc__)
```

Output:

```text
Returns the sum of two numbers.
```

Docstrings make functions easier to understand and maintain.

## 11. Important Points to Remember

- Functions are reusable blocks of code.
- `def` is used to define a function.
- A function must be called to execute.
- Parameters receive values.
- Arguments are the values passed to a function.
- `return` sends a result back.
- `print()` only displays information.
- Default arguments provide values when arguments are omitted.
- Positional arguments depend on order.
- Keyword arguments use parameter names.
- Local variables belong to their function.
- Global variables are defined outside functions.

## 12. Quick Interview Questions

**Q1. What is a function in Python?**

A function is a reusable block of code designed to perform a specific task.

**Q2. Which keyword is used to define a function?**

The `def` keyword.

**Q3. What is the difference between parameters and arguments?**

Parameters are variables in a function definition, while arguments are actual values passed during a function call.

**Q4. What does the return statement do?**

It sends a result back from a function.

**Q5. What happens if a function has no return statement?**

Python automatically returns `None`.

**Q6. What are default arguments?**

Arguments that have predefined values in the function definition.

**Q7. What is the difference between positional and keyword arguments?**

Positional arguments are assigned based on position, whereas keyword arguments are assigned using parameter names.

**Q8. What is a local variable?**

A variable created inside a function.

**Q9. What is a global variable?**

A variable defined outside functions that can be accessed throughout the relevant module scope.

---

## Final Revision

After completing this topic, you should be able to:

- Define and call functions.
- Understand built-in and user-defined functions.
- Work with parameters and arguments.
- Return values from functions.
- Explain `print()` vs `return`.
- Use default, positional and keyword arguments.
- Understand local and global variables.
- Write simple functions with docstrings.