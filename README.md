# Pandas Business Data Analysis

A practical **Exploratory Data Analysis (EDA)** project using **Python, Pandas, and NumPy** to analyze sales, profit, customers, products, orders, payment methods, and salesperson performance.

## Project objective

Transform transaction-level sales data into useful business summaries and descriptive observations using Pandas.

## Tools and technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Repository structure

```text
Pandas-Business-Data-Analysis/
├── Dataset/
│   └── pandas_practice_dataset.csv
├── Notebook/
│   └── Business_Analysis.ipynb
├── README.md
└── requirements.txt
```

> **Dataset required:** The original uploaded notebook reads `pandas_practice_dataset.csv`, but the CSV was not included with that upload. Add the exact dataset you used to the `Dataset/` folder before running this project. Do not upload confidential or personally identifiable data.

## Business analysis performed

1. Monthly sales trend
2. Top five products by sales
3. Top five products by profit
4. Region-wise sales and profit
5. Category-wise performance
6. Order status analysis
7. Top ten customers by spending
8. Payment method analysis
9. Gender-wise customer analysis
10. Salesperson performance
11. Highest-sales weekday
12. Hour-wise sales performance

## KPIs

- Total orders
- Unique customers
- Total sales
- Total profit
- Average Order Value (AOV)
- Overall profit margin
- Total quantity sold
- Average customer rating

**Metric definitions**

- **AOV** = Total Sales / Number of Unique Orders
- **Overall Profit Margin** = Total Profit / Total Sales × 100

The overall profit margin is calculated from total profit and total sales, rather than taking a simple average of row-level margins.

## Pandas skills demonstrated

- Reading CSV files and inspecting data
- Checking data types, descriptive statistics, missing values, and duplicates
- Datetime conversion and feature engineering
- Text cleaning with Pandas string methods
- Numeric type conversion
- `groupby()`, `agg()`, `sum()`, `mean()`, `nunique()`, `nlargest()`
- Sorting, resetting indexes, and creating KPI summaries
- Converting analysis results into descriptive business observations

## How to run

1. Clone or download this repository.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Add `pandas_practice_dataset.csv` to the `Dataset/` folder.
4. Open `Notebook/Business_Analysis.ipynb` in Jupyter Notebook or VS Code.
5. Run all cells from top to bottom.

## Project status

The notebook and README structure are prepared. The CSV still needs to be added, and the notebook must be executed end-to-end with that dataset before the numerical results can be verified.

## Future improvements

- Add charts for monthly sales, product rankings, and region performance.
- Investigate missing values, duplicates, outliers, refunds, and cancelled orders using documented business rules.
- Compare revenue with profit margin to identify high-sales, low-margin products.
- Add a findings section with actual values after running the notebook.

## Author

**Vishal Kindarkhediya**  
Aspiring Data Analyst
