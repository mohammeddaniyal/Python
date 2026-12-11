# Day 05 – String Indexing, Slicing & Alignment

## 1. String Indexing

Indexing is used to access an individual character from a string.

```python
name = "Python"

print(name[0])   # P
print(name[2])   # t
print(name[-1])  # n
```

- Positive indexing starts from `0`.
- Negative indexing starts from `-1` (last character).

## 2. String Slicing

Slicing is used to extract a portion of a string.

**Syntax:**

```python
string[start:stop:step]
```

| Parameter | Meaning |
|---|---|
| start | Starting index |
| stop | Ending index (not included) |
| step | Number of positions to move |

### A. Start and Stop

```python
text = "Programming"

print(text[0:6])  # Progra
print(text[3:7])  # gram
```

Here, slicing starts at the given index and stops before the ending index.

### B. Start Only

```python
text = "Programming"

print(text[3:])  # gramming
```

If the stop value is omitted, slicing continues until the end.

### C. Stop Only

```python
text = "Programming"

print(text[:6])  # Progra
```

If the start value is omitted, slicing begins from index `0`.

### D. Start, Stop and Step

The step controls how many positions slicing moves forward each time.

```python
text = "Programming"

print(text[0:11:2])  # Pormig
print(text[0:11:3])  # Pgmn
```

- `2` means move two positions at a time.
- `3` means move three positions at a time.

### E. Negative Slicing and Reversing

```python
text = "Python"

print(text[-3:])   # hon
print(text[:-2])   # Pyth
print(text[::-1])  # nohtyP
```

`[::-1]` reverses the string by moving backwards.

**Important:** Strings are immutable. Slicing creates a new string; it does not modify the original.

## 3. String Alignment

Alignment controls how text is positioned within a specified width.

```python
name = "Daniyal"

print(f"|{name:<15}|")  # Left alignment
print(f"|{name:>15}|")  # Right alignment
print(f"|{name:^15}|")  # Center alignment
```

| Syntax | Meaning |
|---|---|
| `:<15` | Left-align in 15 spaces |
| `:>15` | Right-align in 15 spaces |
| `:^15` | Center-align in 15 spaces |

**Why use it?** Alignment helps display neatly arranged information in tables and result cards.

## 4. Quick Practice

1. Print the first three characters of `"Computer"`.
2. Print the last four characters of `"Programming"`.
3. Reverse the string `"Python"`.
4. Extract `"gram"` from `"Programming"`.
5. Print every second character of `"Programming"`.
6. Display your name using left, right and center alignment.

## Quick Revision

- Indexing accesses one character.
- Slicing extracts a portion of a string.
- `start` specifies where slicing begins.
- `stop` specifies where slicing ends (excluded).
- `step` controls the movement between characters.
- `[::-1]` reverses a string.
- `<`, `>` and `^` control text alignment in formatted strings.