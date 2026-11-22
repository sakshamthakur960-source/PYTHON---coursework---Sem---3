# Python Programming Practicals – Complete Guide

This README brings together the explanations and instructions for all 10 Jupyter Notebook practicals. It is based on the individual practical README files and is intended to serve as the main guide for the complete practical set.

## Practical notebook index

1. **Practical 1:** `PRACTICAL_1(2).ipynb`

2. **Practical 2:** `PRACTICAL_2(1).ipynb`

3. **Practical 3:** `PRACTICAL_3(1).ipynb`

4. **Practical 4:** `PRACTICAL_4(1).ipynb`

5. **Practical 5:** `PRACTICAL_5(1).ipynb`

6. **Practical 6:** `PRACTICAL_6(1).ipynb`

7. **Practical 7:** `PRACTICAL_7(2).ipynb`

8. **Practical 8:** `PRACTICAL_8(1).ipynb`

9. **Practical 9:** `PRACTICAL_9.ipynb`

10. **Practical 10:** `PRACTICAL_10(1).ipynb`

## General setup and execution

### Software requirements

- Python 3.
- Jupyter Notebook or JupyterLab.
- A Python kernel selected in Jupyter.
- The third-party packages listed in the relevant practical section. Practicals 1–7 and 9 use Python's built-in functionality and do not require third-party libraries. Practical 8 requires Pandas and NumPy. Practical 10 requires Seaborn, Matplotlib, Pandas, and NumPy.

### Install the data-analysis libraries

Run the following command in a terminal or in a Jupyter code cell if these packages are not already installed:

```bash
python -m pip install pandas numpy seaborn matplotlib
```

Install packages in the same Python environment used by the notebook kernel. In a Jupyter cell, `%pip install ...` can be used to target the active kernel.

### How to run the practicals

1. Open the required `.ipynb` file in Jupyter Notebook or JupyterLab.
2. Select a Python 3 kernel.
3. Run code cells in order from top to bottom using **Run** or **Shift + Enter**.
4. Provide keyboard input when a cell asks for it.
5. Read the output below each cell. Some practicals deliberately demonstrate an error and catch it with `try`/`except`; that displayed error is part of the exercise.

### Notes

- Practicals 4, 5, and 6 contain input-based exercises, so user input is needed when those cells execute.
- Practical 9 writes `output.txt` to the notebook's current working directory. Its write-mode file operation replaces the previous contents of that file.
- Practical 10 loads Seaborn's Iris dataset. Internet access may be required the first time the dataset is fetched, unless it is already cached.

---

# Individual practical explanations

## Practical 1 – Foundational Concepts

**Notebook file:** `PRACTICAL_1(2).ipynb`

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

---

## Practical 2 – Python Lists

**Notebook file:** `PRACTICAL_2(1).ipynb`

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

---

## Practical 3 – Dictionaries and Tuples

**Notebook file:** `PRACTICAL_3(1).ipynb`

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

---

## Practical 4 – Conditions and Branching

**Notebook file:** `PRACTICAL_4(1).ipynb`

## Overview

This practical covers conditional statements, logical operators, `for` and `while` loops, the `range()` function, and basic number checks. The examples use a player list, numeric input, colours, and animal names.

## Objectives

- Use `if` and `else` to make decisions.
- Combine conditions using `and` and `or`.
- Use `!=` to test that two values are different.
- Iterate through a list with a `for` loop.
- Use `range()` to generate a sequence of integers.
- Use `break` to exit a loop.
- Use a `while` loop and a counter.
- Check parity, palindromes, digit sums, and divisibility.

## Exercises explained

### Q1. Check whether Lionel Messi has more than 10 achievements

The code loops through a list of players. It first finds the row whose name is Lionel Messi and then checks whether the third value (achievements) is greater than 10. The supplied data gives Messi 7 achievements, so the `else` message is printed.

### Q2. Tennis player or exactly 20 achievements

The `or` operator means that either condition is sufficient: the player must play Tennis **or** have exactly 20 achievements. With the supplied data, Serena Williams and Roger Federer satisfy the condition.

### Q3. Fewer than 10 achievements and not Tennis

The `and` operator requires both conditions to be true: achievements must be below 10, and the sport must not be Tennis. The code prints the matching player's name, sport, and achievements.

### Q4. Number checks

The notebook asks for an integer and then:

- Checks whether it is even or odd using the remainder operator `%`.
- Checks whether its text representation is the same forward and backward, which identifies a palindrome.
- Calculates the sum of its digits using `% 10` to obtain the last digit and `// 10` to remove that digit.
- Checks whether the number is divisible by its digit sum, while avoiding division by zero.

The prompt says to enter a number between 1 and 9999, but the current code does not enforce that range. The digit-summing loop is designed for positive integers.

### Q5. Print values from -5 to 5

`range(-5, 6)` produces integers beginning at -5 and stopping before 6, so 5 is included.

