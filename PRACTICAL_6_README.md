# Practical 6 – Inheritance, Anagrams, Armstrong Numbers, Classes and Objects

## Overview

This practical contains four problems: using `super()` in inheritance, checking anagrams, identifying Armstrong numbers, and building a simple vehicle inventory model with classes and objects.

## Objectives

- Reuse a parent class constructor with `super()`.
- Define and call methods in parent and child classes.
- Compare strings to identify anagrams.
- Use loops and arithmetic to process the digits of a number.
- Define a class, create objects, store object attributes, and call methods.

## Problems explained

### Problem 1 – Fix buggy code using `super()`

`Person` is the parent class. Its constructor stores `name` and `id`, and `Display()` prints them. `Emp` inherits from `Person`. Its constructor calls `super().__init__(name, id)` to initialize the parent-class attributes. `Print()` is a method belonging to the child class.

The notebook creates `Emp("Mayank", 103)`, calls the inherited `Display()` method, and then calls the child class's `Print()` method.

### Problem 2 – Anagram check

The function `check_anagram(str1, str2)` removes spaces and converts both strings to lowercase. It sorts the characters in each string and compares the sorted results. If they match, the strings contain the same characters and are treated as anagrams.

The current implementation ignores spaces and letter case, but it does not remove punctuation.

### Problem 3 – Armstrong number

The code reads an integer, counts its digits, and adds each digit raised to the power of the number of digits. It compares that sum with the original number.

For example, for `153`, the calculation is:

```text
1³ + 5³ + 3³ = 153
```

The original value is saved before the loop because the loop repeatedly removes the last digit using integer division (`// 10`).

### Problem 4 – Classes and objects: vehicle inventory

The `Vehicle` class stores:

- `max_speed`
- `mileage`
- `color`, initially set to `"white"`
- `seating_capacity`, initially set to `0`

`assign_seating_capacity()` changes the seating capacity. `display_properties()` prints all four properties. The notebook creates two vehicle objects with different speed, mileage, and seating-capacity values.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.
- Keyboard input is required for the anagram and Armstrong-number problems.

## How to run

1. Open `PRACTICAL_6(1).ipynb`.
2. Run the cells from top to bottom.
3. Enter two strings for the anagram check.
4. Enter an integer for the Armstrong-number check.
5. Review the output for the inheritance and vehicle examples.

## Key concepts to remember

Inheritance, `super()`, constructors (`__init__`), instance attributes, methods, string normalization, `sorted()`, loops, modulo (`%`), integer division (`//`), and object creation.
