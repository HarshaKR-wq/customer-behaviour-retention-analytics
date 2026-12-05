# Customer Behaviour & Retention Analytics

## 1. Project Overview

This project analyzes the UCI Online Retail II dataset to understand customer purchasing behaviour, retention patterns, and revenue contribution.

Using Python, statistical analysis, RFM customer segmentation, cohort analysis, and Power BI, the project transforms retail transaction data into actionable business insights.

**Objective:** Identify valuable customers, understand repeat purchasing behaviour, evaluate customer retention, and uncover opportunities to improve customer engagement.

## 2. Business Objectives

- Identify high-value customers using RFM analysis.
- Understand customer purchasing frequency and repeat purchase behaviour.
- Analyze customer retention using cohort analysis.
- Evaluate sales performance and revenue contribution.
- Examine product purchasing patterns and product returns.
- Develop insights that can support customer retention strategies.

## 3. Dataset

**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository  
**Period:** December 2009 – December 2011  
**Original records:** 1,067,371 transactions

The dataset contains retail transaction information, including:

- Invoice number
- Stock code
- Product description
- Quantity
- Invoice date
- Unit price
- Customer ID
- Country

After removing records with missing customer IDs and duplicate transactions, the final cleaned dataset contained **797,885 rows and 9 columns**.

Revenue was calculated as:

`Revenue = Quantity × Price`

Returns and cancellation-related transactions were retained for analysis.

**Dataset link:** [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas & NumPy | Data manipulation and calculations |
| Matplotlib & Seaborn | Data visualization |
| Jupyter Notebook | Exploratory analysis and documentation |
| Power BI | Interactive dashboard development |
| SQL | Database and query practice |

## 5. Project Workflow

1. Data Understanding
2. Data Cleaning and Preparation
3. Exploratory Data Analysis
4. Customer Purchasing Behaviour Analysis
5. Cohort Retention Analysis
6. Product and Return Analysis
7. RFM Customer Segmentation
8. Power BI Dashboard Development

## 6. Key Findings

### Customer Behaviour

- **5,881** customers made positive-quantity purchases.
- **4,255** customers were repeat purchasers.
- Repeat customers represented **72.35%** of purchasing customers.
- **1,626** customers made only one purchase.

### Revenue Analysis

| Metric | Value |
|---|---:|
| Gross Sales Revenue | £17.37 million |
| Returns Value | £1.08 million |
| Net Revenue | £16.29 million |

### RFM Customer Segmentation

Customers were segmented using Recency, Frequency, and Monetary (RFM) analysis.

| Customer Segment | Customer Count |
|---|---:|
| Potential Loyalists | 2,826 |
| Champions | 1,317 |
| At Risk | 1,265 |
| Others | 314 |
| Loyal Customers | 159 |

**Key Insight:** At Risk customers contributed approximately **60.64% of historical revenue**, making customer re-engagement an important business opportunity.

### Return Analysis

- Quantity return rate: **4.49%**
- Return value: **£1.08 million**
- Return rate by value: **6.24%**

### Cohort Retention

Cohort analysis was used to track customer retention over successive months based on each customer's first purchase month.

## 7. Power BI Dashboard

The interactive Power BI dashboard contains three pages.

### Overview Dashboard

![Overview Dashboard](./images/Overview%20Dashboard.png)

Provides an overview of revenue performance, invoices, customer metrics, monthly revenue trends, and customer segment contribution.

### Customer Analysis Dashboard

![Customer Analysis Dashboard](./images/Customer%20Analysis%20Dashboard.png)

Explores customer purchasing frequency, customer segment distribution, and revenue contribution across customer segments.

### Retention Analysis Dashboard

![Retention Analysis Dashboard](./images/Retention%20Analysis%20Dashboard.png)

Presents repeat purchase metrics and a cohort retention heatmap to understand customer retention over time.

## 8. Project Structure

```text
customer-behaviour-retention-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   └── 04_customer_segmentation.ipynb
│
├── src/
├── sql/
├── dashboard/
│   └── Customer_Behaviour_Retention_Analytics.pbix
│
├── reports/
├── images/
│   ├── overview_dashboard.png
│   ├── customer_analysis_dashboard.png
│   └── retention_analysis_dashboard.png
│
├── .gitignore
└── README.md
```

## 9. How to Run the Project

1. Clone this repository.
2. Download the Online Retail II dataset from the UCI Machine Learning Repository.
3. Place the downloaded Excel file inside `data/raw/`.
4. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

5. Open the notebooks in Jupyter Notebook.
6. Run the notebooks in numerical order.
7. Open the Power BI file inside the `dashboard/` folder.

**Note:** Raw and processed datasets are excluded from GitHub. Download the original dataset and run the notebooks to reproduce the analysis.

## 10. Conclusion

This project demonstrates how retail transaction data can be used to understand customer behaviour, identify valuable customer segments, and evaluate retention patterns.

The analysis provides insights that can help businesses make informed decisions about customer engagement, retention strategies, and revenue growth.