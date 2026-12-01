# Customer Segmentation Analysis using K-Means Clustering

## Project Overview

This project focuses on segmenting e-commerce customers based on their purchasing behaviour using **K-Means Clustering**, an unsupervised machine learning algorithm.

The goal is to identify distinct customer groups based on Recency, Frequency, and Monetary (RFM-style) metrics and generate actionable marketing recommendations for each customer segment.

By understanding customer behaviour, businesses can develop targeted marketing strategies, improve customer engagement, and strengthen customer retention.

## Objectives

- Analyze customer purchasing behaviour.
- Perform data cleaning and exploratory data analysis (EDA).
- Apply RFM-style feature selection.
- Normalize features using StandardScaler.
- Determine the optimal number of clusters using the Elbow Method.
- Implement K-Means clustering.
- Visualize and analyze customer segments.
- Profile clusters and identify customer characteristics.
- Develop segment-based marketing recommendations.

## Dataset Information

**Dataset:** E-commerce Customer Behavior

The dataset contains customer information and purchasing behaviour.

| Feature | Description |
|---|---|
| Customer ID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| City | Customer location |
| Membership Type | Customer membership category |
| Total Spend | Total customer spending |
| Items Purchased | Number of items purchased |
| Average Rating | Average customer rating |
| Discount Applied | Whether a discount was applied |
| Days Since Last Purchase | Days since the last purchase |
| Satisfaction Level | Customer satisfaction category |

**Dataset size:** 350 customer records and 11 columns.

## RFM-Based Feature Selection

Three behavioural features were selected for clustering:

| RFM Metric | Dataset Feature | Purpose |
|---|---|---|
| Recency | Days Since Last Purchase | Measures how recently a customer made a purchase |
| Frequency | Items Purchased | Used as a proxy for purchasing frequency |
| Monetary | Total Spend | Measures customer spending |

*Note: The dataset does not contain transaction-level purchase history or order counts. Therefore, Items Purchased is used as a frequency proxy rather than actual purchase frequency.*

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. **Data Loading & Inspection** – Loaded the dataset and examined its structure, columns, and data types.
2. **Data Cleaning** – Checked missing values and duplicates and handled missing values in the selected clustering features.
3. **Exploratory Data Analysis (EDA)** – Analyzed descriptive statistics, feature distributions, correlations, and customer demographics.
4. **Feature Selection** – Selected Recency, Frequency proxy, and Monetary features.
5. **Data Normalization** – Applied StandardScaler to standardize the selected features.
6. **Optimal Cluster Selection** – Used the Elbow Method and Silhouette Score to evaluate cluster configurations.
7. **K-Means Clustering** – Applied K-Means to group customers based on purchasing behaviour.
8. **Cluster Visualization** – Created scatter plots to examine customer segments.
9. **Cluster Profiling** – Compared customer count, average Recency, Frequency proxy, Monetary value, age, and rating.
10. **Marketing Recommendations** – Developed marketing strategies based on customer segment characteristics.

## Visualizations

The project includes:

- Feature distribution plots
- Correlation heatmap
- Customer demographic analysis
- Elbow Method visualization
- Silhouette Score analysis
- Recency vs Frequency scatter plot
- Recency vs Monetary scatter plot
- Frequency vs Monetary scatter plot
- Customer count by cluster bar chart

## Business Insights & Marketing Recommendations

The customer segments are evaluated using their average purchasing behaviour.

Potential marketing strategies include:

| Customer Behaviour | Recommended Marketing Action |
|---|---|
| High-value customers | VIP benefits, loyalty rewards, and exclusive discounts |
| Active frequent customers | Repeat purchase rewards, product bundles, and referral programs |
| High-spending at-risk customers | Personalized win-back campaigns and targeted discounts |
| Low-activity customers | Re-engagement campaigns and limited-time promotional offers |
| Moderate-value customers | Personalized recommendations and repeat-purchase incentives |

These recommendations are intended to support customer retention, increase purchase activity, and improve customer engagement.

## Project Files

```text
Customer-Segmentation-Analysis/
│
├── Customer_Segmentation_Analysis.ipynb
├── E-commerce Customer Behavior.xlsx
├── Customer_Segmentation_Results.xlsx
└── README.md
```

## Key Learnings

Through this project, I gained practical experience in:

- Data preprocessing and exploratory data analysis.
- RFM-style customer behaviour analysis.
- Feature scaling and normalization.
- Unsupervised machine learning.
- K-Means clustering implementation.
- Cluster evaluation using Elbow Method and Silhouette Score.
- Customer segmentation and cluster profiling.
- Translating analytical findings into business-oriented marketing recommendations.

## Conclusion

This project demonstrates how unsupervised machine learning can be used to understand customer purchasing patterns and identify meaningful customer segments.

The analysis provides a foundation for data-driven marketing decisions, targeted customer engagement, and customer retention strategies.

---

**Project Type:** Data Analytics / Machine Learning  
**Algorithm:** K-Means Clustering  
**Author:** Apurba Bhawal
