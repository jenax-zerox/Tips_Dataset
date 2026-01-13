# Tips Data Analysis — EDA Report

File: `tips-data-analyst-report (2).ipynb`  
Author: Jenax — Date: 2026-01-13

## Overview
This notebook performs a quick exploratory data analysis (EDA) on seaborn's built-in `tips` dataset (restaurant bills & tips). It inspects structure, data types, summary statistics, missing values, duplicates, and creates simple visualizations (bar plots, count plots, scatter).

The notebook is meant for inspection and light exploration only — it does not modify the source dataset.

## What’s included
- Imports and environment setup
- Load dataset: `sns.load_dataset('tips')`
- Quick preview: `head()`, `tail()`, `sample()`
- Shape and data types: `df.shape`, `df.dtypes`, `df.info()`
- Numeric / categorical selection: `select_dtypes(...)`
- Statistical summaries: `df.describe()`, `df.describe(include='all')`
- Missing values and non-null counts
- Unique values, value counts (e.g., `size`, `time`), and duplicate check
- Basic validation (means of numeric columns)
- Basic plots:
  - Bar plot (average `total_bill` by `sex`)
  - Count plots (`total_bill`, `sex`)
  - Scatter plot(s)

## Requirements
- Python 3.x (notebook shows tested in Python 3.12)
- Packages:
  - pandas
  - seaborn
  - numpy
  - matplotlib
- Install with pip if needed:
  ```
  pip install pandas seaborn numpy matplotlib
  ```

## How to run
1. Open the notebook in Jupyter / JupyterLab / VS Code and run cells sequentially.
2. Or to render as HTML:
   ```
   jupyter nbconvert --to html "tips-data-analyst-report (2).ipynb"
   ```
3. To execute programmatically (headless) you can use tools like `papermill`:
   ```
   pip install papermill
   papermill "tips-data-analyst-report (2).ipynb" output.ipynb
   ```

## Notes & Recommendations
- The notebook intentionally avoids changing the dataset. If you plan to prepare data for modeling, consider adding:
  - Outlier detection / treatment
  - Feature engineering (e.g., tip percentage = tip / total_bill)
  - Statistical tests (t-test / ANOVA) for group comparisons
  - Correlation heatmap and regression analysis
- The plots use seaborn/matplotlib defaults — feel free to adjust figure size, titles, labels, and save figures if needed.
- There is one duplicate row reported; review and decide whether to drop duplicates for your use case.

## Output files (mentioned in notebook)
- The notebook includes example lines for saving:
  - `df.to_csv('../dir/tips.csv', index=False)`
  - `df.to_excel('../tips.xlsx', index=False)`

## License & Contact
- This is a simple EDA notebook. Use and adapt freely.
- For questions, contact the notebook author (Jenax) — details not included in the file.
