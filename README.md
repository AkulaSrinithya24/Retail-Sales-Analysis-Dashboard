# Retail Sales Analysis Dashboard

## Project Overview
This project presents an interactive retail sales and profitability dashboard built in Microsoft Power BI using the Global Superstore dataset. It explores sales, profit, orders, customers, products, categories and regional performance over time.

The supplied Power BI report contains two pages:
- **Sales Overview**
- **Product & Customer Analysis**

## Business Objectives
- Monitor overall sales and profit performance.
- Compare sales across product categories and regions.
- Identify top-performing products and customers.
- Explore sales and profit trends over time.
- Review order, customer, average order value and return-related KPIs.
- Use report slicers to filter and investigate the data.

## Dataset
**Workbook:** `ECOMM DATA.xlsx`  
**Worksheets:** `Orders`, `Returns`, `People`

### Orders worksheet
- Records: 51,290
- Columns: 25
- Order date range: 2011-01-01 to 2014-12-31
- Distinct orders: 25,035
- Distinct customers: 1,590
- Distinct products: 10,292

The Orders table includes order and shipping dates, ship mode, customer and location details, market and region, product category and sub-category, sales, quantity, discount, shipping cost and profit.

### Other worksheets
- **Returns:** 1,175 rows containing returned-order information.
- **People:** 13 rows mapping regional managers/personnel to regions.

The Postal Code field in Orders has 41,296 missing values; the other main order fields used for sales and profit analysis are populated. Missing postal codes should be treated as not applicable for records outside the dataset's postal-code coverage, rather than filled with invented values.

## Tools Used
- Microsoft Power BI
- Power Query 
- DAX
- Microsoft Excel

## Dashboard Structure
The uploaded PBIX has two report pages and 24 visual containers:
1. **Sales Overview** – KPI cards, sales/profit trend visuals, regional/category analysis and report filtering.
2. **Product & Customer Analysis** – product, sub-category and customer-focused comparisons.

The report includes KPI cards and chart types such as clustered bar/column charts, a line chart, donut chart, scatter chart and treemap, along with three slicers. Fields referenced in the report include Sales, Profit, Region, Category, Sub-Category, Product Name, Customer Name, Segment and Year.

## KPIs and Measures
The PBIX report references these measures:
- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Profit Margin %
- Return Rate %
- Average Order Value

Example DAX patterns:

```DAX
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Total Customers = DISTINCTCOUNT(Orders[Customer ID])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```

Example time-intelligence measures require a proper Date table related to Orders[Order Date]:

```DAX
YTD Sales =
TOTALYTD([Total Sales], 'Date'[Date])

Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)
```

A moving average also requires a defined date granularity and window. Only list YTD, moving average or growth-rate measures as implemented if they are present in your actual PBIX model.

## Dataset Findings
Calculated from the supplied Orders worksheet:
- Total sales: $12,642,501.91
- Total profit: $1,467,457.29
- Total quantity sold: 178,312
- Distinct orders: 25,035
- Distinct customers: 1,590
- Distinct products: 10,292
- Overall profit margin (total profit divided by total sales): 11.61%

### Sales by Category
- Technology: $4,744,557.50
- Furniture: $4,110,874.19
- Office Supplies: $3,787,070.23

### Regional Profit
Highest total profit by region in this dataset:
- Central: $311,403.98
- North: $194,597.95
- North Asia: $165,578.42

### Top 5 Products by Sales
- Apple Smart Phone, Full Size: $86,935.78
- Cisco Smart Phone, Full Size: $76,441.53
- Motorola Smart Phone, Full Size: $73,156.30
- Nokia Smart Phone, Full Size: $71,904.56
- Canon imageCLASS 2200 Advanced Copier: $61,599.82

### Annual Sales
- 2011: $2,259,450.90
- 2012: $2,677,438.69
- 2013: $3,405,746.45
- 2014: $4,299,865.87

These findings are descriptive summaries of this dataset and should not be interpreted as causal explanations.

## How to Use the Dashboard
1. Download the `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Navigate between Sales Overview and Product & Customer Analysis.
4. Use the slicers to filter the report.
5. Review KPI cards and charts to explore sales and profitability.

## Repository Structure
```text
Retail-Sales-Analysis-Dashboard/
├── Dataset/
│   └── ECOMM DATA.xlsx
├── Dashboard/
│   └── Global_Superstore_Sales_Profit_Analysis.pbix
├── Documentation/
│   └── Retail_Sales_Analysis_Project_Documentation.pdf
└── README.md
```
## Conclusion
The dashboard provides an interactive view of retail sales and profitability across time, products, customers, categories and regions. It supports business users in identifying strong-performing areas and investigating products or regions that may require attention.
