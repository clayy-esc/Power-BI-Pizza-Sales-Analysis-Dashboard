<div align="center">

<img src="assets/logo.png" width="160" alt="Pizza Sales Analysis logo">

# Pizza Sales Analysis Dashboard

**Turning a year of pizza orders into clear sales, product, and menu decisions.**

[Overview](#overview) &nbsp;|&nbsp;
[Preview](#dashboard-preview) &nbsp;|&nbsp;
[Business Questions](#business-questions) &nbsp;|&nbsp;
[Insights](#key-insights) &nbsp;|&nbsp;
[Data Model](#data-model) &nbsp;|&nbsp;
[Getting Started](#getting-started)

<br>

| Total Revenue | Pizzas Sold | Total Orders | Average Order Value | Pizzas per Order |
| :---: | :---: | :---: | :---: | :---: |
| **$817.9K** | **49.6K** | **21.4K** | **$38.31** | **2.32** |

</div>

---

## Overview

The **Pizza Sales Analysis Dashboard** is an interactive Power BI report built on one year of transaction data, January to December 2015. It brings together 48,620 order lines from 21,350 orders, covering 32 pizza types across four categories and five sizes.

Raw order records show what was sold, but not which products carry the business, when demand slows, or which menu items deserve a second look. This report answers those questions by moving from the big picture to specific menu decisions.

| Page | Focus | What you can do with it |
| --- | --- | --- |
| **Executive Overview** | Overall business health | Check headline KPIs, follow monthly revenue, and compare categories and sizes |
| **Product Performance** | Sales and demand drivers | Compare units sold by category, size, and month, and drill into each pizza |
| **Menu Optimization** | Menu decisions | Find weak products, compare demand with revenue, and rank category and size combinations |

The report is designed for owners, managers, and analysts who need to plan promotions, review the menu, or monitor performance. Every page can be filtered by date, category, and size.

---

## Dashboard Preview

### Executive Overview

<p align="center">
  <img src="assets/dashboard_p1.png" width="100%" alt="Executive Overview page">
</p>
<p align="center"><b><i>Page 1: Executive Overview</i></b></p>

Headline KPIs, the monthly revenue trend, and revenue by category and size.

### Product Performance

<p align="center">
  <img src="assets/dashboard_p2.png" width="100%" alt="Product Performance page">
</p>
<p align="center"><b><i>Page 2: Product Performance</i></b></p>

Pizzas sold by category and size, the monthly demand trend, and a breakdown of each pizza.

### Menu Optimization

<p align="center">
  <img src="assets/dashboard_p3.png" width="100%" alt="Menu Optimization page">
</p>
<p align="center"><b><i>Page 3: Menu Optimization</i></b></p>

Lowest performers, demand against revenue, and category and size combinations.

### Revenue Tooltip

<p align="center">
  <img src="assets/tooltip.png" width="50%" alt="Revenue tooltip">
</p>
<p align="center"><b><i>Page 4: Revenue Tooltip</i></b></p>

<p align="center">Hover over the Monthly Revenue Trend to see total revenue and revenue by pizza.</p>

---

## Business Questions

### 1. Executive Overview

> **How is the pizza business performing overall in terms of sales, revenue, and customer ordering activity?**

| Supporting Question | Metric / Visual |
| --- | --- |
| How much revenue is the business generating? | Total Revenue |
| How many pizzas has the business sold? | Total Pizzas Sold |
| How many customer orders has the business received? | Total Orders |
| What is the average revenue generated per order? | Average Order Value |
| How many pizzas are typically purchased per order? | Average Pizzas per Order |
| How does revenue change over time? | Monthly Revenue Trend |
| Which pizza categories contribute most to revenue? | Revenue by Category |
| Which pizza sizes are most popular? | Sales by Pizza Size |

### 2. Product Performance

> **Which pizza products, categories, and sizes drive the most sales and revenue?**

| Supporting Question | Metric / Visual |
| --- | --- |
| Which individual pizzas contribute the most to their respective categories? | Pizza Sales and Revenue by Category and Name |
| Which pizza category has the highest customer demand? | Total Pizzas Sold by Category |
| Which pizza sizes are most popular among customers? | Total Pizzas Sold by Size |
| How does pizza demand change throughout the year? | Monthly Pizza Sales Trend |

### 3. Menu Optimization

> **Which products need attention, and what customer ordering patterns can help improve menu decisions?**

| Supporting Question | Metric / Visual |
| --- | --- |
| Which pizzas have the lowest customer demand? | Top 5 Lowest-Selling Pizzas |
| Which pizzas contribute the least to overall revenue? | Bottom 5 Pizzas by Revenue |
| Which pizzas perform well in both sales volume and revenue, and which ones need improvement? | Pizza Demand vs Revenue |
| Which category and size combinations are most and least popular? | Pizza Sales by Category and Size |

---

## Key Insights

| Area | Finding |
| --- | --- |
| **Category** | Classic leads in demand (14,888 pizzas) and revenue ($220,053). Chicken sells the fewest pizzas, while Veggie earns the least revenue. |
| **Size** | Large accounts for about 38% of pizzas sold and 46% of revenue. |
| **Trend** | July is the strongest month ($72,558) and October the weakest ($64,028). |
| **Best sellers** | The Classic Deluxe leads by volume (2,453 sold). The Thai Chicken leads by revenue ($43,434). |
| **Low performer** | The Brie Carre ranks last in both volume (490 sold) and revenue ($11,589). |
| **Combinations** | Classic Small is the most popular (6,139 pizzas) and Classic Double Extra Large the least (28). |

### Recommended Actions

1. **Review The Brie Carre.** Consider a promotion, repricing, or removal.
2. **Target slower months.** Test offers in September and October.
3. **Reassess the largest sizes.** Extra Large and Double Extra Large together sold only 580 pizzas.
4. **Add cost data.** Confirm margins before removing any item, since the dataset contains prices but no costs.

---

## KPI Definitions

| KPI | DAX Logic |
| --- | --- |
| Total Revenue | `SUMX(order_details, order_details[quantity] * RELATED(pizzas[price]))` |
| Total Pizzas Sold | `SUM(order_details[quantity])` |
| Total Orders | `DISTINCTCOUNT(orders[order_id])` |
| Average Order Value | `DIVIDE([Total Revenue], [Total Orders], 0)` |
| Average Pizzas per Order | `DIVIDE([Total Pizzas Sold], [Total Orders], 0)` |

---

## Data Model

The model has one transaction table, `order_details`, connected to its lookup tables through one-to-many relationships. `pizza_types` reaches the transactions through `pizzas`, forming a snowflake structure.

<p align="center">
  <img src="assets/data_model.png" width="100%" alt="Data model showing orders, order_details, pizzas, and pizza_types">
</p>

| Table | Role | Rows | Contents |
| --- | --- | ---: | --- |
| `order_details` | Fact | 48,620 | Pizza and quantity for each order line |
| `orders` | Dimension | 21,350 | Order date and time |
| `pizzas` | Dimension | 96 | Size and price of each pizza |
| `pizza_types` | Dimension | 32 | Name, category, and ingredients |

---

## Tools Used

| Tool | Purpose |
| --- | --- |
| Power BI Desktop | Data modeling and dashboard development |
| DAX | KPI and measure calculations |
| Power Query | Data transformation |
| CSV files | Data source |
| GitHub | Version control and documentation |

---

## Getting Started

1. Clone or download this repository.
2. Open `pizza_sales_analysis_dashboard.pbix` in Power BI Desktop.
3. If a refresh fails, update the CSV file paths under **Transform data > Data source settings**.
4. Use the page buttons and filters to explore the report.
