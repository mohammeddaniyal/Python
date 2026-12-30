
# Python OOP
## Encapsulation — Part 2: Getters, Setters, Properties & Data Validation

### Learning Objectives

After completing this lesson, students should be able to:

- Understand why constructor validation alone is not sufficient.
- Understand getters and setters.
- Control how object attributes are accessed and modified.
- Implement getters and setters using normal methods.
- Understand and use the `@property` decorator.
- Use `@attribute.setter` to validate updated values.
- Avoid infinite recursion when working with properties.
- Build a small application using property-based encapsulation.

---

# 1. Recap: What Have We Learned?

In the previous lesson, we learned that encapsulation combines related data and behaviour inside a class while providing ways to control access to that data.

We also learned about:

- Public attributes.
- Single underscore (`_attribute`).
- Double underscore (`__attribute`).
- Name mangling.

Now let's understand an important question:

**How can we control an object's data when someone tries to modify it?**

To understand this, let's use a Student class.

---

# 2. The Problem: What Happens When Data Changes?

Suppose we are developing a student management system.

Every student has marks, and marks must be between 0 and 100.

We can use `__init__()` to validate the initial marks.

### Example: Validation Inside the Constructor

```python
class Student:

    def __init__(self, marks):

        if 0 <= marks <= 100:
            self.marks = marks
        else:
            self.marks = 0
            print("Invalid marks!")


s1 = Student(85)

print(s1.marks)
```

**Output:**

```text
85
```

This works correctly.

The constructor checks the marks when the object is initialized.

But now consider this:

```python
s1.marks = 150

print(s1.marks)
```

**Output:**

```text
150
```

Why did this happen?

Because `__init__()` executes when an object is initialized. It does not automatically execute every time an attribute is modified.

The initial value was validated, but subsequent changes were not.

### The Actual Problem

Consider the following sequence:

1. A student object is created with 85 marks.
2. The constructor validates the initial marks.
3. Later, someone updates the marks to 150.
4. Python accepts the new value because it is a normal public attribute.

We need a way to control attribute modification even after an object has been created.

This is where getters and setters become useful.

---

# 3. What Are Getters and Setters?

Getters and setters are methods used to retrieve and update an object's attributes in a controlled manner.

### Getter

A getter is a method that returns the value of an attribute.

### Setter

A setter is a method that updates an attribute, usually after checking whether the supplied value is valid.

Let's implement them.

## Example: Student Marks

```python
class Student:

    def __init__(self, marks):
        self._marks = marks

    # Getter
    def get_marks(self):
        return self._marks

    # Setter
    def set_marks(self, marks):

        if 0 <= marks <= 100:
            self._marks = marks
        else:
            print("Invalid marks!")


s1 = Student(85)

print(s1.get_marks())

s1.set_marks(95)
print(s1.get_marks())

s1.set_marks(150)
print(s1.get_marks())
```

**Output:**

```text
85
95
Invalid marks!
95
```

### Understanding the Code

**Getter:**

```python
def get_marks(self):
    return self._marks
```

It retrieves and returns the current marks.

**Setter:**

```python
def set_marks(self, marks):

    if 0 <= marks <= 100:
        self._marks = marks
    else:
        print("Invalid marks!")
```

It checks the supplied value before updating the internal attribute.

If the value is invalid, the existing marks remain unchanged.

### Why Are We Using `_marks`?

We use a single leading underscore to communicate that `_marks` is intended for internal use.

It is not strictly private, but it signals that other code should use the getter and setter interface instead.

### Important

Notice the difference:

```python
s1.get_marks()
```

We call the getter to retrieve the value.

```python
s1.set_marks(95)
```

We call the setter to update the value.

This is one way to implement controlled attribute access.

---

# 4. Limitations of Traditional Getters and Setters in Python

Our previous implementation works correctly.

However, consider how we access and modify the marks:

```python
s1.get_marks()
s1.set_marks(95)
```

Python programmers generally prefer simple attribute-style syntax.

For example:

```python
print(s1.marks)

s1.marks = 95
```

