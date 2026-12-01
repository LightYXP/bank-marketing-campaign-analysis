# Methods and validation

## Scope and grain

We analyze the UCI Bank Marketing `bank-additional-full.csv` data, a 41,188-row historical dataset. Each row is treated as one campaign-contact observation; rows are not assumed to represent unique people.

## Metric definitions

- `Contact Records = COUNTROWS('Bank Marketing')`
- `Subscriptions = CALCULATE(COUNTROWS('Bank Marketing'), 'Bank Marketing'[y] = "yes")`
- `Non-Subscriptions = CALCULATE(COUNTROWS('Bank Marketing'), 'Bank Marketing'[y] = "no")`
- `Subscription Rate = DIVIDE([Subscriptions], [Contact Records], 0)` formatted as a percentage with two decimals.

The DAX table name is illustrative; use the table name assigned in Power BI.

## Age groups

Power BI calculated column `Age Group`: `Under 30`, `30-39`, `40-49`, `50-59`, and `60+`; each group has its own subscription-rate denominator. A numeric `Age Group Sort` column preserves the natural order.

## Data-quality checks

| Check | Result | Treatment |
|---|---:|---|
| Rows | 41,188 | Original records kept |
| Feature columns | 20, plus target `y` | No unexplained columns dropped |
| Exact duplicate rows | 12 | Retained without contact identifier |
| Null cells | 0 | Does not imply complete categorical information |
| `unknown` in `default` | 8,597 | Preserved, not imputed |
| `unknown` in `education` | 1,731 | Preserved, not imputed |
| `unknown` in `housing` and `loan` | 990 each | Preserved, not imputed |
| `unknown` in `job` / `marital` | 330 / 80 | Preserved, not imputed |
| `pdays = 999` | 39,673 | Special code, not days |
| `pdays = 999` and `previous > 0` | 4,110 | Preserved; conventions require caution |

## Stratification

Exploratory comparisons split `euribor3m` at 2%. The threshold is a transparent analytical device, **not** a bank policy, optimized rule, or causal adjustment. Age and housing associations can be distorted by differences in the underlying economic-period mix. Avoid using sensitive demographic traits as standalone targeting criteria.

## Key analytical limitations

- Historical 2008–2010 campaigns are not current observations.
- No unique customer IDs, detailed costs, campaign profits, opt-out/consent fields or complete dates.
- `duration` is only known after contact, so any pre-call targeting analysis using it would leak future information.
- Groups with a small record count (e.g., `education = illiterate`, 18 records) can have unstable percentages.
- `poutcome = nonexistent` means no recorded prior campaign outcome; do not generalize it to never contacted in any possible context.
- All observed patterns are descriptive and subject to selection and period confounding. Avoid causal, ROI, or predictive claims.

## AI-assisted analysis and verification

The project used ChatGPT Data to propose comparisons, investigate subgroup patterns and help communicate findings. Recalculated source counts and rates are included in the `evidence/` CSVs; SQL queries and Power BI measures allow independent spot checks. The project does not claim production-grade data engineering, machine learning, model training or Python development.

For all cited percentages: `100 × subscriptions / records`. This is calculated *after* applying filters, and group percentages are not averaged to obtain totals.
