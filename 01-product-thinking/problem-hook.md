# Problem Hook & Value Proposition: RouteLogic Velocity · v0.3

> **v0.3. Previous version: [problem-hook-v0.2.md](./problem-hook-v0.2.md).** v0.3 keeps v0.2's persona, metric and targets: the dispatch coordinator's compliance step, 14.6 → ≤7.3 min. It drops v0.2's pre-departure vehicle-check story (v0.2-A1), which had no interview or bug report behind it. A first v0.3 draft targeted the driver's stop close-out; it moved to compliance on 8 Dec 2026, because that's the course's stated goal and the frontline's weakest daily-used cluster ([PLAN.md](../PLAN.md), section 0).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set.

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

It's close to my day job (fulfilment and replenishment planning at scale), so I can judge a usability crisis in an ops tool from experience.

> _Grounded in Snapshots 1–3 and the user research notes and bug reports, all in `00-scenario/evidence.md`. **No interview or bug report mentions compliance,** and the data never says what the Compliance Checklist contains. Both gaps are tested in the 2-week baseline._

## 2. The strategic crisis

> If we do nothing for 12 months, we lose the enterprise accounts that bought RouteLogic for its depth, because the frontline finds it too slow to use.
> - Coordinator NPS has fallen 30 points in two years, from +18 to −12 (data: Snapshot 3).
> - 4 of 5 churning accounts cite complexity, up from 1 of 8 (data: Snapshot 3, small sample).
> - Frontline teams lose 31 min a day to manual workarounds, 3.4× more than two years ago (data: Snapshot 3).
> - "The daily driver experience is dragging down adoption and now renewal is at risk" (data: UXR-10). An enterprise account is evaluating a leaner competitor that "just does routing well" (data: UXR-04).
>
> The slowest step in the coordinator's day is compliance: 14.6 min against a 3-min benchmark, nearly 5× (data: Snapshot 2). The course calls it "the primary driver" of the 31 min (data: Snapshot 2 caption; the data doesn't break the 31 min down by step). It's also depth managers value: they rate Compliance 3.9 (data: Snapshot 3). So the fix has to cut the frontline's effort, not the capability.

## 3. The moment of misery

> Logging compliance takes 14.6 min against a 3-min benchmark, only 48% of coordinators get that far in the app, and they rate it 2.2 out of 5 (data: Snapshots 2–3).
>
> - **It's daily core work,** not a side feature: 77% of coordinators and 64% of drivers use the Compliance Checklist every day (data: Snapshot 1).
> - **No interview or bug report describes it,** so there's no quote (data: `evidence.md`). The evidence is behaviour: time, reach and satisfaction.
> - **What coordinators do instead isn't in the data.** 52% don't reach the step in the app (data: Snapshot 2); whether they log compliance elsewhere or skip it is the first question for the baseline interviews.

## 4. Problem hook

> We must stop enterprise accounts churning over complexity by cutting the coordinator's 14.6-minute compliance step in half, so coordinators get time back on the step they use daily and rate lowest, without losing the compliance depth managers value.

## 5. Value proposition

> For **dispatch coordinators at regional delivery fleets**, we will **open each compliance check with every item's last answer already filled in, so they confirm "no change" in one tap and edit only the exceptions** because **a step they repeat every day takes nearly 5× the benchmark, and complexity is now the reason accounts churn**.

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. Coordinator NPS fell 30 points and 4 of 5 churning accounts cite complexity (data: Snapshot 3). A renewal is at risk (data: UXR-10), and an enterprise account is evaluating a rival (data: UXR-04). **Caveats:** the churn figures are very small samples, and the data doesn't show that compliance time causes churn. The course links compliance to the 31 min (data: Snapshot 2 caption), and Snapshot 3 shows the 31 min and the churn reasons side by side. |
| Is the moment of misery systemic, or just an edge case? | Systemic. 77% of coordinators use the checklist daily (data: Snapshot 1), it takes nearly 5× the benchmark (data: Snapshot 2), and it's the frontline's weakest daily-used cluster, 2.2 for coordinators (data: Snapshot 3). **Caveat:** there's no quote, and the data never says what the checklist contains. **To verify:** during the 2-week baseline, go through the checklist with coordinators in the 3 pilot accounts, time the step, and ask where the 52% who don't reach it in the app log compliance. |
| Does the value proposition actually remove the obstacle? | If enough items carry over from one check to the next, yes: unchanged items take one tap instead of being re-entered. If few carry over, it can't reach −50%, so we re-scope before building, with the driver's stop close-out as the fallback. **Risks:** one-tap "no change" invites rubber-stamping, so the share of checks with at least one issue flagged must not fall below the baseline (guardrail, target); Core Dispatch CSAT stays ≥4.0 (guardrail, target). **Out of scope:** shift handoff (B3), the daily report (B2), route assignment, and the driver's stop close-out (runner-up, data: BUG-2055, UXR-01). |

## 7. Finalized hypothesis

> Based on data showing coordinators spend 14.6 min on compliance checks against a 3-min benchmark, with only 48% reaching the step in the app (data: Snapshot 2) and a CSAT of 2.2 (data: Snapshot 3), I believe that a compliance checklist that opens with each item's last answer, so coordinators confirm "no change" in one tap and edit only the exceptions, will give dispatch coordinators time back on the step they use daily and rate lowest. This will be measured by a 50% reduction in average compliance-check time per coordinator (14.6 → ≤7.3 min, target), with in-app reach rising from 48% to ≥65% (target). I will protect Core Dispatch CSAT (≥4.0 for drivers and coordinators, target) and the share of checks with at least one issue flagged (no fall below the baseline, target), and will make a go/no-go decision after a 4-week pilot on 3 accounts (project constraint), following a 2-week baseline.

## Link to full artifact

_[link to your Problem Hook Builder export]_
