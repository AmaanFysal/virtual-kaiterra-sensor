# Validation report: care-week-room2

A week in Room 2 with the same routine as Room 1 but the door left ajar overnight: CO2 stays below 1,000 ppm. The control room.

- Scenario: `data/scenarios/care-week-room2.json`, room Room2, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-room2"
- Device: Room2 (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-room2"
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
| PM1 (µg/m³) | 10,080 | 0 | 100% | 100% | -0.9 | 0.9 | 1.0 | 0.9 | 0.67 | – | 0.1 |
| PM2.5 (µg/m³) | 10,080 | 0 | 100% | 100% | 1.2 | 1.2 | 1.3 | 1.2 | 0.77 | – | 0.1 |
| PM10 (µg/m³) | 10,080 | 0 | 100% | 100% | -1.2 | 1.2 | 1.2 | 1.2 | 0.76 | – | 0.1 |
| CO2 (ppm) | 10,080 | 0 | 100% | 100% | -15.7 | 15.7 | 16.7 | 15.7 | 0.54 | 1 | 0.9 |
| TVOC (ppb) | 10,080 | 0 | 100% | 100% | 0.32 | 0.61 | 0.76 | 0.61 | 0.30 | – | 0.4 |
| Temperature (°C) | 10,080 | 0 | 100% | 100% | 0.005 | 0.024 | 0.030 | 0.024 | 0.28 | – | 4.3 |
| Relative humidity (%) | 10,080 | 0 | 100% | 100% | -1.320 | 1.320 | 1.355 | 1.321 | 0.69 | 0 | 2.2 |

## Flags and condition effects

No reading was flagged: every reading is covered by the spec envelope.
## Scenario timeline

- 71 occupancy and other instantaneous events (the HTML report, from `pnpm vks report`, shows them in each chart's event strip)

## Method

The scenario's true air runs through the virtual Sensedge Mini with the device settings above. **Reference** is the interval mean of the lagged true value: the target of the accuracy spec, so response time is not counted as inaccuracy. **Truth** is the interval mean without lag. **E** is the spec envelope at the reference. A reading is **healthy** when no flag excuses it; healthy readings must be within E (docs/08). **Lag** is the shift of the truth, in whole minutes up to 30, that best matches the readings; it is left blank when the truth barely moves. **Expected lag τ** is T90/ln 10 from the spec table (docs/02).
