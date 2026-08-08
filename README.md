# Supply Chain Analytics: Inventory Risk, Supplier Reliability & Cost Analysis

## Problem
This project analyzes a 100-SKU supply chain dataset (Fashion & Beauty startup, makeup 
products) to identify inventory risk, supplier reliability, cost drivers, and reorder 
point requirements across product categories.

## Business Questions
1. Which products have the highest stockout risk vs. overstock risk?
2. Which suppliers have the most reliable lead times and lowest defect rates?
3. Where is the biggest cost leakage - manufacturing, shipping, or defects?
4. What would an appropriate reorder point and safety stock look like for the 
   highest-velocity products?

## Approach
Normalized a single flat dataset into a 3-table SQLite schema (products, suppliers, 
shipments) joined on SKU. Used SQL queries for supplier and cost analysis, pandas for 
risk flagging and feature engineering, and built a reorder-point/safety-stock model 
exported to a live-formula Excel workbook with conditional-formatting alerts.

## Key Findings

### 1. Stockout risk is widespread, especially in skincare
Skincare shows the highest stockout rate (28 of 40 SKUs, 70%), followed by haircare 
(56%) and cosmetics (58%). Overstock risk is minimal across all categories (only 3 
SKUs total).
![Stock vs Sold](reports/figures/stock_vs_sold.png)

### 2. Supplier 1 is the most reliable; Supplier 5 shows a quality-speed tradeoff
Supplier 1 has the lowest defect rate (1.80) while handling the most SKUs (27). 
Supplier 5 has the shortest lead time (14.7 days) but the highest defect rate (2.67).
![Supplier Defect Rate](reports/figures/supplier_defect_rate.png)

### 3. Skincare carries the highest cost despite similar shipping costs
Skincare's total cost per unit ($555.73) is the highest of all categories, while 
shipping costs are similar across categories ($4.91-$6.06) - pointing to manufacturing, 
not logistics, as the driver. Notably, skincare is also the category with the highest 
stockout rate.
![Cost by Type](reports/figures/cost_by_type.png)

### 4. Most high-velocity products are already understocked
The majority of the top 20 highest-selling SKUs fall below their calculated reorder 
point in the safety-stock model, flagged "REORDER NOW" in the Excel deliverable.
![Reorder Alert Screenshot](reports/figures/reorder_alert_screenshot.png)

## Power BI Dashboard
An interactive dashboard was built to summarize the key findings for a non-technical 
stakeholder view — includes KPI cards, a supplier scorecard, stock-vs-reorder-point 
analysis, cost breakdown, and an overstock risk donut chart, with a category slicer 
for filtering.

![Power BI Dashboard](reports/figures/powerbi_dashboard.png)

## Data Limitations
- No date/time column - sales figures are treated as a fixed period (30 days assumed); 
  reorder point figures are illustrative of the method, not verified real-world numbers
- Two lead-time columns (`Lead times`, `Lead time`) were not defined in the source 
  documentation; interpreted based on standard supply chain terminology and stated as 
  an assumption, not a confirmed fact
- Customer demographics is 31% "Unknown"

## Tools
Python (pandas, seaborn, matplotlib, scipy, sqlite3), SQLite, Excel, Power BI

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```
Data: [Supply Chain Analysis Dataset](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)