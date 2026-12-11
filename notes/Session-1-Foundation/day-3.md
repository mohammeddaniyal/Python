# CODE IMPACT ACADEMY
# Python Programming — Day 03
## Conditional Statements & Decision Making

**Course:** Python & Django Backend Development  
**Phase:** Python Fundamentals  
**Lecture:** Day 03  
**Duration:** 90 Minutes

---

# 1. Introduction to Decision Making

Until now, we have written programs that execute instructions one after another.

But real-world applications need to make decisions.

Consider some examples:

- If a student's marks are above 40, they pass.
- If a person's age is 18 or above, they are eligible to vote.
- If a user's password is correct, allow login.
- If an account balance is sufficient, allow a transaction.

In all these situations, the program must evaluate a condition and decide what to execute.

This is called **decision making** or **conditional execution**.

Python provides the following constructs:

1. `if`
2. `if-else`
3. `if-elif-else`
4. Nested conditional statements
5. Conditional expressions
6. `match-case`

---

# 2. Understanding Conditions

A condition is an expression that is evaluated to determine whether something is true or false.

Example:

```python
age = 90

print(age >= 18)
```

Output:

```text
True
```

Here:

- `age >= 18` is the condition.
- Python evaluates the expression.
- The result is `True`.

Another example:

```python
age = 15

print(age >= 18)
```

Output:

```text
False
```

Conditional statements use these results to control program execution.

---

# 3. The if Statement

The `if` statement executes a block of code only when a condition is true.

### Syntax

```python
if condition:
    statement
```

Important syntax rules:

- Write `if` followed by a condition.
- Use a colon `:` after the condition.
- Indent the statements inside the block.
- The block executes only when the condition evaluates to true.

### Example 1: Age verification

```python
age = 90

if age >= 18:
    print("You are eligible to vote")

print("Program completed")
```

Output:

```text
You are eligible to vote
Program completed
```

### Explanation

1. Python checks whether `age >= 18`.
2. The condition is true.
3. The indented statement executes.
4. Python continues with the next statement.

### Example 2: Condition is false

```python
age = 15

if age >= 18:
    print("You are eligible to vote")

print("Program completed")
```

Output:

```text
Program completed
```

Why?

Because the condition is false, Python skips the indented block.

### Important: Python vs C/C++/JavaScript

**C++:**

```cpp
if (age >= 18) {
    cout << "Eligible";
}
```

**JavaScript:**

```javascript
if (age >= 18) {
    console.log("Eligible");
}
```

**Python:**

```python
if age >= 18:
    print("Eligible")
```

Notice the differences:

- Python does not require parentheses around a normal condition.
- Python uses `:` to begin the block.
- Python uses indentation instead of curly braces.

Parentheses are still allowed in Python when they improve readability or are needed for grouping expressions.

---

# 4. The if-else Statement

Sometimes a program must choose between two alternatives.

For example:

- If a student passes, display Pass.
- Otherwise, display Fail.

The `if-else` statement handles both possibilities.

### Syntax

```python
if condition:
    statements
else:
    statements
```

If the condition is true, the `if` block executes.

Otherwise, the `else` block executes.

### Example 1: Even or odd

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

### Explanation

We use the modulus operator `%` to calculate the remainder.

If a number is divisible by 2, its remainder is zero.

Therefore:

```python
number % 2 == 0
```

checks whether the number is even.

### Example 2: Pass or fail

```python
marks = int(input("Enter your marks: "))

if marks >= 40:
    print("Congratulations! You passed.")
else:
    print("You failed.")
```

Input:

```text
Enter your marks: 75
```

Output:

```text
Congratulations! You passed.
```

### Important point

An `else` statement does not have its own condition.

It executes whenever the associated `if` condition is false.

---

# 5. The if-elif-else Statement

What if we have more than two possible outcomes?

Consider a student's grading system:

| Marks | Grade |
|---|---|
| 90–100 | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| Below 60 | F |

We need to check multiple conditions.

For this, Python provides `elif`.

`elif` means "else if".

### Syntax

```python
if condition1:
    statements

elif condition2:
    statements

elif condition3:
    statements

else:
    statements
```

Python evaluates the conditions from top to bottom.

The first condition that evaluates to true has its block executed. The remaining branches are skipped.

