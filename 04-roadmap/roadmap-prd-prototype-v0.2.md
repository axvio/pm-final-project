# Feature Roadmap, Module 4 · RouteLogic Velocity · v2: pre-departure check

> **v2. Previous version: [roadmap-prd-prototype-v0.1.md](./roadmap-prd-prototype-v0.1.md).** B1 is reframed from proof-of-delivery compliance to a **mobile pre-departure vehicle check**, and the other features are re-scored against the v2 anchors. Interactive version: [velocity-roadmap-v0.2.html](./velocity-roadmap-v0.2.html).
>
> **Labelling rule:** **(data: source)** = input data, **(target)** / **(assumption)** = ours. Effort scores are PM estimates without engineering input.

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A dispatch coordinator who must know each vehicle's condition before releasing it, working with drivers who do the pre-departure walk-around. The goal is to release every vehicle in a known, safe state without reconstructing its history.
- **Primary metric:** Average compliance-check time per coordinator falls from 14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%), against a 3.0 min benchmark (data: Snapshot 2). Supporting signal: in-app compliance reach rises from 48% (data: Snapshot 2) to ≥65% (target).
- **Moment of misery:** No one holds the vehicle's last known state. Drivers check on paper or from memory and only send a photo or chat message when something is wrong, so the coordinator digs through paper, chat and the app before signing off (assumption A1; no interview mentions vehicle checks).
- **Guardrails:**
  1. The dispatch team's Core Dispatch CSAT stays ≥4.0 (target; current 4.1, data: Snapshot 3).
  2. Driver pre-departure check time stays ≤2 min median (target), so effort doesn't just shift to drivers.

## Scoring
**Quadrant rule (applied consistently):** Value ≥4 and Effort ≤2 = Quick Win; Value ≥4 and Effort ≥3 = Major Project; Value ≤3 and Effort ≤2 = Fill-In; Value ≤3 and Effort ≥3 = Time Sinker.

| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 Mobile Pre-Departure Check (reframed One-Click Compliance Checklist) | 5 | 4 | Major Project | Now | The initiative itself. Carried-over vehicle state, one-tap "no change", a van damage map and a dispatcher overview directly target 14.6 → ≤7.3 min. Effort rose from 3 to 4 because it now spans the mobile driver flow plus the dispatcher view. |
| B2 Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Later | The report gap is real (+6.7 min, 18% reach, CSAT 1.3, data: Snapshots 2–3), but it's outside the primary metric and costly. Report reach may rise on its own as earlier steps speed up. |
| B3 Shift Handoff Wizard | 3 | 3 | Time Sinker | Next | Second-largest gap (+6.8 min, 31% reach, data: Snapshot 2). Borderline: carried-over vehicle state from B1 makes it cheaper and more valuable after the pilot. |
| B4 Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | Next | Extends B1's dispatcher overview to coordinators in the yard. Too big for the pilot, so build it once B1 shows which exceptions matter. Watch the Core Dispatch CSAT guardrail. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Cut | Coordinators drop off because steps are slow, not because they're lost. B1's checklist already shows its own progress. |
| B6 Driver Alert Notifications | 2 | 2 | Fill-In | Later | Not needed for the check: a driver whose safety item fails already sees "Blocked: do not depart" on screen, and dispatch sees it in the overview (M5). The only interview behind it (data: UXR-02) is about route-change alerts, which is sync and out of scope. It doesn't move coordinator time or driver check time. |
| B7 Contextual AI ETA Display | 1 | 2 | Fill-In | Cut | Unrelated to vehicle checks, with 11% driver adoption (data: Snapshot 1), and it clutters the screen the guardrail protects. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | A Sales request. Reporting already rates 4.5 with managers (data: Snapshot 3). |
| B9 Compliance Audit Trail Export | 3 | 2 | Fill-In | Later | Value up from 2: B1 creates a per-vehicle check history worth exporting for regulatory audits. It still doesn't cut coordinator time, so it waits until the pilot proves the data. |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Cut | Teaches a flow that B1 replaces, and no interview supports it for coordinators. |

## Roadmap
### NOW, Pilot (2-week baseline + 3 weeks, dispatch clusters covering 10% of drivers)
- **B1 Mobile Pre-Departure Check:** carried-over vehicle state, one-tap "no change", a van damage map and a dispatcher overview. It targets 14.6 → ≤7.3 min.
- **Before launch:** about 5 driver and coordinator interviews plus depot observation to validate assumption A1. If the checklist turns out not to be a vehicle check, re-scope before building.

### NEXT, GA Release (weeks 6–9)
- **B4 Mobile-First Coordinator Dashboard:** brings the dispatcher overview to coordinators in the yard once B1 shows which exceptions matter.
- **B3 Shift Handoff Wizard:** reuses B1's vehicle state for the next step in the funnel.

### LATER, backlog
- **B9 Compliance Audit Trail Export:** exports the vehicle check history for audits once the pilot proves the data is complete.
- **B2 Smart Daily Report Auto-Fill:** a real gap but costly, and it may improve on its own.
- **B6 Driver Alert Notifications:** no role in the check itself. Revisit only if the pilot shows departures leaving without a check; a "check not done" reminder is an untested assumption.

### ✂ Cut List
- **B5 Step Progress Indicator:** slowness, not navigation, causes the drop-off.
- **B7 Contextual AI ETA Display:** unrelated, with 11% adoption.
- **B8 Fleet Analytics Manager View:** a Sales request; managers already rate reporting 4.5.
- **B10 In-App Coordinator Training:** teaches a flow B1 replaces.
