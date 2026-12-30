# Python OOP — Inheritance

## 1. Introduction to Inheritance

Inheritance is one of the important concepts of Object-Oriented Programming (OOP).

**Definition:** Inheritance is an OOP feature that allows one class to acquire the attributes and methods of another class.

In simple words, inheritance allows us to reuse existing code instead of writing the same code again.

### Why do we need inheritance?

Imagine we are developing an Employee Management System.

We have three types of employees:

- Developer
- Instructor
- Manager

All employees have some common information:

- Name
- Employee ID
- Salary

But each employee also has some specific information:

- Developer: Programming language
- Instructor: Subject taught
- Manager: Team size

If we create separate classes without inheritance, we may need to write the same attributes and methods repeatedly.

This creates **code duplication**.

Inheritance solves this problem by allowing us to create one common parent class and reuse its features in different child classes.

---

## 2. Understanding the Problem Without Inheritance

Consider the following example:

```python
class Developer:
    def __init__(self, name, employee_id, salary):
        self.name = name
        self.employee_id = employee_id
        self.salary = salary

    def display_details(self):
        print(self.name, self.employee_id, self.salary)


class Instructor:
    def __init__(self, name, employee_id, salary):
        self.name = name
        self.employee_id = employee_id
        self.salary = salary

    def display_details(self):
        print(self.name, self.employee_id, self.salary)
```

Notice that both classes contain:

- The same attributes.
- The same constructor logic.
- The same method.

We are repeating code.

Instead of doing this, we can use inheritance.

---

## 3. Basic Inheritance

We can create a common class called `Employee` and let other classes inherit from it.

### Syntax

```python
class ParentClass:
    # Parent class attributes and methods
    pass


class ChildClass(ParentClass):
    # Child class attributes and methods
    pass
```

The child class name is followed by the parent class name inside parentheses.

### Important terminology

| Term | Meaning |
|---|---|
| Parent class | The class whose features are inherited |
| Child class | The class that inherits features |
| Base class | Another name for parent class |
| Derived class | Another name for child class |
| Inheritance | Acquiring features from another class |

### Example

```python
class Employee:
    def __init__(self, name, employee_id, salary):
        self.name = name
        self.employee_id = employee_id
        self.salary = salary

    def display_details(self):
        print(f"Name: {self.name}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Salary: {self.salary}")


class Developer(Employee):
    pass


class Instructor(Employee):
    pass
```

Here:

- `Employee` is the parent class.
- `Developer` is a child class.
- `Instructor` is another child class.

Both child classes inherit the attributes and methods of `Employee`.

### Creating objects

```python
dev = Developer("Ali", 101, 40000)
teacher = Instructor("Ahmed", 102, 35000)

dev.display_details()
teacher.display_details()
```

**Output:**

```text
Name: Ali
Employee ID: 101
Salary: 40000

Name: Ahmed
Employee ID: 102
Salary: 35000
```

Notice that we didn't define `__init__()` or `display_details()` inside the child classes.

They inherited these features from `Employee`.

---

## 4. Parent Class vs Child Class Features

A parent class should contain common features, while child classes should contain their own specialised features.

For example:

| Common Employee Features | Developer | Instructor | Manager |
|---|---|---|---|
| Name | Yes | Yes | Yes |
| Employee ID | Yes | Yes | Yes |
| Salary | Yes | Yes | Yes |
| Programming language | Yes | No | No |
| Subject taught | No | Yes | No |
| Team size | No | No | Yes |

Let's implement this.

### Parent class

```python
class Employee:
    def __init__(self, name, employee_id, salary):
        self.name = name
        self.employee_id = employee_id
        self.salary = salary

    def display_details(self):
        print(f"Name: {self.name}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Salary: {self.salary}")
```

### Developer class

```python
class Developer(Employee):

    def __init__(self, name, employee_id, salary, language):
        super().__init__(name, employee_id, salary)
        self.language = language

    def write_code(self):
        print(f"{self.name} develops software using {self.language}")
```

### Instructor class

```python
class Instructor(Employee):

    def __init__(self, name, employee_id, salary, subject):
        super().__init__(name, employee_id, salary)
        self.subject = subject

    def teach(self):
        print(f"{self.name} teaches {self.subject}")
```

### Manager class

```python
class Manager(Employee):

    def __init__(self, name, employee_id, salary, team_size):
        super().__init__(name, employee_id, salary)
        self.team_size = team_size

    def manage_team(self):
        print(f"{self.name} manages {self.team_size} employees")
```

### Creating objects

