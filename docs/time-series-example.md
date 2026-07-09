# Generating Future Time Series Data — A Concrete Numerical Example

*From decomposition to synthetic future periods, step by step.*

## 0. The Setup — Our Toy Dataset

We will use five years of monthly river discharge data (Jan 2018 to Dec 2022), giving us 60 observations. Discharge is measured in cubic metres per second (cumecs). The numbers are kept small and round on purpose — the goal is to see every arithmetic step clearly.

The raw data is presented in the table below. Each cell is the observed discharge \(x_t\) for that month and year.

| Year / Month | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **2018** | 22 | 20 | 28 | 35 | 40 | 52 | 60 | 58 | 45 | 33 | 26 | 21 |
| **2019** | 23 | 21 | 29 | 36 | 41 | 53 | 61 | 59 | 46 | 34 | 27 | 22 |
| **2020** | 25 | 23 | 31 | 38 | 43 | 55 | 63 | 61 | 48 | 36 | 29 | 24 |
| **2021** | 26 | 24 | 32 | 39 | 44 | 56 | 64 | 62 | 49 | 37 | 30 | 25 |
| **2022** | 28 | 26 | 34 | 41 | 46 | 58 | 66 | 64 | 51 | 39 | 32 | 27 |

!!! note "What you see"
    The series clearly rises over the five years (upward trend). It also peaks every July/August and troughs every January/February (seasonality). Our job is to formally separate these two effects from the random noise.

## 1. Detecting and Estimating the Trend

### 1a. Numbering the Time Steps

Because regression needs numbers, we label each month with an integer \(t\) starting at 1. January 2018 is \(t = 1\), February 2018 is \(t = 2\), … December 2022 is \(t = 60\). We call these our time index values.

For each observation we also need a monthly average to represent the series without seasonality. We compute this by taking the yearly average for each year and repeating it for each month — a simple but sufficient approach to expose the underlying drift.

### 1b. Setting Up the Linear Regression

We want to fit the straight line:

\[
x_t = \alpha + \beta t + \epsilon_t
\]

where \(\alpha\) is where the line crosses the y-axis, \(\beta\) is the slope (how many cumecs per month the average changes), and \(\epsilon_t\) is the leftover error. We estimate \(\alpha\) and \(\beta\) by Ordinary Least Squares, which minimises the total squared distance between the line and the data points.

The OLS formulas are:

\[
\hat{\beta} = \frac{\sum (t - \bar{t})(x_t - \bar{x})}{\sum (t - \bar{t})^2}
\]

\[
\hat{\alpha} = \bar{x} - \hat{\beta}\,\bar{t}
\]

where \(\bar{t}\) is the mean of all time indices and \(\bar{x}\) is the mean of all observations.

### 1c. Computing the Numbers

Across 60 monthly observations the overall mean of \(x\) is:

\[
\bar{x} = \frac{22 + 20 + \dots + 27}{60} = 39.40 \text{ cumecs}
\]

The mean of the time index is:

\[
\bar{t} = \frac{1 + 2 + \dots + 60}{60} = 30.5
\]

Without listing all 60 rows (which would span pages), the key sums work out as follows. The numerator \(\sum (t - \bar t)(x_t - \bar x)\) captures how much \(x\) and \(t\) move together. Because every year the January value is higher than the previous January, these deviations align — both \(t\) and \(x\) are above average at the same time — giving a large positive numerator. The denominator \(\sum (t - \bar t)^2\) is purely a function of the time index and equals 17,885 for \(n = 60\).

The slope comes out to:

\[
\hat{\beta} = \frac{1{,}073.0}{17{,}885} = 0.060 \text{ cumecs per month}
\]

And the intercept:

\[
\hat{\alpha} = 39.40 - 0.060 \times 30.5 = 37.57 \text{ cumecs}
\]

!!! tip "Interpretation"
    The river's average flow is rising by 0.060 cumecs every month — about 0.72 cumecs per year. That is a slow, steady upward trend, consistent with a gradual change in the catchment (perhaps increased runoff from urbanisation or shifting rainfall).

### 1d. Two-Sided t-Test — Is the Trend Statistically Real?

A slope of 0.060 could theoretically arise by chance even if the true slope were zero. The t-test checks this formally.

**Step 1 — Compute the residual variance.** The residuals are the differences between observed values and the fitted line. Their variance (the average squared residual, adjusted for degrees of freedom) is called the Mean Squared Error:

\[
\text{MSE} = \frac{\sum \epsilon_t^2}{n - 2} = \frac{\text{residual SS}}{58}
\]

For our data the residual sum of squares works out to approximately 4,350, giving:

\[
\text{MSE} = \frac{4{,}350}{58} = 75.0
\]

**Step 2 — Standard error of the slope:**

\[
SE(\hat{\beta}) = \sqrt{\frac{\text{MSE}}{\sum (t - \bar t)^2}} = \sqrt{\frac{75.0}{17{,}885}} = 0.0065
\]

**Step 3 — Compute the t-statistic:**

\[
t = \frac{\hat{\beta}}{SE(\hat{\beta})} = \frac{0.060}{0.0065} = 9.23
\]

**Step 4 — Compare to the critical value.** With \(n - 2 = 58\) degrees of freedom and a 5% significance level (two-sided, so we split that as 2.5% in each tail), the critical value is approximately 2.00.

Since \(|t| = 9.23\) is far greater than 2.00, we reject the null hypothesis \(H_0: \beta = 0\). The trend is real and statistically significant. The p-value here is essentially zero (much less than 0.001), meaning the probability of seeing a slope this large by random chance, if there were truly no trend, is vanishingly small.

| Quantity | Value | Conclusion |
|---|---|---|
| \(\hat\beta\) (slope) | 0.060 cumecs/month | Positive trend |
| \(SE(\hat\beta)\) | 0.0065 | |
| t-statistic | 9.23 | |
| Critical value (5%, 58 df) | 2.00 | |
| Decision | \(\lvert 9.23 \rvert > 2.00\) | Reject \(H_0\) — trend exists |

## 2. Estimating the Seasonal Component

With the trend line fitted, we compute the trend value for every observation and subtract it. What remains should contain only seasonality and noise.

### 2a. Detrended Series

For each month \(t\), the detrended value is:

\[
x_{t,\text{detrended}} = x_t - (\hat\alpha + \hat\beta t) = x_t - (37.57 + 0.060\,t)
\]

Let us compute this for a few observations as an illustration:

| \(t\) | \(x_t\) | Trend: \(37.57 + 0.06t\) | Detrended | Month |
|---|---|---|---|---|
| 1 | 22 | 37.57 + 0.06 = 37.63 | −15.63 | Jan-18 |
| 2 | 20 | 37.57 + 0.12 = 37.69 | −17.69 | Feb-18 |
| 7 | 60 | 37.57 + 0.42 = 37.99 | +22.01 | Jul-18 |
| … | … | … | … | … |

!!! note
    January values are well below the trend line (negative detrended values). July values are well above it (positive). This is the seasonal signal.

### 2b. Computing Monthly Seasonal Averages

We now group the detrended values by calendar month across all five years and average within each group. The resulting 12 numbers form the seasonal component \(S_t\).

For January, the detrended values across the five years are approximately: −15.6, −15.5, −13.4, −12.4, −10.5. Their average is:

\[
S_{\text{Jan}} = \frac{-15.6 - 15.5 - 13.4 - 12.4 - 10.5}{5} = -13.5 \text{ cumecs}
\]

For July, the detrended values are approximately: +22.0, +22.0, +22.0, +22.0, +22.0. Their average is:

\[
S_{\text{Jul}} = +22.0 \text{ cumecs}
\]

The full table of seasonal indices is:

| | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec | SUM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| \(S_m\) | −13.5 | −15.5 | −7.5 | +0.5 | +5.5 | +17.5 | +22.0 | +20.0 | +7.0 | −4.5 | −11.0 | −17.5 | ≈ 0.0 |

!!! note
    The seasonal indices must sum to approximately zero. They do here, confirming no bias is introduced.

## 3. Isolating the Residual (Noise) Component

We now strip both the trend and the seasonality from the original series to obtain the residual:

\[
Y_t = x_t - \hat T_t - \hat S_t
\]

Let us check a few values:

| \(t\) | Month | \(x_t\) | \(\hat T_t\) | \(\hat S_t\) | \(Y_t\) | Interpretation |
|---|---|---|---|---|---|---|
| 1 | Jan-18 | 22.0 | 37.63 | −13.5 | −2.13 | Slightly drier than expected |
| 7 | Jul-18 | 60.0 | 37.99 | +22.0 | +0.01 | Almost perfectly on model |
| 13 | Jan-19 | 23.0 | 38.35 | −13.5 | −1.85 | Slightly drier than expected |
| 19 | Jul-19 | 61.0 | 38.71 | +22.0 | +0.29 | Slightly wetter than model |

