
# Python OOP
## Encapsulation — Part 1: Fundamentals & Attribute Access

### Learning Objectives

By the end of this lesson, you should be able to:

- Understand encapsulation and why it is important.
- Understand public and non-public attributes in Python.
- Differentiate between `_single_underscore` and `__double_underscore`.
- Understand name mangling.
- Compare Python's attribute-access conventions with Java and C++.
- Build a simple Bank Account Management application using encapsulation concepts.

---

# 1. Introduction to Encapsulation

Encapsulation is one of the fundamental concepts of Object-Oriented Programming (OOP).

**Encapsulation means combining data and the methods that operate on that data inside a single class, while controlling how that data is accessed or modified.**

Let's understand this with a simple example.

Imagine a bank account:

- It has an account holder's name.
- It has an account number.
- It has a balance.
- It provides operations such as depositing and withdrawing money.

Instead of keeping these things separate, we can combine them inside one class.

```python
class BankAccount:

    def __init__(self, name, balance):
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        self.balance -= amount
```

Here, the class contains both:

- **Data:** `name`, `balance`
- **Behaviour:** `deposit()`, `withdraw()`

This is the basic idea behind encapsulation.

However, there is a problem with this implementation.

---

# 2. Why Do We Need Encapsulation?

Consider this code:

```python
class BankAccount:

    def __init__(self, balance):
        self.balance = balance


account = BankAccount(5000)

account.balance = -100000

print(account.balance)
```

**Output:**
```text
-100000
```

What happened?

Anyone using this object can directly modify its balance, even assigning an invalid value.

In a real banking application, this would be a serious problem.

We need a way to control how attributes are accessed and modified.

This is where attribute-access conventions in Python become useful.

---

# 3. Public Attributes

An attribute without a leading underscore is considered public.

It can be accessed and modified from inside or outside the class.

### Example

```python
class Student:

    def __init__(self, name, age):
        self.name = name
        self.age = age


s1 = Student("Ali", 22)

print(s1.name)
print(s1.age)

s1.name = "Ahmed"

print(s1.name)
```

**Output:**
```text
Ali
22
Ahmed
```

### Important Points

- Public attributes can be accessed from anywhere.
- They can be modified directly.
- Python does not restrict access to them.

**Syntax:**

```python
self.name = "Ali"
```

---

# 4. Single Leading Underscore (`_attribute`)

In Python, a single leading underscore indicates that an attribute is intended for internal use.

It communicates to other programmers:

"This attribute is not intended to be accessed directly from outside the class."

However, Python does not enforce this restriction.

### Example

```python
class BankAccount:

    def __init__(self, balance):
        self._balance = balance


account = BankAccount(5000)

print(account._balance)

account._balance = 8000

print(account._balance)
```

**Output:**
```text
5000
8000
```

Notice that Python allows us to access and modify `_balance` directly.

### Important Points

- A single underscore is a naming convention.
- It indicates an internal or non-public attribute.
- It does not make the attribute inaccessible.
- External code can still access and modify it.

### Java/C++ Comparison

In Java and C++, `protected` has language-defined access restrictions.

Python's `_attribute` is not equivalent to `protected`.

It is simply a convention followed by programmers.

---

# 5. Double Leading Underscore (`__attribute`)

Python provides another naming convention using two leading underscores.

When an attribute begins with two underscores and does not end with two underscores, Python performs a process called **name mangling** in class contexts.

Name mangling changes the attribute's internal name to reduce accidental access and naming conflicts.

### Example

```python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance


account = BankAccount(5000)

print(account.__balance)
```

**Output:**
```text
AttributeError
```

Why?

Because Python internally changes:

```python
self.__balance
```

Into:

```python
self._BankAccount__balance
```

The attribute is stored under this transformed name.

### Accessing the Mangled Attribute

```python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance


account = BankAccount(5000)

print(account._BankAccount__balance)
```

**Output:**
```text
5000
```

So, double underscore does not make an attribute completely private.

It changes the attribute's name.

---

# 6. Understanding Name Mangling

Let's inspect the object's attributes using `__dict__`.

```python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance


account = BankAccount(5000)

print(account.__dict__)
```

**Output:**
```text
{'_BankAccount__balance': 5000}
```

Notice that the original name `__balance` has been transformed into `_BankAccount__balance`.

### What If We Access `__balance` Outside the Class?

Consider this example:

```python
class BankAccount:

    def __init__(self, balance):
        self.__balance = balance


account = BankAccount(5000)

account.__balance = 100000

print(account.__dict__)
```

**Output:**
```text
{
    '_BankAccount__balance': 5000,
    '__balance': 100000
}
```

This is an important detail.

The assignment outside the class:

```python
account.__balance = 100000
```

does not undergo the same name mangling.

Instead, Python creates a separate attribute named `__balance`.

The original attribute remains `_BankAccount__balance`.

### Remember

- Name mangling happens for double-leading-underscore identifiers in class contexts.
- It helps avoid accidental name conflicts.
- It does not provide true security or strict private access.
- The mangled attribute can still be accessed if its transformed name is known.

