# Stress Testing Light: Build Handoff

Dec 2, 2026 · @Tyler

## How to use this handoff

This document is a self-contained brief for rebuilding the stress testing light tool at work with real data. It assumes the reader, human or AI, has seen none of the earlier conversations.

It supports two jobs:

1. **Rebuild the Excel example with real numbers** as a way to communicate the idea to the team. It shows the math on a few real numbers and is not where analysis happens. The method and Excel sections cover this.
2. **Build a dbt and Python scaffold** where all iteration and testing happens: segments, macro variables, fits, checks and the comparison to the internal Fed stress test. The sections from the data layer onward cover this.

Suggested use with AI tools:

- **Planning model (Opus 5.5 or similar):** paste the whole document, then the planning prompt in the last section. Use it to resolve the open questions and adapt the plan to the actual table names.
- **Build agent (Antigravity or similar):** paste the whole document, then the build prompt in the last section. Work one milestone at a time and review each before moving on.

No bank data appears here. Every number is illustrative. Table names, column names and file names are proposals to be mapped to what exists.

## How the pieces fit

&#91;embedded content: build architecture · 4 stages, 1 config input\]

dbt prepares fixed tables once. The Python harness reads them, and a YAML file decides which segments and variables each run tests, so a new idea is a config edit and not a code change.

## Where the design stands

The tool answers one question fast: what happens to commercial portfolio losses over nine quarters under scenario X. It is not meant to challenge the official stress test. The decisions below are settled unless the data contradicts them.

| Decision | Choice | Reason |
| --- | --- | --- |
| Scope | Commercial loans, nine quarterly periods, expected loss only | Matches the scenario horizon; no loss distribution or capital measures |
| Scenario source | Moody's Scenario Studio macro paths | Already licensed; gives macro paths only, not credit metrics |
| Rating inputs | 20-point obligor rating mapped to PD; 13-point LGD grade mapped to LGD % | Existing scales, used as they are |
| PD type | Point-in-time assumed, to be confirmed | Not yet confirmed. The EC framework appears to treat Master Scale PDs as through-the-cycle. The engine supports both through a pd\_type setting, and the 2008 back-test decides; see the method section |
| How stress moves PD | Probit shift: add one number (delta) to each loan's PD in z-score space | One number per segment and quarter handles strong and weak credits correctly; PDs stay below 100% |
| How stress moves LGD | Additive shift in percentage points, capped at 100% | A multiplier breaks the cap on high LGD grades |
| Calibration target | Internal default and loss history back to 2006 | Covers the 2008 to 2010 downturn; independent of the approved models |
| Role of the internal Fed stress test output | Check only, not calibration | Loan-level results for three scenarios back to 2019 give a benchmark by segment |
| Macro link | Delta = beta x change in one macro variable, per segment | The data supports one or two variables per segment at most |
| COVID quarters | Fit with and without; default is without | Relief programs broke the usual link between unemployment and defaults |
| Rating migration | Out of scope for version 1 | Needs transition matrices; only worth it if grade-level outputs are required |
| Reporting | Dollars, loss rates, and notch-equivalents | Notches are how credit officers read stress |

Two rejected alternatives are worth knowing. A flat PD multiplier was dropped because it overstates stress on weak credits and understates it on strong ones. Calibrating to the approved model output was dropped as the primary method because the tool would then inherit that model's blind spots; it stays as the check.

Governance note: fitting a macro link to history is estimation, so model risk will likely treat this as a model. Earlier research found SR 11-7 was replaced by revised interagency guidance in April 2026; confirm the current classification rules with model risk before describing the tool as anything else. Describe it accurately as a probit shift calibrated to internal history and benchmarked against the approved stress models.

## Method specification

Stress is one number per segment and quarter, delta, added to each loan's PD after converting the PD to a z-score. Delta comes from a straight-line link to one macro variable, fitted on history.

Notation: s is a segment, t a historical quarter, h a horizon quarter from 1 to 9, i a loan. Phi is the standard normal distribution function (`NORMSDIST` in Excel, `scipy.stats.norm.cdf` in Python) and its inverse is the probit (`NORMSINV`, `norm.ppf`).

### Step 1: measure history

For each segment and quarter, compute a quarterly default rate as a rolling four-quarter average, because single quarters are sparse. Convert it to a z-score and subtract the segment's long-run average z-score.

```latex
z_{s,t} = \Phi^{-1}(DR_{s,t}), \qquad \delta_{s,t} = z_{s,t} - \bar{z}_s
```

Do the same for the macro variable, with a sign so that positive always means worse, and an optional lag of L quarters.

```latex
x_{s,t} = sign_s \cdot (m_{s,t-L} - \bar{m}_s)
```

The sign is +1 for variables where up is bad (unemployment, spreads, vacancy) and -1 where down is bad (price indexes, GDP, rents). Averages use only the quarters included in the fit.

### Step 2: fit the link

Beta is the slope of delta on the macro deviation. Because both sides are deviations from their own averages, the line passes through zero and beta equals the ordinary least squares slope.

```latex
\beta_s = \frac{\sum_t x_{s,t}\,\delta_{s,t}}{\sum_t x_{s,t}^2}
```

LGD works the same way without the probit step. Let the LGD deviation be realized LGD minus its long-run average, then:

```latex
\gamma_s = \frac{\sum_t x_{s,t}\,(LGD_{s,t} - \overline{LGD}_s)}{\sum_t x_{s,t}^2}
```

### Step 3: turn a scenario into shifts

Scenario inputs are changes from today's level, not from the long-run average. Current PDs are point-in-time, so today's conditions are already in them.

```latex
\Delta m_{s,h} = sign_s \cdot (m^{scen}_{s,h} - m^{today}_s), \qquad \delta_{s,h} = \beta_s\,\Delta m_{s,h}, \qquad \lambda_{s,h} = \gamma_s\,\Delta m_{s,h}
```

### Step 4: apply to each loan

```latex
PD^{stress}_{i,h} = \Phi\big(\Phi^{-1}(PD_i) + \delta_{s(i),h}\big), \qquad LGD^{stress}_{i,h} = \min\big(1,\; LGD_i + \lambda_{s(i),h}\big)
```

Survival is the chance the loan has not defaulted before quarter h starts.

```latex
S_{i,1} = 1, \qquad S_{i,h} = S_{i,h-1}\,(1 - PD^{stress}_{i,h-1})
```

```latex
Loss_{i,h} = S_{i,h} \cdot PD^{stress}_{i,h} \cdot LGD^{stress}_{i,h} \cdot EAD_i
```

The baseline uses the same formulas with delta and the LGD shift set to zero. Stressed minus baseline is the incremental loss.

