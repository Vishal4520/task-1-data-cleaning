# 📊 Task 1 – Data Cleaning and Preprocessing

## 📁 Dataset: Customer Personality Analysis

This task involved cleaning and preprocessing a real-world dataset using Microsoft Excel. The raw data contained issues like missing values, duplicate records, inconsistent text formats, and unstructured columns, which are common problems in real-world datasets. The objective was to clean the data and make it ready for analysis or modeling.

---

## 🧹 Steps Taken:

### 1. ✅ **Loaded Raw Data**
- The `.csv` file was imported into Excel.
- Text-to-Columns was used to fix any delimiter issues where all values appeared in one column.

---

### 2. 🧾 **Checked and Handled Missing Values**
- Used Excel filters to identify blank cells in important columns (e.g., `Income`, `Dt_Customer`).
- For numeric columns like `Income`, missing values were filled with the **mean (average)** value calculated using the `=AVERAGE()` function.
- For categorical columns, missing values were filled using the most frequent value where appropriate.

---

### 3. 🔁 **Removed Duplicate Records**
- Applied Excel's **Remove Duplicates** feature to eliminate any fully duplicated rows based on all columns.

---

### 4. ✍️ **Standardized Categorical Text Values**
- Focused on columns like `marital_status`, which had inconsistent labels like `alone`, `absurd`, `together`, `yolo`.
- Cleaned and grouped similar values:
  - `alone` and `single` → `single`
  - `together` → `married`
  - Invalid values like `yolo` and `absurd` were replaced with `"unknown"` or removed.

---

### 5. 📅 **Standardized Date Formats**
- The `Dt_Customer` column was formatted to `dd-mm-yyyy` format using Excel's custom date formatting.

---

### 6. 🏷️ **Renamed Column Headers**
- Column names were standardized:
  - Removed spaces and special characters
  - Converted to lowercase (e.g., `Customer ID` → `customer_id`)

---

### 7. 🔍 **Verified Data Types**
- Used Excel functions like `ISNUMBER()`, `ISTEXT()`, and `ISBLANK()` to check that:
  - `Income`, `Age`, and `Spending` columns are numeric
  - `Date` columns are in proper date format
  - Text fields are consistent

---

## 📌 Deliverables:
- ✅ `cleaned_customer_personality_analysis.xlsx`: The fully cleaned and structured dataset
  
## 🧠 Learning Outcome:
Through this task, I practiced important data cleaning techniques such as:
- Handling missing data
- Deduplication
- Text standardization
- Date formatting
- Column cleaning
- Verifying data types

These skills are essential for any data analyst role and are critical before any further data analysis or visualization work.


