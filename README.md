# Uber (UBER) Driver-Based Financial Model & Live Margin Alert Dashboard

An end-to-end FP&A project on Uber Technologies. It covers SEC data extraction, a driver-based Excel forecast and DCF valuation, Monte Carlo stress testing, an automated Python pipeline that pulls live fuel-price and weather data, and a Streamlit dashboard that flags margin risk.

![Executive margin-at-risk view](dashboard/01_executive.png)

> **Disclaimer.** This is an independent educational project. It is not affiliated with or endorsed by Uber Technologies, Inc. All Q4 2026 figures are **modelled estimates**, and the 12.30% "benchmark" is the model's own base case, not Uber's budget or guidance. Nothing here is investment advice.

---

## Highlights

| Area | What was built |
|---|---|
| Data extraction | Historical financials and operating metrics extracted from Uber's SEC 10-K and 10-Q filings; **34 discrepancies** found and corrected in the supplied operating-metrics dataset |
| Driver-based model | 18-sheet Excel model: Trips × Average Booking Value → Gross Bookings → Revenue (segment take rates) → activity-based costs → EBIT, Adjusted EBITDA and FCFF |
| Valuation | 5-year DCF at a **9.49% WACC**: CAPM beta regression on **58 monthly returns** vs the S&P 500 (FRED), Damodaran ERP 4.23%, cost of debt from **13 debt instruments**. Implied value **$85.78/share** vs a market price of $60.37 |
| Stress testing | One-way and two-way sensitivities, and a **10,000-iteration Monte Carlo** simulation, used to set Warning and Critical thresholds for **10 KPIs** |
| Data pipeline | Python pipeline that pulls weekly US gasoline prices (EIA API, 1,890 observations) and daily weather for 5 cities (Open-Meteo API, 7,700+ records) into SQLite, then estimates the quarter-to-date margin impact |
| Dashboard | 5-page Streamlit app: live Normal/Warning/Critical alerts, margin waterfall bridge, **6 scenario controls** that recalculate margin, EBITDA, FCFF, EV and value per share instantly; updates automatically after every pipeline run |
| Quality | **28 automated integration tests** (reconciliation to the Excel model, duplicate-free reloads, failure rollback, API-key leak check) plus a written model audit brief |

---

## How it fits together

```
SEC 10-K / 10-Q  ──►  Stage 0: Historical financials (Excel)
                            │
FRED, Damodaran  ──►  Stage 2: Driver-based forecast + DCF + WACC (Excel)
                            │
                      Stage 3: Stress engine, sensitivities, Monte Carlo, alert thresholds (Excel)
                            │  (read-only)
EIA API, Open-Meteo ─► Stage 4: run_stage4.py → SQLite → QTD margin impact workbook
                            │  (runs only after a successful Stage 4 run)
                      Stage 5: dashboard data → Streamlit dashboard (auto-refresh)
```

**Core logic**

- Gross Bookings = Trips × Average Booking Value; Revenue = Gross Bookings × segment take rate.
- Costs follow activity-based ratios to revenue. An incentive shock adds (shock × incentive-pool ratio × segment revenue) to cost of revenue.
- Adjusted EBITDA (estimate) = EBIT + D&A + FY2025 add-back ratio × revenue. Uber stopped reporting Adjusted EBITDA in 2026, so this line is an estimate.
- Fuel and weather affect only the quarter (margin, operating profit, Adjusted EBITDA). Their low-confidence assumptions are **not** carried across the DCF horizon. Valuation moves only with incentives, take rate and trips.

---

## Key results (base case, valuation date 13 Dec 2026)

| Metric | Value |
|---|---|
| Q4 2026 revenue (forecast) | $15,792m |
| Q4 2026 GAAP operating margin | 12.30% (Warning ≤ 9.94% = Monte Carlo P10; Critical ≤ 6.15%) |
| Q4 2026 Adjusted EBITDA (estimate) | $2,906m (18.4% margin) |
| WACC / terminal growth | 9.49% / 3.0% |
| Enterprise value | $171.3bn |
| Implied value per share | $85.78 vs $60.37 market price |
| QTD external impact (snapshot as of 14 Dec 2026) | −$10.2m Adjusted EBITDA, −7.9 bps margin; status Normal |

Scenario checks (reconciled to the Excel model):

| Scenario | Q4 operating income | Value per share |
|---|---|---|
| Incentives +10% | $1,543m | $73.10 |
| Take rate −1pp | $1,316m | $65.79 |
| Trips growth −10% | $1,920m | $82.32 |
| Fuel +25% | $1,874m | $85.78 (unchanged by design) |

---

## Dashboard

| Scenario lab | External indicators |
|---|---|
| ![Scenario lab](dashboard/02_scenario_lab.png) | ![External indicators](dashboard/03_external_indicators.png) |

| Alert history | 
|---|
| ![Alert history](dashboard/04_alert_history.png) | 

---


```

---

## Run it

Requires Python 3.10+.

```bash
git clone https://github.com/<your-username>/uber-driver-based-model-margin-alerts.git
cd uber-driver-based-model-margin-alerts/pipeline
pip install -r requirements.txt
```

**Optional: live fuel prices.** Get a free key at https://www.eia.gov/opendata/register.php, copy `env.example` to `.env`, and add your key. Weather needs no key.

```bash
python run_stage4.py                 # refresh data + update the dashboard data
python run_stage4.py --skip-refresh  # no downloads: use the stored data only
streamlit run dashboard.py           # open http://localhost:8501
python tests/test_stage5_integration.py   # run the test suite
```

The dashboard picks up new data within about 60 seconds of a successful `run_stage4.py`. See `pipeline/README_Stage5.md` for full Windows instructions and troubleshooting.

---

## Data sources

| Data | Source |
|---|---|
| Financial statements, segments, Trips, Gross Bookings | [SEC EDGAR — Uber Technologies (CIK 0001543151)](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001543151) |
| 10-year Treasury yield, S&P 500 | [FRED DGS10](https://fred.stlouisfed.org/series/DGS10), [FRED SP500](https://fred.stlouisfed.org/series/SP500) |
| Equity risk premium, industry betas | [Damodaran Online](https://pages.stern.nyu.edu/~adamodar/) (January 2026) |
| US regular gasoline price (weekly) | [EIA API v2](https://www.eia.gov/opendata/), series EMM_EPMR_PTE_NUS_DPG |
| Weather, 5 cities (daily) | [Open-Meteo](https://open-meteo.com/) Historical and Forecast APIs (CC BY 4.0); reanalysis data, not station observations |

---

## Limitations

- Public fuel and weather data are proxies; they cannot observe Uber's actual driver incentives or daily margin.
- Fuel and weather transmission coefficients are judgement assumptions anchored to Stage 3 scenarios, not statistical estimates.
- Adjusted EBITDA is estimated; the daily baseline has no intra-quarter seasonality; international markets have no live signal.

The full list, with every assumption and its rationale, is in [`docs/Uber_Model_Audit_and_Assumptions_Brief.pdf`](docs/Uber_Model_Audit_and_Assumptions_Brief.pdf).

---

## Tech stack

Python (pandas, NumPy, requests, openpyxl), SQLite, Streamlit, Plotly, Excel (driver-based modelling, DCF, Monte Carlo), REST APIs (EIA, Open-Meteo), SEC EDGAR.
