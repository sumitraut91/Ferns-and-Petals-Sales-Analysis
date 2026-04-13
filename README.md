# 🌸 FNP Sales Analysis — Microsoft Excel Project

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-2C7CD6?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

An end-to-end **Microsoft Excel** data analysis project for **Ferns and Petals (FNP)** — India's leading gifting platform. This project covers the complete analytics workflow: data cleaning, transformation, data modelling, and an interactive dashboard — built entirely inside a single Excel workbook.

---

## 📊 Dashboard Preview

<img width="1224" height="579" alt="Ferns and Petals Sales Analysis" src="https://github.com/user-attachments/assets/85fcc445-1cb2-44b1-b1f7-187b0b61d5e8" />


---

## 📁 Project Structure

```
fnp-sales-analysis/
│
├── Ferns_and_Petals_Sales_Analysis.xlsx    # Main Excel workbook (cleaning → dashboard)
├── Ferns_and_Petals_Sales_Analysis.PNG     # Dashboard screenshot
├── Ferns_and_Petals_Sales_Analysis.pdf     # Problem statement
├── FNP_Executive_Summary_Excel.docx        # Executive summary report
└── README.md
```

---

## 🎯 Problem Statement

FNP operates in a highly seasonal gifting market. This project analyses 1,000 orders from 2023 to answer 10 key business questions:

| # | Business Question |
|---|-------------------|
| 1 | What is the total revenue? |
| 2 | What is the average order-to-delivery time? |
| 3 | How do monthly sales fluctuate across 2023? |
| 4 | Which products are the top revenue generators? |
| 5 | How much are customers spending on average? |
| 6 | What is the sales performance of the top 5 products? |
| 7 | Which are the top 10 cities by number of orders? |
| 8 | Does higher order quantity impact delivery time? |
| 9 | How does revenue compare across different occasions? |
| 10 | Which products are most popular during specific occasions? |

---

## ⚙️ Excel Methodology

The entire project was built inside Microsoft Excel using the following workflow:

### Step 1 — Data Cleaning (Power Query)
- Removed duplicate records and handled null/blank values
- Standardised date formats, text casing, and category labels
- Filtered out irrelevant or erroneous rows

### Step 2 — Data Transformation (Power Query)
- Created calculated columns: `Delivery Duration`, `Order Month`, `Order Hour`
- Categorised occasions using conditional logic
- Structured data into a clean, analysis-ready format

### Step 3 — Data Modelling (Power Pivot)
- Built a **star schema** with a central `Orders` fact table
- Linked dimension tables: `Products`, `Customers`, `Dates`
- Defined relationships to enable cross-table analysis

### Step 4 — DAX Measures (Power Pivot)
```dax
Total Revenue       = SUM(Orders[Revenue])
Average Order Value = AVERAGE(Orders[Revenue])
Avg Delivery Days   = AVERAGE(Orders[DeliveryDuration])
Total Orders        = COUNT(Orders[OrderID])
```

### Step 5 — Pivot Tables & Charts
- Built 6 Pivot Tables covering all analytical dimensions
- Created bar, line, and column Pivot Charts for each view

### Step 6 — Interactive Dashboard
- Assembled all charts into a single dashboard sheet
- Added **Slicers** for Order Date, Delivery Date, and Occasion
- Connected all slicers to all Pivot Tables for unified filtering

---

## 📈 Key Results

### 🔢 KPI Snapshot

| Metric | Value |
|--------|-------|
| **Total Revenue** | ₹35,20,984 |
| **Total Orders** | 1,000 |
| **Avg. Delivery Time** | 5.53 Days |
| **Avg. Customer Spending** | ₹3,520.98 |

### 🏆 Top Insights

- **Cake** is the #1 product category — revenue exceeds ₹10,00,000, nearly double the next category
- **Raksha Bandhan** and **Anniversary** are the highest-revenue occasions
- **Imphal, Dhanbad, and Kavali** lead all cities — Tier-2 cities dominate the top 10
- Revenue **peaks in February** (Valentine's Day) and **August** (Raksha Bandhan)
- **Magnum Set** is the top individual product by revenue
- Peak order hours: **10 AM–12 PM** and **7–10 PM**

---

## 🛠️ Tools & Features Used

| Tool / Feature | Purpose |
|----------------|---------|
| **Microsoft Excel** | Primary analysis environment |
| **Power Query** | Data cleaning and transformation pipeline |
| **Power Pivot** | Data modelling (star schema) and relationships |
| **DAX** | KPI measures and calculated fields |
| **Pivot Tables** | Dynamic data summarisation across all dimensions |
| **Pivot Charts** | Visualisation layer for the dashboard |
| **Excel Slicers** | Interactive dashboard filtering |

---

## 💡 Strategic Recommendations

1. **Activate Diwali campaigns** — Bundles and early-bird offers can unlock significant untapped revenue
2. **Scale Cake & Sweets supply in Feb & Aug** — Protect the top category during its peak windows
3. **Tier-2 city loyalty programmes** — Imphal, Dhanbad, Kavali drive outsized volume; reward repeat buyers
4. **Off-peak promotions in Apr–Jun** — Corporate gifting and mid-year nudges to smooth seasonal troughs
5. **Premium express delivery** — Upsell as a paid tier to boost NPS and average order value
6. **Peak-hour ad targeting** — Concentrate digital spend at 10 AM–12 PM and 7–10 PM
