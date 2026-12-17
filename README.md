# Food Delivery Order & Operations Analytics (Power BI)

An interactive 2-page Power BI dashboard analysing food delivery sales performance, order cancellations, delivery times, and customer ratings across 5 Indian cities.

## Key Metrics (Snapshot)
- **Total Orders:** 60
- **Total Revenue:** ₹39.12K
- **Average Order Value (AOV):** ₹652.00
- **Cancelled Orders:** 12 (20.00% Cancellation Rate)

## Dashboard Pages
### 1. Sales & Order Overview
- KPI cards for Total Revenue, Total Orders, Average Order Value, and Cancellation Rate %.
- Monthly revenue trend (line chart), revenue by category (bar chart), and revenue by city (column chart).
- Interactive slicers for **City**, **Order Status**, and **Order Date**.

![Sales Overview](screenshotspage1_sales_overview.png.png)

### 2. Delivery & Customer Experience
- Average delivery time by city (bar chart).
- Cancellation reasons breakdown (donut chart).
- Average customer rating by discount usage (column chart).
- Detailed order-level table with order value, delivery time, and status.

![Delivery Experience](screenshotpage2_delivery_experience.png.png)

## Tools & Techniques
- **Power BI Desktop** — Interactive reporting & data visualisation
- **Power Query** — Data cleaning (removing duplicates, trimming text fields, handling blanks)
- **DAX** — Custom measures (`Total Revenue`, `Total Orders`, `Average Order Value`, `Cancelled Orders`, `Cancellation Rate %`)

## Repository Structure
- `Food_Delivery_Analytics.pbix` — Power BI report file
- `food_delivery_orders.csv` — Dataset (60 records across Bengaluru, Hyderabad, Chennai, Pune, and Mumbai)
- `screenshotspage1_sales_overview.png.png` — Page 1 dashboard preview
- `screenshotpage2_delivery_experience.png.png` — Page 2 dashboard preview
