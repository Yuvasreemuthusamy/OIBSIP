# Data Cleaning – Cafe Sales Dataset

## Project Overview

This project focuses on identifying and resolving data quality issues in a cafe sales dataset using Python. The objective is to improve data completeness, consistency, and reliability while minimizing unnecessary data loss.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Dataset

The dataset contains 10,000 synthetic cafe sales transactions with 8 columns, including item details, quantity, unit price, transaction amount, payment method, location, and transaction date.

**Dataset Source:** [Cafe Sales – Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

## Data Cleaning Process

- Initial data quality assessment
- Missing value and invalid placeholder detection
- Duplicate record detection
- Text standardization
- Logical recovery of missing numerical and categorical values
- Data type correction
- Transaction consistency validation
- Outlier detection using boxplots and the IQR method
- Before-and-after data quality comparison
- Cleaned dataset export and verification

## Key Results

| Metric | Result |
|---|---:|
| Original transactions | 10,000 |
| Cleaned transactions | 9,974 |
| Transactions removed | 26 |
| Data retention rate | 99.74% |
| Numerical values recovered | 1,462 |
| Item names recovered | 489 |
| Initial data quality issues | 10,082 |
| Remaining unresolved values | 8,054 |
| Overall issue reduction | 20.12% |
| Original data completeness | 87.40% |
| Cleaned data completeness | 89.91% |
| Remaining duplicate records | 0 |
| Remaining numerical missing values | 0 |
| Valid outliers retained | 268 |

## Limitations

- Unavailable categorical information is labelled as "Not Recorded".
- Missing transaction dates are retained to avoid introducing inaccurate information.
- Logical recovery depends on the pricing patterns observed in the dataset.
- The dataset is synthetic and intended for data cleaning practice.

## Project Files

- [Data Cleaning Notebook](data_cleaning.ipynb)
- [Original Dataset](dirty_cafe_sales.csv)
- [Cleaned Dataset](cleaned_cafe_sales.csv)

## Conclusion

The project improved data quality through systematic cleaning and validation techniques while preserving 99.74% of the original transactions. The cleaned dataset supports numerical sales analysis, subject to the documented limitations.

## Internship Details

- **Name:** Yuva Sree M
- **Organization:** Oasis Infobyte
- **Domain:** Data Analytics
- **Level:** 1
- **Task:** 3 – Data Cleaning
