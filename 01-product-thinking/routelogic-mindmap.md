# Mindmap: RouteLogic Velocity (v0.3)

> Evidence: `00-scenario/evidence.md` (UXR-01–12, BUG-2031–2090, Snapshots 1–3, backlog B1–B10). Problem choice: [`PLAN.md`](../PLAN.md), Step 1 (pivoted 8 Dec 2026 from stop close-out to the coordinator's compliance step).
> Labels: (data: source) is course data. (assumption) is ours, listed in `evidence.md` section 6 (A1–A12). (target) is a goal we set. ⚠ = strategic tension.
> Hours lost per month use 1,000 drivers, 50 coordinators, 30 stops per route and 21 working days (assumptions: A1, A3, A4, A5). Rows overlap, so don't add them up.
> Effort ratings are PM estimates with no engineering input (assumption).
> This is V3 for the strategic map exercise. The V1 baseline is in the [appendix](#appendix-v1-baseline).

```mermaid
mindmap
  root((RouteLogic Velocity))
    1 Jobs to be done
      Coordinator
        Log compliance checks fast, then get back to dispatch
        Finish the daily workflow inside the product
        Trust the live status of every stop
        Reassign a route and know the driver saw it
      Driver
        Close out a stop in seconds, one-handed
        Start my route without digging through menus
        Know my stops with or without signal
        Prove the delivery happened
      Ops and regional managers
        Keep the compliance depth they rate 3.9
        Trust the reporting they bought us for
        Show field adoption to justify renewal
    2 Friction
      Compliance step - 14.6 vs 3.0 min, CSAT 2.2 - 97 to 156 h
      Mark Delivered in 3 taps on 3 screens - 700 h
      Start Route buried 2-3 levels deep - 525 h
      Coordinator workarounds, all causes - 542 h
      Route changes take 8-15 min to arrive - 140 to 525 h
      Photo uploads fail silently - 368 h
      Route overrides - 175 h
      Crash past 40 stops - 140 h
      Handoff, daily report, route assignment over benchmark - 21 to 52 h each
    3 Feature ideas
      Now - chosen
        B1 One-Click Compliance Checklist, last answers carried over
      Next
        B4 Mobile-First Coordinator Dashboard
      Later
        B6 Driver Alert Notifications
        B9 Compliance Audit Trail Export
      Runner-up, next cycle
        One-tap close-out for drivers
      Must fix regardless
        Large-route crash fix with local persistence
      Cut
        B2, B3, B5, B7, B8, B10
        ⚠ New admin and reporting features
    4 Monetization
      Protect the enterprise licence
      ⚠ Lean per-seat Field tier
      Modular core plus add-ons
      Compliance records managers can rely on
    5 Retention risks
      Churn to a leaner rival
      Coordinator NPS collapse
      Renewal blocked by low adoption
      Faster checks that are worse checks
      Feature creep keeps burying core actions
```

## 1. Core jobs to be done

| Persona | Job | Evidence |
|---|---|---|
| **Coordinator (primary)** | **Log today's compliance checks fast, then get back to dispatch** | data: Snapshot 1 (77% use the checklist daily), Snapshot 2 (14.6 vs 3.0 min, 48% reach), Snapshot 3 (CSAT 2.2). No interview or bug report (data: `evidence.md`) |
| Coordinator | Finish the daily workflow inside the product | data: Snapshot 2 (48% reach compliance, 18% the daily report) |
| Coordinator | Trust the live status of every stop | data: UXR-09, BUG-2072 |
| Coordinator | Reassign a route and know the driver saw it | data: UXR-02, BUG-2044 |
| Driver | Close out a stop in seconds, often one-handed at a doorstep | data: UXR-01, BUG-2055, UXR-12 |
| Driver | Start my route without digging through menus | data: UXR-11, BUG-2079 |
| Driver | Know my stops with or without signal | data: UXR-06, BUG-2050, UXR-12 |
| Driver | Prove the delivery happened and know it registered | data: UXR-07, BUG-2061 |
| Ops / regional manager | Keep the compliance depth they value | data: Snapshot 3 (Compliance CSAT 3.9 for managers) |
| Ops / regional manager | Trust the reporting they bought us for | data: UXR-10 |
| Ops / regional manager | Show field adoption to justify renewal | data: UXR-04, UXR-10 |

## 2. Friction: hours lost, and what the frontline thinks of it

Hours lost are from `PLAN.md`, Step 1; every hour figure rests on the assumptions named. Hours aren't the only lens: the course sets the goal "cut compliance friction" (data: Module 4 Lab 1), and the Module 3 pivot check points away from clusters the persona rates well (data: Module 3 guide).

| Friction | Evidence (data) | Hours lost per month | Frontline CSAT of the cluster (data: Snapshot 3) | Whose time |
|---|---|---|---|---|
| **Compliance step, 11.6 min over benchmark** | Snapshots 1–2 | **97–156 h** (data: 48–77% of coordinators; assumptions: A1, A4, A5) | **Compliance: 2.2 coordinators, 2.8 drivers (Weak)** | Coordinator |
| "Mark delivered" takes 3 taps on 3 screens | BUG-2055, UXR-01 | 700 h (assumption: A6, 4 s per stop) | Not measured on its own; Core Dispatch is 4.3 for drivers (Strong). Whether it covers close-out is assumption A12 | Driver |
| "Start route" buried 2–3 levels deep | BUG-2079, UXR-11 | 525 h (assumption: A7) | Not measured | Driver. Partly overlaps the row above |
| Coordinator manual workarounds, all causes | Snapshot 3 | 542 h (data: 31 min a day) | — | Coordinator. Overlaps the compliance row |
| Route changes take 8–15 min to arrive | BUG-2044, UXR-02 | 140–525 h (assumption: A2) | Core Dispatch 4.1–4.3 (Strong) | Driver |
| Photo uploads fail silently (~35% on weak signal) | BUG-2061, UXR-07 | 368 h (assumptions: A8, A9) | Not measured | Driver |
| Route ignores closures; drivers override it | BUG-2068, UXR-05 | 175 h (assumption: A10) | Not measured | Driver |
| Crash past ~40 stops loses the route | BUG-2031, UXR-03 | 140 h (assumption: A11) | Not measured | Driver |
| Route assignment, handoff, daily report over benchmark | Snapshot 2 | 52 h, 37 h, 21 h | Not mapped to a cluster (Snapshot 3 doesn't define them) | Coordinator |

**What the chosen friction lacks (fact):** no interview note or bug report mentions compliance, and the data never says what the checklist contains (data: `evidence.md`). 52% of coordinators don't reach the step in the app (data: Snapshot 2), and the data doesn't say whether they log it elsewhere or skip it.

## 3. Feature ideas, by impact and effort

Impact = the metric each idea moves. Effort = PM estimate (assumption), as scored in [`roadmap-prd-prototype.md`](../04-roadmap/roadmap-prd-prototype.md).

| Call | Idea | What it moves | Effort | Evidence (data) |
|---|---|---|---|---|
| **Now (chosen)** | **B1 One-Click Compliance Checklist:** each item opens with its last answer; the coordinator confirms "no change" in one tap and edits only the exceptions | Compliance-check time per coordinator, 14.6 → ≤7.3 min (target); 61–98 h a month back at target (assumptions: A1, A4, A5) | Med (3) | B1, Snapshots 1–3 |
| Next | B4 Mobile-First Coordinator Dashboard | Compliance in 2 taps as part of a wider redesign | High (5) | B4, Snapshot 2 |
| Later | B6 Driver Alert Notifications | Route-change and compliance alerts for drivers | Low (2) | B6, BUG-2044, UXR-02 |
| Later | B9 Compliance Audit Trail Export | Audit output once B1 makes the records complete | Low (2) | B9 |
| Runner-up, next cycle | One-tap close-out for drivers (not in B1–B10) | 700 h a month (assumption: A6) | Low | BUG-2055, UXR-01, UXR-12 |
| Must fix regardless | Large-route crash fix with local route persistence | 140 h (assumption: A11), plus lost trust | Unknown | BUG-2031, UXR-03 |
| Cut | B2, B3, B5, B7, B8, B10 | Don't move compliance time (reasons in the roadmap) | — | B2–B10 |
| ⚠ Cut | New admin and reporting features | Add to the burying problem | — | UXR-11, UXR-12 |

## 4. Monetization paths with trade-offs

> No course data covers pricing or willingness to pay, so every path is a hypothesis (assumption).

- **Protect the enterprise licence.** *Pro:* it's what customers say they bought (data: UXR-10). *Con:* the buyer isn't the daily user, and renewal depends on adoption the buyer can't force (data: UXR-10).
- **⚠ Lean per-seat Field tier.** *Pro:* competes with the leaner rival (data: UXR-04). *Con:* it may cannibalize the enterprise bundle.
- **Modular core plus add-ons.** *Pro:* customers pay for the "5%" they use (data: UXR-04). *Con:* revenue per account may fall.
- **Compliance records managers can rely on.** *Pro:* builds on the compliance depth managers rate 3.9 (data: Snapshot 3), and B9 (audit export) gets more valuable once B1 makes the records complete. *Con:* only credible once more than 48% of coordinators log compliance in the app (data: Snapshot 2).

## 5. Retention risks and how the chosen problem addresses them

| Risk | Evidence (data) | How to address it |
|---|---|---|
| Churn to a leaner rival | UXR-04; 4 of 5 churning accounts cite complexity (Snapshot 3) | Cut the slowest step in the coordinator's day before adding scope |
| Coordinator NPS collapse, +18 to −12 | Snapshot 3 | Give coordinators back time on the step they use daily and rate lowest |
| Renewal blocked by low adoption | UXR-10 | Show the buyer compliance-check time and in-app reach for the pilot accounts |
| Faster checks that are worse checks | One-tap "no change" invites rubber-stamping (PM judgement) | Guardrail: the share of checks with at least one issue flagged doesn't fall below the baseline (target) |
| Feature creep keeps burying core actions | UXR-11, BUG-2079 | B1 removes steps and adds none; B4 next |

## ⚠ Strategic tensions to debate

1. **Enterprise depth vs frontline simplicity.** Frontline users use "maybe 5%" and can't find it (data: UXR-04), but managers value compliance (3.9, data: Snapshot 3). B1 keeps the checklist and cuts the effort to fill it in.
2. **Evidence strength vs the course goal. Resolved in v0.3.** Compliance was chosen: the course's goal, the frontline's weakest daily-used cluster, Snapshot data on time and reach. Close-out has the stronger interview evidence (data: UXR-01, BUG-2055) and the bigger hours (700 h, assumption: A6), so it's the runner-up for the next cycle. Revisit if the baseline shows few checklist items carry over from one check to the next.
3. **Speed vs quality.** One tap on "no change" must not become rubber-stamping (D2 guardrail, target).
4. **Coordinator vs driver.** The interviews describe drivers' pain; the initiative serves coordinators. Drivers keep Core Dispatch CSAT ≥4.0 as a guardrail (target).
5. **Pre-filling vs not knowing the content.** The data never says what the checklist contains. The 2-week baseline must answer it before building.
6. **Stabilize vs ship new value.** All 7 drivers said core-action speed matters more than any new feature (data: UXR-12). B1 is a simplification, not a new feature.

## Appendix: V1 baseline

Run on 2026-12-08 in a fresh AI session with no project context, no evidence and no frameworks.

**Prompt:** "Create a mindmap of features for RouteLogic, a B2B last-mile delivery management app used by delivery drivers, dispatchers and fleet managers."

**Output (verbatim):**

```mermaid
mindmap
  root((RouteLogic))
    Route Planning & Optimization
      Multi-stop route optimization
      Time-window constraints
      Vehicle capacity & load planning
      Traffic-aware ETAs
      Dynamic re-routing
    Dispatch & Assignment
      Order intake & import
      Auto-assign by zone/skill/capacity
      Drag-and-drop dispatch board
      Same-day insertions
      Exception queue
    Driver Mobile App
      Turn-by-turn navigation
      Ordered stop list
      Offline mode & sync
      Barcode / package scan
      In-app messaging with dispatch
    Proof of Delivery
      Photo capture
      E-signature
      Geo-timestamp
      Failed-delivery reason codes
      Safe-place / neighbor handoff
    Real-Time Tracking & Visibility
      Live fleet map
      Driver status & progress
      Delay & ETA alerts
      Customer tracking link
      SMS / email notifications
    Fleet Management
      Vehicle registry
      Maintenance scheduling
      Fuel / EV charge tracking
      Driver shifts & hours compliance
      Telematics integration
    Analytics & Reporting
      On-time delivery rate
      First-attempt success rate
      Cost per stop / per km
      Driver performance scorecards
      Exportable reports & dashboards
    Platform & Integrations
      Role-based access control
      Multi-depot / multi-tenant
      API & webhooks
      WMS / ERP / e-commerce connectors
      Audit log & security
```