### If the PDs are through-the-cycle

Steps 3 and 4 above assume point-in-time PDs. If the Master Scale PDs are through-the-cycle, two things change, and both come from the segment's own history, so no outside correlation estimate is needed.

Let s be the standard deviation of the segment's historical delta over the included quarters. The scaling factor is:

```latex
k_s = \sqrt{1 + s_s^2}
```

The scenario input becomes the deviation from the long-run average, not the change from today, and the loan's z-score is scaled before the shift:

```latex
\delta_{s,h} = \beta_s \cdot sign_s \cdot (m^{scen}_{s,h} - \bar{m}_s), \qquad PD^{stress}_{i,h} = \Phi\big(k_s\,\Phi^{-1}(PD_i) + \delta_{s(i),h}\big)
```

The baseline uses the same formula with the baseline macro path. Why this works: in the Vasicek model the long-run PD is converted to a conditional PD by dividing its z-score by the square root of one minus the asset correlation, and the spread of delta over time reveals that correlation. The implied value is:

```latex
\rho_s = \frac{s_s^2}{1 + s_s^2}
```

With point-in-time PDs the scaling cancels, because both today's PD and the stressed PD are already conditional. That is why the pure shift is exact in that case.

| Setting | Scaling of the loan's z-score | Scenario input | Test value: PD 1%, delta 0.40, s 0.30 |
| --- | --- | --- | --- |
| `pd_type: pit` | None | Change from today's level | Stressed PD 2.70% |
| `pd_type: ttc` | Multiply by k = 1.044 | Deviation from long-run average | Stressed PD 2.12%; PD at average conditions 0.76% |

Many rating systems sit between the two. Run the 2008 back-test under both settings and use the one that lands closer to realized losses by segment. If neither is clearly better, report both as a range.

### Units and conversions

- **PD basis.** Everything above assumes quarterly marginal PDs. From an annual PD, use the first formula below. From a cumulative curve C, use the second.

```latex
PD_q = 1 - (1 - PD_{annual})^{1/4}, \qquad PD^{marg}_h = \frac{C_h - C_{h-1}}{1 - C_{h-1}}
```

- **Basis must match.** If history is measured as quarterly default rates, apply delta to quarterly PDs. Do not fit on annual rates and apply to quarterly PDs.
- **Zero-default quarters.** The probit of zero is undefined. The rolling average usually fixes this. Where it does not, use the segment's average point-in-time PD as the series instead, or merge the segment with a neighbor.
- **Count or exposure weighting.** Start with obligor counts for default rates. Test exposure-weighted as a variant.
- **Notch-equivalent.** Divide delta by the average probit gap between adjacent rating grades on the 20-point scale.

### Test values for any implementation

| Input | Expected result |
| --- | --- |
| PD 0.50%, delta 0.40 | Stressed PD 1.478% |
| Above, with LGD 35%, LGD shift 8 points, exposure $10,000,000 | Baseline loss $17,500; stressed loss $63,571 |
| PD 10%, delta 0.40 | Stressed PD 18.90% |
| Default rate moves from 2.3% to 16% | Delta is 1.00 |

### Variants to keep switchable

The code should let the transform be swapped: probit (default), logit (log-odds), and hazard scaling where stressed PD = 1 - (1 - PD)^k. Pick the one whose historical shift is flattest across rating bands within a segment.

## Rebuilding the Excel workbook with real data

The workbook is a communication tool for the team, not the analysis engine. Keep it to two or three segments and a small portfolio extract so every step stays visible. Once the Python harness exists, have it export these inputs so the workbook and the code always agree. The workbook has eight tabs and can be rebuilt by hand or generated with a short openpyxl script from the layouts below. The reference file is `stress_testing_light_history_calibrated.xlsx`, built on illustrative data.

Conventions: blue text for typed inputs, black for formulas, green for cross-tab links, yellow fill for the cells worth changing. Headers sit in row 4 and data starts in row 5 unless stated. `NORMSINV` and `NORMSDIST` are the two functions that matter.

### What to pull before starting

1. Pick two or three segments for the first pass, for example C&I, CRE non-owner-occupied and owner-occupied CRE.
2. For each segment and quarter from 2006: performing obligor count at the start, defaults in the quarter, and realized LGD on defaults resolved or charged off.
3. One macro series per segment for the same quarters.
4. A current portfolio extract rolled up to one row per segment, obligor rating and LGD grade, with summed exposure. This keeps the workbook small without changing the answer.
5. From the internal Fed stress test output: baseline and stressed PD by segment, scenario and quarter, plus the macro path each scenario used.

### Tab 2 History

One row per segment per quarter.

| Col | Header | Content |
| --- | --- | --- |
| A | Quarter | Text such as 2009Q4 |
| B | Segment | Input |
| C | Episode | Input: GFC, Energy 2015-16, COVID, Rate shock 2022-23, or Normal |
| D | Macro variable level | Input |
| E | Long-run average of macro variable | `=AVERAGEIFS($D$5:$D$N,$B$5:$B$N,$B5,$N$5:$N$N,1)` |
| F | Macro deviation, positive = worse | `=INDEX(sign column on tab 3, MATCH($B5, segment column on tab 3, 0))*(D5-E5)` |
| G | Quarterly default rate, 4Q rolling average | Input |
| H | Probit of default rate | `=NORMSINV(G5)` |
| I | Long-run average probit | `=AVERAGEIFS($H$5:$H$N,$B$5:$B$N,$B5,$N$5:$N$N,1)` |
| J | Delta | `=H5-I5` |
| K | Realized LGD, 4Q rolling average | Input |
| L | Long-run average LGD | `=AVERAGEIFS($K$5:$K$N,$B$5:$B$N,$B5,$N$5:$N$N,1)` |
| M | LGD shift | `=K5-L5` |
| N | Included in fit | `=IF(AND('3 Link'!$B$4="Y",C5="COVID"),0,1)` |

The reference file hardcodes the sign in column F for two segments. With more segments, add a sign column (+1 or -1) to the tab 3 table and use the lookup shown.

### Tab 3 Link

Cell B4 holds the COVID switch (Y or N). Cell B5 holds the tolerance, 25% in the example. The segment table starts at row 8. In the formulas, `seg`, `inc`, `x`, `d` and `l` stand for History columns B, N, F, J and M over the full data range.

