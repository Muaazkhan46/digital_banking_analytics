# Digital Banking Analytics Dashboard

## 📊 Project Overview

This project analyzes digital banking transaction data using **Microsoft Power BI** to understand transaction performance, customer behavior, geographic patterns, and key banking metrics.

The project follows a complete business intelligence workflow:

**Raw Transaction Data → Data Preparation → Data Modeling → DAX Measures → Visualization → Business Insights**

The final output is an interactive Power BI dashboard designed to provide a concise overview of banking transaction activity.

## 🎯 Business Objective

The objective of this project is to answer important business questions such as:

- How many transactions were processed?
- What is the total transaction value?
- What is the average transaction amount?
- Which locations generate the highest transaction value?
- Which locations have the highest transaction volume?
- How does transaction activity change over time?
- How does average account balance vary by gender?
- Which customers contribute the highest transaction value?

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and visualization
- **DAX** – Measures and business calculations
- **Power Query** – Data preparation and transformation
- **CSV** – Source transaction data
- **Data Modeling** – Date dimension and relationships

## 📁 Project Files

| File | Description |
|---|---|
| `bank_transactions.csv` | Source banking transaction dataset |
| `Bank_Transaction_analysis.pbix` | Power BI dashboard, data model, measures and visualizations |
| `Banking_Transaction_dashboard.png` | Final dashboard screenshot |
| `README.md` | Project documentation |

## 📌 Key KPIs

The dashboard includes:

- **Total Transactions**
- **Total Transaction Amount**
- **Average Transaction Amount**
- **Average Account Balance**
- **Total Customers**

These KPIs provide a quick overview of transaction activity and customer financial behavior.

## 📈 Dashboard Visualizations

### 1. Monthly Transaction Value Trend
A line chart shows how total transaction value changes across the available months.

### 2. Monthly Transaction Volume
A line chart tracks transaction count across the available months.

### 3. Transaction Value by Location
A horizontal bar chart compares transaction value across customer locations.

### 4. Transaction Volume by Location
A horizontal bar chart compares the number of transactions across locations.

### 5. Transaction by Gender
A donut chart shows the distribution of transaction value across customer gender categories.

### 6. Average Account Balance by Gender
A column chart compares average account balance across gender categories.

### 7. Top 10 Customers by Transaction Value
A bar chart identifies customers contributing the highest transaction value.

## 🧮 Data Modeling

A dedicated **DateTable** was created to support time-based analysis.

The DateTable contains:

- Date
- Month Name
- Month Number
- Quarter
- Year
- Month Year

A relationship was created between:

`DateTable[Date] → bank_transactions[TransactionDate]`

The relationship uses a **one-to-many (1:*)** structure, allowing one date in the DateTable to relate to multiple transaction records.

This enables reliable monthly, quarterly and yearly analysis.

## 🔢 DAX Measures

The dashboard uses measures for important business metrics, including:

- Total Transactions
- Total Transaction Amount
- Average Transaction Amount
- Average Account Balance
- Total Customers

These measures allow KPI cards and visualizations to respond dynamically to filters.

## 🎛️ Interactive Filters

The dashboard includes interactive filtering for:

- **Month Year**
- **Customer Location**
- **Customer Gender**

Users can select specific values to analyze different segments of the transaction data.

## 💡 Business Insights

The dashboard can be used to identify:

1. Locations with the highest transaction value.
2. Locations with the highest transaction volume.
3. Monthly changes in transaction value and transaction frequency.
4. High-value customers contributing significantly to transaction value.
5. Differences in average account balance across gender segments.
6. The difference between transaction volume and transaction value across locations.

These insights can support customer segmentation, geographic targeting and transaction-performance monitoring.

## 📷 Dashboard Preview

The final Power BI dashboard:

![Digital Banking Analytics Dashboard](Banking_Transaction_dashboard.png)

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Bank_Transaction_analysis.pbix` using **Power BI Desktop**.
3. Ensure `bank_transactions.csv` is available.
4. If Power BI asks for the source location, update the CSV file path.
5. Refresh the dataset.
6. Use the dashboard filters to explore the transaction data.

## 🎓 Skills Demonstrated

**Data Analysis · Power BI · DAX · Power Query · Data Modeling · Data Visualization · Business Intelligence**

## 👨‍💻 Project Type

**Business Intelligence / Data Analytics Project**

This project demonstrates an end-to-end approach to converting raw transaction data into an interactive business dashboard.

## 📊 Key Business Insights

- Mumbai has the highest transaction value among the major locations analyzed.
- New Delhi and Bangalore are the next significant contributors to transaction value.
- Transaction value and transaction volume show a declining trend from August to October 2016.
- Male customers have the highest average account balance among the available gender categories.
- The Top 10 Customers analysis shows that a relatively small group of customers contributes a significant portion of transaction value.

## 🛠️ Skills & Tools

- Power BI
- DAX
- Power Query
- Data Cleaning & Transformation
- Data Modeling
- Data Visualization
- Business Intelligence
- KPI Development
- Exploratory Data Analysis
- Business Insights & Reporting