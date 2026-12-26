
# Python OOP Fundamentals
## Part 2: Methods & Object Initialization

### Learning Objectives

After completing this part, you should be able to:

- Understand the difference between functions and methods.
- Create and call instance methods.
- Understand the purpose of `self`.
- Explain how Python passes an object to an instance method.
- Initialize objects using `__init__()`.
- Understand the basic difference between `__new__()` and `__init__()`.

---

## 1. Functions vs Methods

In Python, a **function** is a reusable block of code that performs a particular task.

A **method** is a function defined inside a class and associated with that class or its objects.

### Example: A Normal Function

```python
def greet():
    print("Hello!")

greet()
```

**Output:**
```text
Hello!
```

Here, `greet()` is a normal function. It is not defined inside a class.

### Example: A Method

```python
class Student:

    def greet(self):
        print("Hello, student!")

s1 = Student()
s1.greet()
```

**Output:**
```text
Hello, student!
```

Here, `greet()` is an instance method because it is defined inside the `Student` class and is called through an object.

**Important:** Every method is a function defined within a class, but not every function is a method.

---

## 2. What Is `self`?

`self` is a reference to the current object.

It allows an instance method to access and work with the attributes and other methods of the object that called it.

Consider this example:

```python
class Student:

    def introduce(self):
        print("I am a student.")

s1 = Student()
s1.introduce()
```

When we call:

```python
s1.introduce()
```

Python automatically passes `s1` as the first argument to the method.

Conceptually, the call is equivalent to:

```python
Student.introduce(s1)
```

Therefore, `self` refers to `s1` inside the method.

### Why Do We Need `self`?

Consider a student object with a name:

```python
class Student:

    def introduce(self):
        print("My name is", self.name)

s1 = Student()
s1.name = "Ali"

s1.introduce()
```

**Output:**
```text
My name is Ali
```

The expression `self.name` accesses the `name` attribute belonging to the object that called the method.

Now consider another object:

```python
s2 = Student()
s2.name = "Ahmed"

s2.introduce()
```

**Output:**
```text
My name is Ahmed
```

The same method works with different objects because `self` refers to the object making the call.

### Important Points About `self`

- `self` is not a Python keyword.
- It is a naming convention followed by Python programmers.
- It must be the first parameter of a normal instance method.
- Python automatically passes the calling object when the method is called through an instance.
- You do not normally pass `self` manually.

---

## 3. How Python Passes the Object to a Method

Let's understand the two ways to call an instance method.

```python
class Student:

    def introduce(self):
        print("Hello from Student")

s1 = Student()

s1.introduce()
Student.introduce(s1)
```

**Output:**
```text
Hello from Student
Hello from Student
```

Both calls execute the same method.

| Method call | What Python does |
|---|---|
| `s1.introduce()` | Automatically passes `s1` |
| `Student.introduce(s1)` | We explicitly pass `s1` |

When you access an instance method through an object, Python creates a bound method that already knows which object it belongs to.

**Remember:** `self` is not automatically written by you. Python supplies the object when the method is called through an instance.

---

## 4. The `__init__()` Method

So far, we have created objects and assigned attributes separately.

For example:

```python
class Student:
    pass

s1 = Student()
s1.name = "Ali"
s1.age = 22
```

This works, but imagine creating hundreds of student objects.

You would need to assign their attributes individually.

Python provides a special method called `__init__()` to initialize an object's attributes when it is created.

### Basic Syntax

```python
class Student:

    def __init__(self, name, age):
        self.name = name
        self.age = age
```

Now create an object:

```python
s1 = Student("Ali", 22)

print(s1.name)
print(s1.age)
```

**Output:**
```text
Ali
22
```

### How Does It Work?

Look at this line:

```python
s1 = Student("Ali", 22)
```

Python creates the object and calls `__init__()` to initialize it with the supplied values.

Conceptually, the initialization receives:

```python
self.name = "Ali"
self.age = 22
```

Here:

- `self` refers to the newly created object.
- `name` receives `"Ali"`.
- `age` receives `22`.
- `self.name` and `self.age` become instance attributes.

