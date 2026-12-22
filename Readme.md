# Retail Sales & Profitability Analytics

## Project Overview

Retail Sales & Profitability Analytics is an end-to-end data analytics project focused on analyzing retail transaction data to identify sales trends, evaluate business performance and discover factors affecting profitability.

The project uses **Microsoft Excel for data preparation, MySQL for data analysis and Microsoft Power BI for interactive data visualization** to transform raw retail data into meaningful business insights.

## Project Objectives

- Analyze overall retail sales and profitability.
- Identify high-performing and loss-making product categories.
- Compare sales and profit across regions and states.
- Understand customer segment performance.
- Analyze yearly and monthly sales trends.
- Investigate the relationship between discounts and profitability.
- Build an interactive dashboard for business performance monitoring.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dataset inspection and preparation |
| MySQL 8.0 | Database management and SQL analysis |
| Microsoft Power BI | Interactive dashboard and visualization |
| DAX | Calculated measures and KPIs |
| Git & GitHub | Version control and documentation |

## Dataset Description

The project uses the Sample Superstore retail dataset containing **9,994 transaction records** covering 2014–2017.

The dataset includes:

- Order ID, Order Date and Ship Date
- Customer Name and Segment
- Product Category and Sub-Category
- Region, State and City
- Sales, Quantity and Discount
- Profit and Shipping Information

### Data Validation

MySQL was used to verify the imported dataset.

| Validation | Result |
|---|---:|
| Total Records | 9,994 |
| Missing Order Dates | 0 |
| Missing Ship Dates | 0 |
| First Order Date | 2014-01-03 |
| Last Order Date | 2017-12-30 |

All 9,994 records were retained during date correction and validation.

## SQL Analysis

MySQL was used to perform 10 business-oriented analytical queries.

The queries use SQL concepts including:

- Aggregate functions: SUM(), COUNT(), MIN(), MAX()
- GROUP BY and ORDER BY
- DISTINCT
- ROUND()
- HAVING
- Date functions: YEAR(), MONTH(), MONTHNAME()
- Conditional aggregation and calculated profit margins

### Business Questions and SQL Queries

#### 1. Overall Business Performance

Analyzes total sales, profit, unique orders, quantity sold and average order value.

```sql
SELECT
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    COUNT(DISTINCT `Order ID`) AS total_orders,
    SUM(Quantity) AS total_quantity,
    ROUND(
        SUM(Sales) / COUNT(DISTINCT `Order ID`), 2
    ) AS average_order_value
FROM orders;
```

#### 2. Sales and Profit by Category

Compares category-wise sales, profit, quantity and profit margins.

```sql
SELECT
    Category,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    SUM(Quantity) AS total_quantity,
    ROUND(
        SUM(Profit) / SUM(Sales) * 100, 2
    ) AS profit_margin
FROM orders
GROUP BY Category
ORDER BY total_sales DESC;
```

#### 3. Regional Sales and Profit

Evaluates sales, profit, order count and profitability across regions.

```sql
SELECT
    Region,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    COUNT(DISTINCT `Order ID`) AS total_orders,
    ROUND(
        SUM(Profit) / SUM(Sales) * 100, 2
    ) AS profit_margin
FROM orders
GROUP BY Region
ORDER BY total_sales DESC;
```

#### 4. Top 10 Profitable Products

Identifies the ten products generating the highest total profit.

```sql
SELECT
    `Product Name`,
    Category,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit
FROM orders
GROUP BY `Product Name`, Category
ORDER BY total_profit DESC
LIMIT 10;
```

#### 5. Top 10 Loss-Making Products

Identifies products generating negative profit.

```sql
SELECT
    `Product Name`,
    Category,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit
FROM orders
GROUP BY `Product Name`, Category
HAVING SUM(Profit) < 0
ORDER BY total_profit ASC
LIMIT 10;
```

#### 6. Yearly Sales and Profit Trends

Analyzes annual sales, profit, order count and profit margins.

```sql
SELECT
    YEAR(`Order Date`) AS order_year,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    COUNT(DISTINCT `Order ID`) AS total_orders,
    ROUND(
        SUM(Profit) / SUM(Sales) * 100, 2
    ) AS profit_margin
FROM orders
GROUP BY YEAR(`Order Date`)
ORDER BY order_year;
```

#### 7. Monthly Sales and Profit Trends

Analyzes monthly sales and profit aggregated across all four years.

```sql
SELECT
    MONTH(`Order Date`) AS month_number,
    MONTHNAME(`Order Date`) AS month_name,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit
FROM orders
GROUP BY
    MONTH(`Order Date`),
    MONTHNAME(`Order Date`)
ORDER BY month_number;
```

#### 8. Customer Segment Analysis

Compares sales, profit, order count, quantity and profit margins across customer segments.

```sql
SELECT
    Segment,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    COUNT(DISTINCT `Order ID`) AS total_orders,
    SUM(Quantity) AS total_quantity,
    ROUND(
        SUM(Profit) / SUM(Sales) * 100, 2
    ) AS profit_margin
FROM orders
GROUP BY Segment
ORDER BY total_sales DESC;
```

#### 9. Discount Impact on Profitability

Examines how different discount levels relate to sales and profitability.

```sql
SELECT
    Discount,
    COUNT(*) AS total_records,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    ROUND(
        SUM(Profit) / SUM(Sales) * 100, 2
    ) AS profit_margin
FROM orders
GROUP BY Discount
ORDER BY Discount;
```

#### 10. State-wise Sales and Profit Analysis

Identifies high-performing and loss-making states.

```sql
SELECT
    State,
    ROUND(SUM(Sales), 2) AS total_sales,
    ROUND(SUM(Profit), 2) AS total_profit,
    COUNT(DISTINCT `Order ID`) AS total_orders,
    ROUND(
        SUM(Profit) / SUM(Sales) * 100, 2
    ) AS profit_margin
FROM orders
GROUP BY State
ORDER BY total_sales DESC;
```

## Power BI Dashboard

An interactive two-page dashboard was developed using Microsoft Power BI.

### Page 1 – Executive Overview

Key Performance Indicators:
- Total Sales
- Total Profit
- Total Orders
- Profit Margin

Visualizations:
- Sales by Category
- Profit by Region
- Monthly Sales Trend
- Profit by Category

Interactive Filters:
- Region
- Category
- Year

### Page 2 – Detailed Analysis

Visualizations:
- Sales by Customer Segment
- Profit by State (Top 10)
- Discount vs Profit
- Yearly Sales and Profit

Interactive Filters:
- Region
- Year

## Key Business Findings

### Overall Performance

| Metric | Result |
|---|---:|
| Total Sales | $2,297,201.07 |
| Total Profit | $286,397.79 |
| Total Orders | 5,009 |
| Total Quantity Sold | 37,873 |
| Average Order Value | $458.61 |
| Overall Profit Margin | 12.47% |

### Category Performance

| Category | Sales | Profit | Profit Margin |
|---|---:|---: