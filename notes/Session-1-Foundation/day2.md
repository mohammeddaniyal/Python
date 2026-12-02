# CODE IMPACT ACADEMY
# Python Programming — Day 02
## User Input, Type Conversion & Operators

**Course:** Python & Django Backend Development  
**Phase:** Python Fundamentals  
**Lecture:** Day 02  
**Duration:** 90 Minutes

---

# 1. Introduction

In Day 01, we learned how to create variables, understand Python data types and display information using `print()`.

But a program that only displays fixed information is not very interactive.

Consider this program:

```python
name = "Daniyal"
age = 21

print("Name:", name)
print("Age:", age)
```

Every time we execute it, the same information is displayed.

What if we want the user to enter their own name and age?

What if we want to calculate the sum of two numbers entered by the user?

For this, Python provides the `input()` function and different types of operators.

In this lecture, we will learn:

1. Accepting input from users.
2. Understanding input data types.
3. Converting data types.
4. Performing mathematical operations.
5. Comparing values.
6. Combining conditions using logical operators.
7. Checking membership and object identity.

---

# 2. Taking User Input Using input()

The `input()` function allows a program to accept information from the user.

### Basic syntax

```python
variable = input("Message")
```

Here:

- `input()` displays a message to the user.
- The user enters some information.
- Python reads the entered information.
- The entered value is returned as a string.
- We store that returned value in a variable.

### Example 1: Accepting a name

```python
name = input("Enter your name: ")

print("Welcome", name)
```

Expected output:

```text
Enter your name: Daniyal
Welcome Daniyal
```

### Explanation

First, Python executes:

```python
name = input("Enter your name: ")
```

The program pauses and waits for the user to enter something.

Suppose the user enters:

```text
Daniyal
```

Python returns the string `"Daniyal"` and assigns it to the variable `name`.

Then:

```python
print("Welcome", name)
```

displays the output.

### Example 2: Accepting multiple details

```python
name = input("Enter your name: ")
city = input("Enter your city: ")
course = input("Enter your course: ")

print("Student Information")
print("Name:", name)
print("City:", city)
print("Course:", course)
```

Expected output:

```text
Enter your name: Ali
Enter your city: Ujjain
Enter your course: Python

Student Information
Name: Ali
City: Ujjain
Course: Python
```

---

# 3. Important: input() Always Returns a String

This is one of the most important Python-specific behaviours.

Regardless of what the user enters, the `input()` function returns a string.

Let's understand this.

### Example

```python
age = input("Enter your age: ")

print(age)
print(type(age))
```

Suppose the user enters:

```text
21
```

Output:

```text
21
<class 'str'>
```

Although the user entered a number, Python received it as a string.

Why?

Because `input()` reads textual input and returns a string.

### What happens if we perform calculations?

Consider:

```python
a = input("Enter first number: ")
b = input("Enter second number: ")

print(a + b)
```

Suppose the user enters:

```text
Enter first number: 10
Enter second number: 20
```

Output:

```text
1020
```

Why didn't Python calculate 10 + 20?

Because both values are strings.

When we use `+` with strings, Python performs concatenation.

```python
a = "10"
b = "20"

print(a + b)
```

Output:

```text
1020
```

We need to convert these strings into numbers before performing mathematical calculations.

---

# 4. Type Conversion

Type conversion means converting a value from one data type into another.

Python provides several built-in functions for this purpose.

| Function | Purpose |
|---|---|
| `int()` | Converts a suitable value into an integer |
| `float()` | Converts a suitable value into a floating-point number |
| `str()` | Converts a value into a string representation |
| `bool()` | Converts a value into a Boolean value |
| `complex()` | Creates a complex number |

## 4.1 Converting input into an integer

```python
age = input("Enter your age: ")

age = int(age)

print(age)
print(type(age))
```

Input:

```text
21
```

Output:

```text
21
<class 'int'>
```

We can also write:

```python
age = int(input("Enter your age: "))
```

This performs two operations:

1. `input()` accepts the user's input as a string.
2. `int()` converts that string into an integer.

### Practical example: Adding two numbers

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

result = a + b

