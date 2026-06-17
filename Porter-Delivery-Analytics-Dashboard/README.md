# 🚚 Porter Delivery Analytics Dashboard

## 📌 Project Overview

Porter Delivery is a rapidly growing food delivery platform facing challenges related to increasing delivery times and declining customer satisfaction. This project analyzes delivery operations data to identify factors affecting delivery performance and provide actionable business insights.

The dashboard was developed using **Microsoft Excel**, **Power Query**, **Pivot Tables**, **Pivot Charts**, and **Interactive Slicers**.

---

# 🎯 Problem Statement

Despite rapid expansion, Porter Delivery has experienced a decline in customer satisfaction due to longer delivery times across several markets.

The objective of this project is to:

* Analyze delivery performance across markets.
* Identify peak order periods.
* Evaluate delivery efficiency across restaurant categories.
* Monitor order volume trends.
* Support operational decision-making for improved customer experience.

---

# 🛠️ Tools & Technologies

* Microsoft Excel
* Power Query (ETL)
* Pivot Tables
* Pivot Charts
* Dashboard Design
* Data Visualization

---

# 📂 Dataset Source

**Dataset Name:** Porter Delivery Time Estimation

**Dataset Link:**
https://www.kaggle.com/datasets/ranitsarkar01/porter-delivery-time-estimation

---

# 📊 Dataset Description

The dataset contains food delivery transaction records including:

| Column                   | Description                   |
| ------------------------ | ----------------------------- |
| market_id                | Market identifier             |
| created_at               | Order placement timestamp     |
| actual_delivery_time     | Delivery completion timestamp |
| store_id                 | Unique store identifier       |
| store_primary_category   | Restaurant category           |
| order_protocol           | Order placement method        |
| total_items              | Total items in order          |
| subtotal                 | Order value                   |
| num_distinct_items       | Unique items in order         |
| min_item_price           | Minimum item price            |
| max_item_price           | Maximum item price            |
| total_onshift_partners   | Available delivery partners   |
| total_busy_partners      | Busy delivery partners        |
| total_outstanding_orders | Pending orders                |

---

# 🔄 ETL Process

## Data Extraction

* Imported CSV dataset using Power Query.

## Data Transformation

* Removed null values.
* Corrected data types.
* Cleaned categorical columns.
* Removed duplicate records.
* Standardized column names.

## Feature Engineering

Created additional columns:

### Delivery Minutes

Calculated delivery duration:

Delivery Minutes = Actual Delivery Time − Order Created Time

### Order Hour

Extracted hour from order timestamp.

### Day Name

Extracted day of week from order timestamp.

### Delivered Within 30 Minutes

Conditional Column:

* 1 = Delivered within 30 minutes
* 0 = Delivered after 30 minutes

---

# 📈 Key Performance Indicators (KPIs)

### Total Orders

Total number of orders processed.

### Average Delivery Time

Average delivery duration in minutes.

### Average Order Value

Average subtotal value of orders.

### Orders Delivered Within 30 Minutes

Percentage of orders completed within 30 minutes.

### Markets Covered

Total markets represented in the dataset.

---

# 📊 Dashboard Visualizations

## 1. Order Volume by Market

**Objective**
Analyze order distribution across markets.

**X-Axis:** Market ID
**Y-Axis:** Number of Orders

---

## 2. Average Delivery Time by Store Category

**Objective**
Compare delivery performance across restaurant categories.

**X-Axis:** Average Delivery Time (Minutes)
**Y-Axis:** Store Category

---

## 3. Orders by Hour of Day

**Objective**
Identify peak ordering hours.

**X-Axis:** Order Hour
**Y-Axis:** Number of Orders

---

## 4. Order Volume by Day of Week

**Objective**
Analyze customer ordering behavior throughout the week.

**X-Axis:** Day of Week
**Y-Axis:** Number of Orders

---

## 5. Delivery Performance Analysis

**Objective**
Evaluate delivery efficiency and operational performance.

---

# 🎛️ Interactive Dashboard Features

The dashboard includes slicers for:

* Market ID
* Store Category
* Day Name

These slicers allow users to dynamically filter dashboard results.

---

# 📌 Key Business Insights

### Insight 1

Certain markets contribute significantly higher order volumes than others.

### Insight 2

Delivery times vary across restaurant categories.

### Insight 3

Peak ordering activity occurs during specific hours of the day.

### Insight 4

Weekend order volumes are generally higher than weekdays.

### Insight 5

Only a portion of orders are delivered within 30 minutes, indicating opportunities for operational improvement.

---

# 📷 Dashboard Preview

Add dashboard screenshot here:

```text
dashboard.png
```

---

# 🎯 Project Outcome

The dashboard helps Porter Delivery:

* Improve delivery efficiency.
* Monitor operational performance.
* Understand customer ordering patterns.
* Optimize workforce allocation.
* Improve customer satisfaction.

---

# 🚀 Future Enhancements

* Predictive delivery time estimation.
* Real-time delivery monitoring.
* Driver performance analytics.
* Route optimization analysis.
* Power BI integration.

