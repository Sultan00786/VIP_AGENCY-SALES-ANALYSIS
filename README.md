# VIP Agency: Sales Data Cleaning & Preparation Pipeline
 
A pandas-based pipeline that automates the repetitive data cleaning and preparation work I used to do manually in Excel while working with a distribution firm (VIP Agency) on data management and data analysis tasks.
 
The firm's billing/ERP system (LeverEDGE) exports sales, collection, purchase and return reports as messy Excel files. Every reporting cycle, these files had to be cleaned by hand: fixing headers, removing blank/footer rows, selecting columns and correcting data types. This project replaces that manual routine with a reusable, one-click Python workflow that turns raw exports into clean, analysis-ready CSV files.
 
---
 
## Problem
 
- Raw Excel reports exported from the billing system were not analysis-ready (multi-row/inconsistent headings, trailing empty or total rows, unnecessary columns, text-formatted numbers and mixed date formats).
- Cleaning 9 reports manually in Excel was slow, repetitive and error-prone, and had to be repeated for every new export.
 
## Solution
 
A configurable pipeline that:
 
1. **Discovers and loads** every Excel report in the `assets/` folder automatically.
2. **Cleans headings and column names** so every report has a consistent, usable header.
3. **Saves** each cleaned report as a CSV in `output/`.
4. **Selects only the required columns** per report (defined in a config file).
5. **Removes trailing null/summary rows** using a key column per report.
6. **Fixes data types** (IDs as strings, dates parsed day-first with mixed formats, numeric columns coerced safely, missing ageing values filled with 0).
 
Cleaning rules live in a central config (`store.py`), so supporting a new report or changing a rule means editing a dictionary, not rewriting code.
 
## Project Structure
 
```
VIP_AGENCY-SALES-ANALYSIS
├── assets/                    # Raw Excel exports from the billing system (input)
├── output/                    # Cleaned CSV files (output)
├── data_preparation.ipynb     # Step 1: load raw Excel files, fix headings/columns, export to CSV
├── data_clean.ipynb           # Step 2: select columns, remove tail nulls, fix data types
├── util.py                    # Reusable helpers (file discovery, loading, heading/column fixes, saving)
├── store.py                   # Config: required columns, key columns, target data types per report
└── file.txt
```
 
## Reports Processed
 
| Report | Output file |
| --- | --- |
| Sales Register | `sales_register.csv` |
| Product-wise Sales | `productwisesales.csv` |
| Sales Return Register | `sales_return_register.csv` |
| Sales Return Detail | `salesreturndetail.csv` |
| Product-wise Purchase | `product_wise_purchase.csv` |
| Collection Summary | `collection_summary.csv` |
| Date-wise Collection Summary | `date_wise_collection_summary.csv` |
| Pending Bill | `pending_bill.csv` |
| Day Book Report | `day_book_report.csv` |
 
## Workflow
 
```
assets/*.xlsx ──► data_preparation.ipynb ──► output/*.csv ──► data_clean.ipynb ──► clean, typed DataFrames
 (raw reports)    load · fix headings ·       (first-pass       select columns · remove
                  rename columns · export      cleaned CSVs)    tail nulls · fix dtypes
```
 
### Notebook 1: `data_preparation.ipynb`
- Scans `assets/` and loads all Excel files into a single namespace of DataFrames.
- Inspects structure (`info()`, `head()`) of each report.
- Cleans heading rows and standardises column names.
- Exports each cleaned report to `output/` as CSV.
 
### Notebook 2: `data_clean.ipynb`
- Loads the CSVs from `output/`.
- **Selects required columns** per report from `store.required_cols`.
- **Removes trailing null rows** (e.g. blank lines or footers after the last bill) using `store.key_cols_for_rem_tail_na`, such as `Bill No`.
- **Fixes data types** using `store.col_data_type_fix`:
  - ID columns (e.g. receipt/bill numbers) → clean `string`
  - Date columns → `datetime64` (day-first, mixed formats, invalid values coerced)
  - Numeric/ageing columns → integers (missing values filled with 0)
 
## Key Features
 
- **Fully reusable:** drop new exports into `assets/` and re-run.
- **Config-driven:** column selection, key columns and data types are defined per report in `store.py`.
- **Batch processing:** all 9 reports are handled in a single loop.
- **Safe type conversion:** `errors='coerce'` prevents bad values from breaking the run.
- **Replaces manual Excel work:** removes repetitive, error-prone cleaning steps.
 
## Tech Stack
 
- **Python 3.12**
- **pandas**, **NumPy**
- **openpyxl** (reading `.xlsx`)
- **Jupyter Notebook**
- **pathlib** for file handling
 
## Getting Started
 
### Requirements
 
```bash
pip install pandas numpy openpyxl jupyter
```
 
### Run
 
1. Place the raw Excel reports in the `assets/` folder.
2. Run `data_preparation.ipynb` top to bottom. This creates the cleaned CSVs in `output/`.
3. Run `data_clean.ipynb` top to bottom to select columns, remove tail nulls and fix data types.
 
> The raw reports contain business data and are not intended to be shared publicly. Consider adding `assets/` and `output/` to `.gitignore`, or replacing them with anonymised sample files.
 
## Possible Next Steps
 
- Save the final typed DataFrames back to `output/` (e.g. `output/clean/`) or load them into a database.
- Merge the reports into one model (sales, returns, collections, pending bills by customer/salesman/product).
- Build analyses and dashboards: monthly sales trend, outstanding/ageing analysis, collection efficiency, return rates, product-wise performance.
- Package the notebooks into a single `main.py` script for scheduled, hands-free runs.
 