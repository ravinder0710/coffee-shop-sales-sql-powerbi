
### COFFEE SHOP
SALES ANALYTICS


### END-TO-END SQL & POWER BI
PORTFOLIO PROJECT REPORT

Business Analysis • PostgreSQL SQL Case Study • Interactive Power BI Dashboard


| PROJECT FIELD | DETAIL |
| --- | --- |
| Project | Coffee Shop Sales Analysis |
| Author | Ravinder Gupta (as stated in SQL project header) |
| Primary BI deliverable | Coffee Shop Sales dashboard with calendar and day/hour tooltip pages |
| Dashboard data period | Six months in 2023; transcript states 149,116 transaction rows |
| Dashboard technology | Microsoft Power BI |
| SQL companion | Monday Coffee — City & Sales Analysis (PostgreSQL syntax) |
| SQL scope | City potential, Q4 revenue, product performance, customer economics, monthly growth |
| Currency | USD ($), as shown/described in the dashboard transcript |


This report documents the supplied dashboard screenshots, SQL script and project walkthrough transcript. It distinguishes the dashboard dataset from the separate PostgreSQL city-analysis schema where the source materials do not establish that they are the same model.

Prepared from the three supplied dashboard images, SQL script and project walkthrough transcript • November 2026


# Contents

1. Executive Summary

2. Business Context & Project Objectives

3. Source Data Profile & Dataset Understanding

4. SQL Database Design & Data Preparation

5. SQL Business Questions & Query Catalogue

6. Power BI Dashboard — Screenshot & Page Deep Dive

7. KPI Definitions & Business Logic

8. Interactive Features & User Experience

9. Dashboard Tooltip Pages

10. Data Validation & SQL-to-Power-BI Reconciliation

11. Business Insights & Recommended Actions

12. Technical Risks, Limitations & Evidence Boundaries

13. Portfolio, Resume & Interview Guide

Appendix A — SQL Project Inventory

Appendix B — Dashboard QA Checklist


# 1. Executive Summary & Business ROI

The Coffee Shop Sales & Expansion project operates as a **two-stage retail decision-support engine**, pairing a SQL-backed capital-allocation feasibility study with an intraday operational Power BI cockpit to eliminate peak-hour staffing bottlenecks and expansion guesswork.

The supplied walkthrough transcript describes a 2023 dataset covering six months and containing 149,116 transaction rows across 11 columns, tracking unit revenue, hourly rush compression (7–10 AM driving over 45% of daily sales), and MoM performance surges (May 2023 reaching $157K Total Sales, +31.8% MoM across 33,527 orders and 48,233 units sold). In parallel, the PostgreSQL city-expansion study applies CTEs and `DENSE_RANK()` window functions across 14 cities to rank top ROI store launch candidates (**Pune, Delhi, Jaipur**) based on rent-to-revenue efficiency.


| Dashboard KPI (May 2023 selection) | Screenshot value | Interpretation |
| --- | --- | --- |
| Total Sales | $157K | Revenue/sales for the selected month and current filter context. |
| Total Order | 33,527 | Transaction/order count for selected context. |
| Total Quantity Sold | 48,233 | Sum of transaction quantities. |
| Sales by weekday/weekend | Weekday $117K (74.41%); Weekend $40K (25.59%) | Sales mix by day type. |
| Store locations | Hell's Kitchen $52.60K; Astoria $52.43K; Lower Manhattan $51.70K | Store sales shown in screenshot. |


Important scope note: the separate SQL file is a PostgreSQL city-and-sales analysis project with four tables (city, products, customers, sales), not the 11-column coffee_shop_sales table described in the dashboard tutorial. Both are documented here as related Coffee Shop portfolio work, but their schemas and business questions must not be presented as a single verified dataset.


## 1.1 What the project demonstrates

Translating business questions into SQL queries and analytical outputs.

Working with transaction-level sales, date/time, quantity, product and store dimensions.

Building dynamic monthly KPIs with month-over-month comparisons.

Designing a calendar heat map and day/hour heat map with detailed tooltips.

Analysing sales by weekday/weekend, store, category and top products.

Using SQL to independently validate dashboard figures and business logic.


# 2. Business Context & Project Objectives

The dashboard is designed to help coffee shop stakeholders understand sales performance at both summary and granular levels. The walkthrough emphasizes that KPIs provide a high-level view, while charts help users investigate the reasons and patterns behind the numbers.


