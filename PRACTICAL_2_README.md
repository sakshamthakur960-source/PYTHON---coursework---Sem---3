# Practical 2 – Python Lists

## Overview

This practical uses a shopping list to demonstrate how Python lists are created, populated, accessed, updated, and modified. It focuses on common list operations and indexing.

## Objectives

- Create an empty list.
- Store multiple values in a list.
- Add an item with `append()`.
- Access the last item using negative indexing.
- Retrieve selected items using their indexes.
- Replace an existing item.
- Remove an item from a list.

## Exercises explained

The notebook performs these operations in sequence:

1. **Create an empty list:** `shopping_list = []` creates a list with no elements.
2. **Store items:** the list is assigned five strings: Watch, Laptop, Shoes, Pen, and Clothes.
3. **Add Football:** `shopping_list.append("Football")` adds a new element at the end.
4. **Print the last item:** `shopping_list[-1]` accesses the final element. Negative indexing counts backward from the end.
5. **Print the full list:** printing the list displays all current elements.
6. **Print important items:** indexes `1` and `2` access Laptop and Shoes. Python list indexes start at `0`.
7. **Update an item:** `shopping_list[3] = "Notebook"` replaces Pen with Notebook.
8. **Remove an item:** `shopping_list.remove("Clothes")` removes the first matching value. The notebook assumes Clothes is the least important item.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.

## How to run

1. Open `PRACTICAL_2(1).ipynb`.
2. Run the code cell.
3. Observe the list after each operation in the output.

## Expected result

The final list is:

```python
["Watch", "Laptop", "Shoes", "Notebook", "Football"]
```

## Key concepts to remember

A list is an ordered, mutable collection. Its elements can be accessed by index, changed by assignment, appended to, and removed. Remember that the first element is at index `0`, while `-1` refers to the last element.
