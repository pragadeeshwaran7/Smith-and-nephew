# 📊 SIOP Reporting Dashboard
### Smith & Nephew Internship Assessment | June 2026
**Submitted by:** Pragadeesh R V

---

## 📌 Overview

Sales, Inventory & Operations Planning (SIOP) is a critical business process that aligns demand forecasts with supply chain operations. Organizations generate periodic forecast snapshots, each representing their best estimate of future demand at a specific point in time.

This project focuses on comparing forecast snapshots across multiple periods to evaluate forecast accuracy, identify forecasting bias, and improve planning decisions.

---

## 🎯 Business Objective

The objective of this solution is to analyze how forecasts evolve over time and assess how accurately they predict actual demand.

Key goals include:

- Comparing forecast snapshots side by side
- Measuring forecast accuracy
- Identifying forecast bias
- Monitoring forecast revisions
- Supporting data-driven planning decisions

---

## 📂 Dataset Information

### Forecast Table

**Rows:** 246,477

| Column | Description |
|----------|-------------|
| Item | Product/SKU Identifier |
| Country | Country Code (A, B, C, D) |
| AsOfPeriod | Snapshot Period |
| Period | Forecasted Future Period |
| Revenue Forecast | Forecasted Revenue Quantity |
| Non-Revenue Forecast | Forecasted Non-Revenue Quantity |
| CAPEX Forecast | Forecasted CAPEX Quantity |
| Segmentation | Country Group, Cluster, Region, Global |

### Actuals Table

**Rows:** 500,000

| Column | Description |
|----------|-------------|
| Item | Product/SKU Identifier |
| Country | Country Code |
| Period | Actual Period |
| Actuals Revenue Qty | Actual Revenue Quantity |
| Actuals NonRevenue Qty | Actual Non-Revenue Quantity |
| Actuals Capex Qty | Actual CAPEX Quantity |

---

## 🔄 Snapshot Structure

Three forecast snapshots were identified:

| Snapshot | Label |
|-----------|---------|
| 2023 P12 | Resultant |
| 2023 P11 | Lag 0 |
| 2023 P10 | Lag 1 |

- **Resultant** → Latest forecast
- **Lag 0** → Previous forecast
- **Lag 1** → Two periods prior forecast

---

## ⚙️ Data Transformation Process

### Step 1: Dynamic Snapshot Identification

All unique `AsOfPeriod` values are sorted in descending order.

The latest three periods are automatically assigned:

- Resultant
- Lag 0
- Lag 1

This ensures future scalability as new snapshots arrive.

### Step 2: Snapshot Separation

Each snapshot is filtered independently.

Forecast columns are renamed:

```text
Resultant_RevenueForecast
Lag0_RevenueForecast
Lag1_RevenueForecast
