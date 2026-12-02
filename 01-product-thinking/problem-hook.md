# Problem Hook & Value Proposition: RouteLogic Velocity

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 2 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

It's close to my day job (fulfilment and replenishment planning at scale), so I can judge a usability crisis in an ops tool from experience.

> _Grounded in Module 2 user research (`UXR-01`–`UXR-12`), bug reports (`BUG-2031`–`BUG-2090`) and the Module 3 data snapshots. The hook was first framed around dispatcher–driver sync. The Module 3 data showed the frontline rates Core Dispatch as Strong (CSAT 4.3 for drivers, 4.1 for coordinators), so it now targets proof-of-delivery compliance, the largest measured friction._

## 2. The strategic crisis

> If we do nothing for 12 months, we lose the enterprise accounts that bought RouteLogic for its reporting. Coordinator NPS has fallen 30 points in two years (+18 → −12), and 4 of 5 churning accounts now cite complexity, up from 1 of 8. Frontline teams lose 31 minutes a day to manual workarounds, 3.4× more than two years ago. Low adoption of the daily driver experience is already putting a renewal at risk (UXR-10), and an enterprise account is evaluating a leaner competitor (UXR-04). RouteLogic is shrinking to a back-office system of record fed by incomplete field data (_inference_).

## 3. The moment of misery

> Dispatch coordinators are forced to leave RouteLogic when they close out the day's proof of delivery. Drivers tap through three screens to mark a stop delivered, so some drivers text their dispatcher instead (UXR-01, BUG-2055). Proof photos fail silently about 35% of the time on weak signal, so drivers retake them up to three times without knowing whether any worked (UXR-07, BUG-2061). Coordinators then piece the record together from WhatsApp messages and screenshots (_inference from the workflow funnel_). Logging compliance checks takes 14.6 minutes against a 3-minute benchmark, only 48% of coordinators complete it in-app, and they rate it 2.2 out of 5.

## 4. Problem hook

> We must stop enterprise accounts churning over complexity by making proof-of-delivery compliance a fast, confirmed step inside RouteLogic, so coordinators no longer rebuild the day's record from WhatsApp messages and screenshots.

## 5. Value proposition

> For **dispatch coordinators and their drivers at regional delivery fleets**, we will **make confirming a delivery and its proof photo a single, confirmed in-app step, and halve the time coordinators spend on compliance** because **when proof of delivery is slow and fails silently, the frontline moves it to texts, coordinators lose time reconciling it, and complexity becomes the reason accounts churn**.

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. Coordinator NPS fell 30 points, 4 of 5 churning accounts cite complexity, one renewal is at risk because of driver adoption (UXR-10), and one enterprise account is evaluating a leaner competitor (UXR-04). **Caveat:** the churn figures are very small samples. **To verify:** the ARR of the at-risk accounts. |
| Is the moment of misery systemic, or just an edge case? | Systemic. The Compliance Checklist is used daily by 77% of coordinators and 64% of drivers, takes about 5× the benchmark, and fewer than half of coordinators complete it in-app. **Caveat:** the data doesn't define what the checklist contains. Treating it as proof of delivery is an assumption, and no interview mentioned compliance by name. **To verify:** what's on the checklist and where the time goes, through about 5 coordinator interviews. |
| Does the value proposition actually remove the obstacle? | Partly. One-tap completion and confirmed photo upload remove the two driver-side causes. If the checklist covers more than proof of delivery, the coordinator-side work isn't fully addressed. **Out of scope:** dispatcher–driver sync (BUG-2044, BUG-2072) and routing quality (UXR-05). Routing is a strong candidate for later: 72% of drivers use the Route Optimizer, and route assignment takes 8.2 minutes against a 4.0 benchmark. |

## 7. Finalized hypothesis

> Based on driver interviews showing delivery confirmation takes three screens and proof photos fail and get retaken three times (UXR-01, UXR-07), and on data showing coordinators spend 14.6 min on compliance checks against a 3-min benchmark, with only 48% completing them and a CSAT of 2.2, I believe that making proof-of-delivery compliance a fast, confirmed, in-app step for frontline dispatch coordinators and their drivers will result in compliance being completed inside RouteLogic instead of abandoned or moved to texts. This will be measured by a 50% reduction in average compliance-check time (14.6 → ≤7.3 min). I will protect the dispatch team's Core Dispatch CSAT (≥4.0) and will make a go/no-go decision after a 3-week pilot on dispatch clusters (each a dispatch team and its drivers) covering 10% of drivers, compared with similar clusters outside the pilot and following at least 2 weeks of baseline measurement, scaling only if time falls at least 50% and in-app completion reaches at least 65%.

## Link to full artifact

_[link to your Problem Hook Builder export]_