print("Sum:", result)
```

Input:

```text
Enter first number: 10
Enter second number: 20
```

Output:

```text
Sum: 30
```

## 4.2 Converting input into a float

Sometimes users need to enter decimal values.

For example:

- Product price
- Percentage
- Temperature
- Height

Use `float()`.

```python
price = float(input("Enter product price: "))

print("Price:", price)
print(type(price))
```

Input:

```text
99.50
```

Output:

```text
Price: 99.5
<class 'float'>
```

### Example: Calculating average

```python
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

average = (a + b) / 2

print("Average:", average)
```

Input:

```text
Enter first number: 10
Enter second number: 20
```

Output:

```text
Average: 15.0
```

## 4.3 Converting a number into a string

Use `str()`.

```python
age = 21

message = "My age is " + str(age)

print(message)
```

Output:

```text
My age is 21
```

Why do we need `str()`?

Because Python does not allow direct concatenation between a string and an integer.

Incorrect:

```python
age = 21

print("My age is " + age)
```

This produces a `TypeError`.

Correct:

```python
print("My age is " + str(age))
```

## 4.4 Converting values into Boolean

Use `bool()`.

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

Important rules:

- Zero is considered false.
- Empty strings are considered false.
- Non-empty strings are considered true.
- Non-zero numbers are considered true.
- Empty collections such as `[]`, `{}` and `()` are also considered false.

### Important example

```python
print(bool("False"))
```

Output:

```text
True
```

Why?

Because `"False"` is a non-empty string.

Python checks whether the string is empty, not whether its text represents the word false.

## 4.5 Invalid type conversion

Not every value can be converted into every data type.

Example:

```python
age = int("Hello")
```

Output:

```text
ValueError: invalid literal for int()
```

Why?

Because `"Hello"` cannot be interpreted as an integer.

We will learn how to handle these errors properly using exception handling in a later lecture.

---

# 5. Operators in Python

Operators are symbols or keywords that perform operations on values and variables.

For example:

```python
a = 10
b = 20

result = a + b
```

Here:

- `a` and `b` are operands.
- `+` is an operator.
- `result` stores the result of the operation.

Python provides different categories of operators.

We will study:

1. Arithmetic operators
2. Comparison operators
3. Logical operators
4. Assignment operators
5. Membership operators
6. Identity operators
7. Bitwise operators (brief introduction)

---

# 6. Arithmetic Operators

Arithmetic operators perform mathematical calculations.

Python supports the following arithmetic operators.

| Operator | Name | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | 15 |
| `-` | Subtraction | `10 - 5` | 5 |
| `*` | Multiplication | `10 * 5` | 50 |
| `/` | Division | `10 / 3` | 3.333... |
| `//` | Floor division | `10 // 3` | 3 |
| `%` | Modulus | `10 % 3` | 1 |
| `**` | Exponentiation | `2 ** 3` | 8 |

## 6.1 Addition (+)

Adds two values.

```python
a = 10
b = 20

print(a + b)
```

Output:

```text
30
```

The `+` operator can also concatenate strings.

```python
first_name = "Mohammed"
last_name = "Daniyal"

print(first_name + " " + last_name)
```

Output:

```text
Mohammed Daniyal
```

## 6.2 Subtraction (-)

Subtracts one value from another.

```python
a = 50
b = 20

print(a - b)
```

Output:

```text
30
```

## 6.3 Multiplication (*)

Multiplies two values.

```python
a = 10
b = 5

print(a * b)
```

Output:

```text
50
```

Interesting Python behaviour:

The multiplication operator can repeat strings.

```python
print("Python " * 3)
```

Output:

```text
Python Python Python
```

## 6.4 Division (/)

Divides one value by another.

```python
a = 10
b = 3

print(a / b)
```

Output:

```text
3.3333333333333335
```

Important: Python's `/` operator performs true division and returns a floating-point result for ordinary integer operands.

Even:

```python
print(10 / 2)
```

Output:

```text
5.0
```

## 6.5 Floor Division (//)

Floor division performs division and rounds the mathematical result down to the nearest integer value.

```python
print(10 // 3)
```

Output:

```text
3
```

Another example:

```python
print(15 // 4)
```

Output:

```text
3
```

### Important difference between / and //

```python
print(10 / 3)
print(10 // 3)
```

Output:

