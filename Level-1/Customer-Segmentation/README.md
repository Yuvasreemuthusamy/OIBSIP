# Customer Segmentation Analysis

## Project Overview

This project applies RFM (Recency, Frequency, and Monetary) analysis and K-Means clustering to segment e-commerce customers based on their purchasing behavior and recommend targeted marketing strategies.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Openpyxl
- Jupyter Notebook
- Visual Studio Code

## Dataset Source

[UCI Machine Learning Repository – Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

## Project Methodology

- Dataset inspection and data cleaning
- Customer purchasing behavior analysis
- Customer Lifetime Value (CLV) estimation
- RFM feature engineering
- Log transformation and StandardScaler
- Elbow Method and Silhouette Score evaluation
- K-Means clustering
- Customer segment profiling and visualization
- Targeted marketing recommendations

## Key Results

| Metric | Result |
|---|---:|
| Original Records | 541,909 |
| Cleaned Records | 391,286 |
| Total Customers | 4,334 |
| Total Sales Revenue | £8,743,913.64 |
| Total Orders | 18,405 |
| Average Purchase Value | £475.08 |
| Estimated Two-Year CLV | £3,937.93 |
| Selected Number of Clusters | 2 |
| Silhouette Score | 0.4327 |

## Customer Segments

| Metric | Low-Engagement Customers | High-Value Customers |
|---|---:|---:|
| Customer Count | 2,671 | 1,663 |
| Customer Percentage | 61.63% | 38.37% |
| Average Recency | 134.88 days | 26.32 days |
| Average Frequency | 1.66 | 8.40 |
| Average Spending | £493.09 | £4,465.95 |
| Revenue Contribution | 15.06% | 84.94% |

## Business Insights

- High-value customers generate 84.94% of revenue despite representing only 38.37% of customers.
- Low-engagement customers can be targeted through personalized offers and re-engagement campaigns.
- High-value customers can be prioritized through loyalty programs and exclusive benefits.

## Limitations

- Transactions without customer IDs were excluded.
- Returns and cancellations were excluded from spending analysis.
- CLV is estimated using an assumed two-year customer lifespan.
- Customer clusters have moderate separation and some overlap.

## Project Files

- [Customer Segmentation Notebook](customer_segmentation.ipynb)
- [Original Online Retail Dataset](online_retail.xlsx)
- [Customer Segmentation Results](customer_segmentation_results.csv)

## Conclusion

The project successfully segmented 4,334 customers into two distinct groups using RFM analysis and K-Means clustering. The results provide actionable insights for customer retention, engagement, and targeted marketing strategies.

## Internship Details

- **Name:** Yuva Sree M
- **Organization:** Oasis Infobyte
- **Domain:** Data Analytics
- **Level:** 1
- **Task:** 2 – Customer Segmentation Analysis
