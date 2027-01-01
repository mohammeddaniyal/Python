# Python OOP — Polymorphism
## Complete Student Guide

## 1. Why Do We Need Polymorphism?

Imagine we are building an Employee Management System for Code Impact.

We have different types of employees:

- Developer writes code.
- Instructor teaches students.
- Manager manages the team.

Each employee performs a different kind of work.

We could create separate methods for each employee:

```python
class Developer:
    def write_code(self):
        print("Developer is writing code")


class Instructor:
    def teach_students(self):
        print("Instructor is teaching students")


class Manager:
    def manage_team(self):
        print("Manager is managing the team")
```

This works, but imagine we want to create a common function that tells any employee to start working.

We would need to handle different method names separately.

Wouldn't it be easier if every employee had a common method called `work()`, but each employee could implement it differently?

This is where **Polymorphism** becomes useful.

## 2. What Is Polymorphism?

The word Polymorphism comes from two words:

- Poly = Many
- Morph = Forms

Therefore, polymorphism means **one interface or common operation with multiple forms of behaviour**.

In Python, polymorphism allows us to use a common method, operation, or interface with different objects, where each object can provide its own behaviour.

For example:

```python
class Developer:
    def work(self):
        print("Developer is writing code")


class Instructor:
    def work(self):
        print("Instructor is teaching students")


class Manager:
    def work(self):
        print("Manager is managing the team")
```

All three classes have a method called `work()`, but their implementations are different.

```python
dev = Developer()
teacher = Instructor()
manager = Manager()

dev.work()
teacher.work()
manager.work()
```

**Output:**

```text
Developer is writing code
Instructor is teaching students
Manager is managing the team
```

Notice that the method name is the same, but the behaviour changes depending on the object.

That is the basic idea of polymorphism.

---

## 3. Duck Typing

### Understanding the concept

You may have heard this famous phrase:

"If it walks like a duck and quacks like a duck, treat it like a duck."

The idea is simple:

We don't necessarily need to know an object's actual identity. We can focus on its behaviour.

In programming, this means we care about what an object can do rather than which class it belongs to.

### Example

```python
class Developer:
    def work(self):
        print("Writing code")


class Instructor:
    def work(self):
        print("Teaching students")


class Robot:
    def work(self):
        print("Performing automated tasks")


def start_work(employee):
    employee.work()
```

Now let's create objects and pass them to the same function.

```python
dev = Developer()
teacher = Instructor()
robot = Robot()

start_work(dev)
start_work(teacher)
start_work(robot)
```

**Output:**

```text
Writing code
Teaching students
Performing automated tasks
```

### What happened here?

Look carefully at the `start_work()` function:

```python
def start_work(employee):
    employee.work()
```

The function does not check whether the object belongs to the `Developer`, `Instructor`, or `Robot` class.

It simply attempts to call the `work()` method.

If the object provides a compatible `work()` method, the function can work with it.

Even though `Robot` does not inherit from `Developer` or `Instructor`, it can still be passed to the same function.

### What if the method does not exist?

```python
class Student:
    def study(self):
        print("Studying Python")


student = Student()

start_work(student)
```

**Output:**

```text
AttributeError
```

Why?

Because the `Student` object does not provide a `work()` method.

Python attempts to access and call that method, but the attribute cannot be found.

### Important points

- Duck Typing does not require inheritance.
- Objects do not need to belong to the same class hierarchy.
- The object must provide the behaviour expected by the code.
- Having a method with the right name is not always sufficient; its parameters and behaviour must also be compatible.

**Remember:** We care about what an object can do, not what class it belongs to.

---

## 4. Method Overriding

### The problem

Imagine we have an `Employee` parent class.

Every employee has a common behaviour called `work()`.

However, a Developer and an Instructor perform different types of work.

We want the parent class to provide a common method, but each child class should be able to provide its own implementation.

This is called **Method Overriding**.

### What is Method Overriding?

Method overriding occurs when a child class provides its own implementation of an instance method that is already defined in its parent class.

The method name is the same, but the child class changes the behaviour.

### Example

```python
class Employee:
    def work(self):
        print("Employee is working")


class Developer(Employee):
    def work(self):
        print("Developer is writing code")


class Instructor(Employee):
    def work(self):
        print("Instructor is teaching students")
```

Let's create objects:

```python
dev = Developer()
teacher = Instructor()

dev.work()
teacher.work()
```

