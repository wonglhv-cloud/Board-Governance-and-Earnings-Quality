# Board Governance and Earnings Quality

## Research Question

Does board structure shape the quality of financial reporting and firm performance? This project examines four related questions:

1. Are more independent boards associated with higher-quality earnings?
2. Does the composition of director pay — cash versus option-based compensation — affect earnings quality and accounting performance?
3. Is director "busyness" (the number of concurrent board seats) associated with earnings quality?
4. Is stronger board governance associated with superior future abnormal stock returns?

## Data

A multi-year panel of U.S. publicly traded firms constructed from three WRDS databases:

- **BoardEx North America** — board and director-level governance and remuneration attributes: `na_wrds_company_profile`, `na_dir_standard_remun`, `na_options_compensation`, and `na_board_characteristics`.
- **Compustat** — annual accounting fundamentals and industry classifications: `comp.funda` and `comp.company`.
- **CRSP** — monthly security and market index returns: `crsp.ccmxpf_lnkhist`, `crsp.msf`, `crsp.msi`.

The three databases were linked in four steps: BoardEx-to-Compustat via 10-digit CIK, Compustat-to-CRSP via the CRSP-Compustat Merged link history (link types LU/LC, primary links P/C), BoardEx firm-year aggregation of director pay and board characteristics, and forward-return alignment assuming a filing date four months after fiscal year-end. Sample: fiscal years 2015–2026 with 2015 retained as a one-year lag buffer; final samples of **N = 26,101** firm-years for earnings quality/ROA and **N = 24,751** for returns (**N = 18,116** when adding |Accruals| as a channel).

> **Data availability note:** The raw data are licensed (BoardEx, Compustat, CRSP) and are **not** included in this repository. Only the analysis code and output are shared. The data can be accessed through the university's licensed databases (WRDS).

## Method

1. **Earnings quality** — absolute and signed balance-sheet accruals scaled by average total assets (`abs_acc`, `acc_comp`).
2. **Governance variables** — board independence (share of non-executive directors, `board_ind`), option pay share (`opt_share`), log cash pay (`ln_cash_pay`), and concurrent listed board seats (`curr_boards`).
3. **Controls and fixed effects** — log assets, leverage, market-to-book; fiscal-year and 2-digit SIC industry fixed effects.
4. **Return test** — 12-month cumulative market-adjusted return starting four months after fiscal year-end (`cum_ret_12m`).
5. **Inference and robustness** — residual diagnostics, bootstrap inference, alternative specifications, and sensitivity checks; all variables winsorized at the 1st and 99th percentiles.

## Main Findings

- **Board independence (H1):** Consistent with the monitoring view, higher board independence is associated with **lower accrual magnitude** and **higher ROA**; the higher-independence subsample shows lower |Accruals| and stronger operating profitability than the lower-independence group.
- **Option pay (H2):** The share of option-based director pay shows a negative bivariate association with |Accruals| and a positive association with ROA, but with heavy mass near zero (median option share = 0) and high correlation with cash pay, the incremental effect is nuanced — see regression tables.
- **Director busyness (H3):** Concurrent board seats are positively associated with accrual intensity and negatively with ROA at the bivariate level, consistent with time constraints weakening oversight, though the formal sign is estimated in the multivariate models.
- **Future abnormal returns (H4):** Correlations between governance variables and 12-month forward abnormal returns are modest, foreshadowing **weaker return predictability** than for contemporaneous accounting outcomes.

*(Replace/extend the above with your actual coefficient signs and significance levels from Section 4 tables, and note whether each hypothesis is supported.)*

## Files

- `Final-project-3112.Rmd` — full R Markdown source (data pipeline, models, tables, figures).
- `index.html` — knitted report with all code, output, and charts.
- `README.md` — this file.

## How to Reproduce

1. Access BoardEx, Compustat, and CRSP through WRDS (licensed access required).
2. Run the `.Rmd` file in R/RStudio, updating the data file paths at the top of the script.
3. Knit to HTML to regenerate `index.html`.