### Example: Grade calculator

```python
marks = int(input("Enter your marks: "))

if marks >= 90:
    print("Grade A")

elif marks >= 80:
    print("Grade B")

elif marks >= 70:
    print("Grade C")

elif marks >= 60:
    print("Grade D")

else:
    print("Grade F")
```

Input:

```text
Enter your marks: 85
```

Output:

```text
Grade B
```

### How does Python evaluate this?

Suppose the student enters 85.

**First condition:**

```python
marks >= 90
```

85 >= 90 is false.

**Second condition:**

```python
marks >= 80
```

85 >= 80 is true.

Python executes:

```python
print("Grade B")
```

The remaining conditions are skipped.

### Important: Order of conditions matters

Consider this incorrect program:

```python
marks = 85

if marks >= 60:
    print("Grade D")

elif marks >= 70:
    print("Grade C")

elif marks >= 80:
    print("Grade B")

elif marks >= 90:
    print("Grade A")
```

Output:

```text
Grade D
```

Why?

Because 85 is already greater than 60.

Python executes the first matching condition and never checks the remaining branches.

**Always arrange overlapping conditions from the most restrictive or highest threshold to the lowest when using this grading pattern.**

### Validating marks

Our previous example assumes valid marks.

A better version also checks the allowed range:

```python
marks = int(input("Enter your marks: "))

if marks < 0 or marks > 100:
    print("Invalid marks")

elif marks >= 90:
    print("Grade A")

elif marks >= 80:
    print("Grade B")

elif marks >= 70:
    print("Grade C")

elif marks >= 60:
    print("Grade D")

else:
    print("Grade F")
```

This is more reliable because it prevents marks outside the 0–100 range from receiving a grade.

---

# 6. Nested if Statements

A nested conditional means writing one conditional statement inside another conditional block.

In simple words, an `if` statement inside another `if` statement.

### Syntax

```python
if condition1:

    if condition2:
        statements

    else:
        statements

else:
    statements
```

### Example: Login system

Imagine a login system that checks a username first and then checks the password.

```python
username = input("Enter username: ")
password = input("Enter password: ")

if username == "admin":

    if password == "12345":
        print("Login successful")

    else:
        print("Incorrect password")

else:
    print("Username not found")
```

### Example output 1

```text
Enter username: admin
Enter password: 12345
Login successful
```

### Example output 2

```text
Enter username: admin
Enter password: wrong
Incorrect password
```

### Example output 3

```text
Enter username: ali
Enter password: 12345
Username not found
```

### Understanding the execution

First, Python checks:

```python
username == "admin"
```

If true, it enters the outer block.

Then it checks:

```python
password == "12345"
```

If that is true, login succeeds.

Otherwise, the password is incorrect.

If the username itself is incorrect, Python never enters the inner condition.

### Practical example: Scholarship eligibility

Suppose a scholarship requires:

- The student must score at least 85 marks.
- The student must have family income below 300000.

```python
marks = int(input("Enter marks: "))
income = int(input("Enter family income: "))

if marks >= 85:

    if income < 300000:
        print("Scholarship approved")

    else:
        print("Income criteria not satisfied")

else:
    print("Marks criteria not satisfied")
```

Nested conditions are useful when one decision depends on the result of another decision.

---

# 7. Combining Conditions with Logical Operators

Sometimes we need to check multiple conditions together.

Python provides three logical operators:

- `and`
- `or`
- `not`

We studied these operators in Day 02. Now we will use them inside conditional statements.

## 7.1 Using and

The `and` operator requires both conditions to be true.

Example:

A student is eligible for admission if:

- Marks are at least 60.
- Attendance is at least 75%.

```python
marks = int(input("Enter marks: "))
attendance = int(input("Enter attendance percentage: "))

if marks >= 60 and attendance >= 75:
    print("Eligible for admission")

else:
    print("Not eligible for admission")
```

Both conditions must be satisfied.

## 7.2 Using or

The `or` operator requires at least one condition to be true.

Example:

A user gets a discount if they are either a student or a senior citizen.

```python
is_student = input("Are you a student? (yes/no): ")
age = int(input("Enter your age: "))

if is_student == "yes" or age >= 60:
    print("Discount available")

else:
    print("No discount")
```

