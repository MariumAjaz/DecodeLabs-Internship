# Data Cleaning & Preparation — E-Commerce Orders Dataset

**Role:** Data Analyst Intern @ DecodeLabs
**Project:** 1 of 5 — Foundation Phase
**Skills:** Python, pandas, data cleaning, data validation

## 📌 Overview

This project takes a raw e-commerce orders dataset (1,200 rows, 14 columns) and transforms it into a clean, verified, analysis-ready dataset. The focus isn't on charts or models — it's on **data integrity**: catching missing values, duplicates, and inconsistent formats before any analysis happens downstream.

## 🎯 Objectives

- Identify and handle missing / null values
- Detect and remove duplicate records
- Standardize date, text, and numeric formats
- Verify numeric consistency (`TotalPrice = Quantity × UnitPrice`)
- Pass a verification gate: **0% duplicate IDs, 0% bad date formats**

## 🗂️ Project Structure

```
.
├── README.md
├── clean_data.ipynb              # Main cleaning notebook (documented, step-by-step)
├── Dataset_for_Data_Analytics.xlsx   # Raw input data
└── Dataset_Cleaned.xlsx          # Final cleaned output
```

## 🔍 Dataset

| | |
|---|---|
| Rows | 1,200 |
| Columns | 14 |
| Columns | `OrderID`, `Date`, `CustomerID`, `Product`, `Quantity`, `UnitPrice`, `ShippingAddress`, `PaymentMethod`, `OrderStatus`, `TrackingNumber`, `ItemsInCart`, `CouponCode`, `ReferralSource`, `TotalPrice` |

## 🧹 Cleaning Steps

| Step | Action | Why |
|---|---|---|
| 1 | Load & inspect the dataset | Understand shape, dtypes, and structure before making changes |
| 2 | Check for missing values | Found 309 missing values in `CouponCode` |
| 3 | Check for duplicates | 0 full-row duplicates, 0 duplicate `OrderID`s |
| 4 | Verify `TotalPrice = Quantity × UnitPrice` | Confirms pricing data is internally consistent |
| 5 | Fill missing `CouponCode` with `NoCoupon` | Blank = no coupon used, not missing data |
| 6 | Standardize `Date` to ISO 8601 (`YYYY-MM-DD`) | Removes ambiguity, industry standard format |
| 7 | Trim whitespace + Title Case on text columns | Prevents silent grouping/filtering errors |
| 8 | Round `UnitPrice` / `TotalPrice` to 2 decimals | Currency shouldn't carry more precision than cents |
| 9 | Verification gate (`assert`) | Proves 0 duplicate IDs and 0 bad dates before export |
| 10 | Export to `Dataset_Cleaned.xlsx` | Final, analysis-ready file |

## ✅ Verification Results

- **Duplicate IDs:** 0
- **Bad date formats:** 0
- **TotalPrice mismatches:** 0 (verified against `Quantity × UnitPrice`)
- **Missing values remaining:** 0

## 📝 Change Log

| Change ID | Description | Impact | Status |
|---|---|---|---|
| CR001 | Filled missing `CouponCode` values with `NoCoupon` | 309 rows updated | Resolved |
| CR002 | Standardized `Date` to ISO 8601 | 1,200 rows reformatted | Resolved |
| CR003 | Trimmed whitespace & applied Title Case to text columns | 1,200 rows normalized | Resolved |
| CR004 | Rounded `UnitPrice` / `TotalPrice` to 2 decimals | 1,200 rows rounded | Resolved |
| CR005 | Verified `TotalPrice = Quantity × UnitPrice` | 0 mismatches found | Verified |
| CR006 | Verified 0 duplicate IDs and 0 bad date formats | Full dataset | Verified |

## 🛠️ Tools Used

- Python 3.12
- pandas
- Jupyter Notebook

## ▶️ How to Run

```bash
pip install pandas openpyxl
jupyter notebook clean_data.ipynb
```

## Last updated: July 2026
