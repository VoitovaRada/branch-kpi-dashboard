# Bank Branch KPI Dashboard (2025)

A self-directed portfolio project analyzing a fictional bank branch's annual sales performance, built to practice the skills of a Junior Data & Business Analyst: framing a business question, cleaning messy real-world-style data, building pivot analysis, and delivering a decision-ready dashboard.

**Note on the data:** all data in this project is synthetic and fictional. It does not represent any real bank, branch, or employee, including any real employer.

## Business task (Ask phase)

**Business task.** Understand why the branch is not meeting its 2025 annual sales plan, and determine how much of the gap is driven by products, individual managers, or seasonal demand patterns.

**Stakeholder.** The branch director — wants to know where to focus attention and where to put in effort.

**Key questions**
1. What % of the annual plan was achieved overall, by quarter, and by month?
2. Which products consistently miss their targets, and by how much?
3. Which managers are over- or under-performing, and how has this changed over the year?
4. Is there seasonality in product demand, and does the plan account for it?
5. *Limitation:* there is no data on manager leave/sick days, so month-to-month dips cannot be reliably attributed to personal performance without that information — this should be checked separately before drawing conclusions about any individual.

**Deliverable.** A cleaned dataset, a set of pivot-table analyses, a one-page dashboard, and a short set of findings and recommendations for the director.

**Success criteria.** Each key question above is answered with data, and the findings translate into concrete, actionable recommendations.

## Data

Three source files, covering one fictional branch, 2025, 8 managers, 6 products:

- `sales_2025.csv` — monthly plan vs. actual, by manager and product (units and revenue)
- `managers.csv` — manager roster: name, role, hire date
- `traffic_2025.csv` — customers served and average service time, by manager and month

The raw file intentionally contains realistic data-quality issues, planted to practice cleaning: duplicate rows, missing values, inconsistent text formatting, and a data-entry outlier.

## Data cleaning

Issues found and how they were resolved:

| Issue | Found | Resolution |
|---|---|---|
| Exact duplicate rows | 6 pairs (12 rows) | Verified with a composite-key + COUNTIF check, then removed manually after isolating them with a filter |
| Inconsistent spelling/casing (`product`, `manager_id`) | product had case/spacing variants; manager IDs mixed case | Standardized via Find & Replace and `UPPER()` |
| Missing `fact_units` (revenue was still known) | 10 of 570 rows | Imputed with the per-product average (not a single overall average, since typical order sizes vary a lot by product), flagged in a separate column so estimated values stay distinguishable from real ones |
| Outlier | 1 row, value 10x too high | Identified by sorting, cross-checked against the row's other columns, corrected as an apparent data-entry error (extra digit) |

Formulas relied on `ARRAYFORMULA` throughout for bulk edits (fills a whole column from one formula, avoiding the risk of Sheets' autofill drag altering adjacent real data), plus `UNIQUE`, `COUNTBLANK`, `COUNTIF`, `AVERAGEIF`, and `VLOOKUP`.

## Analysis

Five pivot tables, each mapped to one key question:

1. **Plan fulfillment by month/quarter** — the branch starts the year well under plan (~77–81% in Jan/Feb), dips again slightly in June, then crosses 100% from September and finishes the year around 108–110% in Nov/Dec. Full-year fulfillment: **~94.6%**.
2. **Plan fulfillment by product** — only Debit cards (~102–103%) and Deposits (~105–106%) meet or exceed their annual target. Insurance is the clear laggard (~76%); the rest sit in the low-to-mid 90s.
3. **Plan fulfillment by manager, with monthly trend** — two managers (M01, M06) consistently meet or exceed plan across most months. One manager (M03) never crosses 100% in any single month of the year. One manager (M05) joined in February and shows a steady month-over-month ramp-up rather than a flat shortfall.
4. **Manager × product breakdown** — used to check whether the Insurance shortfall is one person's problem or shared across the team.
5. **Seasonality (actual sales only, plan excluded)** — 5 of 6 products peak in Q4 (Oct/Nov/Dec): Deposit, Consumer loan, Credit card, and Long-term savings all show their strongest month late in the year. Debit cards are the exception, peaking in August.

## Key findings

- The branch's overall shortfall is concentrated in the first eight months of the year; from September it is running ahead of plan. Part of this is genuine seasonal demand (see below), and part of it is that the plan itself is not flat — it steps up each quarter, so the branch has to out-grow an already-rising target, not just catch up to a fixed one.
- The plan does not appear to be adjusted for product-level seasonality: it changes only by calendar quarter, while several products show real month-to-month demand swings within a quarter.
- Insurance underperforms across nearly the whole team, not just one manager — this points toward the target itself (or the sales approach used team-wide) rather than an individual performance issue. One manager (M06) is a clear exception and consistently strong on Insurance; understanding what that manager does differently could be a useful next step for the director, before assuming everyone else simply needs more training.
- One manager (M03) shows no month above 100% all year — a genuine, sustained gap worth investigating for root cause.
- One manager (M05) is a recent hire (Feb 2025) whose numbers improve steadily through the year — this looks like a normal ramp-up curve, not a stable performance problem.
- Five of six products peak in Q4, consistent with a "big financial decisions cluster at year-end" pattern (loans, deposits, long-term savings). Debit cards break that pattern, peaking in August — a plausible explanation is late-summer account activity (people returning from vacation, students receiving a card ahead of the school year), but this is an assumption based on general banking behavior, not something the dataset itself can confirm.

## Recommendations for the branch director

1. Review whether the Insurance sales target is realistic for the team as a whole, and study what the top-performing manager (M06) does differently on this product before assuming a team-wide training gap.
2. Investigate the specific root cause behind M03's sustained underperformance (product knowledge gap? client flow issue? something else?) before any decision about the role — the data flags the gap but doesn't explain it.
3. Give the newest hire (M05) more ramp-up time rather than treating the current shortfall as a fixed trait — the monthly trend is clearly improving.
4. Consider building product-level seasonality into how the plan is set, rather than only stepping it up by calendar quarter — this would make the target harder to game with seasonal timing and easier to evaluate fairly month to month.
5. Before drawing conclusions about any individual manager's monthly dips, check attendance/leave records — this dataset does not include them, and a slow month could reflect an absence rather than performance.

## Limitations

- All data is synthetic, generated for practice purposes.
- 10 of 570 rows (~1.8%) have an estimated (not actual) `fact_units` value, flagged in the data.
- No data on employee attendance, leave, or sick days.
- No customer-level or channel-level detail — traffic is only available in aggregate per manager per month.

## Tools used

Google Sheets — formulas (`ARRAYFORMULA`, `AVERAGEIF`, `VLOOKUP`, `COUNTIF`, `UNIQUE`, `COUNTBLANK`), pivot tables, calculated fields, conditional formatting (color-scale heatmap), and charts.
