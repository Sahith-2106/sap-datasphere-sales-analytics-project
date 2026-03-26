# Sales Analytics using SAP Datasphere & SAP Analytics Cloud

## 📌 Overview
This project demonstrates an end-to-end sales analytics solution built using SAP Datasphere and SAP Analytics Cloud (SAC). The goal was to transform raw transactional data into meaningful business insights through data modeling, analytical processing, and dashboard visualization.

---

## 🏗️ Architecture
Raw Data → SAP Datasphere (Data Modeling) → Analytical Model → SAP Analytics Cloud Dashboard

---

## ⚙️ Key Steps

### 1. Data Ingestion
- Imported SALES_TRANSACTIONS and PRODUCT_MASTER datasets into SAP Datasphere.
- Established the foundation for analytics by integrating transactional and master data.

### 2. Data Modeling
- Created a Graphical View (V_SALES_BASE) by joining both datasets using Product ID.
- Applied an inner join to ensure data consistency.
- Defined calculated measures:
  - Total Sales = Quantity × PricePerUnit
  - Average Price = Total Sales / Quantity
- Extracted time dimensions:
  - Sales Year
  - Sales Month
- Set semantic usage to "Fact" and defined measures for correct aggregation.

### 3. Analytical Model
- Built an Analytical Model (V_SALES_ANALYTICS) on top of the base view.
- Enabled structured data consumption and optimized performance for reporting.

### 4. Dashboard & Analytics (SAP Analytics Cloud)
- Connected to Datasphere using a live connection.
- Created KPI tiles:
  - Total Quantity
  - Total Sales
  - Average Price
- Implemented Month-over-Month (MoM) variance analysis.
- Developed visualizations:
  - Sales by Product Category (Bar Chart)
  - Sales by Country (Table)
  - Sales Trend over Time (Line Chart)
  - Sales Contribution % (Pie Chart)
- Added filters for interactive analysis (Country, Category, Date).

### 5. Enhancements
- Implemented hierarchies:
  - Time Hierarchy (Year → Quarter → Month → Day)
  - Product Hierarchy (Category → Subcategory → Product)
- Enabled drill-down capabilities in SAC.
- Enriched data with geographic attributes (Continent, Latitude, Longitude).
- Created a Geo Map for regional sales analysis.

### 6. Key Insight
- Identified a decline in December sales compared to November.
- Likely caused by demand being pulled forward due to promotional events (e.g., Black Friday).

### 7. AI/ML Concept
- Proposed predictive analytics using:
  - Time-series forecasting for sales prediction
  - Anomaly detection for identifying unusual patterns
- Aim: Move from descriptive to proactive analytics.

---

## 🧰 Technologies Used
- SAP Datasphere
- SAP Analytics Cloud (SAC)
- SQL & Data Modeling Concepts
- Data Visualization & Dashboard Design

---

## 🎯 Key Learnings
- Importance of analytical models for structured reporting
- Handling time hierarchies in live connections
- Difference between system-defined and custom dimensions
- Designing dashboards for both technical accuracy and business usability

---

## 📄 Documentation
Detailed documentation of the solution is available in the `/docs` folder.

---

## 🚀 Conclusion
This project demonstrates how data can be transformed into actionable insights using SAP’s analytics ecosystem, combining data engineering, modeling, and visualization with business-driven thinking.
