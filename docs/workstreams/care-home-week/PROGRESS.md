# Progress: a care home week

> Updated at the end of every session (see the `pre-pr` skill).

## Status

W1 to W5 built on branch `care-home-week` (2026-12-02). 252 tests pass; typecheck clean. Not yet pushed or merged.

## Done

- **Spec and plan** agreed 2026-12-02.
- **W1 healthy weeks:** `care-week-lounge` (lunchtime CO2 above 1,500 ppm every day, 21 to 55 minutes over six seeds; Thursday fry-up the week's PM2.5 peak), `care-week-room1` (CO2 above 1,000 ppm for 3 to 7.7 hours a night over six seeds), `care-week-room2` (CO2 under 750 ppm), `care-week-ensuite1` (shower saturates the air; under 50% within two hours).
- **W2 fault weeks:** `care-week-room2-offline` (19 h of CO2 missing, the last 60 minutes backfilled), `care-week-lounge-module-swap` (warm-up flagged after the power cut and each swap; new modules in `GET /devices/{id}`), `care-week-room1-outliers` (flagged outliers outside the envelope).
- **W3:** golden hashes added for the new scenarios (existing ones unchanged); reports regenerated: every healthy reading in spec in all seven.
- **W4:** `vks serve` with all seven: every device answers `/history` for the week (the offline Room 2 has 150 of 168 hours).
- **W5:** docs/04 scenario table, docs/06 serve example, docs/08 test description.

## In progress

Nothing.

## Next

- Push the branch and open a PR into main.

## Blockers

None.

## Session log

| Date | Session | Outcome |
|---|---|---|
| 2026-12-02 | Build | Seven scenarios, tests, golden hashes, reports and docs. Found that the generator seeds jitter with the scenario id, so a fault version cannot share its healthy scenario's exact air without a generator change; the spec now says the scenarios differ only in `device`. 252 tests pass |
| 2026-12-02 | Design | Seven week-long scenarios agreed (four rooms, three sensor-fault versions); answer keys stay in RiskCrew; a draft Lounge week confirms lunchtime CO2 above 1,500 ppm is reachable |