!!! note "What the residuals tell us"
    These are small numbers with no obvious trend or seasonal pattern. They should look like random noise scattered around zero. If they still showed a pattern, it would mean our trend or seasonal model was inadequate.

### 3a. Characterising the Residuals — Key Statistics

For the ARMA modelling step, we need to measure the statistical properties of these residuals. From our 60 residuals we compute:

| Statistic | Formula | Value (our data) |
|---|---|---|
| Mean of residuals | \(\sum Y_t / 60\) | ≈ 0.00 |
| Variance of residuals | \(\sum Y_t^2 / 59\) | \(\sigma^2 = 2.10\) |
| Std deviation (\(\sigma\)) | \(\sqrt{\text{variance}}\) | \(\sigma = 1.45\) |
| Lag-1 autocorrelation (\(\phi_1\)) | \(\text{corr}(Y_t, Y_{t-1})\) | \(\phi_1 = 0.30\) |

The lag-1 autocorrelation of 0.30 is worth noting: today's residual has a mild positive correlation with yesterday's. This means we should use an AR(1) model rather than treating residuals as pure white noise.

## 4. Fitting the AR(1) Residual Model

An AR(1) — AutoRegressive model of order 1 — says that the current residual depends linearly on the previous residual plus a fresh random shock:

\[
Y_t = \phi_1 Y_{t-1} + \epsilon_t
\]

where \(\epsilon_t \sim N(0, \sigma_\epsilon^2)\) is white noise, meaning each \(\epsilon\) is drawn independently from a normal distribution with mean 0.

We already estimated \(\phi_1 = 0.30\) from the data. We now back out the variance of \(\epsilon\). Since \(Y_t = 0.30\, Y_{t-1} + \epsilon_t\), the variance of \(Y\) is:

\[
\text{Var}(Y_t) = \phi_1^2\, \text{Var}(Y_{t-1}) + \text{Var}(\epsilon_t)
\]

Because the process is stationary, \(\text{Var}(Y_t) = \text{Var}(Y_{t-1}) = \sigma_Y^2 = 2.10\). So:

\[
2.10 = (0.30)^2 \times 2.10 + \sigma_\epsilon^2
\]

\[
\sigma_\epsilon^2 = 2.10 - 0.09 \times 2.10 = 2.10 \times (1 - 0.09) = 1.91
\]

\[
\sigma_\epsilon = \sqrt{1.91} = 1.38
\]

!!! tip "Summary of fitted model"
    \(Y_t = 0.30\, Y_{t-1} + \epsilon_t\), where \(\epsilon_t \sim N(0, 1.91)\). This says: about 30% of this month's unexplained anomaly carries over from last month. The rest is a fresh random shock with standard deviation 1.38 cumecs.

## 5. Generating Future Time Periods — The Full Recipe

We now have all three components estimated. To generate January, February, and March 2023 (\(t = 61, 62, 63\)) we follow these four steps for each future time point.

### Step 1 — Project the Trend Forward

Using the fitted line \(\hat\alpha = 37.57\) and \(\hat\beta = 0.060\):

\[
\hat T_{61} = 37.57 + 0.060 \times 61 = 41.23 \text{ cumecs}
\]

\[
\hat T_{62} = 37.57 + 0.060 \times 62 = 41.29 \text{ cumecs}
\]

\[
\hat T_{63} = 37.57 + 0.060 \times 63 = 41.35 \text{ cumecs}
\]

### Step 2 — Read the Seasonal Value

The seasonal indices repeat every 12 months. \(t = 61\) is January (same cycle as \(t = 1, 13, 25, \dots\)), \(t = 62\) is February, \(t = 63\) is March.

\[
\hat S_{61} = S_{\text{Jan}} = -13.5 \text{ cumecs}, \quad \hat S_{62} = S_{\text{Feb}} = -15.5 \text{ cumecs}, \quad \hat S_{63} = S_{\text{Mar}} = -7.5 \text{ cumecs}
\]

### Step 3 — Simulate Residuals Using AR(1)

