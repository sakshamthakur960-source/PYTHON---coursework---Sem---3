# Practical 8 – DataFrames and Data Analysis with Pandas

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
