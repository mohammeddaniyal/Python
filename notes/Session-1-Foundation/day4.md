# CODE IMPACT ACADEMY
# Python Programming — Day 04
## Loops and Iteration

**Course:** Python & Django Backend Development  
**Phase:** Python Fundamentals  
**Lecture:** Day 04  
**Duration:** 90 Minutes

---

# 1. Introduction to Loops

In programming, we often need to execute the same instructions multiple times.

For example:

- Display numbers from 1 to 10.
- Print a multiplication table.
- Calculate the total marks of multiple subjects.
- Process a list of students.
- Repeat a task until the user enters the correct input.

Writing the same instruction repeatedly is inefficient.

Consider this example:

```python
print(1)
print(2)
print(3)
print(4)
print(5)
```

Instead of writing five separate print statements, we can use a loop.

```python
for number in range(1, 6):
    print(number)
```

Output:

```text
1
2
3
4
5
```

A **loop** is a programming structure that repeatedly executes a block of code.

Python provides two main types of loops:

1. `for` loop
2. `while` loop

We can also use nested loops and loop control statements to manage repetition.

---

# 2. The for Loop

A `for` loop is used to iterate over a sequence of values.

In simple terms, it executes a block of code once for each item in a sequence or iterable.

### Syntax

```python
for variable in sequence:
    statements
```

Here:

- `for` starts the loop.
- `variable` stores the current item.
- `in` connects the variable to the sequence.
- `sequence` contains the values to iterate over.
- The indented statements execute for each item.

### Example 1: Display numbers

```python
for number in range(5):
    print(number)
```

Output:

```text
0
1
2
3
4
```

The loop executes five times.

Notice that the numbers start from 0, not 1.

### Example 2: Display names

```python
students = ["Ali", "Ahmed", "Sara", "Ayesha"]

for student in students:
    print(student)
```

Output:

```text
Ali
Ahmed
Sara
Ayesha
```

Here, Python takes one student name at a time and stores it in the `student` variable.

The loop continues until all elements have been processed.

### Example 3: Loop through a string

```python
name = "Python"

for character in name:
    print(character)
```

Output:

```text
P
y
t
h
o
n
```

A string is also iterable, so we can access its characters one by one.

---

# 3. Understanding range()

The `range()` function is commonly used with `for` loops.

It generates a sequence of numbers.

Python provides three ways to use `range()`.

## 3.1 range(stop)

```python
for number in range(5):
    print(number)
```

Output:

```text
0
1
2
3
4
```

When we provide only one argument:

- The sequence starts from 0.
- It stops before the specified number.

Therefore, `range(5)` produces 0, 1, 2, 3 and 4.

**Important:** The stop value is excluded.

## 3.2 range(start, stop)

We can specify both the starting and stopping values.

```python
for number in range(1, 6):
    print(number)
```

Output:

```text
1
2
3
4
5
```

Here:

- Start = 1
- Stop = 6
- Generated values = 1, 2, 3, 4, 5

The stop value 6 is not included.

## 3.3 range(start, stop, step)

The third argument specifies the step size.

```python
for number in range(1, 11, 2):
    print(number)
```

Output:

```text
1
3
5
7
9
```

Here:

- Start = 1
- Stop = 11
- Step = 2

Python increases the value by 2 after each iteration.

### Example: Counting backwards

We can also use a negative step.

```python
for number in range(10, 0, -1):
    print(number)
```

Output:

```text
10
9
8
7
6
5
4
3
2
1
```

The step is `-1`, so the numbers decrease.

### More range() examples

| Code | Generated values |
|---|---|
| `range(5)` | 0, 1, 2, 3, 4 |
| `range(1, 5)` | 1, 2, 3, 4 |
| `range(2, 11, 2)` | 2, 4, 6, 8, 10 |
| `range(1, 10, 3)` | 1, 4, 7 |
| `range(5, 0, -1)` | 5, 4, 3, 2, 1 |

**Remember:** `range()` does not include the stop value.

---

# 4. The while Loop

A `while` loop repeatedly executes a block of code as long as its condition remains true.

It is useful when we do not know exactly how many iterations are required in advance.

### Syntax

```python
while condition:
    statements
```

Python checks the condition before every iteration.

- If the condition is true, the loop executes.
- If the condition is false, the loop stops.

### Example 1: Display numbers from 1 to 5

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

Output:

```text
1
2
3
4
5
```

### Understanding the execution

Initially:

```python
number = 1
```

Python checks:

```python
number <= 5
```

Since the condition is true, the loop executes.

After printing the number, we increase it:

```python
number += 1
```

The same process continues until `number` becomes 6.

Now:

```python
6 <= 5
```

The condition is false, so the loop terminates.

### Example 2: Countdown

```python
number = 5

while number >= 1:
    print(number)
    number -= 1

print("Time's up!")
```

