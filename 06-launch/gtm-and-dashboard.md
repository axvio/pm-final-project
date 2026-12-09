# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

> **v0.3. Previous version: [gtm-and-dashboard-v0.2.md](./gtm-and-dashboard-v0.2.md)** (mobile pre-departure check). **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set. Unlabelled statements are PM judgement.

**Feature:** B1 One-Click Compliance Checklist. Each item opens with its last answer; the coordinator confirms "no change" in one tap, decides on any issue still open, and flags what's new. See [prd.md](../04-roadmap/prd.md) and the [prototype](../04-roadmap/compliance-prototype.html).

**What the experiment told us:** Module 5 was skipped, so there's no experiment brief. The launch evidence is the 4-week pilot, read against the rules in [hypothesis-and-metrics.md](../03-analytics/hypothesis-and-metrics.md): **Scale** (time down ≥50%, reach ≥65%, both guardrails hold) opens GA; **Iterate** (−30% to −50%) extends the pilot; **Pivot** or **Kill** stops it.

**Goal: engagement.** B1 lives inside the product, for people who already open the checklist every day (77% of coordinators, data: Snapshot 1). The job is to get them to finish compliance in the app, in half the time: 14.6 → ≤7.3 min, and in-app reach 48% → ≥65% (data: Snapshot 2; targets). Awareness would be the wrong goal for a feature inside the existing product. Keeping at-risk accounts (data: UXR-10) is the longer-term payoff, not this launch's goal.

**Audience**
- **Primary:** the dispatch coordinators who log compliance at the 3 pilot accounts (project constraint).
- **Secondary:** the ops and regional managers at those accounts. They own the renewal (data: UXR-10), value compliance (CSAT 3.9, data: Snapshot 3), and receive the results.
- **Not in scope:** drivers. Nothing changes for them.

**Launch tier: S for the pilot, M at GA**
- **Pilot, tier S:** 3 accounts, reached directly by the CS lead; no outreach beyond them, and no revenue claim before a result. Silence costs little, because every pilot coordinator is briefed in person.
- **GA, tier M:** only if the pilot hits **Scale**. Targeted at coordinators in every account, in-app and through CS. Silence at GA would cost more: the 52% who don't reach the step in the app (data: Snapshot 2) might never find the new flow.
- **Launch or release?** The pilot is a release with enablement. GA is a launch.

**Channels (top 3)**
1. **Owned, in-app:** an entry card right after route assignment ("Today's compliance: 12 items, 2 open issues"), plus a first-run tip on **Confirm all unchanged**. It sits where coordinators already are: 71% reach route assignment, the step just before compliance (data: Snapshot 2).
2. **Owned, CS-led:** a 20-minute walkthrough with each pilot account's coordinators, run by the CS lead in the same session as the baseline checklist review.
3. **Earned, peer:** one coordinator champion per pilot account helps colleagues in week 1 and logs issues every Friday, the course's "beta with champions" method (data: Class 3 notes). Their quote feeds the GA case study.
- **Paid: none.** Coordinators at existing accounts aren't reachable through paid channels, and the pilot has no budget for it.

**Enablement brief (for the CS lead and account teams)**
- **What it is, and for whom:** a faster way for coordinators to fill in the same compliance checklist.
- **How it works:** last answers carried over; one tap for everything unchanged; open issues need "Still open" or "Resolved"; a new issue needs a note.
- **Objections:**
  - "Will one tap make checks sloppy?" No item is confirmed without a tap, open issues are never confirmed in bulk, and we track the share of checks with an issue flagged.
  - "Does it change our checklist?" No. Same items, set up per account by the CS lead.
  - "What if our answers change every day?" Edit the exceptions. If most change, the baseline shows it and we re-scope before building.
- **What changes, and what doesn't:** changes how the check is filled in. Doesn't change the checklist's content, the Core Dispatch board, the driver app or any report.
- **Assets:** a one-page coordinator guide; a 60-second screen recording of the "no change" path; a CS talk track with the FAQ above; a manager one-pager with the baseline and pilot results.

**Ownership** (team: 2 engineers, 1 designer, 1 CS lead, plus the PM; no product marketer, so the PM owns the launch)

| Activity | Owner |
|---|---|
| Baseline measurement, go/no-go and KPI reviews | PM |
| Checklist review with coordinators, set-up per account, walkthroughs, champions, FAQ | CS lead |
| Coordinator guide, screen recording, entry card and first-run tip | Designer |
| B1 build and the switch to send an account back to the old flow | Engineer 1 |
| Logging of check duration, reach and flagged issues for the dashboard | Engineer 2 |

**Budget and gaps**
- **Paid spend:** 0.
- **Not defined:** the CS lead's time and any travel to the 3 accounts, and translations if a pilot account works in another language.
- **Not buildable today:** a self-serve checklist set-up. The CS lead sets up each account by hand.

**Timeline**

| Phase | When | What happens |
|---|---|---|
| 1 · Beta: baseline | Weeks 1–2 | Checklist review in the 3 accounts (which items, how many carry over, where the 52% log compliance); baseline time, reach and flagged-issue share; assets ready. **Gate:** if few items carry over, re-scope before the pilot. |
| 1 · Beta: pilot | Weeks 3–6 | B1 on for the 3 accounts; walkthroughs in week 3; daily review in week 3, then weekly |
| 2 · Launch moment | Week 7 | Go/no-go with the ops managers. **Scale** → tier M GA. **Iterate** → extend the pilot. **Pivot / Kill** → stop. |
| 3 · Post-launch | Week 8 onwards | GA account by account, CS-led; monthly KPI review; NPS and workaround time tracked over 2 quarters |

**Bad signals and what we do**
- **Low adoption:** fewer than 60% of pilot coordinators have submitted a check in the app by the end of pilot day 3 (target). The CS lead visits that account within 48 hours to find out why.
- **Used, but not faster:** adoption is high but time is down less than 30% by week 2 of the pilot (target). Few items are carrying over, so the pre-fill doesn't save time: re-scope.
- **Faster, but worse:** time falls while the flagged-issue share drops below the baseline. That's rubber-stamping, a guardrail breach: the kill rule applies.

**Most likely post-launch decision:** iterate. How many items carry over is unknown, so the first pilot could land between −30% and −50%.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Adoption: pilot coordinators who submit ≥1 check with B1 | 0 (new feature) | ≥80% (target); bad signal under 60% by day 3 | Pilot week 1 (week 3) |
| **Primary:** average compliance-check time per coordinator | 14.6 min (data: Snapshot 2), re-measured in the 2-week baseline | ≤7.3 min, −50% (target); −30% minimum to proceed | Baseline (weeks 1–2) vs pilot (weeks 3–6) |
| Supporting: in-app reach of the compliance step | 48% (data: Snapshot 2) | ≥65% (target) | End of pilot (week 6) |
| Guardrail: share of checks with at least one issue flagged | From the 2-week baseline | No fall below the baseline (target) | Weekly during the pilot |
| Guardrail: Core Dispatch CSAT, drivers and coordinators | 4.3 and 4.1 (data: Snapshot 3) | ≥4.0 (target) | Pulse survey at the end of the pilot |
| North star (lagging, not in the go/no-go): coordinator time lost to workarounds | 31 min a day (data: Snapshot 3) | Set after the baseline | Next 2 quarters |
| Lagging: coordinator NPS | −12 (data: Snapshot 3) | Above 0 (target) | Next 2 quarters |
