# Online Retail Business Performance Dashboard

## 1. Project Overview

The **Online Retail Business Performance Dashboard** is an interactive business intelligence project developed using Microsoft Power BI. It analyses historical online retail transaction data to provide insights into revenue performance, product demand, order distribution across countries, and monthly sales trends.

The dashboard transforms raw transactional data into meaningful visualisations, enabling users to explore business performance and identify patterns that can support informed, data-driven decision-making.

## 2. Dataset

This project uses the [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail), obtained from the UCI Machine Learning Repository.

The dataset contains transactional records from a UK-based online retailer covering the period between **December 2010 and December 2011**.

### Dataset Fields

| Field | Description |
|---|---|
| `InvoiceNo` | Unique invoice or transaction number. |
| `StockCode` | Unique identifier assigned to each product. |
| `Description` | Description or name of the product. |
| `Quantity` | Number of units purchased in a transaction. |
| `InvoiceDate` | Date and time when the transaction occurred. |
| `UnitPrice` | Price per unit of the product. |
| `CustomerID` | Unique customer identification number. |
| `Country` | Country associated with the customer. |

## 3. Dashboard Features

The dashboard consists of **two interactive slicers and four data visualisations**, allowing users to explore different aspects of online retail performance.

### 3.1 Interactive Slicers

| Slicer | Function |
|---|---|
| **Year** | Filters dashboard data according to the selected year. |
| **Country** | Filters dashboard data according to the selected country. |

### 3.2 Data Visualisations

| Visualisation | Description |
|---|---|
| **Line Chart – Monthly Revenue Trends** | Displays monthly revenue performance, highlighting changes and patterns in revenue over time. |
| **Bar Chart – Top 10 Products** | Identifies the ten leading products based on their total quantity sold. |
| **Donut Chart – Orders by Top 5 Countries** | Illustrates the distribution of orders among the five countries with the highest order counts. |
| **Area Chart – Monthly Quantity Sold** | Shows changes in the total quantity of products sold across different months. |

## 4. Tools and Technologies

The following tools and technologies were used in developing the project:

- **Microsoft Power BI Desktop:** Dashboard development, data modelling, and visualisation.
- **Power Query:** Data cleaning, preparation, and transformation.
- **DAX (Data Analysis Expressions):** Creation of calculated measures for business performance analysis.
- **UCI Machine Learning Repository:** Source of the retail transaction dataset.

## 5. Business Questions Addressed

The dashboard was developed to explore the following business questions:

1. How does revenue change from month to month?
2. Which ten products generate the highest sales quantities?
3. Which five countries account for the largest number of orders?
4. How does product demand change over time?
5. How do revenue and product demand vary across different years and countries?

## 6. Project Objectives

The main objectives of this project are to:

- Analyse historical online retail transaction data.
- Examine monthly revenue and sales quantity trends.
- Identify products with the highest demand.
- Evaluate the geographical distribution of customer orders.
- Develop an interactive dashboard that facilitates the exploration of retail business performance.

## 7. Dashboard Preview

The following section provides a visual representation of the completed Power BI dashboard.

![Online Retail Business Performance Dashboard](Screenshots/dashboard-preview.png)

## 8. Project Limitations

The dataset provides transactional information but does not include product acquisition costs, inventory records, or marketing expenditure.

Consequently, the dashboard focuses on revenue, order distribution, product demand, and sales trends. It does not measure actual business profit, inventory turnover, or marketing return on investment.

## 9. Conclusion

This project demonstrates the application of business intelligence and data visualisation techniques in analysing online retail performance.

By combining interactive filters with multiple visualisations, the dashboard provides an accessible way to examine revenue trends, product demand, and geographical order distribution. It illustrates how historical transactional data can be transformed into useful business insights to support decision-making.

---

**Developed with Microsoft Power BI**
