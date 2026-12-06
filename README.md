# ☕ Cafe Sales Analytics

### Data Quality Assessment | Data Cleaning | Exploratory Data Analysis | Data Visualization

A complete data analytics portfolio project using **Python, Pandas, NumPy, Matplotlib, and Jupyter Notebook** to transform messy cafe transaction data into meaningful business insights.

---

## 📌 Project Overview

The Cafe Sales Analytics project focuses on analyzing and cleaning a real-world-style dataset containing cafe sales transactions from January to December 2023.

The dataset includes missing values, invalid entries, inconsistent data types, and incomplete transaction information.

The main objective is to improve data quality, recover missing information using logical calculations, and visualize sales performance to support business decision-making.

### Project Objectives

- Identify missing, duplicated, and invalid values.
- Perform a comprehensive Data Quality Audit.
- Clean and standardize transaction data.
- Recover missing values using business logic.
- Analyze product revenue and monthly sales trends.
- Evaluate payment methods and transaction locations.
- Create professional Matplotlib visualizations.
- Generate actionable business insights.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations and missing values |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis |
| Git & GitHub | Version control and portfolio |

---

## 📊 Dataset Information

The original dataset contains 10,000 cafe sales transactions recorded during 2023.

| Metric | Value |
|---|---|
| Original Transactions | 10,000 |
| Dataset Columns | 8 |
| Unique Transaction IDs | 10,000 |
| Duplicate Rows | 0 |
| Cleaned Transactions | 9,974 |
| Removed Transactions | 26 |
| Data Retention Rate | 99.74% |

### Dataset Columns

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Item | Product purchased |
| Quantity | Number of units purchased |
| Price Per Unit | Price of each product |
| Total Spent | Total transaction amount |
| Payment Method | Cash, Credit Card, or Digital Wallet |
| Location | In-store or Takeaway |
| Transaction Date | Date of transaction |

---

## 📂 Project Structure

```text
cafe-sales-analytics/
│
├── data/
│   ├── raw/
│   │   └── dirty_cafe_sales.csv
│   └── clean/
│       └── clean_cafe_sales.csv
│
├── notebooks/
│   ├── 01_audit.ipynb
│   ├── 02_cleaning.ipynb
│   └── 03_charts.ipynb
│
├── images/
│   ├── 01_quality_before_after.png
│   ├── 02_item_revenue.png
│   ├── 03_monthly_trend.png
│   └── 04_payment_location.png
│
├── .gitignore
└── README.md
```

---

## 🔍 1. Data Quality Audit

**Notebook:** `notebooks/01_audit.ipynb`

The first stage focuses on understanding the dataset and identifying data quality problems.

### Tasks Performed

- Inspected dataset dimensions using `df.shape`.
- Examined data types using `df.info()`.
- Checked duplicate rows and transaction ID uniqueness.
- Analyzed categorical values using `value_counts()`.
- Identified invalid numerical and date values.
- Detected hidden errors such as `UNKNOWN` and `ERROR`.
- Created a Data Quality Audit table.

### Data Quality Findings

| Column | Missing / Invalid Values |
|---|---:|
| Item | 969 |
| Quantity | 479 |
| Price Per Unit | 533 |
| Total Spent | 502 |
| Payment Method | 3,178 |
| Location | 3,961 |
| Transaction Date | 460 |

These figures include missing values and invalid placeholders after conversion.

### Data Quality Visualization

![Data Quality Before and After](images/01_quality_before_after.png)

The comparison highlights the improvement in data quality after cleaning. Unknown transaction dates remain missing rather than being replaced with estimated values.

---

## 🧹 2. Data Cleaning and Recovery

**Notebook:** `notebooks/02_cleaning.ipynb`

The second stage focuses on cleaning the dataset while preserving as much reliable information as possible.

### Cleaning Process

**Step 1 — Handle Invalid Values**

Replaced `UNKNOWN` and `ERROR` with `NaN`, converted numerical columns to appropriate data types, and standardized transaction dates.

**Step 2 — Recover Missing Product Prices**

Recovered missing prices using known product information.

**Step 3 — Mathematical Recovery**

Used the relationship:

`Total Spent = Quantity × Price Per Unit`

This allowed missing quantities, prices, and transaction totals to be calculated when sufficient information was available.

**Step 4 — Recover Product Names**

Recovered missing product names only when their prices uniquely identified them:

- Cookie — $1.00
- Tea — $1.50
- Coffee — $2.00
- Salad — $5.00

Products sharing the same price were not guessed.

