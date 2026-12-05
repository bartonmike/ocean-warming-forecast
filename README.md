# Forecasting Global Ocean Warming with Classical Time Series Models

ST566 (Time Series Analysis) final project, Group 3: Paul Anderson, Mike Barton and Charles Ou-Yang.

This project compares three classical forecasting methods on NOAA's annual global ocean temperature anomaly series. Each model is trained on 1950–2013 and tested on 2014–2023. All three are then refit to 1950–2023 to forecast 2024–2033.

## Data

The data are `gtemp_ocean` from the [astsa](https://cran.r-project.org/package=astsa) R package: annual global sea surface temperature anomalies (°C) for 1850–2023, relative to the 1991–2020 average, from the NOAA National Centers for Environmental Information. The analysis uses 1950–2023. Earlier data are sparser and affected by changes in measurement methods around World War II, and they vary much more around the long-term trend.

## Methods

| Method | Model | How it treats the trend |
|---|---|---|
| 1 | Linear trend with MA(1) errors, i.e. ARIMA(0,0,1) with drift | Fixed warming rate |
| 2 | ARIMA(2,1,1), selected from hand-specified candidates and `auto.arima()` | Random (differenced) |
| 3 | Holt's linear exponential smoothing | Adapts to recent years |

- **Method 1:** the error structure was chosen by AIC from five low-order candidates.
- **Method 2:** chosen from candidates that pass a Ljung–Box test and are invertible.
- **Accuracy measures:** RMSE, MAE, mean error, and how many test years fall inside each model's 95% prediction interval.

## Key results

Accuracy on the 2014–2023 test period:

| Method | RMSE (°C) | Mean error (°C) | Test years inside 95% interval |
|---|---|---|---|
| 1: Trend + MA(1) | 0.150 | 0.113 | 8 of 10 |
| 2: ARIMA(2,1,1) | 0.253 | 0.229 | 6 of 10 |
| 3: Holt | 0.187 | 0.159 | 8 of 10 |

- **Method 1 was the most accurate** and is the recommended model.
- **All three models under-forecast the test period.** Most of their error was systematic bias, which suggests that warming accelerated relative to the 1950–2013 trend.
- **Differenced models with drift collapsed to a fixed trend.** Those with both drift and an MA term became non-invertible, effectively turning back into Method 1. This supports describing ocean warming since 1950 as a steady trend rather than a random walk with drift.
- **Point forecasts for 2033:** 0.78 °C (Method 1), 0.70 °C (Method 2) and 0.82 °C (Method 3).

See the full report for figures, diagnostics and discussion.

## Repository contents

| File | Description |
|---|---|
| `ST566-Final-Project-Group3.qmd` | Quarto source: analysis code and write-up |
| `ST566-Final-Project-Group3.pdf` | Rendered report |
| `README.md` | This file |

## Reproducing the report

Requirements:
- R (4.1 or later)
- [Quarto](https://quarto.org/) (1.4 or later)
- A LaTeX distribution. If you don't have one, run `quarto install tinytex`.

Install the R packages:

```r
install.packages(c("tidyverse", "TSA", "forecast", "astsa", "MASS", "knitr", "kableExtra"))
```

Render the report:

```bash
quarto render ST566-Final-Project-Group3.qmd --to pdf
```

The data come with the astsa package, so no download is needed.

## References

1. NOAA National Centers for Environmental Information. Climate at a Glance: Global time series. https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/global/time-series/
2. Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.
3. Holt, C. C. (2004). Forecasting seasonals and trends by exponentially weighted moving averages. *International Journal of Forecasting*, 20(1), 5–10.
4. Hyndman, R. J., & Athanasopoulos, G. (2018). *Forecasting: Principles and Practice* (2nd ed.). OTexts. https://otexts.com/fpp2/
5. Thompson, D. W. J., Kennedy, J. J., Wallace, J. M., & Jones, P. D. (2008). A large discontinuity in the mid-twentieth century in observed global-mean surface temperature. *Nature*, 453, 646–649.