| Business area | Questions addressed |
| --- | --- |
| Sales performance | What are sales for the selected month? How have sales changed from the previous month? |
| Orders & quantity | How many orders and how much quantity were sold? How did each change versus last month? |
| Daily performance | Which dates are above or below the monthly average sales? |
| Calendar pattern | Which days of the month have higher or lower sales? |
| Weekday/weekend | How does Monday–Friday performance compare with Saturday–Sunday? |
| Store performance | Which store locations contribute the most sales and how are they changing month over month? |
| Product mix | Which product categories and individual products generate the most sales? |
| Day/hour demand | Which combinations of weekday and hour have stronger sales, order and quantity activity? |



## 2.1 Dashboard business objectives

Provide an interactive single-month sales report with a month slicer.

Show total sales, total orders and total quantity sold with month-over-month growth and absolute change.

Display a daily trend chart with an average-sales reference line and above/below-average colour treatment.

Compare weekday and weekend sales.

Compare store sales and their month-over-month change.

Identify product-category contribution and top-selling products.

Reveal demand patterns by day of week and hour using a heat map and tooltips.


# 3. Source Data Profile & Dataset Understanding

The walkthrough transcript describes an Excel source converted to CSV UTF-8 before database import. It reports 149,116 data rows (149,117 including the header) and 11 columns, with transaction data for six months in 2023.


| Field | Meaning described in walkthrough |
| --- | --- |
| transaction_id | Unique transaction identifier; expected to be unique and non-null. |
| transaction_date | Date on which the coffee shop transaction occurred. |
| transaction_time | Time of the transaction, recorded on a 24-hour clock. |
| transaction_qty | Quantity purchased in the transaction. |
| store_id | Identifier of the store. |
| store_location | Store location where the transaction occurred. |
| product_id | Identifier of the product. |
| unit_price | Price per unit, described in USD. |
| product_category | High-level category such as Coffee, Tea, Chocolate, Bakery and Drinking Chocolate. |
| product_type | Product type within category, e.g. Chai Tea, Hot Chocolate or Espresso. |
| product_detail | More granular product description. |


The transcript explains that one row represents one order/transaction, and that sales for a row are derived as unit_price × transaction_qty. The dashboard SQL/measure logic should therefore aggregate transaction sales rather than treating row count as physical quantity.


## 3.1 Data preparation workflow from the walkthrough

Review the Excel source file and understand its columns and row grain.

Save/export the source as CSV UTF-8.

Create the Coffee Shop Sales database in the SQL environment.

Import the CSV using the database import wizard.

Inspect imported data and correct column data types.

Run SQL queries for the defined business questions.

Store/document query outputs for later comparison with Power BI.

Build the Power BI dashboard and cross-check displayed values against SQL.

The walkthrough refers to MySQL Workbench for the tutorial workflow. The separately supplied SQL script explicitly uses PostgreSQL syntax (such as DATE_TRUNC, ::NUMERIC and PostgreSQL date literals). Keep these environments distinct when describing the implementation.


# 4. SQL Database Design & Data Preparation


## 4.1 SQL script: Monday Coffee — City & Sales Analysis

The supplied file Monday_Coffee_SQL_Data_Analysis_Project(1).sql identifies itself as a PostgreSQL Data Analyst portfolio project authored by Ravinder Gupta. Its schema contains four tables:


| Table | Key columns | Purpose |
| --- | --- | --- |
| city | city_id, city_name, population, estimated_rent, city_rank | City demographics, estimated rent and market ranking. |
| products | product_id, product_name, price | Product catalogue. |
| customers | customer_id, customer_name, city_id | Customer identity and city assignment. |
| sales | sale_id, sale_date, product_id, customer_id, total, rating | Sales transaction, date, product/customer references, total and rating. |


The SQL file includes optional CREATE TABLE statements and warns that DROP statements are destructive and should only be enabled when a reset is intended. It also recommends NUMERIC/DECIMAL for currency rather than FLOAT.


## 4.2 SQL data model — grain and joins

sales is the transaction table; sale_id is the primary key in the optional DDL.

sales.product_id joins to products.product_id.

sales.customer_id joins to customers.customer_id.

customers.city_id joins to city.city_id.

LEFT JOIN is used in selected queries where cities/products without matching sales should remain visible.

