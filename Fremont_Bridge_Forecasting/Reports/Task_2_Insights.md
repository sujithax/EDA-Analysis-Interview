# Task 2: Daily Bicycle Traffic Forecasting – Technical Report

## 1. Objective

The objective of Task 2 was to forecast the **daily total number of bicycle and scooter crossings** on Seattle's Fremont Bridge for the next seven days, from **1 December to 7 December 2026**.

Only the `Total` column was used to create the daily target. The hourly `Total` readings were aggregated into daily sums. The West and East sidewalk columns were not used as model input features.

## 2. Data Preparation and Data Quality

The hourly `Total` readings were resampled into daily totals, producing **1,430 daily observations** from 1 January 2023 to 30 November 2026. The resulting daily series had no missing values.

During data-quality investigation, **17 November 2026** was identified as an unusual day: all 24 hourly readings were zero, with no missing readings. This could indicate a sensor or data-collection interruption rather than genuine zero traffic.

To avoid allowing this suspicious value to distort the weekly baseline and model features, the daily total for 17 November was replaced with the **median of previous Tuesdays (3,534.5)**. This was treated as a potential data-quality correction, not as a confirmed explanation of the sensor behaviour.

## 3. Training and Testing Strategy

A chronological split was used to respect the time order of the data and avoid randomly mixing future observations into the training set.

- **Training period:** 1 January 2023 to 23 November 2026 (1,423 days in the daily series).
- **Testing period:** 24 November 2026 to 30 November 2026 (7 days).
- **Forecast period:** 1 December 2026 to 7 December 2026 (7 days).

The final seven observed days were held out to compare the model with a simple baseline. After evaluation, the final Random Forest model was fitted using all available daily observations to generate the December forecast.

## 4. Forecasting Methods

### 4.1 Seasonal Naïve Baseline

The seasonal naïve method predicts each day using the traffic recorded on the **same weekday in the previous week**. For example, the prediction for a Tuesday is the observed traffic from the preceding Tuesday.

This provides a simple benchmark because bicycle traffic can follow recurring weekly patterns. A more complex model should be compared against this baseline to check whether it adds value.

### 4.2 Random Forest Regression

A **Random Forest Regressor** was trained with 100 trees and `random_state=42`.

The model used the following five input features:

- `Day`: day of the week.
- `Month`: month of the year.
- `Date`: day of the month.
- `Lag_1`: daily traffic from the previous day.
- `Lag_7`: daily traffic from seven days earlier.

Calendar features help the model learn differences across days and months. Lag features provide recent traffic history and the previous week's traffic pattern. The first seven rows did not have a complete seven-day lag, so rows with missing lag features were removed before model fitting.

## 5. Model Evaluation

The model and baseline were evaluated on the held-out period of 24–30 November 2026 using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).

| Method | MAE | RMSE |
|---|---:|---:|
| Seasonal Naïve baseline | 1,004.64 | 1,403.16 |
| Random Forest (one-step test predictions) | 776.86 | 1,019.14 |
| Random Forest (recursive test predictions) | 845.14 | 1,087.97 |

- **MAE** measures the average absolute difference between actual and predicted daily traffic. A lower value is better.
- **RMSE** also measures prediction error but penalises larger errors more strongly. A lower value is better.

The one-step Random Forest test predictions achieved lower MAE and RMSE than the seasonal naïve baseline. In the one-step evaluation, the model had access to the observed lag values for each test date.

For a more realistic multi-day forecasting setup, predictions were also generated recursively: each predicted day was added to the history and used when creating features for the following day. The recursive Random Forest results (MAE **845.14**, RMSE **1,087.97**) were also lower than the seasonal naïve baseline. The recursive errors were higher than the one-step errors, which is expected because prediction errors can affect later predictions when actual future traffic values are unavailable.

Overall, Random Forest performed better than the seasonal naïve baseline on this seven-day test period using both evaluation approaches.

## 6. Final Forecast: 1–7 December 2026

The final Random Forest model was trained on all available daily data and used recursively to forecast the next seven days.

| Date | Random Forest forecast | Seasonal naïve forecast |
|---|---:|---:|
| 1 Dec 2026 | 1,975 | 2,417 |
| 2 Dec 2026 | 1,872 | 1,577 |
| 3 Dec 2026 | 1,692 | 765 |
| 4 Dec 2026 | 1,468 | 1,047 |
| 5 Dec 2026 | 1,442 | 1,987 |
| 6 Dec 2026 | 945 | 1,202 |
| 7 Dec 2026 | 1,671 | 1,777 |

The Random Forest forecast ranges from **945 to 1,975 crossings**. The highest predicted traffic is on **1 December**, while the lowest is on **6 December**. The model predicts variation across the week rather than the same traffic level every day.

The seasonal naïve values are included as a reference, using the corresponding observed weekdays from 24–30 November 2026.

## 7. Conclusion and Limitations

The Random Forest model outperformed the seasonal naïve baseline on the held-out week, with lower MAE and RMSE. Calendar features and one-day and seven-day lag features helped the model use weekly and recent traffic patterns.

The final recursive forecast estimates daily crossings between 945 and 1,975 for 1–7 December 2026. These are model estimates, not actual observed counts.

The evaluation covers only seven test days, so the results should be interpreted with caution. The unusual zero-traffic day on 17 November was corrected using a historical weekday median, and that decision may affect nearby predictions. Further validation across multiple historical weeks or rolling time-series splits would provide a more reliable view of performance.