Output:

```text
5
4
3
2
1
Time's up!
```

### Important: Updating the loop variable

Consider this incorrect program:

```python
number = 1

while number <= 5:
    print(number)
```

This creates an infinite loop because `number` never changes.

The condition remains true forever.

Correct version:

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

Always ensure that a `while` loop can eventually reach a terminating condition, unless an intentional infinite loop is required.

---

# 5. Difference Between for and while

Both loops are used for repetition, but they are commonly used in different situations.

| for loop | while loop |
|---|---|
| Commonly used to iterate over a sequence | Commonly used while a condition remains true |
| Useful when iterating through a known collection | Useful when the number of repetitions is not known beforehand |
| Often used with `range()` | Requires a condition |
| Iteration advances through the iterable | The programmer usually updates the condition-related state |

### Example: Using for

```python
for number in range(1, 6):
    print(number)
```

We know that the loop will process five numbers.

### Example: Using while

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

Here, we manually manage the variable and condition.

**Important:** Python's `for` loop is not restricted to a fixed number of iterations. It can iterate through lists, strings, tuples, dictionaries, sets and other iterable objects.

---

# 6. Loop Control Statements

Sometimes we need to change the normal execution of a loop.

Python provides three important statements:

1. `break`
2. `continue`
3. `pass`

## 6.1 break Statement

The `break` statement immediately terminates the nearest enclosing loop.

### Example

```python
for number in range(1, 11):

    if number == 5:
        break

    print(number)
```

Output:

```text
1
2
3
4
```

### Explanation

The loop starts printing numbers.

When `number` becomes 5, the condition becomes true.

Python executes:

```python
break
```

The loop stops immediately.

Numbers 5 to 10 are not printed.

### Practical example: Stop when the user enters zero

```python
while True:

    number = int(input("Enter a number (0 to stop): "))

    if number == 0:
        break

    print("You entered:", number)

print("Program stopped")
```

Here, `while True` creates a loop that continues until `break` is executed.

---

## 6.2 continue Statement

The `continue` statement skips the remaining statements in the current iteration and moves to the next iteration.

### Example

```python
for number in range(1, 6):

    if number == 3:
        continue

    print(number)
```

Output:

```text
1
2
4
5
```

### Explanation

When `number` becomes 3:

- The condition becomes true.
- Python executes `continue`.
- The remaining statements in that iteration are skipped.
- The next iteration begins.

The loop itself does not terminate.

### Example: Print only odd numbers

```python
for number in range(1, 11):

    if number % 2 == 0:
        continue

    print(number)
```

Output:

```text
1
3
5
7
9
```

Even numbers are skipped.

---

## 6.3 pass Statement

The `pass` statement does nothing.

It acts as a placeholder when Python requires a statement but we have not implemented the actual logic yet.

### Example

```python
for number in range(1, 6):

    if number == 3:
        pass

    print(number)
```

Output:

```text
1
2
3
4
5
```

Unlike `break` and `continue`, `pass` does not stop or skip the iteration.

It simply does nothing.

### Quick comparison

| Statement | Purpose |
|---|---|
| `break` | Terminates the loop |
| `continue` | Skips the current iteration |
| `pass` | Does nothing; acts as a placeholder |

---

# 7. Nested Loops

A nested loop means placing one loop inside another loop.

The inner loop executes completely for every iteration of the outer loop.

### Syntax

```python
for i in range(outer_count):

    for j in range(inner_count):
        statements
```

### Example 1: Basic nested loop

```python
for i in range(1, 4):

    for j in range(1, 4):
        print(i, j)
```

Output:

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

### Understanding the execution

The outer loop starts with `i = 1`.

The inner loop executes three times:

```text
1 1
1 2
1 3
```

After the inner loop finishes, the outer loop moves to `i = 2`.

The inner loop starts again.

This continues until the outer loop finishes.

### Example 2: Multiplication pattern

```python
for i in range(1, 4):

    for j in range(1, 4):
        print(i * j, end=" ")

    print()
```

Output:

```text
1 2 3
2 4 6
3 6 9
```

Notice the use of:

```python
print(end=" ")
```

It keeps the output on the same line.

The empty `print()` moves the cursor to the next line after each inner loop completes.

### Example 3: Star pattern

```python
for i in range(1, 6):

    for j in range(i):
        print("*", end="")

    print()
```

Output:

```text
*
**
***
****
*****
```

The outer loop controls the number of rows.

The inner loop controls how many stars are printed in each row.

---

# 8. Iterating Through Collections

Python loops are particularly useful for working with collections.

We will study lists, tuples and dictionaries in more detail in upcoming lectures. For now, understand how loops can process their elements.

## 8.1 Iterating through a list

```python
students = ["Ali", "Ahmed", "Sara", "Ayesha"]

for student in students:
    print(student)
```

Output:

