# Lesson 3 - Python Data Types and Basic Operations

**Date:** 30 June 2026

## Topics Covered

- Data types
- `type()`
- `len()`
- Type conversion
- Booleans
- String operations
- Rounding functions
- Function parameters

---

# Data Types

## Integer (`int`)
Whole numbers.

```python
x = 5
```

---

## Float (`float`)
Numbers with decimal places.

```python
x = 3.14
```

---

## String (`str`)
Text enclosed in quotes.

```python
name = "Ahmed"
```

---

## Boolean (`bool`)
Represents either:

```python
True
False
```

Booleans also behave like numbers:

- `True` = `1`
- `False` = `0`

Example:

```python
print(True + 2)      # 3
print(False * 10)    # 0
```

---

# Checking Data Types

Use `type()`.

```python
x = 3.14

print(type(x))
```

Output:

```python
<class 'float'>
```

---

# Length of a String

`len()` returns the number of characters in a string.

Everything counts:

- letters
- numbers
- spaces
- punctuation

```python
text = "Hello, World!"

print(len(text))
```

Output:

```python
13
```

---

# Type Conversion

Convert a string into an integer:

```python
age = int("25")
```

Convert a string into a float:

```python
price = float("19.99")
```

Useful because:

```python
input()
```

always returns a **string**, even when the user types numbers.

Example:

```python
age = int(input("Age: "))
height = float(input("Height: "))
```

---

# String Operations

## Joining strings

```python
first = "Hello"
second = "World"

print(first + second)
```

Output:

```
HelloWorld
```

Add a space manually:

```python
print(first + " " + second)
```

---

## Repeating strings

```python
print("Hi" * 3)
```

Output:

```
HiHiHi
```

Only integers can be used for repetition.

```python
"Hi" * 3      # Works
"Hi" * 3.5    # Error
```

Booleans also work because:

- `True` = 1
- `False` = 0

```python
print("Hello" * True)
print("Hello" * False)
```

---

# Rounding

## int()

Removes the decimal part (moves toward zero).

```python
int(3.9)      # 3
int(-3.9)     # -3
```

---

## round()

Rounds to the nearest whole number.

Python uses **banker's rounding** when exactly `.5`:

```python
round(2.5)    # 2
round(3.5)    # 4
```

---

## math.ceil()

Always rounds to the higher integer.

```python
math.ceil(3.1)     # 4
math.ceil(-3.9)    # -3
```

---

## math.floor()

Always rounds to the lower integer.

```python
math.floor(3.9)     # 3
math.floor(-3.1)    # -4
```

---

# Functions

A function uses **parameters**.

Example:

```python
def greet(name):
    print("Hello", name)
```

Calling the function:

```python
greet("Ahmed")
greet("Mohamed")
```

The parameter changes automatically each time the function is called.

---

# Return

`return` immediately ends the function.

```python
def square(x):
    return x * x
    print("This never runs")
```

Anything after `return` is ignored.

---

# Variables Inside Functions

Variables created inside a function only exist while that function is running.

Example:

```python
def example():
    value = 10
    return value

print(example())
```

Trying to access `value` outside the function causes an error.

---

# Boolean Parameters

A boolean parameter can be used directly.

```python
if solid_gold:
    print("Solid Gold")
```

or used mathematically because:

- `True = 1`
- `False = 0`

Example:

```python
price = 50 + solid_gold * 50
```

---

# Key Lessons Learned

- `input()` always returns a string.
- `len()` counts every character, including spaces and punctuation.
- `type()` returns the data type.
- `int()` removes the decimal part instead of rounding.
- `round()`, `math.ceil()`, and `math.floor()` all behave differently.
- Strings can be joined with `+`.
- Strings can be repeated with `*`.
- Booleans behave like `1` and `0` in calculations.
- A function definition never changes; only the arguments passed to it change.
- `return` immediately exits a function.
