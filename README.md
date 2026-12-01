# Bank Marketing Campaign & Customer Response Analysis

**Power BI • DAX • Power Query • SQL (verification) • AI-assisted data analysis**

An end-to-end **descriptive business analytics portfolio project** investigating customer responses to historical Portuguese bank telephone campaigns. It combines a two-page interactive Power BI dashboard with independent data-quality checks, subgroup comparisons, and evidence-based recommendations.

> **Project scope:** Historical association and business intelligence—not machine-learning prediction, causal inference, or a live banking dashboard. Data covers **May 2008–November 2010**, and the results should not be interpreted as current market trends.

## Dashboard

### Page 1 — Campaign Overview

![Campaign Overview](screenshots/campaign-overview.png)

Four KPI cards—contact records, subscriptions, non-subscriptions, and subscription rate—plus response comparisons by job category and contact channel. Education and marital-status slicers support interactive exploration.

### Page 2 — Customer Response Insights

![Customer Response Insights](screenshots/customer-response-insights.png)

Comparisons of subscription rates by age group, education, previous campaign outcome and housing-loan status. Both pages use the same DAX measures so rates recompute when report filters change.

**[Open the Power BI report (.pbix)](powerbi/Bank_Marketing_Campaign_Analysis.pbix)** (requires Power BI Desktop).

## Business question

**Which customer and campaign characteristics are associated with term-deposit subscriptions, and which observed differences are useful enough to investigate further?**

The report addresses (1) overall response performance, (2) segmentation by customer characteristics and contact channel, and (3) the relationship between previous campaign outcomes and current response. AI-assisted follow-up analysis then checks whether key aggregate relationships change when stratified by economic conditions.

## Dataset and headline KPIs

| Metric | Verified result |
|---|---:|
| Campaign contact records | **41,188** |
| Subscriptions (`y = yes`) | **4,640** |
| Non-subscriptions (`y = no`) | **36,548** |
| Subscription rate | **11.27%** |
| Input variables | **20** |
| Full-row duplicate observations | **12** (retained) |

The unit of analysis is a **campaign-contact record**, not a confirmed unique customer. There is no customer identifier; “subscription rate” here means the proportion of recorded contacts where `y = yes`.

**Definition:** `Subscription Rate = COUNT(y = 'yes') / COUNT(all contact records)` in the current filter context. Totals above include all original records.

**Source:** [UCI Machine Learning Repository — Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing), specifically `bank-additional-full.csv`. See [Dataset attribution](docs/dataset-and-attribution.md).

## Findings

### 1. Higher response among older contacts requires context

- **Age 60+:** 472 subscriptions from 1,193 records (**39.56%**).
- **Under 60:** 4,168 from 39,995 (**10.42%**).
- However, **85.5%** of age-60+ contacts occur when the recorded three-month Euribor indicator is below 2%, versus **31.2%** for under-60 contacts. Within the Euribor ≥2% group, response rates are **5.78%** (age 60+) and **4.83%** (under 60).

**Implication:** The raw age comparison reflects different contact populations and economic contexts. It is not a standalone basis for age-based targeting.

### 2. Previous campaign success is strongly associated with response

| Previous outcome | Contact records | Subscriptions | Rate |
|---|---:|---:|---:|
| Success | 1,373 | 894 | **65.11%** |
| Failure | 4,252 | 605 | 14.23% |
| No recorded outcome (`nonexistent`) | 35,563 | 3,141 | 8.83% |

**Implication:** Former successful outcomes merit further evaluation for compliant re-engagement, but historical success is not evidence of incremental campaign lift. A prospective controlled test would be required.

### 3. Housing-loan differences reverse when stratified

| Comparison | Loan = yes | Loan = no |
|---|---:|---:|
| Overall subscription rate | **11.62%** | 10.88% |
| Euribor below 2% | 24.09% | **24.83%** |
| Euribor 2% or higher | 4.83% | **4.93%** |

The small overall advantage for housing-loan `yes` **reverses in both Euribor bands**, illustrating why aggregate comparisons can be misleading (a Simpson’s-paradox-style reversal). The original `unknown` housing category was retained; this table compares only the `yes` and `no` groups.

**Implication:** Avoid treating housing-loan status as an independent targeting signal on these historical data alone.