Only one condition needs to be true.

## 7.3 Using not

The `not` operator reverses the result of a condition.

Example:

```python
is_logged_in = False

if not is_logged_in:
    print("Please log in first")

else:
    print("Welcome")
```

Output:

```text
Please log in first
```

---

# 8. Truthy and Falsy Values

This is an important Python-specific concept.

In Python, conditions do not always need to produce an explicit Boolean value.

Python can evaluate different types of values as either truthy or falsy.

### What are truthy and falsy values?

**Truthy values:** Values that Python considers true in a conditional context.

**Falsy values:** Values that Python considers false in a conditional context.

### Common falsy values

| Value | Type |
|---|---|
| `False` | bool |
| `None` | NoneType |
| `0` | int |
| `0.0` | float |
| `""` | str |
| `[]` | list |
| `()` | tuple |
| `{}` | dict |
| `set()` | set |

Most other values are truthy.

### Example 1: Empty string

```python
name = ""

if name:
    print("Name entered")

else:
    print("Name is empty")
```

Output:

```text
Name is empty
```

Because an empty string is falsy.

### Example 2: Non-empty string

```python
name = "Daniyal"

if name:
    print("Name entered")

else:
    print("Name is empty")
```

Output:

```text
Name entered
```

Because a non-empty string is truthy.

### Example 3: Zero

```python
number = 0

if number:
    print("Number is non-zero")

else:
    print("Number is zero")
```

Output:

```text
Number is zero
```

### Example 4: Empty list

```python
students = []

if students:
    print("Students are available")

else:
    print("No students found")
```

Output:

```text
No students found
```

### Example 5: Non-empty list

```python
students = ["Ali", "Ahmed"]

if students:
    print("Students are available")

else:
    print("No students found")
```

Output:

```text
Students are available
```

### Why is this useful?

Consider a registration form.

We can check whether a user entered their name:

```python
name = input("Enter your name: ")

if name:
    print("Welcome", name)

else:
    print("Name is required")
```

This is a simple and readable way to check whether a value is empty.

**Important:** A string containing spaces, such as `"   "`, is still truthy. To check whether a user entered meaningful text, we can use `name.strip()`.

---

# 9. Conditional Expressions (Ternary-style Operator)

In C, C++ and JavaScript, we use the ternary operator to write short conditional expressions.

Python has a similar feature, but its syntax is different.

### C++ / JavaScript

```cpp
string result = (age >= 18) ? "Adult" : "Minor";
```

### Python

```python
result = "Adult" if age >= 18 else "Minor"
```

### Syntax

```python
value_if_true if condition else value_if_false
```

### Example: Even or odd

```python
number = 10

result = "Even" if number % 2 == 0 else "Odd"

print(result)
```

Output:

```text
Even
```

### Example: Pass or fail

```python
marks = 75

result = "Pass" if marks >= 40 else "Fail"

print(result)
```

Output:

```text
Pass
```

### Important point

Conditional expressions are useful when the decision is simple.

For complicated logic, regular `if-else` statements are easier to read.

---

# 10. match-case Statement

Python introduced structural pattern matching in Python 3.10.

It allows us to match a value against different patterns.

For beginners, we can initially understand it as a cleaner way to handle certain multiple-choice decisions.

### Syntax

```python
match expression:

    case pattern1:
        statements

    case pattern2:
        statements

    case _:
        statements
```

The underscore `_` is commonly used as a wildcard pattern. It matches anything not matched by an earlier case.

### Example: Day selection

```python
day = int(input("Enter day number: "))

match day:

    case 1:
        print("Monday")

    case 2:
        print("Tuesday")

    case 3:
        print("Wednesday")

    case 4:
        print("Thursday")

    case 5:
        print("Friday")

    case 6:
        print("Saturday")

    case 7:
        print("Sunday")

    case _:
        print("Invalid day")
```

Input:

```text
Enter day number: 3
```

Output:

```text
Wednesday
```

### Understanding case _

Suppose the user enters 10.

None of the specified cases match.

Python executes:

```python
case _:
    print("Invalid day")
```

Output:

```text
Invalid day
```

### Example: Simple calculator