---

# 7. Public vs Single Underscore vs Double Underscore

| Attribute | Meaning | Access from outside |
|---|---|---|
| `name` | Public | Allowed |
| `_name` | Internal-use convention | Allowed |
| `__name` | Name mangling | Original name generally unavailable |

### Java/C++ Comparison

| Python | Java/C++ comparison | Actual behaviour |
|---|---|---|
| `name` | `public` | Public access |
| `_name` | No exact equivalent | Naming convention only |
| `__name` | No exact equivalent | Name mangling, not strict privacy |

**Important:** Python does not provide Java/C++-style enforced `private`, `protected`, and `public` access modifiers for ordinary instance attributes.

---

# 8. Mini Examples

## Example 1: Public Attributes

```python
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary


emp = Employee("Ali", 25000)

print(emp.name)
print(emp.salary)

emp.salary = 30000

print(emp.salary)
```

**Output:**
```text
Ali
25000
30000
```

The attributes can be accessed and modified directly.

## Example 2: Single Underscore

```python
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self._salary = salary


emp = Employee("Ali", 25000)

print(emp.name)
print(emp._salary)
```

**Output:**
```text
Ali
25000
```

`_salary` communicates that the attribute is intended for internal use, but Python still allows external access.

## Example 3: Double Underscore

```python
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.__salary = salary


emp = Employee("Ali", 25000)

print(emp.name)

print(emp._Employee__salary)
```

**Output:**
```text
Ali
25000
```

The double-underscore attribute is accessed using its mangled name.

---

# 9. Mini Application: Bank Account Management System

Now let's combine the OOP concepts we have learned so far into a small application.

### Application Requirements

We will build a simple banking application that allows users to:

1. Create a bank account.
2. View account information.
3. Deposit money.
4. Withdraw money.
5. Check the current balance.

### OOP Concepts Used

- Classes and objects
- Instance attributes
- Instance methods
- `self`
- `__init__()`
- Encapsulation
- Public and double-underscore attributes
- Name mangling

### Complete Code

```python
class BankAccount:

    def __init__(self, name, account_number, balance):

        self.name = name
        self.account_number = account_number
        self.__balance = balance

    def display_details(self):

        print("\n--- Account Details ---")
        print("Account Holder:", self.name)
        print("Account Number:", self.account_number)
        print("Balance:", self.__balance)

    def deposit(self, amount):

        if amount > 0:
            self.__balance += amount
            print("Amount deposited successfully!")

        else:
            print("Invalid deposit amount!")

    def withdraw(self, amount):

        if amount <= 0:
            print("Invalid withdrawal amount!")

        elif amount > self.__balance:
            print("Insufficient balance!")

        else:
            self.__balance -= amount
            print("Withdrawal successful!")

    def check_balance(self):

        print("Current Balance:", self.__balance)


# Creating an account
name = input("Enter account holder name: ")
account_number = input("Enter account number: ")
balance = float(input("Enter opening balance: "))

account = BankAccount(name, account_number, balance)


# Application Menu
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

### Sample Execution

```text
Enter account holder name: Ali
Enter account number: 101
Enter opening balance: 5000

===== BANK ACCOUNT MENU =====
1. View Account Details
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. Exit

Enter your choice: 2
Enter deposit amount: 2000

Amount deposited successfully!

===== BANK ACCOUNT MENU =====
Enter your choice: 3
Enter withdrawal amount: 1000

Withdrawal successful!

===== BANK ACCOUNT MENU =====
Enter your choice: 4

Current Balance: 6000.0
```

### Understanding the Encapsulation Here

Look at this attribute:

```python
self.__balance = balance
```

We used a double leading underscore for the balance.

The application modifies the balance through methods:

```python
account.deposit(2000)
account.withdraw(1000)
```

The balance is not directly exposed under its original attribute name.

The methods also contain basic checks to prevent invalid deposits and withdrawals.

**Important:** Name mangling does not make the balance secure. Someone who knows the mangled name can still access it. The methods demonstrate controlled operations as a programming design choice, not strict privacy enforcement.

---

# 10. Quick Revision

| Concept | Remember |
|---|---|
| Encapsulation | Combining data and related methods in a class while controlling access |
| Public attribute | Can be accessed and modified directly |
| `_attribute` | Internal-use convention |
| `__attribute` | Triggers name mangling |
| Name mangling | Changes the internal attribute name |
| `__dict__` | Shows an object's directly stored attributes |

### Final Takeaways

1. Encapsulation combines related data and behaviour inside a class.
2. Python uses naming conventions to communicate intended attribute access.
3. A single underscore indicates internal use but does not restrict access.
4. A double underscore triggers name mangling.
5. Name mangling is not equivalent to Java or C++ private access.
6. Methods can provide a controlled way to work with an object's internal data.

---

## What's Next?

**Python OOP — Encapsulation Part 2: Properties, Getters, Setters & Data Validation**

In the next part, we will learn how to control attribute access more effectively using Python's `@property` decorator, setters, and validation.
