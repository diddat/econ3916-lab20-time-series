# econ3916-lab20-time-series
# Decomposing Economic Time Series

## Objective
I broke U.S. retail sales and real GDP into their trend, seasonal and irregular parts, tested GDP for stationarity, and looked for structural breaks in GDP growth.

## Methodology
- Pulled two series from FRED with fredapi: U.S. retail sales, not seasonally adjusted (RSXFSN, 321 months from January 2000), and real GDP (GDPC1, quarterly from 1990).
- Ran a classical multiplicative decomposition of retail sales with a 12-month period.
- Ran STL on log retail sales with robust=True, so outliers are downweighted, and compared its residual spread with the classical one.
- Tested GDP for stationarity with the ADF and KPSS tests and read the result from a 2x2 decision table at the 5% level, first in levels and then after first-differencing.
- Ran the PELT algorithm (ruptures library) on quarterly GDP growth in percent to find structural breaks, using the rbf cost model and a penalty of 1, then reran it at penalties of 0.5 and 2 to see how sensitive the breaks were.
- Wrote a function, seasonal_index(), that rebuilds the classical seasonal factors with pandas: divide the series by a centred 12-month trend, average the ratios by calendar month, and rescale the twelve factors to average 1. I used it to compare December's factor in two decades.

## Key Findings
- Retail sales have strong multiplicative seasonality. December's seasonal factor was 1.1466, about 15% above trend, and February was the lowest month at 0.8886.
- The STL residual standard deviation was 0.0237, against 0.0204 for classical decomposition. STL's robust fit kept the 2020 COVID shock out of the trend, so more of the shock shows up in the residual.
- Real GDP is non-stationary in levels and stationary after first-differencing, so it behaves as an I(1) series.
- With the rbf cost model and penalty 1, PELT found four breaks in GDP growth: 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01. These line up with the end of the early-1990s recession, the end of the dot-com boom, and the start and end of the COVID shock. The number of breaks depends heavily on the penalty, so I treat the dates as candidates rather than confirmed results.
- My seasonal_index() function matched the library's factors. December's factor fell from 1.1637 in 2000-2009 to 1.1274 in 2015-2024, so the December spike in retail sales has become smaller over time.