```python
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

operator = input("Enter operator (+, -, *, /): ")

match operator:

    case "+":
        print("Result:", a + b)

    case "-":
        print("Result:", a - b)

    case "*":
        print("Result:", a * b)

    case "/":
        if b != 0:
            print("Result:", a / b)
        else:
            print("Cannot divide by zero")

    case _:
        print("Invalid operator")
```

### Important differences between match-case and switch

Python's `match-case` is more powerful than a traditional C/C++ switch statement.

It supports structural pattern matching, including matching sequences, mappings and object patterns.

For this course, we will use only simple value matching initially.

---

# 11. Comparison: Conditional Statements Across Languages

Since you already know C, C++ and JavaScript, let's compare their syntax.

| Feature | C/C++ | JavaScript | Python |
|---|---|---|---|
| if | `if (condition)` | `if (condition)` | `if condition:` |
| else | `else` | `else` | `else:` |
| else if | `else if` | `else if` | `elif` |
| Code blocks | `{}` | `{}` | Indentation |
| Ternary | `? :` | `? :` | `x if condition else y` |
| Switch-like | `switch` | `switch` | `match-case` |

### Example: Same logic in three languages

**C++:**

```cpp
int age = 90;

if (age >= 18) {
    cout << "Adult";
}
else {
    cout << "Minor";
}
```

**JavaScript:**

```javascript
let age = 90;

if (age >= 18) {
    console.log("Adult");
}
else {
    console.log("Minor");
}
```

**Python:**

```python
age = 90

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

The logic is identical, but Python uses indentation and a colon to define code blocks.

---

# 12. Practical Programs

Now let's combine our concepts into complete programs.

## Program 1: Positive, Negative or Zero

```python
number = int(input("Enter a number: "))

if number > 0:
    print("Positive number")

elif number < 0:
    print("Negative number")

else:
    print("Zero")
```

Input:

```text
Enter a number: -10
```

Output:

```text
Negative number
```

## Program 2: Largest of Two Numbers

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

if a > b:
    print("First number is greater")

elif b > a:
    print("Second number is greater")

else:
    print("Both numbers are equal")
```

## Program 3: Largest of Three Numbers

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    print("First number is largest")

elif b >= a and b >= c:
    print("Second number is largest")

else:
    print("Third number is largest")
```

This program also handles equal values correctly.

## Program 4: Grade Calculator

```python
marks = int(input("Enter your marks: "))

if marks < 0 or marks > 100:
    print("Invalid marks")

elif marks >= 90:
    print("Grade A")

elif marks >= 80:
    print("Grade B")

elif marks >= 70:
    print("Grade C")

elif marks >= 60:
    print("Grade D")

elif marks >= 40:
    print("Grade E")

else:
    print("Fail")
```

## Program 5: Leap Year Checker

A leap year generally satisfies these rules:

1. A year divisible by 400 is a leap year.
2. Otherwise, a year divisible by 100 is not a leap year.
3. Otherwise, a year divisible by 4 is a leap year.
4. All other years are not leap years.

Python program:

```python
year = int(input("Enter a year: "))

if year % 400 == 0:
    print("Leap year")

elif year % 100 == 0:
    print("Not a leap year")

elif year % 4 == 0:
    print("Leap year")

else:
    print("Not a leap year")
```

Example:

```text
Enter a year: 2000
Leap year
```

Another example:

```text
Enter a year: 1900
Not a leap year
```

## Program 6: Login System

```python
username = input("Enter username: ")
password = input("Enter password: ")

if username == "admin" and password == "12345":
    print("Login successful")

else:
    print("Invalid username or password")
```

This is only a learning example. Real applications should never store passwords directly in source code.

## Program 7: Simple Calculator Using if-elif-else

```python
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

operator = input("Enter operator (+, -, *, /): ")

if operator == "+":
    print("Result:", a + b)

elif operator == "-":
    print("Result:", a - b)

elif operator == "*":
    print("Result:", a * b)

elif operator == "/":

    if b != 0:
        print("Result:", a / b)

    else:
        print("Cannot divide by zero")

else:
    print("Invalid operator")
