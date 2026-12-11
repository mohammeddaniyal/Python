# Day 06 – Python Tuples

## 1. Introduction to Tuples

A **Tuple** is a collection used to store multiple values in a single variable.

Unlike lists, tuples cannot be modified after creation.

**Example:**

```python
student = ("Daniyal", 31, "BCA", 85.5)

print(student)
```

Output:

```text
('Daniyal', 31, 'BCA', 85.5)
```

### Important Characteristics

- Tuples are ordered.
- Tuples are immutable (cannot be modified after creation).
- Tuples allow duplicate values.
- Tuples can store different data types.
- Tuples are generally created using parentheses `()`.

## 2. Creating a Tuple

```python
# Tuple of strings
languages = ("Python", "Java", "C++")

# Tuple of numbers
marks = (85, 90, 76, 88)

# Mixed data types
student = ("Ali", 24, 85.5, True)

# Empty tuple
data = ()
```

### Creating a Single-Element Tuple

A single-element tuple must contain a comma.

```python
number = (10,)

print(type(number))  # <class 'tuple'>
```

Without the comma, Python treats it as a normal value inside parentheses.

```python
number = (10)

print(type(number))  # <class 'int'>
```

## 3. Accessing Tuple Elements

Like lists, tuples support indexing.

Indexing starts from `0`.

```python
languages = ("Python", "Java", "C++", "HTML")

print(languages[0])   # Python
print(languages[2])   # C++
print(languages[-1])  # HTML
```

## 4. Tuple Slicing

Slicing extracts a portion of a tuple.

**Syntax:**

```python
tuple[start:stop:step]
```

**Examples:**

```python
numbers = (10, 20, 30, 40, 50, 60)

print(numbers[0:3])  # (10, 20, 30)
print(numbers[2:])   # (30, 40, 50, 60)
print(numbers[:4])   # (10, 20, 30, 40)
print(numbers[::-1]) # (60, 50, 40, 30, 20, 10)
```

## 5. Tuple Immutability

Immutability means that we cannot change, add or remove tuple elements after creation.

**Example:**

```python
numbers = (10, 20, 30)

numbers[1] = 50

print(numbers)
```

Output:

```text
TypeError: 'tuple' object does not support item assignment
```

This happens because tuples are immutable.

**Important:** Although we cannot modify tuple elements, we can create a new tuple by combining existing tuples.

```python
numbers = (10, 20, 30)

numbers = numbers + (40,)

print(numbers)
```

Output:

```text
(10, 20, 30, 40)
```

Here, Python creates a new tuple and assigns it to the same variable.

## 6. Useful Tuple Methods

Tuples have two commonly used methods.

### count()

Returns how many times a value appears.

```python
numbers = (10, 20, 10, 30, 10)

print(numbers.count(10))  # 3
```

### index()

Returns the index of the first occurrence of a value.

```python
languages = ("Python", "Java", "C++")

print(languages.index("Java"))  # 1
```

## 7. Iterating Through a Tuple

We can use a `for` loop to access every element.

```python
languages = ("Python", "Java", "C++")

for language in languages:
    print(language)
```

Output:

```text
Python
Java
C++
```

## 8. Membership Operators

We can use `in` and `not in` to check whether an element exists in a tuple.

```python
languages = ("Python", "Java", "C++")

print("Python" in languages)  # True
print("PHP" not in languages) # True
```

## 9. List vs Tuple

Both lists and tuples store multiple values, but they have an important difference.

| Feature | List | Tuple |
|---|---|---|
| Syntax | `[]` | `()` |
| Ordered | Yes | Yes |
| Mutable | Yes | No |
| Duplicates | Allowed | Allowed |
| Indexing | Supported | Supported |
| Slicing | Supported | Supported |
| Adding/removing elements | Supported | Not directly supported |

**When should we use them?**

- **List:** When data may change, such as student marks or a shopping cart.
- **Tuple:** When data should remain fixed, such as coordinates or fixed configuration values.

## 10. Quick Interview Questions

**Q1. What is a tuple in Python?**

A tuple is an ordered and immutable collection used to store multiple values.

**Q2. Can we modify tuple elements?**

No. Tuples are immutable.

**Q3. Can tuples contain duplicate values?**

Yes.

**Q4. How do we create a single-element tuple?**

By adding a comma after the element, such as `(10,)`.

**Q5. Which methods are available in tuples?**

Common methods include `count()` and `index()`.

**Q6. What is the main difference between a list and a tuple?**

Lists are mutable, whereas tuples are immutable.

---

## Final Revision

After completing this topic, you should be able to:

- Create tuples.
- Access elements using indexing.
- Extract elements using slicing.
- Understand tuple immutability.
- Use `count()` and `index()`.
- Iterate through tuples.
- Explain the difference between lists and tuples.