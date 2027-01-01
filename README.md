<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2a1650,100:8250C4&height=220&section=header&text=Superstore%20Sales%20Dashboard&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" alt="Superstore Sales Dashboard">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=8250C4&center=true&vCenter=true&width=600&lines=Power+BI+Practical+Report+1;Sales+%7C+Profit+%7C+Quantity+%7C+Discount;Interactive+Dashboard+by+Khevna+Goyani" alt="Typing animation">
</p>

<p align="center">
  <a href="https://www.microsoft.com/en-us/power-platform/products/power-bi"><img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge" alt="Power BI"></a>
  <a href="https://learn.microsoft.com/en-us/power-query/"><img src="https://img.shields.io/badge/Power_Query-217346?style=for-the-badge" alt="Power Query"></a>
  <a href="https://www.kaggle.com/datasets/vivek468/superstore-dataset-final"><img src="https://img.shields.io/badge/Kaggle_Dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"></a>
  <a href="PASTE_VIDEO_LINK_HERE"><img src="https://img.shields.io/badge/▶_Video_Explanation-FF0000?style=for-the-badge" alt="Video Explanation"></a>
</p>

## 📌 Overview
An interactive Power BI report on the Sample Superstore dataset that explores sales, profit, quantity and discount by category, region, segment and time. Built as Practical Report 1 for Red & White Skill Education.

## 🔄 Workflow
```mermaid
flowchart LR
    A[📄 CSV Data] --> B[🧹 Power Query] --> C[🗂️ Data Model] --> D[📊 Dashboard]
```

## 🛠️ Tools
| Tool | Used for |
|---|---|
| [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi) | Report and visuals |
| [Power Query](https://learn.microsoft.com/en-us/power-query/) | Data cleaning |
| [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) | Dataset source |
| [GitHub](https://github.com/) | Version control |

## 🧹 Data Preparation
1. Imported the CSV file and promoted headers
2. Set data types
3. Renamed `Row ID`, `Customer Name` and `Sub-Category`
4. Kept only Consumer and Corporate segments
5. Split `Order ID` by `-`
6. Removed `Row ID`, `Country` and `Postal Code`

## 📊 Report Pages
### Page 1: Overview
KPI cards, Region and Category slicers, Sales by Category and Profit by Region.

![Overview](screenshots/page1.png)

### Page 2: Sub Category and Segment
Sales by Sub Category (bar chart) and Sales by Segment (donut chart).

![Sub Category and Segment](screenshots/page2.png)

### Page 3: Order Details
Monthly sales chart and a detailed order table.

![Order Details](screenshots/page3.png)

## ✨ Features
- Ship Mode filter (Standard Class and Second Class)
- Region and Category slicers
- Visual interaction between the Region slicer and the discount card
- Bloom theme with a custom wallpaper

## 🚀 How to Open
1. Download or clone this repository.
2. Open `Superstore_Sales_Analysis_Dashboard.pbix` in Power BI Desktop.
3. Use the slicers to explore the data.

## 👩‍💻 Author
**Khevna Goyani**, BCA and Data Science student  
[GitHub](https://github.com/khevnagoyani-bit) · [LinkedIn](https://www.linkedin.com/in/khevnagoyani) · [Email](mailto:khevnagoyani@gmail.com)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8250C4,100:2a1650&height=100&section=footer" width="100%" alt="footer">
</p>
