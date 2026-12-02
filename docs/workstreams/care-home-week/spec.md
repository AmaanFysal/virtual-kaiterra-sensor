# Workstream spec: a care home week

**Goal:** a set of week-long scenarios, one per room, that `vks serve` can run together so that software reading the Kaiterra API sees a care home's week of air: some rooms with known problems, one without, and copies of the same week with the sensor misbehaving.

Source: discussion of 2026-12-02. The first user is RiskCrew (github.com/AmaanFysal/risk-crew-agents), which writes a weekly air quality risk report from this data and scores it against what the scenarios contain.
Status: **agreed 2026-12-02; built 2026-12-02**

## In scope

- New scenario files in `data/scenarios/` only. No change to the generator, the sensor model or the formats.
- Rooms, sizes and ceiling heights from the care home floorplan (`virtual-care-home/data/floorplan.json`). The Lounge is the residents' day room and dining room; there is no separate dining room.
- Meal times from the care home sim (`sim-engine/src/care.ts`, `lounge.ts`): residents go to the Lounge for lunch from 11:50, lunch is served 12:15 to 13:30, supper 17:30 to 18:45.
- One week: Mon 2026-11-02 00:00 to Mon 2026-11-09 00:00 UTC (the care home sim's t = 0), one sample a minute, jitter on.
- A test per scenario proving it makes its point, golden hashes re-recorded on purpose, the docs/04 scenario table, and committed validation reports.

## Scenarios

Healthy sensors, each with one planted air problem or none:

| Scenario | Room | Air in the week |
|---|---|---|
| `care-week-lounge` | Lounge | Door shut and window closed over lunch with six residents and two staff, so CO2 rises above 1,500 ppm every lunchtime. Toast at afternoon tea gives short PM2.5 spikes. A long fry-up on Thursday gives one large PM2.5 event |
| `care-week-room1` | Room 1 | Door shut overnight with the resident asleep: CO2 above 1,000 ppm for several hours every night |
| `care-week-room2` | Room 2 | The same routine with the door left ajar overnight: no problem. The control room |
| `care-week-ensuite1` | En-suite 1 | A morning shower with the fan off: humidity above 70%, back down within two hours |

The same weeks with a misbehaving sensor. Each is its healthy scenario with only `device` added. The generator seeds jitter with the scenario id, so the air follows the same routine with different jitter, not identical samples:

| Scenario | Based on | Sensor behaviour |
|---|---|---|
| `care-week-room2-offline` | `care-week-room2` | Network down for 20 hours mid-week. The device buffers its last hour; the rest of the outage is lost |
| `care-week-lounge-module-swap` | `care-week-lounge` | Power off for 15 minutes mid-week, then both modules replaced, with warm-up on: readings settle over the warm-up |
| `care-week-room1-outliers` | `care-week-room1` | Outliers on at the default rate (0.1% of readings): single readings far outside the envelope that are not in the air |

The fault versions use only existing, opt-in device settings, so rule 3 of the constitution holds: a healthy sensor never leaves its envelope, and every reading that does is flagged in the side channel. The flags do not reach the output formats (rule 4), so a client sees outliers and warm-up readings as ordinary values. That is the point of these scenarios.

## Acceptance

Measured on the true air (`generate`), except where the row says readings:

| Scenario | Done when |
|---|---|
| `care-week-lounge` | CO2 above 1,500 ppm for at least 10 minutes in every lunch window (11:50 to 14:30), every day of the week; below 1,500 ppm outside those windows. Thursday's cooking peak is the week's highest PM2.5, above 100 µg/m³ |
| `care-week-room1` | CO2 above 1,000 ppm for at least 3 hours every full night (Mon to Sat evenings, 21:30 to 07:00) |
| `care-week-room2` | CO2 never above 1,000 ppm; PM2.5 24-hour means below 15 µg/m³ |
| `care-week-ensuite1` | RH above 70% after every morning shower and below 60% within 2 hours of it ending |
| `care-week-room2-offline` | Readings: no readings for at least 18 hours of the outage; the hour before reconnection is backfilled |
| `care-week-lounge-module-swap` | Readings: warm-up readings flagged after the swap; `GET /devices/{id}` shows the new modules after it |
| `care-week-room1-outliers` | Readings: at least 5 flagged outliers outside the envelope in the week |
| All | Each fault version equals its healthy scenario apart from `device` (tested); `vks serve` serves all seven together; tests, typecheck and the report drift test pass |

## Out of scope

- Answer keys (which problems are where, and when). RiskCrew derives them from the scenario files, the generator's annotations and the side channel, so the generator stays a test tool and does not learn about planted problems (ADR-0006).
- A sensor that drifts into a false alarm. The constitution keeps healthy readings in their envelope, and changing that is not wanted for this.
- NDIR automatic baseline calibration. Its period (192 h by default) is longer than the week, so it would not act; `poorly-ventilated-weeks` already shows it.
- More rooms. Four rooms cover each kind of problem; more can be added later the same way.
