# Online Retail II – Business Analysis

## Project Overview

An end-to-end retail business analysis project developed as part of the YUVAINTERN Junior Business Analyst internship.

This project analyses over one million transaction records to identify revenue trends, customer purchasing behaviour, product performance, geographical opportunities and operational risks.

The objective is to transform raw transactional data into actionable business insights using Microsoft Excel, Power Query, Power Pivot and DAX.

## Project Highlights

| Metric | Value |
|---|---:|
| Cleaned Transaction Records | 1,033,036 |
| DAX Measures | 25 |
| Executive KPIs | 9 |
| Analytical Charts | 6 |
| Interactive Slicers | 3 |
| Strategic Business Insights | 8 |

## Tools and Technologies

- Microsoft Excel
- Power Query – ETL and Data Cleaning
- Power Pivot – Data Modelling
- DAX – Business Metrics and Calculations
- PivotTables and PivotCharts
- XLOOKUP – StockCode-Based Revenue Mapping
- Interactive Dashboard Design
- Business Analysis and Strategic Recommendations

## Business Objectives

- Evaluate overall retail sales performance.
- Identify monthly revenue trends and seasonal demand.
- Analyse high-performing products and geographical markets.
- Understand customer purchasing frequency and retention.
- Evaluate cancellation losses and data quality.
- Develop actionable business recommendations.

## Dataset Information

- Dataset: Online Retail II
- Source: UCI Machine Learning Repository
- Study Period: 1 December 2009 – 9 December 2011
- Cleaned Records: 1,033,036
- Currency: British Pound Sterling (GBP)

