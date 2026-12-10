# Day 05 – Practical Applications of Strings & Formatting

## Learning Objective

In this practical, we will use Python concepts learned from Day 1 to Day 5 to build small useful features and one complete console application.

We will practice:
- String methods and string operations
- String formatting using f-strings
- User input and type conversion
- Arithmetic and comparison operators
- Conditional statements
- Loops

---

# Part 1: Mini Examples

These examples demonstrate how string operations and formatting are used in everyday applications.

### 1. Clean and Format a Name

```python
name = input("Enter your name: ")

name = name.strip().title()

print("Welcome,", name)
```

**Example:**

Input: `"   daniyal ali   "`

Output: `Welcome, Daniyal Ali`

- `strip()` removes unnecessary spaces.
- `title()` capitalizes the first letter of each word.

### 2. Count Words in a Sentence

```python
sentence = input("Enter a sentence: ")

words = sentence.split()

print("Total words:", len(words))
```

`split()` separates a sentence into words, and `len()` counts them.

### 3. Check an Email Address

```python
email = input("Enter your email: ")

if "@" in email and "." in email:
    print("Email format looks valid")
else:
    print("Invalid email format")
```

This is only a basic format check, not complete email validation.

### 4. Format a Price

```python
price = 1250.5

print(f"Product Price: ₹{price:,.2f}")
```

Output:

```text
Product Price: ₹1,250.50
```

- `,` adds thousands separators.
- `.2f` displays two decimal places.

### 5. Generate a Student ID

```python
roll_number = "BCA202612"

student_id = "CI-" + roll_number[-4:]

print(f"Student ID: {student_id}")
```

Output:

```text
Student ID: CI-2612
```

`[-4:]` extracts the last four characters.

---

# Part 2: Main Application

# Student Profile & Result Manager

## Application Overview

Let's build a small application that collects student information, calculates academic results, and displays a formatted result card.

### Application Features

1. Accept student details.
2. Clean and format the student's name.
3. Generate a student ID.
4. Collect marks in three subjects.
5. Calculate total marks and percentage.
6. Determine pass/fail status.
7. Assign a grade.
8. Display a formatted result card.

## Step 1: Collect Student Information

```python
name = input("Enter student name: ")
roll_number = input("Enter roll number: ")
course = input("Enter course name: ")

name = name.strip().title()
course = course.strip().upper()

student_id = "CI-" + roll_number[-4:]
```

Here we use:
- `input()` to collect information.
- `strip()` to remove unnecessary spaces.
- `title()` and `upper()` to format text.
- Slicing to generate the student ID.

## Step 2: Collect Subject Marks

We have three subjects:

- Python
- C Programming
- Web Development

```python
subjects = ["Python", "C Programming", "Web Development"]

marks = []

for subject in subjects:

    while True:
        value = input(f"Enter marks in {subject} (0-100): ")

        if value.isdigit() and 0 <= int(value) <= 100:
            marks.append(int(value))
            break
        else:
            print("Please enter valid marks between 0 and 100.")
```

**What is happening?**

- `for` visits each subject.
- `while` repeats the input until valid marks are entered.
- `isdigit()` checks whether the input contains digits.
- `int()` converts the input into an integer.
- `append()` adds the marks to the list.
- `break` exits the validation loop.

## Step 3: Calculate the Result

```python
total = sum(marks)

percentage = (total / 300) * 100

average = total / 3

print("Total Marks:", total)
print("Percentage:", percentage)
print("Average:", average)
```

We use arithmetic operators to calculate the student's performance.

## Step 4: Determine Pass or Fail

A student must score at least 33 marks in every subject to pass.

```python
if all(mark >= 33 for mark in marks):
    status = "PASS"
else:
    status = "FAIL"
```

`all()` checks whether every subject satisfies the condition.

## Step 5: Assign a Grade

```python
if status == "FAIL":
    grade = "F"
elif percentage >= 90:
    grade = "A+"
elif percentage >= 75:
    grade = "A"
elif percentage >= 60:
    grade = "B"
elif percentage >= 45:
    grade = "C"
else:
    grade = "D"
```

Conditions are checked from top to bottom. The first matching condition determines the grade.

## Step 6: Display the Result Card

```python
print("\n" + "=" * 40)

print("          STUDENT RESULT CARD")

print("=" * 40)

print(f"Student Name : {name}")
print(f"Student ID   : {student_id}")
print(f"Roll Number  : {roll_number}")
print(f"Course       : {course}")

print("-" * 40)

for i in range(len(subjects)):
    print(f"{subjects[i]:<22} {marks[i]:>5}")

print("-" * 40)

print(f"Total Marks  : {total}/300")
print(f"Percentage  : {percentage:.2f}%")
print(f"Average      : {average:.2f}")
print(f"Status       : {status}")
print(f"Grade        : {grade}")

print("=" * 40)
print("       RESULT GENERATED SUCCESSFULLY")
print("=" * 40)
```

### Understanding the Formatting

| Syntax | Purpose |
|---|---|
| `f"..."` | Insert variables into strings |
| `:.2f` | Display two decimal places |
| `:<22` | Left-align text in 22 spaces |
| `:>5` | Right-align text in 5 spaces |
| `"=" * 40` | Repeat a character 40 times |

---

# Part 3: Complete Application

Students should combine all six steps into one Python file named:

`student_result_manager.py`

The application should follow this flow:

```text
START
  |
  v
Collect Student Information
  |
  v
Generate Student ID
  |
  v
Collect Marks for 3 Subjects
  |
  v
Calculate Total and Percentage
  |
  v
Check Pass or Fail
  |
  v
Assign Grade
  |
  v
Display Formatted Result Card
  |
  v
END
```

## Sample Output

```text
========================================
          STUDENT RESULT CARD
========================================
Student Name : Daniyal Ali
Student ID   : CI-2612
Roll Number  : BCA202612
Course       : BCA
----------------------------------------
Python                    85
C Programming             78
Web Development           92
----------------------------------------
Total Marks  : 255/300
Percentage   : 85.00%
Average      : 85.00
Status       : PASS
Grade        : A
========================================
       RESULT GENERATED SUCCESSFULLY
========================================
```

---

# Part 4: Small Improvements (Optional)

Once the basic application works, students can try these improvements:

1. Add a fourth subject.
2. Display the highest and lowest marks.
3. Display the student's name in uppercase in the result heading.
4. Ask for the student's email and perform a basic format check.
5. Display a different message for students who fail.

# Final Concept Revision

| Day | Concepts applied |
|---|---|
| Day 1 | Variables, data types, input, output, type conversion |
| Day 2 | Arithmetic, comparison, logical and membership operators |
| Day 3 | if, elif, else, conditions |
| Day 4 | for, while, break, iteration |
| Day 5 | String methods, slicing, string formatting, f-strings |

**Remember:** The goal is not to memorize this application. Understand how different concepts work together to solve one practical problem.