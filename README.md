# 📊 Final Project – Sales & Customer Intelligence Dashboard

## 🔹 Project Overview
This project is a **Final Power BI Report** developed as part of a comprehensive data-driven initiative to analyze **Sales, Returns, Customer Behavior, and Regional Performance** over the last three years.

The dashboard is designed for **senior leadership and regional managers**, combining **robust data modeling**, **advanced DAX calculations**, and a **modern dark-themed UI** inspired by enterprise-grade financial dashboards.

> ⚠️ Note: The visual theme is *inspired* by the provided reference dashboards and is **not an exact replica**. All visuals, KPIs, and logic strictly follow the official task document.

---

## 🎯 Project Objectives
- Build a **clean Star Schema data model** using Fact and Dimension tables
- Implement **advanced DAX measures and KPI logic**
- Apply **Time Intelligence** (YoY, MoM, YTD)
- Create a **fully interactive multi-page Power BI report**
- Ensure **mobile responsiveness** and **enhanced UX**
- Implement **Row-Level Security (RLS)** for regional managers

---

## 🗂️ Dataset Overview
The dataset is imported from Excel and structured into **6 tables**:

### 1️⃣ Customer_Dim (200 rows)
| Column Name | Description |
|------------|-------------|
| CustomerID | Unique customer identifier |
| FirstName | Customer first name |
| LastName | Customer last name |
| Email | Customer email address |
| Segment | Customer segment (Consumer, Corporate, Home Office) |
| Region | Customer region (North, South, East, West) |
| Customer Full Name | Calculated column (First + Last Name) |

---

### 2️⃣ Date_Dim (365 rows)
| Column Name | Description |
|------------|-------------|
| DateID | Unique date key |
| Date | Calendar date |
| Year | Year value |
| Month | Month name |
| Quarter | Quarter (Q1–Q4) |
| YearMonth | Formatted Year-Month (YYYY-MMM) |

> Used for all **time intelligence calculations**.

---

### 3️⃣ Product_Dim (100 rows)
| Column Name | Description |
|------------|-------------|
| ProductID | Unique product identifier |
| ProductName | Product name |
| Category | Product category |
| SubCategory | Product sub-category |
| Price | Unit price |

---

### 4️⃣ Region_Dim (4 rows)
| Column Name | Description |
|------------|-------------|
| RegionID | Unique region identifier |
| RegionName | Region name |
| ManagerName | Assigned regional manager |

---

### 5️⃣ Sales_Fact (1,000 rows)
| Column Name | Description |
|------------|-------------|
| SaleID | Unique sales transaction ID |
| CustomerID | Foreign key → Customer_Dim |
| ProductID | Foreign key → Product_Dim |
| DateID | Foreign key → Date_Dim |
| UnitsSold | Quantity sold |
| TotalAmount | Total sales amount |

---

### 6️⃣ Returns_Fact (50 rows)
| Column Name | Description |
|------------|-------------|
| ReturnID | Unique return ID |
| SaleID | Related SaleID |
| ReturnReason | Reason for return |
| ReturnDate | Date of return |

---

## 🧱 Data Model (Star Schema)
- **Fact Tables:** Sales_Fact, Returns_Fact
- **Dimension Tables:** Customer_Dim, Product_Dim, Date_Dim, Region_Dim
- One-to-many relationships established using **Primary & Foreign Keys**
- Unused columns hidden for report cleanliness

---

## 🧮 Measures Table Strategy
A dedicated table **Measures_Table** is created to store **all DAX measures**, ensuring:
- Clean model view
- Easy maintenance
- Professional best practice implementation

---

## 📐 Key DAX Measures (Examples)
- Total Sales
- Total Cost
- Total Profit
- Orders Count
- Average Order Value
- YoY Sales Growth
- YoY Profit Growth
- YTD Sales / Profit

> DAX functions used: `CALCULATE`, `FILTER`, `ALL`, `SUMX`, `COUNTX`, `AVERAGEX`, `SWITCH`, `RELATED`

---

## ⏱️ Time Intelligence
Implemented using **Date_Dim**:
- Year-over-Year (YoY)
- Month-over-Month (MoM)
- Year-to-Date (YTD)
- Seasonal trend analysis

---

## 📊 Dashboard Pages

### 📌 1. Summary Page
- KPI Cards: Sales, Cost, Profit, Orders
- YoY comparison indicators
- Sales development trend
- Top states by sales
- Interactive map visualization

---

### 📌 2. Market Analysis
- Segment / Category / Region comparison
- Top N customers by sales
- Sales vs Profit scatter analysis
- Dynamic KPI switching

---

### 📌 3. Product Analysis
- Product sales trend (Current vs Last Year)
- Top 10/20/30 products
- Sub-category performance matrix
- Product-level sales vs profit analysis

---

### 📌 4. Transaction Page
- Detailed transaction-level table
- Conditional formatting (Profit & Profit %)
- Search by Order ID
- Drill-through enabled

---

## 🎛️ Filters & Interactions
- Year
- Segment
- Category
- Region
- Drill Up / Down
- Drillthrough pages
- Numeric range parameters

---

## 🧭 Navigation & UX
- Left-side navigation menu
- Page navigation using buttons & bookmarks
- Collapsible slicer panel
- Tooltips with KPI summaries
- Dark theme with purple accent highlights

---

## 📱 Mobile Layout
- Optimized mobile view
- KPI cards prioritized
- Top N visuals retained

---

## 🔐 Security (RLS)
- Role-based security for **Region Managers**
- Users can view only their assigned region data

---

## 📦 Deliverables
- Power BI Report (.pbix)
- Mobile Layout View
- Measures Documentation
- Final Walkthrough / Demo (optional)

---

## ✅ Conclusion
This project demonstrates **end-to-end Power BI expertise**, including data modeling, DAX, visualization, UX design, and security. It is built to **enterprise standards** and suitable for **portfolio, interview, and real-world business scenarios**.

---

✨ *Quality is our Motto. Shaping skills for scaling higher…*