Wouldn't it be convenient if we could use this syntax while still performing validation internally?

Python provides a feature called **properties** for exactly this purpose.

---

# 5. What Is `@property`?

The `@property` decorator allows us to access a method as if it were an ordinary attribute.

Let's understand it through an example.

```python
class Student:

    def __init__(self, marks):
        self._marks = marks

    @property
    def marks(self):
        return self._marks


s1 = Student(85)

print(s1.marks)
```

**Output:**

```text
85
```

Notice that we wrote:

```python
s1.marks
```

Instead of:

```python
s1.marks()
```

Although `marks` is defined as a method, the `@property` decorator allows us to access it using attribute syntax.

### Understanding the Code

```python
@property
def marks(self):
    return self._marks
```

- `@property` converts the method into a property.
- `marks` is the property's public name.
- `_marks` stores the actual value.
- Accessing `s1.marks` automatically executes the getter.

### Important

A property is not simply another name for a variable.

It is an attribute-like interface that can execute methods when accessed.

---

# 6. What Happens When We Try to Modify a Property?

So far, we have only learned how to retrieve a value.

What happens if we try this?

```python
s1.marks = 95
```

If we have only defined `@property` without a setter, Python raises an `AttributeError`.

Why?

Because we have defined how to retrieve the value, but not how to assign a new value through that property.

To allow controlled assignment, Python provides the `@property_name.setter` decorator.

---

# 7. What Is `@attribute.setter`?

A property setter defines what happens when someone assigns a new value to a property.

### Syntax

```python
@property
def attribute(self):
    return self._attribute


@attribute.setter
def attribute(self, value):
    self._attribute = value
```

Here, both methods use the same property name.

Let's implement it with our Student example.

## Example: Getter and Setter Together

```python
class Student:

    def __init__(self, marks):
        self._marks = marks

    @property
    def marks(self):
        return self._marks

    @marks.setter
    def marks(self, value):

        if 0 <= value <= 100:
            self._marks = value
        else:
            print("Invalid marks!")


s1 = Student(85)

print(s1.marks)

s1.marks = 95
print(s1.marks)

s1.marks = 150
print(s1.marks)
```

**Output:**

```text
85
95
Invalid marks!
95
```

### Understanding the Setter

```python
@marks.setter
def marks(self, value):
```

This tells Python that the method should handle assignments to the `marks` property.

Whenever we write:

```python
s1.marks = 95
```

Python automatically invokes the setter and passes `95` as the `value` argument.

The setter checks the value and updates `_marks` only if the value is valid.

### Important Points

- `@property` defines the getter.
- `@marks.setter` defines the setter.
- The property and setter names must match.
- The setter receives the new assigned value.
- We can perform validation before updating the internal attribute.

---

# 8. Understanding How Properties Work

Let's observe the execution of getters and setters.

```python
class Student:

    def __init__(self, marks):
        self._marks = marks

    @property
    def marks(self):
        print("Getter executed")
        return self._marks

    @marks.setter
    def marks(self, value):
        print("Setter executed")

        if 0 <= value <= 100:
            self._marks = value
        else:
            print("Invalid marks!")


s1 = Student(85)

print(s1.marks)

s1.marks = 95

print(s1.marks)
```

**Output:**

```text
Getter executed
85
Setter executed
Getter executed
95
```

### Execution Flow

| Code | What happens |
|---|---|
| `s1.marks` | Getter executes |
| `s1.marks = 95` | Setter executes |
| `return self._marks` | Current value is returned |
| `self._marks = value` | Internal value is updated |

The important point is that Python automatically invokes the appropriate method based on how we use the property.

---

# 9. Using Setters During Object Initialization

There is an important improvement we can make to our implementation.

Previously, we initialized the internal attribute directly:

```python
def __init__(self, marks):
    self._marks = marks
```

But this means the setter is not used during initialization.

We can instead write:

```python
def __init__(self, marks):
    self.marks = marks
```

Now the constructor uses the setter automatically.

### Complete Example

