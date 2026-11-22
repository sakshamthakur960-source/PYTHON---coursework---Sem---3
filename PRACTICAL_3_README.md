# Practical 3 – Dictionaries and Tuples

## Overview

This practical is divided into two parts. Part A uses dictionaries to store and manage product inventory details. Part B uses a tuple to perform calculations on a collection of prices and demonstrates tuple immutability.

## Objectives

- Create and update dictionaries.
- Store a dictionary inside another dictionary.
- Access dictionary keys and values.
- Check whether a key exists.
- Delete a dictionary entry.
- Create and process a tuple.
- Use built-in functions such as `max()`, `min()`, `sum()`, and `sorted()`.
- Understand why tuple elements cannot be reassigned.

## Part A – Dictionaries

The notebook creates an empty dictionary named `inventory`. It then stores two products under the keys `ProductNo1` and `ProductNo2`.

Each product is represented by a nested dictionary containing:

- `productName`
- `quantity`
- `price`
- `releaseYear`

The notebook displays the inventory with a `for` loop and `.items()`. It checks whether `releaseYear` exists in each product dictionary using the `in` operator. It then deletes that key from both products with `del` and displays the updated inventory.

**Important:** The deletion removes only the `releaseYear` entry. The remaining product details stay in the inventory.

## Part B – Tuples

The notebook creates this tuple of prices:

```python
prices = (250, 300, 150, 400, 100, 350, 200)
```

It then:

- Finds the highest price with `max(prices)`.
- Finds the lowest price with `min(prices)`.
- Calculates the sum with `sum(prices)`.
- Sorts the values with `sorted(prices)`.

`sorted()` returns a new list; it does not change the original tuple.

Finally, the notebook tries to assign a new value to `prices[0]`. Python raises a `TypeError` because tuples are immutable. The `try`/`except` block catches and displays that error rather than stopping the notebook.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.

## How to run

1. Open `PRACTICAL_3(1).ipynb`.
2. Run the notebook cells from top to bottom.
3. Review the inventory before and after deleting `releaseYear`, then review the tuple calculations and handled error.

## Expected result

The inventory first displays two products with all four fields. After deletion, each product retains its name, quantity, and price. The tuple section prints the highest price (`400`), lowest price (`100`), total (`1750`), and sorted list (`[100, 150, 200, 250, 300, 350, 400]`). It then displays the caught tuple-assignment error.

## Key concepts to remember

Dictionaries are mutable key-value collections. Tuples are ordered but immutable. The `in` operator checks for a key, `del` removes an entry, and `sorted()` produces a sorted list.
