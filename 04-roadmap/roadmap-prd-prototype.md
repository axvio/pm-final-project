# Feature Roadmap, Module 4 · RouteLogic Velocity · v0.3: cut compliance friction

> **v0.3. Previous version: [roadmap-prd-prototype-v0.2.md](./roadmap-prd-prototype-v0.2.md).** v0.2 reframed B1 as a pre-departure vehicle check. v0.3 scores the backlog **as given** (B1–B10, unchanged) against the Module 4 exercise goal: **cut compliance friction**. Interactive version: [velocity-roadmap.html](./velocity-roadmap.html).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set. **Effort scores are (assumption):** PM estimates with no engineering input.

> **Mismatch with the project's initiative (read first).** This roadmap follows the exercise goal, not the problem chosen in Step 1. The project's initiative remains **one-tap close-out** for drivers (data: BUG-2055, UXR-01; see `PLAN.md`). No backlog item covers it, and per the exercise rules none is added here.
> - **Shared ground:** both protect Core Dispatch CSAT ≥4.0 (target), and both cut frontline time spent working around the app.
> - **The gap:** compliance has Snapshot data but no interview or bug report behind it (data: `evidence.md`). Close-out has interviews and a bug report but no Snapshot data.
> - **Capacity:** both would compete for the same team, so only one can be the 4-week pilot.

**Team:** 2 engineers + 1 designer + 1 CS lead (project constraint)

## Strategic anchors
- **Persona:** the dispatch coordinator who logs compliance checks daily. 77% of coordinators use the Compliance Checklist every day (data: Snapshot 1).
- **Primary metric:** average compliance-check time per coordinator falls from 14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%, carried over from v0.2), against a 3.0 min benchmark (data: Snapshot 2). Supporting signal: in-app compliance reach rises from 48% (data: Snapshot 2) to ≥65% (target, carried over from v0.2).
- **Moment of misery:** logging compliance takes 14.6 min against a 3-min benchmark, only 48% of coordinators get that far in the app, and they rate it 2.2 out of 5 (data: Snapshots 2–3). No interview note or bug report describes it (data: `evidence.md`), so there's no quote. The data also never says what the checklist contains.
- **Guardrail:** Core Dispatch CSAT ≥4.0 for drivers and coordinators (target; current 4.3 and 4.1, data: Snapshot 3).

## Scoring
**Value (1–5), against compliance-check time per coordinator:**
- 5 = directly cuts compliance-check time.
- 4 = cuts it as part of a wider change.
- 3 = compliance-related, but doesn't cut time on the step.
- 2 = a real gap elsewhere in the coordinator workflow.
- 1 = no link to compliance and no frontline evidence.

**Effort (1–5), (assumption):** 1 = days, 5 = months.

**Quadrant rule (applied throughout):** Value ≥4 and Effort ≤2 = Quick Win; Value ≥4 and Effort ≥3 = Major Project; Value ≤3 and Effort ≤2 = Fill-In; Value ≤3 and Effort ≥3 = Time Sinker.

**Decision rule:**
- Value ≥4 goes to Now or Next, in order of value, within the team's capacity.
- Value 3 goes to Later.
- Value ≤2 is cut.

| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 3 | Major Project | **Now** | Collapses the 14.6-min step into a pre-filled form, aimed straight at the metric. Coordinator time lost: 97–156 h a month (data: Snapshot 2; assumptions: A1, A4, A5). It fits the team and pilot alone. **Risk:** the data never says what the checklist contains, so what can be pre-filled must be confirmed with coordinators first. |
| B4 Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | **Next** | Brings compliance into 2 taps as part of a wider dispatch, compliance and handoff redesign. Too big for the pilot, and it changes the Core Dispatch screens, so watch the guardrail. Build once B1 shows what the compliance step needs. |
| B6 Driver Alert Notifications | 3 | 2 | Fill-In | Later | Pushes compliance flags to drivers, but doesn't cut coordinator time on the step. Also covers route-change alerts (data: BUG-2044, UXR-02). |
| B9 Compliance Audit Trail Export | 3 | 2 | Fill-In | Later | A compliance output for audits (Legal/CS), not the step itself. More useful once B1 makes the records complete. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Cut | Reach drops from 71% to 48% at compliance (data: Snapshot 2), but the step is slow (14.6 min), and nothing shows coordinators get lost. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Cut | A real gap in the next step (+6.8 min, 31% reach, data: Snapshot 2), but not compliance. Its origin is "M2 UXR", yet no interview note mentions handoff (data: `evidence.md`). |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Cut | Would teach the current 14.6-min flow that B1 replaces. No interview note supports it for coordinators. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | The last step in the funnel (18% reach, data: Snapshot 2), not compliance. A costly AI build. |
| B7 Contextual AI ETA Display | 1 | 2 | Fill-In | Cut | Unrelated to compliance, and only 11% of drivers use AI ETAs (data: Snapshot 1). |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | A Sales request. Managers already rate Reporting 4.5 (data: Snapshot 3). |

## Roadmap
### NOW · 2-week baseline + 4-week pilot on 3 accounts (project constraint)
- **B1 One-Click Compliance Checklist:** a pre-filled compliance form that targets 14.6 → ≤7.3 min (target).
- **Before building:** ask coordinators in the 3 pilot accounts what the checklist contains and what can be pre-filled. The data doesn't say.

### NEXT · after the pilot's scale decision
- **B4 Mobile-First Coordinator Dashboard:** compliance in 2 taps as part of the wider dispatch redesign, once B1 shows what the step needs. Watch the Core Dispatch CSAT guardrail.

### LATER · backlog
- **B6 Driver Alert Notifications:** compliance flags and route-change alerts for drivers.
- **B9 Compliance Audit Trail Export:** once B1 makes the compliance records complete.

### ✂ Cut List
- **B5 Step Progress Indicator:** slowness, not navigation, causes the drop-off.
- **B3 Shift Handoff Wizard:** not compliance, and no interview behind it.
- **B10 In-App Coordinator Training:** teaches a flow B1 replaces.
- **B2 Smart Daily Report Auto-Fill:** not compliance, and costly.
- **B7 Contextual AI ETA Display:** unrelated, with 11% adoption.
- **B8 Fleet Analytics Manager View:** managers already rate Reporting 4.5.