```python
class Student:

    def __init__(self, marks):
        self.marks = marks

    @property
    def marks(self):
        return self._marks

    @marks.setter
    def marks(self, value):

        if 0 <= value <= 100:
            self._marks = value
        else:
            raise ValueError("Marks must be between 0 and 100!")


s1 = Student(85)

print(s1.marks)
```

**Output:**

```text
85
```

Now both initial values and subsequent updates go through the same validation logic.

For invalid input:

```python
s1.marks = 150
```

Python raises:

```text
ValueError: Marks must be between 0 and 100!
```

### Why Is This Better?

Without reusing the setter, we might end up writing the same validation logic twice:

- Once inside `__init__()`.
- Again inside the setter.

By assigning through `self.marks`, the constructor uses the existing setter.

**Important:** In this example, invalid input raises an exception rather than silently accepting an incorrect value.

---

# 10. Important: Avoid Infinite Recursion

When working with properties, beginners sometimes make a common mistake.

Consider this code:

```python
class Student:

    @property
    def marks(self):
        return self.marks

    @marks.setter
    def marks(self, value):
        self.marks = value
```

This implementation is incorrect.

### Why?

Look at the getter:

```python
return self.marks
```

Accessing `self.marks` calls the getter again.

The getter keeps calling itself.

Similarly, the setter:

```python
self.marks = value
```

calls the same setter again.

This leads to infinite recursion.

### Correct Implementation

```python
class Student:

    def __init__(self, marks):
        self._marks = marks

    @property
    def marks(self):
        return self._marks

    @marks.setter
    def marks(self, value):
        self._marks = value
```

**Remember:** Inside a property getter or setter, use a separate internal attribute such as `_marks`, not the property itself.

---

# 11. Practical Mini Examples

## Example 1: Employee Salary Validation

An employee's salary should never be negative.

```python
class Employee:

    def __init__(self, salary):
        self.salary = salary

    @property
    def salary(self):
        return self._salary

    @salary.setter
    def salary(self, value):

        if value >= 0:
            self._salary = value
        else:
            print("Salary cannot be negative!")


emp = Employee(25000)

print(emp.salary)

emp.salary = 30000
print(emp.salary)

emp.salary = -5000
print(emp.salary)
```

**Output:**

```text
25000
30000
Salary cannot be negative!
30000
```

## Example 2: Product Price Validation

A product price must be greater than zero.

```python
class Product:

    def __init__(self, price):
        self.price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):

        if value > 0:
            self._price = value
        else:
            print("Price must be greater than zero!")


p1 = Product(1200)

print(p1.price)

p1.price = 1500
print(p1.price)

p1.price = -500
print(p1.price)
```

**Output:**

```text
1200
1500
Price must be greater than zero!
1500
```

## Example 3: Student Age Validation

A student's age must be within a reasonable range.

```python
class Student:

    def __init__(self, age):
        self.age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):

        if 1 <= value <= 100:
            self._age = value
        else:
            print("Invalid age!")


s1 = Student(22)

print(s1.age)

s1.age = 25
print(s1.age)

s1.age = 150
print(s1.age)
```

**Output:**

```text
22
25
Invalid age!
25
```

---

# 12. Mini Application: Improved Bank Account Management System

Now let's improve our Bank Account Management System from Part 1.

Previously, we used a double-underscore attribute for the balance and performed operations through methods.

This time, we will use a property to validate the balance whenever it is initialized or updated.

### Application Requirements

Our application should support:

1. Creating a bank account.
2. Displaying account details.
3. Depositing money.
4. Withdrawing money.
5. Checking the current balance.
6. Rejecting invalid balance assignments.

### Complete Code