The full calculations, subgroup counts, interpretations and caveats are in **[AI-assisted business insights](docs/ai-assisted-business-insights.md)** and the [reproducible evidence CSVs](evidence/).

## Recommendations (hypotheses to test, not proven outcomes)

1. **Evaluate previously successful contacts** in a consent- and eligibility-compliant outreach pilot, ideally against a randomized holdout; measure incremental subscriptions, contact effort and opt-outs.
2. **Compare like-for-like customer groups** across prior outcomes, contact channels and economic conditions before proposing targeted action; check sample sizes and fairness considerations.
3. **Do not prioritize housing-loan status alone**; the apparent advantage is small and reverses within the exploratory economic bands.

## Tools and work performed

| Tool | Role |
|---|---|
| **Power BI Desktop** | Two-page dashboard, filter interactions and KPI visualizations |
| **Power Query** | Review CSV structure and inferred column types |
| **DAX** | Dynamic counts, subscription rates and age-group calculations |
| **SQL / BigQuery Standard SQL** | Documented, reproducible data-quality and KPI validation queries |
| **ChatGPT Data** | AI-assisted exploratory questions, cross-segment investigation and narrative synthesis |
| **Independent validation** | Cross-check AI-generated findings against the supplied CSV and Power BI's measure definitions |

**AI methodology:** AI assisted with hypothesis generation, subgroup analysis and interpretation; reported numeric claims were recalculated from the source dataset. This is explicitly **AI-assisted analytics**, not a custom-trained AI model, machine-learning project or automated prediction system.

## Data preparation and reliability

- Imported semicolon-delimited CSV; verified column types in Power Query.
- Preserved **41,188** records, including **12 identical full-row observations**, because no unique contact ID is available to prove duplication.
- Retained `unknown` categories rather than guessing or imputing them.
- Treated `pdays = 999` as a special code, **not** a literal 999-day interval. The interaction with prior contact fields is documented in the insights report.
- `duration` is information known **after** a contact; do not use it to claim pre-contact predictive ability.
- `month`/`day_of_week` do not provide complete date or year for exact chronological trend reporting.
- Response percentages are **not** revenue, ROI or unique-person conversion metrics.

See [Methodology and limitations](docs/methodology.md), [validation SQL](sql/data-quality-and-kpi-checks.sql) and [segment-rate evidence](evidence/segment-subscription-rates.csv).

## Repository structure

```text
bank-marketing-campaign-analysis/
├── README.md
├── data/
│   └── bank-additional-full.csv
├── powerbi/
│   └── Bank_Marketing_Campaign_Analysis.pbix
├── screenshots/
│   ├── campaign-overview.png
│   └── customer-response-insights.png
├── sql/
│   └── data-quality-and-kpi-checks.sql
├── evidence/
│   ├── segment-subscription-rates.csv
│   └── euribor-stratified-rates.csv
└── docs/
    ├── ai-assisted-business-insights.md
    ├── dataset-and-attribution.md
    └── methodology.md
```

## How to reproduce

1. Download or clone the repository; open the `.pbix` in Power BI Desktop.
2. Check the unfiltered overview KPIs: **41,188**, **4,640**, **36,548**, **11.27%**.
3. Use the Education/Marital slicers to confirm that cards and charts respond and restore to the full totals when cleared.
4. If Power BI requests a data-source refresh, choose **Transform data → Data source settings** and point the CSV query to your downloaded copy of `data/bank-additional-full.csv` (delimiter **semicolon**).
5. Reproduce the deeper checks using [the DAX Matrix steps](docs/ai-assisted-business-insights.md#verify-the-deeper-findings-in-power-bi-no-python) or load the CSV into BigQuery and run the [SQL](sql/data-quality-and-kpi-checks.sql) after replacing its placeholder table path.
6. Confirm that any resulting subgroup percentages are based on their own record counts; do not average individual percentages across groups.

## References and attribution

- Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- Dataset: https://archive.ics.uci.edu/dataset/222/bank+marketing — **CC BY 4.0**, with source attribution preserved in [dataset-and-attribution.md](docs/dataset-and-attribution.md).

**Portfolio disclaimer:** This is an independent educational analysis of public historical data. It is not affiliated with the source bank and does not provide personalized financial or marketing advice.