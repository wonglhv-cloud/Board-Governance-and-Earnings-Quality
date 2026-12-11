# Board-Governance-and-Earnings-Quality
## Research Question

Does board structure shape the quality of financial reporting? This project examines three related questions:

1. Do firms with more **independent boards** report **higher-quality earnings** (lower discretionary accruals)?
2. Does the **composition of director pay** — cash versus option-based compensation — affect earnings quality?
3. Is board governance reflected in **future stock returns**?

## Data

- **BoardEx North America** — director characteristics, board independence, and the Annual Remuneration and Annual Option-Based Compensation feeds to measure how directors are paid.
- **Compustat** — financial statement variables used to estimate accruals and earnings quality.
- **CRSP** — stock returns used to test whether governance predicts future performance.

Linking tables in BoardEx were used to match directors and firms across the three databases (by firm identifiers and fiscal year).

> **Data availability note:** The raw data are licensed (BoardEx, Compustat, CRSP) and are **not** included in this repository. Only the analysis code and output are shared. The data can be accessed through the university's licensed databases (WRDS).

## Method

1. **Earnings quality measure** — Estimated discretionary accruals using a modified Jones (1991) model, regressing total accruals on changes in revenue and property, plant & equipment, then taking the residuals.
2. **Board governance variables** — Board independence (share of independent directors), cash compensation, and option-based compensation from BoardEx.
3. **Regression analysis** — Panel regressions of discretionary accruals (and absolute accruals) on board governance variables, controlling for firm size, leverage, growth, and industry/year fixed effects.
4. **Return test** — Sorted firms into portfolios by board governance score and compared subsequent risk-adjusted stock returns (Fama-French or market model) using CRSP data.

## Main Findings

- [e.g., Firms with a higher share of independent directors had **lower discretionary accruals**, suggesting more independent boards are associated with higher earnings quality.]
- [e.g., **Option-based director pay** was associated with [higher/lower] earnings quality than cash pay, consistent with [your interpretation].]
- [e.g., A long-short portfolio based on board governance did **not** earn statistically significant abnormal returns after controlling for known risk factors.]
