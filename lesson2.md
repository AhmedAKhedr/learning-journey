# lesson 2 - Functions

## Topics Covered
- Function headers vs. function bodies.
- Creating functions with `def`.
- Calling functions using their name and parentheses.
- Parameters vs. arguments.
- How Python executes code from top to bottom.
- The difference between `print()` and `return`.
- Converting percentages into decimals for calculations.
- Writing and testing functions in VS Code.

## Key Things I Learned

### Functions
- `def` is only used when creating (or redefining) a function.
- After a function is defined, it is executed by calling its name with parentheses.
- Function names without `()` refer to the function itself.
- Function names with `()` execute the function.

### Python Execution
- Python reads code from top to bottom.
- Variables keep their current value until they are reassigned.
- Functions must be defined before they can be called.

### `print()` vs `return`
- `print()` displays information to the user.
- `return` sends a value back to the code that called the function.
- A function can use both `print()` and `return`, but they serve different purposes.

### Percentages
- Python represents 12% as `0.12` (or `.12`).
- I modified my function so the user can enter `12` instead of `0.12` by dividing the tax rate by 100 inside the function.

## Practice

Created my own function to calculate take-home pay after tax.

```python
def pay(nh, pph, tb):
    bpay = nh * pph
    tb = tb / 100
    final_pay = bpay * (1 - tb)
    return final_pay

print(pay(40, 20, 12))
```

## Problems I Solved
- Accidentally printed the function instead of calling it (`print(pay)` vs `print(pay(...))`).
- Learned that `.12` and `0.12` are the same value in Python.
- Installed Python 3.13.
- Set up VS Code to run Python programs.
- Learned where program output appears in the VS Code terminal.

## Time Studied
Approximately **2.5 hours**.

## Reflection
Today was mostly about understanding *why* functions work rather than simply copying examples. The biggest takeaway was finally understanding the difference between `print()` (for the user) and `return` (for the program). I also wrote and modified my own function instead of following the lesson exactly, which helped reinforce the concepts.