**Output:**

```text
Developer is writing code
Instructor is teaching students
```

### Understanding what happened

1. `Employee` defines a common `work()` method.
2. `Developer` inherits from `Employee`.
3. `Developer` defines its own `work()` method.
4. `Instructor` also inherits from `Employee`.
5. `Instructor` defines its own `work()` method.

Both child classes override the parent's method.

When we call `dev.work()`, Python finds the `work()` method in the `Developer` class.

When we call `teacher.work()`, Python finds the `work()` method in the `Instructor` class.

The child implementation takes precedence during method lookup.

### What if the child class does not override the method?

```python
class Employee:
    def work(self):
        print("Employee is working")


class Developer(Employee):
    pass


dev = Developer()
dev.work()
```

**Output:**

```text
Employee is working
```

Since `Developer` does not provide its own implementation, Python uses the inherited method from `Employee`.

### Important points

- Method overriding requires inheritance.
- The parent and child methods have the same name.
- The child class provides a specialised implementation.
- Python does not require an `override` keyword.
- The child implementation does not automatically execute the parent implementation.

---

## 5. Runtime Polymorphism

Now let's understand something important.

How does Python decide which version of `work()` should execute?

This happens through **dynamic method dispatch**, which is commonly associated with runtime polymorphism.

### Example

```python
class Employee:
    def work(self):
        print("Employee is working")


class Developer(Employee):
    def work(self):
        print("Developer is writing code")


class Instructor(Employee):
    def work(self):
        print("Instructor is teaching students")


def start_work(employee):
    employee.work()


dev = Developer()
teacher = Instructor()

start_work(dev)
start_work(teacher)
```

**Output:**

```text
Developer is writing code
Instructor is teaching students
```

### What happens internally?

When we execute:

```python
start_work(dev)
```

The `dev` object is passed to the `employee` parameter.

Inside the function:

```python
employee.work()
```

Python looks up the method based on the actual object, which is a `Developer`.

Therefore, it executes:

```python
Developer.work()
```

Similarly, when we pass an `Instructor` object, Python executes:

```python
Instructor.work()
```

### Important points

- The actual object determines which overridden method is executed.
- Python performs method lookup at runtime.
- Python does not need a `virtual` keyword.
- The same function can work with different objects from the inheritance hierarchy.

### Comparison with C++ and Java

In C++, runtime polymorphism typically uses virtual functions and base-class pointers or references.

In Java, overridden instance methods use dynamic dispatch automatically.

In Python, instance method calls are dynamically dispatched by default. We do not need to declare methods as `virtual`.

---

## 6. Using `super()` with Method Overriding

Sometimes we don't want to completely replace the parent's behaviour.

We may want to execute the parent's method first and then add some specialised behaviour.

For this, we can use `super()`.

### Example

```python
class Employee:
    def work(self):
        print("Employee is performing general work")


class Developer(Employee):
    def work(self):
        super().work()
        print("Developer is writing code")
```

Now:

```python
dev = Developer()
dev.work()
```

**Output:**

```text
Employee is performing general work
Developer is writing code
```

### What happened?

```python
super().work()
```

Calls the next `work()` implementation in the method resolution order.

In this simple inheritance example, that is the parent's implementation.

After that, the child class executes its own additional statement.

**Remember:**

- Overriding replaces the inherited behaviour with a child implementation.
- `super()` allows the child implementation to reuse or extend behaviour from the next class in the inheritance order.
- Calling `super()` is optional. It is not automatically required when overriding.

---

## 7. Operator Overloading

So far, we have seen polymorphism with methods.

But what about operators?

Consider this:

```python
print(10 + 20)
print("Hello " + "World")
```

**Output:**

```text
30
Hello World
```

We used the same `+` operator, but its behaviour changed depending on the operands.

- With numbers, `+` performs addition.
- With strings, `+` concatenates strings.

This is an example of operator overloading provided by Python's built-in types.

Python also allows us to define how operators should behave with our own objects.

This is called **Operator Overloading**.

### Example: Overloading the `+` operator

Imagine we have two objects representing products, and we want to add their prices.

```python
class Product:
    def __init__(self, price):
        self.price = price

    def __add__(self, other):
        return self.price + other.price


p1 = Product(500)
p2 = Product(300)

total = p1 + p2

print(total)
```

**Output:**

```text
800
```

