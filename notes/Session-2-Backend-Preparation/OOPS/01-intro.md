# Python OOP Fundamentals
## Part 1 — Classes, Objects & Attributes

### Learning Objectives

After completing this guide, you should understand:

- What Object-Oriented Programming (OOP) is.
- What classes and objects are.
- How to create objects in Python.
- What attributes are and how they work.
- The difference between instance and class attributes.
- How dynamic attribute assignment works.
- What `__dict__` does.
- How attribute shadowing works.

---

# 1. Introduction to Object-Oriented Programming

**Object-Oriented Programming (OOP)** is a programming approach in which we organize programs around objects.

An object can contain:

- **Data:** Information about the object.
- **Behaviour:** Actions that the object can perform.

For example, consider a student:

| Data | Behaviour |
|---|---|
| Name | Introduce themselves |
| Roll number | Display details |
| Course | Calculate marks |

OOP allows us to organize related data and behaviour together.

### Why do we need OOP?

Imagine developing a college management system containing hundreds of students.

Writing separate variables for every student would become difficult to manage.

OOP allows us to create a reusable structure and generate multiple objects from it.

---

# 2. Understanding Classes

A **class** is a blueprint or template used to create objects.

It defines the structure and behaviour that its objects can have.

### Creating a class in Python

We use the `class` keyword.

```python
class Student:
    pass
```

Let's understand the code:

- `class` is the keyword used to define a class.
- `Student` is the class name.
- `pass` is a placeholder statement that allows us to leave the class body empty temporarily.

**Naming convention:** Class names generally use PascalCase, where each word begins with a capital letter.

Examples:

```python
Student
BankAccount
EmployeeDetails
```

---

# 3. Understanding Objects

An **object** is an instance of a class.

Once a class is defined, we can create multiple objects from it.

### Example

```python
class Student:
    pass

s1 = Student()
s2 = Student()

print(s1)
print(s2)
```

Here:

- `Student` is the class.
- `s1` is the first object.
- `s2` is the second object.
- `Student()` creates a new object.

Both objects belong to the same class, but they are separate objects with independent identities.

### Creating multiple objects

We can create as many objects as required using one class.

```python
s1 = Student()
s2 = Student()
s3 = Student()
```

Each variable refers to a separate Student object.

### Python vs Java and C++

In Java, object creation commonly uses `new`:

```java
Student s1 = new Student();
```

In C++, we commonly create objects using declarations such as:

```cpp
Student s1;
```

In Python, we call the class:

```python
s1 = Student()
```

Python does not require the `new` keyword.

---

# 4. Understanding Attributes

**Attributes are variables associated with an object or a class.**

They represent the information stored by objects.

For example, a student can have:

- Name
- Roll number
- Course
- Marks

### Creating attributes

Python allows us to assign attributes directly to an object.

```python
class Student:
    pass

s1 = Student()

s1.name = "Ali"
s1.roll_no = 101
s1.course = "Python"

print(s1.name)
print(s1.roll_no)
print(s1.course)
```

Output:

```text
Ali
101
Python
```

Notice that we didn't declare `name`, `roll_no`, or `course` inside the class.

We added them directly to the object.

This is called **dynamic attribute assignment**.

Python allows ordinary objects to receive new attributes while the program is running.

### Attributes belong to individual objects

Consider:

```python
class Student:
    pass

s1 = Student()
s2 = Student()

s1.name = "Ali"

print(s1.name)
print(s2.name)
```

Output:

```text
Ali
AttributeError
```

Why?

Because we assigned `name` only to `s1`.

The objects `s1` and `s2` are separate. Adding an attribute to one does not automatically add it to the other.

### Important note

We can create attributes dynamically, but in properly structured applications, instance attributes are generally initialized inside the `__init__()` method.

We will learn that in Part 2.

---

# 5. What is `__dict__`?

Python objects generally maintain an internal attribute dictionary called `__dict__`.

It stores the attributes assigned directly to an object.

### Example

```python
class Student:
    pass

s1 = Student()

s1.name = "Ali"
s1.age = 21
s1.course = "Python"

print(s1.__dict__)
```

Output:

```python
{
    'name': 'Ali',
    'age': 21,
    'course': 'Python'
}
```

### What is its use?

`__dict__` is useful for:

1. Inspecting an object's stored attributes.
2. Debugging objects.
3. Working with object data dynamically.
4. Understanding where instance attributes are stored.

We can also access and update attributes through this dictionary:

```python
s1.__dict__["age"] = 22

print(s1.age)
```

Output:

```text
22
```

### Important distinction

`__dict__` is not the object itself. It is a dictionary containing the object's directly stored attributes.

Not every Python object has an instance `__dict__`. For example, classes using `__slots__` can restrict or eliminate it.

---

# 6. Dictionary vs Class

A common question is:

**If dictionaries can store student information, why do we need classes?**

Let's compare both approaches.

### Using a dictionary

```python
student = {
    "name": "Ali",
    "roll_no": 101,
    "course": "Python"
}

print(student["name"])
```

### Using a class

```python
class Student:
    pass

student = Student()

student.name = "Ali"
student.roll_no = 101
student.course = "Python"

print(student.name)
```

Both can store the same information, but they serve different purposes.

| Dictionary | Class |
|---|---|
| General-purpose key-value data structure | Defines a custom type |
| Access using `student["name"]` | Access using `student.name` |
| Flexible data storage | Can define structured data and behaviour |
| No class-based object model | Supports methods, inheritance and encapsulation |

