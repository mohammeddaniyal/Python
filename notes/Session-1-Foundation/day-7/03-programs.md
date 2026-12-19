# Day 07 – Practical Applications of Dictionaries & Sets

## Learning Objective

In this practical, we will learn how to store structured information using dictionaries and perform operations on unique collections using sets.

We will build a simple **Student Information Manager**.

---

# Part 1: Mini Examples

### 1. Store and Display Student Information

```python
student = {
    "name": "Daniyal",
    "course": "BCA",
    "marks": 85
}

print("Name:", student["name"])
print("Course:", student["course"])
print("Marks:", student["marks"])
```

**Concepts used:** Dictionary creation and accessing values using keys.

### 2. Add and Update Information

```python
student = {
    "name": "Ali",
    "course": "BCA"
}

student["marks"] = 90
student["course"] = "B.Tech"

print(student)
```

**Concepts used:** Adding and updating dictionary elements.

### 3. Find Common Subjects

```python
student1 = {"Python", "Java", "HTML"}
student2 = {"Python", "C++", "HTML"}

common = student1 & student2

print("Common Subjects:", common)
```

Output (order may vary):

```text
{'Python', 'HTML'}
```

**Concepts used:** Sets and intersection.

### 4. Remove Duplicate Names

```python
names = ["Ali", "Sara", "Ali", "John", "Sara"]

unique_names = set(names)

print(unique_names)
```

**Concepts used:** Lists and sets.

Note: Set output order is not guaranteed.

---

# Part 2: Main Application

# Student Information Manager

## Application Overview

Let's build a small application that stores student details, manages their subjects, and displays their information.

### Application Features

1. Store student details using dictionaries.
2. Display student information.
3. Add and update student details.
4. Store enrolled subjects using sets.
5. Find common subjects between students.
6. Display a formatted student report.

## Step 1: Create Student Records

```python
students = {
    "BCA001": {
        "name": "Ali",
        "course": "BCA",
        "marks": 85
    },
    "BCA002": {
        "name": "Sara",
        "course": "BCA",
        "marks": 92
    }
}
```

Here:
- The outer dictionary stores student records.
- Each student has a unique ID as the key.
- Each student's details are stored in another dictionary.

## Step 2: Display Student Information

```python
student = students["BCA001"]

print("Name:", student["name"])
print("Course:", student["course"])
print("Marks:", student["marks"])
```

We access the student's record using the ID and then access individual values using their keys.

## Step 3: Add a New Student

```python
students["BCA003"] = {
    "name": "John",
    "course": "BCA",
    "marks": 78
}

print("New student added successfully!")
```

A new key-value pair is added to the main dictionary.

## Step 4: Update Student Marks

```python
students["BCA001"]["marks"] = 95

print("Marks updated successfully!")
```

We access the student's nested dictionary and update the marks.

## Step 5: Store Student Subjects Using Sets

```python
student1_subjects = {"Python", "Java", "HTML"}
student2_subjects = {"Python", "C++", "HTML"}

print("Student 1 Subjects:", student1_subjects)
print("Student 2 Subjects:", student2_subjects)
```

Sets are useful here because duplicate subject entries are not needed.

## Step 6: Find Common Subjects

```python
common_subjects = student1_subjects & student2_subjects

print("Common Subjects:", common_subjects)
```

The intersection operator `&` returns subjects that both students have in common.

## Step 7: Display All Student Records

```python
for student_id, details in students.items():

    print("\n" + "=" * 35)

    print(f"Student ID : {student_id}")
    print(f"Name       : {details['name']}")
    print(f"Course     : {details['course']}")
    print(f"Marks      : {details['marks']}")

    print("=" * 35)
```

Here:
- `items()` provides each key-value pair.
- The loop processes every student.
- Nested dictionary keys access individual details.

---

# Part 3: Complete Application Flow

Combine the steps into one Python file named:

`student_information_manager.py`

The application should follow this flow:

```text
START
  |
  v
Create Student Records
  |
  v
Display Student Information
  |
  v
Add a New Student
  |
  v
Update Student Marks
  |
  v
Create Subject Sets
  |
  v
Find Common Subjects
  |
  v
Display All Student Records
  |
  v
END
```

## Sample Output

```text
===================================
Student ID : BCA001
Name       : Ali
Course     : BCA
Marks      : 95
===================================

===================================
Student ID : BCA002
Name       : Sara
Course     : BCA
Marks      : 92
===================================

===================================
Student ID : BCA003
Name       : John
Course     : BCA
Marks      : 78
===================================
```

Common Subjects:

```text
{'Python', 'HTML'}
```

*The order of set elements may vary.*

---

# Part 4: Independent Practice

Try these tasks without looking at the examples.

1. Create a dictionary containing your name, age, course and city. Display each value.
2. Add a new key called `email` to the dictionary.
3. Update the student's course.
4. Create two sets containing programming languages. Find their common languages.
5. Create a list containing duplicate numbers and remove the duplicates using a set.

---

# Final Concept Revision

| Concept | Application |
|---|---|
| Dictionary | Storing student information |
| Key-value pairs | Accessing student details |
| Nested dictionary | Managing multiple student records |
| `get()` | Safely retrieving values |
| `items()` | Iterating through student records |
| `update()` | Modifying student details |
| Set | Storing unique subjects |
| Intersection `&` | Finding common subjects |
| Set conversion | Removing duplicates |

**Remember:** Dictionaries help us organize information using meaningful keys, while sets help us work with unique elements and compare collections.