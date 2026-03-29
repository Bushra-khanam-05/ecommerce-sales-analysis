# E-Commerce Sales Analysis

## 📊 Project Overview
An end-to-end exploratory data analysis (EDA) project on the Superstore dataset using Python. The goal was to identify which products, regions, customer segments, and discount strategies were driving profitability — and which were bleeding margin.

---

## 🔍 Problem Statement
Business stakeholders needed clarity on which products, regions, and customer segments were driving profitability and which were losing margin. Discount strategies were applied broadly without understanding their profit impact.

---

## 📁 Dataset
- **Source:** [Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Records:** 9,994 orders
- **Features:** 21 columns including Category, Region, Sales, Profit, Discount, Customer ID, Order Date

---

## 🛠️ Tools Used
| Tool | Purpose |
|---|---|
| Python | Core analysis language |
| Pandas | Data loading, cleaning, transformation |
| NumPy | Numerical operations |
| Matplotlib | Charts and visualizations |
| Seaborn | Statistical plots |
| Jupyter Notebook | Interactive analysis environment |

---

## 📓 Notebook Structure
| Cell | Analysis |
|---|---|
| 1 | Library imports & display settings |
| 2 | Data loading & inspection |
| 3 | Data cleaning & feature engineering |
| 4 | Business overview metrics |
| 5 | Sales & profit by category |
| 6 | Regional sales & profit analysis |
| 7 | Monthly sales trend by year |
| 8 | Discount impact on profit |
| 9 | RFM Customer Segmentation |
| 10 | Key insights & recommendations |
| 11 | Dashboard summary chart |

---

## 📊 Key Metrics
| Metric | Value |
|---|---|
| Total Revenue | $2,297,201 |
| Total Profit | $286,397 |
| Profit Margin | 12.5% |
| Total Customers | 793 |
| Total Orders | 5,009 |

---

## 💡 Key Insights

### Category Analysis
- **Technology** — Highest sales ($836,154) AND highest margin (17.4%)
- **Furniture** — Second highest sales ($742,000) but only 2.5% margin ⚠️
- **Office Supplies** — Consistent performer with 17.0% margin

### Regional Analysis
- **West** region leads in both sales ($725,458) and profit ($108,418)
- **Central** region has lowest profit ($39,706) despite moderate sales
- **East** is strong second with $91,523 profit

### Discount Impact
- Orders with **no discount** avg profit: **$67**
- Orders with **1–10% discount** avg profit: **$96** (sweet spot)
- Orders with **31–50% discount** avg **LOSS: -$156** ⚠️
- Orders with **51%+ discount** avg **LOSS: -$89**
- **Discounts above 20% consistently generate losses**

### RFM Customer Segmentation
| Segment | Customers | % of Base |
|---|---|---|
| Loyal Customers | 222 | 28.0% |
| Champions | 193 | 24.3% |
| Potential Loyalists | 182 | 23.0% |
| At Risk | 141 | 17.8% |
| Lost | 55 | 6.9% |

- **Champions contribute $921,597** in total sales
- **Top 15% customers = 39.9% of total revenue**

---

## 📌 Business Recommendations
1. **Cap discounts at 20%** — anything above consistently destroys margin
2. **Investigate Furniture pricing** — high sales volume but only 2.5% margin
3. **Re-engage 141 At-Risk customers** — targeted offers before they churn
4. **Replicate West region strategy** in Central and South markets
5. **Focus Q4 marketing campaigns** — Nov/Dec consistently peak sales months

---

## 📂 Repository Structure
```
ecommerce-sales-analysis/
│
├── ecommerce_sales_analysis.ipynb   # Full analysis notebook
├── dashboard_summary.png            # Summary dashboard chart
├── category_analysis.png            # Category breakdown chart
├── regional_analysis.png            # Regional breakdown chart
├── monthly_trend.png                # Monthly sales trend chart
├── discount_analysis.png            # Discount impact chart
├── rfm_segmentation.png             # RFM customer segments chart
└── README.md                        # Project documentation
```

---

## 🚀 How to Run
1. Download the dataset from Kaggle (link above)
2. Install dependencies: `pip install pandas numpy matplotlib seaborn`
3. Open `ecommerce_sales_analysis.ipynb` in Jupyter Notebook
4. Update the file path in Cell 2 to your local CSV location
5. Run all cells in order

---

*Project by [Bushra Khanam](https://www.linkedin.com/in/bushra-khanam05/) | Data Analyst*
