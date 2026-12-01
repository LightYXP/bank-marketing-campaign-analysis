# Bank Marketing Campaign & Customer Response Analysis
## AI-assisted business insights and recommendations

**Data source:** UCI Machine Learning Repository, *Bank Marketing*, `bank-additional-full.csv` (41,188 campaign-contact observations; May 2008–November 2010).  
**Analysis tools:** ChatGPT Data (assisted exploration), tabular aggregation and validation; Power BI and DAX dashboard prepared separately by the project author.  
**Outcome:** `y = "yes"` indicates a term-deposit subscription. **Subscription rate = number of `yes` observations / number of observations** in each group. No records were removed, and all figures reflect the original uploaded CSV.

### Executive summary

The overall subscription rate is **11.27% (4,640 / 41,188)**. Three deeper comparisons reveal why a dashboard percentage needs context:

1. **Older contacts have higher observed subscription rates, but economic-period composition matters.** Age 60+: **39.56% (472 / 1,193)** versus under 60: **10.42% (4,168 / 39,995)**. **85.5%** of 60+ observations fall in the low-Euribor group, versus **31.2%** of younger observations.
2. **Previous successful campaign outcomes are strongly associated with current subscriptions.** Recorded previous success: **65.11% (894 / 1,373)** versus no recorded previous outcome: **8.83% (3,141 / 35,563)**. This suggests an audience worth testing, not guaranteed repeat performance.
3. **Housing-loan differences reverse after segmenting by the economic indicator.** Overall, housing-loan `yes` is **11.62%** versus `no` **10.88%**; in **both** Euribor groups the rate is slightly lower for `yes`. This aggregation reversal cautions against housing-loan-based recommendations.

### Finding 1 — Age and the economic-period mix

| Age group | Observations | Subscriptions | Subscription rate |
|---|---:|---:|---:|
| Age 60+ | 1,193 | 472 | 39.56% |
| Under 60 | 39,995 | 4,168 | 10.42% |

The gap is **29.14 percentage points** overall. However, the composition of interest-rate conditions varies sharply across age groups. For an *exploratory* comparison, `euribor3m` was divided into **below 2%** versus **2% or higher**. This is not a validated business threshold, and the rate is an economic-period indicator—not proof of causality.

| `euribor3m` group | Age group | Observations | Subscriptions | Rate |
|---|---|---:|---:|---:|
| Below 2% | 60+ | 1,020 | 462 | 45.29% |
| Below 2% | Under 60 | 12,478 | 2,839 | 22.75% |
| 2% or higher | 60+ | 173 | 10 | 5.78% |
| 2% or higher | Under 60 | 27,517 | 1,329 | 4.83% |

**Interpretation:** The older-group advantage is not uniform across economic contexts. The overall comparison is affected by who was contacted in which conditions. Age, channel, selection policy, campaign period, job and previous contact history may all matter. Use age comparisons for understanding historical patterns—not as a standalone age-based targeting rule. Assess fairness, consent and applicable rules before considering marketing interventions.

### Finding 2 — Previous campaign outcomes

| Previous campaign outcome (`poutcome`) | Observations | Subscriptions | Rate |
|---|---:|---:|---:|
| `success` | 1,373 | 894 | 65.11% |
| `failure` | 4,252 | 605 | 14.23% |
| `nonexistent` | 35,563 | 3,141 | 8.83% |

The difference between `success` and `nonexistent` is **56.28 percentage points** overall.

| Economic indicator | Previous success | No previous recorded outcome |
|---|---|---|
| Euribor below 2% | **66.59%** (891 / 1,338) | **21.25%** (1,829 / 8,607) |
| Euribor 2% or higher | **8.57%** (3 / 35) | **4.87%** (1,312 / 26,956) |

**Interpretation:** The association persists in the low-Euribor group, where most of the previous successes occur. The higher-Euribor group has only **35** previous-success observations, so its estimated rate is unstable. Prior success may identify a high-response audience, but differences in outreach history, timing, selection and eligibility prevent causal interpretation.

### Finding 3 — Housing-loan aggregation reversal