```text
Ali
Ahmed
Sara
Ayesha
```

## 8.2 Iterating through a tuple

```python
marks = (85, 90, 76, 88)

for mark in marks:
    print(mark)
```

Output:

```text
85
90
76
88
```

## 8.3 Iterating through a dictionary

```python
student = {
    "name": "Ali",
    "age": 21,
    "course": "Python"
}

for key in student:
    print(key)
```

Output:

```text
name
age
course
```

By default, iterating over a dictionary gives its keys.

To access both keys and values, use `items()`:

```python
student = {
    "name": "Ali",
    "age": 21,
    "course": "Python"
}

for key, value in student.items():
    print(key, ":", value)
```

Output:

```text
name : Ali
age : 21
course : Python
```

---

# 9. Useful Loop Functions

Python provides some useful built-in functions that make loops easier to write.

## 9.1 len()

The `len()` function returns the number of items in a collection.

```python
students = ["Ali", "Ahmed", "Sara"]

print(len(students))
```

Output:

```text
3
```

We can combine it with a loop:

```python
students = ["Ali", "Ahmed", "Sara"]

for index in range(len(students)):
    print(index, students[index])
```

Output:

```text
0 Ali
1 Ahmed
2 Sara
```

## 9.2 enumerate()

The `enumerate()` function provides both the index and the value while iterating.

```python
students = ["Ali", "Ahmed", "Sara"]

for index, student in enumerate(students):
    print(index, student)
```

Output:

```text
0 Ali
1 Ahmed
2 Sara
```

We can also start counting from 1:

```python
students = ["Ali", "Ahmed", "Sara"]

for index, student in enumerate(students, start=1):
    print(index, student)
```

Output:

```text
1 Ali
2 Ahmed
3 Sara
```

This is often cleaner than manually using `range(len(...))`.

## 9.3 sum()

The `sum()` function calculates the total of numeric values.

```python
marks = [80, 90, 75, 85]

total = sum(marks)

print("Total:", total)
```

Output:

```text
Total: 330
```

We can also calculate the total manually using a loop:

```python
marks = [80, 90, 75, 85]

total = 0

for mark in marks:
    total += mark

print("Total:", total)
```

Both approaches produce the same result.

---

# 10. Practical Programs

Now let's combine loops with input, conditions and operators.

## Program 1: Print Numbers from 1 to N

```python
n = int(input("Enter the limit: "))

for number in range(1, n + 1):
    print(number)
```

Input:

```text
Enter the limit: 5
```

Output:

```text
1
2
3
4
5
```

Notice `n + 1` because the stop value in `range()` is excluded.

## Program 2: Multiplication Table

```python
number = int(input("Enter a number: "))

for i in range(1, 11):
    print(number, "x", i, "=", number * i)
```

Input:

```text
Enter a number: 5
```

Output:

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## Program 3: Sum of First N Natural Numbers

```python
n = int(input("Enter a number: "))

total = 0

for number in range(1, n + 1):
    total += number

print("Sum:", total)
```

Input:

```text
Enter a number: 5
```

Output:

```text
Sum: 15
```

Calculation:

```text
1 + 2 + 3 + 4 + 5 = 15
```

## Program 4: Factorial of a Number

The factorial of a positive integer is the product of all positive integers from 1 up to that number.

For example:

```text
5! = 5 x 4 x 3 x 2 x 1 = 120
```

Python program:

```python
number = int(input("Enter a number: "))

factorial = 1

for i in range(1, number + 1):
    factorial *= i

print("Factorial:", factorial)
```

Input:

```text
Enter a number: 5
```

Output:

```text
Factorial: 120
```

Remember:

```text
0! = 1
```

This program also returns 1 for zero because the loop does not execute and `factorial` remains 1.

For this beginner example, enter a non-negative integer.

## Program 5: Count Even and Odd Numbers

```python
for number in range(1, 11):

    if number % 2 == 0:
        print(number, "is even")

    else:
        print(number, "is odd")
```

Output:

```text
1 is odd
2 is even
3 is odd
4 is even
5 is odd
6 is even
7 is odd
8 is even
9 is odd
10 is even
```

## Program 6: Sum of User-Entered Numbers

```python
total = 0

for i in range(5):
    number = int(input("Enter a number: "))
    total += number

print("Total:", total)
```

Example input:

```text
10
20
30
40
50
```

Output:

```text
Total: 150
```

The loop runs five times and adds each entered number to `total`.

## Program 7: Reverse Countdown

```python
number = int(input("Enter starting number: "))

while number >= 1:
    print(number)
    number -= 1

print("Completed!")
```

## Program 8: Number Guessing Game

This is a simple example of a loop that continues until the user guesses the correct number.

```python
secret_number = 7

while True:

    guess = int(input("Guess the number: "))

    if guess == secret_number:
        print("Correct guess!")
        break

    elif guess < secret_number:
        print("Try a higher number")

    else:
        print("Try a lower number")
```