### Understanding `__add__()`

When we write:

```python
p1 + p2
```

Python uses the special method:

```python
p1.__add__(p2)
```

Our implementation tells Python what the `+` operator should do when used with two `Product` objects.

### Common operator overloading methods

| Operator | Special method |
|---|---|
| `+` | `__add__()` |
| `-` | `__sub__()` |
| `*` | `__mul__()` |
| `/` | `__truediv__()` |
| `==` | `__eq__()` |
| `<` | `__lt__()` |
| `>` | `__gt__()` |

### Example: Overloading `==`

```python
class Student:
    def __init__(self, roll_no):
        self.roll_no = roll_no

    def __eq__(self, other):
        return self.roll_no == other.roll_no


s1 = Student(101)
s2 = Student(101)
s3 = Student(102)

print(s1 == s2)
print(s1 == s3)
```

**Output:**

```text
True
False
```

Here, we defined equality based on the student's roll number.

Without our custom `__eq__()` implementation, ordinary user-defined objects generally use identity-based equality by default.

### Example: Overloading `str()`

Python also provides `__str__()` to control the human-readable string representation of an object.

```python
class Student:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Student Name: {self.name}"


s1 = Student("Ali")

print(s1)
```

**Output:**

```text
Student Name: Ali
```

When `print()` needs a string representation of the object, Python uses `__str__()`.

**Important:** Special methods such as `__add__()`, `__eq__()`, and `__str__()` are often called magic methods or dunder methods.

---

## (OPTIONAL)8. Function and Method Overloading in Python
First of all, you can omit this.. but if you are alike me [knowledege seeker] then 'Khushamdeed (خوش آمدید) '

If you have studied Java or C++, you may already know about function overloading.

### What is traditional function overloading?

In languages like Java and C++, we can define multiple methods with the same name but different parameter signatures.

For example, in Java:

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

The method name is the same, but the number of parameters is different.

The language selects the appropriate method based on the arguments.

### Does Python support traditional method overloading?

No. Python does not support traditional signature-based method overloading in the same way as Java or C++.

Consider:

```python
class Calculator:

    def add(self, a, b):
        return a + b

    def add(self, a, b, c):
        return a + b + c
```

What happens here?

The second `add()` definition replaces the first one in the class namespace.

Therefore:

```python
calc = Calculator()

print(calc.add(10, 20))
```

This raises a `TypeError` because the remaining `add()` method expects three arguments.

Python does not automatically select between the two definitions based on the number of arguments.

### How can we achieve similar behaviour?

Python provides several alternatives.

#### A. Using Default Arguments

```python
class Calculator:
    def add(self, a, b, c=0):
        return a + b + c


calc = Calculator()

print(calc.add(10, 20))
print(calc.add(10, 20, 30))
```

**Output:**

```text
30
60
```

Here, `c` has a default value of `0`.

If we provide only two arguments, Python uses the default value.

#### B. Using `*args`

`*args` allows a function to accept a variable number of positional arguments.

```python
class Calculator:
    def add(self, *numbers):
        return sum(numbers)


calc = Calculator()

print(calc.add(10, 20))
print(calc.add(10, 20, 30))
print(calc.add(10, 20, 30, 40))
```

**Output:**

```text
30
60
100
```

The `numbers` parameter collects the supplied positional arguments into a tuple.

We then use `sum()` to calculate their total.

#### C. Using `functools.singledispatch`

Python also provides a tool called `singledispatch` for type-based function dispatch.

It allows different implementations of a generic function to be registered for different types of its first argument.

```python
from functools import singledispatch


@singledispatch
def display(value):
    print("Default:", value)


@display.register
def _(value: int):
    print("Integer:", value)


@display.register
def _(value: str):
    print("String:", value)


display(100)
display("Python")
display(3.14)
```

**Output:**

```text
Integer: 100
String: Python
Default: 3.14
```

Python chooses an implementation based on the type of the first argument.

This is a form of generic function dispatch, not traditional signature-based method overloading.

---

## 9. Duck Typing vs Method Overriding

These two concepts are related to polymorphism, but they are not the same.

| Duck Typing | Method Overriding |
|---|---|
| Inheritance is not required. | Inheritance is required. |
| Focuses on object behaviour. | Child class provides its own implementation of an inherited method. |
| Objects can belong to unrelated classes. | Parent-child class relationship exists. |
| Compatibility is based on required operations. | Method lookup follows the inheritance hierarchy. |

