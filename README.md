# Real-World Financial Data Cleaning & Risk Assessment (Excel)

## 📌 Project Overview
This project focuses on resolving critical data quality issues in a raw, real-world loan dataset from a peer-to-peer lending platform. The objective was to transform structured but "dirty" transaction exports into an automated, boardroom-ready financial risk summary.

## 🛠️ Skills & Functions Demonstrated
* **Data Structuring:** Delimited parsing via Text-to-Columns.
* **Data Quality Frameworks:** Text normalization utilizing `TRIM()` and `PROPER()`.
* **Data Standardization:** Pattern recognition and restructuring via Flash Fill.
* **Financial Modeling:** Aggregated capital exposure calculation via `$SUMIF()`.
* **Data Visualization:** Conditional formatting for automated risk identification.

## 📉 The Business Challenge
Raw data extracts often suffer from systemic formatting errors. In this dataset, three core issues prevented accurate financial analysis:
1. Data was trapped in single-row text strings due to semicolon delimiters.
2. Inconsistent date formats broke standard timeline analysis.
3. Messy customer names (irregular spacing and capitalization) corrupted database sorting.

## 💡 The Solution & Business Impact
By applying data analytics logic, the dataset was fully standardized:
* **Before:** A unreadable, broken spreadsheet.
* **After:** A streamlined master tracker that isolates accounts by status, allowing stakeholders to immediately calculate total outstanding capital exposure and identify high-risk assets (`Late` / `Charged Off`) instantly.

---
*Note: The completed workbook `LendingClub_Data_Cleaning_Project.xlsx` is available in this repository for review.*
