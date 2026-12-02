# Validation report: care-week-room1-outliers

Room 1's week (the care-week-room1 scenario with only the sensor changed) with outliers on: occasional single readings far outside the spec envelope that are not in the air.

- Scenario: `data/scenarios/care-week-room1-outliers.json`, room Room1, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-room1-outliers"
- Device: Room1 (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-room1-outliers"
- Spec profile: looser
- Condition effects on: outliers
- Module health at start: bay 0 100%, bay 1 100%
- Device log: nothing notable
- Undelivered at end: 0

## Summary

- **Healthy readings within the spec envelope: 100%** (70,490 of 70,490)
- Flagged readings: 70 of 70,560; backfilled after an outage: 0

## Accuracy by parameter

| Parameter | Readings | Missing | Healthy in spec | All in spec | Bias vs truth | MAE vs truth | RMSE vs truth | MAE vs reference | Worst healthy error / E | Lag (min) | Expected lag τ (min) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PM1 (µg/m³) | 10,080 | 0 | 100% | 99.9% | 0.9 | 1.0 | 1.0 | 1.0 | 0.68 | – | 0.1 |
| PM2.5 (µg/m³) | 10,080 | 0 | 100% | 99.9% | 1.0 | 1.0 | 1.1 | 1.0 | 0.71 | – | 0.1 |
| PM10 (µg/m³) | 10,080 | 0 | 100% | 99.9% | -0.7 | 0.7 | 0.8 | 0.7 | 0.60 | – | 0.1 |
| CO2 (ppm) | 10,080 | 0 | 100% | 100.0% | -16.9 | 17.0 | 18.4 | 16.9 | 0.54 | 2 | 0.9 |
| TVOC (ppb) | 10,080 | 0 | 100% | 99.9% | -0.21 | 0.62 | 0.99 | 0.62 | 0.29 | – | 0.4 |
| Temperature (°C) | 10,080 | 0 | 100% | 99.9% | -0.138 | 0.139 | 0.142 | 0.139 | 0.72 | – | 4.3 |
| Relative humidity (%) | 10,080 | 0 | 100% | 99.9% | 1.067 | 1.076 | 1.139 | 1.075 | 0.61 | 4 | 2.2 |

## Flags and condition effects

### outlier

An occasional reading outside the spec envelope (outlier switch on).

- Parameters: Relative humidity (%), Temperature (°C), CO2 (ppm), PM1 (µg/m³), PM10 (µg/m³), TVOC (ppb), PM2.5 (µg/m³)
- 70 readings in 70 periods; largest excess beyond the envelope: 61.18
  - Relative humidity (%): 2026-11-02 02:17Z to 2026-11-02 02:18Z (1 readings, mean excess 2.97)
  - Temperature (°C): 2026-11-02 04:23Z to 2026-11-02 04:24Z (1 readings, mean excess 0.15)
  - CO2 (ppm): 2026-11-02 04:48Z to 2026-11-02 04:49Z (1 readings, mean excess 15.37)
  - PM1 (µg/m³): 2026-11-02 05:01Z to 2026-11-02 05:02Z (1 readings, mean excess 0.00)
  - PM10 (µg/m³): 2026-11-02 06:00Z to 2026-11-02 06:01Z (1 readings, mean excess 1.48)
  - Temperature (°C): 2026-11-02 07:01Z to 2026-11-02 07:02Z (1 readings, mean excess 0.04)
  - PM1 (µg/m³): 2026-11-02 07:49Z to 2026-11-02 07:50Z (1 readings, mean excess 0.00)
  - PM1 (µg/m³): 2026-11-02 09:02Z to 2026-11-02 09:03Z (1 readings, mean excess 1.38)
  - …and 62 more periods

## Scenario timeline

- 2026-11-02 00:00Z to 2026-11-02 02:00Z: door closed
- 2026-11-02 02:05Z to 2026-11-02 07:00Z: door closed
- 2026-11-02 21:30Z to 2026-11-03 02:00Z: door closed
- 2026-11-03 02:05Z to 2026-11-03 07:00Z: door closed
- 2026-11-03 21:30Z to 2026-11-04 02:00Z: door closed
- 2026-11-04 02:05Z to 2026-11-04 07:00Z: door closed
- 2026-11-04 21:30Z to 2026-11-05 02:00Z: door closed
- 2026-11-05 02:05Z to 2026-11-05 07:00Z: door closed
- 2026-11-05 21:30Z to 2026-11-06 02:00Z: door closed
- 2026-11-06 02:05Z to 2026-11-06 07:00Z: door closed
- 2026-11-06 21:30Z to 2026-11-07 02:00Z: door closed
- 2026-11-07 02:05Z to 2026-11-07 07:00Z: door closed
- 2026-11-07 21:30Z to 2026-11-08 02:00Z: door closed
- 2026-11-08 02:05Z to 2026-11-08 07:00Z: door closed
- 2026-11-08 21:30Z to 2026-11-09 00:00Z: door closed
- 71 occupancy and other instantaneous events (the HTML report, from `pnpm vks report`, shows them in each chart's event strip)

## Method

The scenario's true air runs through the virtual Sensedge Mini with the device settings above. **Reference** is the interval mean of the lagged true value: the target of the accuracy spec, so response time is not counted as inaccuracy. **Truth** is the interval mean without lag. **E** is the spec envelope at the reference. A reading is **healthy** when no flag excuses it; healthy readings must be within E (docs/08). **Lag** is the shift of the truth, in whole minutes up to 30, that best matches the readings; it is left blank when the truth barely moves. **Expected lag τ** is T90/ln 10 from the spec table (docs/02).