```python
dev = Developer("Ali", 101, 40000, "Python")

teacher = Instructor("Ahmed", 102, 35000, "Java")

manager = Manager("Sara", 103, 60000, 8)
```

### Accessing methods

```python
dev.display_details()
dev.write_code()

teacher.display_details()
teacher.teach()

manager.display_details()
manager.manage_team()
```

**Output:**

```text
Name: Ali
Employee ID: 101
Salary: 40000
Ali develops software using Python

Name: Ahmed
Employee ID: 102
Salary: 35000
Ahmed teaches Java

Name: Sara
Employee ID: 103
Salary: 60000
Sara manages 8 employees
```

### What did we achieve?

- Common attributes and methods are defined only once in `Employee`.
- Each child class inherits those common features.
- Each child class can define its own attributes and methods.
- We reduced code duplication and organised our code better.

---

## 5. Understanding `super()`

`super()` is used to access methods from the next class in the inheritance chain.

One of its most common uses is calling the parent class's `__init__()` method.

### Example

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary


class Developer(Employee):
    def __init__(self, name, salary, language):
        super().__init__(name, salary)
        self.language = language
```

Create an object:

```python
dev = Developer("Ali", 40000, "Python")

print(dev.name)
print(dev.salary)
print(dev.language)
```

**Output:**

```text
Ali
40000
Python
```

### How does it work?

When we create a Developer object:

```python
dev = Developer("Ali", 40000, "Python")
```

Python executes the child's `__init__()` method.

Inside that method:

**Step 1:** `super().__init__(name, salary)` calls the next `__init__()` implementation in the inheritance chain, which here is `Employee.__init__()`.

It initializes:

```python
self.name = name
self.salary = salary
```

**Step 2:** The child initializes its own attribute:

```python
self.language = language
```

Now the Developer object has all three attributes.

### What happens if we don't use `super()`?

Consider:

```python
class Employee:
    def __init__(self, name):
        self.name = name


class Developer(Employee):
    def __init__(self, language):
        self.language = language
```

Now:

```python
dev = Developer("Python")

print(dev.language)
print(dev.name)
```

**Output:**

```text
Python

AttributeError
```

Why?

Because the child class defines its own `__init__()` and doesn't call the parent's initializer.

Therefore, `name` was never initialized.

**Important points:**

- If a child class does not define `__init__()`, it can inherit the parent's initializer.
- If a child class defines its own `__init__()`, the parent's initializer is not automatically called.
- Use `super().__init__()` when parent initialization is needed.
- `super()` can also call other inherited methods, not just constructors.

---

## 6. Method Overriding

Sometimes a child class needs to provide its own implementation of a method already defined in the parent class.

This is called **method overriding**.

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
        print("Instructor is teaching")
```

Create objects:

```python
dev = Developer()
teacher = Instructor()

dev.work()
teacher.work()
```

**Output:**

```text
Developer is writing code
Instructor is teaching
```

### What happened?

The parent class has a `work()` method.

Both child classes define their own `work()` methods.

When we call the method through a child object, Python finds the implementation in the child class first.

This is called method overriding.

### Calling the parent method using `super()`

Sometimes we want to execute the parent's implementation as well.

```python
class Employee:
    def work(self):
        print("Employee is working")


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
Employee is working
Developer is writing code
```

Here, `super().work()` calls the next `work()` implementation in the inheritance chain.

### Inheritance vs Method Overriding

| Inheritance | Method Overriding |
|---|---|
| Allows a child class to acquire parent features | Allows a child class to provide its own implementation of an inherited method |
| Promotes code reuse | Promotes specialised behaviour |
| Uses inheritance syntax | Uses the same method name in the child class |

---

## 7. Types of Inheritance

There are five commonly taught types of inheritance:

1. Single Inheritance
2. Multilevel Inheritance
3. Hierarchical Inheritance
4. Multiple Inheritance
5. Hybrid Inheritance

### 7.1 Single Inheritance

**Definition:** When one child class inherits from one parent class, it is called single inheritance.

Structure:

```text
       Animal
          |
         Dog
```

Example:

```python
class Animal:
    def eat(self):
        print("Animal is eating")


class Dog(Animal):
    def bark(self):
        print("Dog is barking")
```

Usage:

```python
dog = Dog()

dog.eat()
dog.bark()
```

**Output:**

```text
Animal is eating
Dog is barking
```

Here, `Dog` inherits from only one parent class, `Animal`.

### 7.2 Multilevel Inheritance

**Definition:** When a class inherits from another child class, forming an inheritance chain, it is called multilevel inheritance.

Structure:

```text
       Animal
          |
         Dog
          |
        Puppy
```

Example:

```python
class Animal:
    def eat(self):
        print("Animal is eating")


class Dog(Animal):
    def bark(self):
        print("Dog is barking")


class Puppy(Dog):
    def play(self):
        print("Puppy is playing")
```

Usage:

```python
puppy = Puppy()

puppy.eat()
puppy.bark()
puppy.play()
```

**Output:**

```text
Animal is eating
Dog is barking
Puppy is playing
```

Here, `Puppy` inherits from `Dog`, and `Dog` inherits from `Animal`.

Therefore, `Puppy` can access methods from both its parent and grandparent classes.

### 7.3 Hierarchical Inheritance

**Definition:** When multiple child classes inherit from the same parent class, it is called hierarchical inheritance.

Structure:

```text
          Employee
         /    |    \
        /     |     \
  Developer Instructor Manager
```

Example:

```python
class Employee:
    def work(self):
        print("Employee is working")


class Developer(Employee):
    pass


class Instructor(Employee):
    pass


class Manager(Employee):
    pass
```

Usage:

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
Employee is working
Employee is working
Employee is working
```

All three child classes inherit from the same parent class.

### 7.4 Multiple Inheritance

**Definition:** When one child class inherits from more than one parent class, it is called multiple inheritance.

Structure:

```text
      Writer       Speaker
          \         /
           \       /
          ContentCreator
```

Example:

```python
class Writer:
    def write(self):
        print("Writing content")


class Speaker:
    def speak(self):
        print("Speaking")


class ContentCreator(Writer, Speaker):
    pass
```

Usage:

```python
creator = ContentCreator()

creator.write()
creator.speak()
```

**Output:**

```text
Writing content
Speaking
```

Here, `ContentCreator` inherits from both `Writer` and `Speaker`.

Python supports multiple inheritance.

### 7.5 Hybrid Inheritance

**Definition:** When two or more types of inheritance are combined in one inheritance structure, it is called hybrid inheritance.

Example:

```python
class Person:
    def introduce(self):
        print("I am a person")


class Employee(Person):
    def work(self):
        print("I am working")


class Student(Person):
    def study(self):
        print("I am studying")


class WorkingStudent(Employee, Student):
    pass
```

Structure:

```text
             Person
             /    \
            /      \
       Employee   Student
            \      /
             \    /
         WorkingStudent
```

Usage:

```python
student = WorkingStudent()

student.introduce()
student.work()
student.study()
```

**Output:**

```text
I am a person
I am working
I am studying
```

This structure combines hierarchical and multiple inheritance.

---

## 8. MRO — Method Resolution Order

MRO stands for **Method Resolution Order**.

It determines the order in which Python searches for a method or attribute in an inheritance hierarchy.

This becomes particularly important in multiple inheritance.

### Example

```python
class A:
    def show(self):
        print("Class A")


class B:
    def show(self):
        print("Class B")


class C(A, B):
    pass
```

Now:

```python
obj = C()
obj.show()
```

**Output:**

```text
Class A
```

Why?

Because class `C` inherits from `A` first and then `B`.

Python searches for the method according to the MRO.

### Checking MRO

Python provides the `mro()` method.

```python
print(C.mro())
```

**Output:**

```text
[<class '__main__.C'>,
 <class '__main__.A'>,
 <class '__main__.B'>,
 <class 'object'>]
```

Python searches in this order:

1. Class C
2. Class A
3. Class B
4. object

The first matching method is executed.

You can also inspect the order using:

```python
print(C.__mro__)
```

**Remember:** Python uses an algorithm called C3 linearization to calculate MRO. Beginners do not need to memorise the algorithm, but should understand the lookup order.

---

## 9. Useful Inheritance Functions

Python provides some useful built-in functions for working with inheritance.

### 9.1 `isinstance()`

Checks whether an object is an instance of a particular class or one of its subclasses.

Example:

```python
class Animal:
    pass


class Dog(Animal):
    pass


dog = Dog()

print(isinstance(dog, Dog))
print(isinstance(dog, Animal))
```

**Output:**

```text
True
True
```

Both results are `True` because `dog` is a Dog object, and Dog inherits from Animal.

### 9.2 `issubclass()`

Checks whether one class inherits from another class.

Example:

```python
class Animal:
    pass


class Dog(Animal):
    pass


print(issubclass(Dog, Animal))
print(issubclass(Animal, Dog))
```

**Output:**

```text
True
False
```

Dog is a subclass of Animal, but Animal is not a subclass of Dog.

### 9.3 `mro()`

Displays the Method Resolution Order of a class.

Example:

```python
class A:
    pass


class B(A):
    pass


class C(B):
    pass


