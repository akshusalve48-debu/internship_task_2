# Customer Segmentation Based on Behavior and Demographics

## Project Overview
This project focuses on segmenting customers based on their purchasing behavior using Machine Learning techniques. The Online Retail dataset is used to analyze customer purchase patterns and identify different customer groups.

RFM Analysis and K-Means Clustering are used to classify customers into three segments: Regular Customers, High-Value Customers, and At-Risk Customers.

## Objectives
- Analyze customer purchasing behavior.
- Identify customer spending patterns.
- Perform customer segmentation using K-Means Clustering.
- Understand customer preferences and purchase frequency.
- Visualize customer segments using Power BI.
- Provide business insights for targeted marketing strategies.

## Dataset
**Dataset Name:** Online Retail.xlsx

The dataset contains online retail transaction records.

### Important Columns
- InvoiceNo – Invoice number
- StockCode – Product code
- Description – Product description
- Quantity – Purchased quantity
- InvoiceDate – Date of purchase
- UnitPrice – Price per unit
- CustomerID – Customer identification
- Country – Customer's country

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Power BI
- Excel

## Project Methodology

### 1. Data Cleaning
- Removed missing Customer IDs.
- Removed cancelled transactions.
- Removed invalid quantities and prices.
- Calculated total revenue.

### 2. RFM Analysis
Three important customer metrics were calculated:

- **Recency:** Number of days since the last purchase.
- **Frequency:** Number of unique purchases made.
- **Monetary:** Total amount spent by the customer.

### 3. Data Preprocessing
- Applied log transformation to Frequency and Monetary values.
- Standardized the data using StandardScaler.

### 4. K-Means Clustering
Applied K-Means clustering with three clusters to divide customers into different groups.

### 5. Data Visualization
Created visualizations to understand:
- Customer distribution.
- Customer spending patterns.
- Purchase frequency.
- Customer segmentation.

## Customer Segments

The model identifies three customer groups:

| Segment | Description |
|---|---|
| Regular Customers | Customers who purchase occasionally. |
| High-Value Customers | Customers who purchase frequently and spend more. |
| At-Risk Customers | Customers who have not purchased recently. |

## Expected Business Insights
- Provide loyalty rewards to high-value customers.
- Encourage regular customers through personalized offers.
- Attract at-risk customers using special discounts.
- Identify important geographical markets.
- Improve customer retention and marketing strategies.

## Power BI Dashboard

The Power BI dashboard includes:

- Total Customers KPI
- High-Value Customers KPI
- At-Risk Customers KPI
- Customer Segment Distribution
- Revenue by Customer Segment
- Purchase Frequency Analysis
- Customer Segmentation Charts
- Country-wise Customer Analysis

## Project Outcome
This project demonstrates how Machine Learning can be used in customer analytics to identify customer groups and understand purchasing behavior.

It helps businesses improve customer relationships, develop targeted marketing campaigns, and make data-driven decisions.

## Conclusion
Customer segmentation is an important technique in business analytics. By combining RFM Analysis, K-Means Clustering, Python, and Power BI, this project provides useful insights into customer behavior and spending patterns.

## Author
**M.Sc. Data Science and Artificial Intelligence Student**
