# Does Attendance Affect Marks? (Correlation Study)

## 1. Problem Statement

The objective of this practical is to examine whether student attendance affects academic performance using correlation analysis.

The tasks are:
1. Create two Pandas DataFrames using the given datasets.
2. Merge both DataFrames using the common `rollno` column with an inner join.
3. Calculate Pearson correlation between attendance and marks, and study hours and marks.
4. Divide students into Low, Medium, and High attendance groups using `pd.qcut()`.
5. Calculate the average marks for each attendance group.
6. Visualize the results using a regression plot and a bar plot.

## 2. Python Code

**GitHub Notebook Address:**

https://github.com/sakshamthakur960-source/PYTHON---coursework---Sem---3/blob/main/Correlation_study.ipynb

[**Click here to view the Python Code (Correlation_study.ipynb)**](https://github.com/sakshamthakur960-source/PYTHON---coursework---Sem---3/blob/main/Correlation_study.ipynb)

## 3. Output

### A. Merged DataFrame and Correlation Results

The inner join matches students using their roll numbers. Only students present in both datasets are retained.

- Total matched students: **11**
- Roll number 12 is excluded because it is missing from the marks dataset.
- Roll number 13 is excluded because it is missing from the attendance dataset.

**Pearson Correlation Results**

| Variables | Correlation |
|---|---:|
| Attendance vs Marks | 0.9940 |
| Study Hours vs Marks | 0.9766 |

Both values indicate a very strong positive linear relationship.

### B. Average Marks per Attendance Band

![Average Marks per Attendance Band](images/attendance_bands.png)

| Attendance Band | Average Marks |
|---|---:|
| Low | 57.00 |
| Medium | 71.67 |
| High | 83.25 |

**Observation:** Average marks increase from the Low attendance group to the High attendance group.

### C. Attendance vs Marks – Regression Plot

![Attendance vs Marks](images/attendance_regression.png)

**Observation:** The upward-sloping regression line indicates a very strong positive relationship between attendance percentage and marks.

## 4. LLM Prompt Used

> I have a Python practical assignment about checking whether student attendance is related to marks. I need help completing it using Pandas, Seaborn and Matplotlib.
>
> First, create two DataFrames using the attendance and marks data given in the question. Then merge them using the roll number with an inner join.
>
> After merging, calculate the Pearson correlation between attendance and marks, and between study hours and marks.
>
> Next, use `pd.qcut()` to divide the students into three attendance groups: Low, Medium and High. Calculate the average marks for each group using groupby and mean.
>
> I also need to create a regression plot showing the relationship between attendance and marks, and a bar plot showing the average marks for each attendance group.
>
> Please write the complete code with meaningful variable names and comments. Keep the code beginner-friendly so I can understand how each part works.
>
> Finally, answer the two follow-up questions given in the assignment using the actual results obtained from the program. Also explain whether correlation proves that attendance causes higher marks.

## 5. Follow-up Questions and Answers

### B1. What is the correlation between attendance and marks? What is the correlation between study hours and marks? What do these values indicate?

**Answer:**

- Attendance vs Marks = **0.9940**
- Study Hours vs Marks = **0.9766**

Both values are close to +1, indicating a very strong positive linear relationship. Students with higher attendance and more study hours tend to obtain higher marks in this dataset.

### B2. What is the average marks for each attendance group? Does higher attendance necessarily cause higher marks?

**Answer:**

- Low Attendance = **57.00**
- Medium Attendance = **71.67**
- High Attendance = **83.25**

The High attendance group has the highest average marks, while the Low attendance group has the lowest.

However, correlation does not prove causation. Higher attendance does not necessarily cause higher marks. Other factors, such as study hours, can also influence academic performance.

## Conclusion

The correlation study shows a very strong positive relationship between attendance and marks, as well as between study hours and marks.

The average marks also increase across the Low, Medium, and High attendance groups.

Therefore, the results suggest that attendance and study hours are positively associated with academic performance. However, correlation alone cannot establish a cause-and-effect relationship.