### Q6. Print each colour

A `for` loop visits each item in the `squares` list and prints it.

### Q7. Copy values until the value is not `orange`

The loop appends a value only when it equals `orange`; otherwise, `break` stops the loop. **With the current list, the first value is `red`, so the loop stops immediately and `new_squares` remains empty.** This is the actual result of the supplied data and condition.

### Q8. Find seven-letter animal names

A `while` loop checks each animal's name length and appends names with exactly seven characters. The index `i` is increased on every pass so the loop eventually reaches the end of the list.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.
- Q4 requires keyboard input when its cell runs.

## How to run

1. Open `PRACTICAL_4(1).ipynb`.
2. Run the cells in order.
3. When Q4 prompts for a number, enter a positive integer in the stated range.
4. Review the printed results for each exercise.

## Key concepts to remember

`if`, `else`, `and`, `or`, `!=`, `%`, `//`, `for`, `while`, `range()`, `break`, list indexing, and string slicing (`[::-1]`).

---

## Practical 5 – Exception Handling

**Notebook file:** `PRACTICAL_5(1).ipynb`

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

---

## Practical 6 – Inheritance, Anagrams, Armstrong Numbers, Classes and Objects

**Notebook file:** `PRACTICAL_6(1).ipynb`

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

---

## Practical 7 – Magic Methods and OOP Principles

**Notebook file:** `PRACTICAL_7(2).ipynb`

## Overview

This practical introduces four object-oriented programming concepts through small Python examples: magic methods, inheritance, polymorphism, and encapsulation.

## Objectives

- Define a special method such as `__repr__()`.
- Create a child class that inherits from a parent class.
- Use the same method name across different classes.
- Keep an attribute internal to a class and expose it through a method.

## Exercises explained

### 1. Magic methods

The `Point` class stores coordinates `x` and `y`. Its `__repr__()` method returns a readable representation in the form `Point(x, y)`. When the notebook prints `p1`, Python uses this representation.

### 2. Inheritance

The `Animal` class accepts a name and provides a `speak()` method that prints it. `Dog` inherits from `Animal` and contains `pass`, so it adds no new behavior. A `Dog` object can still use the constructor and method inherited from `Animal`.

### 3. Polymorphism

The `Cat` and `Fox` classes both define a method named `sound()`, but each implementation prints a different sound. The same method call, `sound()`, produces behavior appropriate to the object's class.

### 4. Encapsulation

`ScoreBoard` stores its score in `self.__score`. The double underscore triggers Python's name-mangling mechanism, making direct access less straightforward. The `get_score()` method provides a controlled way to retrieve the value.

This is an introductory demonstration of encapsulation; Python does not use double underscores as an absolute security barrier.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.

## How to run

1. Open `PRACTICAL_7(2).ipynb`.
2. Run each code cell in order.
3. Observe the custom representation, inherited method output, different sounds, and retrieved score.

## Expected result

The notebook prints `Point(2, 3)`, then `Rex`, the Cat and Fox sounds, and finally the score `0`.

## Key concepts to remember

Magic methods, `__repr__()`, inheritance, parent and child classes, method overriding/implementation, polymorphism, encapsulation, name mangling, and getter methods.

---

## Practical 8 – DataFrames and Data Analysis with Pandas

**Notebook file:** `PRACTICAL_8(1).ipynb`

## Overview

This practical uses Pandas and NumPy to create and inspect tabular data, select columns, explore a customer dataset, handle missing values, filter records, calculate totals and averages, create a discounted-price column, group data, and sort rows.

## Objectives

- Create a Pandas `DataFrame` from a dictionary.
- Select one or more columns.
- Preview data and calculate summary statistics.
- Identify and replace missing values.
- Filter rows using conditions.
- Calculate totals for groups.
- Create a derived column.
- Group and sort data.

## Problems explained

### Problem 1 – Create a DataFrame

A dictionary contains student names, ages, countries, courses, and marks. `pd.DataFrame(data)` converts the dictionary into a tabular DataFrame and prints it.

### Problem 2 – Retrieve the Marks column

`df['Marks']` selects one column from the DataFrame. The result is a Pandas Series.

### Problem 3 – Retrieve Country and Course

`df[['Country', 'Course']]` selects two columns and returns them together as a DataFrame.

### Problem 4 – Data loading and exploration

The notebook creates a customer dataset with customer IDs, names, ages, gender, and purchase amounts. Some age and purchase-amount entries are `np.nan`, which represents missing numeric data.

The code then:

- Displays the first five records using `head()`.
- Displays numeric summary statistics using `describe()`.
- Counts missing values in each column using `isnull().sum()`.
- Fills missing ages with the median age.
- Fills missing purchase amounts with the mean purchase amount.
- Prints the cleaned data and checks missing-value counts again.

The notebook uses the median for `Age` and the mean for `Purchase_Amount`.

### Problem 5 – Data filtering and selection

