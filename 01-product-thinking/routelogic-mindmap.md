# Mindmap: RouteLogic Foundations (v0.3)

> Evidence: `00-scenario/evidence.md` (UXR-01–12, BUG-2031–2090, Snapshots 1–3, backlog B1–B10). Problem choice: [`PLAN.md`](../PLAN.md), Step 1.
> Labels: (data: source) is course data. (assumption) is ours, listed in `evidence.md` section 6 (A1–A11). (target) is a goal we set. ⚠ = strategic tension.
> Hours lost per month use 1,000 drivers, 50 coordinators, 30 stops per route and 21 working days (assumptions: A1, A3, A4, A5). Rows overlap, so don't add them up.
> Effort ratings are PM estimates with no engineering input (assumption).
> This is V3 for the strategic map exercise. The V1 baseline is in the [appendix](#appendix-v1-baseline).

```mermaid
mindmap
  root((RouteLogic Foundations))
    1 Jobs to be done
      Driver
        Close out a stop in seconds, one-handed
        Start my route without digging through menus
        Know my stops with or without signal
        Prove the delivery happened
        Report a failed delivery
      Coordinator
        Trust the live status of every stop
        Reassign a route and know the driver saw it
        Finish the daily workflow inside the product
      Ops and regional managers
        Trust the reporting they bought us for
        Show field adoption to justify renewal
    2 Friction by hours lost per month
      Mark Delivered takes 3 taps on 3 screens - 700 h
      Start Route buried 2-3 levels deep - 525 h
      Coordinator workarounds, all causes - 542 h
      Route changes take 8-15 min to arrive - 140 to 525 h
      Photo uploads fail silently - 368 h
      Route overrides - 175 h
      Compliance step over benchmark - 97 to 156 h
      Crash past 40 stops - 140 h
      Offline, dashboard lag, GPS, onboarding - not sized
    3 Feature ideas
      Now - chosen
        One-tap close-out, photo kept
      Next
        Start Route on the driver home screen
      Must fix regardless
        Large-route crash fix with local persistence
      Runner-up
        Push and real-time sync for route changes
      Later
        Upload confirmation and retry queue
        Offline-first stop list
        Saved local route overrides
      Deprioritize
        GPS arrival tuning
        ⚠ New admin and reporting features
    4 Monetization
      Protect the enterprise licence
      ⚠ Lean per-driver Field tier
      Modular core plus add-ons
      Analytics backed by complete field data
    5 Retention risks
      Churn to a leaner rival
      Renewal blocked by low driver adoption
      Shadow systems become the system of record
      Feature creep keeps burying core actions
```

## 1. Core jobs to be done

| Persona | Job | Evidence |
|---|---|---|
| **Driver (primary)** | **Close out a stop in seconds, often one-handed at a doorstep** | data: UXR-01, BUG-2055, UXR-12 |
| Driver | Start my route without digging through menus | data: UXR-11, BUG-2079 |
| Driver | Know my stops with or without signal | data: UXR-06, BUG-2050, UXR-12 |
| Driver | Prove the delivery happened and know it registered | data: UXR-07, BUG-2061 |
| Driver | Report a failed delivery | data: UXR-08, BUG-2090 |
| Coordinator (secondary) | Trust the live status of every stop | data: UXR-09, BUG-2072 |
| Coordinator | Reassign a route and know the driver saw it | data: UXR-02, BUG-2044 |
| Coordinator | Finish the daily workflow inside the product | data: Snapshot 2 (18% reach the daily report) |
| Ops / regional manager | Trust the reporting they bought us for | data: UXR-10 |
| Ops / regional manager | Show field adoption to justify renewal | data: UXR-04, UXR-10 |

## 2. Friction, ranked by hours lost per month

From `PLAN.md`, Step 1. Every hour figure rests on the assumptions named.

| Friction | Evidence (data) | Hours lost per month | Basis | Whose time |
|---|---|---|---|---|
| **"Mark delivered" takes 3 taps on 3 screens** | BUG-2055, UXR-01 | **700 h** | assumption: A6, 4 s per stop | Driver |
| "Start route" buried 2–3 levels deep | BUG-2079, UXR-11 | 525 h | assumption: A7 | Driver. Partly overlaps the row above |
| Coordinator manual workarounds, all causes | Snapshot 3 | 542 h | data: 31 min a day | Coordinator |
| Route changes take 8–15 min to arrive | BUG-2044, UXR-02 | 140–525 h | assumption: A2 | Driver |
| Photo uploads fail silently (~35% on weak signal) | BUG-2061, UXR-07 | 368 h | assumptions: A8, A9 | Driver |
| Route ignores closures; drivers override it | BUG-2068, UXR-05 | 175 h | assumption: A10 | Driver |
| Compliance step, 11.6 min over benchmark | Snapshot 2 | 97–156 h | data | Coordinator |
| Crash past ~40 stops loses the route | BUG-2031, UXR-03 | 140 h | assumption: A11 | Driver |
| Offline blank route, dashboard lag, GPS drift, onboarding | BUG-2050, BUG-2072, BUG-2085, BUG-2090 | Not sized | No time cost in the data | Driver, coordinator |

**Workarounds this friction produces (data):** drivers text the dispatcher instead of marking delivered (UXR-01), WhatsApp is "the real system" (UXR-02), 5 of 7 drivers keep a paper manifest (UXR-12), route screenshots (UXR-06), photos retaken three times (UXR-07).

## 3. Feature ideas, by impact and effort

Impact = hours lost per month from section 2. Effort = PM estimate (assumption).

| Call | Idea | Hours it targets | Effort | Evidence (data) |
|---|---|---|---|---|
| **Now (chosen)** | **One-tap close-out, with the photo step kept** | 700 h | Low | BUG-2055, UXR-01, UXR-12 |
| Next | "Start route" on the driver home screen | 525 h | Low–Med | BUG-2079, UXR-11 |
| Must fix regardless | Large-route crash fix with local route persistence | 140 h, plus lost trust | Unknown | BUG-2031, UXR-03 |
| Runner-up | Push notification and real-time sync for route changes (B6) | 140–525 h | Med–High | BUG-2044, BUG-2072, UXR-02, UXR-09 |
| Later | Upload confirmation and retry queue for photos | 368 h | Med | BUG-2061, UXR-07 |
| Later | Offline-first stop list | Not sized | High | BUG-2050, UXR-06 |
| Later | Saved local route overrides and access notes | 175 h | Med | BUG-2068, UXR-05 |
| Later | One-click compliance checklist (B1) | 97–156 h | Med | Snapshot 2 |
| Deprioritize | GPS arrival-detection tuning | Not sized | Med | BUG-2085 |
| ⚠ Deprioritize | New admin and reporting features | Adds to the burying problem | — | UXR-11, UXR-12 |

## 4. Monetization paths with trade-offs

> No course data covers pricing or willingness to pay, so every path is a hypothesis (assumption).

- **Protect the enterprise licence.** *Pro:* it's what customers say they bought (data: UXR-10). *Con:* the buyer isn't the daily user, and renewal depends on adoption the buyer can't force (data: UXR-10).
- **⚠ Lean per-driver Field tier.** *Pro:* competes with the leaner rival (data: UXR-04). *Con:* it may cannibalize the enterprise bundle.
- **Modular core plus add-ons.** *Pro:* customers pay for the "5%" they use (data: UXR-04). *Con:* revenue per account may fall.
- **Analytics backed by complete field data.** *Pro:* builds on the reporting strength managers rate 4.5 (data: Snapshot 3). *Con:* only credible once drivers close stops in-app instead of texting (data: UXR-01).

## 5. Retention risks and how the chosen problem addresses them

| Risk | Evidence (data) | How to address it |
|---|---|---|
| Churn to a leaner rival | UXR-04; 4 of 5 churning accounts cite complexity (Snapshot 3) | Make the most frequent driver action one tap before adding scope |
| Renewal blocked by low driver adoption | UXR-10 | Show the buyer close-out time and the share of stops closed in-app |
| Shadow systems become the system of record | UXR-01, UXR-02, UXR-12 | Closing a stop in-app must be faster than texting the dispatcher |
| Feature creep keeps burying core actions | UXR-11, BUG-2079 | A home-screen rule for the driver surface (Next) |
| Reporting runs on incomplete field data | Inferred from UXR-01, UXR-12 (assumption) | Track stops closed in-app vs off-platform |

## ⚠ Strategic tensions to debate

1. **Enterprise depth vs field simplicity.** Frontline users use "maybe 5%" and can't find it (data: UXR-04), but managers bought the depth (data: UXR-10). v0.3 serves the daily user first.
2. **Core-action speed vs the sync loop. Resolved in v0.3.** One-tap close-out was chosen: 700 h a month (assumption: A6) against 140–525 h for reassignment delays (assumption: A2). Sync is the runner-up. Revisit if the baseline shows a saving of 1 s or less per stop.
3. **Driver time vs buyer pain.** The hours saved are mostly drivers', but churn shows up through coordinators and managers (data: Snapshot 3). The link (drivers text the dispatcher, data: UXR-01; the board lags, data: BUG-2072) is (assumption) until the pilot shows it.
4. **Speed vs proof.** One tap must not skip the proof-of-delivery photo (guardrail, target).
5. **Stabilize vs ship new value.** All 7 drivers said core-action speed matters more than any new feature (data: UXR-12), but leadership may expect a visible new capability.
6. **Replace WhatsApp vs integrate with it.** Faster close-out and sync may make the side channel unnecessary on their own.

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
