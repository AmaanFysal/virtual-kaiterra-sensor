# Validation report: care-week-lounge

A week in the Lounge, which is also the dining room: residents from 09:30, lunch (with a relative helping) behind a shut door so CO2 passes 1,500 ppm every day, toast at afternoon tea, supper, empty from 21:00; a long fry-up at the servery on Thursday lunchtime.

- Scenario: `data/scenarios/care-week-lounge.json`, room Lounge, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-lounge"
- Device: Lounge (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-lounge"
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
| PM1 (µg/m³) | 10,080 | 0 | 100% | 100% | -1.3 | 1.3 | 1.9 | 1.3 | 0.78 | 0 | 0.1 |
| PM2.5 (µg/m³) | 10,080 | 0 | 100% | 100% | 0.3 | 0.4 | 0.7 | 0.4 | 0.47 | 0 | 0.1 |
| PM10 (µg/m³) | 10,080 | 0 | 100% | 100% | 0.2 | 0.4 | 0.6 | 0.4 | 0.42 | 0 | 0.1 |
| CO2 (ppm) | 10,080 | 0 | 100% | 100% | -9.2 | 9.8 | 11.7 | 9.4 | 0.41 | 1 | 0.9 |
| TVOC (ppb) | 10,080 | 0 | 100% | 100% | 0.21 | 0.59 | 0.73 | 0.59 | 0.29 | – | 0.4 |
| Temperature (°C) | 10,080 | 0 | 100% | 100% | -0.101 | 0.101 | 0.108 | 0.101 | 0.60 | 6 | 4.3 |
| Relative humidity (%) | 10,080 | 0 | 100% | 100% | -0.147 | 0.297 | 0.374 | 0.269 | 0.30 | 2 | 2.2 |

## Flags and condition effects

No reading was flagged: every reading is covered by the spec envelope.
## Scenario timeline

- 2026-11-02 11:50Z to 2026-11-02 13:30Z: door closed
- 2026-11-02 15:00Z to 2026-11-02 15:10Z: cooking
- 2026-11-03 11:50Z to 2026-11-03 13:30Z: door closed
- 2026-11-03 15:00Z to 2026-11-03 15:10Z: cooking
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
- 98 occupancy and other instantaneous events (the HTML report, from `pnpm vks report`, shows them in each chart's event strip)

## Method

The scenario's true air runs through the virtual Sensedge Mini with the device settings above. **Reference** is the interval mean of the lagged true value: the target of the accuracy spec, so response time is not counted as inaccuracy. **Truth** is the interval mean without lag. **E** is the spec envelope at the reference. A reading is **healthy** when no flag excuses it; healthy readings must be within E (docs/08). **Lag** is the shift of the truth, in whole minutes up to 30, that best matches the readings; it is left blank when the truth barely moves. **Expected lag τ** is T90/ln 10 from the spec table (docs/02).
