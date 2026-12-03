# Coffee Shop Sales Analysis – Excel

## Project Overview
This project focuses on analyzing coffee shop sales data and building an interactive dashboard using Microsoft Excel. The dataset contains transaction details across three store locations over a six-month period, including order dates, transaction times, product categories, product types, sizes, quantities, and sales amounts.

The main purpose of this project was to understand sales performance, track customer footfall, identify peak hours and top-selling products, and present the findings in a clean, interactive Excel dashboard.

## Dataset Information
- Dataset: Coffee Shop Sales Dataset
- Time Period: January to June
- Total Footfall (Transactions): 149,116
- Store Locations: Astoria, Hell's Kitchen, and Lower Manhattan

The dataset includes details such as transaction date, day name, month, hour of the day, store location, product category, product type, size, quantity ordered, and total sales.

## Tools & Technologies
- Microsoft Excel
- Pivot Tables – Data summarization and aggregation
- Pivot Charts – Data visualization
- Slicers – Interactive filtering by Day Name and Month Name
- DAX Measures – Calculating KPIs

## Data Preparation & Dashboard Design
I started by reviewing the raw transaction data to check for formatting issues and extract useful time-based fields for analysis.

The following steps were performed:
- Extracted Month Name, Day Name, and Hour from the transaction date and time columns.
- Calculated total sales for each transaction using quantity and unit price.
- Built Pivot Tables to summarize sales, footfall, hourly order quantities, product categories, sizes, and weekday trends.
- Created KPI cards at the top of the dashboard to highlight Total Sales, Total Footfall, Average Bill per Person, and Average Order per Person.
- Connected Day Name and Month Name slicers to all charts so the dashboard can be filtered dynamically.

## Business Questions Answered
Based on the charts and metrics in the dashboard, this analysis answers the following questions:
1. What are the overall sales, total customer footfall, average bill per person, and average order size per person?
2. During which hours of the day does the coffee shop receive the highest number of orders?
3. Which product categories contribute the most to total revenue?
4. What beverage sizes do customers prefer the most when placing orders?
5. How do sales and customer footfall compare across the three store locations?
6. Which are the top 5 highest-selling products based on total revenue?
7. How does order volume vary across different days of the week?

## Key Observations
- Total sales reached $698,812.33 across 149,116 customer transactions, with an average bill of $4.69 per person and an average of 1.4 items per order.
- Morning hours between 8 AM and 10 AM are the busiest, with order quantity peaking at 10 AM before dropping off after 11 AM and staying steady through the afternoon.
- Coffee (39%) and Tea (28%) are the top revenue-generating categories, together making up 67% of total sales, followed by Bakery (12%) and Drinking Chocolate (10%).
- Large is the most preferred size at 34% of orders, followed by Regular at 28% and Small at 7% (with 31% of items having no defined size, such as bakery or packaged items).
- Hell's Kitchen generated the highest sales ($236,511.17) and footfall (50,735), though Astoria ($232,243.91) and Lower Manhattan ($230,057.25) performed very closely.
- Barista Espresso is the top-selling product with $91,406.20 in sales, followed by Brewed Chai Tea ($77,081.95) and Hot Chocolate ($72,416.00).
- Order volume is fairly consistent throughout the week, with Friday (21,701) and Thursday (21,654) seeing the highest orders, and Saturday (20,510) seeing the lowest.

## Conclusion
Through this project, I worked on turning raw sales data into an interactive dashboard using Microsoft Excel. I practiced using Pivot Tables, Pivot Charts, slicers, and basic DAX measures to track business KPIs and uncover sales patterns.

This project helped me gain practical experience in building a clean, user-friendly dashboard that makes it easy to explore retail sales performance.

Snapshot of Coffee Sales Dashboard: ![Coffee Sales Dashboard Image](Dashboard/Snapshot%20of%20Coffee%20Sales%20Shop.png)
