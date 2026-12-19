# Day 07 – Python Sets

## 1. Introduction to Sets

A **Set** is a collection used to store unique elements.

Unlike lists and tuples, sets do not allow duplicate values.

**Example:**

```python
numbers = {10, 20, 30, 20, 10}

print(numbers)
```

Output (order may vary):

```text
{10, 20, 30}
```

Duplicate values are automatically removed.

### Important Characteristics

- Sets contain unique elements.
- Sets are unordered.
- Sets are mutable.
- Sets do not support indexing or slicing.
- Sets are created using curly brackets `{}`.

## 2. Creating a Set

```python
# Set of numbers
numbers = {10, 20, 30, 40}

# Set of strings
languages = {"Python", "Java", "C++"}

# Duplicate values
values = {10, 20, 10, 30}

# Empty set
data = set()
```

**Important:** `{}` creates an empty dictionary, not an empty set. Use `set()` to create an empty set.

## 3. Adding Elements

Python provides two commonly used methods to add elements.

### add()

Adds one element to a set.

```python
fruits = {"Apple", "Banana"}

fruits.add("Mango")

print(fruits)
```

### update()

Adds multiple elements from an iterable.

```python
fruits = {"Apple", "Banana"}

fruits.update(["Mango", "Orange"])

print(fruits)
```

Remember:
- `add()` adds one element.
- `update()` adds multiple elements.

## 4. Removing Elements

### remove()

Removes the specified element. Raises a `KeyError` if it does not exist.

```python
numbers = {10, 20, 30}

numbers.remove(20)

print(numbers)
```

### discard()

Removes the specified element without raising an error if it doesn't exist.

```python
numbers = {10, 20, 30}

numbers.discard(50)

print(numbers)
```

### pop()

Removes and returns an arbitrary element from the set.

```python
numbers = {10, 20, 30}

removed = numbers.pop()

print("Removed:", removed)
print(numbers)
```

Do not expect `pop()` to remove a particular position because sets are unordered.

### clear()

Removes all elements.

```python
numbers = {10, 20, 30}

numbers.clear()

print(numbers)  # set()
```

## 5. Set Operations

Set operations help us compare two sets and find common or different elements.

Consider:

```python
A = {10, 20, 30, 40}
B = {30, 40, 50, 60}
```

### A. Union

Union combines all unique elements from both sets.

**Operator:** `|`

```python
print(A | B)
```

Output:

```text
{10, 20, 30, 40, 50, 60}
```

### B. Intersection

Intersection returns elements that exist in both sets.

**Operator:** `&`

```python
print(A & B)
```

Output:

```text
{30, 40}
```

### C. Difference

Difference returns elements that exist in the first set but not in the second.

**Operator:** `-`

```python
print(A - B)
```

Output:

```text
{10, 20}
```

The reverse operation gives a different result:

```python
print(B - A)
```

Output:

```text
{50, 60}
```

### Quick Comparison

| Operation | Operator | Purpose |
|---|---|---|
| Union | `\|` | Combines unique elements |
| Intersection | `&` | Finds common elements |
| Difference | `-` | Finds elements in the first set only |

## 6. Membership Operators

We can use `in` and `not in` to check whether an element exists in a set.

```python
languages = {"Python", "Java", "C++"}

print("Python" in languages)  # True
print("PHP" not in languages) # True
```

## 7. Iterating Through a Set

We can use a `for` loop to access set elements.

```python
languages = {"Python", "Java", "C++"}

for language in languages:
    print(language)
```

The order of elements is not guaranteed.

## 8. Removing Duplicate Values from a List

One useful application of sets is removing duplicates from a list.

```python
numbers = [10, 20, 10, 30, 20, 40]

unique_numbers = list(set(numbers))

print(unique_numbers)
```

Output (order may vary):

```text
[40, 10, 20, 30]
```

**Note:** Converting a list to a set removes duplicates, but the original order is not guaranteed to be preserved.

## 9. List vs Tuple vs Set

| Feature | List | Tuple | Set |
|---|---|---|---|
| Syntax | `[]` | `()` | `{}` |
| Ordered | Yes | Yes | No |
| Mutable | Yes | No | Yes |
| Duplicates | Allowed | Allowed | Not allowed |
| Indexing | Yes | Yes | No |
| Slicing | Yes | Yes | No |

## 10. Quick Interview Questions

**Q1. What is a set in Python?**

A set is a mutable collection that stores unique elements.

**Q2. Can sets contain duplicate values?**

No. Duplicate values are automatically removed.

**Q3. Can we access set elements using indexes?**

No. Sets do not support indexing.

**Q4. How do we create an empty set?**

Using `set()`.

**Q5. What is the difference between `remove()` and `discard()`?**

`remove()` raises an error if the element does not exist, whereas `discard()` does not.

**Q6. What is union?**

Union combines the unique elements of two sets.

**Q7. What is intersection?**

Intersection returns the common elements of two sets.

---

## Final Revision

After completing this topic, you should be able to:

- Create sets.
- Understand uniqueness and unordered collections.
- Add and remove elements.
- Use `add()`, `update()`, `remove()` and `discard()`.
- Perform union, intersection and difference.
- Check membership using `in` and `not in`.
- Remove duplicate values from a list.
- Explain the difference between Lists, Tuples and Sets.