<div align="center">

# 📊 Superstore Sales & Profitability — Data Visualization & EDA

**An end-to-end exploratory data analysis and visual storytelling project on US retail performance (2014–2017), built for CodeAlpha Task 3.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)

---

[Overview](#-project-overview) • [KPI Snapshot](#-executive-kpi-snapshot) • [Dataset](#-dataset-overview) • [Visualizations](#-visualization-catalog) • [Key Insights](#-key-insights--recommendations) • [Setup](#-getting-started)

</div>

---

## 🎯 Project Overview

This project analyzes **`Sample - Superstore.csv`** inside [`T3_Code_Alpha_Visualisation.ipynb`](T3_Code_Alpha_Visualisation.ipynb) to uncover what drives **revenue, profitability, seasonal demand, and margin erosion** across a nationwide US retail superstore.

Using **Pandas**, **Matplotlib**, and **Seaborn** (`whitegrid` theme, `Set2` palette), the notebook progresses from univariate category/regional breakdowns to multivariate correlation analysis, customer profitability comparisons, and a **2×2 Executive Dashboard**.

### Core Questions Answered
1. **Which product categories and sub-categories drive revenue vs. actual profit?**
2. **How do regional markets and customer segments compare in sales and margin?**
3. **What seasonal and year-over-year growth patterns appear between 2014 and 2017?**
4. **How strongly do discounts erode transaction-level profit?**
5. **Are the highest-revenue customers also the most profitable?**

---

## 📈 Executive KPI Snapshot

| Metric | Value | Scope |
| :--- | :--- | :--- |
| **Total Sales** | **\$2,297,200.86** | 9,994 line items |
| **Total Profit** | **\$286,397.02** | **12.47%** overall profit margin |
| **Total Units Sold** | **37,873** | Across 1,862 unique products |
| **Unique Orders** | **5,009** | Jan 3, 2014 – Dec 30, 2017 |
| **Customer Base** | **793** | Consumer, Corporate, Home Office |
| **Geographic Footprint** | **49 States · 531 Cities** | West, East, Central, South (USA) |

---

## 📂 Repository Structure

```text
Task 3/
├── Sample - Superstore.csv             # Raw retail transaction dataset (9,994 rows × 21 columns)
├── T3_Code_Alpha_Visualisation.ipynb   # Main analysis & visualization notebook (40 cells: 25 code, 15 markdown)
└── README.md                           # Project documentation, metrics, and findings
```

---

## 🗂️ Dataset Overview

The dataset [`Sample - Superstore.csv`](Sample%20-%20Superstore.csv) contains **9,994 records** (`latin1` encoding) spanning **4 full calendar years (2014–2017)** with **21 attributes**:

<details>
<summary><strong>Click to expand the full 21-column data dictionary</strong></summary>

| Group | Columns | Description |
| :--- | :--- | :--- |
| **Order & Shipping** | `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode` | Transaction identifiers, dates (`MM/DD/YYYY`), and shipping tier (`Standard Class`, `Second Class`, `First Class`, `Same Day`) |
| **Customer** | `Customer ID`, `Customer Name`, `Segment` | Unique buyer IDs, names, and market segments (`Consumer`, `Corporate`, `Home Office`) |
| **Geography** | `Country`, `City`, `State`, `Postal Code`, `Region` | US location hierarchy across 4 regions (`West`, `East`, `Central`, `South`) |
| **Product** | `Product ID`, `Category`, `Sub-Category`, `Product Name` | 3 top-level categories (`Technology`, `Furniture`, `Office Supplies`) and 17 sub-categories |
| **Financials** | `Sales`, `Quantity`, `Discount`, `Profit` | Revenue (\$), units ordered, discount rate (`0.0`–`0.8`), and net profit/loss (\$) |

</details>

---

## 📊 Visualization Catalog

The notebook [`T3_Code_Alpha_Visualisation.ipynb`](T3_Code_Alpha_Visualisation.ipynb) contains **19 visualizations** organized across 8 analytical themes:

| # | Theme | Chart Type | What It Analyzes |
| :-: | :--- | :--- | :--- |
| 1 | **Category Revenue** | Bar Chart (`sns.barplot`) | Total sales across Technology, Furniture, and Office Supplies |
| 2 | **Category Profit** | Bar Chart (`sns.barplot`) | Total profit comparison highlighting Furniture's thin margin |
| 3 | **Category Side-by-Side** | Subplot Bar Charts (1×2) | Direct visual contrast between category Sales and Profit |
| 4 | **Category Revenue Share** | Pie Chart (`plt.pie`) | Percentage share of total revenue per category |
| 5 | **Regional Sales** | Horizontal Bar Chart | Revenue distribution across West, East, Central, and South |
| 6 | **Regional Profit** | Bar Chart (`sns.barplot`) | Regional profitability revealing Central's margin gap vs. South |
| 7 | **Segment Sales** | Bar Chart (`sns.barplot`) | Revenue split across Consumer, Corporate, and Home Office |
| 8 | **Segment Profit** | Horizontal Bar Chart | Profit contribution by customer segment |
| 9 | **Monthly Seasonality** | Line Chart (`marker="o"`) | Aggregated Jan–Dec sales curve showing Q4 holiday spikes |
| 10 | **Yearly Growth Trend** | Line Chart (`marker="o"`) | Multi-year revenue trajectory from 2014 through 2017 |
| 11 | **Top 10 Sub-Categories (Sales)** | Horizontal Bar Chart | Highest-revenue product lines (`Phones`, `Chairs`, `Storage`, etc.) |
| 12 | **Best vs. Worst Sub-Categories** | Dual Horizontal Bar Charts (1×2) | Top 10 profit leaders vs. bottom 10 / loss-making sub-categories |
| 13 | **Discount Impact** | Scatter Plot (`sns.scatterplot`) | Relationship between discount levels and transaction profit/loss |
| 14 | **Shipping Mode Volume** | Bar Chart | Sales distribution across the four shipping methods |
| 15 | **Variable Relationships** | Correlation Heatmap (`sns.heatmap`) | Pearson correlations among `Sales`, `Profit`, `Quantity`, and `Discount` |
| 16 | **Revenue vs. Profitability** | Scatter Plot (`sns.scatterplot`) | Transaction-level Sales vs. Profit showing high-revenue loss outliers |
| 17 | **Top 10 Customers (Sales)** | Horizontal Bar Chart | Highest-spending individual accounts |
| 18 | **Top 10 Customers (Profit)** | Horizontal Bar Chart | Most profitable accounts (revealing revenue vs. profit divergence) |
| 19 | **Executive Summary Dashboard** | 2×2 Multi-Plot Grid | Combined view of Category Sales, Regional Profit, Yearly Trend, and Discount vs. Profit |

---

## 🔍 Key Insights & Recommendations

### 1. High Revenue ≠ High Profit (The Furniture Margin Trap)
| Category | Total Sales | Share of Sales | Total Profit | Profit Margin |
| :--- | ---: | ---: | ---: | ---: |
| **Technology** | \$836,154.03 | 36.4% | \$145,454.95 | **17.4%** |
| **Furniture** | \$741,999.80 | 32.3% | \$18,451.27 | **2.5%** |
| **Office Supplies** | \$719,047.03 | 31.3% | \$122,490.80 | **17.0%** |

- **Finding:** **Furniture** generates nearly a third of total revenue (\$742.0K) yet contributes only **6.4%** of total profit (\$18.5K) at a razor-thin **2.5% margin**.
- **Sub-Category Loss Drivers:** **Tables** (-\$17,725.48), **Bookcases** (-\$3,472.56), and **Supplies** (-\$1,189.10) are net loss-makers. Meanwhile, **Copiers** (\$55,617.82 profit, **37.2%** margin), **Phones** (\$44,515.73), and **Accessories** (\$41,936.64) carry the bottom line.

### 2. Regional Performance & The Central Margin Gap
| Region | Total Sales | Total Profit | Profit Margin |
| :--- | ---: | ---: | ---: |
| **West** | \$725,457.82 | \$108,418.45 | **14.9%** |
| **East** | \$678,781.24 | \$91,522.78 | **13.5%** |
| **Central** | \$501,239.89 | \$39,706.36 | **7.9%** |
| **South** | \$391,721.91 | \$46,749.43 | **11.9%** |

- **Finding:** **West** leads in both sales and profit. Notably, **Central** sells \$109.5K more than **South** yet earns **\$7,043 less profit** (7.9% vs. 11.9% margin), signaling heavier discounting or unfavorable product mix in the Central region.

### 3. Strong Multi-Year Growth & Q4 Seasonality
- **Year-over-Year Growth:** After a minor dip in 2015 (\$470.5K vs. \$484.2K in 2014), sales surged to **\$609.2K (2016)** and **\$733.2K (2017)**—a **+51.4%** revenue increase over the 4-year period. Total profit grew every single year from **\$49,543.97 (2014)** to **\$93,439.27 (2017)** (**+88.6%**).
- **Seasonal Peaks:** Demand accelerates sharply in Q4—peaking in **November (\$352.5K)**, **December (\$325.3K)**, and **September (\$307.6K)**—while **February (\$59.8K)** is the slowest month.

### 4. Discounting Erodes Profitability
- **Correlation Metrics:**
  - `Sales` vs. `Profit`: **+0.48** (moderate positive correlation)
  - `Discount` vs. `Profit`: **-0.22** (negative correlation—steep discounts frequently push transactions into negative profit)
  - `Quantity` vs. `Sales`: **+0.20** | `Quantity` vs. `Profit`: **+0.07**
- **Customer Paradox:** Top revenue customer **Sean Miller** (\$25,043.05 in sales) actually yielded a net loss of **-\$1,980.74**, whereas **Tamara Chand** (\$19,052.22 in sales) generated **\$8,981.32** in profit—proving that revenue volume alone is a misleading KPI without margin tracking.

### 5. Actionable Business Recommendations
1. **Cap Aggressive Discounting:** Audit discounts above 20–30%, particularly on **Tables** and **Bookcases**, to eliminate systematic margin bleed.
2. **Investigate Central Region Pricing:** Align Central region discount policies and shipping/product mix with West and East benchmarks.
3. **Prioritize High-Margin Tech & Supplies:** Expand promotional focus on **Copiers**, **Accessories**, **Phones**, and high-margin **Paper/Binders** during **September–December** peak demand.
4. **Shift Account Strategy to Profit-Weighted LTV:** Segment VIP customer retention programs by **net profit** rather than gross revenue.

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.8+** (Notebook executed on Python 3.13.9 / Anaconda)
- **Jupyter Notebook** or **JupyterLab** (or VS Code with the Jupyter extension)

### Installation & Execution

1. **Clone or download this repository** and navigate to the project folder:
   ```bash
   cd "Task 3"
   ```

2. **Install required Python libraries:**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook T3_Code_Alpha_Visualisation.ipynb
   ```

4. **Run all cells** (`Kernel` → `Restart & Run All`) to regenerate every chart and the 2×2 Executive Dashboard from [`Sample - Superstore.csv`](Sample%20-%20Superstore.csv).

---

## 🛠️ Tech Stack

- **Data Manipulation:** `pandas`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook (`.ipynb`)

---

<div align="center">

*Prepared as part of **CodeAlpha Data Analytics / Data Visualization — Task 3**.*

</div>
