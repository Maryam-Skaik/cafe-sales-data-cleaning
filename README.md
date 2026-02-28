# ☕ Cafe Sales Data Cleaning Project

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-brightgreen)
![Status](https://img.shields.io/badge/Project-Completed-success)
![License](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey)

---

## 📌 Project Overview

This project focuses on cleaning a real-world styled "dirty" dataset using **Pandas**.  
The dataset contains 10,000 synthetic cafe transactions intentionally filled with:

- Missing values  
- Invalid entries (e.g., `"ERROR"`, `"UNKNOWN"`)  
- Inconsistent formatting  
- Incorrect data types  

The objective was to transform the dataset into a **fully clean, analysis-ready dataset** using structured data cleaning techniques.

---

## 📂 Dataset Information

**Dataset Name:** Dirty Cafe Sales Dataset  
**Source:** Kaggle  
**Rows:** 10,000  
**Columns:** 8  
**License:** CC BY-SA 4.0  

> Original dataset is publicly available on Kaggle under the CC BY-SA 4.0 license.

---

## 🧾 Columns Description

| Column Name        | Description |
|-------------------|------------|
| Transaction ID    | Unique identifier for each transaction |
| Item              | Purchased item name |
| Quantity          | Number of items purchased |
| Price Per Unit    | Price of a single unit |
| Total Spent       | Quantity × Price Per Unit |
| Payment Method    | Cash / Credit Card / Digital Wallet |
| Location          | In-Store / Takeaway |
| Transaction Date  | Date of purchase |

---

## ⚠️ Data Issues Identified

- Missing values in both numeric and categorical columns  
- Invalid entries (`"ERROR"`, `"UNKNOWN"`, empty strings)  
- Incorrect data types (numbers stored as text)  
- Inconsistent date formatting  
- Derived column (`Total Spent`) not always reliable  

---

## 🧹 Data Cleaning Process

### 1️⃣ Numeric Columns (`Quantity`, `Price Per Unit`, `Total Spent`)

- Replaced invalid values with `NaN`
- Converted to numeric using `pd.to_numeric(errors='coerce')`
- Filled missing values using **mean**
- Recalculated `Total Spent = Quantity × Price Per Unit`

---

### 2️⃣ Categorical Columns (`Item`, `Payment Method`, `Location`)

- Replaced invalid entries with `NaN`
- Filled missing values using **mode**
- Trimmed whitespace and standardized formatting

---

### 3️⃣ Date Column (`Transaction Date`)

- Converted to datetime using `pd.to_datetime(errors='coerce')`
- Filled missing values with most frequent valid date
- Ensured consistent date format

---

### 4️⃣ Data Validation

- Verified no remaining missing values
- Checked for duplicates
- Confirmed correct data types
- Performed sanity checks on numeric ranges

---

## ✅ Final Result

✔ 10,000 clean records  <br>
✔ No missing values  <br>
✔ Consistent formatting  
✔ Correct data types  <br>
✔ Dataset ready for EDA or Machine Learning  <br>

---

## 📊 Skills Demonstrated

- Data Cleaning with Pandas  
- Handling Missing & Invalid Values  
- Type Conversion  
- Data Validation & Consistency Checks  
- Reproducible Workflow Documentation  

---

## 📁 Repository Structure

```code
cafe-sales-data-cleaning/
│
├── data_cleaning_notebook.ipynb
├── cafe_sales_cleaned.csv
└── README.md
```

---

## 📜 License

This project follows the same license as the original dataset:

**Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)**

You are free to use, adapt, and share with proper attribution.

---

## ⭐ Author

**Maryam Skaik 🍁**