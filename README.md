# Retail and Warehouse Sales – Data Cleaning & Feature Preparation in Python

## 01. Analytical Objectives

The goal of this project is to clean a 30,000-row retail and warehouse sales dataset in Python and prepare useful columns so the data is neat, consistent, and easy to work with later.

*(Out of scope: Answering business questions, checking sales trends, building prediction models, or creating visual dashboards are not part of this project. It focuses only on getting the data cleaned and ready.)*

## 02. Project Overview

This project requires cleaning raw retail and warehouse sales data in a Jupyter notebook and saves a cleaner version as a CSV file.

The work covers basic data cleaning and preparation:

* Checking what the rows, columns, and values look like

* Marking and filling in missing information

* Making column names neat and consistent

* Adding short month names from month numbers

* Pulling product names and sizes out of full item descriptions

* Marking negative numbers so they stand out

## 03. Project Objectives

This project only answers simple data-cleaning questions rather than business questions:

1. Which columns have missing values, and how many rows are missing them?

2. How can missing values be filled while still remembering which rows were originally blank?

3. How can column names be made uniform and month numbers shown as short month names?

4. How can item descriptions be split into cleaner item names and package sizes?

5. Where do negative numbers appear in sales, transfers, and warehouse numbers, and how can we flag them?

*(Questions like which products make the most money or which months perform best are out of scope for this cleaning project.)*

## 04. Data Profile

| Dataset | Rows | Original Columns | Cleaned Columns | Description | 
| ----- | ----- | ----- | ----- | ----- | 
| `Retail and wherehouse Sale.csv` | 30,000 | 9 | 17 | Sales, transfer, and warehouse records across suppliers and items for 2020 | 

* **Year & Months Covered:** 2020 data across months 1, 3, 7, and 9

* **Suppliers:** 290 named suppliers (plus a group for unknown suppliers where the name was missing)

* **Items:** Over 15,000 item codes and descriptions across 8 item types

## 05. Data Dictionary

## `Retail and wherehouse Sale.csv` (Raw Dataset — Before Cleaning)

| Column Name | Data Type | Missing Values | Unique Values | Description & Observed Range / Examples |
| :--- | :--- | :--- | :--- | :--- |
| `YEAR` | Integer (`int64`) | 0 | 1 | Year of the sales record (`2020`). |
| `MONTH` | Integer (`int64`) | 0 | 4 | Month number of the sales record (`1` to `9`). |
| `SUPPLIER` | Text (`object`) | 33 | 290 | Name of the supplier or distributor (e.g., `REPUBLIC NATIONAL DISTRIBUTING CO`, `PWSWN INC`, `RELIABLE CHURCHILL LLLP`). |
| `ITEM CODE` | Text (`object`) | 0 | 15,668 | Item identifier code (e.g., `100009`, `100024`, `1001`). |
| `ITEM DESCRIPTION` | Text (`object`) | 0 | 15,732 | Item label often combining product name and size/unit (e.g., `BOOTLEG RED - 750ML`, `S SMITH ORGANIC PEAR CIDER - 18.7OZ`). |
| `ITEM TYPE` | Text (`object`) | 0 | 8 | Item category or classification (e.g., `WINE`, `BEER`, `LIQUOR`). |
| `RETAIL SALES` | Decimal (`float64`) | 1 | 3,657 | Recorded retail sales value (`-0.42` to `2739.0`). |
| `RETAIL TRANSFERS` | Decimal (`float64`) | 0 | 542 | Recorded retail transfer value (`-6.0` to `1507.0`). |
| `WAREHOUSE SALES` | Decimal (`float64`) | 0 | 1,032 | Recorded warehouse sales value (`-3999.0` to `18317.0`). |

### `Retail_Warehouse_Sales_Cleaned.csv`

