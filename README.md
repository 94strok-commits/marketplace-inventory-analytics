# Marketplace Inventory, Procurement & Profitability Analysis

An end-to-end business analytics project investigating how a marketplace wholesale business can improve profitability and make better use of existing working capital through inventory optimization, procurement prioritization and risk management.

## Project overview

The analysis uses an anonymized SKU-level dataset from a marketplace wholesale operation. It combines a current inventory snapshot with historical sales, profitability, refunds and availability indicators across 5-, 10-, 30-, 60- and 90-day periods.

| Portfolio metric | Value |
|---|---:|
| Source dataset | 19,466 SKUs / 94 columns |
| SKUs retained for analysis | 19,450 |
| Current inventory investment | $1,120,496 |
| Units sold (90 days) | 143,925 |
| Net profit (90 days) | $303,477 |

The project addresses 13 business questions at five analytical levels: SKU, buyer, supplier, brand and category.

[Open the analysis notebook](marketplace_inventory_analysis.ipynb)

## Business objectives

- Identify dead stock, excess inventory, aged stock and operationally blocked inventory.
- Identify recurring financial losses, refund risks and procurement pricing opportunities.
- Estimate historical profit opportunities associated with insufficient product availability.
- Prioritize replenishment, inventory recovery and supplier negotiations under limited procurement budgets.
- Assess portfolio concentration, demand dynamics and strategic growth opportunities.

## Analytical workflow

| Stage | Methods |
|---|---|
| Data quality | Schema checks, missing values, duplicate detection, date conversion and cost imputation |
| Feature engineering | Sales velocity, stock coverage, inventory value, lead-time coverage, sales momentum and refund rates |
| Risk and opportunity detection | Rule-based flags and percentile-based thresholds |
| Portfolio benchmarking | Buyer, supplier, brand and category scorecards; category-adjusted buyer benchmarks |
| Diagnostic analysis | Pareto and ABC analysis, concentration analysis, pricing and profitability reviews, availability-adjusted demand |
| Exploratory segmentation | Spearman correlations, outlier clipping, log transformation, standardization, K-means, silhouette analysis, PCA and Adjusted Rand Index |
| Financial scenarios | Liquidation recovery, greedy budget-constrained capital allocation, loss reduction and procurement savings |
| Business recommendations | Financial prioritization, management action plans and reconciliation checks |

## Key findings

### 1. Working capital optimization

- **$133,653** in problematic inventory was identified across 1,759 SKUs.
- Just **653 SKUs (3.36% of the analytical portfolio)** account for approximately 80% of problematic capital.
- Liquidation candidates represent approximately **$100,841** in current FBA inventory cost.

These findings support a phased SKU-level inventory review rather than indiscriminate reductions in procurement budgets.

![Inventory optimization roadmap: 210, 653 and 1,759 SKUs cover 50.1%, 80% and 100% of problematic capital](images/inventory_optimization.png)

### 2. Category-adjusted buyer benchmarking

Comparing buyer portfolios without accounting for category mix can produce misleading performance comparisons. A category-adjusted benchmark estimates expected problematic inventory capital from the category composition of each portfolio.

The benchmark covers 92.95% of analytical inventory capital. Buyer 12 has the largest positive financial deviation ($14,012), while Buyer 09 has the largest relative deviation (+57.34 percentage points). These results identify priorities for investigation rather than establish individual causal responsibility.

![Category-adjusted problem inventory capital gap for nine buyers with sufficient coverage](images/buyer_benchmarking.png)

### 3. Profitability and availability

- Historical financial losses totaled **$59,366**, including $8,983 in persistent losses.
- Estimated historical missed profit associated with insufficient availability totaled **$170,835**.
- Current replenishment candidates require approximately **$307,490** in known procurement capital.

Historical missed profit is a modeled historical opportunity, not a forecast of future earnings. Current replenishment requirements are assessed separately.

### 4. Exploratory SKU segmentation

K-means identified seven economically interpretable segments across **15,911 SKUs (81.8% of the analytical portfolio)**.

| Segment | Key observation |
|---|---|
| High-Velocity Core | 4.2% of clustered SKUs generate 33.9% of clustered net profit |
| Capital-Intensive Portfolio | 56.6% of clustered inventory capital generates 32.1% of clustered net profit |
| Return-Heavy Loss Segment | 3.2% of clustered SKUs account for 23.8% of clustered financial losses |
| High-ROI Long Tail | 1.3% of clustered inventory capital generates 9.0% of clustered net profit |

