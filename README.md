# AI Foundations: NumPy & pandas

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)

Notebooks covering the data tools every ML project starts with: NumPy for numerical arrays and pandas for tabular data, plus a small analysis project that combines both.

## Notebooks

| Notebook | What's inside |
| --- | --- |
| [`numpy.ipynb`](numpy.ipynb) | Array creation, `shape`/`ndim`/`dtype`, `reshape` and `astype`, `zeros`/`ones`/`arange`, aggregations (sum, mean, max, min), flatten, transpose, `dot` and random arrays |
| [`pandas.ipynb`](pandas.ipynb) | Series and DataFrames, inspection (`head`, `describe`, `dtypes`), `loc`/`iloc` selection, boolean filtering, descriptive statistics, missing values (`isnull`, `dropna`, `fillna`) and CSV/Excel I/O on the Titanic dataset |
| [`students_performance.ipynb`](students_performance.ipynb) | **Mini project:** exploratory analysis of a student-performance dataset |

## Mini project: student performance

Using `student_performance.csv`, the notebook:

- Profiles the dataset (shape, types, summary statistics)
- Compares average, max and min scores across participation, attendance and total score
- Computes correlations between attendance, participation and results
- Groups students by **weekly self-study hours** to see how study time relates to performance
- Uses NumPy for mean and standard deviation, and counts students averaging 90+

## Run

Click the **Open in Colab** badge at the top of any notebook. For the mini project, upload `student_performance.csv` to the Colab session first (the notebook explains how).