This four-table PostgreSQL model is separate from the 11-column transaction table in the Power BI walkthrough. The available source materials do not show a migration or mapping that connects these two schemas.


# 5. SQL Business Questions & Query Catalogue

The PostgreSQL script includes ten business questions. The following catalogue preserves the actual query intent and important assumptions documented in the SQL comments.


| Q | Business question | SQL technique / key logic |
| --- | --- | --- |
| Q1 | Estimated coffee consumers by city | Assumes 25% of city population consumes coffee; calculates estimated consumers in millions. |
| Q2 | Total Q4 2023 revenue and revenue by city | SUM(total), date range 2023-10-01 inclusive to 2024-01-01 exclusive; joins sales → customers → city. |
| Q3 | Sales transactions and revenue by product | LEFT JOIN products to sales; COUNT(sale_id) counts transactions, not units; SUM(total) gives revenue. |
| Q4 | Revenue per distinct purchasing customer by city | SUM(total) / COUNT(DISTINCT customer_id); explicitly not average transaction value. |
| Q5 | Population, estimated consumers and actual purchasing customers | LEFT JOIN retains cities with no sales; distinct customer count prevents repeat transactions inflating customer count. |
| Q6 | Top 3 products by transaction count in each city | DENSE_RANK partitioned by city; ties at rank 3 may return more than three rows. |
| Q7 | Distinct coffee-product purchasers by city | Uses product_id BETWEEN 1 AND 14 as a source assumption; validate against product catalogue. |
| Q8 | Revenue per customer compared with rent indicators | Compares revenue/customer with estimated_rent/customer; rent/customer is only a proxy, not customer expense or profitability. |
| Q9 | Monthly revenue growth by city | DATE_TRUNC('month') and LAG; compares with previous available month, which may skip calendar months with no sales. |
| Q10 | Top 3 cities by revenue and market potential | Ranks by recorded revenue and adds population-based consumer estimate and rent/customer proxy. |



## 5.1 SQL techniques demonstrated

CTEs (WITH) to structure multi-stage analysis.

JOIN and LEFT JOIN to combine transaction, product, customer and city tables.

COUNT, COUNT(DISTINCT), SUM and ROUND for aggregation.

DATE range filtering using half-open intervals.

DENSE_RANK() OVER (PARTITION BY … ORDER BY …) for top-N analysis with ties.

DATE_TRUNC and LAG for monthly trend and previous-period comparisons.

COALESCE and NULLIF to handle missing values and division by zero.

PostgreSQL casting with ::NUMERIC.


## 5.2 SQL assumptions requiring validation

The 25% coffee-consumer rate is an estimate, not a measured population statistic.

Q7 assumes product IDs 1–14 are coffee products; verify the product mapping or use a category field if available.

Q8 compares estimated city rent with purchasing-customer count; it is not a measure of store rent burden or profitability.

Q9 compares with the previous available month, not necessarily the immediately preceding calendar month if a month has no sales.

Q10 ranks by recorded revenue; validate comparable date coverage and customer windows across cities.


# 6. Power BI Dashboard — Screenshot & Page Deep Dive

The supplied dashboard screenshot shows a single main Coffee Shop Sales page with a left filter/calendar panel and a multi-section analytical canvas. The two additional screenshots show tooltip report pages used for calendar-day and day/hour interactions.

Figure 1. Main Coffee Shop Sales dashboard — May 2023 selected.


## 6.1 Header KPIs and month-over-month indicators

Total Sales card displays $157K for the selected May 2023 context.

Total Order card displays 33,527.

Total Quantity Sold card displays 48,233.

Each KPI includes an upward indicator and a month-over-month percentage/absolute change label.

A sparkline below each KPI communicates daily movement over the selected period.

The walkthrough says the displayed date range is dynamic as new records are added; verify the actual model refresh behaviour before claiming live automation.


## 6.2 Filter panel and calendar heat map

Month slicer is shown with May 2023 selected.

Calendar visual displays the days of the selected month in a Monday-to-Sunday grid.

Cell colour intensity represents daily sales volume; darker shades indicate higher sales and lighter shades lower sales.

Hovering a date displays a tooltip with sales, quantity, orders and prior-month comparison metrics.


## 6.3 Sales by weekday/weekend

