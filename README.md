📊 E-Commerce Sales Analytics Dashboard

Built with Microsoft Power BI | E-Commerce Sales Data from Kaggle


📌 Project Overview

An interactive Power BI dashboard analyzing e-commerce sales transactions to uncover valuable insights into revenue performance, customer behavior, product discounts, and delivery efficiency. 

This project transforms raw sales data into meaningful visualizations to support data-driven business decisions.


📊 Key Insights

- 5.11M Total Revenue generated from e-commerce sales transactions.
- 1.02K Average Order Value, representing average revenue per order.
- 2.97/5 Average Customer Rating, highlighting opportunities to improve customer satisfaction.
- 96% Repeat Customer Rate displayed in the dashboard, subject to validation of the repeat purchase calculation.
- 25% Fast Delivery Rate, indicating that approximately one-quarter of orders were classified as fast deliveries.
- Product Category Analysis: Explored discount distribution across Electronics, Clothing, Home, and Beauty.
- Revenue Analysis: Visualized revenue variations across orders to identify sales patterns.


🛠️ Tools Used

✅ Microsoft Power BI: Interactive dashboard development and data visualization.

✅ Power Query: Data cleaning and transformation, if performed.

✅ DAX: Custom measures for KPIs, including revenue, average order value, and customer ratings.

✅ CSV: Used for importing and analyzing the dataset.

✅ Data Source: E-Commerce Sales Dataset from Kaggle.


📁 Dataset Information

- Source: Kaggle
- Dataset: E-Commerce Sales Data
- Format: CSV
- Records: 5,000 transactions (based on your earlier dataset description)
- Domain: Retail and E-Commerce Analytics

Key Attributes: Order ID, Order Date, Revenue, Product Category, Quantity, Discount, Payment Method, Region, Customer Rating, and Delivery Days.



⚙️ DAX Measures Used

The dashboard includes measures for:

--Total Revenue
    Total Revenue = SUM('ecommerce_sales_analytics_5000 csv'[Revenue])

--Average Order Value
    Average Order Value = DIVIDE(SUM('ecommerce_sales_analytics_5000 csv'[Revenue]), DISTINCTCOUNT('ecommerce_sales_analytics_5000 csv'[Order ID]))

--Average Customer Rating
    Avg Customer Rating = AVERAGE('ecommerce_sales_analytics_5000 csv'[Customer Rating])

--Average Revenue
    Avg Revenue = AVERAGE('ecommerce_sales_analytics_5000 csv'[Revenue])

--Fast Delivery Percentage
    Fast Delivery Pct = 
    DIVIDE(
        CALCULATE(
            COUNTROWS('ecommerce_sales_analytics_5000 csv'),
            'ecommerce_sales_analytics_5000 csv'[Delivery Days] <= 3
        ),
        COUNTROWS('ecommerce_sales_analytics_5000 csv')
    )

--Repeat Customer Rate
    Repeat Customer Rate = 
    DIVIDE(
        COUNTROWS(
            FILTER(
                SUMMARIZE(
                    'ecommerce_sales_analytics_5000 csv',
                    'ecommerce_sales_analytics_5000 csv'[Customer ID],
                    "Orders", COUNTROWS('ecommerce_sales_analytics_5000 csv')
                ),
                [Orders] > 1
            )
        ),
        DISTINCTCOUNT('ecommerce_sales_analytics_5000 csv'[Customer ID])
    )

--Discount Percentage
    Discount Pct Revenue = DIVIDE(SUMX('ecommerce_sales_analytics_5000 csv', 'ecommerce_sales_analytics_5000 csv'[Unit Price] * 'ecommerce_sales_analytics_5000 csv'[Quantity] * 'ecommerce_sales_analytics_5000 csv'[Discount]), SUM('ecommerce_sales_analytics_5000 csv'[Revenue]))

📈 Dashboard Visualizations

The dashboard includes the following visualizations:

- KPI Cards: Display total revenue, average order value, customer rating, fast delivery percentage, and repeat customer rate.
- Line Chart: Analyzes revenue variations across orders.
- Pie Chart: Displays payment method counts by delivery days.
- Waterfall Chart: Analyzes discounts across product categories.
- Scatter Plot: Explores the relationship between discounts and unit prices.
- Area Chart: Visualizes customer rating distributions.
- Gauge Chart: Displays fast delivery performance.
- Table: Presents order dates and revenue values.


💡 Key Learnings

- Data Preparation: Gained experience importing and preparing CSV datasets in Power BI.
- DAX: Learned to create calculated measures for important business KPIs.
- Data Visualization: Designed KPI cards, line charts, pie charts, waterfall charts, scatter plots, and 
gauge charts.
- Business Insights: Explored customer behavior, revenue performance, and delivery efficiency.
- Dashboard Design: Developed practical skills in presenting business metrics through an interactive dashboard.






