Data Warehouse Analytics – SQL Data Analytics Project
Project Overview
This project explores and analyzes a data warehouse using Microsoft SQL Server and T-SQL. It uses the DataWarehouseAnalytics database and its Gold-layer tables to understand customers, products, sales, and business performance.

The project progresses from database exploration and basic business metrics to advanced analytical SQL techniques and reusable reporting views.
Objectives
- Explore database tables, columns, and Gold-layer data.
- Understand customer, product, and sales dimensions.
- Analyze the available sales date range and customer age range.
- Calculate key business metrics such as sales, quantity, orders, products, and customers.
- Analyze business performance by country, gender, category, customer, and product.
- Identify top- and low-performing products and customers.
- Apply advanced SQL techniques to analyze trends, cumulative performance, and segmentation.
- Build reusable customer and product reporting views.
Database and Tables
Database: DataWarehouseAnalytics

The scripts use these Gold-layer tables:
Table	Purpose
gold.fact_sales	Sales transactions, including orders, products, customers, dates, quantities, and sales amounts
gold.dim_customers	Customer details, including names, country, gender, and birthdate
gold.dim_products	Product details, including product name, category, subcategory, and cost
Project Workflow
1. Database Exploration
Explore the database objects and inspect table columns.
- INFORMATION_SCHEMA.TABLES – lists database tables.
- INFORMATION_SCHEMA.COLUMNS – inspects the columns of dim_customers.
2. Dimension Exploration
Explore descriptive information in the dimension tables.
- Distinct customer countries from gold.dim_customers.
- Distinct product categories, subcategories, and product names from gold.dim_products.
3. Date Exploration
Analyze the date coverage and customer age range.
- First and last order dates.
- Sales date range in years and months.
- Youngest and oldest customer birthdates and calculated ages.
4. Measure Exploration
Calculate the main business metrics:
- Total sales.
- Total quantity sold.
- Average selling price.
- Total distinct orders.
- Total products.
- Total customers.
- Customers who have placed an order.
A combined business metrics query uses UNION ALL to return multiple measures in one result.
5. Magnitude Analysis
Measure business activity across different dimensions:
- Customers by country.
- Customers by gender.
- Products by category.
- Average product cost by category.
- Revenue by product category.
- Revenue by customer.
- Quantity of items sold by country.
6. Ranking Analysis
Use sorting and ranking logic to identify:
- Top five products by revenue.
- Five lowest-revenue products.
- Top ten customers by revenue.
- Three customers with the fewest distinct orders.
SQL techniques include TOP, ORDER BY, GROUP BY, and ROW_NUMBER().
7. Advanced Data Analytics
Change Over Time
Analyze yearly and monthly sales performance using:
- Total sales.
- Distinct customers.
- Total quantity sold.
Techniques: YEAR(), DATETRUNC(), SUM(), and COUNT(DISTINCT ...).
Cumulative Analysis
Calculate sales over time and analyze:
- Monthly or yearly sales totals (the supplied script groups this calculation by year).
- Running total of sales.
- Moving average of selling price.
Techniques: aggregate subqueries and window functions such as SUM() OVER() and AVG() OVER().
Performance Analysis
Compare yearly product sales against:
- The product's average sales across years.
- Its previous year's sales.
Techniques: AVG() OVER(PARTITION BY ...), LAG(), and CASE.
Part-to-Whole Analysis
Calculate each product category's sales contribution to overall sales.

The analysis returns category sales, overall sales, and percentage of total sales.

Techniques: SUM() OVER(), CAST(), ROUND(), and CONCAT().
Data Segmentation
Group products into cost ranges and count the products in each range.

Group customers according to spending and customer-history rules:
- VIP: at least 12 months of history and spending above 5,000.
- Regular: at least 12 months of history and spending of 5,000 or less.
- New: less than 12 months of history.
The customer segmentation query in the supplied script should be reviewed against these written rules: its current CASE conditions classify some customers differently.
Reporting Views
The project includes two reporting-view scripts.
1. Customer Report – gold.report_customers
Purpose: Consolidate customer-level information, purchasing behavior, and customer KPIs into a reusable report.

