# One-Click Compliance Checklist (B1), Simplified PRD (RouteLogic)

> v0.3 working PRD, built on [the course template](../00-scenario/prd-template.md). Label every number (data: source), (assumption) or (target). Decisions D1 and D2 are in [PLAN.md](../PLAN.md), section 0.

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** the dispatch coordinator who logs compliance checks every day (77% of coordinators use the Compliance Checklist daily, data: Snapshot 1)

## 1. The Big Picture
- **Vision:** Coordinators spend their compliance time on what changed, not on re-entering what didn't, so the step takes half the time and the records stay complete.
- **Press release:** RouteLogic today launched the One-Click Compliance Checklist for dispatch coordinators. Logging compliance took 14.6 minutes against a 3-minute benchmark, only 48% of coordinators got that far in the app (data: Snapshot 2), and they rated it 2.2 out of 5 (data: Snapshot 3).

  Now each check opens with every item's last answer already filled in. Coordinators confirm everything that hasn't changed in one tap, decide on any issue still open from last time, flag what's new with a short note, and submit. The record becomes the next check's starting point, and managers keep the compliance depth they rate 3.9 (data: Snapshot 3).
- **Success metric:** average compliance-check time per coordinator, from opening the check to submitting it: 14.6 min (data: Snapshot 2) → ≤7.3 min (target). Supporting signal: in-app reach of the step, 48% (data: Snapshot 2) → ≥65% (target).
- **Guardrail:** (1) Core Dispatch CSAT ≥4.0 for drivers and coordinators (target; now 4.3 and 4.1, data: Snapshot 3). (2) The share of checks with at least one issue flagged doesn't fall below the 2-week baseline (target).

## 2. The Details
### User stories
_as a… I want… so that…_
- **US1 · Start from the last answers.** As a coordinator, I want today's check to open with each item's last answer, so that I don't re-enter what hasn't changed. **Accepted when:** 100% of items show their last answer, with who saved it and when, and none shows as confirmed.
- **US2 · Confirm the unchanged in one tap.** As a coordinator, I want to confirm every unchanged item in one tap, so that my time goes on the exceptions. **Accepted when:** one tap confirms every item whose last answer was OK; items with an open issue aren't included; any item can still be changed before submitting.
- **US3 · Keep issues visible.** As a coordinator, I want open and new issues to need an explicit decision, so that a faster check isn't a worse one, and managers can rely on the record. **Accepted when:** each open issue needs "Still open" or "Resolved"; a new issue needs a note; the confirmation shows how many issues were flagged.
### Screens to build
_3 screens_
1. **Entry point · Today's compliance.** The coordinator's daily workflow strip from Snapshot 2 (fleet view, route assignment, **compliance**, handoff, daily report; display only). A card: "Today's compliance check", number of items, number of issues still open from the last check, who submitted the last check and when, and a **Start check** button. A banner: "Mock checklist: the real items aren't in the data."
2. **Feature core · The checklist.** A header with a running timer and progress ("8 of 12 answered"). An **Open from last check** section on top, each item with **Still open** / **Resolved**. A primary **Confirm all unchanged (N)** button. Item rows showing the last answer, a state chip (Not confirmed · No change · Issue flagged · Resolved) and **No change** / **Flag issue** buttons; flagging opens a note field. A sticky **Submit** bar showing "N left" until everything is answered.
3. **Success / confirmation · Check submitted.** Submission time; time taken against the 14.6-min baseline and the ≤7.3-min target; counts of items confirmed unchanged, edited and flagged; a disabled **Next: shift handoff** button; and **Demo: open the next check**, which starts a new check from the record just saved.
### Functional requirements
_5-8 rules_
- **FR1 (M1):** Opening a check loads the last saved answer for 100% of items, with who saved it and when. Every item starts as "Not confirmed".
- **FR2 (M2):** **Confirm all unchanged (N)** sets every eligible item (last answer OK, not yet answered) to "No change" in one tap, and N shows how many it will confirm. 0 items are confirmed without a coordinator tap.
- **FR3 (M3):** Items whose last answer was an issue are excluded from FR2 and listed first, each needing **Still open** or **Resolved**. **Still open** keeps the last note.
- **FR4 (M4):** Any item can be switched to **Flag issue** in one tap. A flagged issue counts as answered only once its note has at least 5 characters.
- **FR5 (M2–M4):** **Submit** stays disabled until every item is answered, and shows how many are left.
- **FR6 (M5):** Submitting saves one record: who, timestamp, duration from open to submit, each item's answer, and counts of unchanged, edited and flagged items. Its answers become the last answers for the next check.
- **FR7 (M5):** The confirmation shows the duration against the 14.6-min baseline (data: Snapshot 2) and the ≤7.3-min target (target), and three counts: **confirmed unchanged** (items answered "No change"), **edited** (the saved answer differs from the last answer: resolved or newly flagged) and **issues flagged** (still open plus new flags).
### Smart behaviors (Situation → Outcome)
_if/then logic_

