# Accenture: revenue forecasting comparison

An FP&A style project using Accenture's quarterly revenue from Q1 FY18 to Q1 FY27 (the year starts on 1 September).

**Tools:** Python (pandas, statsmodels, matplotlib), Tableau Public

**Dashboard:** https://public.tableau.com/app/profile/vaibhav.joshi1225/viz/AccentureRevenueForecastingComparison/Accenturerevenueforecastingcomparison

![Dashboard](accenture_dashboard.png)

## Question
Which simple method forecasts Accenture's quarterly revenue most accurately?

## Run in this order
Install the packages with `pip install -r requirements.txt`, then open the notebooks in Jupyter.

1. `accenture_01_data.ipynb`: loads 37 quarters and checks them against annual totals
2. `accenture_02_forecasts.ipynb`: forecasts the last 8 quarters with five methods
3. `accenture_03_accuracy.ipynb`: measures the errors, repeats the test on 20 quarters and forecasts Q2 FY27
4. `accenture_04_tableau_data.ipynb`: prepares the dashboard data

## Results (average miss, MAPE)
| Method | Last 8 quarters | Last 20 quarters |
|---|---|---|
| Seasonal naive with growth | 1.84% | 2.57% |
| Holt-Winters | 1.93% | 2.38% |
| Linear trend | 2.24% | 3.83% |
| Naive | 3.83% | 3.47% |
| Seasonal naive | 5.87% | 6.39% |

* The top two are almost level, so there is no clear winner.
* Q2 FY27 forecast, made on 27 December 2026: USD 18.7bn (seasonal naive with growth) or USD 19.2bn (Holt-Winters).

## Limitations
* One company, and a small number of test quarters.
* Each forecast looks one quarter ahead only.
* The methods use past revenue only, not bookings, exchange rates or acquisitions.
* The test uses the latest published figures, so any later restatement is already included.

## Source
Accenture plc filings, SEC EDGAR (CIK 0001467373), XBRL tag `Revenues`.