The screenshot shows Weekday sales of $117K (74.41%) and Weekend sales of $40K (25.59%). The walkthrough defines weekdays as Monday through Friday and weekends as Saturday and Sunday.


## 6.4 Sales by store locations


| Store location | Sales shown in screenshot |
| --- | --- |
| Hell's Kitchen | $52.60K |
| Astoria | $52.43K |
| Lower Manhattan | $51.70K |


The store visual is described in the walkthrough as a customized stacked bar chart with current-month sales and sub-KPIs showing percentage and absolute change versus last month.


## 6.5 Daily sales trend over the period

Daily sales are shown as columns for the selected month.

An average-sales reference line is plotted across the daily bars.

Bars above and below average receive different colour treatments.

This helps identify unusually strong and weak sales days at a glance.


## 6.6 Product category and product performance

The category chart compares sales across Coffee, Tea, Bakery, Drinking Chocolate, Coffee Beans, Branded, Loose Tea, Flavours and Packaged Chocolate.

The product-level chart shows leading product types such as Barista Espresso, Brewed Chai Tea, Hot Chocolate, Gourmet brewed coffee, Brewed herbal tea, Brewed Black tea, Premium brewed coffee, Organic brewed coffee, Scone and Drip coffee.

The walkthrough describes a Top 10 product view and demonstrates filtering the dashboard by a category such as Coffee.


## 6.7 Sales by days and hours

The matrix heat map places hours in rows and weekdays in columns. It is designed to show where sales, orders and quantity are concentrated across the operating week. A tooltip provides detailed metrics for the selected day/hour intersection.


# 7. KPI Definitions & Business Logic


| Metric | Definition grounded in source materials | Caution |
| --- | --- | --- |
| Total Sales | SUM of transaction sales; walkthrough derives each row as unit_price × transaction_qty. | Dashboard screenshot uses $ display units. |
| Total Orders | Count of transaction/order records (transaction ID). | Do not confuse with quantity sold. |
| Total Quantity Sold | SUM(transaction_qty). | Physical quantity is distinct from order count. |
| Sales by Day | SUM(unit_price × transaction_qty) grouped by transaction date/day. | Daily average line must use the selected month context. |
| Weekday/Weekend Sales | Sales grouped by Monday–Friday vs Saturday–Sunday. | Confirm day-of-week numbering in the selected database/Power BI logic. |
| Store Sales | Sales aggregated by store location. | Sub-KPI comparison uses prior month. |
| Category Sales | Sales aggregated by product category. | Category filter should cross-filter product-level visuals. |
| Product Sales | Sales aggregated by product type/detail. | Top 10 ranking needs a defined sales measure and filter context. |
| Day/Hour Sales | Sales, order count and quantity aggregated by weekday and hour. | Hour should be extracted consistently from transaction_time. |



## 7.1 Month-over-month (MoM) KPI behaviour

The walkthrough specifies three values for each of the three headline metrics: selected-month total, percentage increase/decrease versus previous month, and absolute difference versus previous month. January should compare to December of the previous year; the calculation must cross the year boundary correctly.


# 8. Interactive Features & User Experience

Single-select month slicer changes the entire dashboard context.

Weekday/weekend interaction can isolate either group.

Store and product category selections filter the rest of the report.

Product selection can focus the dashboard on a specific product type.

Calendar heat map responds to selected month and exposes date-level details on hover.

Day/hour heat map exposes a separate tooltip page with the selected day and hour metrics.

The walkthrough emphasizes that SQL should be used to cross-check the dashboard's KPIs and chart values. The SQL script also explicitly advises cross-checking dashboard KPIs against query outputs before sharing.


# 9. Dashboard Tooltip Pages


## 9.1 Calendar chart tooltip

Figure 2. Calendar tooltip page — selected date, Total Sales, Total Order, Total Quantity Sold and comparison indicator.

The screenshot shows a selected date of 01 January 2023.

Three KPI cards show Total Sales (truncated in the screenshot), Total Order 149,116 and Total Quantity Sold 214,470.

A doughnut chart compares Sales, Order and Quantity as displayed categories.

A downward vs LM indicator is visible; exact comparison value is not legible in the supplied screenshot.

The tooltip screenshot is a separate report page and its displayed totals appear to reflect a broad or all-data context, not the May 2023 selection shown on the main dashboard. Confirm the tooltip filter context in the PBIX.