```text
3.3333333333333335
3
```

### Important: Floor division with negative numbers

Floor division does not simply remove decimal digits. It rounds down towards negative infinity.

```python
print(-10 // 3)
```

Output:

```text
-4
```

Because:

```text
-10 / 3 = -3.333...
```

The next lower integer is `-4`.

This is different from truncation towards zero.

## 6.6 Modulus (%)

The modulus operator returns the remainder of division.

```python
print(10 % 3)
```

Output:

```text
1
```

Because:

```text
10 = 3 * 3 + 1
```

Another example:

```python
print(20 % 5)
```

Output:

```text
0
```

### Practical use: Even and odd numbers

```python
number = int(input("Enter a number: "))

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

Input:

```text
Enter a number: 7
```

Output:

```text
Odd number
```

We will study the `if` and `else` statements in detail in Day 03.

## 6.7 Exponentiation (**)

The exponentiation operator calculates powers.

```python
print(2 ** 3)
```

Output:

```text
8
```

This means:

```text
2 * 2 * 2 = 8
```

Another example:

```python
print(5 ** 2)
print(10 ** 3)
```

Output:

```text
25
1000
```

---

# 7. Operator Precedence

When an expression contains multiple operators, Python follows operator precedence rules.

Example:

```python
result = 10 + 5 * 2

print(result)
```

Output:

```text
20
```

Why not 30?

Because multiplication has higher precedence than addition.

Python first evaluates:

```text
5 * 2 = 10
```

Then:

```text
10 + 10 = 20
```

### Common operator precedence order

From higher to lower precedence:

| Priority | Operators |
|---|---|
| 1 | `()` |
| 2 | `**` |
| 3 | Unary `+`, `-`, `~` |
| 4 | `*`, `/`, `//`, `%` |
| 5 | `+`, `-` |
| 6 | Comparisons, membership and identity |
| 7 | `not` |
| 8 | `and` |
| 9 | `or` |

Example:

```python
result = (10 + 5) * 2

print(result)
```

Output:

```text
30
```

Parentheses allow us to control the order of evaluation.

**Important:** Exponentiation is right-associative.

```python
print(2 ** 3 ** 2)
```

Output:

```text
512
```

Because it is evaluated as:

```text
2 ** (3 ** 2)
2 ** 9
512
```

---

# 8. Comparison Operators

Comparison operators compare two values.

They return a Boolean result: `True` or `False`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal to | `10 == 10` | True |
| `!=` | Not equal to | `10 != 20` | True |
| `>` | Greater than | `20 > 10` | True |
| `<` | Less than | `10 < 20` | True |
| `>=` | Greater than or equal to | `10 >= 10` | True |
| `<=` | Less than or equal to | `10 <= 5` | False |

### Example

```python
a = 10
b = 20

print(a == b)
print(a != b)
print(a > b)
print(a < b)
print(a >= b)
print(a <= b)
```

Output:

```text
False
True
False
True
False
True
```

### Important: Assignment vs Comparison

These two operators are different.

**Assignment (=)**

```python
age = 21
```

Assigns a value to a variable.

**Equality comparison (==)**

```python
print(age == 21)
```

Checks whether the values are equal.

Output:

```text
True
```

### Python-specific feature: Chained comparisons

Python allows us to combine comparisons naturally.

```python
age = 21

print(18 <= age <= 60)
```

Output:

```text
True
```

This is equivalent to:

```python
print(18 <= age and age <= 60)
```

This feature is particularly useful for checking ranges.

---

# 9. Logical Operators

Logical operators are used to combine or reverse conditions.

Python provides three logical operators:

- `and`
- `or`
- `not`

### Comparison with C, C++ and JavaScript

| Python | C / C++ | JavaScript |
|---|---|---|
| `and` | `&&` | `&&` |
| `or` | `||` | `||` |
| `not` | `!` | `!` |

## 9.1 AND

The `and` operator returns `True` when both conditions are true.

| Condition 1 | Condition 2 | Result |
|---|---|---|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

Example:

```python
age = 21
has_id = True

result = age >= 18 and has_id == True

print(result)
```

Output:

```text
True
```

Both conditions must be satisfied.

## 9.2 OR

The `or` operator returns `True` when at least one condition is true.

