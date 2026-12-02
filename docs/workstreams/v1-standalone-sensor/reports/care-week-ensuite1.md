# Validation report: care-week-ensuite1

A week in the Room 1 en-suite: an assisted shower every morning with the door shut and the fan off, so humidity passes 70%, then the fan and the open door dry it within two hours.

- Scenario: `data/scenarios/care-week-ensuite1.json`, room Ensuite1, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-ensuite1"
- Device: Ensuite1 (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-ensuite1"
- Spec profile: looser
- Condition effects on: none (healthy default)
- Module health at start: bay 0 100%, bay 1 100%
- Device log: nothing notable
- Undelivered at end: 0

## Summary

- **Healthy readings within the spec envelope: 100%** (70,560 of 70,560)
- Flagged readings: 0 of 70,560; backfilled after an outage: 0

## Accuracy by parameter

| Parameter | Readings | Missing | Healthy in spec | All in spec | Bias vs truth | MAE vs truth | RMSE vs truth | MAE vs reference | Worst healthy error / E | Lag (min) | Expected lag τ (min) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PM1 (µg/m³) | 10,080 | 0 | 100% | 100% | 0.4 | 0.4 | 0.5 | 0.4 | 0.50 | – | 0.1 |
| PM2.5 (µg/m³) | 10,080 | 0 | 100% | 100% | -0.9 | 0.9 | 0.9 | 0.9 | 0.65 | – | 0.1 |
| PM10 (µg/m³) | 10,080 | 0 | 100% | 100% | -0.7 | 0.7 | 0.8 | 0.7 | 0.61 | 0 | 0.1 |
| CO2 (ppm) | 10,080 | 0 | 100% | 100% | -1.4 | 5.6 | 11.2 | 4.3 | 0.28 | 1 | 0.9 |
| TVOC (ppb) | 10,080 | 0 | 100% | 100% | -2.98 | 2.98 | 3.06 | 2.98 | 0.68 | – | 0.4 |
| Temperature (°C) | 10,080 | 0 | 100% | 100% | -0.077 | 0.077 | 0.083 | 0.077 | 0.52 | – | 4.3 |
| Relative humidity (%) | 10,080 | 0 | 100% | 100% | -1.414 | 1.553 | 2.118 | 1.417 | 0.73 | 2 | 2.2 |

## Flags and condition effects

No reading was flagged: every reading is covered by the spec envelope.
## Scenario timeline

- 2026-11-02 07:10Z to 2026-11-02 08:10Z: door closed
- 2026-11-02 07:15Z to 2026-11-02 07:27Z: shower
- 2026-11-02 07:35Z to 2026-11-02 08:05Z: extract fan on
- 2026-11-03 07:10Z to 2026-11-03 08:10Z: door closed
- 2026-11-03 07:15Z to 2026-11-03 07:27Z: shower
- 2026-11-03 07:35Z to 2026-11-03 08:05Z: extract fan on
- 2026-11-04 07:10Z to 2026-11-04 08:10Z: door closed
- 2026-11-04 07:15Z to 2026-11-04 07:27Z: shower
- 2026-11-04 07:35Z to 2026-11-04 08:05Z: extract fan on
- 2026-11-05 07:10Z to 2026-11-05 08:10Z: door closed
- 2026-11-05 07:15Z to 2026-11-05 07:27Z: shower
- 2026-11-05 07:35Z to 2026-11-05 08:05Z: extract fan on
- 2026-11-06 07:10Z to 2026-11-06 08:10Z: door closed
- 2026-11-06 07:15Z to 2026-11-06 07:27Z: shower
- 2026-11-06 07:35Z to 2026-11-06 08:05Z: extract fan on
- 2026-11-07 07:10Z to 2026-11-07 08:10Z: door closed
- 2026-11-07 07:15Z to 2026-11-07 07:27Z: shower
- 2026-11-07 07:35Z to 2026-11-07 08:05Z: extract fan on
- 2026-11-08 07:10Z to 2026-11-08 08:10Z: door closed
- 2026-11-08 07:15Z to 2026-11-08 07:27Z: shower
- 2026-11-08 07:35Z to 2026-11-08 08:05Z: extract fan on
- 28 occupancy and other instantaneous events (the HTML report, from `pnpm vks report`, shows them in each chart's event strip)

## Method

The scenario's true air runs through the virtual Sensedge Mini with the device settings above. **Reference** is the interval mean of the lagged true value: the target of the accuracy spec, so response time is not counted as inaccuracy. **Truth** is the interval mean without lag. **E** is the spec envelope at the reference. A reading is **healthy** when no flag excuses it; healthy readings must be within E (docs/08). **Lag** is the shift of the truth, in whole minutes up to 30, that best matches the readings; it is left blank when the truth barely moves. **Expected lag τ** is T90/ln 10 from the spec table (docs/02).