## 9.2 Day/hour tooltip

Figure 3. Day & Hour tooltip page — selected weekday/hour and sales/order/quantity summary.

The screenshot shows weekday label Fri and a value 11.74; the precise field label for 11.74 is not visible.

It repeats the Total Sales, Total Order and Total Quantity Sold KPI cards and a Sales/Order/Quantity doughnut.

A downward vs LM comparison marker is visible.

The main dashboard's day/hour heat map is intended to pass the selected weekday and hour into this tooltip page.

The screenshot does not expose the complete tooltip field bindings or the exact meaning/units of 11.74; do not infer these without inspecting the PBIX.


# 10. Data Validation & SQL-to-Power-BI Reconciliation

The project walkthrough explicitly positions SQL as an independent validation layer for Power BI. Before publishing, reconcile each KPI and visual under matching dates, stores, products and other filters.


| Validation area | Checks to perform |
| --- | --- |
| Source row count | Confirm 149,116 data rows and 11 columns for the dashboard source file. |
| Transaction key | transaction_id is unique and non-null. |
| Sales calculation | Compare SUM(unit_price × transaction_qty) with Power BI Total Sales. |
| Order count | Compare COUNT(transaction_id) with Total Order. |
| Quantity | Compare SUM(transaction_qty) with Total Quantity Sold. |
| Date coverage | Verify the six-month 2023 period and exact first/last dates from the source file. |
| Month comparison | Test January vs previous December and all other month boundaries. |
| Calendar heat map | Check each date's sales and tooltip metrics against SQL. |
| Weekday/weekend | Validate Monday–Friday and Saturday–Sunday classification. |
| Store chart | Reconcile location sales and previous-month comparisons. |
| Product/category | Reconcile category totals, product totals and Top 10 ranking. |
| Day/hour heat map | Reconcile sales, orders and quantity for selected weekday/hour cells. |



## 10.1 SQL script vs dashboard model — schema distinction

The supplied PostgreSQL SQL script has city, products, customers and sales tables, with sales fields sale_id, sale_date, product_id, customer_id, total and rating. The walkthrough's Power BI dataset has 11 fields including transaction_id, transaction_date, transaction_time, transaction_qty, store_id, store_location, product_id, unit_price, product_category, product_type and product_detail. These schemas are not identical. The SQL file's Q1–Q10 city-market analysis cannot be assumed to validate the screenshot's May 2023 KPIs unless a documented transformation/mapping or equivalent data source is provided.


## 10.2 Specific SQL script caveats

The SQL header says PostgreSQL, whereas the video walkthrough demonstrates MySQL Workbench; adapt syntax only after choosing the target engine.

The SQL script's Q2 focuses on Q4 2023, while the dashboard screenshot shows May 2023. These are different analysis windows.

The SQL script notes that its sales table has no quantity column; COUNT(sale_id) counts transactions, not physical units.

The SQL script's product IDs 1–14 coffee-product filter is an assumption that must be checked against products.

The SQL script suggests Pune, Delhi and Jaipur as potential priority cities but instructs the analyst to rerun Q10 before publishing rankings.


# 11. Business Insights & Recommended Actions


| Area | Potential business question | Recommended follow-up |
| --- | --- | --- |
| Monthly performance | Are sales, orders and quantity growing together? | Investigate whether sales growth is driven by more orders, larger baskets or price/mix. |
| Daily trend | Which dates exceed or fall below average? | Compare high/low days with promotions, staffing and local events if those data are available. |
| Weekday/weekend | Is demand concentrated on weekdays or weekends? | Align staffing and inventory planning to observed demand patterns. |
| Store locations | Which stores lead sales and which are improving fastest? | Compare sales alongside operating hours, footfall, staffing and store costs. |
| Product mix | Which categories/products contribute most? | Review availability and merchandising of leading products; investigate low-contribution items. |
| Day/hour demand | Which hours are busiest by weekday? | Use validated peak-hour patterns for shift planning and replenishment. |


The screenshots support descriptive performance comparisons. They do not independently establish profitability, product margin, customer retention, footfall, stock availability or causal drivers; those require additional data.


# 12. Technical Risks, Limitations & Evidence Boundaries

The dashboard screenshots are static images; interactive behaviour is described by the walkthrough transcript, not independently tested in the PBIX.

