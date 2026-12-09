# Competitive Analysis & Journey Map (Module 2) · v0.3: the coordinator's compliance step

> **v0.3. Previous version: [competitive-and-journey-v0.2.md](./competitive-and-journey-v0.2.md).** v0.2 followed a pre-departure vehicle check that rested on v0.2-A1, with no interview behind it. v0.3 follows the dispatch coordinator through the daily workflow in Snapshot 2, zooming in on the compliance step (pivoted 8 Dec 2026 from the driver's stop close-out; see [PLAN.md](../PLAN.md), section 0).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set.

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** The dispatch coordinator who logs compliance checks every day. 77% of coordinators use the Compliance Checklist daily (data: Snapshot 1). Their NPS fell from +18 to −12 in two years (data: Snapshot 3).
- **Goal, what is this user ultimately trying to achieve?:** Get through the daily dispatch workflow inside RouteLogic, with compliance logged once and correctly, and get back to running the fleet.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Logging compliance takes 14.6 min against a 3-min benchmark, only 48% of coordinators get that far in the app, and they rate it 2.2 out of 5 (data: Snapshots 2–3). No interview or bug report describes it, so there's no quote (data: evidence.md).
- **External tools, the outside platforms or tools the user is forced to use:** Not in the data. 52% of coordinators don't reach the compliance step in the app (data: Snapshot 2), and the data doesn't say whether they log it elsewhere or skip it. That's the first question for the baseline interviews. Until then, the status quo to beat is the current in-app form, at 14.6 min (data: Snapshot 2). The external competitor is the leaner rival an enterprise account is evaluating (data: UXR-04).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** (today, in the app; time against the course benchmark, and the share of coordinators who reach the step, data: Snapshot 2)
  1. Opens RouteLogic and loads today's fleet view: 1.5 min vs 1.0, 94% reach.
  2. Assigns routes via the optimizer: 8.2 min vs 4.0, 71% reach.
  3. **Logs compliance checks: 14.6 min vs 3.0, 48% reach.** What the checklist contains isn't in the data.
  4. Completes the shift handoff: 11.3 min vs 4.5, 31% reach.
  5. Files the daily report: 9.7 min vs 3.0, 18% reach.
- **Core frustration, the exact moment the process feels most "broken":** Step 3. It's the largest time gap in the coordinator's day, +11.6 min or nearly 5× the benchmark, and it ties for the largest drop in reach, 71% → 48% (data: Snapshot 2). It's also the lowest-rated cluster that coordinators use daily, 2.2 out of 5 (data: Snapshots 1, 3). The course calls it "the primary driver" of the 31 min a day lost to workarounds (data: Snapshot 2 caption; the data doesn't break the 31 min down by step).
- **The evidence, a specific quote or behavior from the research that proves this:** There's no quote: no interview or bug report mentions compliance (data: evidence.md). The evidence is behaviour: 14.6 min against a 3.0-min benchmark and 48% reach (data: Snapshot 2), daily use by 77% of coordinators and 64% of drivers (data: Snapshot 1), and a CSAT of 2.2 for coordinators and 2.8 for drivers (data: Snapshot 3). The course ranks what users do above what they say (data: Class 1 notes).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://axvio.github.io/pm-final-project/02-discovery/future-state-journey.html

## Future-state journey (summary of the map)

One compliance check, with B1 One-Click Compliance Checklist (data: B1). Each stage is Action → Benefit.

1. **Open today's check:** items open with their last answers filled in → the coordinator doesn't start from a blank form.
2. **One tap for "no change":** unchanged items are confirmed in one tap → only the exceptions are left.
3. **Edit and flag what changed:** the coordinator edits changed items and flags issues → checks get faster without getting worse.
4. **Submit and get back to dispatch:** the check is logged in the app → time back for the shift handoff, and complete records for managers.

## Our edge over the status quo

1. **Half the time:** ≤7.3 min per check (target) against 14.6 min today (data: Snapshot 2).
2. **Attention on the exceptions:** unchanged items take one tap, so the coordinator's time goes on what changed. The share of checks with at least one issue flagged must not fall below the baseline (guardrail, target).
3. **Complete records, in the app:** in-app reach ≥65% (target) against 48% today (data: Snapshot 2), so managers keep the compliance depth they rate 3.9 (data: Snapshot 3).

**Open (fact):** the data never says what the checklist contains, or how many items carry over from one check to the next. If few carry over, B1 can't halve the time, and we re-scope before building.
