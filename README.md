# Dynamic Pricing Recommendation System

Suggesting prices by demand, time of day, region and charger type to raise revenue while keeping prices fair for EV charging customers.

## The Question

What should a kWh cost, and when? This project measures when customers charge, checks how the current time-of-use price lines up with demand, tests whether demand responds to price, and builds a pricing engine that recommends a price for every region, charger type, day type and hour. The recommendations are limited by fairness rules, and their revenue effect is simulated on the 2024 sessions. Station numbers grew from 8 to 33 over the period, so every comparison over time uses sessions per station (or per active charger), not raw session counts.

## Repo Structure

```
├── notebooks/        → full analysis notebook
├── output/           → CSV outputs and chart images
├── dashboard/        → Power BI .pbix file + page screenshots
├── slides/           → presentation deck
└── documentation/    → project documentation and insight summary
```

## Data

The source is the EV charging dataset: `stations` (33 stations in 9 regions), `chargers` (199 chargers: 95 rated 50 kW, 69 rated 150 kW and 35 rated 300 kW) and `sessions` (294,024 sessions, January 2022 to December 2024). The raw file is not included in this repo. It is hosted as a Kaggle Dataset: https://www.kaggle.com/datasets/sanyazuberi/ev-charging-raw-dataset.

There are no missing values in price, energy or cost, and every session has a recorded price per kWh. 2024 (167,252 sessions, revenue 4,554,554 in the dataset's price units) is the baseline year for all recommendations and simulations, because it is the latest full year and price levels differ between years.

Output files (in `output/`):
- `hourly_profile.csv`: share of sessions by hour, with its tier (peak, shoulder or off-peak)
- `seasonal_index.csv`: monthly seasonal index
- `daily_sessions_per_station.csv`: one row per day: sessions, stations open and sessions per station
- `price_recommendations.csv`: one row per pricing slot (1,296): predicted demand, demand index, assumed price sensitivity, current price, recommended price, price change and tier
- `tou_schedule.csv`: weekday and weekend schedule by hour with tier, current price and recommended price
- `uplift_scenarios.csv`: simulated revenue and energy under three price-sensitivity scenarios, for the engine and a flat +5% benchmark
- `uplift_by_region.csv`, `uplift_by_charger_type.csv`, `uplift_by_user_type.csv`, `uplift_by_month.csv`: simulated uplift and average bill change for each group
- `fairness_checks.csv`: result of each fairness rule
- `model_metrics.csv` and `feature_importance.csv`: demand model accuracy and drivers
- `demand_forecast_test.csv`: actual and predicted demand on the October to December 2024 test period
- `kpi_summary.json`: headline figures and the settings used
- `figures/`: the 8 charts saved by the notebook

## How the Analysis Was Done

- **Sessions per station per day.** Each day's sessions divided by the stations open that day (a station counts as open from its first session). This removes the effect of new stations opening.
- **Peak, shoulder and off-peak hours.** Each hour's share of sessions is compared with the average hour (4.17%). Peak hours have at least 1.5 times the average, off-peak hours at most half, and the rest are shoulder hours. Sessions are weighted by one divided by the stations open that day, so new stations do not distort the profile.
- **Weekday and weekend.** Monday to Friday against Saturday and Sunday.
- **Seasonal index.** A month's average sessions per station per day divided by the average over all months (1.00 means an average month).
- **Premium window.** The hours 16:00 to 20:59, when the price per kWh is currently about 10% higher.
- **Price sensitivity.** Log sessions are regressed on log price for each station, day and window, controlling for station, weekday, month and the premium window.
- **Demand model.** XGBoost predicts sessions per active charger from hour, day of week, month, weekend flag, region and charger type, using region, charger type, date and hour as the unit. It is trained before October 2024 and tested on October to December 2024, and compared with a plain seasonal average. A charger counts as active from its install date or its first session, whichever is earlier, because some sessions pre-date the recorded install dates.
- **Pricing slot and demand index.** A slot is one region, charger type, weekday or weekend, and hour (1,296 in total). Its demand index is predicted demand divided by the average slot (1.0 is average, 1.5 or more is peak, 0.5 or less is off-peak).
- **Price optimisation engine.** For each slot the engine tests price multipliers from 0.85 to 1.15 and keeps the one that gives the highest revenue under a linear demand curve. Fairness rules are then applied and prices are rounded to the nearest penny.
- **Fairness rules.** No price change above 15% either way, the highest price in a region, charger type and day type at most 1.3 times the lowest, each region's average change within 3 percentage points of the national change, and one price list for every user type.
- **Revenue simulation.** Every 2024 session is replayed at its slot's recommended price, and energy sold changes by the assumed price sensitivity. Three scenarios are tested (low -0.5, base -0.8, high -1.2), with off-peak slots assumed more price sensitive than peak slots. A flat 5% rise on every price is the benchmark.

## Key Findings

- **Demand has a strong daily rhythm.** The 8 peak hours (09:00 to 16:59) carry 61.8% of sessions, the 7 shoulder hours 28.1% and the 9 off-peak hours (21:00 to 05:59) only 10.1%. The busiest hours are 10:00 to 14:59 (41.0% together) and the quietest are overnight, each taking about 0.9%.
- **Weekends are 26% lower than weekdays,** with the same hourly shape. Weekdays average 15.0 sessions per station per day and weekend days 11.1.
- **There is no seasonality.** The monthly seasonal index stays between 0.987 and 1.008 in every month, so month is not used in the pricing rules.
- **Raw growth is new stations.** Sessions rose from 40,640 in 2022 to 86,132 in 2023 and 167,252 in 2024, but only because stations grew from 8 to 17 to 33. Sessions per station per day stayed at 13.92, 13.88 and 13.85.
- **The price premium misses the demand peak.** A premium of about 10% applies from 16:00 to 20:59. It covers 22.7% of sessions and 24.4% of revenue, but only one of the eight peak hours (16:00) falls inside it, so just 10.3% of peak-tier demand is charged the premium. The five busiest hours (10:00 to 14:59) are charged the base price.
- **Nothing else varies by price.** The average 2024 price is 0.588 for every region, charger type and user type.
- **No response to price is visible.** The estimated price elasticity is +0.008 (95% interval -0.048 to +0.064). The base price rose 25% in 2023 and fell 8% in 2024, yet sessions per station were almost unchanged. The optimiser therefore uses assumed price sensitivity, and every revenue result depends on those assumptions.
- **Hour of day drives demand, and XGBoost does not beat a seasonal average.** Hour explains 77% of the model, followed by the weekend flag (11%), region (6%) and day of week (4%). On the test period the profile-level error is 12.88% for XGBoost and 12.87% for the seasonal average. XGBoost is kept because it gives one consistent demand estimate for every slot.
- **The demand index differs moderately by region.** It is highest in the South West (1.27) and London (1.18) and lowest in Wales (0.81) and Scotland (0.78). By charger type it is 1.05 for 300 kW, 1.00 for 50 kW and 0.95 for 150 kW.
- **The recommended schedule moves the premium onto the demand peak.** Today the highest price falls in the shoulder hours, where demand is already falling. The recommended prices put the highest price at peak and a small discount off-peak.
- **Revenue uplift ranges from -0.4% to +6.7%,** depending on assumed price sensitivity (+3.65% in the base scenario). Less energy is sold in every scenario, so any gain comes from higher prices on fewer kWh.
- **Customers are treated equally by type, but most sessions pay more.** The average bill rises by 11.7% for every user type. 80.3% of sessions see a price rise of more than 10% and only 8.8% see a cut, because most sessions fall in peak and shoulder hours.

## Demand by Tier

| Tier | Hours | Share of sessions | Share of revenue |
|---|---|---|---|
| Peak | 09:00 to 16:59 (8 hours) | 61.8% | 61.1% |
| Shoulder | 06:00 to 08:59 and 17:00 to 20:59 (7 hours) | 28.1% | 29.1% |
| Off-peak | 21:00 to 05:59 (9 hours) | 10.1% | 9.8% |

## Recommended Pricing

Average prices by tier, weighted by 2024 energy sold. Prices are per kWh in the dataset's price units. Tiers here come from the predicted demand index, so the hours differ slightly from the table above.

| Day | Tier | Hours | Current price | Recommended price | Change |
|---|---|---|---|---|---|
| Weekday | Peak | 08:00 to 17:59 (10 hours) | 0.587 | 0.670 | +14.1% |
| Weekday | Shoulder | 05:00 to 07:59 and 18:00 to 21:59 (7 hours) | 0.599 | 0.641 | +7.0% |
| Weekday | Off-peak | 22:00 to 04:59 (7 hours) | 0.575 | 0.564 | -1.9% |
| Weekend | Peak | 10:00 to 14:59 (5 hours) | 0.574 | 0.655 | +14.1% |
| Weekend | Shoulder | 06:00 to 09:59 and 15:00 to 20:59 (10 hours) | 0.603 | 0.656 | +8.8% |
| Weekend | Off-peak | 21:00 to 05:59 (9 hours) | 0.576 | 0.565 | -1.9% |

Recommended changes by slot run from -2.9% to +15.0%, with an average of +6.6%. Across the 1,296 slots, 62% go up, 36% go down and 1% stay unchanged.

## Revenue Uplift Simulation

| Price sensitivity (assumed) | Engine revenue uplift | Engine energy sold | Flat +5% revenue uplift |
|---|---|---|---|
| Low (-0.5) | +6.67% (+303,765) | -4.4% | +2.80% |
| Base (-0.8) | +3.65% (+166,169) | -7.1% | +1.48% |
| High (-1.2) | -0.38% (-17,293) | -10.6% | -0.28% |

The engine beats the flat rise in the low and base scenarios. In the high-sensitivity scenario both lose revenue.

## Fairness

All four fairness checks pass: changes within 15% of today's price, a highest-to-lowest price ratio of at most 1.3, regional parity within 3 percentage points, and one price list for every user type. The first three are calculated from the recommended prices. The fourth is true by design, because prices depend only on the slot and never on who the customer is.

| Group | Average bill change |
|---|---|
| Regions | +10.8% (Wales) to +12.3% (South West) |
| Charger types | +11.6% to +11.8% |
| User types (delivery, fleet, public, taxi) | +11.7% for every type |

## Recommendations

**Pricing**
1. **Pilot the new schedule at a few stations first.** The simulated gain is +3.65% in the base scenario, but price response cannot be measured in this data.
2. **Move the premium to the demand peak:** 08:00 to 17:59 on weekdays and 10:00 to 14:59 at weekends (about +14%), shoulder hours about +7% to +9%, and a small discount (about -2%) off-peak.
3. **Keep the fairness limits.** Changes within 15% of today's price, the highest price in a region at most 1.3 times the lowest, and the same price list for every user type.
4. **Do not read the lack of measured price response as permission for large rises.** It rests on three yearly price points, so test small changes first.

**Monitoring**
5. **Track energy sold every month.** It falls 4% to 11% in the simulation. A larger fall means customers are more price sensitive than assumed.
6. **One network-wide tariff with weekday and weekend schedules is enough.** There is no seasonal pattern to price, and regional and charger-type differences in demand are moderate and are kept in check by the parity rule.
7. **Review the schedule each year.** Re-run the demand model if sessions per station per day move away from about 13.9 or the weekday and weekend levels (15.0 and 11.1) change.

## Dashboard

Built in Power BI, three pages:
- **Demand and Current Pricing**: KPI cards, share of sessions by hour coloured by tier against the current price, demand index heatmap by region and hour, stations open against sessions per station over time, the seasonal index, and weekday against weekend demand
- **Recommended Pricing**: current and recommended price curve with a day-type slicer, the tier schedule table, a price lookup by region, charger type, day type and hour, and the demand model results
- **Revenue Uplift and Fairness**: baseline revenue, base uplift and uplift range cards, uplift by scenario, scenario table, average bill change by region, user type and charger type, and the fairness checks

See `dashboard/` for the `.pbix` file and page screenshots.

## Reproducing This Project

1. Download the raw dataset from the Kaggle link above.
2. Run the notebook in `notebooks/` from top to bottom in a fresh session. Set `DATA_PATH` to the location of the dataset. It writes the CSV files, `kpi_summary.json` and the `figures/` folder.
3. Open the `.pbix` in `dashboard/` and refresh the data sources if the CSV paths have changed.

## Tools Used

Python (pandas, NumPy, statsmodels, XGBoost, scikit-learn, Matplotlib, Seaborn) · Kaggle Notebooks · Power BI

## Limitations

- The dataset appears simulated. Demand per station is the same every year, with no seasonality and no visible response to price, so real-world patterns may differ.
- Price sensitivity is assumed, not measured. The revenue results are a range across three assumptions, and the simulation does not model customers moving to other hours or leaving the network.
- The demand model does not beat a seasonal average, and the demand index is driven mainly by hour of day.
- Revenue figures are in the dataset's price units. Energy costs, grid tariffs and other costs are not in the data, so a revenue uplift is not a profit uplift.
- Recommended prices are relative to the 2024 price level. The fairness limits (15%, 1.3 times, 3 percentage points) are chosen for this project, not taken from regulation.
- Region comparisons are over the whole three years. Wales has one station and Yorkshire & Humber two, so their patterns rest on few sites.
- Some sessions pre-date the recorded install dates, so stations count as open from their first session and chargers as active from the earlier of their install date and first session.