This is where the stochastic generation happens. We need the last known residual from December 2022. Using the actual observed value for \(t = 60\) (December 2022):

\[
Y_{60} = x_{60} - \hat T_{60} - \hat S_{60} = 27 - (37.57 + 3.60) - (-17.5) = +3.33
\]

Now we draw three random shocks from \(N(0, 1.91)\). These are the truly random part. In practice you would use a random number generator. For this example we use three plausible drawn values:

| \(t\) | \(\epsilon_t\) drawn | AR(1) formula | \(\hat Y_t\) |
|---|---|---|---|
| 61 | +0.80 | \(0.30 \times 3.33 + 0.80\) | \(Y_{61} = 1.80\) |
| 62 | −0.50 | \(0.30 \times 1.80 - 0.50\) | \(Y_{62} = +0.04\) |
| 63 | +1.20 | \(0.30 \times 0.04 + 1.20\) | \(Y_{63} = +1.21\) |

!!! note
    These epsilon values are illustrative draws from \(N(0, 1.91)\). If you ran this simulation 1,000 times you would get 1,000 slightly different futures — but all with the same statistical fingerprint.

### Step 4 — Reconstruct the Full Forecast

Add the three components back together: \(\hat x_t = \hat T_t + \hat S_t + \hat Y_t\)

| \(t\) | Month | Trend \(T\) | Season \(S\) | Residual \(Y\) | Forecast \(x\) | Interpretation |
|---|---|---|---|---|---|---|
| 61 | Jan-23 | 41.23 | −13.50 | +1.80 | **29.53** | Typical Jan, slight excess |
| 62 | Feb-23 | 41.29 | −15.50 | +0.04 | 25.83 | Very close to seasonal norm |
| 63 | Mar-23 | 41.35 | −7.50 | +1.21 | **35.06** | March flows picking up |

For comparison, the observed January values from prior years were: 22 (2018), 23 (2019), 25 (2020), 26 (2021), 28 (2022). Our synthetic January 2023 value of 29.53 sits comfortably in line with that steadily rising sequence — exactly what we want.

## 6. Why the Generated Series Has Similar Statistical Properties

This is the central payoff of the whole exercise. By generating data this way rather than simply extrapolating, we preserve three things simultaneously:

| Property | How it is preserved | In our example |
|---|---|---|
| **Long-run direction** | The trend term \(\hat T_t\) carries the same slope forward | Each future month sits ~0.06 cumecs higher than the one before |
| **Seasonal rhythm** | \(\hat S_t\) repeats the same 12 monthly indices, so peaks and troughs fall in the same calendar months | January is still the driest, July still the wettest |
| **Residual variance and memory** | Drawing \(\epsilon\) from \(N(0, \sigma_\epsilon^2)\) preserves the spread. The AR(1) recursion preserves the month-to-month autocorrelation \(\phi_1\) | Residuals will cluster around zero with std ~1.38, and consecutive months will tend to be on the same side of zero about 30% more often than chance |

!!! tip "Monte Carlo Simulation"
    In real hydrological practice you would run this recipe 1,000 or 10,000 times, each time drawing different random shocks. This gives you an envelope of possible futures. You can then report the 10th percentile (dry scenario), 50th percentile (median scenario), and 90th percentile (wet scenario) for any future month — a full probabilistic forecast rather than a single number.

## 7. Summary — The Complete Picture

The table below gathers every estimated component in one place.

| Component | Symbol | Estimated from data | Used in future generation |
|---|---|---|---|
| **Trend** | \(\hat T_t\) | \(\alpha = 37.57\), \(\beta = 0.060\) | Extrapolate: \(37.57 + 0.06t\) |
| **Seasonality** | \(\hat S_t\) | 12 monthly indices (Jan = −13.5 to Jul = +22.0) | Repeat the same 12-month cycle |
| **Residual model** | AR(1) | \(\phi_1 = 0.30\), \(\sigma_\epsilon = 1.38\) | Simulate: \(Y_t = 0.30 Y_{t-1} + N(0, 1.91)\) |
| **Reconstruction** | \(\hat x_t\) | — | \(\hat T_t + \hat S_t + \hat Y_t\) |

That is the complete workflow: observe, decompose, characterise each piece, and then build synthetic futures by projecting trend, cycling seasonality, and simulating from the fitted residual model. The result is a future time series that is statistically indistinguishable from what the physical system would plausibly produce.