```python
class BankAccount:

    def __init__(self, name, account_number, balance):

        self.name = name
        self.account_number = account_number
        self.balance = balance

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, amount):

        if amount >= 0:
            self._balance = amount
        else:
            raise ValueError("Balance cannot be negative!")

    def display_details(self):

        print("\n--- Account Details ---")
        print("Account Holder:", self.name)
        print("Account Number:", self.account_number)
        print("Balance:", self.balance)

    def deposit(self, amount):

        if amount > 0:
            self.balance = self.balance + amount
            print("Deposit successful!")

        else:
            print("Invalid deposit amount!")

    def withdraw(self, amount):

        if amount <= 0:
            print("Invalid withdrawal amount!")

        elif amount > self.balance:
            print("Insufficient balance!")

        else:
            self.balance = self.balance - amount
            print("Withdrawal successful!")

    def check_balance(self):

        print("Current Balance:", self.balance)


# Creating an account
name = input("Enter account holder name: ")
account_number = input("Enter account number: ")
balance = float(input("Enter opening balance: "))

account = BankAccount(name, account_number, balance)


# Main Menu
while True:

    print("\n===== BANK ACCOUNT MENU =====")
    print("1. View Account Details")
    print("2. Deposit Money")
    print("3. Withdraw Money")
    print("4. Check Balance")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":

        account.display_details()

    elif choice == "2":

        amount = float(input("Enter deposit amount: "))
        account.deposit(amount)

    elif choice == "3":

        amount = float(input("Enter withdrawal amount: "))
        account.withdraw(amount)

    elif choice == "4":

        account.check_balance()

    elif choice == "5":

        print("Thank you for using our banking system!")
        break

    else:

        print("Invalid choice!")
```

### Understanding the Important Part

```python
@property
def balance(self):
    return self._balance


@balance.setter
def balance(self, amount):

    if amount >= 0:
        self._balance = amount
    else:
        raise ValueError("Balance cannot be negative!")
```

Here:

- The getter returns the current balance.
- The setter validates a new balance.
- `_balance` stores the internal value.
- Invalid balance assignments raise an exception.

Notice that the constructor uses:

```python
self.balance = balance
```

This invokes the setter even during object initialization.

Similarly, deposit and withdrawal operations update the balance through the property.

### What Have We Achieved?

The balance can be accessed normally:

```python
print(account.balance)
```

But when someone assigns a new value:

```python
account.balance = 10000
```

Python invokes the setter.

This gives us a consistent interface for accessing and modifying the balance.

**Note:** This is an educational application. A real banking system would need authentication, persistent storage, transaction records, concurrency control, and stronger financial validation.

---

# 13. Quick Revision

| Concept | Purpose |
|---|---|
| Constructor (`__init__`) | Initializes an object |
| Getter | Retrieves an attribute's value |
| Setter | Controls attribute modification |
| `@property` | Allows method-based access using attribute syntax |
| `@attribute.setter` | Defines controlled assignment |
| Data validation | Checks whether a value is acceptable |
| `_attribute` | Convention for internal attributes |

### Getter vs Setter

| Getter | Setter |
|---|---|
| Retrieves a value | Updates a value |
| Usually uses `return` | Usually receives a new value |
| `@property` | `@attribute.setter` |
| `student.marks` | `student.marks = 95` |

### Final Takeaways

1. Constructor validation checks initial data, but it does not automatically validate later assignments.
2. Getters and setters provide a way to control access and modification.
3. `@property` allows a method to behave like an attribute.
4. `@attribute.setter` handles assignments to a property.
5. Setters can validate data before updating internal attributes.
6. Using a setter inside `__init__()` avoids duplicating validation logic.
7. Not every attribute needs a getter and setter. Use them when controlled access or additional behaviour is actually needed.

---

## Practice Tasks

Try these exercises without copying the examples.

**Task 1 — Student Marks**

Create a `Student` class with a `marks` property.

- Accept marks between 0 and 100.
- Reject invalid marks.
- Display the current marks.

**Task 2 — Product Price**

Create a `Product` class with a `price` property.

- Price must be greater than zero.
- Allow the price to be updated.
- Reject negative and zero values.

**Task 3 — Bank Account**

Extend the Bank Account application.

- Add a transaction limit property.
- Prevent the limit from being negative.
- Use a setter to validate updates.

---

## Next Topic: Inheritance

In the next OOP lesson, we will learn how one class can reuse and extend the functionality of another class.
