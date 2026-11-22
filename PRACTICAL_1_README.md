# Practical 1 – Foundational Concepts

## Overview

This practical introduces the basic building blocks of Python. It demonstrates how to display information, write comments, work with common data types, convert between types, perform arithmetic, and convert minutes into hours.

## Objectives

By completing this practical, you should be able to:

- Display text and values using `print()`.
- Distinguish between comments and executable statements.
- Identify integer, floating-point, string, and Boolean values.
- Convert compatible values using functions such as `int()`.
- Perform basic arithmetic operations.
- Use a simple formula to convert minutes into hours.

## Exercises explained

### 1. Print a small statement

The notebook uses `print()` to display a greeting containing a name and hobby. `print()` sends the supplied text to the notebook's output area.

### 2. Comments

The example shows a single-line comment beginning with `#` and a triple-quoted multi-line string. A `#` comment is ignored by Python. A triple-quoted string is a string literal; when it is not assigned or used, it is commonly used as a documentation string in suitable locations, but it is not technically the same thing as a comment.

### 3. Display basic data types

The variables demonstrate:

- `int`: whole numbers, such as `10`.
- `float`: numbers with a fractional part, such as `10.5`.
- `str`: text, such as `"Hello"`.
- `bool`: logical values, `True` or `False`.

### 4. Type conversion

The code converts a float, a numeric string, and a Boolean value into integers using `int()`. For the supplied examples, the results are `10`, `20`, and `1`. Converting a float to an integer truncates the fractional part; it does not round it.

### 5. Simple calculator operations

Two numeric variables are used to demonstrate addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`).

### 6. Convert 160 minutes into hours

The calculation divides the number of minutes by 60:

```python
hours = minutes / 60
```

For 160 minutes, the result is approximately `2.6667` hours.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.

## How to run

1. Open `PRACTICAL_1(2).ipynb` in Jupyter.
2. Run the cells from top to bottom using **Run** or **Shift + Enter**.
3. Read the output displayed below each code cell.

## Expected result

The notebook prints the greeting, confirms that the comments section ran, displays the four data types and type-conversion results, shows the four arithmetic results, and calculates the hours in 160 minutes.

## Key concepts to remember

`print()`, comments, variables, `int`, `float`, `str`, `bool`, type conversion, arithmetic operators, and division.
