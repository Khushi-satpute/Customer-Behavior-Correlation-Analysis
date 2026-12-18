# Project : Customer Behavior & Correlation Analysis in Pandas

## Project Overview
This project focuses on analyzing customer behavior using Python. The objective is to understand customer demographics, income levels, spending patterns, and relationships between different numerical variables.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Dataset
The Mall Customer Segmentation dataset contains information about 200 customers with the following columns:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Data Cleaning
- Checked dataset structure and data types.
- Checked missing values.
- Checked duplicate records.
- Verified numerical and categorical columns.
- Created Income Group and Spending Group features.

## Exploratory Data Analysis
- Gender distribution analysis.
- Age distribution analysis.
- Annual income distribution.
- Spending score distribution.
- Outlier detection using boxplots and the IQR method.
- Statistical summaries using describe().
- Correlation analysis and heatmap.
- Customer segmentation using GroupBy and Pivot Tables.

## Key Findings
1. **Gender Distribution:** 112 female customers (56%) and 88 male customers (44%).
2. **Average Age:** The average customer age is 38.85 years.
3. **Income and Spending:** Annual income and spending score have almost no linear correlation (0.0099).
4. **Largest Customer Group:** 47 medium-income customers have medium spending scores.
5. **High-Income Customers:** 33 have low spending scores and 33 have high spending scores.

## Outlier Analysis
- Age: 0 outliers.
- Annual Income: 2 outliers.
- Spending Score: 0 outliers.

## Project Files
- `Customer_Behavior_Correlation_Analysis.ipynb` – Complete analysis notebook.
- `Customer_Behavior_Analysis_Data.csv` – Processed dataset.
- PNG files – Charts and visualizations.

## Conclusion
This project helped identify customer patterns, analyze spending behavior, explore relationships between variables, and segment customers based on income and spending scores.

The findings can help businesses understand customer groups and develop better marketing strategies.