| Col | Header | Formula |
| --- | --- | --- |
| A | Segment | Input |
| B | Macro variable | Input |
| C | Quarters used | `=SUMPRODUCT((seg=$A8)*inc)` |
| D | Beta | `=SUMPRODUCT((seg=$A8)*inc*x*d)/SUMPRODUCT((seg=$A8)*inc*x*x)` |
| E | Gamma | `=SUMPRODUCT((seg=$A8)*inc*x*l)/SUMPRODUCT((seg=$A8)*inc*x*x)` |
| F | Fit (R-squared) | `=SUMPRODUCT((seg=$A8)*inc*x*d)^2/(SUMPRODUCT((seg=$A8)*inc*x*x)*SUMPRODUCT((seg=$A8)*inc*d*d))` |
| G | Largest adverse deviation in history used | `=SUMPRODUCT(MAX((seg=$A8)*inc*x))` |

Below it, the stability table has one row per segment and episode. `ep` is History column C.

| Header | Formula |
| --- | --- |
| Quarters | `=COUNTIFS(seg,$A14,ep,$B14)` |
| Share of macro movement | `=SUMPRODUCT((seg=$A14)*(ep=$B14)*x*x)/SUMPRODUCT((seg=$A14)*x*x)` |
| Beta, this episode only | `=SUMPRODUCT((seg=$A14)*(ep=$B14)*x*d)/SUMPRODUCT((seg=$A14)*(ep=$B14)*x*x)` |
| Episode beta / fitted beta | Episode beta divided by column D for that segment |
| Reading | `=IF(share<0.1,"Too little macro movement to judge",IF(ABS(ratio-1)<=$B$5,"Consistent with the fitted beta","Different response: investigate"))` |

### Tab 4 Scenario X

Columns C to K are quarters 1 to 9. One row per segment in each block.

| Block | Content |
| --- | --- |
| Macro path | Input: change from today's level, positive = worse |
| Delta path | Beta for the segment x the macro path cell above |
| LGD shift path | Gamma for the segment x the macro path cell |
| Range check | `=IF(path cell > largest adverse deviation for the segment,"EXTRAPOLATED","In range")` |

### Tab 5 Portfolio

Columns: ID, Segment, Obligor rating, Exposure, Quarterly PD, LGD. One row per segment, rating and LGD grade when using real data.

### Tab 6 Loss Calc

Five blocks, each with one row per portfolio row and columns C to K for quarters 1 to 9.

| Block | Formula for one cell |
| --- | --- |
| A. Stressed PD | `=NORMSDIST(NORMSINV(PD)+INDEX(delta path column for this quarter, MATCH(segment, scenario segment list, 0)))` |
| B. Stressed LGD | `=MIN(1, LGD+INDEX(LGD shift column for this quarter, MATCH(segment, scenario segment list, 0)))` |
| C. Survival | Quarter 1 is 1. Later quarters: previous survival x (1 - previous stressed PD) |
| D. Stressed loss | Survival x stressed PD x stressed LGD x exposure |
| E. Baseline loss | `=(1-PD)^(quarter-1)*PD*LGD*exposure` |

Blocks D and E get a row total per loan and a column total per quarter.

### Tab 7 Summary

By segment and in total: exposure, baseline nine-quarter loss, stressed nine-quarter loss, incremental loss, both loss rates, and stressed divided by baseline, all with `SUMIF` on segment. Below that, the quarterly loss path for baseline and stressed. Then four health checks: any quarter extrapolated, whether COVID is excluded, and the tab 8 reading for each segment.

### Tab 8 Fed stress test check

One row per scenario, segment and quarter.

| Col | Header | Content |
| --- | --- | --- |
| A to C | Scenario, Segment, Quarter | Input |
| D | Macro deviation vs the stress test baseline | Input, same variable and sign as tab 3 |
| E | Baseline PD from the stress test | Input |
| F | Stressed PD from the stress test | Input |
| G | Stress test delta | `=NORMSINV(F12)-NORMSINV(E12)` |
| H | Your delta | Beta for the segment x D |
| I | Gap | `=H12-G12` |
| J | Your stressed PD from the same baseline | `=NORMSDIST(NORMSINV(E12)+H12)` |
| K | PD gap | `=J12-F12` |

A summary block at the top averages G and H by segment with `AVERAGEIF`, divides yours by theirs, and reads "Corroborated" when the ratio is within the tolerance in B4 (20% in the example) and "Persistent gap" otherwise.

### Tab 1 Walkthrough

One loan, one quarter, every step in its own cell: probit of PD, add delta, convert back, stressed LGD, baseline and stressed loss. Below it, the same delta applied to PDs from 0.05% to 20% next to a flat multiplier. Rebuild this tab first; it is the teaching tab.

### Checks after loading real data

- Beta is positive for every segment.
- The GFC row of the stability table reads "Consistent" with the switch on Y.
- Flip the switch to N and note how far beta moves. A large move means the COVID decision matters and needs a written rationale.
- Reproduce the test values in the method section on tab 1 before trusting anything else.

## Data layer: dbt models

dbt builds a small set of stable tables once, and never rolls loans up to a final segment. Segments are applied later in Python, which is what makes trying a new scheme a one-line change. The target warehouse is BigQuery.

### Marts

| Model | Grain | Purpose |
| --- | --- | --- |
| `fct_loan_quarter` | Loan x quarter end, 2006 to present | Full history with every attribute that could define a segment |
| `fct_cell_quarter` | Quarter end x every segmentation attribute | Pre-aggregated counts and sums; the table Python reads |
| `fct_macro_quarter` | Quarter end x variable x geography | All macro and market series in long format |
| `dim_macro_variable` | Variable | Metadata, including whether a scenario path exists |
| `fct_scenario_path` | Scenario x variable x horizon quarter | Scenario Studio exports |
| `fct_portfolio_current` | Loan, latest snapshot | The book the scenario is applied to |
| `fct_fed_stress_loan_quarter` | Stress cycle x scenario x loan x horizon quarter | Internal Fed stress test output, joined to loan attributes |
| `dim_episode` (seed) | Quarter end | Episode label for each quarter |
| `segment_schemes` (seed) | Scheme x rule | Frozen copies of schemes that have been chosen |

### `fct_loan_quarter` columns

- **Keys:** `loan_id`, `obligor_id`, `quarter_end`.
- **Status:** `performing_at_start` (bool), `default_in_quarter` (bool), `acquired_source` (null or the acquired bank).
- **Risk:** `orr` (1 to 20), `pd_pit_quarterly`, `lgd_grade` (1 to 13), `lgd_pct`, `ead`, `commitment`.
- **Loss:** `realized_loss_amt` and `realized_lgd`, assigned to the default quarter, not the recovery quarter.
- **Segmentation attributes:** `naics_2`, `naics_3`, `naics_6`, `cre_flag`, `property_type`, `owner_occupied_flag`, `construction_flag`, `product_type`, `state`, `msa`, `region`, `size_band`, `leveraged_flag`, `sponsor_flag`, `secured_flag`, `collateral_type`, `line_of_business`, `origination_year`.

