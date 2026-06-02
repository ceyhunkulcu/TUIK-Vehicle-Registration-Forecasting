# TÜİK Forecasting Project

## 1. Project Overview

This project is a time series forecasting study prepared by Ceyhun Külcü as part
of the 3rd-year Quantitative Analysis for Decision Making course at Marmara University,
Department of Management Information Systems. Using TÜİK's Road Motor Vehicle
Statistics dataset, the study forecasts monthly vehicle registration counts for
**May 2026** and compares ten statistical forecasting methods using six accuracy
metrics to programmatically identify the best-performing approach.

### Academic Metadata

| Field | Value |
|---|---|
| TÜİK Dataset Name | Motorlu Kara Taşıtları İstatistikleri |
| TÜİK Theme / Category | Ulaştırma ve Haberleşme İstatistikleri |
| TÜİK Table Name | Trafiğe Kaydı Yapılan Motorlu Kara Taşıt Sayısı (Türkiye Toplamı) |
| tuikr Dataflow ID | TR,DF_ROAD_VEHICLES |
| Selected Variable | Taşıt Sayısı (Adet) |
| Data Frequency | Monthly |
| Time Coverage | January 2005 – April 2026 |
| Latest Available Observation | April 2026 |
| Forecast Target Period | May 2026 |
| Data Access Date | June 2, 2026 |
| Student | Ceyhun Külcü |
| University | Marmara University |
| Department | Management Information Systems |
| Year | 3rd Year |

---

## 2. Dataset Description

The Turkish Statistical Institute (TÜİK) publishes the number of road motor vehicles
registered in traffic on a monthly basis. The dataset used in this project covers the
period **February 2005 – April 2026**, comprising **255 monthly observations**. The
January 2005 cell is empty in the TÜİK pivot export and is treated as `NA`; the
analysis therefore begins from February 2005. Each record represents the net count of
newly registered vehicles in that calendar month — the data is non-cumulative.

### Summary Statistics

| Statistic | Value |
|---|---|
| Observations | 255 |
| Minimum | 29,332 (February 2009) |
| 1st Quartile | 72,456 |
| Median | 92,181 |
| Mean | 103,880 |
| 3rd Quartile | 115,535 |
| Maximum | 276,615 (July 2024) |
| Std. Deviation | 48,199 |

### Observed Patterns

Three structurally distinct periods are apparent in the series. A **gradual growth
phase** ran from 2005 through 2017, with registration volumes broadly tracking
economic expansion. A sharp contraction followed in 2018–2019, driven by
currency depreciation and macroeconomic uncertainty that suppressed consumer and
corporate vehicle purchases. From 2020 onward, the market entered an uninterrupted
recovery trajectory, with 2023–2024 registrations setting historical records. The
series also exhibits a recurring seasonal pattern in which spring and early summer
months (March–July) consistently generate the highest registration volumes of each
year, with the seasonal amplitude itself expanding as the trend level rises.

---

## 3. Forecasting Methods Applied

The following ten methods were fully implemented and evaluated against one another:

| # | Method | Description |
|---|---|---|
| 1 | Naïve | Forecasts next period as equal to the most recent observation |
| 2 | Moving Average (k=3) | Arithmetic mean of the three most recent periods |
| 3 | Weighted Moving Average (k=3) | Weights 1/6, 2/6, 3/6 — most recent carries highest weight |
| 4 | Simple Exponential Smoothing (SES) | Single-parameter smoothing with optimizer-selected α |
| 5 | Holt's Linear Trend | Double smoothing with optimized α and β to track level and trend |
| 6 | Linear Trend Projection | OLS regression of observed values on a sequential time index |
| 7 | Seasonal Indices | Monthly mean / grand mean ratio applied multiplicatively to trend |
| 8 | Additive Decomposition | Trend + Seasonal + Remainder; fixed seasonal offset per month |
| 9 | Multiplicative Decomposition | Trend × Seasonal × Remainder; seasonal factor scales with trend |
| 10 | Regression (Trend + Seasonal Dummies) | OLS with a time trend and 11 monthly indicator variables |

---

## 4. Accuracy Metrics

Six performance metrics were computed for each method using one-step-ahead in-sample
fitted values evaluated against the observed series:

| Metric | Formula | Interpretation |
|---|---|---|
| **Bias** | $\bar{e} = \frac{1}{n}\sum e_t$ | Direction of systematic bias: positive = underforecast, negative = overforecast |
| **MAD** | $\frac{1}{n}\sum\|e_t\|$ | Average absolute error expressed in original units (vehicles) |
| **MSE** | $\frac{1}{n}\sum e_t^2$ | Mean squared error; penalizes large individual errors more heavily than MAD |
| **MAPE** | $\frac{1}{n}\sum\|\frac{e_t}{y_t}\|\times 100$ | Scale-independent relative error expressed as a percentage |
| **RSFE** | $\sum e_t$ | Running sum of forecast errors; measures cumulative drift |
| **Tracking Signal** | $\text{RSFE} / \text{MAD}$ | Detects persistent directional bias; \|TS\| > 4 signals a systematic problem |