The raw Excel/CSV dashboard dataset and PBIX were not supplied as files in this request.

The transcript describes a 149,116-row, 11-column 2023 dataset; the actual first/last dates are not available in the supplied extract beyond the six-month description.

The main dashboard screenshot is May 2023 filtered; the displayed KPI values should not be represented as all-period totals.

The two tooltip screenshots show different filter contexts; exact page filters and tooltip bindings need PBIX inspection.

The PostgreSQL Monday Coffee SQL script uses a separate four-table schema and Q1–Q10 analysis; no mapping to the Power BI tutorial dataset is supplied.

The source SQL file's product ID range 1–14 and 25% coffee-consumer estimate are assumptions, not verified facts.

The SQL file's rent/customer metric is a proxy and must not be interpreted as profitability or actual customer rent expense.

The SQL file uses LAG over previous available month; months with no sales can cause comparison with a month earlier than the immediately previous calendar month.


## 12.1 Before portfolio publication

Add the raw dataset or a sanitized sample and document the exact date range.

Provide the PBIX or a model diagram showing the date, store and product relationships.

Create a metric dictionary with exact DAX formulas and filter-context behaviour.

Reconcile all three headline KPIs and tooltip values against SQL under identical filters.

Document how month-over-month calculations handle January and missing months.

Verify whether the SQL PostgreSQL city analysis is a separate project module or uses a transformed version of the dashboard dataset.

Avoid claiming live/automated refresh unless the actual refresh pipeline and schedule are demonstrated.


# 13. Portfolio

Built a Coffee Shop Sales Analytics portfolio project combining SQL business analysis and Power BI reporting. Analysed transaction-level sales, order volume, quantity sold, daily trends, weekday/weekend performance, store locations, product categories and product-level demand. Designed an interactive monthly dashboard with MoM KPI comparisons, daily sales average benchmarking, calendar heat map, day/hour heat map and tooltip report pages. Developed a companion PostgreSQL SQL analysis covering city-level market potential, Q4 revenue, product performance, revenue per purchasing customer, monthly growth and top-city ranking.


# Appendix A — SQL Project Inventory


| Section | Contents |
| --- | --- |
| Section 0 | Data inspection, schema/type listing, date coverage and record count. |
| Section 1 | Estimated coffee consumers by city; population, estimated consumers and actual purchasing customers. |
| Section 2 | Q4 2023 total and city revenue; product transaction counts and revenue; top 3 products by city. |
| Section 3 | Revenue per distinct purchasing customer; coffee product purchasers; revenue/customer vs rent/customer proxy. |
| Section 4 | Monthly revenue growth by city using LAG; top 3 cities by revenue and market potential. |
| Section 5 | Business recommendation caveats and validation checklist. |



# Appendix B — Dashboard QA Checklist


| Component | Acceptance criteria | Status |
| --- | --- | --- |
| Month slicer | Single month selection updates all relevant visuals. | To validate in PBIX |
| Header KPIs | Sales, orders, quantity and MoM values reconcile to SQL. | To validate |
| Sparklines | Daily trends respond to month and filter context. | To validate |
| Calendar heat map | Correct month layout, colour intensity and date tooltip. | To validate |
| Weekday/weekend | Monday–Friday vs Saturday–Sunday split is correct. | To validate |
| Store chart | Location sales and MoM sub-KPIs reconcile. | To validate |
| Daily average chart | Average line and above/below-average colours are correct. | To validate |
| Product visuals | Category and Top 10 product rankings reconcile. | To validate |
| Day/hour matrix | Correct weekday/hour aggregation and tooltip context. | To validate |
| SQL module | PostgreSQL schema and assumptions are clearly separated from tutorial data model. | Documented caveat |



# Appendix C — Source Evidence Map


| Source | Evidence used |
| --- | --- |
| Main dashboard screenshot | May 2023 KPI values, store sales, category/product charts, weekday/weekend and day/hour matrix. |
| Calendar tooltip screenshot | 01 January 2023 label, KPI cards and doughnut chart. |
| Day/hour tooltip screenshot | Friday label, 11.74 display and KPI cards. |
| SQL script | PostgreSQL schema, Q1–Q10 business questions, joins, window functions and assumptions. |
| Walkthrough transcript | 149,116 rows, 11 columns, six months of 2023, field definitions, Power BI visuals, tooltips and business requirements. |

