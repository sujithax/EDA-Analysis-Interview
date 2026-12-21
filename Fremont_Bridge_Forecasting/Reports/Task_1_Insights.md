# Task 1: Exploratory Data Analysis – Key Insights

## 1. Dataset Overview

- **Dataset:** Seattle Fremont Bridge Bicycle Traffic
- **Study period:** 1 January 2023 to 30 November 2026
- **Observations:** 34,320 hourly records
- **Features used:** Date, Total, West, East
- **Target of interest:** `Total`, representing the combined number of crossings recorded on both sidewalks during each hour.

The data was sorted chronologically and the date column was converted into a datetime format. The analysis focused on hourly traffic patterns and how they change across days, months and years.

## 2. Missing Value Analysis and Treatment

Initially, 15 missing readings were identified in each of the `Total`, `West` and `East` columns. This represents approximately **0.044%** of the 34,320 observations.

The missing readings followed two patterns:

- **Four isolated missing readings** occurred at 2:00 AM during daylight-saving-time transitions (March 2023, 2024, 2025 and 2026). These were retained as missing values because they correspond to the clock change and there was no reliable observed count to replace them with.
- **Eleven consecutive missing readings** occurred from 12:00 AM to 10:00 AM on 18 April 2023. These were imputed using the historical median for the same weekday and hour. This approach uses comparable time periods and is less sensitive to unusually high or low traffic values than the mean.

After this treatment, four missing values remained in each traffic column. The `Total` column therefore had 34,316 non-missing observations for the descriptive-statistics analysis. The remaining missing values were not filled with arbitrary estimates.

## 3. Key Findings

### 3.1 Hourly Traffic Pattern

The busiest hour was **5:00 PM**, with an average of **341.14 crossings**. The quietest hour was **3:00 AM**, with an average of **6.12 crossings**.

This shows a strong hourly pattern: traffic is concentrated during the daytime and evening, while activity is very low during the early morning. The evening peak may be associated with people travelling home, commuting or other daily activities.

### 3.2 Weekday and Weekend Pattern

The day-of-week analysis shows that average hourly traffic is generally higher on weekdays than on weekends. **Tuesday** has the highest average hourly traffic, followed by Wednesday and Thursday. Traffic is lower on Friday and falls further over the weekend, with **Sunday** recording the lowest average.

This pattern suggests that weekday bicycle use may be influenced by regular commuting, while weekend traffic may include more recreational journeys. This is an interpretation of the observed pattern rather than a confirmed explanation of individual trips.

### 3.3 Monthly and Seasonal Pattern

The monthly analysis shows a clear seasonal variation in bicycle traffic. Traffic increases from the beginning of the year, reaches its highest level in **July**, and then generally declines towards the end of the year.

Based on the average monthly totals across the observed years:
- **Highest:** July – 125,923.50 crossings
- **Lowest:** December – 43,644.67 crossings

The higher counts during the middle of the year may be associated with more favourable weather and greater outdoor activity. The dataset shows the seasonal pattern, although it does not by itself establish the cause.

### 3.4 Yearly Trend

The yearly analysis indicates an increasing pattern in average hourly bicycle traffic from 2023 through 2026. This may suggest growing use of the Fremont Bridge crossing over the study period.

**Important limitation:** 2026 contains data only through 30 November, so it is an incomplete year. Any comparison involving 2026 should be interpreted carefully and should not be treated as a full-year comparison.

### 3.5 Distribution and Descriptive Statistics

The descriptive statistics for the `Total` column are:

| Statistic | Value |
|---|---:|
| Count | 34,316 |
| Mean | 118.02 |
| Median | 74 |
| Standard deviation | 130.93 |
| 25th percentile | 19 |
| 75th percentile | 172 |
| Minimum | 0 |
| Maximum | 951 |

The mean (118.02) is higher than the median (74), indicating a **right-skewed distribution**. In other words, most hours have comparatively lower traffic, while some high-traffic hours pull the mean upwards.

The standard deviation of 130.93 also indicates considerable variation in hourly counts. The wide range, from 0 to 951, reinforces that traffic levels differ substantially depending on the time and conditions.

## 4. Implications for Forecasting

The EDA identifies several patterns that are relevant to time-series forecasting:

- Traffic varies by hour, with a pronounced evening peak.
- Traffic differs between weekdays and weekends.
- Monthly counts show seasonality, with higher traffic around the middle of the year.
- The yearly analysis suggests a longer-term change in traffic levels.

Therefore, a forecasting approach should consider recurring weekly patterns and changes over time. The weekday and hourly patterns also provide a useful reason to compare a forecasting model against a seasonal-naive baseline.

## 5. Conclusion

The exploratory analysis reveals clear hourly, weekly and monthly patterns in Fremont Bridge traffic, along with an apparent upward yearly trend. The highest average hourly traffic occurs at 5:00 PM, while 3:00 AM is the quietest hour. July has the highest average monthly total and December the lowest. The distribution is right-skewed, with substantial variation between hours.

Missing values were handled according to their pattern: the eleven-hour gap on 18 April 2023 was filled using weekday-and-hour historical medians, while the four daylight-saving-time readings were left missing. These findings provide a basis for selecting and evaluating a daily traffic forecasting model.
