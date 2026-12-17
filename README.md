# Walmart Sales Performance & Customer Insights Dashboard (Excel)

An interactive, multi-page Microsoft Excel dashboard analyzing retail sales performance, branch profitability, and customer purchasing behavior across 1,000 transactions.

---

## 📊 Executive Summary & KPIs
- **Total Customers:** 1,000
- **Total Revenue:** $323.0K
- **Cost of Goods Sold (COGS):** $307.6K
- **Net Profit:** $15.4K

---

## 🖥️ Dashboard Views

### 1. Overview
High-level revenue and profit tracking, weekday patronage trends, member vs. normal customer splits, and payment method distribution.
![Overview Dashboard](images/overview.png)

### 2. Stores Insights
Branch-level comparison across Branches A, B, and C, monthly sales trajectories (Jan–Mar), category performance by branch, and customer service ratings.
![Stores Insights Dashboard](images/stores-insights.png)

### 3. Customer Insights
Demographic breakdown by gender and membership tier, unit volume by product category, and category-level profit margin baselines.
![Customer Insights Dashboard](images/customer-insights.png)

---

## 🔍 Key Analytical Insights

### 📅 Overview & Payment Trends
- **Peak Shopping Days:** Customer patronage peaks on **Saturdays (164)** and **Tuesdays (158)**, while **Mondays (125)** record the lowest foot traffic.
- **Balanced Payment Adoption:** Customers show no dominant payment preference—**E-wallets (35%)**, **Cash (34%)**, and **Credit Cards (31%)** are evenly distributed.
- **Membership Revenue Split:** **Member** customers account for **50.85%** of total revenue compared to **49.15%** from **Normal** shoppers.

### 🏢 Store Performance (Branches A, B & C)
- **Top Profit Driver:** **Branch C** leads overall profitability, contributing **34.24%** of total profit (ahead of Branches A and B at **32.88%** each).
- **Seasonal Recovery:** Sales experienced a general dip across all three branches in **February**, followed by a strong rebound in **March**.

### 🛍️ Customer & Product Behavior
- **Highest Volume Category:** **Fashion Accessories** leads in unit volume with **178 units** sold, followed closely by **Food & Beverages (174)** and **Electronic Accessories (170)**.
- **Highest Margin Category:** **Food & Beverages** delivers the strongest profit margin baseline at **17.38%**, outperforming **Health & Beauty (15.23%)**.

---

## 🛠️ Excel Techniques & Features Used
- **Data Cleaning & Transformation:** Standardized transaction records, dates, and product categories in Excel / Power Query.
- **Pivot Tables & Charts:** Built dynamic summary tables powering combo charts, donut charts, stacked/clustered bar charts, and trend lines.
- **Interactive Navigation & Slicers:** Configured custom tab navigation buttons (*Home, Overview, Stores Insights, Customer Insights*) alongside dynamic slicers for **Branch (A, B, C)**, **Gender**, **Customer Type**, and **Month**.

---

## 📂 Repository Structure
- `dashboard/` – Complete Excel workbook (`.xlsx`) containing raw data, cleaned data, Pivot Tables, and interactive dashboards tabs .
- `images/` – High-resolution screenshots of all dashboard pages
  