### `fct_cell_quarter`

Group `fct_loan_quarter` by quarter and all segmentation attributes plus `orr`. Carry `n_performing_start`, `n_defaults`, `ead_performing_start`, `ead_defaults`, `sum_pd_x_n` (for average PD), `realized_loss_amt` and `ead_resolved`. Any segmentation scheme is then a group-by on this table. If it is still too large, drop `naics_6` and `msa`.

### `fct_macro_quarter` and `dim_macro_variable`

- Columns: `quarter_end`, `variable_id`, `geography`, `value`, `source`, `as_of_date`.
- Convert monthly series to quarterly averages. Keep CoStar at quarterly. Annual IBISWorld series are for classifying industries, not for fitting.
- `dim_macro_variable` columns: `variable_id`, `description`, `source`, `units`, `default_sign` (+1 or -1), `default_transform`, `has_scenario_path` (bool), `scenario_mnemonic`.

### `fct_fed_stress_loan_quarter`

- Columns: `stress_cycle`, `scenario` (baseline, adverse, severe), `loan_id`, `obligor_id`, `horizon_q`, `pd`, `lgd`, `ead`, `is_post_overlay`.
- The source has no segment on each loan. Join to `fct_loan_quarter` at the cycle's jump-off quarter to attach attributes. Report the match rate by cycle; unmatched loans are a data-quality finding.

### Tests

- Unique and not-null on every stated grain.
- `pd_pit_quarterly` strictly between 0 and 1; `lgd_pct` between 0 and 1.
- An obligor defaults at most once per default spell; define how cures and re-defaults are handled and test it.
- Row counts by quarter have no gaps and no jumps above a set threshold that are not explained by `acquired_source`.
- Default counts and loss totals reconcile to an existing trusted report for at least three quarters, including one in 2009.
- Every variable used in a config has `has_scenario_path = true` or is flagged as history-only.

### Known data breaks to handle explicitly

- Changes to the 20-point scale or its PD mapping since 2006. Add a `rating_scale_version` column if any exist.
- Acquired portfolios, which change segment mix overnight. Keep them flagged so they can be excluded or studied separately.
- Changes in the default definition or in NAICS coding practice.
- Revised macro series. Store `as_of_date` so a fit can be reproduced.

## Experiment harness: Python package and notebooks

All iteration happens here. Segments and variables are configuration, one function runs an experiment, and every run is logged to a results table. Notebooks only call the package and look at output.

### Repository layout

```
stress_light/
  dbt/                     models (staging, marts), seeds, tests
  stl/
    io.py                  BigQuery reads, local parquet cache
    segments.py            apply scheme rules to fct_cell_quarter
    transforms.py          probit, logit, hazard; macro transforms and lags
    fit.py                 beta, gamma, fit statistics, per-episode betas
    guardrails.py          sign, minimum defaults, episode consistency, holdout
    scenario.py            scenario path to delta and LGD shift paths, range flags
    engine.py              loan-level nine-quarter loss calculation
    fedcheck.py            comparison to the internal Fed stress test
    plots.py               every chart in the visuals section
    experiment.py          run_experiment, run_grid, results logging
    export_excel.py        writes the teaching workbook from real aggregates
  configs/
    schemes/               one YAML per segmentation scheme
    experiments/           one YAML per experiment
  notebooks/
    01_segments.ipynb      compare schemes before touching macro variables
    02_variables.ipynb     variable and lag search for a chosen scheme
    03_scenario.ipynb      run scenario X on the current book
    04_fed_check.ipynb     compare to the internal Fed stress test
  tests/                   unit tests, including the method test values
```

### Experiment config

```yaml
experiment: cre_property_type_v1
scheme:
  name: cre_by_property_type
  rules:                       # first match wins; pandas query strings
    - {segment: office,      where: "cre_flag and property_type == 'Office' and not owner_occupied_flag"}
    - {segment: multifamily, where: "cre_flag and property_type == 'Multifamily'"}
    - {segment: other_cre,   where: "cre_flag"}
    - {segment: c_and_i,     where: "not cre_flag"}
default_rate: {weighting: count, window_q: 4}
transform: probit              # probit | logit | hazard
history:
  start: 2006Q1
  exclude_episodes: [COVID]
  exclude_acquired: false
candidates:
  office:
    - {variable: cre_price_office,  transform: pct_dev_from_mean, lags: [0, 1, 2, 3, 4]}
    - {variable: unemployment_rate, transform: level_dev,         lags: [0, 1, 2]}
  c_and_i:
    - {variable: unemployment_rate, transform: level_dev,         lags: [0, 1, 2, 3]}
    - {variable: bbb_spread,        transform: level_dev,         lags: [0, 1, 2]}
guardrails:
  min_defaults_total: 30
  min_defaults_gfc: 10
  episode_tolerance: 0.25
  holdout_episode: "Rate shock 2022-23"
```

Add `pd_type: pit` or `pd_type: ttc` at the top level of the config; it selects between the two application formulas in the method section.

Segment rules are filters, written like a SQL WHERE clause or a pandas query. They are checked top to bottom and a loan goes to the first rule it matches, so the most specific rules go first and the last rule is a catch-all such as `where: "True"`. The harness reports exposure and default counts per segment, anything left unassigned, and any rule that matches nothing.

For long groupings, such as mapping NAICS codes to cyclicality buckets, a rule can point at a lookup file instead:

```yaml
    - {segment_from: lookups/naics3_to_cyclicality.csv, key: naics_3, where: "not cre_flag"}
```

### What `run_experiment(config)` does

1. Load `fct_cell_quarter` from cache and assign each cell a segment by the first matching rule. Report exposure left unassigned.
2. Aggregate to segment and quarter: rolling default rate, average point-in-time PD, realized LGD, default counts.
3. Compute delta and the LGD deviation against the included-quarter averages.
4. For every segment, candidate variable and lag: build the macro deviation, fit beta and gamma, and compute fit, standard error, per-episode betas with their share of macro movement, and the holdout error.
5. Apply the guardrails and mark each row pass or fail with the reason.
6. If stress test data is available, compute the Fed check ratios for the row.
7. Append one row per segment, variable and lag to the results table and return the frames and figures.

`run_grid(schemes, candidates)` loops `run_experiment` over several schemes and writes them under one grid ID.

On standard errors: rolling four-quarter averages overlap, so residuals are autocorrelated and naive errors are too small. Use Newey-West errors with four lags, and rerun the fit on non-overlapping annual observations as a robustness check.

### Results table `stl_results`

| Column group | Columns |
| --- | --- |
| Run identity | `run_id`, `grid_id`, `run_ts`, `config_hash`, `git_sha`, `user` |
| What was tried | `scheme`, `segment`, `variable`, `macro_transform`, `lag_q`, `pd_transform`, `excluded_episodes` |
| Fit | `beta`, `gamma`, `se_beta`, `r2`, `n_quarters`, `n_defaults`, `max_adverse_dev` |
| Stability | `beta_gfc`, `beta_covid`, `beta_rate_shock`, `beta_normal`, `share_gfc`, `holdout_rmse` |
| Guardrails | `sign_ok`, `enough_defaults`, `episode_consistent`, `has_scenario_path`, `passed`, `fail_reason` |
| Fed check | `fed_ratio_adverse`, `fed_ratio_severe`, `fed_reading` |

This table is also the record of everything tried, which model risk will ask for.

### Notebook workflow

1. **Segments first.** In `01_segments`, compare schemes on size, default counts, how similar sub-groups are inside a segment, and how different segments are from each other. No macro variables yet.
2. **Variables second.** In `02_variables`, take the two or three best schemes and run the candidate grid. Read the leaderboard, then look at the charts for the top rows before believing any of them.
3. **Scenario run.** In `03_scenario`, load a Scenario Studio path and the current book, produce losses by segment and quarter, and export the teaching workbook inputs.
4. **Fed check.** In `04_fed_check`, run the comparison described in the Fed stress test section.

### Chosen configuration

When a scheme and variable set is selected, copy the scheme into the `segment_schemes` seed and tag the config file in git. From then on, scenario runs read the frozen config and do not refit.

## Segmentation schemes to try

A good segment is a group of loans that responds to the same macro driver in the same way, with enough defaults since 2006 to measure it. Aim for five to eight final segments. Start coarse and split only where the data shows a different response.

### Schemes

| Scheme | Segments | Why try it | Watch for |
| --- | --- | --- | --- |
| A. Coarse baseline | C\&I; income-producing CRE; owner-occupied CRE; construction and land | Benchmark that every finer scheme must beat | Hides large differences inside CRE |
| B. CRE by property type | Office; multifamily; retail; industrial; hotel; healthcare and senior housing; construction and land | Property types have different price cycles and CoStar covers each | Thin default counts in hotel and healthcare; office history predates the post-2020 shift |
| C. C&I by cyclicality | Highly cyclical (durables manufacturing, contractors, transportation, auto); consumer discretionary (retail, restaurants, leisure); defensive (healthcare, utilities, staples, education, public sector); commodity (energy, mining, agriculture); financial; services and technology | Groups industries by how hard downturns hit them; IBISWorld supports the classification | Classification is partly judgment; write the rule down |
| D. C&I by NAICS sector | Two-digit NAICS rolled into about eight groups | Simple, objective, easy to reproduce | Sectors mix cyclical and defensive firms |
| E. Correlation clusters | Cluster three-digit NAICS industries on how their historical default series move together | Uses the existing industry correlation work; lets the data propose groups | Clusters can be hard to name and may not be stable across periods |
| F. Borrower size | Large corporate and syndicated; middle market; business banking | Large firms track credit markets, small firms track local employment | Size bands drift with inflation; fix them in real terms |
| G. Leverage | Leveraged and sponsor-backed; all other C&I | Leveraged borrowers are far more sensitive to rates and spreads | The leveraged flag may not exist back to 2006 |
| H. Geography | Footprint regions, for CRE and business banking only | Local property and labor markets differ | Only useful if regional scenario paths are available |
| I. Product | Revolvers; term loans; asset-based; equipment finance | Draw behavior and collateral differ | Often drives LGD more than PD; may be better as an LGD-only split |
| J. Hybrid | CRE by property type, C&I by cyclicality, construction, leveraged | The likely end state | Ten or more segments at first; collapse the ones that behave alike |

### Suggested order

1. Run scheme A to get a baseline fit and confirm the pipeline works.
2. Run B and C separately. Each splits one half of the book and leaves the other coarse.
3. Run E and compare its clusters with C. Where they agree, the cyclicality grouping is supported by data.
4. Test G as an overlay on the best C&I scheme.
5. Assemble J from the splits that passed, then merge any two segments whose betas and delta paths are close.

### How to judge a scheme before touching macro variables

- **Default counts.** At least 30 defaults in total and 10 in 2008 to 2010 per segment. Below that, the default rate is noise.
- **Sameness inside.** Split each segment into sub-groups and correlate their delta series. High correlation inside a segment is the goal.
- **Difference between.** Segments should differ in the size or timing of their 2008 to 2010 peak. Two segments with the same path should be one.
- **Then versus now.** Compare each segment's share of exposure today with its share in 2008. A segment that is large now but was small then rests on thin evidence.
- **Reconstructable.** Every attribute in the rule must exist, or be derivable, back to 2006.
- **Has a driver.** Each segment needs at least one credible macro variable that comes with a scenario path.

### Special cases

- Owner-occupied CRE is repaid from the operating business. Test it grouped with C&I as well as on its own.
- Construction and land usually has the largest response. Keep it separate even if small.
- Office is in a structural shift that 2006 to 2019 history does not contain. Expect the fit to understate it and flag the segment for judgment.
- Put anything too small to stand alone into a named "other" segment with a simple driver such as unemployment.

## Candidate macro variables by segment

Shortlist three to five candidates per segment on economic logic before looking at any fit. A variable is usable only if scenario X supplies a future path for it, so check availability first.

### Candidates

| Segment | Try first | Try second | Expected lag (quarters) |
| --- | --- | --- | --- |
| C&I, broad or highly cyclical | Unemployment rate; BBB corporate spread | Real GDP growth; industrial production; corporate profits | 1 to 3 |
| C&I, consumer discretionary | Unemployment rate; real disposable income | Retail sales; consumer confidence | 1 to 3 |
| C&I, defensive | Unemployment rate | Real GDP growth | 2 to 4 |
| C&I, commodity | Oil price; natural gas price | Farm income or crop prices for agriculture | 1 to 4 |
| Leveraged and sponsor-backed | BBB or high-yield spread; short-term rate | Equity index; market volatility | 0 to 2 |
| Business banking | State or regional unemployment | House price index | 2 to 4 |
| Owner-occupied CRE | Unemployment rate | CRE price index | 2 to 4 |
| Office | Office price index; office vacancy | Office-using employment | 2 to 4 |
| Multifamily | Apartment price index; vacancy | Rent growth; mortgage rate or 10-year Treasury | 2 to 4 |
| Retail property | Retail price index; retail vacancy | Retail sales; unemployment rate | 2 to 4 |
| Industrial property | Industrial price index | Industrial production; vacancy | 2 to 4 |
| Hotel | Real disposable income; unemployment rate | Real GDP growth | 0 to 2 |
| Construction and land | House price index; CRE price index | Housing starts | 1 to 3 |
| LGD, CRE segments | The segment's own price index | National CRE price index | 0 to 2 |
| LGD, C&I segments | BBB spread; equity index | Unemployment rate | 0 to 2 |

