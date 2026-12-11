# Power BI Sales Dashboard

An interactive **Sales Analytics Dashboard** built using Microsoft Power BI to monitor sales performance, explore customer and product trends, and analyse regional performance.

<p align="center">
  <img width="1280" height="792" alt="Power BI Sales Dashboard" src="https://github.com/user-attachments/assets/83ebd6a0-c3e5-4a55-b0cb-95bf9feee7de" />
</p>

## Table of Contents

- [Project Overview](#project-overview)
- [Dashboard Objectives](#dashboard-objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Dataset](#dataset)
- [Key Metrics](#key-metrics)
- [Data Modelling and Date Table](#data-modelling-and-date-table)
- [Analysis Areas](#analysis-areas)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Skills Demonstrated](#skills-demonstrated)
- [Limitations and Notes](#limitations-and-notes)
- [Future Improvements](#future-improvements)
- [Author](#author)

## Project Overview

This project transforms transaction-level sales data into an interactive report for exploring business performance. It uses Power Query for data preparation, DAX for calculations, and Power BI visuals for presenting key metrics and trends.

The report is intended as a practical sales-analysis portfolio project, demonstrating how business data can be organised and explored to support decision-making.

## Dashboard Objectives

The dashboard is designed to help answer questions such as:

- How much sales revenue has been generated?
- How many unique orders have been placed?
- What is the average order value?
- Which products, regions, and customer types contribute most to sales?
- How are sales distributed across payment methods and promotions?
- How do discounts, returns, and delivery information relate to sales performance?
- How does sales performance change over time?

## Tools and Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Report development and data visualisation |
| **Power Query** | Data import and transformation |
| **DAX** | Measures and date-related calculations |
| **Data Modelling** | Relationships between sales data and the calendar table |

## Dataset

The report uses a sales table containing transaction, customer, product, and delivery information.

| Category | Columns |
|---|---|
| Transaction | `Date`, `OrderID`, `OrderDate` |
| Product and sales | `Product`, `Quantity`, `UnitPrice`, `Total Sales`, `Discount` |
| Geography | `Region`, `StoreLocation`, `RegionManager` |
| Customer | `CustomerName`, `CustomerType` |
| Sales team | `Salesperson` |
| Payment and promotion | `PaymentMethod`, `Promotion` |
| Returns and delivery | `Returned`, `ShippingCost`, `DeliveryDate` |

> **Dataset note:** The repository currently contains the Power BI report file. The dataset source, record count, date coverage, and refresh process have not been documented.

## Key Metrics

The dashboard's core sales measures can be defined as follows. These examples assume the table is named `Sales`.

| Metric | Business meaning |
|---|---|
| **Total Sales** | Sum of recorded transaction sales |
| **Total Orders** | Number of unique order IDs |
| **Average Order Value (AOV)** | Average sales value per unique order |

### DAX Measures

**Total Sales**
```dax
Total Sales =
SUM(Sales[Total Sales])
```

**Total Orders**
```dax
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

**Average Order Value**
```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

> **Profit metrics:** Total Profit and Profit Margin should only be included if the model contains a valid profit or cost field. The listed dataset columns do not currently identify one.

## Data Modelling and Date Table

A separate calendar table supports consistent time-based analysis. The calendar table can include:

- Date, Year, Quarter
- Month Number, Month Name, Year-Month
- Week Number and Weekday
- Weekend indicator
- Month Start

Recommended modelling steps:

1. Generate the calendar table using the minimum and maximum dates in the sales data.
2. Mark it as the Date table in Power BI.
3. Create a relationship between the calendar date and the primary sales date.
4. Sort Month Name by Month Number and Year-Month by a chronological sort column.
5. Use calendar fields in date-based visuals and slicers.

If the report analyses multiple date fields such as `Date`, `OrderDate`, and `DeliveryDate`, define the primary date relationship and configure additional relationships where required.

## Analysis Areas

The available fields support analysis across the following business dimensions:

- **Sales trends:** performance by year, quarter, month, and date.
- **Regional performance:** sales by region and store location.
- **Product performance:** sales and quantity by product.
- **Customer analysis:** sales by customer and customer type.
- **Sales team performance:** salesperson and region manager comparisons.
- **Payment analysis:** order distribution by payment method.
- **Promotions and discounts:** sales associated with promotions and discounts.
- **Returns and delivery:** returned transactions, shipping costs, and delivery dates.

The exact visuals and page layout can be explored in the Power BI report.

## Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- Access to the data source used by the report, if Power BI requests it during refresh

### Open the Report

1. Clone or download this repository.
2. Open `sales.pbix` in Power BI Desktop.
3. If prompted, configure the required data source.
4. Refresh the data if the source is available.
5. Explore the report using its visuals, filters, and slicers.

### Clone the Repository

```bash
git clone https://github.com/Ansh-Gusain/PowerBISalesDashboard.git
```

## Repository Structure

```text
PowerBISalesDashboard/
└── sales.pbix    # Power BI report and data model
```

## Skills Demonstrated

- Data analysis and business KPI definition
- Data cleaning and transformation using Power Query
- Data modelling and calendar table creation
- DAX measure development
- Time-based sales analysis
- Interactive dashboard design and data visualisation
- Communicating business performance through data

## Limitations and Notes

- The repository currently provides the `sales.pbix` report; the source dataset is not separately documented.
- Dataset provenance, row count, and date range should be added when confirmed.
- Profit-related metrics require suitable cost or profit data and a clearly defined calculation.
- The DAX snippets above are examples and should be aligned with the final Power BI model.

## Future Improvements

- Add an executive summary with key findings and business recommendations.
- Include month-over-month and year-over-year comparisons.
- Add drill-through pages for product, region, and customer analysis.
- Add return-rate and delivery-performance measures.
- Document the dataset source, data preparation steps, and refresh process.
- Add screenshots of additional report pages.

## Author

**Ansh Gusain**

- [GitHub Profile](https://github.com/Ansh-Gusain)
- [Power BI Sales Dashboard Repository](https://github.com/Ansh-Gusain/PowerBISalesDashboard)