**Remember:** A dictionary is a general-purpose data container. A class allows us to define our own type of object, including its data, behaviour and rules.

A dictionary can also store functions, so the distinction is not simply that dictionaries store data while classes store behaviour.

---

# 7. Instance Attributes vs Class Attributes

Python provides two important ways to define attributes.

### A. Instance Attributes

Instance attributes belong to individual objects.

Different objects can have different values for the same attribute.

```python
class Student:
    pass

s1 = Student()
s2 = Student()

s1.name = "Ali"
s2.name = "Ahmed"

print(s1.name)
print(s2.name)
```

Output:

```text
Ali
Ahmed
```

Here, each object has its own `name` attribute.

### B. Class Attributes

Class attributes are defined directly inside the class body.

They belong to the class and can be accessed through the class or its instances.

```python
class Student:
    college = "ABC College"

s1 = Student()
s2 = Student()

print(s1.college)
print(s2.college)
print(Student.college)
```

Output:

```text
ABC College
ABC College
ABC College
```

Notice that we didn't assign `college` separately to either object.

Both objects can access the class attribute through normal attribute lookup.

### Difference between the two

| Instance Attribute | Class Attribute |
|---|---|
| Belongs to an individual object | Belongs to the class |
| Usually stores object-specific data | Usually stores shared class-level data |
| Defined using the instance | Defined directly inside the class |
| Each object can have its own value | Shared through normal attribute lookup |

### Where should we define attributes?

| Location | Attribute type |
|---|---|
| Inside `__init__()` using `self` | Instance attribute |
| Directly inside the class body | Class attribute |
| Outside the class using an object | Instance attribute |

We will explore `self` and `__init__()` in Part 2.

---

# 8. Understanding Attribute Shadowing

This is an important behaviour of Python class attributes.

Consider:

```python
class Student:
    college = "ABC College"

s1 = Student()
s2 = Student()

s1.college = "XYZ College"

print(s1.college)
print(s2.college)
print(Student.college)
```

Output:

```text
XYZ College
ABC College
ABC College
```

### Why does this happen?

Initially, neither object has its own `college` attribute.

When Python evaluates:

```python
s1.college = "XYZ College"
```

It creates a new instance attribute named `college` on `s1`.

It does not modify the class attribute.

Now, when Python looks for an attribute:

1. It first checks the object's own attributes.
2. If it doesn't find the attribute, it checks the class.
3. If the attribute is still not found, Python continues searching according to its attribute lookup rules.

Therefore:

- `s1.college` returns `"XYZ College"` from the instance.
- `s2.college` returns `"ABC College"` from the class.
- `Student.college` returns `"ABC College"` from the class.

This behaviour is called **attribute shadowing**.

### Inspecting the attributes

```python
print(s1.__dict__)
print(s2.__dict__)
print(Student.__dict__["college"])
```

Output:

```text
{'college': 'XYZ College'}
{}
ABC College
```

This shows exactly where the values are stored.

---

# 9. Mini Examples

These examples combine the concepts covered in this guide.

### Example 1 — Student Information

Create a Student class and two student objects. Assign different names, roll numbers and courses to each object.

```python
class Student:
    pass

s1 = Student()
s2 = Student()

s1.name = "Ali"
s1.roll_no = 101
s1.course = "Python"

s2.name = "Ahmed"
s2.roll_no = 102
s2.course = "Java"

print(s1.name, s1.roll_no, s1.course)
print(s2.name, s2.roll_no, s2.course)
```

### Example 2 — College Information

Create a Student class with a common college name. Create three objects and assign each a different student name.

```python
class Student:
    college = "ABC College"

s1 = Student()
s2 = Student()
s3 = Student()

s1.name = "Ali"
s2.name = "Ahmed"
s3.name = "Sara"

print(s1.name, s1.college)
print(s2.name, s2.college)
print(s3.name, s3.college)
```

### Example 3 — Understanding Attribute Shadowing

Create a class with a class attribute named `college`. Change the college value for only one object and observe the results.

```python
class Student:
    college = "ABC College"

s1 = Student()
s2 = Student()

s1.college = "XYZ College"

print(s1.college)
print(s2.college)
print(Student.college)

print(s1.__dict__)
print(s2.__dict__)
```

Observe how the instance and class attributes behave independently.

---

# 10. Quick Revision

| Concept | Meaning |
|---|---|
| OOP | Programming approach based on objects |
| Class | Blueprint used to create objects |
| Object | Instance of a class |
| Attribute | Data associated with an object or class |
| Instance Attribute | Attribute belonging to an individual object |
| Class Attribute | Attribute defined on the class |
| Dynamic Assignment | Adding attributes while the program runs |
| `__dict__` | Dictionary of directly stored attributes |
| Attribute Shadowing | Instance attribute taking precedence over a class attribute |

### Key Takeaways

- One class can create multiple objects.
- Each object has its own identity.
- Objects can maintain independent instance attributes.
- Python supports dynamic attribute assignment.
- Class attributes can be accessed through instances.
- Instance attributes take precedence over class attributes during normal attribute lookup.
- `__dict__` helps inspect attributes stored directly on an object.

**Next Part:** Python OOP Fundamentals — Part 2: Methods, `self` and `__init__()`.
