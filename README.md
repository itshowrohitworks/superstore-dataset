# Superstore Dataset Analysis

An end-to-end exploratory data analysis and SQL analytics project using the Superstore retail dataset. The project examines sales, profitability, customer behavior, product performance, regional performance, and sales trends.

> **Project status:** Initial analytics project; suitable as a foundation for a more rigorous analytics and data science portfolio project. The current repository contains the notebook and SQL scripts. Dataset files and the Power BI report are excluded from Git by `.gitignore`.

## Business Problem

A retail business wants to:

1. Increase overall profitability.
2. Identify products and product categories that generate losses.
3. Understand regional performance.
4. Identify valuable and repeat customers.
5. Examine sales trends over time.

## Dataset

The original CSV included in the project archive contains **9,994 rows and 21 columns**, covering orders from **January 2014 to December 2017**.

Important fields include:

| Area | Columns |
|---|---|
| Order | `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode` |
| Customer | `Customer ID`, `Customer Name`, `Segment` |
| Geography | `Country`, `City`, `State`, `Postal Code`, `Region` |
| Product | `Product ID`, `Category`, `Sub-Category`, `Product Name` |
| Measures | `Sales`, `Quantity`, `Discount`, `Profit` |

The archive also contains a cleaned CSV with three additional engineered fields: `profit_margin`, `month`, and `year`.

### Dataset availability

The `data/` directory is ignored by Git, so the CSV files in the ZIP are not tracked in the public repository. To run the notebook, place the original dataset at:

```text
data/superstore.csv
```

The notebook reads the file using a path relative to the notebook directory.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- SQL / PostgreSQL
- Power BI report file (included in the supplied project archive)

## Project Structure

```text
01Superstore/
├── data/
│   ├── superstore.csv
│   └── cleaned_superstore.csv
├── notebook/
│   └── data-analysis.ipynb
├── sql/
│   ├── cleaned_superstore_table.sql
│   ├── SQLAnalysisonData.sql
│   └── pgadminMonthlySalesTrend.png
├── pbreport/
│   └── superstorereport.pbix
├── .gitignore
├── README.md
└── requirements.txt
```

The `data/` and `pbreport/` folders are shown to describe the supplied ZIP archive. They are ignored by Git in the current repository.

## Analysis Workflow

### 1. Data loading and inspection

- Load the CSV with Pandas.
- Inspect dimensions, column names, data types, descriptive statistics, and categorical distributions.
- Use Latin-1 encoding to read the supplied source file.

### 2. Data cleaning

- Convert `Order Date` and `Ship Date` to datetime.
- Remove duplicate rows.
- Check columns for missing values.

### 3. Feature engineering

The notebook creates:

- `profit_margin`: row-level `Profit / Sales`.
- `month`: month number extracted from `Order Date`.
- `year`: year extracted from `Order Date`.

**Metric note:** The overall profit margin should be calculated as total profit divided by total sales, not as the unweighted average of row-level profit margins.

### 4. Exploratory data analysis

The current notebook explores:

- Sales by region.
- Profit by product category.
- Monthly sales totals.
- The relationship between discount and profit.

### 5. SQL analysis

The SQL scripts define a `superstore` table and contain queries for:

- Top 10 products by sales.
- Profit by region.
- Loss-making products.
- Monthly sales trends.
- Top customers by sales.
- Customer sales totals (labelled customer lifetime value in the original query).
- Category profit ranking.
- Customers with multiple order records.

## Baseline Results

The following figures were calculated from the original CSV supplied in the project archive:

| Metric | Result |
|---|---:|
| Transaction rows | 9,994 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Unique products | 1,862 |
| Total sales | $2,297,200.86 |
| Total profit | $286,397.02 |
| Overall profit margin | 12.47% |
| Rows with negative profit | 1,871 |

### Profit by category

| Category | Total profit |
|---|---:|
| Furniture | $18,451.27 |
| Office Supplies | $122,490.80 |
| Technology | $145,454.95 |

### Profit by region

| Region | Total profit |
|---|---:|
| Central | $39,706.36 |
| South | $46,749.43 |
| East | $91,522.78 |
| West | $108,418.45 |

These are descriptive results. They do not establish causation. For example, a relationship between discount and profit does not by itself prove that discounts cause lower profit.

## Setup and Execution

Use a virtual environment and install the dependencies listed in `requirements.txt`.

```bash
git clone https://github.com/itshowrohitworks/superstore-dataset.git
cd superstore-dataset

python -m venv .venv
```

Activate the environment:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open `notebook/data-analysis.ipynb` and run the notebook cells in order. Ensure `data/superstore.csv` is present before running it.

### SQL execution

1. Create a PostgreSQL database.
2. Execute `sql/cleaned_superstore_table.sql` to create the table.
3. Import the cleaned CSV into the `superstore` table, mapping CSV columns to the table columns.
4. Execute queries from `sql/SQLAnalysisonData.sql`.

The SQL table definition expects the cleaned CSV fields, including `profit_margin`, `month`, and `year`. Confirm column order and data types during import.

## Current Limitations and Future Improvements

The current version is a descriptive analytics project. The following improvements would make the analysis more reliable and useful for business decisions:

- Use explicit data validation and report malformed rows instead of silently skipping them.
- Check duplicate business keys and duplicate `Row ID` values, not only exact duplicate rows.
- Validate date ranges, numeric ranges, and categorical values.
- Calculate monthly trends using year-month (`YYYY-MM`) rather than grouping all Januaries, Februaries, and so on together.
- Calculate aggregate profit margin as `SUM(Profit) / SUM(Sales)`.
- Rename or qualify customer sales totals: total historical sales in this dataset are not necessarily true customer lifetime value.
- Add statistical analysis, confidence intervals, and hypothesis tests where the business question supports them.
- Investigate discount-profit relationships while accounting for product, category, region, and order characteristics.
- Add reproducible SQL import instructions and validation checks.
- Add automated tests, a clear environment specification, and a documented data dictionary.
- Add forecasting or machine learning only after defining a valid prediction target, time-aware validation strategy, and business evaluation metric.

## Repository

[GitHub – Superstore Dataset Analysis](https://github.com/itshowrohitworks/superstore-dataset)

## Disclaimer

This project is an educational analytics exercise using historical retail transaction data. Findings describe the supplied dataset and should not be interpreted as causal claims or as current business performance.
