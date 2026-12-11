# Power BI Sales Dashboard

An interactive sales analytics dashboard built with **Microsoft Power BI** to explore sales performance, order trends, customer segments, products, regions, and payment behaviour. The project focuses on turning raw sales records into useful business insights through data modelling, DAX measures, and interactive report visuals.

## Project Overview

The dashboard uses a sales dataset containing transaction-level information. It is designed to help users answer questions such as:

- How much revenue has the business generated?
- How many orders have been placed?
- What is the average value of an order?
- Which regions, products, and customer types contribute to sales?
- How do discounts, promotions, returns, and shipping costs relate to sales performance?
- How does sales performance change over time?

The Power BI report file is available in this repository as **`sales.pbix`**.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Report creation, data modelling, and visualisation |
| Power Query | Data import and preparation |
| DAX | Measures, calculated columns, and date calculations |
| Data modelling | Relationships between the sales data and calendar table |

## Dataset

The report is built around a sales table with the following fields:

| Column | Description |
|---|---|
| `Date` | Sales transaction date |
| `Region` | Region associated with the sale |
| `Product` | Product sold |
| `Quantity` | Number of units sold |
| `UnitPrice` | Price per unit |
| `StoreLocation` | Store or sales location |
| `CustomerType` | Customer segment/type |
| `Discount` | Discount applied to the transaction |
| `Salesperson` | Salesperson associated with the sale |
| `Total Sales` | Total sales value recorded for the transaction |
| `PaymentMethod` | Payment method used |
| `Promotion` | Promotion associated with the transaction |
| `Returned` | Indicates whether the order/product was returned |
| `OrderID` | Unique order identifier |
| `CustomerName` | Customer name |
| `ShippingCost` | Shipping cost |
| `OrderDate` | Date the order was placed |
| `DeliveryDate` | Date the order was delivered |
| `RegionManager` | Manager responsible for the region |

> **Note:** The exact source, row count, date coverage, and refresh method are not documented in the repository. Update this section if you want to publish those details.

## Key Performance Indicators (KPIs)

The report includes the following core business measures:

| KPI | Description |
|---|---|
| **Total Sales** | Total revenue generated from sales |
| **Total Profit** | Total profit, where the required cost/profit inputs are available in the model |
| **Profit Margin** | Profit expressed as a percentage of sales |
| **Total Orders** | Number of orders |
| **Average Order Value (AOV)** | Average sales value per order |

### Example DAX Measures

The following are example definitions. Adjust table and column names to match the final model and business rules.

```dax
Total Sales =
SUM(Sales[Total Sales])
```

```dax
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

**Profit and Profit Margin:** These measures depend on the availability and definition of cost data. If the model contains a profit column, a basic implementation is:

```dax
Total Profit =
SUM(Sales[Profit])
```

```dax
Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

If there is no profit or cost field in the dataset, do not use these example measures until a valid profit calculation is defined.

## Date Table

A dedicated calendar table can support consistent time-based analysis. The calendar table is generated from the minimum and maximum dates in the sales data and can include:

- Date
- Year
- Quarter
- Month Number
- Month Name
- Year-Month
- Week Number
- Day / weekday
- Weekend indicator
- Month Start

For accurate time-based reporting:

1. Create the calendar table using the date range in the sales table.
2. Mark it as the model's **Date table** in Power BI.
3. Create a relationship between the calendar date and the appropriate sales date column.
4. Sort **Month Name** by **Month Number** and **Year-Month** by a chronological sort column.
5. Use the calendar fields in time-based visuals and slicers.

If the model uses more than one date column (for example, `Date`, `OrderDate`, and `DeliveryDate`), choose the primary reporting date and configure additional relationships as needed.

## Report Analysis Areas

The dataset supports analysis across these business dimensions:

- **Time:** sales by year, quarter, month, and date.
- **Geography:** sales by region and store location.
- **Products:** product-level sales and quantity analysis.
- **Customers:** customer type and customer-level sales.
- **Sales team:** salesperson and region manager performance.
- **Payments:** distribution of orders by payment method.
- **Promotions and discounts:** sales associated with offers and discount levels.
- **Returns and delivery:** returned transactions, shipping costs, and order/delivery dates.

These are analysis areas supported by the available fields; the exact visuals and page layout depend on the report inside the PBIX file.

## How to Open the Project

1. Download or clone this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open the `sales.pbix` file.
4. If Power BI prompts for a data source, configure the required source connection and refresh the data.
5. Explore the report pages, filters, slicers, and visuals.
6. To inspect or modify the model, open **Model view**. To edit measures, use the **Data** or **Model** view.

### Clone the Repository

```bash
git clone https://github.com/Ansh-Gusain/PowerBISalesDashboard.git
```

Then open `sales.pbix` in Power BI Desktop.

## Repository Structure

```text
PowerBISalesDashboard/
└── sales.pbix       # Power BI report and data model
```

## Skills Demonstrated

- Data analysis and business KPI definition
- Data preparation and transformation with Power Query
- Data modelling and calendar table creation
- DAX measure development
- Time-based analysis
- Interactive data visualisation
- Translating sales data into business-focused analysis

## Future Improvements

Potential enhancements for a future version include:

- Add a clear executive summary page with key business insights.
- Add year-over-year and month-over-month sales comparisons.
- Include drill-through pages for product, region, and customer analysis.
- Add dedicated return-rate and delivery-performance KPIs.
- Document the data source, refresh process, and data-quality checks.
- Add screenshots of the report pages to this README.

## Author

**Ansh Gusain**

- GitHub: [Ansh-Gusain](https://github.com/Ansh-Gusain)
- Project: [Power BI Sales Dashboard](https://github.com/Ansh-Gusain/PowerBISalesDashboard)

---

If you find this project useful, feel free to explore the PBIX report and share suggestions for improvement.
<img width="772" height="478" alt="image" src="https://github.com/user-attachments/assets/5660544d-d03c-441e-9731-6d929fb08646" />

