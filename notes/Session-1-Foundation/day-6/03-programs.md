# Day 06 – Practical Applications of Lists & Tuples

## Learning Objective

In this practical, we will use Lists and Tuples to store, access, modify and process collections of data.

We will build a small Student Marks Manager using the concepts learned in Day 06.

---

# Part 1: Mini Examples

### 1. Manage a Shopping List

```python
shopping_list = ["Milk", "Bread", "Eggs"]

shopping_list.append("Rice")

print("Shopping List:", shopping_list)

shopping_list.remove("Bread")

print("Updated List:", shopping_list)
```

**Concepts used:** List creation, `append()` and `remove()`.

### 2. Find the Highest and Lowest Marks

```python
marks = [85, 92, 76, 89, 95]

print("Highest Marks:", max(marks))
print("Lowest Marks:", min(marks))
print("Total Marks:", sum(marks))
```

**Concepts used:** Lists, `max()`, `min()` and `sum()`.

### 3. Store Fixed Student Information

```python
student = ("Daniyal", "BCA", "2026")

print("Name:", student[0])
print("Course:", student[1])
print("Batch:", student[2])
```

**Concepts used:** Tuple creation and indexing.

### 4. Remove Duplicate Values

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = list(set(numbers))

print(unique_numbers)
```

**Concepts used:** Lists and sets.

*Note: Sets do not guarantee the original list order. Sets will be covered in the next lesson.*

---

# Part 2: Main Application

# Student Marks Manager

## Application Overview

Let's create a simple application that stores student information and manages marks in different subjects.

### Application Features

1. Store student information using a tuple.
2. Store subject names and marks using lists.
3. Display all subjects and marks.
4. Add a new subject and its marks.
5. Calculate total and average marks.
6. Find the highest and lowest marks.
7. Display a formatted student report.

## Step 1: Store Student Information

```python
student = ("Daniyal Ali", "BCA", "BCA202612")

print("Student Name:", student[0])
print("Course:", student[1])
print("Roll Number:", student[2])
```

We use a tuple because this information is treated as fixed in our application.

## Step 2: Create Subject and Marks Lists

```python
subjects = ["Python", "C Programming", "Web Development"]

marks = [85, 78, 92]
```

Both lists use the same positions to connect subjects with their marks.

For example:
- `subjects[0]` is Python.
- `marks[0]` is 85.

## Step 3: Display All Subjects and Marks

```python
for i in range(len(subjects)):
    print(f"{subjects[i]:<22} {marks[i]}")
```

**Output:**

```text
Python                 85
C Programming          78
Web Development        92
```

Here:
- `len()` gets the number of subjects.
- `range()` generates their index positions.
- The loop accesses the subject and its corresponding marks.

## Step 4: Add a New Subject

```python
new_subject = input("Enter new subject: ")
new_marks = int(input("Enter marks: "))

subjects.append(new_subject)
marks.append(new_marks)

print("Subject added successfully!")
```

We use `append()` to add new elements to both lists.

## Step 5: Calculate Total and Average

```python
total = sum(marks)

average = total / len(marks)

print("Total Marks:", total)
print("Average Marks:", average)
```

The `sum()` function calculates the total, while `len()` gives the number of subjects.

## Step 6: Find Highest and Lowest Marks

```python
highest = max(marks)
lowest = min(marks)

print("Highest Marks:", highest)
print("Lowest Marks:", lowest)
```

## Step 7: Display the Final Student Report

```python
print("\n" + "=" * 40)

print("          STUDENT MARKS REPORT")

print("=" * 40)

print(f"Name       : {student[0]}")
print(f"Course     : {student[1]}")
print(f"Roll No.   : {student[2]}")

print("-" * 40)

for i in range(len(subjects)):
    print(f"{subjects[i]:<22} {marks[i]:>5}")

print("-" * 40)

print(f"Total      : {total}")
print(f"Average    : {average:.2f}")
print(f"Highest    : {highest}")
print(f"Lowest     : {lowest}")

print("=" * 40)
```

---

# Part 3: Complete Application Flow

Combine all seven steps into one Python file named:

`student_marks_manager.py`

The application should follow this flow:

```text
START
  |
  v
Store Student Information
  |
  v
Create Subject and Marks Lists
  |
  v
Display Existing Subjects
  |
  v
Add a New Subject and Marks
  |
  v
Calculate Total and Average
  |
  v
Find Highest and Lowest Marks
  |
  v
Display Student Report
  |
  v
END
```

## Sample Output

```text
========================================
          STUDENT MARKS REPORT
========================================
Name       : Daniyal Ali
Course     : BCA
Roll No.   : BCA202612
----------------------------------------
Python                    85
C Programming             78
Web Development           92
Java                      88
----------------------------------------
Total      : 343
Average    : 85.75
Highest    : 92
Lowest     : 78
========================================
```

*The sample output assumes Java with 88 marks was added during execution.*

---

# Part 4: Independent Practice

Try these without looking at the solutions.

1. Create a list of five favourite movies and display them one by one.
2. Create a list of numbers and find their sum and average.
3. Ask the user for a fruit name and add it to an existing list.
4. Create a tuple containing your course, batch and roll number. Display each value.
5. Create a marks list and display it in reverse order.

---

# Final Concept Revision

| Concept | Application |
|---|---|
| List creation | Storing subjects and marks |
| Indexing | Accessing student information and marks |
| `append()` | Adding a new subject and marks |
| `len()` | Counting subjects |
| `sum()` | Calculating total marks |
| `max()` and `min()` | Finding highest and lowest marks |
| `for` loop | Displaying all subjects |
| Tuple | Storing fixed student information |
| F-strings | Formatting the final report |

**Remember:** The goal is to understand how Lists and Tuples work together to manage real data. Focus on understanding the logic rather than memorising the complete application.