print(C.mro())
```

This shows the order in which Python searches through the inheritance chain.

---

## 10. Important Rules and Best Practices

Remember these points when working with inheritance:

1. A child class can access inherited public attributes and methods.
2. A child class can define its own attributes and methods.
3. A child class can override inherited methods.
4. If a child defines its own `__init__()`, use `super().__init__()` when parent initialization is needed.
5. Python supports multiple inheritance.
6. Python follows MRO to resolve inherited methods.
7. Use inheritance when there is a meaningful **is-a relationship**.

### Understanding the is-a relationship

Good examples:

- Developer is an Employee.
- Dog is an Animal.
- Car is a Vehicle.

Poor example:

- Car is an Engine.

A car has an engine; it is not an engine.

This is called a **has-a relationship**, and composition is generally more appropriate for such cases.

---

## 11. Practice Exercises

Try implementing these exercises independently.

### Exercise 1 — Basic Inheritance

Create a parent class called `Person`.

Requirements:

- Add `name` and `age` attributes.
- Create a method called `display_details()`.
- Create a child class called `Student`.
- Add a `course` attribute to Student.
- Use `super()` to initialize the parent attributes.
- Create an object and display all details.

### Exercise 2 — Method Overriding

Create a parent class called `Vehicle`.

Requirements:

- Create a `start()` method.
- Create child classes `Car` and `Bike`.
- Override the `start()` method in both child classes.
- Display different messages for each vehicle.

### Exercise 3 — Multilevel Inheritance

Create three classes:

- `Person`
- `Employee`
- `Manager`

Requirements:

- Person should have a name.
- Employee should have an employee ID.
- Manager should have a team size.
- Each class should have its own method.
- Create a Manager object and access all inherited methods.

### Exercise 4 — Multiple Inheritance

Create two parent classes:

- `Programmer` with a `write_code()` method.
- `Teacher` with a `teach()` method.

Create a child class called `TechnicalInstructor` that inherits from both.

Create an object and access both methods.

### Exercise 5 — MRO

Create three classes: `A`, `B` and `C`.

Requirements:

- Define a method called `show()` in A and B.
- Let C inherit from both A and B.
- Create a C object.
- Call `show()`.
- Check the MRO using `C.mro()`.

---

## 12. Quick Revision

| Concept | Remember |
|---|---|
| Inheritance | Reusing features of another class |
| Parent class | Class being inherited from |
| Child class | Class that inherits |
| `super()` | Accesses the next implementation in the inheritance chain |
| Method overriding | Child provides its own implementation of an inherited method |
| Single inheritance | One parent, one child |
| Multilevel inheritance | Inheritance chain |
| Hierarchical inheritance | Multiple children, one parent |
| Multiple inheritance | One child, multiple parents |
| Hybrid inheritance | Combination of inheritance structures |
| MRO | Order in which Python searches for methods |
| `isinstance()` | Checks object instance relationship |
| `issubclass()` | Checks class inheritance relationship |

## 13. Final Knowledge Check

**Q1. What is inheritance?**

A. Creating multiple objects from one class.

B. Acquiring attributes and methods from another class.

C. Deleting methods from a class.

D. Creating a dictionary.

**Q2. Which syntax is correct for inheritance in Python?**

A. `class Child extends Parent:`

B. `class Child inherits Parent:`

C. `class Child(Parent):`

D. `class Child -> Parent:`

**Q3. What is the purpose of `super()`?**

A. To create another object.

B. To access the next implementation in the inheritance chain.

C. To delete a parent class.

D. To stop inheritance.

**Q4. What is method overriding?**

A. Defining a method with a different name.

B. Removing a parent method.

C. Providing a child-class implementation of an inherited method.

D. Creating a new parent class.

**Q5. Which inheritance allows one child to inherit from multiple parents?**

A. Single inheritance.

B. Multilevel inheritance.

C. Hierarchical inheritance.

D. Multiple inheritance.

**Q6. What does MRO stand for?**

A. Method Runtime Operation.

B. Method Resolution Order.

C. Multiple Runtime Objects.

D. Method Reuse Operation.

**Q7. Which function checks whether a class is a subclass of another class?**

A. `isinstance()`

B. `type()`

C. `issubclass()`

D. `mro()`

---

## Conclusion

Inheritance helps us organise code, reuse existing functionality and create specialised classes without repeating common logic.

The most important things to understand are:

- How to create parent and child classes.
- How to use `super()`.
- How method overriding works.
- How the five inheritance structures differ.
- How Python resolves methods using MRO.

**Practice the examples yourself. Understanding inheritance means being able to design the relationship between classes, not just memorising the syntax.**