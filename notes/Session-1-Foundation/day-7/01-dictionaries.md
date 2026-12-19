# Day 07 – Python Dictionaries

## 1. Introduction to Dictionaries

A **Dictionary** is a collection used to store data in **key-value pairs**.

Each value is accessed using its corresponding key instead of an index.

**Example:**

```python
student = {
    "name": "Daniyal",
    "course": "BCA",
    "marks": 85
}

print(student)
```

Output:

```text
{'name': 'Daniyal', 'course': 'BCA', 'marks': 85}
```

### Important Characteristics

- Dictionaries store data in key-value pairs.
- Dictionaries are mutable (we can modify them).
- Keys must be unique.
- Values can be duplicated.
- Dictionaries preserve insertion order.
- Dictionaries are created using curly brackets `{}`.

## 2. Creating a Dictionary

```python
# Student information
student = {
    "name": "Ali",
    "age": 22,
    "course": "BCA"
}

# Product information
product = {
    "name": "Laptop",
    "price": 45000,
    "available": True
}

# Empty dictionary
data = {}
```

Keys are commonly strings, but they can also be other immutable types such as integers and tuples.

## 3. Accessing Dictionary Values

We can access a value using its key.

```python
student = {
    "name": "Daniyal",
    "course": "BCA",
    "marks": 85
}

print(student["name"])    # Daniyal
print(student["course"])  # BCA
print(student["marks"])   # 85
```

### Using get()

The `get()` method also retrieves a value using its key.

```python
student = {
    "name": "Daniyal",
    "course": "BCA"
}

print(student.get("name"))   # Daniyal
print(student.get("age"))    # None
```

**Difference:**

- `student["age"]` raises a `KeyError` if the key doesn't exist.
- `student.get("age")` returns `None` by default.

We can also provide a default value:

```python
print(student.get("age", "Not Available"))
```

Output:

```text
Not Available
```

## 4. Adding and Updating Elements

Dictionaries are mutable, so we can add new key-value pairs and update existing ones.

### Adding a New Element

```python
student = {
    "name": "Ali",
    "course": "BCA"
}

student["marks"] = 90

print(student)
```

Output:

```text
{'name': 'Ali', 'course': 'BCA', 'marks': 90}
```

### Updating an Existing Element

```python
student = {
    "name": "Ali",
    "marks": 85
}

student["marks"] = 95

print(student)
```

Output:

```text
{'name': 'Ali', 'marks': 95}
```

### Using update()

The `update()` method adds new key-value pairs or updates existing ones.

```python
student = {
    "name": "Ali",
    "marks": 85
}

student.update({"marks": 95, "course": "BCA"})

print(student)
```

## 5. Removing Elements

Python provides different methods to remove dictionary elements.

### pop()

Removes an element using its key and returns its value.

```python
student = {
    "name": "Ali",
    "course": "BCA",
    "marks": 85
}

removed = student.pop("marks")

print(removed)  # 85
print(student)
```

### popitem()

Removes and returns the last inserted key-value pair.

```python
student = {
    "name": "Ali",
    "course": "BCA",
    "marks": 85
}

student.popitem()

print(student)
```

### clear()

Removes all elements from the dictionary.

```python
student = {
    "name": "Ali",
    "course": "BCA"
}

student.clear()

print(student)  # {}
```

## 6. Useful Dictionary Methods

These methods help us access dictionary keys, values and key-value pairs.

### keys()

Returns all keys in the dictionary.

```python
student = {
    "name": "Ali",
    "course": "BCA",
    "marks": 85
}

print(student.keys())
```

### values()

Returns all values in the dictionary.

```python
print(student.values())
```

### items()

Returns key-value pairs as tuples.

```python
print(student.items())
```

**Remember:**

| Method | Purpose |
|---|---|
| `keys()` | Get all keys |
| `values()` | Get all values |
| `items()` | Get key-value pairs |

## 7. Iterating Through a Dictionary

We can use a `for` loop to access dictionary elements.

### Iterating Through Keys

```python
student = {
    "name": "Ali",
    "course": "BCA",
    "marks": 85
}

for key in student:
    print(key)
```

### Iterating Through Values

```python
for value in student.values():
    print(value)
```

### Iterating Through Keys and Values

```python
for key, value in student.items():
    print(key, ":", value)
```

Output:

```text
name : Ali
course : BCA
marks : 85
```

## 8. Membership Operators

We can use `in` and `not in` to check whether a key exists in a dictionary.

```python
student = {
    "name": "Ali",
    "course": "BCA",
    "marks": 85
}

print("name" in student)       # True
print("age" not in student)    # True
```

**Important:** Membership checking in a dictionary checks keys by default, not values.

To check values:

```python
print("BCA" in student.values())  # True
```

## 9. Nested Dictionaries

A dictionary can contain another dictionary as its value.

This is called a nested dictionary.

**Example:**

```python
students = {
    "student1": {
        "name": "Ali",
        "marks": 85
    },
    "student2": {
        "name": "Sara",
        "marks": 92
    }
}

print(students["student1"]["name"])   # Ali
print(students["student2"]["marks"])  # 92
```

Here, each student has a separate dictionary containing their information.

## 10. Quick Interview Questions

**Q1. What is a dictionary in Python?**

A dictionary is a mutable collection that stores data in key-value pairs.

**Q2. Can dictionary keys be duplicated?**

No. Dictionary keys must be unique.

**Q3. Can dictionary values be duplicated?**

Yes.

**Q4. What is the difference between `get()` and square bracket access?**

`get()` returns `None` or a default value for a missing key, whereas square bracket access raises a `KeyError`.

**Q5. What does `items()` return?**

It returns the dictionary's key-value pairs as tuples.

**Q6. Does `in` check keys or values in a dictionary?**

It checks keys by default.

**Q7. Can a dictionary contain another dictionary?**

Yes. This is called a nested dictionary.

---

## Final Revision

After completing this topic, you should be able to:

- Create dictionaries.
- Understand key-value pairs.
- Access values using keys.
- Add and update elements.
- Remove elements using dictionary methods.
- Use `get()`, `keys()`, `values()` and `items()`.
- Iterate through dictionaries.
- Check membership using `in` and `not in`.
- Understand nested dictionaries.
- 