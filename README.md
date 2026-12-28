# VEPO: Hyderabad Reservoir Early Warning

Forecast Hyderabad's reservoir storage **30, 60 and 90 days ahead**, warn when it is likely to fall below a safe level, and suggest what to do.

**Status:** first models built; warnings not automated yet**.

## Who needs this
Water supply planners such as HMWSSB (Hyderabad's water board). An early forecast gives them time to run awareness drives, change the supply schedule, draw from other sources or plan tankers before storage runs very low.

The first reservoir is **Singur** (full capacity about 29.9 TMC).

## Data
| Source | Used for |
|---|---|
| Telangana Irrigation & CAD daily reservoir storage (data.telangana.gov.in), Jan 2021 to Nov 2026 | Storage, level, inflow, outflow |
| [Open-Meteo](https://open-meteo.com/) archive API (CC BY 4.0), Singur Dam point | Rainfall, temperature, evapotranspiration |

Raw data is not included in this repository.

## Cleaning
Applied to four reservoirs (8,640 rows); 63 rows were repaired and marked in a `flag` column.
1. Level and storage both zero: treated as missing.
2. Storage above 105% of capacity: treated as missing.
3. Storage more than 10% of capacity away from its 7-day centred median: treated as missing.
4. Gaps of up to 7 days: filled with a straight line.

**Singur before the spike repair** (sharp drops and jumps are suspect readings; dashed line = full):

![Singur storage with spikes](CHARTS/chart1.png)

**After cleaning** (red dots = repaired days). Small wobbles remain.

![Singur cleaned storage](CHARTS/chart2.png)

## What the data shows (Singur)
![Storage over time](CHARTS/chart3.png)

Singur refilled each year from 2021 to 2024. The 2025 refill was weak, and in 2026 it almost did not happen.

![Year by year](CHARTS/chart4.png)

The refill timing varies, from early July to late August.

![Storage and rainfall](CHARTS/chart5.png)

Rain at the dam does not fully explain refills: 2025 had 1158 mm, similar to 2021 and 2022, but a much weaker refill. 2026 (to November) had 507 mm.

![7-day change](CHARTS/chart6.png)

The median 7-day change is 0.31 TMC, so filling short gaps is usually safe. It could fail during a sudden monsoon refill.

## Safe-level rule (draft)
| Signal | Storage below | Meaning |
|---|---|---|
| Watch | 13.9 TMC (45% of usable) | Monitor water levels closely |
| Warning | 9.6 TMC (30% of usable) | Storage is depleting; act to conserve water |
| Critical | 5.2 TMC (15% of usable) | Storage is very low; urgent action is required |

Usable storage = total storage minus dead storage (water below the outlet). The levels above are total storage, so they include 0.87 TMC of reported dead storage (not confirmed by an official document).

Percentages are of full capacity, **including dead storage** (water below the outlet).

## Planned system
```
Reservoir data + weather data
        ↓
Clean and preprocess
        ↓
Train on the first 80% of days, test on the last 20%
        ↓
Predict storage 30 / 60 / 90 days ahead from the latest data
        ↓
Safe-level rule → Watch / Warning / Critical
        ↓
HMWSSB takes action
```
The split is by time, not random, so the model cannot learn from the future (data leakage).

## Next
Simple baselines, features, and a first forecasting model, judged by mean absolute error against the baselines.
## First results (Week 2)
Mean absolute error in TMC. Final test: 25 Sep 2025 to 30 Nov 2026.

| Forecast ahead | 30 days | 60 days | 90 days |
|---|---|---|---|
| Same as today (baseline) | 1.16 | 2.23 | 3.24 |
| Linear model chosen on validation year | 5.02 | 10.95 | 16.08 |
| Linear model without today's storage | 1.49 | 3.28 | 5.00 |

The chosen model beat the baseline on the validation year but not on the final test.

Note: news reports say Singur was capped and then drawn down for dam repairs, so the test period is not explained by weather alone.
Source: https://telanganatoday.com/irrigation-department-begins-drawdown-of-singur-reservoir-for-repairs

## Week 3: more data
Safe levels are now 45%, 30% and 15% of usable storage, plus 0.87 TMC of reported dead storage (not confirmed by an official document).

Added upstream rain (Bidar, Udgir, Latur) compared with the 1991-2020 normal.

| Final test MAE (TMC) | 30 days | 60 days | 90 days |
|---|---|---|---|
| Same as today | 1.16 | 2.23 | 3.24 |
| Model chosen on validation | 5.02 | 11.21 | 16.52 |

The model is not ready for real warnings.
