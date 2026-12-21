# Global Superstore Sales Analysis

A Week 1 project completed as part of the **SkillNexis Data Science with Python Internship**.

## Project Overview

This project explores the Global Superstore dataset to understand sales performance. It includes data cleaning, summary calculations, and charts using Excel and Python.

## Tasks Completed

- Checked and removed duplicate records.
- Handled missing values in the Postal Code column.
- Summarized sales by region and category.
- Calculated the mean, median, and mode of sales.
- Highlighted the top 10 sales values.
- Created charts for category-wise revenue and yearly sales trends.
- Prepared a sales dashboard.

## Tools Used

- Microsoft Excel
- Python
- Pandas
- OpenPyXL

## Project Files

| File | Description |
|---|---|
| `Global_Superstore_Week1_Analysis.xlsx` | Cleaned data, summaries, formulas, charts, and dashboard |
| `analysis.py` | Python script used to prepare the analysis workbook |
| `global_superstore_2016.xlsx` | Original dataset |

## Run the Python Script

Install the required packages:

```bash
pip install pandas openpyxl
```

Run the script:

```bash
python analysis.py
```

## Dataset Notes

- The dataset contains 51,290 order records.
- No exact duplicate rows were found.
- Missing Postal Code values were labelled `Not provided`.
- The dataset contains a `Segment` column rather than a `Department` column, so the project uses segment-wise sales analysis.

---

**Internship:** SkillNexis – Data Science with Python  
**Assessment:** Week 1 – Excel & Data Fundamentals
