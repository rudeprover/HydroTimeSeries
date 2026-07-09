# Resources

A working list of references, tools, and libraries for time series analysis, hydrology, and geospatial data work — useful background for the decomposition-and-forecasting example on this site.

## Books & Textbooks

- **Forecasting: Principles and Practice** (Hyndman & Athanasopoulos) — the standard free online textbook for time series forecasting, covering decomposition, ARIMA, exponential smoothing, and forecast evaluation. [otexts.com/fpp3](https://otexts.com/fpp3/)
- **Time Series Analysis and Its Applications** (Shumway & Stoffer) — a more mathematically rigorous treatment of ARMA/ARIMA models, state-space methods, and spectral analysis.
- **Applied Time Series Analysis for Environmental Science** — hydrology- and environmental-science-oriented treatment of trend detection, seasonality, and autocorrelation.

## Trend Detection & Statistical Tests

- **Mann-Kendall Trend Test** — a non-parametric test widely used for detecting monotonic trends in hydrological and climate time series (e.g., groundwater levels, rainfall).
- **Sen's Slope Estimator** — a robust, non-parametric method for estimating the magnitude of a trend, often paired with the Mann-Kendall test.
- `pymannkendall` (Python package) — implements the Mann-Kendall test and its variants (seasonal, modified for autocorrelation). [pypi.org/project/pymannkendall](https://pypi.org/project/pymannkendall/)

## Python Libraries for Time Series & Statistics

- **statsmodels** — ARIMA/SARIMA, seasonal decomposition (`seasonal_decompose`, STL), autocorrelation/partial autocorrelation, and classical statistical tests. [statsmodels.org](https://www.statsmodels.org/)
- **pmdarima** — auto-ARIMA model selection built on top of statsmodels.
- **scipy.stats** — general-purpose statistical tests (t-tests, regression, distributions) used throughout classical time series decomposition.
- **PyKrige** — ordinary and universal kriging for spatial interpolation, often paired with temporal trend analysis in groundwater and hydrological mapping.

## Geospatial & Remote Sensing Tools

- **Google Earth Engine (GEE)** — cloud platform for large-scale satellite imagery analysis (Sentinel-1 SAR, Sentinel-2, MODIS), commonly used for flood mapping, land cover classification, and canal/irrigation monitoring. [earthengine.google.com](https://earthengine.google.com/)
- **QGIS** — open-source desktop GIS for visualization, spatial sampling design, and map production.
- **rasterio** and **GDAL** — Python/command-line libraries for reading, writing, and processing raster (GeoTIFF) data.
- **imdlib** — Python package for accessing India Meteorological Department (IMD) gridded rainfall and temperature datasets.

## Hydrology-Specific Data & Frameworks

- **Central Ground Water Board (CGWB), India** — source for groundwater level observation well data and Groundwater Estimation Committee (GEC) reports. [cgwb.gov.in](https://cgwb.gov.in/)
- **Global Flood Database** — satellite-derived historical flood extent data, useful for flood impact assessment.
- **SWAT (Soil and Water Assessment Tool)** and **HEC-RAS** — hydrological and hydraulic modeling tools for basin-scale water balance and flood routing.
- **CMIP6 / CORDEX-SA / ISIMIP** — climate projection datasets and downscaling frameworks for future scenario analysis in hydrology.

## Useful Concepts to Revisit

- Classical additive vs. multiplicative decomposition
- Stationarity and differencing (ADF test, KPSS test)
- Autocorrelation (ACF) and partial autocorrelation (PACF) functions
- AR, MA, ARMA, and ARIMA model families
- Fourier-based seasonality detection for series with multiple or non-integer seasonal periods

---

*Have a resource that belongs here? Open a pull request or issue on the site's GitHub repository.*