### Creating Multiple Objects

```python
class Student:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        print("My name is", self.name)
        print("My age is", self.age)


s1 = Student("Ali", 22)
s2 = Student("Ahmed", 24)

s1.introduce()
print("----------------")
s2.introduce()
```

**Output:**
```text
My name is Ali
My age is 22
----------------
My name is Ahmed
My age is 24
```

Both objects use the same class and methods, but each object maintains its own attribute values.

---

## 5. Can We Give Default Values in `__init__()`?

Yes. We can provide default parameter values just like normal Python functions.

```python
class Student:

    def __init__(self, name, course="Python"):
        self.name = name
        self.course = course


s1 = Student("Ali")
s2 = Student("Ahmed", "Java")

print(s1.name, s1.course)
print(s2.name, s2.course)
```

**Output:**
```text
Ali Python
Ahmed Java
```

If the course is not provided, Python uses the default value `"Python"`.

---

## 6. Is `__init__()` a Constructor?

You will often hear programmers call `__init__()` the constructor.

That is a common beginner-friendly description, but technically, `__init__()` is an **initializer**, not the method that creates the object.

Python separates object creation and initialization.

- `__new__()` creates and returns a new object.
- `__init__()` initializes the already-created object.

For now, remember this distinction:

```text
Student("Ali", 22)
       |
       v
   __new__()
       |
       v
 Object is created
       |
       v
   __init__()
       |
       v
 Object is initialized
```

You generally do not need to define `__new__()` when writing ordinary application classes. Python provides the default object-creation behaviour.

---

## 7. Important: `__init__()` Does Not Create a New Object Every Time

Consider this example:

```python
class Student:

    def __init__(self, name):
        self.name = name


s1 = Student("Ali")

print(s1.name)

s1.__init__("Ahmed")

print(s1.name)
```

**Output:**
```text
Ali
Ahmed
```

The second call does not create another object.

It simply executes the initialization method again on the existing object and changes its `name` attribute.

This is technically possible, but manually calling `__init__()` is not normal application practice.

---

## 8. Mini Examples

### Example 1: Student Information

```python
class Student:

    def __init__(self, name, roll_no):
        self.name = name
        self.roll_no = roll_no

    def display(self):
        print("Name:", self.name)
        print("Roll Number:", self.roll_no)


s1 = Student("Ali", 101)
s2 = Student("Ahmed", 102)

s1.display()
print("----------")
s2.display()
```

### Example 2: Product Details

```python
class Product:

    def __init__(self, name, price):
        self.name = name
        self.price = price

    def show_details(self):
        print("Product:", self.name)
        print("Price:", self.price)


p1 = Product("Keyboard", 1200)
p2 = Product("Mouse", 500)

p1.show_details()
p2.show_details()
```

### Example 3: Simple Calculator

```python
class Calculator:

    def __init__(self, a, b):
        self.a = a
        self.b = b

    def add(self):
        print("Addition:", self.a + self.b)

    def multiply(self):
        print("Multiplication:", self.a * self.b)


c1 = Calculator(10, 5)

c1.add()
c1.multiply()
```

---

## 9. Quick Revision

| Concept | Meaning |
|---|---|
| Function | Reusable block of code |
| Method | Function defined inside a class |
| `self` | Reference to the current object |
| Instance method | Method that receives the calling object |
| `__init__()` | Initializes an object's attributes |
| `__new__()` | Creates and returns a new object |
| Default arguments | Values used when arguments are not supplied |

### Key Takeaways

1. Methods define the behaviour of objects.
2. `self` refers to the current object.
3. Python automatically passes the calling object to an instance method.
4. `__init__()` initializes an object when it is created.
5. Different objects can use the same methods while maintaining their own data.
6. Technically, `__new__()` creates an object and `__init__()` initializes it.

---

**Next Part: Python OOP Fundamentals — Part 3: Encapsulation & Attribute Access**

In the next part, we will explore how Python handles attribute access, public and non-public naming conventions, double-underscore attributes, and name mangling.
