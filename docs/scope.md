# decision-platform

**Configurable AI-Powered Industry Intelligence & Scenario Analysis Platform**

> **Status:** product scope ready; analytical methodology in review. The V0 decisions and the five analytical contracts become final once each box in the [sign-off checklist](#scope-sign-off-checklist) is ticked.

## What this project is

decision-platform is an AI-powered industry intelligence platform designed to assess the health of an industry and explore how economic changes and external events could influence its performance.

It uses a shared analytical engine and industry-specific configurations. Each configuration defines the relevant data sources, indicators, health metrics, scenario variables, historical episodes and interpretation rules.

V0 implements **US retail** as the first industry configuration. The architecture will support future industry configurations through reusable platform components and industry-specific analytical rules, without requiring a redesign of the core application.

## Who it's for

Business analysts, industry researchers, business decision-makers, and anyone who needs an evidence-backed understanding of industry conditions.

## Input and output

| Input | Output |
|-------|--------|
| An industry selection | Industry health verdict: Strong, Stable, Weakening or Stressed |
| A question about industry health or performance | Indicator-level analysis |
| An optional economic change or external event, in plain English | Scenario assessment and expected direction |
| | Historical comparisons |
| | Evidence-backed explanations |
| | Confidence and limitations |

## V0 boundaries

- **Industry:** US retail trade excluding food services (see Decision 1).
- **Geography:** United States.
- **Data frequency:** Monthly, with quarterly company-level evidence.
- **Historical analysis:** About 10 to 15 years, subject to data availability.
- **Data sources:** FRED (with ALFRED vintages) and SEC EDGAR.
- **News and social sentiment:** Excluded.
- **Tariff scenarios:** Excluded, unless the user gives a clearly defined tariff assumption and the affected retail categories. The V0 datasets alone cannot estimate tariff exposure.
- **Forecasting:** No complex forecasting models; plausible ranges only.
- **Company coverage:** Walmart, Target and Home Depot, as supporting evidence only.
- **Other industry implementations:** Future versions.
- **Automatic industry detection and configuration:** Excluded.

## Platform design principles

- Shared application and analytical workflow across industries.
- Industry-specific configurations for metrics, indicators, sources and analytical rules.
- Analytical calculations must remain independent of the LLM.
- All numerical claims must be traceable to underlying data.
- Current industry conditions and hypothetical scenario results must be displayed separately.
- The platform must communicate uncertainty and insufficient evidence rather than inventing conclusions.

## Core architecture

1. Shared data ingestion and transformation framework.
2. Industry configuration layer.
3. Industry health assessment engine.
4. Scenario analysis engine.
5. Historical episode analysis.
6. AI analyst and orchestration layer.
7. Evidence, confidence and evaluation framework.

## Two separate analyses: health and scenario

**Industry health assessment** uses the latest available data to determine whether retail is Strong, Stable, Weakening or Stressed.

**Scenario assessment** takes the current health assessment as its baseline, applies a hypothetical change and estimates possible effects over the next 3 to 6 months.

The scenario never overwrites the actual current health score. Baseline and scenario are shown side by side. For example:

| | |
|---|---|
| Current health | Stable |
| Scenario | Interest rates rise by 0.5 percentage points |
| Potential effects | Consumer financing becomes more expensive; interest-sensitive spending could weaken |
| Historical evidence | Similar periods and their observed retail outcomes |
| Confidence | Based on the quality and relevance of historical evidence |

## Scenario methodology

| Method | What it does |
|--------|--------------|
| Historical episode matching | Finds previous periods with comparable economic conditions |
| Sensitivity analysis | Measures historical relationships between economic drivers and retail indicators |
| Scenario calculation | Applies explicit assumptions to estimate plausible indicator movements |

Rules:
- Historical episode comparison and sensitivity analysis use documented historical relationships.
- Scenario calculations are assumption-based, and the assumptions are shown.
- **Historical association is not causal proof.** The platform must not claim that a rate increase caused a specific sales decline simply because the two moved together.
- Results are plausible ranges with confidence limitations, not guaranteed forecasts.

## V0 retail configuration

**Why retail first:** the Census Bureau publishes retail sales and inventories every month (free through FRED), retail reacts visibly to rate and price changes within months, and large retailers report quarterly, so results can be checked against company filings.

### Indicators

| Dimension | Indicator | Source (FRED series) | Role |
|-----------|-----------|----------------------|------|
| Consumer demand | Estimated real retail sales growth | Derived from `RSXFS` deflated by CPI (documented approximation) | Core (scored) |
| Consumer demand | Nominal retail sales growth | `RSXFS` (primary); `RSAFS` for retail and food services context only | Supporting context (not scored) |
| Consumer conditions | Consumer sentiment | `UMCSENT` | Core |
| Consumer conditions | Real disposable personal income | `DSPIC96` | Supporting |
| Inventory pressure | Inventory-to-sales ratio | `RETAILIRSA` | Core |
| Inventory pressure | Inventory level | `RETAILIMSA` | Supporting |
| Economic resilience | Unemployment and employment | `UNRATE`, `PAYEMS` | Core / supporting |
| Economic context | Interest rates and inflation | `FEDFUNDS`, `CPIAUCSL` | Scenario drivers (CPI is also the deflator) |

Data caveats:
- `RRSFS` is not used: it is built from `RSAFS` and CPI, so it includes food services and is not the real equivalent of `RSXFS`.
- `RSAFS` and `RSXFS` have different coverage and are never combined in one health score without explicitly accounting for the difference.
- `UMCSENT` is monthly but not seasonally adjusted, while several other indicators are. The transformation layer must account for this when comparing trends.
- Inventory dollar levels are not a health signal on their own: rising inventories are not unhealthy if sales are growing too. The inventory-to-sales ratio is the meaningful measure.

### Company evidence (SEC EDGAR)

Three retailers from different segments: **Walmart, Target and Home Depot.** For each, track:
- Revenue growth.
- Inventory growth.
- Net income or operating margin.
- Fiscal reporting period.
- Filing date and source reference.

Company results are an independent supporting evidence section. They are **not** combined into an industry metric, because reporting periods, business mixes and disclosures differ. The Company Facts API provides standard XBRL facts, but companies can also use custom taxonomies, so validate which metrics are comparable before showing them side by side. Always keep the fiscal period covered separate from the filing date.

### Data access

- **FRED / ALFRED:** free API key from fred.stlouisfed.org. Python: `fredapi` or plain HTTP. Store the key in `FRED_API_KEY`, never in the repo.
- **SEC EDGAR:** free; the data APIs need no authentication or API key. XBRL company facts API (`data.sec.gov/api/xbrl/companyfacts/CIK##########.json`). Requires a `User-Agent` header with an app name and contact email; limit 10 requests per second.

### Example questions

1. "How healthy is US retail right now?" (health assessment only)
2. "The Fed raises rates by 0.5 percentage points. How could US retail be affected over the next 3 to 6 months, and why?" (baseline plus scenario, side by side)

## V0 decisions

### Decision 1: Industry definition
US retail trade **excluding food services** is the primary industry definition.
- `RSXFS` for primary sales analysis.
- `RSAFS` for broader retail and food services context only.
- `RETAILIRSA` for inventory pressure.
- Selected company filings as supporting evidence.

### Decision 2: Health score
A transparent **0 to 100 score** across four dimensions. Weights are proposed starting values, not established economic truths, and live in the versioned configuration.

| Dimension | Initial weight |
|-----------|----------------|
| Consumer demand | 35% |
| Consumer conditions | 25% |
| Inventory pressure | 20% |
| Economic resilience | 20% |

Each indicator's configuration defines: calculation formula, direction of interpretation, historical normalization method, thresholds for positive or negative conditions, and treatment of missing data. Indicators are judged against their own historical distribution and seasonal context (for example, a rising inventory-to-sales ratio signals pressure only relative to its history).

A **data coverage score** is shown next to the health score, so a score built from three dimensions does not look as reliable as one built from all four. The full calculation is defined in Contract 1.

### Decision 3: Historical episode registry
A documented registry of episodes, ranked by similarity to the scenario rather than picked because they are famous.

| Episode | Analytical use |
|---------|----------------|
| 2008 to 2009 financial crisis | Severe demand and employment deterioration |
| 2020 pandemic shock | Unusual demand disruption and recovery |
| 2022 to 2023 tightening cycle | Rising interest rates and inflation |
| Other documented periods | Scenario-specific comparisons |

Each episode records: start and end dates, economic conditions, affected indicators, observed retail outcomes, and limitations.

### Decision 4: Scenario calculation contract
Every scenario is defined by these fields:

| Field | Example |
|-------|---------|
| Variable | Federal funds rate |
| Shock magnitude | +0.5 percentage points |
| Timing | Immediate |
| Duration | Sustained |
| Assessment horizon | 3 to 6 months |
| Baseline | Latest available retail conditions |
| Analytical method | Historical comparison and sensitivity analysis |

Every statement in a scenario result is labelled as one of:
1. **Observed:** what happened in historical data.
2. **Estimated:** what historical relationships suggest.
3. **Assumed:** what the scenario explicitly changes.
4. **Inferred:** what the analytical engine concludes.

If there is not enough historical evidence for a scenario, the system says so rather than manufacturing an estimate. The full calculation is defined in Contract 3.

### Decision 5: Data management over time
Every stored observation carries: observation date, publication or release date where available, retrieval timestamp, last-updated timestamp, data vintage where available, missing-observation flag, seasonal adjustment metadata, and source series identifier. ALFRED vintages are used for historical backtesting.

Monthly and quarterly data are never blended blindly: quarterly company results are **not** forward-filled into monthly rows as if fresh. The original reporting period, filing date and frequency stay visible.

### Decision 6: Company coverage
Walmart (general merchandise and grocery), Target (general merchandise) and Home Depot (home improvement), as supporting evidence only. See the company evidence section above.

### Decision 7: AI boundaries
The analytical engine calculates; the AI explains and orchestrates.

| AI can | AI cannot |
|--------|-----------|
| Interpret natural-language questions | Invent economic data |
| Identify relevant indicators | Change health scores arbitrarily |
| Select analytical tools | Make unsupported causal claims |
| Retrieve historical evidence | Fabricate historical episodes |
| Explain numerical findings | Generate unverified calculations |
| Summarise uncertainty | Hide missing or unreliable data |

Every numerical claim links to a result produced by the analytical engine.

**Question handling.** Every question is classified before analysis:
1. Supported health assessment.
2. Supported scenario analysis.
3. Supported historical comparison.
4. Partially supported: the platform explains what it can assess and what extra assumptions or data would be needed.
5. Unsupported: the platform says so and does not answer with fabricated estimates.

Examples of unsupported or partially supported questions: "Which retail company should I invest in?", "What will Walmart's share price be next month?", "What happens if tariffs increase by 30% across all imported goods?" (partially supported only with an explicit tariff assumption and affected categories), "Compare US retail with Canadian banking."

### Decision 8: Evaluation and acceptance criteria
See Contract 5, [Acceptance criteria](#acceptance-criteria) and the 40 to 50 question test set.

### Decision 9: Configuration and technical choices

| Decision | Choice |
|----------|--------|
| Industry selection | Preconfigured industries, not arbitrary dataset uploads |
| Configuration format | YAML or JSON files, **versioned**, so every assessment records which configuration produced it |
| Database | PostgreSQL |
| Analytical calculations | Python and SQL, independent of the LLM |

## Analytical contracts

These five contracts define how the platform reaches its conclusions. Numbers marked *proposed* are starting values held in the versioned configuration; they are calibrated during the historical case review (Contract 5) and may change only through a new configuration version.

### Contract 1: Health score calculation

**Scoring contract.** Every scored indicator defines:

| Field | Required definition |
|-------|---------------------|
| Raw measure | Exact source series or derived metric |
| Transformation | YoY growth, MoM growth, rolling average, ratio, etc. |
| Comparison baseline | Historical period used for comparison |
| Normalization | Percentile or another documented method |
| Direction | Higher is positive, negative, or context-dependent |
| Score mapping | How the normalized value becomes 0 to 100 |
| Missing data | Exclusion, reduced coverage, or unavailable assessment |

**V0 indicator specifications (proposed)**

| Dimension | Indicator | Transformation | Direction | Scoring function | Role | Weight within dimension |
|-----------|-----------|----------------|-----------|------------------|------|-------------------------|
| Consumer demand | Estimated real retail sales | YoY % growth of 3-month average estimated real `RSXFS` (see Contract 4) | Higher is better | Percentile | Core | 100% |
| Consumer conditions | Consumer sentiment | 3-month average `UMCSENT`, compared with the same calendar months in history | Higher is better, with a cap | Percentile, capped (see below) | Core | 67% |
| Consumer conditions | Real disposable income | YoY % growth of `DSPIC96` | Higher is better | Percentile | Supporting | 33% |
| Inventory pressure | Inventory-to-sales ratio | `RETAILIRSA` minus its own value 12 months earlier | Context-dependent | Two-sided (see below) | Core | 100% |
| Economic resilience | Unemployment | 3-month average `UNRATE` minus its lowest 3-month average in the prior 12 months | Higher is worse | Percentile | Core | 67% |
| Economic resilience | Payroll employment | YoY % growth of `PAYEMS` | Higher is better | Percentile | Supporting | 33% |

Within-dimension weights are fixed in the configuration (core 2, supporting 1, shown above as percentages).

Not scored, shown as context: nominal retail sales growth (`RSXFS`), because it is the same sales series as the scored real measure and scoring both would count retail sales twice; `RSAFS` (different coverage); `RETAILIMSA` (inventory level is not a health signal on its own); `FEDFUNDS` and `CPIAUCSL` (scenario drivers).

**Normalization and mapping.** Each transformed value is converted to its **historical percentile** within a point-in-time, expanding baseline window: only observations available on or before the assessment date are used, starting from the first loaded month. Indicator score = percentile × 100, or (1 − percentile) × 100 where higher is worse. Percentiles are used instead of fixed z-scores because a z-score of −1 does not carry the same economic meaning for every indicator.

**Non-monotonic indicators.** Each indicator's configuration declares its scoring function. A plain percentile is used only where "more is better" (or "more is worse") holds across the whole range. Otherwise:
- **Two-sided scoring (inventory-to-sales ratio change):** the score is highest inside a documented neutral band (proposed: between the 25th and 75th historical percentiles of the 12-month change) and falls on both sides. A sharp rise signals overstocking and markdown risk; a sharp fall can signal stock shortages, as in 2021. The fall side drops at half the rate of the rise side (proposed).
- **Capped scoring (consumer sentiment):** the score rises with the percentile up to the 90th percentile and is flat above it, so very high sentiment does not by itself push retail health to the top.
- Unemployment is scored on its change from the recent low, not on its level, so an unusually low level is not treated as automatically better.

**Baseline window stability.** The baseline window starts at a fixed month set in the configuration. Because it is point-in-time, a past date is always rescored using only data up to that date, so historical scores do not drift. A current score can shift slightly as new months are added; each assessment snapshot stores the window it used, so any change can be traced.

**Aggregation.** Dimension score = weighted mean of the available indicator scores in that dimension, using the within-dimension weights above, rescaled to the indicators available. Overall score = weighted mean of the available dimension scores using the dimension weights (35 / 25 / 20 / 20). If a dimension is missing, the remaining dimension weights are rescaled to sum to 100% (for example, without inventory pressure: 35/80, 25/80 and 20/80).

**Verdict bands (proposed, to be calibrated):** Strong 65 to 100, Stable 45 to 64, Weakening 30 to 44, Stressed 0 to 29.

**Rules**
1. A missing indicator never becomes zero. It is excluded and the remaining weights in its dimension are rescaled.
2. A dimension is scored only if at least one core indicator is available.
3. A full health score is calculated only if at least three of four dimensions are available, **including consumer demand**. Otherwise the result is "Assessment unavailable: insufficient data", with whatever dimension scores exist.
4. **Coverage score** = sum of the weights of the indicators actually used ÷ sum of all configured weights, shown next to the overall score.
5. Dimension scores are always displayed alongside the overall score, so a single number cannot hide contradictory signals.

### Contract 2: Historical matching

Matching has three separate stages, run in this order.

**Stage 1: Shock matching.** A historical month qualifies as a candidate event only if the scenario variable changed in the **same direction** by a **similar magnitude** (proposed: 50% to 150% of the scenario shock) over a **similar duration** (the scenario's duration, or 3 months for an immediate shock, give or take 1 month), and the change persisted (sustained shocks: not reversed by more than half within 6 months). Registry episodes are candidates only if they pass this test. A month that merely has a similar rate *level* does not qualify.

**Stage 2: Context matching.** Among the shock-qualified events, rank by similarity of the economy **before** the shock, using the variables below.

**Stage 3: Outcome comparison.** For the matched events, record what happened to the retail indicators **after** the shock. Outcomes are never used in Stages 1 or 2.

**Context variables:** federal funds rate, CPI inflation (YoY), unemployment rate, consumer sentiment, and estimated real retail sales trend (YoY).

**Features:** both the **level** and the **6-month change** of each variable, giving 10 features.

**Standardization:** each feature is converted to its historical percentile (point-in-time), so differing units do not distort distances.

**Distance:** weighted Euclidean distance across the 10 features. The scenario's own variable gets double weight (proposed); all weights are in the configuration.

**Windows.** For each candidate month, matching uses only the **pre-shock context window** (the 6 months up to and including the candidate start). The **outcome window** (the 3 to 6 months after) is recorded separately and is never used to select a match.

**Candidates:** only the shock-qualified events from Stage 1. Events must be at least 12 months apart, so one long episode does not count several times.

**Distance threshold and match quality.** The threshold is calibrated on the loaded history: proposed as the 25th percentile of all pairwise context distances between months at least 12 months apart. Each match gets a **match quality** = 1 − (distance ÷ threshold), from 0 (at the threshold) to 1 (identical context). Matches beyond the threshold are discarded.

**Minimum evidence:** at least **3** non-overlapping matches within the threshold, with an average match quality of at least 0.3 (proposed). Otherwise the platform reports "insufficient historical evidence".

**Contradictory outcomes:** every match's outcome is shown. If fewer than two thirds of the matches agree on the direction of an indicator, that indicator's historical direction is reported as "mixed".

V0 uses this transparent distance measure, not an ML similarity model.

### Contract 3: Scenario calculation

**Sequence**
1. **Parse scenario:** variable, magnitude, timing, duration, horizon (fields in Decision 4). Missing fields take documented defaults (immediate, sustained, 6 months). Defaults are shown prominently as assumptions, and the user can confirm or revise them before the result is treated as final.
2. **Establish baseline:** latest actual indicators and the health assessment (Contract 1), unchanged.
3. **Find historical evidence:** shock-matched and context-matched events from Contract 2.
4. **Estimate indicator impacts:** for each indicator the configuration links to the driver, measure its change over the horizon after each matched event. The result is an **unadjusted historical response distribution**: what the indicator did after similar shocks, without isolating the shock from everything else that happened at the same time. It is never described as the isolated effect of the shock.
5. **Produce scenario assessment:** direction, magnitude, timing and confidence for each indicator, and a scenario score range shown **beside** the baseline score, never replacing it.

**Supported V0 drivers:** federal funds rate, CPI inflation, unemployment rate, consumer sentiment. Any other variable, including tariffs without an explicit assumption and affected categories, is unsupported.

**Transmission map.** The configuration lists, for each driver, the indicators expected to respond and the lag window to check (for example, rates → estimated real retail sales, sentiment and inventory-to-sales ratio over 1 to 6 months). These links are hypotheses to test against data, not causal claims.

**Output for each indicator**
- **Evidence summary:** number of historical events, median observed response, interquartile range, the range of conflicting outcomes, and important concurrent conditions (how inflation, employment, sentiment and other drivers moved during each outcome window).
- **Direction:** likely increase, decrease, or mixed.
- **Magnitude:** the interquartile range of historical responses, reported **only** when the evidence meets the confidence bar below. Otherwise "direction only".
- **Timing:** immediate (within 1 month), delayed (2 to 6 months), or uncertain.
- **Confidence (proposed rules):**
  - High: at least 5 events, at least 80% agree on direction, average match quality at least 0.5, and baseline coverage score at least 90% with all core inputs fresh.
  - Medium: at least 3 events, at least 67% agreement, average match quality at least 0.3, and coverage at least 75%.
  - Low: anything else. Low confidence returns direction only, or "insufficient evidence" if there are fewer than 3 events.

A rate shock never becomes a precise point estimate. If the evidence supports only a direction, the output is only a direction.

### Contract 4: Data dictionary and transformations

| Series | Business meaning | Unit | Frequency | Seasonal adj. | Transformation | Role | Type | Limitations |
|--------|------------------|------|-----------|---------------|----------------|------|------|-------------|
| `RSXFS` | Retail trade sales excl. food services | Millions of $ | Monthly | SA | YoY % of 3-mo avg | Demand context (not scored); input to estimated real sales | Direct retail | Nominal; affected by prices |
| `RSAFS` | Retail and food services sales | Millions of $ | Monthly | SA | YoY % | Context | Direct retail | Different coverage from `RSXFS` |
| Estimated real `RSXFS` (derived) | Estimated retail sales volume | Millions of 2017 $ | Monthly | SA | YoY % of 3-mo avg | Core demand (scored) | Direct retail (derived) | Approximation using all-items CPI, not an official volume measure |
| `RETAILIRSA` | End-of-month inventories ÷ monthly sales | Ratio | Monthly | SA | 12-month change | Core inventory | Direct retail | Ratio hides which side moved |
| `RETAILIMSA` | Retail inventories | Millions of $ | Monthly | SA | None (display) | Context | Direct retail | Not a health signal alone |
| `UMCSENT` | Consumer sentiment | Index, 1966:Q1 = 100 | Monthly | **Not SA** | 3-mo avg vs same calendar months | Core conditions | Economic context | Survey-based; not SA |
| `DSPIC96` | Real disposable personal income | Billions of chained 2017 $, annual rate | Monthly | SA | YoY % | Supporting conditions | Economic context | Household-wide, not retail-specific |
| `UNRATE` | Unemployment rate | Percent | Monthly | SA | 3-mo avg vs 12-month low | Core resilience | Economic context | Labour market, not retail |
| `PAYEMS` | Nonfarm payroll employment | Thousands of persons | Monthly | SA | YoY % | Supporting resilience | Economic context | Labour market, not retail |
| `FEDFUNDS` | Effective federal funds rate | Percent | Monthly (avg of daily) | Not SA | Level and 6-mo change | Scenario driver | Economic context | Policy rate, not borrowing cost |
| `CPIAUCSL` (role 1: deflator) | Price level used to estimate real retail sales | Index, 1982-84 = 100 | Monthly | SA | Level, rebased to 2017 = 100 | Deflator | Economic context | All-items index, not retail-goods specific |
| `CPIAUCSL` (role 2: scenario driver) | Consumer inflation | Index → % | Monthly | SA | YoY % | Scenario driver and context matching variable | Economic context | Includes services retailers don't sell |

**Estimated real retail sales formula.** Estimated real `RSXFS`ₜ = `RSXFS`ₜ × (CPI_base ÷ `CPIAUCSL`ₜ), with CPI_base = the 2017 average of `CPIAUCSL` (to match `DSPIC96`). This is an approximation: all-items CPI is not a retail-goods deflator and includes services retailers do not sell. The interface always calls it **estimated real retail sales**, never just "real retail sales".

**CPI's two roles.** As a deflator, CPI is used as a price level and only enters the estimated real sales calculation. As a scenario driver, CPI inflation (YoY %) is a context matching variable and a scenario input. A CPI scenario therefore affects estimated real sales both through the economy and mechanically through deflation; the scenario output states this.

**Seasonality.** Seasonally adjusted series are used as published. For `UMCSENT`, a rolling average alone is not treated as seasonal adjustment: the score compares each value with the same calendar months in history, and a month-of-year effect test runs on the loaded history. If the test shows a material seasonal pattern, an STL seasonal adjustment is applied and documented in the configuration.

**Frequency alignment.** The monthly observation period is the common key. Quarterly company data stays in its own table keyed by fiscal period and filing date, and is never forward-filled into monthly rows.

**Freshness and mixed periods**
- Each indicator shows its latest observation date and its release date.
- Each series has its own maximum data age in the configuration (proposed default: the series' typical release lag + 30 days). Older data is flagged as stale.
- An assessment states the range of observation months it uses (for example "September to October 2026") and never presents mixed periods as one month.
- When a source is unavailable, the last stored vintage is used, flagged as stale, and the failure is logged.

**Company evidence rules**
- Compare each company's current quarter with the same fiscal quarter a year earlier.
- Preserve each company's fiscal calendar and reporting period.
- Flag acquisitions, divestitures, restatements or reporting changes that affect comparability (kept in a maintained list in the configuration).
- Show company findings separately. No three-company average.
- Show the original filing (accession number and link) and the exact XBRL fact (for example `us-gaap:Revenues`). Company-specific extension facts are not in the Company Facts API and are handled separately, or the metric is marked unavailable.

### Contract 5: Configuration validation and evaluation

**Configuration validation.** Before any run, each industry configuration is checked against a schema. Invalid configurations fail before execution. Checks:
- Required fields are present.
- All referenced data sources and series exist.
- Indicator calculations have valid definitions.
- Weights are valid: dimension weights sum to 100%, and within each dimension the indicator weights sum to 100%.
- Score direction and thresholds are defined.
- Scenario variables map to supported calculations.
- Historical episode definitions are valid (dates, conditions, outcomes, limitations).
- Missing-data policies are specified.
- Metrics are namespaced by industry, so a future banking configuration cannot reuse retail's inventory-to-sales metric by accident.

Every assessment records the **configuration version and content hash**, not just the filename.

**Analytical validity tests.** Reproducibility is not the same as validity, so these tests sit beside the acceptance criteria:

| Test | What it validates |
|------|-------------------|
| Known-value calculation tests | Indicator formulas and transformations |
| Historical case review | Whether health assessments make economic sense in documented periods |
| Out-of-sample evaluation (ALFRED vintages) | Whether historical methods avoid using future information |
| Scenario stress tests | Whether changing shock magnitude or duration produces sensible results |
| Contradictory-signal tests | Whether the platform communicates mixed evidence |
| Missing-data tests | Whether incomplete inputs reduce coverage and confidence |
| Unsupported-scenario tests | Whether the platform refuses to invent an estimate |

## Assessment snapshot

Every assessment is stored as one immutable snapshot, so it can be reproduced after FRED revises its data or the configuration changes. A snapshot contains:
- Input question and parsed scenario assumptions (including which defaults the user confirmed or revised).
- Industry configuration version and content hash.
- Source data vintage, observation dates and release dates for every series used.
- The baseline window used for percentiles.
- Indicator-level calculations and scores.
- Dimension scores, overall score and coverage score.
- Historical matches, with match quality.
- Scenario estimates and evidence summaries.
- The AI-generated explanation.

## Data reliability

- Data freshness and last-updated dates.
- Missing observation detection.
- Frequency consistency.
- Seasonal-adjustment metadata.
- Historical data revisions.
- Source and observation-date tracking.

Use ALFRED data vintages where available to avoid look-ahead bias when evaluating historical scenarios.

## Evaluation requirements

Analytical evaluation:
- Health-score consistency against documented historical episodes.
- Accuracy of derived calculations.
- Relevance of historical episode matches.
- Scenario direction compared with observed historical outcomes.
- AI explanation accuracy against verified numerical results.
- Evidence citation coverage.

Requirements:
- Validate data ingestion and transformations.
- Test indicator calculations against independent calculations.
- Validate health assessments against documented historical conditions.
- Evaluate scenario results against historical episodes.
- Test AI responses for numerical accuracy, evidence traceability and unsupported claims.
- Record data vintage, source and observation dates.

## Acceptance criteria

These are engineering targets for this project, not external benchmarks.

| Evaluation area | Acceptance criterion |
|-----------------|----------------------|
| Data ingestion | All required series are ingested when available; missing, delayed, revised or invalid observations are detected, logged and handled according to the configured data-quality rules |
| Data quality | Missing, duplicate and stale observations are detected |
| SQL calculations | Derived metrics reconcile with independent calculations |
| Health scoring | Identical inputs produce identical scores |
| Historical matching | Relevant episodes rank consistently against a defined test set |
| Scenario analysis | Assumptions and calculations are reproducible |
| AI numerical accuracy | 100% of reported numerical values match verified analytical outputs |
| Evidence traceability | Every material factual claim has supporting data or a clearly identified assumption |
| Unsupported questions | Unsupported requests are identified and not answered with fabricated estimates; insufficient evidence is stated instead of inventing an answer |
| Health score | Score can be independently reproduced from the documented formulas |
| Data coverage | Incomplete dimensions are clearly identified and affect score confidence |
| Historical matching (validity) | Similarity calculation is reproducible and does not use future outcomes |
| Scenario inputs | Shock magnitude, duration and timing are reflected in the calculations |
| Scenario evaluation | Direction and magnitude are evaluated separately |
| Data freshness | Each indicator displays its latest observation and release date |
| Configuration | Invalid configurations fail validation before execution |

**AI test set:** about 40 to 50 questions covering general industry health, indicator interpretation, scenario questions, historical comparisons, contradictory signals, missing data, and unsupported scenarios.

## Development priorities

| Phase | Deliverable |
|-------|-------------|
| 1 | Platform architecture, industry configuration schema and retail use cases |
| 2 | FRED/SEC ingestion, data validation and SQL data model |
| 3 | Retail indicator calculations and health scoring |
| 4 | Historical episode identification and comparison |
| 5 | Scenario engine and sensitivity analysis |
| 6 | AI analyst with tool calling and evidence retrieval |
| 7 | Interface, health dashboard and scenario reporting |
| 8 | Historical validation, AI evaluation, documentation and deployment |

## Not in V0

- Multi-agent orchestration for the sake of using multiple agents.
- RAG over news articles, or any news-sentiment pipeline.
- Vector databases when structured SQL data is sufficient.
- Multiple forecasting algorithms without a clear business need, or a separate ML model for every indicator.
- Causal inference claims. Historical sensitivity and scenario assessment are enough for V0.
- MCP merely to make the project sound more advanced.
- More industries before the retail configuration works.
- Complex cloud infrastructure before the local analytical engine is validated.

## Deferred to the technical design document

- How users select an industry and submit questions.
- Dashboard, conversational interface, or both.
- How analytical results are cached or stored.
- How each assessment is reproduced later.
- How API failures and source outages are handled beyond the freshness rules.
- How prompts, tool calls and analytical outputs are logged for debugging.

## Open points

- The registry's 2008 to 2009 episode needs data from about 2007, which is longer than the 10 to 15 year history window. Either load history from 2007 or drop that episode from V0.

## Scope sign-off checklist

- [ ] **Industry definition:** US retail trade excluding food services as primary scope.
- [ ] **Health scoring:** four dimensions, transparent 0 to 100 score and coverage indicator.
- [ ] **Historical episodes:** documented episode registry with similarity-based selection.
- [ ] **Scenario engine:** historical comparison, sensitivity analysis and assumption-based calculations.
- [ ] **Company coverage:** three retailers initially; supporting evidence only.
- [ ] **Data management:** observation dates, release dates, vintages and quality checks.
- [ ] **AI boundaries:** AI explains and orchestrates; analytical engine calculates.
- [ ] **Evaluation:** 40 to 50 test questions and measurable analytical accuracy.
- [ ] **Configuration management:** versioned industry-specific YAML/JSON configurations.
- [ ] **Contract 1:** health score calculation.
- [ ] **Contract 2:** historical matching.
- [ ] **Contract 3:** scenario calculation.
- [ ] **Contract 4:** data dictionary and transformations.
- [ ] **Contract 5:** configuration validation and evaluation.
- [ ] **Assessment snapshots:** every assessment stored as a reproducible snapshot.
- [ ] **History window:** decide whether to load from 2007 for the 2008 to 2009 episode (see Open points).

Once all sixteen are ticked, V0 is frozen and work moves to architecture and database design.

# to test
delete it later
