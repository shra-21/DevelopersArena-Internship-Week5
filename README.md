# 📊 Week 5: Customer Sales Analysis

> *Developers Arena Python Internship — Advanced Data Manipulation with Pandas*

## Project Overview
Analyzes customer purchasing behavior, retention, and sales trends by merging `sales_data.csv` (100 orders) and `customer_data.csv` (500 customer profiles). The notebook performs string/datetime cleaning, multi-condition filtering, groupby aggregations, pivot tables, dashboard visualizations, and automated PDF reporting.

## Setup Instructions
```bash
cd customer-sales-analysis
pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace customer_analysis.ipynb
```
*(Or open `customer_analysis.ipynb` directly in JupyterLab / VS Code and run all cells.)*

## Code Structure
```text
customer-sales-analysis/
├── customer_analysis.ipynb   # Executed 7-day notebook pipeline
├── sales_data.csv            # 100 sales transactions (Jan–Apr 2024)
├── customer_data.csv         # 500 customer subscription & churn profiles
├── analysis_report.pdf       # 3-page executive PDF report with charts
├── requirements.txt          # pandas, matplotlib, nbformat, nbconvert, ipykernel
├── screenshots/              # Exported dashboard & heatmap visuals
│   ├── dashboard_overview.png
│   └── region_product_heatmap.png
└── README.md
```

## Technical Details
- **ID Normalization & Merging:** Transforms `CUST001`–`CUST100` to `C00001`–`C00100` using `.str.replace()` and `.str.zfill(5)` before an `inner` merge (`validate="many_to_one"`) with `customer_data.csv`.
- **Date & Feature Engineering:** Extracts `Year`, `Month_Label`, `Day`, and `Day_Name` from `Date`; creates `Order_Size`, `Tenure_Group`, and `Combined_LTV`.
- **Aggregations & Pivot Tables:** Uses `groupby().agg()` across month, product, region, and contract, plus `pd.pivot_table()` for `Region × Product`, `Contract × Product`, and `Month × Region`.
- **Reporting:** Generates a multi-page `analysis_report.pdf` via `matplotlib.backends.backend_pdf.PdfPages`.

## Visual Documentation
![Customer Sales Dashboard](screenshots/dashboard_overview.png)
![Region x Product Heatmap](screenshots/region_product_heatmap.png)

## Testing Evidence
The final validation cell in `customer_analysis.ipynb` verifies:
- Merged dataset row count (`len(merged_df) == 100`)
- Zero `Total_Sales != Quantity * Price` calculation mismatches
- Zero missing values in `merged_df`
- `analysis_report.pdf` generated and non-empty
