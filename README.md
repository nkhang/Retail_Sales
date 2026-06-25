Retail Sales Customer Segmentation and Analytics
Overview

This project focuses on analyzing retail sales data to understand customer purchasing behavior, identify valuable customer segments, and support data-driven business decisions.

The project combines Exploratory Data Analysis (EDA), RFM (Recency-Frequency-Monetary) customer segmentation, clustering techniques, and machine learning models to extract actionable insights from retail transaction data.

Business Problem

Retail businesses often struggle to understand customer behavior and identify customers who are likely to become inactive. Without proper data analysis, marketing campaigns and customer retention strategies may be ineffective.

This project aims to:

Analyze customer purchasing patterns
Segment customers based on their transaction behavior
Identify high-value and at-risk customer groups
Support targeted marketing strategies
Improve customer retention and business performance
Dataset

Source: Kaggle Retail Sales Dataset

The dataset contains:

Customer Information
Transaction Information
Product Categories
Purchase Quantity
Product Prices
Total Transaction Amount
Purchase Dates
Technologies Used
Programming Language
Python
Data Processing
Pandas
NumPy
Data Visualization
Matplotlib
Seaborn
Plotly
Machine Learning
Scikit-Learn
XGBoost
Clustering
K-Means
Spectral Clustering
Project Workflow
1. Data Collection
Download dataset from Kaggle
Load and inspect raw data
Validate data quality
2. Data Preprocessing
Handle missing values
Remove duplicates
Convert date formats
Create customer identifiers
Feature engineering
3. Exploratory Data Analysis (EDA)

Analyze:

Sales trends over time
Revenue by gender
Revenue by age group
Product category distribution
Monthly sales performance
Customer purchasing behavior
4. Customer Segmentation (RFM Analysis)

Create RFM features:

Recency
Frequency
Monetary

Calculate RFM scores and standardize features for clustering.

5. Customer Clustering

Applied:

K-Means Clustering
Elbow Method for optimal cluster selection
Customer grouping based on RFM behavior
Spectral Clustering
Alternative clustering approach
Performance comparison with K-Means
6. Cluster Evaluation

Metric:

Silhouette Score

Results:

K-Means: 0.743
Spectral Clustering: 0.777

Spectral Clustering produced slightly better customer separation.

7. Machine Learning

Implemented classification models:

Random Forest Classifier
Gaussian Naive Bayes

Purpose:

Predict customer purchasing behavior
Analyze important factors influencing product purchases
Customer Segments Identified
Segment	Description
New Customers	Recently acquired customers
High Spenders	Customers with high purchasing value
At-Risk Customers	Customers likely to churn
Frequent Low-Spending Customers	Regular customers with smaller purchases
Key Insights
Middle-aged customers contribute the highest revenue.
Sales peak during specific months, indicating seasonal purchasing behavior.
Product demand varies across customer demographics.
Customer segmentation helps identify retention opportunities.
Spectral Clustering achieved better segmentation quality than K-Means.
Future Improvements
Customer churn prediction using advanced machine learning models.
Time-series forecasting for sales prediction.
Recommendation system for personalized marketing.
Deployment using Streamlit or Power BI dashboard.
Cloud-based data pipeline implementation.