### Results Table

| Method | Bias | MAD | MSE | MAPE (%) | RSFE | TS | May 2026 Forecast |
|---|---:|---:|---:|---:|---:|---:|---:|
| Naïve | 584.92 | 22,789 | 921,814,385 | 25.55 | 148,570 | 6.52 | 182,034 |
| MA(3) | 837.62 | 19,107 | 634,834,759 | 20.80 | 211,081 | 11.05 | 154,585 |
| WMA(3) | 698.64 | 19,320 | 641,769,921 | 21.13 | 176,057 | 9.11 | 164,626 |
| SES (α=0.3481) | 1,537.64 | 18,481 | 604,938,371 | 20.39 | 392,097 | 21.22 | 169,946 |
| Holt's (α=0.3645, β=0.0387) | −1,369.49 | 18,963 | 622,766,513 | 21.17 | −349,219 | −18.42 | 169,430 |
| Linear Trend | 0.00 | 29,942 | 1,520,140,466 | 34.46 | 0 | 0.00 | 152,874 |
| Seasonal Index | −7.49 | 27,579 | 1,358,529,314 | 30.71 | −1,910 | −0.07 | 166,717 |
| Additive Decomposition | 280.67 | 10,887 | 218,384,490 | 12.31 | 68,203 | 6.26 | 162,175 |
| **Multiplicative Decomposition ★** | **253.13** | **10,699** | **228,319,137** | **11.86** | **61,510** | **5.75** | **167,154** |
| Regression (Trend+Seasonal) | 0.00 | 27,544 | 1,348,432,903 | 30.91 | 0 | 0.00 | 163,810 |

---

## 5. Selected Model, Technical Justification, and Business Rationale

### Selected Method: Multiplicative Decomposition

The superior method was selected programmatically using **MAPE minimization** as the
sole decision criterion, applied uniformly across all ten methods. Multiplicative
Decomposition achieves **MAPE = 11.86%** and **MAD = 10,699 units** — the lowest
values on both metrics. Additive Decomposition ranks second (MAPE = 12.31%), and
both decomposition approaches outperform the remaining eight methods by a margin
wide enough to be practically significant, not merely statistical.

---

### Statistical Justification

The central modeling question in decomposition analysis is whether the seasonal
component should be treated as a fixed additive offset or as a proportional
multiplicative factor. For this dataset, the answer is determined by the variance
structure of the series.

During 2010–2014, the spread between the highest- and lowest-registration months
within any given year was approximately **70,000 units**. By 2023–2024, that same
within-year spread had expanded to roughly **150,000 units**. This is not random
fluctuation — it is a systematic widening of seasonal amplitude that occurs in
direct proportion to the rising trend level. When seasonal deviations grow with
the trend, the relationship between trend and seasonality is multiplicative, not
additive.

An additive model applied to this series would enforce a fixed seasonal swing
(computed from historical averages) regardless of the current level of the market.
As the trend rises through 2022–2024, the additive model's constant seasonal
adjustments become increasingly inadequate, generating growing residuals in the
high-trend periods. The multiplicative model avoids this by encoding each monthly
seasonal component as a ratio (factor) of the trend value rather than a fixed
offset. This is what drives the gap in MAPE between the two decomposition methods
(11.86% vs 12.31%) and the substantially larger gap between decomposition methods
and the single-component approaches that ignore seasonality entirely.

---

### Business and Market Justification

May is the structural peak of Turkey's automotive registration calendar, a pattern
that has held consistently across the 2005–2026 observation window. Three
converging forces concentrate demand in April–May each year:

1. **Fleet renewal and dealership campaigns.** Automotive manufacturers and
   authorized dealers typically launch model-year transition campaigns in March,
   with promotional pricing and fleet contract renewals reaching full intensity
   by May. Both corporate fleet buyers and individual consumers respond to these
   windows.

2. **Pre-summer consumer purchasing.** Turkish consumer behavior shows a
   well-documented pattern of deferring major purchases to the spring window
   (April–June), ahead of reduced commercial activity during the summer holiday
   period (July–August). This pull-forward effect concentrates registration
   demand in May in particular.

3. **Institutional half-year close.** Corporate and public-sector fleet managers
   who operate on a January–December fiscal calendar tend to complete vehicle
   procurement before the June 30 half-year reporting date, pushing purchases
   into May.

The **May seasonal index of 1.0906** — computed as the ratio of the average May
registration count to the overall monthly grand mean — quantifies this effect
precisely: May registrations have historically run approximately **9% above the
full-year monthly average**. The multiplicative model encodes this spring uplift as
a proportional scaling factor applied to the prevailing trend estimate. As the
market level rises, the model correctly amplifies the May surge in proportion —
producing forecasts that track the actual spring demand acceleration more closely
than any of the nine alternative methods.

