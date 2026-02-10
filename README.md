# 🛍 Retail Sales Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs an **end-to-end Exploratory Data Analysis (EDA)** on a real-world **messy retail sales dataset** containing 50,000 records.  
The objective is to clean the data, analyze sales performance, understand customer behavior, and derive **actionable business insights** using Python.

---

## 🧾 Dataset Description
- **Total Records:** 50,000  
- **Total Columns:** 14  
- **Dataset Type:** Highly messy real-world retail data  

### ⚠ Data Issues Identified
- Missing values in multiple columns  
- Duplicate order IDs  
- Inconsistent city names (e.g., "MUMBAI", "delhi ", "Bangalore")  
- Negative or invalid quantities  
- Mixed date formats and missing dates  
- Extreme price outliers  
- Incorrect or missing revenue values  

---

## 🔧 Tools & Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

---

## 🔍 Project Workflow
1. **Data Understanding**
   - Dataset shape and structure
   - Missing value analysis
   - Duplicate detection

2. **Data Cleaning & Preprocessing**
   - Handling missing values
   - Removing duplicates
   - Fixing inconsistent city names
   - Correcting date formats
   - Removing invalid quantities
   - Outlier treatment using IQR
   - Recalculating revenue

3. **Exploratory Data Analysis (EDA)**
   - Revenue analysis
   - Category and product performance
   - City and region-based analysis
   - Customer behavior analysis
   - Discount and pricing insights

4. **Visualization**
   - Monthly revenue trends
   - Top products and categories
   - Correlation heatmaps
   - Comparative charts

5. **Business Insights & Recommendations**

---

## 📊 Key Insights
- **Electronics and Fashion** are the highest revenue-generating categories
- **Weekend sales** outperform weekday sales
- **Returning customers** contribute more to overall revenue
- High discounts **do not always lead to higher revenue**
- Major data quality issues exist in **city, date, and quantity** fields

---

## 📁 Project Structure
- Retail-Sales-EDA/
- │
- ├── data/
-    ├── raw/
-    │     └── retail_sales_50k_messy.csv
-    │
-    ├── processed/
-    │     └── retail_sales_cleaned.csv
