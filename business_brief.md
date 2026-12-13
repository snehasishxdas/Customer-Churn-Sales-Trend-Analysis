# E-commerce Sales Trends & Customer Value

## Context
This analysis asks when revenue peaks, which product categories contribute most, and how concentrated annual sales are among customers. It uses 2,400 generated orders from 2025, totaling **1.466 million synthetic currency units**. Each row is one order; amounts represent gross sales, without returns, discounts, costs, or margin. The dataset is simulated—not actual customer or public retail data—and the results are illustrative, not forecasts.

## Key findings
- **Seasonality:** December was the strongest month at **158,853**; February was the weakest at **77,656**. December revenue was **2.05×** February and grew **17.0%** month over month. This single simulated year cannot establish a recurring seasonal pattern.
- **Category performance:** Electronics led with **597,161** in revenue (**40.7%** of total) and a **1,034.94** average order value. Home and Fashion contributed **26.4%** and **26.0%**, respectively; Books contributed **6.8%**.
- **Customer concentration:** The top-spend 10%—**39 of 386 customers** who placed an order—generated **41.5%** of revenue. The next 20% (78 customers) generated another **28.0%**. The top 20% together generated **58.2%**, below the classic 80/20 benchmark.
- **Data checks:** No missing values or duplicate rows were found. The dataset includes order dates, customer IDs, categories, and amounts; it has no customer inactivity or churn labels.

## Recommendations
1. **Plan for the year-end peak, but validate before committing inventory.** December revenue was 2.05× February in this example. Check at least two to three years of actual monthly sales and stockout history; then set seasonal inventory and campaign plans against the confirmed pattern.
2. **Test a targeted VIP retention offer.** The top 10% generated 41.5% of revenue. Pilot a margin-aware loyalty benefit with a control group, tracking repeat-purchase rate, incremental gross margin, and offer cost—not just redemption.
3. **Run a measured Electronics cross-sell test.** Electronics contributed 40.7% of revenue. Test relevant add-ons or bundles with a small customer cohort and compare conversion and incremental margin against a control. For the 78-customer Growth tier (28.0% of revenue), separately test a second-purchase incentive.

## Next steps
Validate these patterns on permissioned, privacy-safe transaction data; include returns, discounts, cost, and margin; and define customer recency/inactivity before making churn claims. Run controlled tests and review the KPIs above before scaling. The notebook contains the reproducible generator, date features, monthly trend and MoM calculations, category groupby and month-by-category pivot, customer tiers, charts, and detailed outputs.

**Data note:** Generated locally with a fixed random seed; no public dataset or real personal customer data was used. Currency is an arbitrary synthetic unit.
