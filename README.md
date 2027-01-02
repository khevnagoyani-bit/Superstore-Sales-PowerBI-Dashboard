![Superstore Sales Analysis Dashboard](project-banner.gif)

**Red & White Skill Education | Power BI | Practical Report 1 (PR-1)**

[![Watch Video Explanation](watch-video.gif)](PASTE_VIDEO_LINK_HERE)

## Overview
This Power BI report analyses the Sample Superstore data to show how sales, profit, quantity and discount vary across categories, sub-categories, regions, segments and months.

## About the Project
Every order in a store tells a small story: what was bought, where, by whom and whether it made money. This dashboard brings those stories together in three pages, moving from the big picture to individual orders.

## What You Can Explore
- Which product category brings in the most sales
- Which region earns the most profit
- The five strongest sub-categories by sales
- How sales are shared between Consumer and Corporate customers
- How sales differ from month to month

## Key Measures

| Measure | What it tells you |
|---|---|
| Total Sales | Revenue from the selected orders |
| Total Profit | Earnings after costs |
| Total Quantity | Number of units sold |
| Average Discount | Typical discount given per order line |

## Dataset
- **Name:** Sample Superstore Sales Dataset (CSV)
- **Source:** [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

## Tools Used
- Power BI Desktop
- Power Query Editor
- GitHub

## Data Preparation (Power Query)
1. Connected to the CSV file.
2. Promoted the first row to headers.
3. Set the correct data types.
4. Renamed `Row ID`, `Customer Name` and `Sub-Category`.
5. Kept the Consumer and Corporate segments (removed Home Office).
6. Split `Order ID` by the `-` delimiter.
7. Set data types for the split columns.
8. Removed the Row Number, Country and Postal Code columns.

## Report Pages

| Page | Contents |
|---|---|
| Overview | KPI cards (Total Sales, Total Profit, Total Quantity, Average Discount), Sales by Category, Profit by Region, Region and Category slicers |
| Sales Breakdown | Top 5 Sub-Categories by Sales, Sales by Segment |
| Order Details | Monthly Sales chart, order details table |

## Interactivity
- **Slicers:** Region and Category
- **Page filter (Overview):** Ship Mode is Standard Class or Second Class
- **Visual filter:** Top 5 sub-categories by sales
- **Visual interactions:** filtering set between selected visuals on the Overview page

## Screenshots

### Overview
![Overview page](page1-overview.png)

### Sales Breakdown
![Sales Breakdown page](page2-sales-breakdown.png)

### Order Details
![Order Details page](page3-order-details.png)

## How to Open
1. Download the `.pbix` file and the dataset.
2. Open the `.pbix` file in Power BI Desktop.
3. To refresh the data, update the file path under **Transform data → Data source settings**.

## Author
**Khevna Goyani**
[GitHub](https://github.com/khevnagoyani-bit) · [LinkedIn](https://www.linkedin.com/in/khevnagoyani) · [Email](mailto:khevnagoyani@gmail.com)
