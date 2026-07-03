# Lesson 4 - Conditions and Conditional Statements

## What I Learned

Today I learned how Python makes decisions using conditional statements. Conditions evaluate to either `True` or `False`, allowing different code to run depending on the result.

---

## Comparison Operators

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `==` | Equal to | `5 == 5` | `True` |
| `!=` | Not equal to | `5 != 5` | `False` |
| `>` | Greater than | `7 > 5` | `True` |
| `<` | Less than | `3 < 5` | `True` |
| `>=` | Greater than or equal to | `5 >= 5` | `True` |
| `<=` | Less than or equal to | `5 <= 5` | `True` |

---

## Assignment vs Comparison

`=` assigns a value to a variable.

```python
age = 18
```

`==` compares two values.

```python
age == 18
```

`!=` checks if two values are different.

```python
age != 18
```

---

## Basic if Statement

```python
def evaluate_temp(temp):
    if temp > 38:
        return "Fever!"

    return "Normal temperature."
```

The code inside an `if` block only runs if the condition is `True`.

---

## if / elif / else

Python checks conditions from top to bottom.

```python
if score >= 90:
    return "A"
elif score >= 80:
    return "B"
else:
    return "C"
```

- Python stops at the first condition that is `True`.
- `else` runs only if none of the previous conditions were `True`.
- There can be as many `elif` statements as needed.
- There can only be one `else`.

---

## Indentation

Indentation determines which code belongs to a block.

```python
def example():
    if True:
        print("Inside the if")

    print("Still inside the function")
```

The first `print()` belongs to the `if`.

The second belongs only to the function.

---

## return

`return` immediately ends the function **only if it is executed**.

```python
def test(x):
    if x > 10:
        return "Big"

    return "Small"
```

- If `x` is greater than `10`, the first `return` executes and the function ends.
- Otherwise, Python skips the `if` and executes the second `return`.

Only one `return` is ever executed.

---

## Variables Inside Conditions

A variable does **not** have to be created before an `if`.

This is valid:

```python
if score >= 50:
    result = "Pass"
else:
    result = "Fail"

return result
```

The important rule is that the variable must exist before it is used.

This is **not** valid:

```python
if score >= 50:
    result = "Pass"

return result
```

If `score < 50`, `result` was never created.

---

## Functions Can Call Other Functions

Functions can use the return value of another function.

```python
def add_one(x):
    return x + 1

def double(x):
    return x * 2

print(double(add_one(5)))
```

Execution order:

1. `add_one(5)` returns `6`.
2. `double(6)` returns `12`.

Python always evaluates the innermost function first.

---

## Functions Can Return Fixed Values

A function does not have to calculate anything.

```python
def answer():
    return 42
```

It simply returns whatever value is specified.

---

## Using Functions Written by Others

Not every exercise requires writing a function.

Sometimes the goal is simply to call an existing function correctly.

Example:

```python
print("Hello")
len("Python")
get_labels(...)
```

These functions are already written—you only provide the required arguments.

This is how most real-world programming works.

---

## Key Takeaways

- Use `=` to assign values.
- Use `==` to compare values.
- Use `!=` to check if values are different.
- `if` executes only when its condition is `True`.
- `elif` checks another condition if the previous ones were `False`.
- `else` runs only if every previous condition was `False`.
- Indentation defines code blocks.
- `return` immediately ends a function when executed.
- Variables only need to exist before they are used.
- Functions can call other functions.
- Python evaluates nested function calls from the inside out.
- Many programs rely on calling functions written by other developers.

---

## Time Spent

Approximately **2 hours** studying conditions, conditional statements, function execution flow, nested function calls, and using pre-written functions.
