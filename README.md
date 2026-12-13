#📊 Sales Performance & Profit Analytics Dashboard

🏢 Overview

This Power BI dashboard provides a comprehensive view of sales performance, profitability, and regional insights. It helps businesses analyze product trends, regional contributions, and quarterly profit patterns to make data‑driven decisions.

🎯 Key Objectives Visualize total sales, cost, profit, and quantity.

Identify top‑performing products and categories.

Compare regional order distribution.

Track profit trends over time.

Highlight executive insights for strategic planning.

🧩 Dashboard Components

1️⃣ Main Dashboard KPIs:

Total Sale – ₹94M

Total Cost – ₹89M

Total Profit – ₹5M

Total Quantity – 3K

Order Distribution by Region:

East (26.3%), South (25.5%), West (23%), North (22.8%), Unknown (2.4%)

Top 5 Products:

Monitor, Laptop, Bookshelf, Cabinet, Headphones

Profit Trend Over Time:

Steady quarterly growth from Q1 to Q4

2️⃣ East Region Dashboard KPIs:

Total Sale – ₹25M

Total Cost – ₹24M

Total Profit – ₹1M

Total Quantity – 792

Sales by Category:

Electronics (56%), Furniture (44%)

Top 5 Products:

Monitor, Laptop, Headphones, Cabinet, Bookshelf

Quarterly Profit Trend:

Q1: ₹353K → Q2: ₹309K → Q3: ₹348K → Q4: ₹336K

3️⃣ Executive Business Insights The company achieved ₹94M in sales with a ₹5M profit, reflecting a 5.3% margin.

The East region leads with 26.3% of orders, showing strong performance.

Monitors and Laptops dominate product demand.

Profit trends indicate steady growth and improved cost management.

Regional analysis highlights balanced contributions and opportunities for optimization.

#🛠️ Tools & Technologies Power BI Desktop

DAX Calculations

EastRegionOrders = FILTER(SalesData_1000Rows_WithIssues_copy, SalesData_1000Rows_WithIssues_copy[Region] = "East")

ProfitCostDifference = SalesData_1000Rows_WithIssues_copy[Profit] - SalesData_1000Rows_WithIssues_copy[Cost]

TotalProfit = SUM(SalesData_1000Rows_WithIssues_copy[Profit])

#📈 Insights Summary Balanced regional performance with East leading.

Electronics outperform Furniture in sales share.

Consistent quarterly profit growth indicates operational efficiency.

Top products show strong customer preference for tech items.

#💡 Author Deenu
Data Analyst | Power BI Enthusiast | Kerala