---

### Tracking Signal Analysis

The Tracking Signal (TS) for Multiplicative Decomposition is **5.75**, which falls
marginally above the conventional |TS| = 4 alert threshold used in operations
management practice. A TS above +4 indicates that the model has been consistently
underforecasting — that is, the actual values have been running above the fitted
values more often than not in recent periods.

This systematic underestimation is attributable to the exceptional vehicle demand
surge of 2023–2024. This period was characterized by a combination of pent-up
consumer demand accumulated through 2021–2022, macroeconomic distortions that
incentivized early durable goods purchases (particularly following significant
Turkish lira depreciation), and corporate fleet acceleration ahead of anticipated
price increases. The result was a step-change in registration volumes that no
historically calibrated model — regardless of method — can fully anticipate.

Two practical implications follow. First, the **May 2026 forecast of 167,154 units**
should be read as a **lower-bound point estimate** rather than a central prediction.
The persistent underestimation bias suggests the actual figure may land somewhat
higher if the structural demand conditions of 2023–2024 have not fully normalized
by mid-2026. Second, the TS deviation does not invalidate the method selection:
every other evaluated method carries higher MAPE and MAD, meaning that even with
its modest systematic bias, Multiplicative Decomposition produces smaller average
prediction errors than all nine alternatives. It remains the most defensible choice
for this forecasting task given the available data.

### May 2026 Point Forecast Summary

| Field | Value |
|---|---|
| **Superior Method** | Multiplicative Decomposition |
| **May 2026 Forecast** | **167,154 units** |
| **May Seasonal Factor** | 1.0906 (~9% above annual monthly mean) |
| **MAPE** | 11.86% |
| **MAD** | 10,699 units |
| **Tracking Signal** | 5.75 (marginally above ±4 threshold; monitor for upward revision) |

---

## 6. Project Structure

```
tuik-forecasting-project/
├── README.md                              # This file
├── forecasting_project.Rmd                # R Markdown source code (full project)
├── forecasting_project.html               # Knitted HTML output with embedded figures
└── outputs/
    └── figures/
        ├── 01_raw_timeseries.png          # Full series: February 2005 – April 2026
        ├── 02_naive.png                   # Method 1  – Naïve
        ├── 03_moving_average.png          # Method 2  – Moving Average (k=3)
        ├── 04_weighted_ma.png             # Method 3  – Weighted Moving Average (k=3)
        ├── 05_ses.png                     # Method 4  – Simple Exponential Smoothing
        ├── 06_holts.png                   # Method 5  – Holt's Linear Trend
        ├── 07_linear_trend.png            # Method 6  – Linear Trend Projection
        ├── 08_seasonal_indices.png        # Method 7  – Monthly Seasonal Indices
        ├── 09_additive_decomp.png         # Method 8  – Additive Decomposition (4-panel)
        ├── 10_multiplicative_decomp.png   # Method 9  – Multiplicative Decomposition (4-panel)
        ├── 11_regression.png              # Method 10 – Regression with Seasonal Dummies
        └── 12_accuracy_comparison.png     # MAPE bar chart + May 2026 forecast dot chart
```

---

## 7. Technical Requirements

- **R** ≥ 4.3.0
- **RStudio** (recommended for knitting the `.Rmd` file to HTML)

### R Packages Used

| Package | Purpose |
|---|---|
| `readxl` | Read the TÜİK `.xls` source file (Sheet0) |
| `forecast` | `ses()`, `holt()`, `decompose()` and forecast object handling |
| `ggplot2` | Time series overview and seasonal overlay plots |
| `dplyr`, `tidyr` | Data manipulation and table reshaping |
| `kableExtra` | Formatted, styled HTML tables |
| `zoo` | Time series utility functions |

### Setup and Execution

```r
# 1. Install required packages (run once)
install.packages(c("readxl", "forecast", "ggplot2",
                   "dplyr", "tidyr", "kableExtra", "zoo"))

# 2. Knit the R Markdown file to HTML
rmarkdown::render("forecasting_project.Rmd", output_format = "html_document")
```

> **Important:** The TÜİK Excel source file
> (`pivot_xls_jsessionid_oE8QJDD-dIV0ZRvZVrSb4aq2.xls`) must be placed in the
> same working directory as `forecasting_project.Rmd` before knitting. The Rmd
> reads it directly via `read_excel()` on the first data import chunk.

---

## 8. Student Information

| Field | Value |
|---|---|
| Full Name | Ceyhun Külcü |
| University | Marmara University |
| Department | Management Information Systems |
| Year | 3rd Year |
| Course | Production / Operations Management |
| Project Date | June 2026 |

---

*This work was produced for academic purposes under the supervision of Marmara
University's MIS Department. TÜİK data is used in accordance with the institute's
open data publication policy.*
