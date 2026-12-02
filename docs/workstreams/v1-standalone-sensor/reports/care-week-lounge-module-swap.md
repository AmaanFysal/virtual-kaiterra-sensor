# Validation report: care-week-lounge-module-swap

The Lounge's week (the care-week-lounge scenario with only the sensor changed) with the sensor losing power for 15 minutes on Wednesday at 10:00 and both modules replaced that afternoon (warm-up on): readings settle over each warm-up.

- Scenario: `data/scenarios/care-week-lounge-module-swap.json`, room Lounge, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-lounge-module-swap"
- Device: Lounge (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-lounge-module-swap"
- Spec profile: looser
- Condition effects on: warmUp
- Module health at start: bay 0 6%, bay 1 9%
- Device log: power-off 1, power-on 1, no-input 7, module-replaced 2
- Undelivered at end: 0

## Summary

- **Healthy readings within the spec envelope: 100%** (70,292 of 70,292)
- Flagged readings: 163 of 70,455; backfilled after an outage: 0

## Accuracy by parameter

| Parameter | Readings | Missing | Healthy in spec | All in spec | Bias vs truth | MAE vs truth | RMSE vs truth | MAE vs reference | Worst healthy error / E | Lag (min) | Expected lag τ (min) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PM1 (µg/m³) | 10,065 | 15 | 100% | 100.0% | 1.3 | 1.3 | 1.8 | 1.3 | 0.84 | 0 | 0.1 |
| PM2.5 (µg/m³) | 10,065 | 15 | 100% | 100.0% | 1.2 | 1.2 | 1.7 | 1.2 | 0.71 | 0 | 0.1 |
| PM10 (µg/m³) | 10,065 | 15 | 100% | 100.0% | 0.6 | 1.1 | 2.0 | 1.1 | 0.75 | 0 | 0.1 |
| CO2 (ppm) | 10,065 | 15 | 100% | 100.0% | -19.7 | 19.7 | 21.2 | 19.7 | 0.60 | 1 | 0.9 |
| TVOC (ppb) | 10,065 | 15 | 100% | 99.8% | 0.76 | 1.31 | 1.58 | 1.31 | 0.49 | – | 0.4 |
| Temperature (°C) | 10,065 | 15 | 100% | 100.0% | 0.061 | 0.063 | 0.071 | 0.061 | 0.46 | 4 | 4.3 |
| Relative humidity (%) | 10,065 | 15 | 100% | 100.0% | 0.805 | 0.807 | 0.876 | 0.802 | 0.52 | 3 | 2.2 |

## Flags and condition effects

### warm-up

The sensor is settling after power-on or a module swap.

- Parameters: PM1 (µg/m³), PM2.5 (µg/m³), PM10 (µg/m³), CO2 (ppm), TVOC (ppb), Temperature (°C), Relative humidity (%)
- 163 readings in 11 periods; largest excess beyond the envelope: 10.46
  - PM1 (µg/m³): 2026-11-04 10:15Z to 2026-11-04 10:16Z (1 readings, mean excess 0.00)
  - PM2.5 (µg/m³): 2026-11-04 10:15Z to 2026-11-04 10:16Z (1 readings, mean excess 0.00)
  - PM10 (µg/m³): 2026-11-04 10:15Z to 2026-11-04 10:16Z (1 readings, mean excess 0.00)
  - CO2 (ppm): 2026-11-04 10:15Z to 2026-11-04 10:18Z (3 readings, mean excess 3.49)
  - TVOC (ppb): 2026-11-04 10:15Z to 2026-11-04 11:15Z (60 readings, mean excess 0.15)
  - Temperature (°C): 2026-11-04 10:15Z to 2026-11-04 10:30Z (15 readings, mean excess 0.01)
  - Relative humidity (%): 2026-11-04 10:15Z to 2026-11-04 10:30Z (15 readings, mean excess 0.01)
  - PM1 (µg/m³): 2026-11-04 13:59Z to 2026-11-04 14:01Z (2 readings, mean excess 0.48)
  - …and 3 more periods

## Scenario timeline

- 2026-11-02 11:50Z to 2026-11-02 13:30Z: door closed
- 2026-11-02 15:00Z to 2026-11-02 15:10Z: cooking
- 2026-11-03 11:50Z to 2026-11-03 13:30Z: door closed
- 2026-11-03 15:00Z to 2026-11-03 15:10Z: cooking
- 2026-11-04 10:00Z to 2026-11-04 10:15Z: power off
- 2026-11-04 11:50Z to 2026-11-04 13:30Z: door closed
- 2026-11-04 15:00Z to 2026-11-04 15:10Z: cooking
- 2026-11-05 11:50Z to 2026-11-05 13:30Z: door closed
- 2026-11-05 12:00Z to 2026-11-05 12:30Z: cooking
- 2026-11-05 15:00Z to 2026-11-05 15:10Z: cooking
- 2026-11-06 11:50Z to 2026-11-06 13:30Z: door closed
- 2026-11-06 15:00Z to 2026-11-06 15:10Z: cooking
- 2026-11-07 11:50Z to 2026-11-07 13:30Z: door closed
- 2026-11-07 15:00Z to 2026-11-07 15:10Z: cooking
- 2026-11-08 11:50Z to 2026-11-08 13:30Z: door closed
- 2026-11-08 15:00Z to 2026-11-08 15:10Z: cooking
- 100 occupancy and other instantaneous events (the HTML report, from `pnpm vks report`, shows them in each chart's event strip)

## Method

The scenario's true air runs through the virtual Sensedge Mini with the device settings above. **Reference** is the interval mean of the lagged true value: the target of the accuracy spec, so response time is not counted as inaccuracy. **Truth** is the interval mean without lag. **E** is the spec envelope at the reference. A reading is **healthy** when no flag excuses it; healthy readings must be within E (docs/08). **Lag** is the shift of the truth, in whole minutes up to 30, that best matches the readings; it is left blank when the truth barely moves. **Expected lag τ** is T90/ln 10 from the spec table (docs/02).