The selected seven-cluster solution achieved a sampled silhouette score of 0.261 and a mean initialization ARI of 0.995. The results are stable under the tested initializations, but cluster separation is limited. The segmentation complements the primary rule-based analysis; it is not a predictive model.

![Economic contribution of seven SKU segments by SKU share, profit share and inventory capital share](images/sku_segmentation.png)

## Financial scenario analysis

Three hypothetical management scenarios evaluate the potential recovery and reallocation of inventory capital, as well as conditional opportunities for reducing financial losses and procurement costs.

| Financial indicator | Conservative | Base | Optimistic |
|---|---:|---:|---:|
| Potential net cash recovery | $30,252 | $50,420 | $70,588 |
| Funded replenishment SKUs | 271 | 395 | 552 |
| Procurement requirement coverage | 9.84% | 16.40% | 22.97% |
| Historical opportunity coverage | 40.01% | 53.10% | 62.95% |
| Conditional profit improvement | $7,603 | $15,600 | $36,114 |
| Relative to historical net profit | 2.51% | 5.14% | 11.90% |

Under the base scenario, the capital-efficiency ranking strategy allocates approximately $50,418 to 395 SKUs. It covers $38,776 in estimated historical missed profit, outperforming the high-ROI strategy by 15.1% and the absolute historical-opportunity strategy by 62.6% under nearly identical budgets.

![Historical opportunity covered by three ranking strategies under the same capital budget](images/capital_allocation.png)

Cash recovery, historical missed profit coverage and conditional profit improvement are economically distinct indicators. They must not be added together or interpreted as guaranteed incremental profit.

![Comparison of conservative, base and optimistic scenarios by cash recovery, historical opportunity covered and conditional profit improvement](images/financial_impact.png)

*The README charts are static summaries reproduced from the saved numerical results; the notebook contains the interactive Plotly analysis.*

## Management recommendations

1. Prioritize financially significant dead stock, excess inventory and persistently unprofitable products.
2. Resolve operational restrictions and investigate refund-related risks.
3. Review procurement price competitiveness and negotiate improved supplier terms.
4. Reallocate available capital selectively to commercially viable replenishment opportunities.
5. Test category and brand expansion opportunities using controlled purchasing decisions and monitor realized outcomes.

## Technology stack

- **Python** — data manipulation, functions and business logic
- **Pandas and NumPy** — preparation, feature engineering, aggregation and validation
- **Plotly** — interactive charts, analytical dashboards and visualizations
- **Scikit-learn** — standardization, K-means, PCA and clustering evaluation
- **JupyterLab** — reproducible analytical workflow and documented findings

## Repository structure

```text
marketplace-inventory-analytics/
├── README.md
├── marketplace_inventory_analysis.ipynb
├── requirements.txt
├── .gitignore
├── images/
│   ├── inventory_optimization.png
│   ├── buyer_benchmarking.png
│   ├── sku_segmentation.png
│   ├── capital_allocation.png
│   └── financial_impact.png
└── data/
    └── marketplace_data_anonymized.csv
```

## Getting started

Install the dependencies in a dedicated Python environment:

```bash
python -m venv .venv
```

Activate the environment (Windows PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Then install the dependencies and launch JupyterLab from the project directory:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `marketplace_inventory_analysis.ipynb` and run the notebook from a fresh kernel. The input file must be available at `data/marketplace_data_anonymized.csv`. Interactive visualizations are best explored in JupyterLab.

The workflow includes data quality, flag consistency, scorecard, benchmark and financial reconciliation checks. These establish internal consistency, not the accuracy of future financial outcomes.

## Limitations and future development

- The dataset combines a current inventory snapshot with historical performance metrics; time-series forecasting is not performed.
- Inventory aging records are incomplete, and missing average costs are supplemented using available purchase prices.
- Historical profit relative to current inventory investment is a capital productivity proxy, not a formal return on invested capital measure.
- Historical demand adjustments and financial scenario assumptions have not been validated against future outcomes.
- The capital allocation procedure is a greedy heuristic, not a globally optimal solution.
- Minimum order quantities, logistics costs, supplier availability and future demand uncertainty are not fully represented.

Future work will focus on historical inventory snapshots, demand forecasting, predictive risk modeling and procurement optimization.

**Conclusion:** the analysis supports improving the allocation of existing working capital before expanding inventory investment.
