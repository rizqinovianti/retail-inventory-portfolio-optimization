# 📊 Retail Portfolio & Inventory Strategy Optimization

> **Strategic BI Analysis for Product Portfolio Optimization & Warehouse Inventory Efficiency**

---

## 📌 Executive Summary

In the retail industry, business success is not solely determined by high profit margins, but also by **inventory turnover speed** and **working capital efficiency**. 

This project evaluates a retail product portfolio by combining stock movement analysis (*Moving Category*) and revenue contribution (*Revenue Contribution*). The findings provide actionable recommendations to address non-productive inventory accumulation, free up trapped working capital, and optimize warehouse storage space.

---

## ❓ Problem Statement

> *In the retail industry, the primary challenge is not merely selling products with high margins, but managing inventory turnover efficiently to maintain healthy cash flow. Without proper movement evaluation, slow-moving inventory risks locking up working capital, increasing holding costs, and consuming warehouse capacity that should be allocated to top-performing products.*
>
> **Main Question:**  
> **How can we optimize the product portfolio and inventory management to maximize working capital and warehouse capacity utilization?**

---

## 🛠️ Data & Methodology

The analysis utilizes a relational **Retail Dataset** (comprising 14 tables) focusing on 182 distinct Product SKUs.

The analytical workflow includes:
1. **Categorization & Segmentation:** Segmenting products based on inventory turnover (*Fast, Medium, Slow Moving*) and revenue impact (*Top vs. Low Contributor*).
2. **Cross-Tabulation Matrix Analysis:** Mapping inventory performance matrix to identify high-performing SKUs and operational bottlenecks.
3. **Financial & Operational Trade-off Assessment:** Evaluating high margin percentages (80%+) versus actual cash flow generation.

---

## 💡 Key Findings

* **Healthy Financial Profile:** The overall portfolio exhibits strong margin potential (above 80%) with sales primarily driven by *Medium* and *Fast Moving* items.
* **Problematic Segment Identified:** A distinct cluster of products falls into the **Low Contributor & Slow Moving** segment, characterized by sluggish sales velocity and minimal revenue contribution.
* **Operational Bottleneck:** Holding onto this segment creates operational inefficiency by tying up capital (*holding cost*) and occupying valuable storage space without delivering meaningful nominal returns.

---

## 🎯 Actionable Recommendations

1. **Targeted Clearance Sales (Cash Liquidation):**  
   Implement targeted promotional discounts or bundling strategies for *Low Contributor & Slow Moving* items to rapidly convert stagnant inventory into cash and reclaim warehouse space.
2. **Automated Reorder Freeze (Phasing Out):**  
   Halt automated purchase reorders for this segment, transitioning to a *Just-In-Time* (JIT) model driven exclusively by on-demand requests.
3. **Capital & Space Re-allocation (Growth Focus):**  
   Reallocate liberated storage space and purchasing budget toward high-demand *Fast* and *Medium Moving* products to prevent stockouts.

---

## 🔮 Next Reflections & Future Analysis

To expand this study into a broader operational scope, future analytical iterations will focus on three critical domain areas using the available relational data:

| Analysis Domain | Strategic Objective | Key Tables |
| :--- | :--- | :--- |
| **Campaign Effectiveness** | Measure promotional *ROI* to optimize marketing spend allocation. | `campanhas`, `vendas`, `clientes` |
| **Returns & Vendor Quality** | Evaluate return root causes and vendor performance driving slow-moving stock. | `devolucoes`, `avaliacoes`, `fornecedores` |
| **Customer Lifetime Value (CLV)** | Profile repeat high-value purchasers to maximize retention strategies. | `clientes`, `historico_vendas`, `satisfacao` |

---
