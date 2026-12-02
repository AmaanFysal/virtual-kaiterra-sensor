# Validation report: care-week-room1

A week in Room 1: morning care, the day in the Lounge, back from 19:30, and the door shut overnight with the resident asleep, so CO2 stays above 1,000 ppm for hours every night.

- Scenario: `data/scenarios/care-week-room1.json`, room Room1, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-room1"
- Device: Room1 (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-room1"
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
| PM1 (µg/m³) | 10,080 | 0 | 100% | 100% | 0.8 | 0.8 | 0.9 | 0.8 | 0.65 | – | 0.1 |
| PM2.5 (µg/m³) | 10,080 | 0 | 100% | 100% | 0.7 | 0.7 | 0.8 | 0.7 | 0.60 | – | 0.1 |
| PM10 (µg/m³) | 10,080 | 0 | 100% | 100% | -1.2 | 1.2 | 1.2 | 1.2 | 0.76 | – | 0.1 |
| CO2 (ppm) | 10,080 | 0 | 100% | 100% | -19.9 | 19.9 | 21.2 | 19.8 | 0.59 | 3 | 0.9 |
| TVOC (ppb) | 10,080 | 0 | 100% | 100% | 0.67 | 0.80 | 0.97 | 0.80 | 0.36 | – | 0.4 |
| Temperature (°C) | 10,080 | 0 | 100% | 100% | -0.016 | 0.027 | 0.033 | 0.027 | 0.31 | – | 4.3 |
| Relative humidity (%) | 10,080 | 0 | 100% | 100% | -0.847 | 0.847 | 0.901 | 0.846 | 0.53 | 5 | 2.2 |

## Flags and condition effects

No reading was flagged: every reading is covered by the spec envelope.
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