Expected lags are starting ranges for the grid, not findings.

### Prefer variables that are in the Fed's scenario set

The supervisory scenarios publish a fixed list of domestic variables: real and nominal GDP growth, real and nominal disposable income growth, unemployment rate, CPI inflation, 3-month, 5-year and 10-year Treasury yields, BBB corporate yield, mortgage rate, prime rate, a broad equity index, house price index, CRE price index and market volatility. A link built on these can be run directly on the Fed scenarios, which makes the comparison to the internal stress test clean. Confirm the current list against the latest published scenario file.

### Using CoStar and IBISWorld

- **CoStar** gives property-type and market-level price, vacancy and rent history. It is the best history for scheme B. It only works for scenarios if a forecast path exists for the same series or a close substitute.
- **IBISWorld** is best for classifying industries by cyclicality in scheme C. Its annual industry series are too coarse to fit quarterly links.
- **Bridging.** If a segment's best variable has no scenario path, fit a second link from a scenario variable to it, for example office prices on the national CRE price index. That adds an estimated step, so use it only where the direct variable is clearly better and record the bridge fit alongside the main fit.

### Transforms

| Transform | Definition | Use for |
| --- | --- | --- |
| `level_dev` | Level minus long-run average | Rates: unemployment, vacancy, spreads, yields |
| `pct_dev_from_mean` | Percent difference from long-run average of a detrended index | Price and rent indexes |
| `drawdown` | Percent below the prior peak, zero at a new peak | Price indexes where only declines matter |
| `yoy_change` | Four-quarter percent change | GDP, income, production, sales |

Level and drawdown transforms map cleanly to a scenario: the scenario input is the change from today's value. Growth-rate transforms need care, because the scenario input is then the scenario's growth rate minus today's. Default to level and drawdown; treat growth rates as a variant.

### Lags and two-variable links

- Test lags of zero to four quarters and choose on economic sense first, fit second. Adjacent lags should give similar betas; a lone spike at one lag is noise.
- With lag L, horizon quarter h uses the scenario value at h minus L. For the first L quarters the macro change is taken from recent actual data, which is usually near zero.
- Allow at most two variables in one segment. Require both signs to be right and the two series not to be near-duplicates. If the second variable adds little fit, drop it.

## Guardrails and acceptance tests

With about 80 quarters and two real downturns, a wide search will find variables that fit by luck. These rules are enforced in `guardrails.py` and every result row records which ones it passed.

### Rules applied to every fit

| Rule | Test | Fails when |
| --- | --- | --- |
| Candidates fixed in advance | Variable is in the config shortlist for that segment | A variable was added after seeing results without a logged reason |
| Sign | Beta and gamma are positive under the worse-is-positive convention | Either is negative |
| Enough defaults | Segment default counts meet the configured minimums | Fewer than 30 in total or 10 in 2008 to 2010 |
| Episode consistency | Beta fitted on 2008 to 2010 alone is within tolerance of the full fit | Ratio outside 1 plus or minus 25% |
| Holdout | Fit without one episode, then predict that episode's delta | Error is no better than predicting zero |
| Lag smoothness | Betas at adjacent lags are similar | The chosen lag is an isolated spike |
| Scenario path | Variable has a scenario forecast or a documented bridge | Neither exists |
| Plausibility | Implied peak default rate under a severe scenario | It is far above the 2008 to 2010 peak without a more severe macro path to explain it |

### Acceptance tests for the whole tool

1. **Unit values.** The four test values in the method section reproduce exactly.
2. **Zero stress.** With every macro change set to zero, stressed loss equals baseline loss to the dollar.
3. **Monotonic.** Raising any macro change never lowers loss.
4. **Excel agreement.** The Python engine and the teaching workbook give the same loss on the workbook's inputs.
5. **Back-test on 2008.** Take the portfolio as of the end of 2007, feed the actual macro path for the next nine quarters, and compare predicted losses by segment with what happened. This is the strongest single test. Run it once with betas fitted on all data and once with 2008 to 2010 excluded from the fit.
6. **Range flag.** A scenario more severe than anything in the fitting history is flagged in the output, never silently extrapolated.

### Search discipline

- Log every run. The count of variables and lags tried per segment is part of the result.
- Prefer the simpler row when two are close: one variable over two, a Fed scenario variable over a bridged one, a shorter lag over a longer one.
- A variable that wins for one segment by a small margin and has no economic story loses to the runner-up that does.

### Deciding whether a segment is too thin

A segment is thin if it fails any of these. Thresholds are starting points to agree with the team and model risk.

| Test | How | Thin when |
| --- | --- | --- |
| Counts | Defaults since 2006 and in 2008 to 2010; share of rolling windows with zero defaults | Under 30 in total, under 10 in the downturn, or more than a quarter of windows empty |
| Signal against noise | Sampling noise of the rolling default rate is about the square root of p(1 - p)/n. Compare with the rise in the rate during the downturn | The rise is less than three times the noise |
| Precision of beta | Resample obligors with replacement, refit beta a few hundred times | The middle 90% of betas spans more than plus or minus 50% of the estimate |
| Concentration | Share of defaults and exposure from the five largest obligors | They account for most of either |

Remedies, in order of preference: merge with the neighbor that shares its driver and has the most similar delta path; keep it separate for reporting but blend its beta with the parent segment's, weighted by precision; or fit on average point-in-time PD instead of realized defaults.

### Reporting uncertainty

Each scenario is one deterministic run; there is no simulation of individual defaults. To show how firm the answer is, rerun the loss calculation once for each bootstrapped set of betas and gammas and report the central estimate with a 90% range. Tail losses at a confidence level belong to the EC framework, not this tool.

## Comparing to the internal Fed stress test results

The approved stress models give an independent read on how hard each scenario hits each segment. The comparison runs their scenarios through this tool and lines the two answers up. It is a check, never an input to the fit.

### What is available

Loan-level output for baseline and two stress scenarios, for each cycle back to 2019, with quarterly PD, LGD and exposure and a loan or obligor ID. Segments come from joining to the loan system at each cycle's jump-off date.

### Five comparisons