| Condition 1 | Condition 2 | Result |
|---|---|---|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

Example:

```python
is_weekend = True
is_holiday = False

result = is_weekend or is_holiday

print(result)
```

Output:

```text
True
```

Only one condition needs to be true.

## 9.3 NOT

The `not` operator reverses a Boolean result.

| Condition | Result |
|---|---|
| True | False |
| False | True |

Example:

```python
is_logged_in = False

print(not is_logged_in)
```

Output:

```text
True
```

## 9.4 Short-circuit evaluation

Python uses short-circuit evaluation for `and` and `or`.

This means Python may stop evaluating an expression when the final result is already known.

Example:

```python
result = False and (10 / 0)

print(result)
```

Output:

```text
False
```

Why is there no division-by-zero error?

Because the first condition is already `False`.

In an `and` expression, if the first operand is false, Python does not need to evaluate the second operand.

Similarly:

```python
result = True or (10 / 0)

print(result)
```

Output:

```text
True
```

In an `or` expression, if the first operand is true, Python does not need to evaluate the second operand.

**Important:** Python's `and` and `or` operators can return operands themselves, not necessarily only Boolean values.

For example:

```python
print(10 and 20)
print(0 or 50)
```

Output:

```text
20
50
```

For now, focus on their logical behaviour.

---

# 10. Assignment Operators

Assignment operators assign values to variables.

We already know the basic assignment operator:

```python
age = 21
```

Python also supports compound assignment operators.

| Operator | Example | Equivalent operation |
|---|---|---|
| `=` | `a = 10` | Assign 10 |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `//=` | `a //= 5` | `a = a // 5` |
| `%=` | `a %= 5` | `a = a % 5` |
| `**=` | `a **= 2` | `a = a ** 2` |

### Example

```python
number = 10

number += 5

print(number)
```

Output:

```text
15
```

Another example:

```python
number = 10

number *= 3

print(number)
```

Output:

```text
30
```

### Important Python behaviour

For mutable objects, compound assignment can modify the existing object.

```python
numbers = [10, 20]

numbers += [30]

print(numbers)
```

Output:

```text
[10, 20, 30]
```

For lists, `+=` extends the existing list.

This is worth remembering when we study collections.

---

# 11. Membership Operators

Membership operators check whether a value exists inside a collection or sequence.

Python provides:

- `in`
- `not in`

These operators are particularly useful with:

- Strings
- Lists
- Tuples
- Sets
- Dictionaries

## 11.1 The in operator

Returns `True` if a value exists in a collection.

Example with a list:

```python
students = ["Ali", "Ahmed", "Daniyal"]

print("Ali" in students)
print("Rahul" in students)
```

Output:

```text
True
False
```

Example with a string:

```python
message = "Welcome to Python"

print("Python" in message)
print("Java" in message)
```

Output:

```text
True
False
```

## 11.2 The not in operator

Returns `True` if a value does not exist in a collection.

```python
students = ["Ali", "Ahmed", "Daniyal"]

print("Rahul" not in students)
```

Output:

```text
True
```

### Important: Membership in dictionaries

When using `in` with a dictionary, Python checks keys by default, not values.

```python
student = {
    "name": "Daniyal",
    "age": 21,
    "city": "Ujjain"
}

print("name" in student)
print("Daniyal" in student)
```

Output:

```text
True
False
```

To check values:

```python
print("Daniyal" in student.values())
```

Output:

```text
True
```

---

# 12. Identity Operators

Python provides two identity operators:

- `is`
- `is not`

These operators check whether two variables refer to the same object.

This is different from equality comparison.

## 12.1 Difference between == and is

Consider:

```python
a = [10, 20, 30]
b = [10, 20, 30]

print(a == b)
print(a is b)
```

Output:

```text
True
False
```

Why?

Both lists contain the same values, so `a == b` returns `True`.

But they are two different list objects.

Therefore, `a is b` returns `False`.

### Visual understanding

```text
a ───────► [10, 20, 30]

b ───────► [10, 20, 30]
```

Both lists have identical content but occupy separate object identities.

Now consider:

```python
a = [10, 20, 30]

b = a

print(a == b)
print(a is b)
```

Output:

```text
True
True
```

