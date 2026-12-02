# Grants Data Analysis

This project analyzes a public-health grants dataset for **Meridian Analytics**. The analysis uses Python and Pandas to load, inspect, clean, summarize, sort, filter, and visualize grant records from fiscal years 2022–2024.

## Project goals

The analysis answers three questions:

1. Can the grants file be trusted?
2. What do the grant amounts look like?
3. Which grants are still open and need monitoring?

## Files

- `grants.csv` — Source dataset containing 50 grant records and 9 original columns.
- `notebook.ipynb` — Practice notebook with analysis instructions and exercises.
- `notebook-solution.ipynb` — Completed solution notebook.

## Tools and libraries

- Python 3
- Pandas — data loading, cleaning, filtering, and analysis
- Matplotlib — data visualization
- Jupyter Notebook — interactive analysis environment

## Dataset columns

The dataset contains information about:

- Grant ID
- Program area
- Region
- Fiscal year
- Amount awarded
- Amount disbursed
- Number of beneficiaries
- Grant status
- Implementing organization

Grant statuses include `Closed`, `Active`, and `Under Review`.

## Data-quality findings

The analysis identified three data-quality issues:

1. Twelve `amount_disbursed` values are blank. These blanks belong to open grants, so they were left blank rather than replaced with zero.
2. Five `Under Review` grants contain award amounts. An `is_committed` flag was added so these grants can be excluded from committed-funding totals.
3. `fiscal_year` was converted from a number to text because fiscal years are labels rather than quantities.

The cleaned data also includes:

- `is_open` — `True` when a grant is not closed.
- `is_committed` — `False` when a grant is under review.
- `awarded_M` — Award amount expressed in millions of dollars.

## Key results

- The dataset contains 50 grants.
- Twenty grants are open and require monitoring.
- Fifteen grants are `Active`.
- Five grants are `Under Review`.
- Awards range from $1.25 million to $7.10 million.
- The median award is $3.25 million.

## How to run the project

1. Download or clone this repository.
2. Place `grants.csv` in the same folder as the notebook.
3. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
4. Run the cells from top to bottom.

The notebook loads the dataset with:

```python
import pandas as pd
import matplotlib.pyplot as plt

grants = pd.read_csv('grants.csv')
```

## Example analysis

The following code finds the five smallest closed grants:

```python
grants.loc[
    grants['status'].eq('Closed')
].sort_values('amount_awarded').head(5)[
    ['grant_id', 'program_area', 'amount_awarded']
]
```

## Learning outcomes

This project demonstrates how to:

- Load CSV data into a Pandas DataFrame
- Inspect rows, columns, data types, and missing values
- Filter data using one or more conditions
- Sort records by numeric values
- Select rows and columns with `.loc` and `.iloc`
- Count categories with `value_counts()`
- Create calculated columns and Boolean flags
- Create a histogram with Matplotlib
- Document data-quality findings and analysis assumptions