```

This program combines:

- Input
- Type conversion
- Comparison operators
- Conditional statements
- Nested conditions
- Arithmetic operators

---

# 13. Common Mistakes

| Mistake | Incorrect | Correct |
|---|---|---|
| Missing colon | `if age >= 18` | `if age >= 18:` |
| Incorrect indentation | Statement aligned outside block | Indent block statements |
| Using `elseif` | `elseif age > 18:` | `elif age > 18:` |
| Using `&&` | `age >= 18 && age <= 60` | `age >= 18 and age <= 60` |
| Using `||` | `a == 10 || b == 20` | `a == 10 or b == 20` |
| Incorrect equality | `if age = 18:` | `if age == 18:` |
| Incorrect condition order | Broad condition before specific condition | Arrange conditions carefully |
| Comparing incompatible types | `age >= "18"` | `age >= 18` |
| Forgetting fallback | No handling for other cases | Use `else` when appropriate |

### Important: IndentationError

Incorrect:

```python
age = 90

if age >= 18:
print("Adult")
```

Correct:

```python
age = 90

if age >= 18:
    print("Adult")
```

Python relies on indentation to identify code blocks.

---

# 14. Practice Exercises

Try to solve the following exercises independently.

## Exercise 1: Positive, Negative or Zero

Accept a number and determine whether it is positive, negative or zero.

## Exercise 2: Even or Odd

Accept an integer and determine whether it is even or odd.

## Exercise 3: Largest of Three Numbers

Accept three numbers and display the largest.

Also handle cases where two or all three numbers are equal.

## Exercise 4: Grade Calculator

Accept marks between 0 and 100.

Use the following grading criteria:

| Marks | Grade |
|---|---|
| 90–100 | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| 40–59 | E |
| Below 40 | Fail |

Handle invalid marks.

## Exercise 5: Leap Year

Accept a year and determine whether it is a leap year.

## Exercise 6: Voting Eligibility

Accept a person's age.

If the age is at least 18, display eligible; otherwise display not eligible.

## Exercise 7: Login Validation

Accept username and password.

Check whether both match predefined values.

Display an appropriate message.

## Exercise 8: Simple Calculator

Accept two numbers and an operator.

Perform the selected arithmetic operation.

Handle division by zero and invalid operators.

## Exercise 9: Scholarship Eligibility

A student receives a scholarship if:

- Marks are at least 85.
- Family income is below 300000.

Use logical operators to determine eligibility.

## Exercise 10: Student Admission

Create an admission eligibility program.

Conditions:

- The student must have at least 60 marks.
- Attendance must be at least 75%.
- If marks are below 60, display a marks-related message.
- If marks are sufficient but attendance is below 75%, display an attendance-related message.
- Otherwise, approve admission.

Use nested conditional statements.

## Exercise 11: Day Selection

Accept a number from 1 to 7.

Use `match-case` to display the corresponding weekday.

For invalid numbers, display an appropriate message.

## Exercise 12: Conditional Expression

Accept a number and determine whether it is positive or negative using a conditional expression.

Also consider zero.

---

# 15. Quick Revision Questions

1. What is decision making in programming?
2. What is the purpose of the `if` statement?
3. What is the difference between `if` and `if-else`?
4. What is the purpose of `elif`?
5. How does Python evaluate an `if-elif-else` structure?
6. What is a nested conditional statement?
7. What is the difference between `and` and `or`?
8. What are truthy and falsy values?
9. Why is an empty string considered falsy?
10. What is a conditional expression?
11. How is Python's conditional expression different from the ternary operator in C++?
12. What is `match-case`?
13. What is the purpose of `case _`?
14. Why is indentation important in Python?
15. Why does the order of conditions matter?

---

# 16. Day 03 Learning Checklist

By the end of this lecture, you should be able to:

- [ ] Understand conditional execution.
- [ ] Use the `if` statement.
- [ ] Use `if-else`.
- [ ] Use `if-elif-else`.
- [ ] Write nested conditional statements.
- [ ] Combine conditions using `and`, `or` and `not`.
- [ ] Understand truthy and falsy values.
- [ ] Write conditional expressions.
- [ ] Understand basic `match-case` syntax.
- [ ] Solve real-world decision-making problems.
- [ ] Write programs using multiple conditions.

---

# END OF DAY 03

**Code Impact Academy**

*Learn. Build. Understand.*

**Next Lecture: Day 04 — Loops in Python**

Topics: `for`, `while`, `range()`, `break`, `continue`, nested loops and practical iteration problems.