### Example to remember

**Duck Typing:** A `Developer`, `Instructor`, and `Robot` can all be passed to the same function if they provide a compatible `work()` method.

**Method Overriding:** `Developer` and `Instructor` inherit from `Employee` and provide their own implementations of the parent's `work()` method.

Both approaches allow different objects to respond to a common operation.

---

## 10. Important Points to Remember

1. Polymorphism means one common operation or interface can have different behaviours.
2. Duck Typing focuses on what an object can do rather than its class.
3. Duck Typing does not require inheritance.
4. Method overriding happens when a child class provides its own implementation of an inherited method.
5. Python does not require an `override` keyword.
6. Runtime polymorphism uses dynamic method dispatch.
7. Python does not need a `virtual` keyword for ordinary instance method overriding.
8. `super()` can be used to reuse the next implementation in the method resolution order.
9. Operator overloading allows custom objects to define operator behaviour using special methods.
10. Python does not support traditional signature-based function or method overloading like Java and C++.
11. Default arguments, `*args`, and `singledispatch` provide alternative ways to handle different inputs.

---

## 11. Practice Questions

### A. Basic Understanding

1. What does polymorphism mean?
2. Why is polymorphism useful in object-oriented programming?
3. Explain Duck Typing in your own words.
4. Does Duck Typing require inheritance?
5. What is method overriding?
6. Does Python require an `override` keyword?
7. What is runtime polymorphism?
8. What is the purpose of `super()`?
9. What is operator overloading?
10. Does Python support traditional method overloading like Java?

### B. Predict the Output

**Question 1**

```python
class Animal:
    def sound(self):
        print("Animal sound")


class Dog(Animal):
    def sound(self):
        print("Bark")


class Cat(Animal):
    def sound(self):
        print("Meow")


animals = [Dog(), Cat(), Animal()]

for animal in animals:
    animal.sound()
```

Predict the output.

**Question 2**

```python
class Parent:
    def show(self):
        print("Parent method")


class Child(Parent):
    pass


obj = Child()
obj.show()
```

Predict the output.

**Question 3**

```python
class A:
    def display(self):
        print("A")


class B:
    def display(self):
        print("B")


def show(obj):
    obj.display()


show(A())
show(B())
```

Predict the output and identify the concept being used.

### C. Find the Error

**Question 4**

```python
class Student:
    def study(self):
        print("Studying")


def perform_task(obj):
    obj.work()


student = Student()
perform_task(student)
```

What is the problem?

**Question 5**

```python
class Calculator:
    def add(self, a, b):
        return a + b

    def add(self, a, b, c):
        return a + b + c


calc = Calculator()
print(calc.add(10, 20))
```

Why does this code fail?

### D. Coding Challenges

**Challenge 1: Employee Polymorphism**

Create a parent class `Employee` with a `work()` method.

Create three child classes:

- `Developer`
- `Instructor`
- `Manager`

Override the `work()` method in each class with a different message.

Create a common function `start_work()` that accepts an employee object and calls its `work()` method.

**Challenge 2: Duck Typing**

Create three unrelated classes:

- `Printer`
- `Scanner`
- `FaxMachine`

Each class should have a `start()` method with a different implementation.

Create a function called `operate_device()` that accepts any object and calls its `start()` method.

Demonstrate Duck Typing by passing all three objects to the function.

**Challenge 3: Operator Overloading**

Create a `BankAccount` class with a `balance` attribute.

Overload the `+` operator using `__add__()` so that adding two account objects returns their combined balance.

**Challenge 4: Calculator**

Create a `Calculator` class with an `add()` method.

Use default arguments to support adding either two or three numbers.

Then use `*args` to create another implementation that can accept any number of positional arguments.

---

## Final Revision

Remember these core ideas:

- **Polymorphism:** One common operation, different behaviours.
- **Duck Typing:** Focus on what an object can do.
- **Method Overriding:** A child class provides its own implementation of a parent's method.
- **Runtime Polymorphism:** The actual object's type determines which overridden method executes.
- **Operator Overloading:** Define how operators behave with custom objects.
- **Overloading Alternatives:** Use default arguments, `*args`, or `singledispatch` when different input patterns need to be handled.

The goal is not to memorise these definitions. Understand how the same operation can work with different objects and produce different results.