| Comparison | How | What it tells you |
| --- | --- | --- |
| 1. Shift | For each cycle, scenario, segment and horizon quarter, average the loan-level difference in probit between stressed and baseline PD. Compare with beta x (scenario macro minus baseline macro) for the same quarter | Whether the two agree on how far the scenario moves credit quality, free of portfolio effects |
| 2. Implied beta | Fit beta on the stress test output itself, using its deltas and its macro paths, and set it beside the history beta for each segment | Whether the approved models and history imply the same sensitivity |
| 3. Incremental loss | Run this tool on the same jump-off portfolio and scenario. Compare nine-quarter stressed minus baseline loss, as a rate on jump-off exposure | Whether the dollar answer lands in the same place |
| 4. Timing | Compare the quarter in which each delta path peaks | Whether the lag choice matches the approved models |
| 5. Shape across ratings | Using the loan-level output, compute the probit shift by rating band within a segment | Whether one shift per segment is a fair summary; a flat line supports the probit form |

Use stressed minus baseline everywhere. Both runs share a starting point, so the difference isolates the scenario.

### Readings

- **Corroborated:** the ratio of this tool's shift to the stress test's is within 1 plus or minus 20%, in most cycles.
- **Milder or harsher, persistent:** the ratio sits on one side across cycles. This is a finding to discuss with the modeling team, segment by segment.
- **Mixed:** agreement in some cycles and not others. Look at what differed in those scenarios before concluding anything.

The tolerance is a placeholder to agree with model risk.

### Why the two can differ for good reasons

- The approved models use more variables and may respond to things this tool ignores.
- Their losses can include balance changes, draws and new originations; this tool holds exposure flat. That is why comparison 3 uses a rate on jump-off exposure.
- Management overlays. Use pre-overlay output if it exists and record which was used.
- Their PDs may be cumulative. Convert to quarterly marginal before taking probits.
- Loans that fail the ID match drop out. Report the match rate by cycle next to every result.

### Outputs

One table per cycle with a row per segment and scenario: stress test shift, this tool's shift, ratio, both incremental loss rates, peak quarter for each, and the reading. `fedcheck.py` writes it to `stl_fed_check` and the three charts listed under visuals.

## Cross-check against the EC framework

The EC team runs a Vasicek model with an asset correlation and a historical systematic factor for each of its segments. This tool keeps its own segments and its own fit, so those are a second check, not an input.

| Check | How | What agreement means |
| --- | --- | --- |
| Correlation | Compare the correlation implied by this tool's history, s squared over one plus s squared, with the EC value for comparable segments | Both frameworks see the same sensitivity to the cycle |
| Cycle | Correlate this tool's historical delta series with the EC systematic factor for comparable segments | Both are measuring the same downturns at the same times |
| Worst year | Run the peak historical delta for each segment as a scenario and compare with an EC run at its historical peak factor | A "repeat of the worst observed year" gives similar losses in both |

Two cautions. The EC correlations are reported to be calibrated on migration to substandard, not on default, which tends to give higher values; expect this tool's implied correlations to be lower. And the EC segments will not line up exactly with the schemes tested here, so compare only where the overlap is clear.

Using the EC series directly was considered and set aside, because it would tie segmentation to the EC segments and remove the ability to test other splits.

## Visuals to build

Each chart answers one question and is produced by one function in `plots.py` that takes a results object and returns a figure. Build them in the order listed; the first five are needed to trust any fit.

| # | Chart | Form | Question it answers |
| --- | --- | --- | --- |
| 1 | Segment default history | Small multiples, one line per segment, downturns shaded | Does each segment have a visible cycle and enough signal? |
| 2 | Delta against macro deviation over time | Two lines per segment on standardized axes | Do the two series move together, and with what lag? |
| 3 | Fit scatter | Delta on the y-axis, macro deviation on the x-axis, points colored by episode, fitted line | Is the relationship a line, and which episodes sit off it? |
| 4 | Lag profile | Beta and fit by lag, zero to four quarters | Is the chosen lag a plateau or a spike? |
| 5 | Episode betas | Dot and interval per episode beside the fitted beta, dot size by share of macro movement | Is the response stable across downturns? |
| 6 | Variable leaderboard | Heatmap, segments by variables, cell is best-lag fit, failed cells hatched | Which variable wins per segment, and by how much? |
| 7 | Sameness inside segments | Correlation heatmap of sub-group delta series, ordered by segment | Are segments internally consistent and distinct from each other? |
| 8 | Then versus now | Paired bars of exposure share in 2008 and today, by segment | Where is today's book thinly covered by history? |
| 9 | Shift by rating band | Lines for probit, logit and hazard shifts across rating bands | Which form is flattest, so one number per segment is fair? |
| 10 | Scenario paths | Macro path and resulting delta path per segment, with the history range marked | What is the scenario asking for, and is it within evidence? |
| 11 | Loss path | Baseline and stressed loss by quarter, stressed stacked by segment | When do losses arrive and who drives them? |
| 12 | Loss bridge | Waterfall from baseline to stressed: PD effect, LGD effect, by segment | What moved the total? |
| 13 | Notch-equivalents | Bar per segment at the peak quarter | How would a credit officer describe this scenario? |
| 14 | 2008 back-test | Predicted against actual cumulative loss by segment, nine quarters | Would the tool have got the last severe downturn roughly right? |
| 15 | Fed check: shifts | Scatter of this tool's delta against the stress test's, 45-degree line and tolerance band, colored by segment | Do the two agree on scenario severity? |
| 16 | Fed check: ratios | Dot per cycle and scenario for each segment, with the tolerance band | Is any gap persistent or one-off? |
| 17 | Fed check: losses | Paired bars of incremental loss rate by segment and scenario | Does the dollar answer land in the same place? |

For the team walkthrough, add two teaching figures: a bell curve with a default threshold and the curve shifted by delta, and stressed PD multiple against starting PD for one delta. These explain why one shift moves strong and weak credits differently.

Style rules: one finding per chart stated in the title, units on every axis, the same segment colors everywhere, and each figure saved to the run folder with the run ID in the file name.

## Build sequence

Eleven milestones in order. Each has a done-when that can be checked without judgment. Review each before starting the next.

