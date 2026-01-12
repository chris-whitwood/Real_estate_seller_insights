# Real Estate Seller Insights — Data Analytics Capstone

## Overview
This project analyzes closed residential real estate sales data to produce **seller-ready insights** around pricing expectations, time to sell, buyer behavior, and market trends.

It demonstrates an end-to-end analytics workflow suitable for **portfolio review, hiring managers, and business stakeholders**.

---

## Business Questions Addressed
- How long does it take to sell a home by ZIP code?
- Who actually brings the buyer?
- Does property condition influence sale price?
- How do close prices compare to tax assessments?
- What is a conservative pricing expectation range?
- Is the market normalizing or declining?

---

## Dataset
- **Format:** CSV  
- **Grain:** One row per closed residential sale  
- **Timeframe:** ~12 months  
- **Geography:** ZIP codes 20105, 20148, 20152  

### Core Fields
Close price, tax assessed value, ZIP code, listing & selling agents, public remarks, days on market (DOM), listing/contract/close dates.

---

## Data Quality Checks Performed
- Column-level missingness analysis
- ZIP code validation (5-digit numeric)
- Negative or implausible DOM detection
- Contract date occurring before listing date detection
- Safe numeric and date coercion (currency, dates)

Outputs:
- `data_quality_checks.txt`
- `missingness_report.csv`

---

## Feature Engineering
- **Condition Score** inferred from public listing remarks
- Condition categories:
  - Below Market Condition
  - Average Condition
  - Updated / Move-In Ready

---

## Outputs Generated
### Charts (PNG)
- Buyer source by ZIP
- Average time to sell by ZIP
- Condition vs close price
- Pricing vs tax assessment by condition
- Conservative pricing expectation range
- Monthly sales volume trend

### Tables (CSV)
- Buyer source summary
- Time-to-sell metrics
- Pricing vs assessment by condition
- Monthly trends
- Last 3 months vs last 12 months comparison

---

## How to Run the Analysis

### Requirements
Python 3.9+  
```bash
pip install pandas numpy matplotlib
```

### Command-Line Execution
```bash
python seller_insights.py --input "MASTER - Who sold it_from Jan2025-Dec2025.csv" --outdir outputs
```

Optional flags:
- `--zips 20105,20148,20152`
- `--conservative_range 106,117`

---

## Notes
- Conservative pricing intentionally under-promises.
- Data limitations are disclosed rather than hidden.
- Visuals prioritize clarity for non-technical audiences.

---

## Author
Capstone project completed as part of the **Google Data Analytics Professional Certificate**, with extended AI-assisted analysis.
