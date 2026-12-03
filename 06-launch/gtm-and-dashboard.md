# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

> **Labelling rule:** **(data: source)** = input data, **(target)** / **(assumption)** = ours.

**Feature:** Mobile Pre-Departure Check (B1) with Driver Alert Notifications (B6). Drivers check the van on mobile, starting from its last known state, and coordinators review only the exceptions. See [prd.md](../04-roadmap/prd.md) and [predeparture-prototype.html](../04-roadmap/predeparture-prototype.html).

**Goal: adoption, not awareness.** Pilot drivers replace the paper checklist with the in-app check (assumption A1), so coordinator compliance time falls from 14.6 min (data: Snapshot 2) toward ≤7.3 min (target). The longer-term aim is retention, because 4 of 5 churning accounts cite complexity (data: Snapshot 3).

**Audience**
- **Primary:** drivers and dispatch coordinators in the pilot dispatch clusters (10% of drivers, target).
- **Secondary:** ops and regional managers at those accounts. They own renewals (data: UXR-10) and receive the results.

**Launch size: tier S/M for the pilot, L at GA**
- **Pilot:** limited reach, unvalidated assumption A1, and no revenue claim before a pilot result.
- **GA (weeks 6–9):** moves to tier L only if the go/no-go passes (time down ≥30% and both guardrails hold).

**Channels (pilot)**
1. **Owned, in-app:**
   - a first-run walkthrough on the driver's phone the first time they open a van
   - a banner on the dispatcher overview
   - a B6 alert when a van is blocked
2. **Owned, depot:**
   - a 15-minute briefing by the CS lead at each pilot depot
   - a QR poster and a laminated one-page card where vans are collected
3. **Earned, peer:**
   - one driver per depot helps colleagues during week 1
   - a quote from the manager of the best-performing cluster, for the GA case study
- **Paid: none for the pilot.** Drivers and coordinators aren't reachable through paid channels. At GA, consider targeted LinkedIn ads to ops leaders at accounts evaluating leaner rivals (data: UXR-04).

**Enablement & assets**
- Driver quick card and depot poster, printed, with a QR code.
- A 60-second phone-screen video of the "no change" path.
- Coordinator guide for sign-off and blocked vans.
- CS talk track and FAQ: "Why can't safety items carry over?", "What if there's no signal?"
- Manager one-pager with the baseline and pilot results.

**Ownership & timeline** (team: 2 engineers, 1 designer, 1 CS lead, no product marketer)
| When | Activity | Owner |
|---|---|---|
| Weeks 1–2 (baseline) | ~5 interviews plus depot observation to validate A1; baseline measurement | PM |
| Weeks 1–2 | Driver card, poster and video | Designer |
| Weeks 1–2 | Book depot briefings, pick peer helpers, write the FAQ | CS lead |
| Week 3 (launch) | Turn on the feature for pilot clusters | Engineering |
| Week 3 (launch) | Depot briefings | CS lead |
| Weeks 3–5 | Metric review (daily in week 1, then weekly) | PM |
| Week 6 | Go/no-go review with ops managers; if it's a go, start tier L GA planning | PM |

**Gaps to close before sign-off**
- **Budget:** not defined. It needs to cover printing, any translations and CS travel to depots. Paid spend is 0 for the pilot.
- **Pilot depot languages:** unknown.
- **Marketing ownership:** there's no product marketer on the team, so the PM owns the launch.

**Bad signal (early warning):** by the **end of day 3**, fewer than **60%** of pilot departures have an in-app check, or median driver check time is **over 2 min** (both targets). If either happens:
- **CS lead:** visits the lowest-coverage depot within 48 hours to find out whether drivers are still on paper, and why.
- **PM:** decides with the CS lead whether to fix the flow, add more training or pause the pilot.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Activation: pilot drivers who complete ≥1 in-app check | 0 (new feature) | ≥80% (target) | Pilot week 1 |
| Coverage: pilot departures with an in-app check | Measured in the 2-week baseline | ≥60% by day 3, ≥90% by week 3 (targets) | Daily in week 1, then weekly |
| **Primary:** average coordinator compliance-check time | 14.6 min (data: Snapshot 2) | ≤7.3 min, −50% (target); ≥30% cut to proceed | 2-week baseline vs pilot weeks 2–3 |
| Supporting: in-app compliance reach | 48% (data: Snapshot 2) | ≥65% (target) | End of pilot (week 5) |
| Guardrail: driver pre-departure check time, median | Measured by depot observation | ≤2 min (target) | Daily in week 1, then weekly |
| Guardrail: dispatch team Core Dispatch CSAT | 4.1 (data: Snapshot 3) | ≥4.0 (target) | Pulse survey at the end of the pilot |
| Lagging (not in the go/no-go): coordinator NPS | −12 (data: Snapshot 3) | Above 0 (target) | Next 2 quarters |
