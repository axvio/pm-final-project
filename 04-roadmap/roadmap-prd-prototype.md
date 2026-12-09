# Feature Roadmap, Module 4 · RouteLogic Velocity · v0.3: cut compliance friction

> **v0.3. Previous version: [roadmap-prd-prototype-v0.2.md](./roadmap-prd-prototype-v0.2.md).** v0.2 reframed B1 as a pre-departure vehicle check. v0.3 scores the backlog **as given** (B1–B10, unchanged) against the Module 4 exercise goal and the project's initiative, which are now the same: **cut compliance friction** ([PLAN.md](../PLAN.md), section 0). Interactive version: [velocity-roadmap.html](./velocity-roadmap.html).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set. **Effort scores are (assumption):** PM estimates with no engineering input.

**Team:** 2 engineers + 1 designer + 1 CS lead (project constraint)

## Strategic anchors
- **Persona:** the dispatch coordinator who logs compliance checks daily. 77% of coordinators use the Compliance Checklist every day (data: Snapshot 1).
- **Primary metric:** average compliance-check time per coordinator falls from 14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%, carried over from v0.2), against a 3.0 min benchmark (data: Snapshot 2). Supporting signal: in-app compliance reach rises from 48% (data: Snapshot 2) to ≥65% (target, carried over from v0.2).
- **Moment of misery:** logging compliance takes 14.6 min against a 3-min benchmark, only 48% of coordinators get that far in the app, and they rate it 2.2 out of 5 (data: Snapshots 2–3). No interview note or bug report describes it (data: `evidence.md`), so there's no quote. The data also never says what the checklist contains.
- **Guardrails:** Core Dispatch CSAT ≥4.0 for drivers and coordinators (target; current 4.3 and 4.1, data: Snapshot 3), and the share of checks with at least one issue flagged doesn't fall below the baseline (target).
- **Runner-up, outside B1–B10:** one-tap stop close-out for drivers (data: BUG-2055, UXR-01). The strongest interview evidence; the fallback if B1 is re-scoped, and a candidate for the next cycle.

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
- **B1 One-Click Compliance Checklist:** each item opens with its last answer; the coordinator confirms "no change" in one tap and edits only the exceptions. Targets 14.6 → ≤7.3 min (target), with the flagged-issue share held at or above the baseline (target).
- **Before building:** go through the checklist with coordinators in the 3 pilot accounts: which items it holds, and how many carry over from one check to the next. The data doesn't say. If few carry over, re-scope before building, with one-tap close-out as the fallback.

## AI baseline and overrides

The course's "Senior PM" scoring prompt, run in a fresh AI session with the anchors above, the team and pilot constraints, and B1–B10 as given. Failure patterns are from [PLAN.md](../PLAN.md), section 3: (1) the AI doesn't separate signal from noise; (2) it doesn't ask for missing data.

| # | AI Value | AI Effort | AI Quadrant | Ours |
|---|---|---|---|---|
| B1 | 5 | 3 | Major Project | 5 / 3, Major Project, Now |
| B2 | 2 | 4 | Time Sinker | 1 / 4, Time Sinker, Cut |
| B3 | 2 | 3 | Time Sinker | 2 / 3, Time Sinker, Cut |
| B4 | 3 | 5 | Time Sinker | 4 / 5, Major Project, Next |
| B5 | 3 | 1 | Fill-In ("add if spare time") | 2 / 1, Fill-In, Cut |
| B6 | 2 | 3 | Time Sinker | 3 / 2, Fill-In, Later |
| B7 | 1 | 2 | Fill-In | 1 / 2, Fill-In, Cut |
| B8 | 1 | 4 | Time Sinker | 1 / 4, Time Sinker, Cut |
| B9 | 2 | 2 | Fill-In | 3 / 2, Fill-In, Later |
| B10 | 2 | 2 | Fill-In | 2 / 2, Fill-In, Cut |

- **Where did you override the AI? (feature + old vs. new score + why):** Value scores differ on 5 of 10 items; the quadrant changes on 2. B1 matched (5/3, Major Project, Now). B4: AI 3/5 Time Sinker → ours 4/5 Major Project, Next. The AI folded effort into value ("can't fit a 4-week pilot"), counting it twice; value is scored against the metric, and B4 does cut compliance time as part of a wider redesign. B6: AI 2/3 Time Sinker → ours 3/2 Fill-In, Later. It's the one backlog item backed by an interview and a bug (UXR-02, BUG-2044). B5: AI 3/1 → ours 2/1, cut rather than "add if there's spare time". The AI guessed a progress bar lifts reach, but nothing shows coordinators get lost; why 52% don't reach the step is unknown. B9: AI 2 → ours 3, Later: managers value compliance (3.9, data: Snapshot 3), and B1 makes the records complete. B2: AI 2 → ours 1, cut either way.
- **Did the AI over-value a Sales/Eng request your M2 interviews don't support?:** No. It cut B8 (Sales) and B7 (AI ETAs, 11% adoption, data: Snapshot 1), as we did. It over-valued B5, a funnel idea, by guessing at a cause the data doesn't give: pattern 2, it filled the gap instead of asking why 52% of coordinators don't reach the step (data: Snapshot 2).
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** B4 and B6. B4 brings compliance and handoff, the two biggest gaps in Snapshot 2 (+11.6 and +6.8 min), into 2 taps; the AI marked it a Time Sinker because of the pilot window, mixing up "not now" with "low value". B6 was weighed as a driver feature only, ignoring that its origin is an interview (M2 Interview). Pattern 1: the origin and data behind each item got the same weight as its label.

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

## PRD highlights

Full PRD: [prd.md](./prd.md). Scoping notes: [prd-and-prototype.md](./prd-and-prototype.md).

- **Feature:** B1 One-Click Compliance Checklist, for the dispatch coordinator.
- **Vision:** coordinators spend their compliance time on what changed, not on re-entering what didn't.
- **Must-haves:** last answers carried over, each "Not confirmed" · one-tap **Confirm all unchanged** for items last answered OK · open issues need their own decision (Still open / Resolved) · a new issue needs a note · submitting saves a timestamped record that becomes the next check's starting point.
- **Smart behaviour that protects the guardrail:** open issues are never confirmed in bulk, and no item is confirmed without a tap.
- **Out:** pre-fill from other RouteLogic data, driver-side inputs, auto-submit, AI answers, Core Dispatch and driver-app changes.
- **Evals:** carry-over accuracy 100% · "no change" path in ≤5 taps, and ≤50% of the current flow's time in usability tests with 5 coordinators (target) · 0 open issues confirmed in bulk.

## Prototype

[compliance-prototype.html](./compliance-prototype.html): one HTML file built from the PRD with the course's builder hook. Three screens: today's compliance, the checklist, check submitted. Mock checklist items only, labelled in the UI, because the real content isn't in the data. **Live prototype: https://axvio.github.io/pm-final-project/04-roadmap/compliance-prototype.html**