[Download the original dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

## Executive Dashboard

The interactive dashboard provides a consolidated view of retail business performance through nine KPIs, six analytical charts and three slicers.

![Executive Dashboard](Screenshots/Executive_Dashboard.png)

## Key Performance Indicators

| KPI | Full-Period Result |
|---|---:|
| Net Merchandise Revenue | £18,943,156.23 |
| Gross Merchandise Revenue | £19,660,000.86 |
| Total Orders | 39,536 |
| Total Customers | 5,853 |
| Average Order Value | £497.27 |
| Repeat Purchase Rate | 72.34% |
| Cancellation Value | £716,844.63 |
| Cancellation Value Percentage | 3.65% |
| Net Units Sold | 10,720,710 |

## Project Methodology

### 1. Data Acquisition and Integration

- Imported two yearly datasets.
- Created connection-only raw queries.
- Combined the datasets into a Retail_Master query.
- Loaded the cleaned dataset into the Excel Data Model.

![Data Loading](Screenshots/Power_Query_Data_Loading.png)

### 2. Data Cleaning and Transformation

- Standardised data types.
- Trimmed and cleaned text values.
- Handled missing product descriptions.
- Removed duplicate records.
- Created transaction classifications.
- Developed date-related analytical columns.
- Retained missing Customer IDs for transaction-level analysis.

![Power Query Transformations Part 1](Screenshots/Power_Query_Transformations_01.png)

![Power Query Transformations Part 2](Screenshots/Power_Query_Transformations_02.png)

### 3. Data Modelling

Used Power Pivot to manage over one million cleaned transaction records and support filter-responsive business calculations.

![Power Pivot Data Model](Screenshots/Power_Pivot_Data_Model.png)

### 4. DAX Calculations

Developed 25 measures covering revenue, orders, customer behaviour, cancellations, units sold, segmentation and data quality.

![DAX Measures Part 1](Screenshots/DAX_Measures_01.png)

![DAX Measures Part 2](Screenshots/DAX_Measures_02.png)

### 5. Exploratory Data Analysis

Performed six major analytical studies:

- Monthly Sales Analysis
- Country Sales Analysis
- International Market Analysis
- Product Performance Analysis
- Customer Behaviour Analysis
- Customer Frequency Segmentation

### 6. Interactive Dashboard Development

Created an executive dashboard using KPI cards, PivotCharts, formula-linked summaries and Year, Quarter and Country slicers.

Corrected product revenue mapping using StockCode-based XLOOKUP to prevent mismatches when filtered revenue rankings change.

## Dashboard Interactivity

### Year Filter Demonstration – 2010

![Year Filter Demonstration](Screenshots/Year_Filter_Demo.png)

### Country Filter Demonstration – Australia

![Country Filter Demonstration](Screenshots/Country_Filter_Demo.png)

The geographical comparison charts intentionally respond only to Year and Quarter filters, allowing cross-market comparisons while the Country slicer filters other dashboard components.

## Key Business Findings

| Analysis | Key Finding |
|---|---|
| Revenue Performance | £18.94M net merchandise revenue |
| Market Concentration | UK contributes approximately 85.38% of net revenue |
| Customer Retention | 72.34% repeat purchase rate |
| Customer Segmentation | 41.81% of identified customers are occasional customers |
| Product Performance | Regency Cakestand 3 Tier generated £314,045.02 |
| Seasonal Trends | November 2011 generated approximately £1.43M |
| Cancellation Risk | £716,844.63 in cancellation value |
| Data Quality | 22.76% of cleaned records have missing Customer IDs |

## Business Insights and Strategic Recommendations

![Business Insights](Screenshots/Business_Insights.png)

### Recommended Business Actions

1. Diversify revenue through international market expansion.
2. Introduce targeted customer loyalty programmes.
3. Encourage occasional customers to purchase more frequently.
4. Prioritise inventory availability for high-performing products.
5. Prepare marketing and fulfilment capacity before seasonal demand peaks.
6. Investigate cancellation patterns and improve operational processes.
7. Improve customer data completeness and validation.

These recommendations represent proposed business actions rather than measured implementation outcomes.

## Data Quality Validation

| Metric | Result |
|---|---:|
| Total Cleaned Records | 1,033,036 |
| Missing Customer IDs | 235,151 |
| Records with Customer IDs | 797,885 |
| Missing Customer ID Percentage | 22.76% |
| Missing Product Descriptions After Cleaning | 0 |

## Project Limitations

- Missing Customer IDs limit customer-level analysis.
- December 2011 contains partial-month data.
- Product and international market charts use fixed full-period top ten selections with filter-responsive revenue values.
- Historical transaction data does not necessarily reflect current market conditions.
- Profitability cannot be established without product cost information.
- Power Query refresh on another computer may require updating the original dataset path.

## Future Scope

- RFM customer segmentation
- Customer lifetime value analysis
- Market basket analysis
- Sales forecasting
- SQL-based analytical workflows
- Power BI dashboard development

## Skills Demonstrated

Business Analysis | Data Cleaning | ETL | Data Modelling | DAX | Advanced Excel | KPI Development | Data Visualisation | Customer Analytics | Retail Analytics | Business Reporting | Strategic Decision-Making

## Conclusion

This project demonstrates the complete analytical workflow from raw data acquisition and transformation to executive dashboard development, business interpretation and strategic recommendations.

It highlights the practical application of analytical tools to support evidence-based business decisions.

## Dataset Attribution

Chen, D. (2012). Online Retail II [Dataset].
UCI Machine Learning Repository.

DOI: https://doi.org/10.24432/C5CG6D

Dataset License: Creative Commons Attribution 4.0 International (CC BY 4.0).

The original dataset has been cleaned, transformed and analysed for educational and portfolio purposes.

---

## Project Documentation

| Resource | Description | Access |
|---|---|---|
| Professional Project Report | Executive summary, methodology, findings and business recommendations | [View PDF](Documentation/Retail_Analysis_Project_Report_Final.pdf) |
| Editable Project Report | Complete project documentation in Word format | [Download DOCX](Documentation/Retail_Analysis_Project_Report_Final.docx) |
| Technical Learning Guide | Power Query, Power Pivot, DAX, dashboard development and validation | [Download Guide](Documentation/Retail_Analysis_Technical_Learning_Guide_Final.docx) |
| Dataset Documentation | Official source, data dictionary, licensing and refresh instructions | [View Dataset Details](Dataset/Dataset_Source.md) |

## Interactive Workbook Availability

The interactive Excel workbook is available upon request for
portfolio evaluation and technical demonstration.

The workbook is retained privately to protect residual local
system metadata while preserving its embedded Power Pivot
Data Model and interactive functionality.
## Author

**Adarsh Yadav**

Aspiring Business Analyst | Data Analytics

[GitHub Profile](https://github.com/AdarshYadav-Works)
