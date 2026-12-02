# Plan: a care home week

> Written after the discussion of 2026-12-02. One branch, `care-home-week`, one PR into main.

## Approach

Write each room's week as a scenario with `daily` events for the routine and `timeline` events for one-offs (Thursday's cooking, the faults). Tune ventilation until the acceptance rows hold, with margin. A draft Lounge week with a base of 0.4 air changes an hour and the door shut from 11:50 already crosses 1,500 ppm every lunch (13 to 40 minutes a day) and stays below 900 ppm outside lunch.

A fault scenario copies its healthy scenario's room, outdoor, initial, timeline, daily and jitter settings exactly, and adds only `device`. A test checks the true air matches, so the fault is the only difference.

## Tasks

| # | Task | Docs affected | Done when |
|---|------|---------------|-----------|
| W1 | **Healthy weeks:** `care-week-lounge`, `-room1`, `-room2`, `-ensuite1` | 04 | Acceptance tests for the four pass |
| W2 | **Fault weeks:** `care-week-room2-offline`, `-lounge-module-swap`, `-room1-outliers` | 04 | Acceptance tests pass; same-air test passes |
| W3 | **Golden hashes and reports:** re-record on purpose; `pnpm vks report --all` | 08 reports | Drift test green; reports committed |
| W4 | **Serve check:** `vks serve` with all seven scenarios; read each device's history | 06 (example) | All seven devices answer `/history` for the week |
| W5 | **Wrap-up:** PROGRESS, CLAUDE.md current work, `pre-pr` skill | CLAUDE.md | `pre-pr` passes |

## Risks

- Jitter changes source strengths by seed (±10% people, ±20% events), so a margin that holds for one seed may not hold for another. Tests use the scenario's default seed; the margins above leave room.
- A week at 5 s steps is about 121,000 steps per room. If the report run gets slow, keep it to Markdown and statistics as now.
- Seven more committed reports add to the repo; they follow the existing pattern.
