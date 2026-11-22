# Practical 5 – Exception Handling

## Overview

This practical demonstrates how Python handles errors with `try` and `except`. It includes safe division, square-root validation, and a calculation protected by a general exception handler.

## Objectives

- Place potentially failing operations inside a `try` block.
- Catch a specific exception with `except`.
- Raise a `ValueError` when an input violates a condition.
- Prevent a handled error from terminating the current calculation.
- Understand the difference between a specific exception and a general exception handler.

## Exercises explained

### Exercise 1 – Handling `ZeroDivisionError`

The function `safe_divide(numerator, denominator)` attempts to divide the numerator by the denominator. If the denominator is zero, Python raises `ZeroDivisionError`. The function catches that exception, prints an error message, and returns `None`. Otherwise, it returns the division result.

The notebook asks the user to enter both values as floats.

### Exercise 2 – Handling `ValueError`

The function `square_root(number1)` checks whether the input is negative. If it is, the code explicitly raises `ValueError`. The `except` block catches it and prints a validation message. For a non-negative input, `math.sqrt()` returns the square root.

**Scope note:** The conversion `float(input(...))` happens before the function is called. Therefore, entering non-numeric text can raise a `ValueError` before the function's `try`/`except` block is reached. The handler in the supplied code specifically handles the negative-number condition inside the function.

### Exercise 3 – Handling generic exceptions

The function calculates:

```python
num / (num - 5)
```

When the input is `5`, the denominator becomes zero and an exception occurs. The broad `except Exception` handler catches the error, prints a general message, and returns `None`. Other successful inputs return the calculation result.

**Note:** A broad exception handler catches many kinds of runtime errors. In larger programs, handling expected exception types specifically is usually easier to debug.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- Python's built-in `math` module (already included with Python; no installation required).
- Keyboard input for all three exercises.

## How to run

1. Open `PRACTICAL_5(1).ipynb`.
2. Run each exercise cell.
3. Enter numeric values when prompted.
4. Test the error cases: a denominator of `0` in Exercise 1, a negative number in Exercise 2, and `5` in Exercise 3.

## Key concepts to remember

`try`, `except`, `raise`, `ZeroDivisionError`, `ValueError`, `Exception`, and `None`. The location of the `try` block matters: only errors raised while executing the protected code are caught by that handler.