The view is designed to include:
- Customer key, number, and name.
- Customer age and age group.
- Customer segment.
- Last order date and recency in months.
- Total distinct orders.
- Total sales.
- Total quantity purchased.
- Total distinct products purchased.
- Customer lifespan in months.
- Average order value.
- Average monthly spend.
The query is organized into two CTEs:
1. base_query – joins sales transactions with customer details.
2. customer_aggregation – aggregates transaction data at customer level.
The final query derives age groups, customer segments, recency, and spending KPIs.
2. Product Report – gold.report_products
Purpose: Consolidate product details, sales performance, and product-level KPIs into a reusable report.

The supplied product-report script is designed to include:
- Product key and name.
- Category and subcategory.
- Product cost.
- Last order date and recency.
- Product performance segment.
- Total distinct orders.
- Total distinct customers.
- Total sales.
- Total quantity sold.
- Average selling price.
- Average order revenue.
- Average monthly revenue.
The query is organized into:
1. base_query – joins sales transactions with product details.
2. product_aggregation – calculates product-level metrics.
3. Final query – derives product segments, recency, and revenue KPIs.
SQL Skills and Concepts Used
Area	SQL concepts
Database exploration	INFORMATION_SCHEMA.TABLES, INFORMATION_SCHEMA.COLUMNS
Filtering and sorting	WHERE, ORDER BY, DISTINCT
Aggregation	SUM, AVG, MIN, MAX, COUNT
Grouping	GROUP BY, HAVING (available for further analysis)
Joins	LEFT JOIN
Combining results	UNION ALL
Conditional logic	CASE WHEN
Date analysis	YEAR, DATEDIFF, GETDATE, DATETRUNC
Ranking	TOP, ROW_NUMBER
Window functions	SUM() OVER, AVG() OVER, LAG
CTEs	WITH ... AS
Subqueries	Derived tables
Reporting	CREATE VIEW
Calculations	CAST, ROUND, NULLIF, CONCAT
Running the Project
1. Open SQL Server Management Studio (SSMS).
2. Connect to the SQL Server instance containing the project database.
3. Select or open the DataWarehouseAnalytics database.
4. Run the exploration and analysis queries in logical sections.
5. Run each reporting-view definition separately.
6. Refresh the database's Views folder in Object Explorer after creating a view.
7. Query the reporting views to inspect their results.
Example:
USE DataWarehouseAnalytics;
GO

SELECT *
FROM gold.report_customers;

SELECT *
FROM gold.report_products;
In SQL Server, CREATE VIEW must be the first statement in its batch. Use GO to separate preceding statements from the view definition. If a view already exists, use CREATE OR ALTER VIEW.
Important Validation Notes
The README documents the supplied SQL scripts; it does not claim that every query has been executed successfully or that all business rules have been validated.

Before treating the reports as final:
- Check the product cost-range condition: the supplied BETWEEN 500 AND 100 range has its boundaries reversed.
- Check the customer segmentation conditions against the written VIP, Regular, and New definitions.
- Check the product segment thresholds: > 50000 and >= 50000 make the second condition apply only at exactly 50,000.
- Confirm whether the cumulative-analysis query should be grouped by month or year; the supplied query uses year.
- Review integer division and zero-denominator handling in average calculations.
- Confirm the age calculation if exact age as of today is required; DATEDIFF(YEAR, ...) alone can overstate age before the birthday in the current year.
- Check the final customer and product view definitions in SSMS and validate their output.
Project Outcome
The project demonstrates an end-to-end SQL analytics workflow: exploring a data warehouse, calculating business metrics, analyzing trends and performance, segmenting customers and products, and preparing reusable customer and product reporting views.
Tools: Microsoft SQL Server, SQL Server Management Studio (SSMS), T-SQL
Database: DataWarehouseAnalytics
Schema: gold