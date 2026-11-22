# Practical 10 – Data Visualization with Seaborn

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