1. **Settle the open questions.** Answer the data questions in the next section, at least PD basis, history content and overlay status. *Done when:* each has a written answer or a named person who will supply it.
2. **Teaching workbook.** Rebuild tab 1 and a two-segment version of tabs 2 to 7 with real aggregates. *Done when:* the test values reproduce and the team has been walked through it.
3. **Synthetic data generator.** Write `stl/synth.py` to produce fake tables with the exact schemas in the data layer section, including a built-in downturn and a known beta. *Done when:* the fit recovers the planted beta within 5%. This lets an AI build agent work without touching bank data.
4. **dbt core.** Staging models, `fct_loan_quarter`, tests. *Done when:* tests pass and default counts reconcile to a trusted report for three quarters including one in 2009.
5. **dbt marts.** `fct_cell_quarter`, `fct_macro_quarter`, `dim_macro_variable`, `dim_episode`, `fct_portfolio_current`, `fct_scenario_path`. *Done when:* a scheme A group-by on cells matches the loan-level totals.
6. **Python core.** `transforms.py`, `fit.py`, `engine.py`, with unit tests. *Done when:* the method test values, the zero-stress test and the monotonic test all pass.
7. **Segment harness.** `segments.py`, `01_segments.ipynb`, charts 1, 7 and 8. *Done when:* schemes A, B and C run from config files with no code change between them.
8. **Variable harness.** `guardrails.py`, `experiment.py`, the results table, `02_variables.ipynb`, charts 2 to 6 and 9. *Done when:* a grid over two schemes writes rows to `stl_results` with pass or fail and a reason.
9. **Scenario run.** `scenario.py`, `03_scenario.ipynb`, charts 10 to 13, `export_excel.py`. *Done when:* a Scenario Studio path produces losses by segment and quarter, and the exported workbook matches the engine to the dollar.
10. **Back-test and Fed check.** The 2008 back-test with chart 14, run under both PD-type settings; then `fct_fed_stress_loan_quarter`, `fedcheck.py`, `04_fed_check.ipynb`, charts 15 to 17. *Done when:* every segment has a back-test result and a Fed check reading for each cycle, with the ID match rate reported.
11. **Freeze and document.** Copy the chosen scheme to the seed, tag the config, and write a short method note for model risk from this document and the results table. *Done when:* a scenario run on the frozen config reproduces from a clean checkout.

Milestones 2 and 3 can run in parallel with 4 and 5. The first useful result, a real beta for the coarse scheme, arrives at milestone 8.

## Open questions to answer at work

These change the numbers or the design. The first four are carried over from earlier planning and are still unanswered.

**Stress test output**

- [ ] Are the PDs in the stress test output marginal per quarter or cumulative?
- [ ] Is exposure static or a quarterly path?
- [ ] What is the loan ID match rate to the loan system, by cycle?
- [ ] Is the loan-level output before or after management overlays?

**History back to 2006**

- [ ] What does the history contain: realized defaults, point-in-time PDs, or both, and at what grain?
- [ ] Are PDs stored as annual or quarterly?
- [ ] Has the 20-point scale or its PD mapping changed since 2006, and when?
- [ ] Has the default definition changed?
- [ ] How are acquired portfolios identified, and should they be in the fit?
- [ ] Is realized LGD available by default, and how long is the typical workout lag?
- [ ] Which segmentation attributes exist back to 2006: NAICS, property type, owner-occupied flag, leveraged flag, size?

**PD type and the EC framework**

- [ ] Are the Master Scale PDs through-the-cycle or point-in-time, and how quickly do ratings move with the cycle in practice?
- [ ] Is a default-based asset correlation available from the EC team, or only one based on migration to substandard?
- [ ] Can the EC systematic factor series be shared by segment for the cross-check?

**Macro and market data**

- [ ] Which Scenario Studio variables and geographies are licensed, and do they include CRE prices by property type?
- [ ] How far back does the CoStar history go, and for which markets and property types?
- [ ] Can custom scenarios be built for variables outside the standard set?

**Environment and governance**

- [ ] Where will the Python run, and does that environment have BigQuery access?
- [ ] Which AI tools are approved for use with bank data? If none, the build agent works only on the synthetic data and the schemas.
- [ ] How will model risk classify the tool, and what tolerances do they want for the episode test and the Fed check?
- [ ] Who on the modeling team should see the Fed check results first?

## Paste-ready prompts

Paste this whole document first, then one of the prompts below. Fill the bracketed parts.

### Planning prompt

```
The document above is the full brief for a lightweight commercial-loan stress
testing tool. I am the project lead. I want you to act as a planning partner,
not to write code yet.

What I know now that the brief does not:
[answers to any open questions; actual table and column names; which
segmentation attributes exist back to 2006; which macro series have scenario
paths; the Python and BigQuery environment]

Please do the following, in order:
1. List anything in the brief that conflicts with what I just told you, and
   say how you would resolve each conflict.
2. Map the proposed dbt models and columns to my actual tables. Flag every
   column you cannot map.
3. Propose the first three segmentation schemes and the candidate variables
   for each segment, using only attributes and series I confirmed exist.
4. Rewrite the build sequence for my environment, with an estimate of effort
   per milestone and which ones can run in parallel across three analysts.
5. List the decisions that need model risk or the modeling team before work
   starts.

Keep the method exactly as specified unless you find an error; if you think
something is wrong, show the reasoning and a numeric example. Ask me before
assuming any fact about the data.
```

### Build prompt

```
The document above is the full specification. Build the repository it
describes, one milestone at a time, starting at milestone [N].

Environment:
- Python [version], pandas, numpy, scipy, statsmodels, matplotlib, pyyaml,
  pytest. dbt on BigQuery, project [name], dataset [name].
- You do not have access to real data. Build and test against the synthetic
  generator in stl/synth.py, which must produce tables with the exact schemas
  in the data layer section. I will run the code on real data myself.

Rules:
- Follow the method specification exactly. The four test values are unit
  tests and must pass before anything else is built on the engine.
- Segments, variables, transforms, lags and guardrail thresholds come from
  YAML config. No segment name or variable name is hardcoded in Python.
- Every experiment appends to the results table with the run ID, config hash
  and git SHA.
- Each chart is one function in stl/plots.py that returns a figure and states
  its finding in the title.
- Write tests alongside each module. Do not move to the next milestone until
  the done-when for the current one is met; show me the evidence.
- If the specification is ambiguous or seems wrong, stop and ask. Do not
  guess at data semantics.

For this session, deliver milestone [N]: [paste the milestone text]. Start by
restating the done-when and listing the files you will create or change.
```

### Prompt for regenerating the teaching workbook

```
Using the tab layouts in the Excel section above, write an openpyxl script
that builds the eight-tab workbook with live formulas, not pasted values.
Inputs come from three CSV files I will provide: history.csv (one row per
segment and quarter), portfolio.csv (one row per segment, rating and LGD
grade) and fed_check.csv (one row per scenario, segment and quarter). Use
NORMSINV and NORMSDIST, blue font for inputs, yellow fill for the cells meant
to be changed, and confirm the method test values on tab 1.
```
