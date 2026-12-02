# Validation report: care-week-room2-offline

Room 2's week (the care-week-room2 scenario with only the sensor changed) with the sensor's network down for 20 hours from Thursday 06:00. It keeps its last hour of readings and sends them on reconnection; the rest is lost.

- Scenario: `data/scenarios/care-week-room2-offline.json`, room Room2, 2026-11-02 00:01Z to 2026-11-09 00:00Z, generator seed "care-week-room2-offline"
- Device: Room2 (5e200000-0000-4000-8000-000000000001), pm-tvoc-co2, seed "care-week-room2-offline"
- Spec profile: looser
- Condition effects on: none (healthy default)
- Module health at start: bay 0 100%, bay 1 100%
- Device log: offline 1, buffer-overflow 1140, online 1
- Undelivered at end: 0

## Summary

- **Healthy readings within the spec envelope: 100%** (62,580 of 62,580)
- Flagged readings: 0 of 62,580; backfilled after an outage: 420

## Accuracy by parameter

| Parameter | Readings | Missing | Healthy in spec | All in spec | Bias vs truth | MAE vs truth | RMSE vs truth | MAE vs reference | Worst healthy error / E | Lag (min) | Expected lag τ (min) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PM1 (µg/m³) | 8,940 | 1,140 | 100% | 100% | 0.1 | 0.3 | 0.4 | 0.3 | 0.40 | – | 0.1 |
| PM2.5 (µg/m³) | 8,940 | 1,140 | 100% | 100% | 0.6 | 0.6 | 0.7 | 0.6 | 0.58 | – | 0.1 |
| PM10 (µg/m³) | 8,940 | 1,140 | 100% | 100% | 0.8 | 0.8 | 0.9 | 0.8 | 0.65 | – | 0.1 |
| CO2 (ppm) | 8,940 | 1,140 | 100% | 100% | 21.9 | 21.9 | 22.6 | 21.9 | 0.65 | 0 | 0.9 |
| TVOC (ppb) | 8,940 | 1,140 | 100% | 100% | 0.42 | 0.65 | 0.80 | 0.65 | 0.32 | – | 0.4 |
| Temperature (°C) | 8,940 | 1,140 | 100% | 100% | 0.130 | 0.130 | 0.133 | 0.130 | 0.69 | – | 4.3 |
| Relative humidity (%) | 8,940 | 1,140 | 100% | 100% | -0.790 | 0.791 | 0.848 | 0.793 | 0.52 | – | 2.2 |

## Flags and condition effects

No reading was flagged: every reading is covered by the spec envelope.
## Scenario timeline

- 2026-11-05 06:00Z to 2026-11-06 02:00Z: offline
- 71 occupancy and other instantaneous events (the HTML report, from `pnpm vks report`, shows them in each chart's event strip)

## Method

The scenario's true air runs through the virtual Sensedge Mini with the device settings above. **Reference** is the interval mean of the lagged true value: the target of the accuracy spec, so response time is not counted as inaccuracy. **Truth** is the interval mean without lag. **E** is the spec envelope at the reference. A reading is **healthy** when no flag excuses it; healthy readings must be within E (docs/08). **Lag** is the shift of the truth, in whole minutes up to 30, that best matches the readings; it is left blank when the truth barely moves. **Expected lag τ** is T90/ln 10 from the spec table (docs/02).
