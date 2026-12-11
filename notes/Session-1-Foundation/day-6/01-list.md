# Day 06 – Python Lists

## 1. Introduction to Lists

A **List** is a collection used to store multiple values in a single variable.

Instead of creating separate variables for every subject, we can store all subjects in one list.

**Example:**

```python
subjects = ["Python", "Java", "C++", "HTML"]

print(subjects)
```

Output:

```text
['Python', 'Java', 'C++', 'HTML']
```

### Important Characteristics

- Lists are ordered (items maintain their positions).
- Lists are mutable (items can be changed).
- Lists allow duplicate values.
- Lists can store different data types.
- Lists are created using square brackets `[]`.

## 2. Creating a List

We can create lists containing different types of values.

```python
# List of strings
names = ["Ali", "Sara", "John"]

# List of numbers
marks = [85, 90, 76, 88]

# Mixed data types
student = ["Daniyal", 21, 85.5, True]

# Empty list
data = []
```

## 3. Accessing List Elements (Indexing)

Each item in a list has an index number.

Indexing starts from `0`.

```python
languages = ["Python", "Java", "C++", "HTML"]

print(languages[0])  # Python
print(languages[1])  # Java
print(languages[2])  # C++
```

### Negative Indexing

Negative indexing allows us to access elements from the end of a list.

```python
languages = ["Python", "Java", "C++", "HTML"]

print(languages[-1])  # HTML
print(languages[-2])  # C++
```

## 4. List Slicing

Slicing is used to extract multiple elements from a list.

**Syntax:**

```python
list[start:stop:step]
```

| Parameter | Meaning |
|---|---|
| start | Starting index |
| stop | Ending index (not included) |
| step | Number of positions to move |

**Examples:**

```python
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[0:3])  # [10, 20, 30]
print(numbers[2:])   # [30, 40, 50, 60]
print(numbers[:4])   # [10, 20, 30, 40]
print(numbers[::2])  # [10, 30, 50]
print(numbers[::-1]) # [60, 50, 40, 30, 20, 10]
```

## 5. Modifying List Elements

Lists are mutable, which means we can change their elements after creation.

```python
subjects = ["Python", "Java", "C++"]

subjects[1] = "JavaScript"

print(subjects)
```

Output:

```text
['Python', 'JavaScript', 'C++']
```

We can also modify multiple elements using slicing.

```python
numbers = [10, 20, 30, 40]

numbers[1:3] = [25, 35]

print(numbers)
```

Output:

```text
[10, 25, 35, 40]
```

## 6. Adding Elements to a List

Python provides different methods to add elements.

### append()

Adds an element at the end of the list.

```python
fruits = ["Apple", "Banana"]

fruits.append("Mango")

print(fruits)
```

Output: `['Apple', 'Banana', 'Mango']`

### insert()

Adds an element at a specific index.

```python
fruits = ["Apple", "Banana"]

fruits.insert(1, "Orange")

print(fruits)
```

Output: `['Apple', 'Orange', 'Banana']`

### extend()

Adds multiple elements from another iterable to the list.

```python
numbers = [10, 20]

numbers.extend([30, 40])

print(numbers)
```

Output: `[10, 20, 30, 40]`

**Remember the difference:**

- `append()` adds one item.
- `insert()` adds an item at a specified position.
- `extend()` adds multiple items.

## 7. Removing Elements from a List

### remove()

Removes an element by its value.

```python
fruits = ["Apple", "Banana", "Mango"]

fruits.remove("Banana")

print(fruits)
```

### pop()

Removes an element using its index and returns the removed value.

```python
numbers = [10, 20, 30, 40]

removed = numbers.pop(1)

print(removed)  # 20
print(numbers)  # [10, 30, 40]
```

If no index is provided, `pop()` removes the last element.

### clear()

Removes all elements from the list.

```python
numbers = [10, 20, 30]

numbers.clear()

print(numbers)  # []
```

## 8. Useful List Functions

Python provides built-in functions to work with lists.

| Function | Purpose |
|---|---|
| `len()` | Returns the number of elements |
| `max()` | Returns the largest element |
| `min()` | Returns the smallest element |
| `sum()` | Calculates the sum of numeric elements |
| `sorted()` | Returns a new sorted list |

**Example:**

```python
marks = [85, 90, 76, 95, 80]

print(len(marks))      # 5
print(max(marks))      # 95
print(min(marks))      # 76
print(sum(marks))      # 426
print(sorted(marks))   # [76, 80, 85, 90, 95]
```

**Important:** `sorted()` returns a new sorted list. It does not change the original list.

## 9. Iterating Through a List

We can use a `for` loop to access every element in a list.

```python
students = ["Ali", "Sara", "John"]

for name in students:
    print(name)
```

Output:

```text
Ali
Sara
John
```

We can also use `range()` and indexing.

```python
students = ["Ali", "Sara", "John"]

for i in range(len(students)):
    print(students[i])
```

## 10. Membership Operators in Lists

We can use `in` and `not in` to check whether an element exists in a list.

```python
languages = ["Python", "Java", "C++"]

if "Python" in languages:
    print("Python is available")

if "PHP" not in languages:
    print("PHP is not available")
```

## 11. Important Points to Remember

- Lists are created using `[]`.
- Indexing starts from `0`.
- Negative indexing starts from `-1`.
- Lists are mutable.
- Duplicate elements are allowed.
- `append()` adds one element at the end.
- `extend()` adds multiple elements.
- `remove()` removes by value.
- `pop()` removes by index (last element by default).
- `len()` counts elements.
- `in` checks membership.

## 12. Quick Interview Questions

**Q1. What is a list in Python?**

A list is an ordered, mutable collection used to store multiple values.

**Q2. Are lists mutable?**

Yes, list elements can be modified after creation.

**Q3. Can a list contain duplicate values?**

Yes, lists allow duplicate elements.

**Q4. What is the difference between `append()` and `extend()`?**

`append()` adds one element, whereas `extend()` adds elements from another iterable.

**Q5. What is the difference between `remove()` and `pop()`?**

`remove()` deletes an element by value, whereas `pop()` deletes an element by index and returns it.

**Q6. How do you find the length of a list?**

Using the `len()` function.

**Q7. How do you reverse a list using slicing?**

Using `[::-1]`.

---

## Final Revision

After completing this topic, you should be able to:

- Create lists.
- Access elements using indexing.
- Extract elements using slicing.
- Modify existing elements.
- Add and remove elements.
- Use common list functions.
- Iterate through lists.
- Check whether an element exists in a list.