# Day 08 – Python Functions: Practical Programs

## Part 1: Mini Programs

### Program 1: Create and Call a Function

**Task:** Create a function that displays a welcome message.

```python
def welcome():
    print("Welcome to Python Programming!")


welcome()
```

**Output:**

```text
Welcome to Python Programming!
```

**Concepts Used:**
- Defining a function using `def`.
- Calling a function.
- Function execution.

### Program 2: Function with Parameters

**Task:** Create a function that accepts two numbers and displays their sum.

```python
def add_numbers(a, b):
    result = a + b
    print("Sum:", result)


add_numbers(10, 20)
add_numbers(50, 30)
```

**Output:**

```text
Sum: 30
Sum: 80
```

**Concepts Used:**
- Parameters: `a` and `b`.
- Arguments: `10, 20` and `50, 30`.
- Passing different values to the same function.

### Program 3: Function with Return Value

**Task:** Create a function that calculates the square of a number and returns the result.

```python
def square(number):
    return number * number


result = square(5)

print("Square:", result)
```

**Output:**

```text
Square: 25
```

**Concepts Used:**
- `return` statement.
- Storing returned values in variables.
- Using function results in other operations.

### Program 4: Default and Keyword Arguments

**Task:** Create a function that displays student information.

```python
def student_info(name, course="Python"):
    print("Name:", name)
    print("Course:", course)


student_info("Aman")
student_info("Riya", "Django")

student_info(course="Python", name="Rahul")
```

**Output:**

```text
Name: Aman
Course: Python

Name: Riya
Course: Django

Name: Rahul
Course: Python
```

**Concepts Used:**
- Default arguments.
- Keyword arguments.
- Calling a function with or without optional values.

---

## Part 2: Guided Application

# Student Result Calculator

**Objective:** Create a simple application that calculates a student's total marks, average and result using multiple functions.

### Requirements

The program should:

1. Accept the student's name.
2. Accept marks in three subjects.
3. Calculate the total marks.
4. Calculate the average.
5. Check whether the student has passed or failed.
6. Display a formatted result.

### Complete Program

```python
# Function to calculate total marks
def calculate_total(m1, m2, m3):
    return m1 + m2 + m3


# Function to calculate average
def calculate_average(total):
    return total / 3


# Function to check result
def check_result(m1, m2, m3):

    if m1 >= 33 and m2 >= 33 and m3 >= 33:
        return "Pass"

    return "Fail"


# Function to display student result
def display_result(name, total, average, result):

    print("\n========== STUDENT RESULT ==========")

    print("Student Name:", name)
    print("Total Marks:", total)
    print("Average:", round(average, 2))
    print("Result:", result)

    print("====================================")


# Main program

name = input("Enter student name: ")

mark1 = int(input("Enter marks in English: "))
mark2 = int(input("Enter marks in Mathematics: "))
mark3 = int(input("Enter marks in Computer: "))


total = calculate_total(mark1, mark2, mark3)

average = calculate_average(total)

result = check_result(mark1, mark2, mark3)

display_result(name, total, average, result)
```

### Sample Output

```text
Enter student name: Aman
Enter marks in English: 75
Enter marks in Mathematics: 82
Enter marks in Computer: 90

========== STUDENT RESULT ==========
Student Name: Aman
Total Marks: 247
Average: 82.33
Result: Pass
====================================
```

### Understanding the Application

| Function | Responsibility |
|---|---|
| `calculate_total()` | Calculates total marks |
| `calculate_average()` | Calculates average marks |
| `check_result()` | Checks pass or fail |
| `display_result()` | Displays the result |

**Important Learning:** Instead of writing the entire program inside one block, we divided it into smaller functions. Each function performs one specific task.

This makes the program easier to understand, test, reuse and maintain.

---

## Part 3: Independent Practice

Try solving these questions yourself.

### Question 1: Even or Odd

Create a function that accepts a number and returns whether it is even or odd.

**Example:**

```text
Input: 8
Output: Even
```

### Question 2: Find the Largest Number

Create a function that accepts three numbers and returns the largest number.

**Example:**

```text
Input: 10, 25, 15
Output: 25
```

### Question 3: Simple Interest Calculator

Create a function that accepts principal, rate and time, then returns simple interest.

Formula:

\[
SI = \frac{P \times R \times T}{100}
\]

**Example:**

```text
Principal: 10000
Rate: 5
Time: 2

Simple Interest: 1000
```

### Question 4: Temperature Converter

Create a function that converts Celsius into Fahrenheit.

Formula:

\[
F = (C \times \frac{9}{5}) + 32
\]

**Example:**

```text
Input: 25
Output: 77.0°F
```

### Question 5: Password Checker

Create a function that accepts a password and checks whether it matches a predefined password.

**Example:**

```text
Input: python123
Output: Login Successful
```

---

## Day 08 – Practical Revision

After completing these programs, you should be able to:

- Define and call functions.
- Pass arguments to functions.
- Use parameters and return values.
- Understand default and keyword arguments.
- Divide a larger program into smaller functions.
- Reuse functions in different parts of a program.