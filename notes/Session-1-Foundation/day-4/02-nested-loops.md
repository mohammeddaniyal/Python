# Day 04 – Nested Loops

## 1. What is a Nested Loop?

A nested loop is a loop inside another loop.

The **outer loop** controls how many times the inner loop starts, while the **inner loop** completes all its iterations for every iteration of the outer loop.

### Example 1: Basic Nested Loop

```python
for i in range(1, 4):

    for j in range(1, 4):
        print(i, j)
```

**Output:**

```text
1 1
1 2
1 3
2 1
2 2
2 3
3 1
3 2
3 3
```

**Remember:**
- The outer loop runs 3 times.
- The inner loop runs 3 times for every outer iteration.
- Total executions = 3 × 3 = 9.

## 2. Nested Loop with Patterns

### Example 2: Print a Rectangle

```python
for i in range(3):

    for j in range(5):
        print("*", end=" ")

    print()
```

**Output:**

```text
* * * * *
* * * * *
* * * * *
```

**Understanding:**
- Outer loop controls the rows.
- Inner loop controls the columns.
- `end=" "` prints on the same line.
- `print()` moves to the next line.

### Example 3: Increasing Star Pattern

```python
for i in range(1, 6):

    for j in range(i):
        print("*", end=" ")

    print()
```

**Output:**

```text
*
* *
* * *
* * * *
* * * * *
```

**Understanding:** The inner loop runs according to the current value of `i`. Therefore, each new row contains one additional star.

## 3. Practice Questions

Try solving these using nested loops.

### Question 1: Print a Square

Expected output:

```text
* * * *
* * * *
* * * *
* * * *
```

### Question 2: Print a Number Rectangle

Expected output:

```text
1 2 3 4
1 2 3 4
1 2 3 4
```

### Question 3: Print an Increasing Number Pattern

Expected output:

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

### Question 4: Print a Decreasing Star Pattern

Expected output:

```text
* * * * *
* * * *
* * *
* *
*
```

### Question 5: Multiplication Tables

Print multiplication tables from 2 to 5, each up to 10.

---

## Quick Revision

1. A nested loop is a loop inside another loop.
2. The inner loop completes all its iterations for every outer loop iteration.
3. The outer loop generally controls rows.
4. The inner loop generally controls columns.
5. Nested loops are useful for patterns, tables and working with rows and columns.