# 🛒 Retail Sales Analytics and Customer Segmentation

##  Project Overview

This project focuses on analyzing retail sales data to uncover customer purchasing patterns, identify valuable customer segments, and support business decision-making through data-driven insights.

Using Exploratory Data Analysis (EDA), RFM (Recency, Frequency, Monetary) Analysis, Clustering Algorithms, and Machine Learning techniques, the project provides a comprehensive view of customer behavior and purchasing trends within a retail environment.

---

##  Business Objectives

Retail companies often face challenges in understanding customer behavior and identifying opportunities to improve customer retention and revenue generation.

The objectives of this project are to:

* Analyze customer purchasing behavior.
* Discover key sales trends and patterns.
* Segment customers into meaningful groups.
* Identify high-value and at-risk customers.
* Support personalized marketing strategies.
* Provide actionable business insights through data analysis.

---

##  Dataset

**Source:** Kaggle Retail Sales Dataset

The dataset contains retail transaction records including:

* Customer demographics
* Product categories
* Purchase quantities
* Unit prices
* Total transaction amounts
* Purchase dates

---

##  Technologies Used

### Programming Language

* Python

### Data Processing

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn

### Machine Learning & Analytics

* Scikit-Learn

### Clustering Techniques

* K-Means Clustering
* Spectral Clustering

---

##  Project Workflow

### 1. Data Collection

* Downloaded dataset from Kaggle.
* Loaded and inspected raw transaction data.
* Verified dataset quality and structure.

### 2. Data Cleaning & Preprocessing

* Handled missing values.
* Removed duplicate records.
* Converted data types.
* Processed date fields.
* Created derived features for analysis.

### 3. Exploratory Data Analysis (EDA)

Performed analysis on:

* Sales distribution
* Customer demographics
* Product category performance
* Revenue trends over time
* Purchasing behavior patterns

Visualizations were created to better understand customer and business performance.

---

##  Customer Segmentation using RFM Analysis

RFM analysis was applied to evaluate customer value based on:

### Recency (R)

How recently a customer made a purchase.

### Frequency (F)

How often a customer makes purchases.

### Monetary (M)

How much money a customer spends.

The RFM metrics were calculated and standardized before applying clustering algorithms.

---

##  Clustering Models

### K-Means Clustering

K-Means was applied to group customers with similar purchasing behaviors.

Benefits:

* Fast and scalable.
* Easy to interpret.
* Effective for customer segmentation.

### Spectral Clustering

Spectral Clustering was implemented for comparison purposes to evaluate whether non-linear cluster boundaries could improve segmentation quality.

---

##  Model Evaluation

Clustering performance was evaluated using the **Silhouette Score**, which measures cluster cohesion and separation.

### Results

| Algorithm           | Silhouette Score |
| ------------------- | ---------------- |
| K-Means             | 0.6238           |
| Spectral Clustering | 0.1360           |

### Interpretation

The K-Means algorithm significantly outperformed Spectral Clustering.

A Silhouette Score of **0.6238** indicates that customer groups are reasonably well separated and internally cohesive.

The Spectral Clustering model achieved a much lower score (**0.1360**), suggesting weak cluster separation and lower segmentation quality for this dataset.

Therefore, **K-Means was selected as the preferred customer segmentation method**.

---

##  Key Findings

### Customer Behavior

* Customer purchasing patterns vary significantly across demographic groups.
* Certain customer segments contribute disproportionately to total revenue.
* Repeat customers generate a large portion of sales.

### Customer Segmentation

K-Means successfully identified meaningful customer groups, including:

* High-Value Customers
* Loyal Customers
* Regular Customers
* At-Risk Customers
* Low-Engagement Customers

### Business Insights

* High-value customers should be prioritized for retention campaigns.
* At-risk customers can be targeted with promotional offers.
* Segmentation enables more personalized marketing strategies.
* Customer analytics can support long-term revenue growth.

---

##  Business Impact

The results of this project can help businesses:

* Improve customer retention.
* Increase customer lifetime value (CLV).
* Optimize marketing budgets.
* Develop personalized promotions.
* Enhance customer relationship management (CRM).
* Support strategic business decisions through data.

---

##  Future Improvements

Potential enhancements include:

* Customer Churn Prediction
* Customer Lifetime Value (CLV) Prediction
* Recommendation Systems
* Sales Forecasting using Time Series Models
* Interactive Dashboard Development with Power BI or Streamlit
* Deployment as an End-to-End Analytics Application

---

##  Repository Structure

```text
Retail_Sales/
│
├── Retail_Sales.ipynb
├── data/
├── images/
├── README.md
└── requirements.txt
```

---

##  Skills Demonstrated

* Data Cleaning
* Data Wrangling
* Exploratory Data Analysis (EDA)
* Data Visualization
* Customer Analytics
* RFM Analysis
* Customer Segmentation
* K-Means Clustering
* Spectral Clustering
* Machine Learning Evaluation
* Business Intelligence

---