Why?

Because both variables refer to the same list object.

```text
a ──────┐
        ├────► [10, 20, 30]
b ──────┘
```

### 12.2 The is not operator

Checks whether two variables refer to different objects.

```python
a = [10, 20]
b = [10, 20]

print(a is not b)
```

Output:

```text
True
```

### 12.3 Important: Comparing with None

In Python, the recommended way to check whether a value is `None` is:

```python
result = None

if result is None:
    print("No result available")
```

Output:

```text
No result available
```

Prefer:

```python
result is None
```

instead of:

```python
result == None
```

This is the standard Python convention.

---

# 13. Bitwise Operators — Introduction

Bitwise operators perform operations on individual bits of integer values.

These operators are useful in areas such as:

- Low-level programming
- Embedded systems
- Networking
- Binary flags
- Performance-sensitive operations

Since students already know C and C++, we can briefly compare them.

| Operator | Name |
|---|---|
| `&` | Bitwise AND |
| `|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT |
| `<<` | Left shift |
| `>>` | Right shift |

### Example: Bitwise AND

```python
a = 5
b = 3

print(a & b)
```

Binary representation:

```text
5 = 0101
3 = 0011

    0101
AND 0011
---------
    0001
```

Output:

```text
1
```

### Example: Bitwise OR

```python
print(5 | 3)
```

Output:

```text
7
```

### Example: Left shift

```python
print(5 << 1)
```

Output:

```text
10
```

For this example, shifting the binary representation of 5 one position to the left produces 10.

We will not study bitwise operations deeply in this course because they are not immediately necessary for our Django objective.

---

# 14. Practical Programs

Now let's combine the concepts we have learned.

## Program 1: Basic Calculator

```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print("Addition:", num1 + num2)
print("Subtraction:", num1 - num2)
print("Multiplication:", num1 * num2)
print("Division:", num1 / num2)
print("Floor Division:", num1 // num2)
print("Modulus:", num1 % num2)
print("Power:", num1 ** num2)
```

Example input:

```text
Enter first number: 10
Enter second number: 3
```

Output:

```text
Addition: 13.0
Subtraction: 7.0
Multiplication: 30.0
Division: 3.3333333333333335
Floor Division: 3.0
Modulus: 1.0
Power: 1000.0
```

Note: This introductory calculator assumes the second number is non-zero for division and modulus.

## Program 2: Simple Interest Calculator

Formula:

```text
Simple Interest = (Principal × Rate × Time) / 100
```

Python program:

```python
principal = float(input("Enter principal amount: "))
rate = float(input("Enter interest rate: "))
time = float(input("Enter time in years: "))

interest = (principal * rate * time) / 100

print("Simple Interest:", interest)
```

Input:

```text
Enter principal amount: 10000
Enter interest rate: 5
Enter time in years: 2
```

Output:

```text
Simple Interest: 1000.0
```

## Program 3: Temperature Converter

Formula:

```text
Fahrenheit = (Celsius × 9/5) + 32
```

Python program:

```python
celsius = float(input("Enter temperature in Celsius: "))

fahrenheit = (celsius * 9 / 5) + 32

print("Temperature in Fahrenheit:", fahrenheit)
```

Input:

```text
Enter temperature in Celsius: 37
```

Output:

```text
Temperature in Fahrenheit: 98.6
```

## Program 4: Even and Odd Checker

```python
number = int(input("Enter a number: "))

remainder = number % 2

print("Remainder:", remainder)

if remainder == 0:
    print("Even number")
else:
    print("Odd number")
```

Input:

```text
Enter a number: 8
```

Output:

```text
Remainder: 0
Even number
```

## Program 5: Eligibility Checker

```python
age = int(input("Enter your age: "))

has_id = input("Do you have an ID? (yes/no): ")

eligible = age >= 18 and has_id == "yes"

print("Eligible:", eligible)
```

Input:

```text
Enter your age: 21
Do you have an ID? (yes/no): yes
```

Output:

```text
Eligible: True
```

## Program 6: Membership Checker

```python
students = ["Ali", "Ahmed", "Daniyal", "Rahul"]

name = input("Enter student name: ")

if name in students:
    print("Student found")
else:
    print("Student not found")
```

Input:

```text
Enter student name: Daniyal
```

Output:

```text
Student found
```

---

# 15. Common Mistakes

| Mistake | Incorrect | Correct |
|---|---|---|
| Forgetting type conversion | `age = input()` | `age = int(input())` |
| Adding strings instead of numbers | `"10" + "20"` | `int("10") + int("20")` |
| Confusing assignment and equality | `age = 18` in a comparison | `age == 18` |
| Using C-style logical operators | `age >= 18 && age <= 60` | `age >= 18 and age <= 60` |
| Confusing division | `10 / 3` expecting 3 | `10 // 3` |
| Confusing equality and identity | Using `is` for list values | Use `==` for value equality |
| Invalid conversion | `int("hello")` | Validate input before conversion |
| Dividing by zero | `10 / 0` | Check the divisor before division |

---

# 16. Practice Exercises

Try to solve these exercises independently.

## Exercise 1: Personal Information

Accept the following information from the user:

- Full name
- Age
- City
- Height
- Percentage

Display the information with appropriate labels.

Also display the data type of each value.

## Exercise 2: Two-Number Calculator

Accept two numbers and calculate:

- Addition
- Subtraction
- Multiplication
- Division
- Floor division
- Modulus
- Exponentiation

## Exercise 3: Student Marks Calculator

Accept marks in five subjects.

Calculate:

1. Total marks.
2. Average marks.
3. Percentage.

Assume every subject is out of 100.

## Exercise 4: Simple Interest

Accept principal, rate and time.

Calculate simple interest using the appropriate formula.

## Exercise 5: Temperature Converter

Accept a temperature in Celsius and convert it into Fahrenheit.

## Exercise 6: Even or Odd

Accept an integer and determine whether it is even or odd using the modulus operator.

## Exercise 7: Eligibility Checker

Accept:

- Age
- Whether the user has an identity card

Check whether the user satisfies both conditions:

- Age must be at least 18.
- The user must have an identity card.

Use logical operators.

## Exercise 8: Membership Testing

Create a list of five programming languages.

Ask the user to enter a language.

Check whether the entered language exists in the list using `in`.

## Exercise 9: Equality vs Identity

Create two separate lists containing identical values.

Check:

- Whether their values are equal.
- Whether they refer to the same object.

Then assign one list to another variable and repeat the checks.

Explain the difference.

## Exercise 10: Operator Precedence

Without executing the program, predict the output.

```python
a = 10
b = 5
c = 2

result = a + b * c ** 2

print(result)
```

Now execute it and explain the order of operations.

---

# 17. Quick Revision Questions

1. What is the purpose of the `input()` function?
2. What data type does `input()` return?
3. Why do we need type conversion?
4. What is the difference between `int()` and `float()`?
5. What happens when we convert `"Hello"` into an integer?
6. What is the difference between `/` and `//`?
7. What is the purpose of the modulus operator?
8. What does the exponentiation operator `**` do?
9. What is operator precedence?
10. What is the difference between `=` and `==`?
11. What is the difference between `and` and `or`?
12. What is short-circuit evaluation?
13. What are assignment operators?
14. What does the `in` operator check?
15. What is the difference between `==` and `is`?
16. Why should we use `is None` when checking for None?
17. What are bitwise operators?

---

# 18. Day 02 Learning Checklist

By the end of this lecture, you should be able to:

- [ ] Accept user input using `input()`.
- [ ] Explain why `input()` returns a string.
- [ ] Convert strings into integers and floating-point values.
- [ ] Convert values using `str()` and `bool()`.
- [ ] Perform arithmetic operations.
- [ ] Understand floor division and modulus.
- [ ] Apply operator precedence.
- [ ] Use comparison operators.
- [ ] Combine conditions using logical operators.
- [ ] Use assignment operators.
- [ ] Check membership using `in` and `not in`.
- [ ] Differentiate equality from object identity.
- [ ] Understand basic bitwise operations.
- [ ] Build small interactive programs.

---

# END OF DAY 02

**Code Impact Academy**

*Learn. Build. Understand.*

**Next Lecture: Day 03 — Conditional Statements in Python**

Topics: `if`, `elif`, `else`, nested conditions, logical conditions and practical decision-making programs.