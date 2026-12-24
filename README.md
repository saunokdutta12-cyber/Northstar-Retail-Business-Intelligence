# Northstar Retail -- Business Intelligence Project

## Project overview

Northstar Retail is a Power BI portfolio project built to analyse retail
sales, profitability, customer behaviour and product performance across
2024--2025. It uses a synthetic dataset for learning and demonstration.

## Business objectives

-   Monitor sales and profit performance.
-   Compare performance across regions, product categories, brands and
    sales channels.
-   Understand customer segments, acquisition patterns and high-value
    customers.
-   Provide detailed customer- and product-level analysis.

## Report pages

1.  **Executive Summary** -- KPI overview, monthly sales trend, regional
    sales, category contribution and sales-channel performance.
2.  **Product Analysis** -- Top products, category and brand
    comparisons, and product profitability.
3.  **Customer Analysis** -- Sales by segment, top customers,
    acquisition trend and regional customer distribution.
4.  **Performance Analysis** -- Customer Performance Matrix and Product
    Performance Matrix.

## Tools and techniques

-   Power BI Desktop -- interactive reports and visuals.
-   Power Query -- data cleaning and transformation.
-   DAX -- measures including Total Sales, Total Profit, Total Orders,
    Total Quantity and Profit Margin %.
-   Data modelling -- fact and dimension tables and relationships.
-   Excel -- source dataset.

## Dataset tables

-   `Orders_Raw`
-   `Customers`
-   `Products`
-   `Returns`
-   `Monthly_Targets`

The dataset covers 2024--2025 and uses INR currency.

## Suggested repository structure

``` text
Northstar-Retail-Business-Intelligence/
├── README.md
├── PowerBI/
│   └── Northstar_Retail.pbix
├── Dataset/
│   └── Northstar_Retail_Dataset.xlsx
├── Screenshots/
│   ├── 01_Executive_Summary.png
│   ├── 02_Product_Analysis.png
│   ├── 03_Customer_Analysis.png
│   └── 04_Performance_Analysis.png
└── Presentation/
    └── Northstar_Retail_Project_Showcase.pptx
```

## Example DAX measure

``` dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

## How to explore

1.  Download the `.pbix` report and dataset workbook.
2.  Open the report in Power BI Desktop.
3.  Use the Year, Month, Region and Sales Channel slicers.
4.  Navigate through all four report pages.
5.  Expand the Product Performance Matrix hierarchy to inspect
    categories, brands and products.

## Notes

-   This is a portfolio project using synthetic data; it does not
    represent an actual company's confidential business records.
-   Replace example filenames in the repository structure with your
    actual filenames.
-   Add screenshots of your completed report pages before publishing.
-   Update this README if you change the report or dataset.
