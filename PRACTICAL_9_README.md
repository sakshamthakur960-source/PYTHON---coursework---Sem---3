# Practical 9 – File Handling and Date Reformatting

## Overview

This practical contains two functions. The first combines strings in pairs and writes the results to a text file. The second converts dates written in `MM/DD/YYYY` format into a readable format that uses month names.

## Objectives

- Define and call Python functions.
- Open a text file in write and read modes.
- Write lines to a file.
- Read and display file contents.
- Iterate through a list.
- Split date strings into components.
- Use a dictionary to map month numbers to month names.

## Problem 1 – `Zipper_file()`

The function `zipper_file(filename, strings)` opens the specified file in write mode (`'w'`). It processes the list two elements at a time, joins each pair, and writes the combined string followed by a newline.

After writing, it prints a success message, reopens the file in read mode (`'r'`), and displays the saved content.

The sample list is:

```python
["PyAssignment9", "Completed", "Assignment", "Done"]
```

It produces two lines:

```text
PyAssignment9Completed
AssignmentDone
```

The supplied notebook also checks that the list length is even. An odd number of strings raises `ValueError`, because the function expects complete pairs. Write mode replaces the previous contents of the target file if it already exists.

## Problem 2 – `Reformat_date()`

The function contains a dictionary mapping month numbers (`"01"` through `"12"`) to month names. For every date in the input list, it:

1. Splits the string at `/`.
2. Assigns the parts to `month`, `day`, and `year`.
3. Looks up the month name in the dictionary.
4. Prints the date as `Office Hours on Month DD, YYYY`.

The sample dates are in `MM/DD/YYYY` format. For example, `05/29/2025` becomes `Office Hours on May 29, 2025`.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.
- Permission to create or overwrite `output.txt` in the notebook's current working directory.

## How to run

1. Open `PRACTICAL_9.ipynb`.
2. Run the first cell to create and read `output.txt`.
3. Check that the file appears in the Jupyter working directory.
4. Run the second cell to display the reformatted dates.

## Key concepts to remember

Functions, parameters, lists, `open()`, file modes, `write()`, `read()`, context managers (`with`), `range()`, string concatenation, `split()`, dictionaries, and formatted output.
