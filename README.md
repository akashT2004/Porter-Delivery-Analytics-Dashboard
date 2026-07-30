# Porter Delivery Analytics Dashboard

## Project Overview

The **Porter Delivery Analytics Dashboard** is an interactive Microsoft Excel dashboard developed to analyze food delivery operations and identify factors affecting delivery performance, customer satisfaction, and operational efficiency. The project transforms raw delivery data into meaningful business insights that help optimize delivery operations, improve workforce planning, and enhance customer experience.

The dashboard was developed using **Microsoft Excel**, **Power Query**, **Pivot Tables**, **Pivot Charts**, and **Interactive Dashboard** features.

---

# Project Highlights

- Built an interactive Delivery Analytics Dashboard in Microsoft Excel.
- Performed data cleaning and transformation using Power Query.
- Created Pivot Tables and Pivot Charts for delivery performance analysis.
- Designed interactive slicers for dynamic dashboard filtering.
- Analyzed delivery times, order trends, market performance, and restaurant categories.
- Generated actionable business insights to improve delivery efficiency and customer satisfaction.

---

# Problem Statement

Porter Delivery has experienced increasing delivery times and declining customer satisfaction as operations expanded across multiple markets. Understanding delivery performance and customer ordering behavior is essential for improving operational efficiency.

The objectives of this project are to:

- Analyze delivery performance across markets.
- Identify peak order periods.
- Evaluate delivery efficiency across restaurant categories.
- Monitor order volume trends.
- Analyze delivery partner workload.
- Support operational decision-making for improved customer experience.

---

# Tools & Technologies

- Microsoft Excel
- Power Query (ETL)
- Pivot Tables
- Pivot Charts
- Slicers
- Conditional Formatting
- Dashboard Design
- Data Visualization

---

# Dataset Source

**Dataset Name:** Porter Delivery Time Estimation Dataset

**Dataset Source:** Kaggle

**Dataset Link:**

https://www.kaggle.com/datasets/ranitsarkar01/porter-delivery-time-estimation

---

# Dataset Description

The dataset contains food delivery transaction records including delivery times, restaurant information, order details, and delivery partner availability.

| Column | Description |
|---------|-------------|
| market_id | Market identifier |
| created_at | Order placement timestamp |
| actual_delivery_time | Delivery completion timestamp |
| store_id | Unique store identifier |
| store_primary_category | Restaurant category |
| order_protocol | Order placement method |
| total_items | Total items in the order |
| subtotal | Order value |
| num_distinct_items | Number of unique items |
| min_item_price | Minimum item price |
| max_item_price | Maximum item price |
| total_onshift_partners | Available delivery partners |
| total_busy_partners | Busy delivery partners |
| total_outstanding_orders | Outstanding delivery orders |

---

# ETL Process

## Data Extraction

- Imported the dataset into Power Query.

## Data Transformation

- Removed null values.
- Removed duplicate records.
- Corrected data types.
- Standardized column names.
- Cleaned categorical values.
- Prepared the dataset for analysis.

## Feature Engineering

Created the following calculated columns:

### Delivery Minutes

Calculated delivery duration by subtracting order creation time from actual delivery time.

### Order Hour

Extracted the order hour from the timestamp.

### Day Name

Extracted the day of the week from the order timestamp.

### Delivered Within 30 Minutes

Created a conditional column:

- 1 = Delivered within 30 minutes
- 0 = Delivered after 30 minutes

---

# Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

- Total Orders
- Average Delivery Time
- Average Order Value
- Orders Delivered Within 30 Minutes
- Markets Covered

---

# Dashboard Visualizations

## 1. Order Volume by Market

**Objective**

Analyze order distribution across different markets.

---

## 2. Average Delivery Time by Store Category

**Objective**

Compare delivery performance across restaurant categories.

---

## 3. Orders by Hour of Day

**Objective**

Identify peak customer ordering hours.

---

## 4. Order Volume by Day of Week

**Objective**

Analyze customer ordering patterns throughout the week.

---

## 5. Delivery Performance Analysis

**Objective**

Evaluate overall delivery efficiency and operational performance.

---

# Interactive Dashboard Features

The dashboard includes interactive slicers for:

- Market ID
- Store Category
- Day Name

These slicers allow users to dynamically filter dashboard results and analyze delivery performance across different segments.

---

# Key Business Insights

- Certain markets contribute significantly higher order volumes than others.
- Delivery times vary across restaurant categories.
- Peak ordering activity occurs during specific hours of the day.
- Weekend order volumes are generally higher than weekdays.
- A significant number of orders exceed the 30-minute delivery target.
- Delivery partner availability directly impacts delivery performance.

---

# Challenges Faced

During the development of this project, several challenges were encountered:

- Cleaning inconsistent delivery timestamps.
- Handling missing values and duplicate records.
- Calculating accurate delivery duration.
- Creating meaningful KPIs for operational analysis.
- Designing an interactive dashboard with multiple Pivot Charts.
- Selecting appropriate visualizations to represent delivery performance.

---

# Recommendations

Based on the analysis, the following recommendations are suggested:

- Increase delivery partner availability during peak hours.
- Improve resource allocation in high-demand markets.
- Optimize delivery routes to reduce delivery time.
- Monitor restaurant categories with consistently higher delivery times.
- Continuously track operational KPIs using dashboards.
- Implement predictive delivery time estimation for improved customer experience.

---

# Dashboard Preview

Add your dashboard screenshot here.

```
Images/
└── dashboard.png
```

---

# Project Structure

```text
Porter-Delivery-Analytics/
│
├── Dataset/
│   └── porter_delivery.csv
│
├── Dashboard/
│   └── Porter_Delivery_Analytics.xlsx
│
├── Images/
│   └── dashboard.png
│
└── README.md
```

---

# Skills Demonstrated

- Data Cleaning
- Data Transformation
- ETL using Power Query
- Excel Dashboard Development
- Pivot Tables
- Pivot Charts
- KPI Design
- Delivery Operations Analytics
- Business Analysis
- Data Visualization
- Interactive Reporting

---

# Project Outcome

The Porter Delivery Analytics Dashboard enables operational teams to monitor delivery performance, identify operational bottlenecks, understand customer ordering behavior, and improve delivery efficiency through data-driven decision-making. The dashboard supports better workforce planning, faster deliveries, and improved customer satisfaction.

---

# Future Enhancements

- Predictive delivery time estimation using Machine Learning.
- Real-time delivery monitoring dashboard.
- Driver performance analytics.
- Route optimization analysis.
- Power BI migration for enterprise reporting.
- Live operational monitoring using streaming data.