| Situation (If…) | Outcome (Then…) |
|---|---|
| The coordinator opens a check that has a previous record | Every item shows its last answer and "by [name], [date, time]", with the state "Not confirmed" |
| There's no previous record (first check) | Items start blank with a "First check" note, **Confirm all unchanged** is hidden, and every item needs its own answer: **OK** (in place of "No change") or **Flag issue** *(added after prototyping)* |
| The coordinator taps **Confirm all unchanged** | Every eligible item turns to "No change"; open issues stay unanswered and stay at the top. An item with a flag whose note is still being written is skipped, so a flag is never overwritten *(added after prototyping)* |
| An item's last answer was an issue | It sits under **Open from last check** with **Still open** / **Resolved**, and is never confirmed in bulk |
| The coordinator flags an issue | A note field opens; the item counts as answered once the note has at least 5 characters |
| The coordinator changes their mind | Any answer can be changed or cleared before submitting |
| The coordinator submits | One record is saved, the confirmation shows time and issues flagged, and the next check starts from this record |
### Technical constraints
_what not to build_
- **One HTML file.** React 18 from a public CDN, **useState only**: no useReducer, Context, Redux, localStorage or router.
- **No backend and no external data APIs.** All data is hard-coded mock data: 12 checklist items, 10 last answered OK and 2 with an open issue, last submitted "yesterday, 07:42". The items are labelled as mock in the UI, because the real checklist content isn't in the data (data: `evidence.md`).
- **No login.** The coordinator's name is hard-coded.
- **No changes to Core Dispatch screens.** The workflow strip is display only (guardrail).
- **Layout:** usable at 1280 px and at 390 px wide, with tap targets of at least 44 px.

## 3. The Logistics
### Features out
_exclusions_
- **Pre-filling from other RouteLogic data** (vehicles, drivers, document dates): assumes the checklist's fields match data RouteLogic holds, which the data doesn't say (D1).
- **Driver-side inputs:** assumes drivers do part of the check, and shifts effort to them (D1).
- **Automatic submission, or AI-suggested answers:** they would remove the coordinator's decision, against the flagged-issue guardrail.
- **B4 dashboard redesign, B6 alerts, B9 audit export:** Next and Later on the roadmap.
- **Driver app and Core Dispatch changes,** login and user management.
### Edge cases & safety guard
_unhappy paths_

| Unhappy path | Handling |
|---|---|
| First check, no previous record | Items start blank with a "First check" note; **Confirm all unchanged** is hidden |
| Every eligible item is already answered | **Confirm all unchanged** shows 0 and is disabled |
| A flagged issue has no note, or under 5 characters | The item stays unanswered and Submit stays disabled, with "Add a note" on the item |
| The coordinator taps Submit twice | The button disables on the first tap; one record is saved |
| The coordinator leaves mid-check | The draft is lost (useState only); the prototype warns before leaving, and **Discard check** asks for confirmation *(added after prototyping)* |
| **Safety / hallucination guard** | The app never shows an answer that wasn't saved in a previous check or entered on this one. No item is confirmed without a coordinator tap, and open issues are never confirmed in bulk. Checklist items are labelled as mock data, because the real content is unknown. |
### Decision log
_scope choices_
1. **Carry over the last answers (D1), not pre-fill from other RouteLogic data or driver input.** It works whatever the checklist contains and needs no new integration, so 2 engineers and 1 designer can ship it inside the 4-week pilot (project constraint). If the baseline shows few items carry over from one check to the next, we re-scope before building.
2. **Open issues are never confirmed in bulk, and every item needs a tap (D2).** Full auto-confirm would be faster, but "no change" would become a rubber stamp, and the flagged-issue share would fall. One extra decision per open issue protects the records managers rely on.
### Evals
_success targets_

| Eval | Target | Maps to |
|---|---|---|
| **Carry-over accuracy** | In 100% of test runs, the next check shows every answer saved in the previous one, and 0 items show as confirmed before a coordinator tap | Primary metric (the time saving depends on it) |
| **Time-on-task** | The "no change" path (Start → Confirm all unchanged → decide the 2 open issues → Submit) takes ≤5 taps. In usability tests with 5 coordinators on the mock checklist, median open-to-submit time is ≤50% of their time on the current flow (target) | Primary metric |
| **Safety trigger** | 0 open issues confirmed by **Confirm all unchanged**, and 100% of flagged issues (open or new) appear in the saved record and on the confirmation, across all test runs | Guardrail 2 (flagged-issue share) |

## MoSCoW scope
- **Must:** **M1** last answers carried over, with who and when, each item "Not confirmed" · **M2** one-tap **Confirm all unchanged** for items last answered OK · **M3** open issues need their own decision (Still open / Resolved) · **M4** flag a new issue with a note · **M5** submit saves a timestamped record (duration, answers, counts) that becomes the next check's starting point
- **Should:** **S1** an entry point right after route assignment, with a daily prompt ("12 items, 2 open issues"), aimed at in-app reach · **S2** save a draft and resume later
- **Could:** **C1** same-day undo after submitting · **C2** per-item history · **C3** checklist set up per account by the CS lead · **C4** photo attachments on flagged items · **C5** update the note on a still-open issue *(added after prototyping)*
- **Won't (now):** pre-fill from other RouteLogic data · driver-side inputs · automatic submission · AI-suggested answers · driver app or Core Dispatch changes · B4, B6, B9 · login

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
