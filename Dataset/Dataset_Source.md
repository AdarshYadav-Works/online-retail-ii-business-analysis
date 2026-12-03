# Dataset Source and Reproducibility

## Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Online Retail II |
| Source | UCI Machine Learning Repository |
| Creator | Daqing Chen |
| Publication Year | 2012 |
| Industry | E-commerce and Retail |
| Original Records | 1,067,371 |
| Cleaned Records | 1,033,036 |
| Analysis Period | 01 Dec 2009 - 09 Dec 2011 |
| Currency | GBP (£) |
| License | CC BY 4.0 |

## Official Download

- [Original Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- [Dataset DOI](https://doi.org/10.24432/C5CG6D)
- Original filename: `online_retail_II.xlsx`

## Data Dictionary

| Column | Description |
|---|---|
| Invoice | Transaction identifier |
| StockCode | Product identifier |
| Description | Product description |
| Quantity | Number of units |
| InvoiceDate | Transaction date and time |
| Price | Unit price in GBP |
| Customer ID | Customer identifier |
| Country | Customer country |

## Data Cleaning and Transformation

- Imported both annual worksheets using Power Query.
- Appended transaction records.
- Corrected data types.
- Cleaned and trimmed text fields.
- Handled missing product descriptions.
- Removed duplicate records.
- Created calculated business attributes.
- Loaded cleaned records into the Power Pivot Data Model.

## Data Quality

| Metric | Result |
|---|---:|
| Original Records | 1,067,371 |
| Cleaned Records | 1,033,036 |
| Records Removed | 34,335 |
| Missing Customer IDs | 235,151 |
| Missing Customer ID Percentage | 22.76% |
| Identified Customer Transaction Rows | 797,885 |

Transactions without Customer IDs were retained for
applicable sales analysis but excluded from
customer-specific calculations.

## Workbook Refresh Instructions

For users with access to the interactive workbook:

1. Download the original dataset from UCI.
2. Extract the Excel source file.
3. Open the project workbook in Excel for Windows
   with Power Query and Power Pivot support.
4. Navigate to Data > Get Data > Data Source Settings.
5. Select the existing source.
6. Click Change Source and select the downloaded file.
7. Apply the changes.
8. Click Data > Refresh All.
9. Allow the Data Model to refresh completely.
10. Clear all slicers and validate the dashboard KPIs.

## Data Usage and Privacy

The original dataset is not included in this repository.

The interactive Excel workbook is retained privately
to protect residual local system metadata.

Dashboard screenshots and project documentation
are publicly available for portfolio evaluation.

## Citation

Chen, D. (2012). Online Retail II [Dataset].
UCI Machine Learning Repository.

https://doi.org/10.24432/C5CG6D

## License

Creative Commons Attribution 4.0 International (CC BY 4.0).

https://creativecommons.org/licenses/by/4.0/

The dataset was cleaned, transformed and analysed
for educational and professional portfolio purposes.