The code filters customers whose age is greater than 30. It then calculates total purchase amounts separately for male and female customers by filtering the rows and summing the `Purchase_Amount` column. Finally, it selects only `Customer_ID`, `Name`, and `Purchase_Amount`.

### Discount, grouping, and sorting

The remaining code adds `Discounted_Price` using 90% of each purchase amount, which represents a 10% discount:

```python
df['Discounted_Price'] = df['Purchase_Amount'] * 0.90
```

It calculates the average purchase amount for each gender with `groupby('Gender').mean()` and sorts the rows by purchase amount in descending order.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab.
- Pandas.
- NumPy.

Install the libraries in a terminal or notebook cell if necessary:

```bash
python -m pip install pandas numpy
```

## How to run

1. Open `PRACTICAL_8(1).ipynb`.
2. Ensure Pandas and NumPy are installed in the same Python environment used by Jupyter.
3. Run the notebook from top to bottom.
4. Review the printed DataFrames, missing-value counts, filtered records, totals, group averages, and sorted data.

## Key concepts to remember

`DataFrame`, `Series`, `head()`, `describe()`, `isnull()`, `fillna()`, `median()`, `mean()`, Boolean filtering, `sum()`, column selection, calculated columns, `groupby()`, and `sort_values()`.

---

## Practical 9 – File Handling and Date Reformatting

**Notebook file:** `PRACTICAL_9.ipynb`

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

---

## Practical 10 – Data Visualization with Seaborn

**Notebook file:** `PRACTICAL_10(1).ipynb`

## Overview

This practical uses the Iris dataset to explore flower measurements through six visualizations: scatter plot, violin plot, density plot, correlation heatmap, joint plot, and pair plot. The notebook uses Seaborn for statistical graphics, Matplotlib for figure display and labels, and Pandas for tabular data handling.

## Objectives

- Load and preview the Iris dataset.
- Compare sepal and petal measurements.
- Visualize distributions across flower species.
- Calculate and display correlations between numeric features.
- Explore pairwise relationships among multiple features.
- Interpret patterns and differences between Setosa, Versicolor, and Virginica.

## Dataset

The notebook loads the built-in Seaborn Iris dataset:

```python
iris = sns.load_dataset('iris')
```

The dataset includes numeric measurements such as `sepal_length`, `sepal_width`, `petal_length`, and `petal_width`, plus a categorical `species` column. The notebook displays the first five rows with `iris.head()`.

## Visualizations explained

### 1. Scatter plot

`sns.scatterplot()` plots `sepal_length` on the x-axis and `petal_length` on the y-axis. `hue='species'` assigns different colours to the three species. The plot shows a positive relationship between these measurements and separates Setosa from the other species.

### 2. Violin plot

`sns.violinplot()` compares `petal_length` across species. The width of each violin represents the estimated concentration of observations at different values. The notebook's analysis notes that Setosa has the smallest petal lengths, Versicolor has medium values, and Virginica has the largest.

### 3. Density plot

`sns.kdeplot()` displays estimated distributions of `petal_length`, split by species. `fill=True` shades the areas under the density curves. This helps compare where the petal-length values for each species are concentrated.

### 4. Correlation heatmap

The notebook selects numeric columns and computes their correlation matrix using `.corr()`. `sns.heatmap()` displays the values with annotations. Values near `+1` represent strong positive linear association, values near `-1` represent strong negative linear association, and values near `0` represent weak linear association.

The notebook's analysis highlights a strong positive correlation between petal length and petal width, and a weaker relationship for sepal width with the other features.

### 5. Joint plot

`sns.jointplot()` displays the relationship between sepal length and petal length, grouped by species. It also shows the individual distributions along the top and right edges of the plot.

### 6. Pair plot

`sns.pairplot()` compares the numerical features against one another. The diagonal panels show feature distributions, while the other panels show pairwise relationships. Colour identifies species. The notebook's analysis notes that Setosa is clearly separated, while Versicolor and Virginica overlap in some measurements.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab.
- Seaborn.
- Matplotlib.
- Pandas.
- NumPy is installed as a dependency of the scientific Python stack used by these libraries.

Install the direct notebook dependencies if needed:

```bash
python -m pip install seaborn matplotlib pandas
```

**Internet requirement:** `sns.load_dataset('iris')` may need internet access the first time it downloads the dataset. Once cached locally by Seaborn, subsequent runs may work without downloading it again.

## How to run

1. Open `PRACTICAL_10(1).ipynb`.
2. Make sure the required libraries are installed in the active Jupyter environment.
3. Run the import and dataset-loading cell first.
4. Run each visualization cell in order.
5. Read the analysis after each plot and compare it with the displayed chart.

## Key concepts to remember

Exploratory data analysis (EDA), categorical hue, scatter plots, distributions, kernel density estimation (KDE), violin plots, correlation matrices, heatmaps, joint distributions, pairwise plots, and interpreting visual patterns.