| Comparison group | Housing loan `yes` | Housing loan `no` | Difference (`yes` − `no`) |
|---|---|---|---:|
| Overall | **11.62%** (2,507 / 21,576) | **10.88%** (2,026 / 18,622) | **+0.74 pp** |
| Euribor below 2% | **24.09%** (1,833 / 7,610) | **24.83%** (1,383 / 5,569) | **−0.74 pp** |
| Euribor 2% or higher | **4.83%** (674 / 13,966) | **4.93%** (643 / 13,053) | **−0.10 pp** |

The `unknown` housing-loan category (990 records) is retained in the original dataset and excluded only from this *yes-versus-no* comparison. The direction of the apparent housing-loan difference reverses inside both economic groups. This is a Simpson's-paradox-style aggregation reversal and illustrates confounding by segment composition. It is **not** evidence that having or lacking a housing loan affects subscription decisions.

### Three provisional business recommendations

1. **Test compliant re-engagement of previously successful contacts.** Use *current* eligible customers with valid marketing consent, and compare a targeted outreach pilot with a suitable control or randomized holdout. Track incremental subscriptions, contact effort and opt-outs. Historical rates are not a prospective success forecast.
2. **Analyze age-group differences within comparable contexts before acting.** Review age with economic conditions, contact channel, previous outcomes and contact counts. Verify subgroup sample sizes and fairness implications; do not use age alone to determine outreach priority.
3. **Do not rely on housing-loan status as a primary segment.** The overall difference is small and reverses within both economic groups. Prioritize stronger, reproducible associations and further validation instead of building a campaign rule from this variable.

### Verify the deeper findings in Power BI (no Python)

These checks can be performed on a *temporary verification page*, leaving the two finished dashboard pages unchanged.

**Step A — Define two exploratory groups** using **Modeling → New column** (replace the table name if necessary):

```dax
Age 60 Segment =
IF('Bank Marketing'[age] >= 60, "60+", "Under 60")

Euribor Band =
IF('Bank Marketing'[euribor3m] < 2, "Below 2%", "2% or higher")
```

**Step B — Verify age/economic-group findings.** Insert a **Matrix**:
- Rows: `Euribor Band`, then `Age 60 Segment`
- Values: `[Total Records]`, `[Subscriptions]`, `[Subscription Rate]`
- Check the four subgroups against the table above, with no other filters.

**Step C — Verify previous outcomes.** Matrix rows: `Euribor Band`, then `poutcome`; values: the same three measures.

**Step D — Verify the housing-loan reversal.** Matrix rows: `Euribor Band`, then `housing`; values: the same measures. Keep `unknown` visible in the validation matrix.

**Step E — Check filter behavior.** Clear temporary slicers and verify the whole dataset returns to 41,188 observations, 4,640 subscriptions and 11.27% subscription rate.

### Limitations and methodological notes

- This is **descriptive, AI-assisted analytics**, not machine-learning prediction and not causal analysis. The AI-assisted workflow identified questions and helped compare subgroups; figures were independently recalculated from the supplied CSV before being reported.
- The records are **campaign contacts**, not confirmed unique customers. There is no unique contact/customer identifier and **12 exact duplicate rows** have been preserved rather than automatically removed.
- `unknown` is a meaningful recorded value in several categorical fields. `pdays = 999` is a special value, not a literal 999-day interval; no blind imputation or automatic row deletion was performed.
- The file reflects historical Portuguese banking campaigns from **2008–2010**; it should not be presented as current bank-marketing performance. The CSV does not include a full contact date/year field for exact year-based trend analysis.
- Some subgroup comparisons are small (for example 35 higher-Euribor previous-success records) and should not be overinterpreted.
- Last-contact `duration` is post-contact information and **must not be treated as a feature available before outreach**. No prediction or financial ROI claims are made: revenue, contact costs, and consent status are not provided.
- The Euribor threshold **2%** was selected for a transparent exploratory contrast; alternate grouping/continuous analysis may yield different descriptions and should be tested for robustness.
- `poutcome = nonexistent` is labeled **no recorded previous outcome**, rather than interpreted as a guaranteed unique customer who was never contacted.

### Reproducibility and attribution

- Calculation: `subscriptions = count(y == "yes")`; `records = group row count`; `subscription rate = subscriptions / records × 100`.
- Source file: `bank-additional-full.csv`, semicolon-delimited; no modifications to the original records.
- Dataset citation: Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- Source page: https://archive.ics.uci.edu/dataset/222/bank+marketing — licensed under **CC BY 4.0**. Include attribution if distributing the dataset with the portfolio.
