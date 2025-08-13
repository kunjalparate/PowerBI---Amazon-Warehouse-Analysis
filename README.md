# 📦 Amazon Warehouse Analysis – Power BI Dashboard

## 📄 Project Overview
This project visualizes **Amazon warehouse order data** to track **sales performance**, **fulfillment efficiency**, and **shipping operations**.  
The **Power BI dashboard** provides a clear view of order trends, delivery performance, and geographic distribution to help optimize warehouse and courier operations.

---

## 🗂 Dataset Description
The dataset contains the following columns:

| Column Name           | Description |
|-----------------------|-------------|
| **index**             | Serial number for reference. |
| **Order ID**          | Unique identifier for each order. |
| **Date**              | Date when the order was placed. |
| **Status**            | Current order status (e.g., Shipped, Cancelled, Returned). |
| **Fulfilment**        | Fulfillment method (Amazon Fulfilled / Merchant Fulfilled). |
| **Sales Channel**     | Platform used for sales (Amazon.in, third-party). |
| **ship-service-level**| Shipping speed (Standard, Expedited, Priority). |
| **Category**          | Product category. |
| **Size**              | Product size classification. |
| **Courier Status**    | Delivery stage (Delivered, In Transit, Delayed). |
| **Qty**               | Quantity of items ordered. |
| **currency**          | Currency of transaction. |
| **Amount**            | Total order value. |
| **ship-city**         | Destination city. |
| **ship-state**        | Destination state. |
| **ship-postal-code**  | Destination postal code. |
| **ship-country**      | Destination country. |
| **B2B**               | Indicates if the order is Business-to-Business. |
| **fulfilled-by**      | Who fulfilled the order (Amazon or Merchant). |

---

## 🎯 Dashboard Objectives
- **Sales Analysis** – Track revenue, quantity sold, and high-performing product categories.
- **Order Status Tracking** – Monitor shipped, returned, and cancelled orders.
- **Fulfillment Performance** – Compare Amazon vs Merchant fulfillment efficiency.
- **Courier Analysis** – Identify delivery delays and performance by courier.
- **Geographic Insights** – Visualize sales distribution by city, state, and country.
- **B2B vs B2C Trends** – Understand business and retail customer patterns.

---

## 📊 Key Metrics (KPIs)
- **Total Sales** – Sum of all orders’ Amount.
- **Total Orders** – Count of Order IDs.
- **Average Order Value (AOV)** – Total Sales ÷ Total Orders.
- **On-Time Delivery %** – Percentage of orders delivered within expected time.
- **Return Rate** – Percentage of orders returned.
- **Top Cities/States** – Highest revenue contributors.

---

## 📈 Dashboard Features
- Interactive **slicers** for Date, Category, Fulfilment, and Sales Channel.
- **Drill-down capability** to view sales trends by state, city, or product category.
- Dynamic **KPI cards** to track performance indicators.
- **Heatmaps** for geographic order distribution.
- Courier performance **comparison charts**.

---

## 🛠 Tools Used
- **Power BI Desktop** – Dashboard creation & visual analysis.
- **Excel / CSV** – Data source format.
- **DAX (Data Analysis Expressions)** – Calculations & KPIs.
- **Power Query** – Data cleaning and transformation.

---

## 🚀 How to View the Dashboard
1. Open `Amazon_Warehouse_Analysis.pbix` in **Power BI Desktop**.
2. Use slicers and filters to explore the data.
3. Hover over charts for detailed insights.

---

## 📌 Insights You Can Expect
- Seasonal sales peaks and low periods.
- Which fulfillment method delivers faster and more reliably.
- Cities/states generating the most revenue.
- Categories most prone to returns.
- Courier services with highest delays.