The loop continues until the correct number is entered.

The `break` statement terminates the loop after a correct guess.

---

# 11. Common Mistakes

| Mistake | Problem | Solution |
|---|---|---|
| Incorrect indentation | Python raises an indentation error | Indent loop body consistently |
| Wrong range limit | Last value is missing | Remember that the stop value is excluded |
| No update in while loop | Loop may never terminate | Update the loop variable or change the condition |
| Incorrect step | Loop may skip expected values | Check the step argument |
| Misusing break | Loop terminates earlier than expected | Use `break` only when termination is intended |
| Misusing continue | Some statements are skipped | Check where `continue` is placed |
| Forgetting to initialize total | Variable may be undefined | Initialize `total = 0` before the loop |
| Incorrect nested indentation | Inner loop executes incorrectly | Maintain proper indentation levels |

### Common mistake: Off-by-one error

Incorrect:

```python
for number in range(1, 5):
    print(number)
```

Output:

```text
1
2
3
4
```

If we want numbers from 1 to 5, we must write:

```python
for number in range(1, 6):
    print(number)
```

### Common mistake: Infinite while loop

Incorrect:

```python
number = 1

while number <= 5:
    print(number)
```

Correct:

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

---

# 12. Practice Exercises

Solve these exercises independently.

## Exercise 1: Print Numbers

Accept a number `N` and print all numbers from 1 to N.

## Exercise 2: Reverse Counting

Accept a number and print numbers from that value down to 1.

## Exercise 3: Multiplication Table

Accept a number and display its multiplication table from 1 to 10.

## Exercise 4: Sum of Natural Numbers

Accept a number N and calculate the sum of the first N natural numbers.

## Exercise 5: Even Numbers

Print all even numbers between 1 and 100.

## Exercise 6: Odd Numbers

Print all odd numbers between 1 and 100.

## Exercise 7: Factorial

Accept a number and calculate its factorial using a loop.

## Exercise 8: Count Digits

Accept an integer and count how many digits it contains.

Example:

```text
Input: 12345
Output: 5 digits
```

*Hint: Repeatedly divide the number by 10 using floor division.*

## Exercise 9: Sum of Digits

Accept an integer and calculate the sum of its digits.

Example:

```text
Input: 1234
Output: 10
```

*Hint: Use `% 10` to extract the last digit and `// 10` to remove it.*

## Exercise 10: Number Guessing Game

Create a guessing game using `while` and `break`.

Continue asking until the correct number is entered.

## Exercise 11: Star Pattern

Print the following pattern using nested loops:

```text
*
**
***
****
*****
```

## Exercise 12: Number Pattern

Print the following pattern:

```text
1
12
123
1234
12345
```

## Exercise 13: User Input Total

Accept five numbers from the user and calculate their total and average.

## Exercise 14: Prime Number Checker

Accept a number and determine whether it is prime.

A prime number is greater than 1 and has exactly two positive factors: 1 and itself.

*Hint: Check whether any number from 2 up to the number's square root divides it.*

## Exercise 15: Student Marks Calculator

Accept marks for five subjects.

Calculate:

- Total marks
- Average marks
- Pass or fail status

Assume a student must score at least 40 in every subject to pass.

---

# 13. Quick Revision Questions

1. What is a loop?
2. What are the two main types of loops in Python?
3. What is the purpose of a `for` loop?
4. What is the purpose of a `while` loop?
5. What does `range(5)` generate?
6. What is the difference between `range(1, 5)` and `range(1, 6)`?
7. What is the purpose of the step argument in `range()`?
8. Why can a `while` loop become infinite?
9. What is the difference between `break` and `continue`?
10. What is the purpose of `pass`?
11. What is a nested loop?
12. How does a `for` loop iterate through a list?
13. What is the purpose of `enumerate()`?
14. What does `len()` return?
15. How can we calculate the factorial of a number using a loop?

---

# 14. Day 04 Learning Checklist

By the end of this lecture, you should be able to:

- [ ] Understand the purpose of loops.
- [ ] Write `for` loops.
- [ ] Write `while` loops.
- [ ] Understand `range()` with one, two and three arguments.
- [ ] Use positive and negative step values.
- [ ] Understand the difference between `for` and `while`.
- [ ] Use `break`, `continue` and `pass`.
- [ ] Write nested loops.
- [ ] Iterate through strings and collections.
- [ ] Use `len()` and `enumerate()`.
- [ ] Calculate sums and factorials using loops.
- [ ] Solve basic pattern-printing problems.

---

# END OF DAY 04

**Code Impact Academy**

*Learn. Build. Understand.*

**Next Lecture: Day 05 — Strings in Python**

Topics: String creation, indexing, slicing, string methods, formatting, searching and practical string manipulation.