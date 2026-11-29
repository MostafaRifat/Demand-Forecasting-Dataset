# Demand-Forecasting-Dataset
This dataset contains simulated retail demand data designed for time-series forecasting and supply chain analytics. It captures daily operations at a store–product level, including demand, pricing, inventory, and external factors. The dataset contains total 76,000 records from 1 January 2022 to 30 January 2024. An interactive dashboard is created that contains interactive KPIs: total demand, total units sold, sales-to-demand ratio and average demand and charts: monthly demand, demand across different categories, seasons, regions, price segments, sales vs demand comparison and top 10 products having the highest demand. Using time series forecasting historical data was used to determine demand upto 30 March 2024. Several inventory metrics such as safety stocks, average daily demand, reorder point (ROP) were calculated for a specific lead time. Furthermore, using scenario manager, goal seek and two variable data table different sets of discount and demand growth rate were calculated for maximizing the revenue.

| Column Name | Description |
|-------------|-------------|
| Date | Transaction date |
| Store ID | Unique identifier for each store |
| Product ID | Unique identifier for each product |
| Category | Product category (e.g., Electronics, Groceries, Furniture) |
| Region | Store location or region |
| Inventory Level | Available stock level at the store |
| Units Sold | Number of units sold on the given date |
| Units Ordered | Number of units ordered/replenished |
| Price | Selling price of the product |
| Discount | Discount applied to the product |
| Weather Condition | External weather condition affecting demand |
| Promotion | Promotion indicator (0 = No, 1 = Yes) |
| Competitor Pricing | Competitor price for similar products |
| Seasonality | Seasonal pattern indicator (e.g., Holiday, Off-season) |
| Epidemic | External disruption indicator (0 = No, 1 = Yes) |
| Demand | Target variable representing customer demand (units) |

A dashboard is created containing interactive KPIs such as Total Demand, Total Units Sold, Sales-to-Demand Ratio and Average Demand and charts containing monthly demand, demand across different categories of products, seasons, regions and top 10 products having the highest demand, sales vs demand. From the dataset 
Dataset source: https://www.kaggle.com/datasets/raminhuseyn/demand-forecasting-dataset

## Files

| File | Description |
|------|-------------|
| `demand_forecasting.csv` | Raw dataset used for analysis |
| `demand_forecasting.xlsx` | Excel dashboard, PivotTable analysis and forecasting demand |
| `inventory and revenue analysis.xlsx` | Analysis of inventory, calculation and analysis of revenue using Scenario Manager, Goal Seek and Data Table |