**Step 5 — Handle Remaining Missing Values**

- Replaced missing categorical values with `Unknown`.
- Preserved missing transaction dates.
- Removed transactions with incomplete financial information.
- Converted Quantity to integer format.

### Cleaning Results

| Metric | Result |
|---|---:|
| Original Rows | 10,000 |
| Removed Rows | 26 |
| Final Rows | 9,974 |
| Rows Retained | 99.74% |
| Rows Removed | 0.26% |

The cleaned dataset is available at:

`data/clean/clean_cafe_sales.csv`

---

## 📈 3. Exploratory Data Analysis and Visualization

**Notebook:** `notebooks/03_charts.ipynb`

Four Matplotlib visualizations were developed to understand sales performance and data quality.

### 3.1. Data Quality — Before vs After

![Data Quality](images/01_quality_before_after.png)

**Insight:** Data cleaning reduced missing and invalid values in financial fields. Unknown categories were retained explicitly to prevent misleading business conclusions.

### 3.2. Product Revenue Analysis

![Product Revenue](images/02_item_revenue.png)

Products were ranked by total revenue, with the three highest-revenue products highlighted.

**Top 3 Products by Revenue**

| Rank | Product | Revenue |
|---|---|---:|
| 1 | Salad | $19,095 |
| 2 | Sandwich | $13,716 |
| 3 | Smoothie | $13,344 |

**Business Insight:** Salad generated the highest revenue. These leading products should receive particular attention in inventory planning and sales performance monitoring.

### 3.3. Monthly Sales Trend — 2023

![Monthly Sales Trend](images/03_monthly_trend.png)

Monthly revenue was analyzed using a line chart with markers and month-over-month percentage changes.

**Business Insight:** Monthly sales trends help identify revenue fluctuations and support better decisions about staffing, inventory, and promotional activities.

Transactions with missing dates were excluded from monthly grouping rather than assigned artificial dates.

### 3.4. Payment Method and Location Analysis

![Payment Method and Location](images/04_payment_location.png)

Revenue was grouped by payment method and transaction location.

**Data Completeness Findings**

| Field | Unknown Transactions |
|---|---:|
| Payment Method | 31.76% |
| Location | 39.62% |

**Business Insight:** A significant proportion of transactions lack payment method or location information. This limits the reliability of sales channel analysis.

Making these fields mandatory in the Point of Sale (POS) system could substantially improve future reporting accuracy.

---

## 💡 Key Business Insights

### 1. Product Performance

Salad generated the highest total revenue, followed by Sandwich and Smoothie.

**Recommendation:** Monitor the availability and sales performance of these products to support inventory decisions.

### 2. Data Collection Issues

Approximately 39.62% of transactions have unknown location information, while 31.76% have unknown payment methods.

**Recommendation:** Improve POS data entry validation and require complete transaction information whenever possible.

### 3. Data Quality and Reliability

Logical recovery techniques helped preserve 99.74% of the original transactions without inventing missing dates or ambiguous product names.

**Recommendation:** Implement regular data quality checks to detect missing values and invalid records before generating business reports.

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/cafe-sales-analytics.git
cd cafe-sales-analytics
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib jupyter
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Notebooks in Order

1. `notebooks/01_audit.ipynb`
2. `notebooks/02_cleaning.ipynb`
3. `notebooks/03_charts.ipynb`

The cleaning notebook generates the cleaned CSV file, and the visualization notebook generates four PNG charts.

---

## 🎯 Skills Demonstrated

- Data Quality Assessment
- Data Cleaning and Preprocessing
- Missing Value Detection
- Logical Data Recovery
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Intelligence
- Analytical Problem Solving
- Python Programming

---

## 🏁 Conclusion

The Cafe Sales Analytics project demonstrates a complete data analytics workflow, from identifying data quality problems to producing business-oriented visualizations.

By applying Pandas and NumPy for data cleaning and Matplotlib for visualization, the project transforms incomplete cafe sales records into a more reliable dataset for analysis.

The final dataset retains **9,974 of the original 10,000 transactions**, providing a strong foundation for further analysis using Python, SQL, Excel, or Power BI.

---

## 👨‍💻 Author

**Anvarbek Xolboyev**

Software Engineering Student | Aspiring Data Analyst

- GitHub: [Anvarbek05](https://github.com/Anvarbek05)
- LinkedIn: [Anvarbek Xolboyev](https://www.linkedin.com/in/anvarbek-xolboyev/)

---

*If you find this project useful, consider giving the repository a star!*