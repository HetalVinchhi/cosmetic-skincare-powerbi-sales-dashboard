# 💄 Cosmetic Insights Hub Dashboard (Power BI)

![Cosmetic and Skincare Dashboard - PowerBI](./screenshots/1-cosmetic-skincare-dashboard-landing-page.png)

## 📌 Project Overview

In the competitive cosmetics industry, understanding sales performance, product demand, and regional trends is essential for driving growth and profitability. However, businesses often face challenges such as fragmented sales data, unclear performance metrics, and difficulty identifying top-performing products or markets.

This project presents an interactive **Power BI dashboard** built on cosmetic sales data to analyze:

- Revenue performance across countries and products  
- Salesperson contribution and efficiency  
- Product demand and distribution  
- Monthly trends and growth patterns  

The dashboard enables data-driven decision-making to optimize sales strategies and improve overall business performance.

---

## 🎯 Objectives

- Analyze revenue trends over time (monthly & daily)  
- Evaluate salesperson performance and contribution  
- Identify top and bottom-performing products  
- Compare country-wise sales and profitability  
- Track key KPIs such as revenue, boxes shipped, and growth rate  

---

## 🧹 Data Cleaning & Transformation (Power Query)

The following steps were performed to prepare the dataset:

### **1. Data Import**

- Loaded cosmetic sales dataset into **Power BI Desktop**

### **2. Data Cleaning**

- Checked for missing and inconsistent values  
- Standardized column names and formats  
- Ensured proper data types for numerical and date fields  

### **3. Date Formatting**

To ensure accurate time-based analysis:

- Converted date column using **Change Type → Using Locale**  
- Data Type: Date  
- Locale: English  

---

## 📊 Dashboard Features

### **🔑 Landing Page KPI Cards**

- Total Revenue  
- Total Boxes Shipped  
- Revenue per Box  
- Revenue per Order  
- Revenue per Day  
- MoM Growth  

---

### **🎛️ Slicers (Filters)**

- Date Range Filter  
- Country Filter  
- Product Filter  
- Salesperson Filter  

These provide dynamic and interactive exploration across multiple dimensions.

---

## 📈 Dashboard Pages & Visualizations

### **1. Overview (Landing Page)**

- Revenue by Salesperson (Bar Chart)  
- Revenue Trend by Date (Line Chart)  
- Revenue by Country (Bar Chart)  

### ⭐ Dynamic Visual Exploration

A key highlight of this page is the **fully dynamic chart**, where users can:

- Select **X-axis measure/dimension** (e.g., Revenue, Boxes)  
- Select **Y-axis measure** dynamically  (e.g., Country, Product, Sales Person)
- Reconfigure the visual instantly using slicers/parameters  

👉 This enables **self-service analytics**, allowing users to explore data from multiple perspectives without modifying the report.

---

### **2. Salesperson Insights**

![Cosmetic and Skincare Dashboard - Sales Person - PowerBI](./screenshots/2-cosmetic-skincare-dashboard-sales-person.png)

- Revenue by Salesperson & Month (Line Chart)  
- Revenue vs Boxes Shipped (Combo Chart)  
- Revenue per Box by Salesperson  

👉 Evaluates efficiency and productivity of each salesperson

---

### **3. Country Insights**

![Cosmetic and Skincare Dashboard - Country - PowerBI](./screenshots/3-cosmetic-skincare-dashboard-country.png)

- Revenue by Month & Country (Line Chart)  
- Revenue per Box by Country  
- Detailed Product Revenue Table (Country-wise)  

### 📌 Market Segmentation (Scatter Plot)

This page includes a **scatter plot divided into four analytical quadrants**, enabling market segmentation:

- **High Revenue + High Volume** → *Top-performing markets* (Growth Leaders)  
- **High Revenue + Low Volume** → *Premium markets* (High-value, low-volume)  
- **Low Revenue + High Volume** → *Volume-driven markets* (Opportunity to improve pricing/margins)  
- **Low Revenue + Low Volume** → *Underperforming markets* (Need strategic attention)  

👉 This quadrant-based segmentation helps identify:
- Expansion opportunities  
- Pricing strategy improvements  
- Market prioritization  

---

### **4. Product Insights**

![Cosmetic and Skincare Dashboard - Sales Person - PowerBI](./screenshots/4-cosmetic-skincare-dashboard-product.png)

- Monthly Product Revenue Trends  
- Top/Bottom Products by Revenue  
- Product-wise Performance Table  

👉 Helps in demand analysis and product strategy decisions

---

### **5. Trend Insights**

![Cosmetic and Skincare Dashboard - Sales Person - PowerBI](./screenshots/5-cosmetic-skincare-dashboard-trends.png)

- Revenue Trend with **3-Month Forecasting**  
- MoM Growth % Analysis  
- Monthly Revenue Distribution  

👉 Supports forecasting and strategic planning

---

### **6. Detailed Data View (Drill-through Page)**

![Cosmetic and Skincare Dashboard - Sales Person - PowerBI](./screenshots/6-cosmetic-skincare-dashboard-detailed-view.png)

- Transaction-level table including:
  - Date  
  - Country  
  - Product  
  - Salesperson  
  - Boxes Shipped  
  - Revenue  
  - Revenue per Box  

👉 Enables deep-dive and granular analysis

### 🔎 Drill-through Capability

- Enabled **drill-through functionality** across all major visuals  
- Users can **right-click on any data point** (e.g., country, product, salesperson)  
- Navigate directly to the **Detailed Data View page**  

👉 The drill-through page dynamically filters data based on the selected context, allowing:

- Deep-dive into specific transactions  
- Root-cause analysis of trends and anomalies  
- Context-aware exploration without losing filter state  

---

## 🔍 Key Insights

- Total revenue reached **$2.91M** with **93K boxes shipped**  
- Revenue distribution varies significantly across countries  
- Certain salespersons consistently outperform others  
- Products like **Tea Tree Moisturizer** and **Hydrating Face Serum** show strong demand  
- Revenue per box varies by region, indicating pricing or cost differences  
- Monthly trends show fluctuations with a peak around March  

---

## ⚠️ Business Challenges Identified

- Uneven salesperson performance impacts revenue consistency  
- Some products underperform despite availability  
- Regional revenue imbalance suggests untapped markets  
- Fluctuating monthly growth indicates demand instability  

---

## ✅ Conclusion

This dashboard provides actionable insights to:

- Optimize product portfolio and pricing strategy  
- Improve salesperson performance tracking  
- Identify high-growth markets and opportunities  
- Enhance forecasting and planning  

By leveraging this dashboard, businesses can move toward **data-driven decision-making** and sustainable growth.

---

## 🚀 Tools & Technologies

- **Power BI Desktop**  
- **Power Query (ETL)**  
- **DAX (Data Analysis Expressions)**  

---

## 📎 How to Use

1. Download the `.pbix` file  
2. Open in **Power BI Desktop**  
3. Use slicers to filter by country, product, and salesperson  
4. Navigate across pages for detailed insights  
5. Interact with visuals for drill-down analysis  

---

## 📬 Contact

If you have feedback, collaboration ideas, or opportunities:

📧 hsvyas4u@gmail.com  