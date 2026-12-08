# Problem Hook & Value Proposition: RouteLogic Velocity · v2

> **v2. Previous version: [problem-hook-v0.1.md](./problem-hook-v0.1.md).** It moves the initiative from proof-of-delivery compliance to a **mobile pre-departure vehicle check**. The source data never says what the Compliance Checklist contains. The funnel places compliance right after route assignment, and 64% of drivers use the checklist daily (data: Snapshot 1), which fits a check done before the van leaves.
>
> **Labelling rule:** **(data: source)** = input data, **(target)** / **(assumption)** = ours.

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

It's close to my day job (fulfilment and replenishment planning at scale), so I can judge a usability crisis in an ops tool from experience.

> _Grounded in Module 2 research (`UXR-01`–`UXR-12`, `BUG-2031`–`BUG-2090`) and the Module 3 data snapshots. **No interview or bug report mentions vehicle or pre-departure checks.** The behavioural story below is assumption A1, to be validated before the pilot._

## 2. The strategic crisis

> If we do nothing for 12 months, we lose the enterprise accounts that bought RouteLogic for its reporting.
> - Coordinator NPS has fallen 30 points in two years, from +18 to −12 (data: Snapshot 3).
> - 4 of 5 churning accounts cite complexity, up from 1 of 8 (data: Snapshot 3, small sample).
> - Frontline teams lose 31 min a day to manual workarounds, 3.4× more than two years ago (data: Snapshot 3).
> - A renewal is at risk because of driver adoption (data: UXR-10), and an enterprise account is evaluating a leaner competitor (data: UXR-04).
>
> If vehicle checks stay on paper and in chat, RouteLogic can't show an auditable vehicle history, even though it sells itself on compliance (data: scenario brief, "global shipping compliance").

## 3. The moment of misery

> Before a van leaves, nobody has its last known state in one place (assumption A1).
> - **The driver** walks around it with a paper checklist or from memory, and only sends a photo or chat message if something is wrong. Silence means "same as before".
> - **The coordinator** has to dig up the truck's previous state across paper, chat and the app before signing off compliance.
>
> That step takes 14.6 min against a 3-min benchmark (data: Snapshot 2), only 48% of coordinators reach it in-app (data: Snapshot 2), and coordinators rate it 2.2 out of 5 (data: Snapshot 3).

## 4. Problem hook

> We must stop enterprise accounts churning over complexity by making the pre-departure vehicle check a fast, mobile step that carries each vehicle's state from one route to the next, so coordinators stop reconstructing it from paper, photos and chat.

## 5. Value proposition

> For **drivers and dispatch coordinators at regional delivery fleets**, we will **turn the pre-departure check into a quick mobile walk-around that starts from the vehicle's last known state and flags only what changed, with damage marked on a van diagram** because **when "no news" is the only signal, coordinators lose time hunting for each truck's history and complexity becomes the reason accounts churn**.

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. Coordinator NPS fell 30 points (data: Snapshot 3), 4 of 5 churning accounts cite complexity (data: Snapshot 3), and a renewal is at risk (data: UXR-10). **Caveat:** the churn figures are very small samples. |
| Is the moment of misery systemic, or just an edge case? | The *step* is systemic: 64% of drivers and 77% of coordinators use the checklist daily (data: Snapshot 1), and it takes about 5× the benchmark (data: Snapshot 2). The *cause*, state living on paper and in chat, is assumption A1, with no interview behind it. **To verify:** about 5 driver and coordinator interviews plus depot observation, covering whether a paper checklist exists, how long the walk-around takes, and how coordinators find a truck's previous state. |
| Does the value proposition actually remove the obstacle? | If A1 holds, yes. A carried-over vehicle state removes the search, and one-tap "no change" removes the silence. **Risk:** effort could simply shift to drivers, which is why driver check time (≤2 min median, target) is a guardrail. **Out of scope:** route assignment (8.2 vs 4.0 min, data: Snapshot 2), dispatcher–driver sync and routing quality. |

## 7. Finalized hypothesis

> Based on data showing coordinators spend 14.6 min on compliance checks against a 3-min benchmark, with only 48% reaching the step and a CSAT of 2.2, and on the assumption that vehicle state lives on paper and in ad-hoc chat photos, I believe that a mobile pre-departure check that carries each vehicle's last known state across routes, so drivers confirm "no change" in one tap and flag only new damage, will let dispatch coordinators review exceptions instead of reconstructing each truck's history. This will be measured by a 50% reduction in average compliance-check time (14.6 → ≤7.3 min). I will protect the dispatch team's Core Dispatch CSAT (≥4.0) and a driver check time of ≤2 min, and will make a go/no-go decision after a 3-week pilot on dispatch clusters covering 10% of drivers, following at least 2 weeks of baseline measurement.

## Link to full artifact

_[link to your Problem Hook Builder export]_