| Column | Description | 
| ----- | ----- | 
| `year` | Year of the record (`2020`) | 
| `month` | Month number of the record | 
| `month_name` | Short month name (such as `Jan`, `Mar`, `Jul`, `Sep`) | 
| `supplier` | Name of the supplier, with blanks filled as `"Unknown Supplier"` | 
| `item_code` | Code used to identify the item | 
| `item_description` | Original full text describing the item | 
| `item_name` | Item name separated from the size when a size was found | 
| `package_size` | Size or volume pulled from the item description when available | 
| `item_type` | Category of the item (such as wine, beer, liquor, supplies, or non-alcohol) | 
| `retail_sales` | Retail sales numbers with the single missing value set to `0` | 
| `retail_transfers` | Items moved to retail stores | 
| `warehouse_sales` | Items sold or moved from the warehouse | 
| `supplier_missing_flag` | Shows whether the supplier name was originally missing | 
| `retail_sales_missing_flag` | Shows whether the retail sales number was originally missing | 
| `retail_sales (-ve)` | Marks rows where retail sales has a negative number | 
| `retail_transfers (-ve)` | Marks rows where retail transfers has a negative number | 
| `warehouse_sales (-ve)` | Marks rows where warehouse sales has a negative number | 

## 06. Issue Log

| Issue | Column Name | Records Affected | Action Taken | 
| ----- | ----- | ----- | ----- | 
| Missing supplier names | `SUPPLIER` | 33 | Added a flag to remember the missing rows and filled them with `"Unknown Supplier"` | 
| Missing retail sales value | `RETAIL SALES` | 1 | Added a flag to remember the missing row and filled it with `0` | 
| Mixed column name styles | All 9 original columns | 30,000 | Changed all column names to a clean, uniform format | 
| Size mixed inside item text | `item_description` | 30,000 | Separated size details and item names where a matching pattern existed | 
| Negative numbers in sales/transfer fields | `retail_sales`, `retail_transfers`, `warehouse_sales` | Several rows | Kept the original numbers and added flags to mark negative values | 

## 07. Tools Used

| Tool | Purpose | 
| ----- | ----- | 
| **Python** | Loading, checking, cleaning, and organizing the dataset | 
| **Jupyter Notebook** | Writing and running the cleaning steps in order | 

## 08. Data Preparation and Data Cleaning Steps

1. Loaded the raw file and checked its rows, columns, data types, summary numbers, and blank spots.

2. Created flags for missing supplier and retail sales entries so blank spots are not forgotten, then filled those blanks.

3. Made all column names look consistent and added a column with short month names.

4. Checked item descriptions for hyphens, pulled out package sizes where they appeared, and created a cleaner item name column.

5. Added flags to spot negative numbers in retail sales, retail transfers, and warehouse sales.

6. Saved the finished table with all 17 columns into a new CSV file.

## 09. Key Metrics

| Key Metric | Result | 
| ----- | ----- | 
| Total Rows | 30,000 | 
| Columns Before / After | 9 before / 17 after | 
| Missing Values Filled | 33 supplier names, 1 retail sales entry | 
| Item Descriptions With Hyphens | 26,211 with a hyphen, 3,789 without | 
| Lowest Values Seen | `-0.42` (retail sales), `-6.00` (retail transfers), `-3999.00` (warehouse sales) | 
| Highest Values Seen | `2739.00` (retail sales), `1507.00` (retail transfers), `18317.00` (warehouse sales) | 

## 10. Data Cleaning Methodology

* **Keep Track of Changes:** Instead of quietly deleting rows or hiding unusual values, extra columns are added so anyone using the data can see what was adjusted.

* **Consistent Steps:** The same cleaning rules are applied from top to bottom so the file can be cleaned the same way again anytime.

## 11. Methods used

* Checking missing values, data types, and summary counts across the table

* Filling blanks while keeping separate indicator columns

* Formatting text, dates, and column labels consistently

* Splitting text patterns into separate columns and marking negative values

## 12. Key Findings

* Only a small number of rows had missing values—33 in supplier names and 1 in retail sales.

* Item descriptions do not all follow the exact same format, so some rows do not have a separate package size.

* Negative numbers show up in retail sales, retail transfers, and warehouse sales, especially in warehouse sales, so flag columns help spot them quickly.

## 13. Recommendations

* Keep the extra flag columns when using the dataset so filled-in values and negative numbers are easy to spot.
