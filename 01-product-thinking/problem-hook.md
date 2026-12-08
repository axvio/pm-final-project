# Problem Hook & Value Proposition: RouteLogic Velocity · v0.3

> **v0.3. Previous version: [problem-hook-v0.2.md](./problem-hook-v0.2.md).** It moves the initiative from the pre-departure vehicle check (rested on v0.2-A1, with no interview or bug report behind it) to **one-tap stop close-out**. That's the largest pool of lost time in the [Step 1 sizing](../PLAN.md) and the top frontline complaint (data: BUG-2055).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set.

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

It's close to my day job (fulfilment and replenishment planning at scale), so I can judge a usability crisis in an ops tool from experience.

> _Grounded in the user research notes (UXR-01–12), bug reports (BUG-2031–2090) and Snapshots 1–3, all in `00-scenario/evidence.md`. No Snapshot measures stop close-out, so the 2-week baseline has to._

## 2. The strategic crisis

> If we do nothing for 12 months, we lose the enterprise accounts that bought RouteLogic for its reporting, because the frontline won't use it.
> - Coordinator NPS has fallen 30 points in two years, from +18 to −12 (data: Snapshot 3).
> - 4 of 5 churning accounts cite complexity, up from 1 of 8 (data: Snapshot 3, small sample).
> - Frontline teams lose 31 min a day to manual workarounds, 3.4× more than two years ago (data: Snapshot 3).
> - "The daily driver experience is dragging down adoption and now renewal is at risk" (data: UXR-10). An enterprise account is evaluating a leaner competitor (data: UXR-04).
> - All 7 drivers in the focus group said speed of the core actions matters more than any new feature (data: UXR-12).
>
> The most frequent core action is closing out a stop. It takes 3 taps on 3 screens (data: BUG-2055) and happens at every stop: about 30,000 times a day for 1,000 drivers (assumptions: A3, A5), or **700 h of driver time a month** (assumptions: A4, A6).

## 3. The moment of misery

> "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (data: UXR-01, Diego, driver, 3 yrs)
>
> - **The driver** repeats this at every stop, so a few seconds become a large share of the day. BUG-2055 calls it the top frontline complaint and says it drives off-platform workarounds (data).
> - **The coordinator** gets texts instead of status updates, and the board shows "in progress" for stops delivered an hour ago: "I can't trust the board" (data: UXR-09, BUG-2072). That the slow close-out feeds this is an (assumption, see PLAN.md golden thread), to be shown in the baseline.

## 4. Problem hook

> We must stop enterprise accounts churning over complexity by making "mark delivered" a single tap at the doorstep, so drivers close out every stop in the app instead of texting the dispatcher, and coordinators get a board they can trust.

## 5. Value proposition

> For **delivery drivers at regional fleets, and the dispatch coordinators who track them**, we will **let drivers close out a stop with one tap from the stop screen, with the proof-of-delivery photo still captured in the same flow** because **three screens at a doorstep, repeated at every stop, push drivers to text the dispatcher instead, which costs drivers time and leaves coordinators with a board they can't trust**.

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. Coordinator NPS fell 30 points and 4 of 5 churning accounts cite complexity (data: Snapshot 3). A renewal is at risk because of driver adoption (data: UXR-10). **Caveat:** the churn figures are very small samples, and the link from close-out to churn is (assumption, see PLAN.md). |
| Is the moment of misery systemic, or just an edge case? | Systemic. Every stop needs a close-out, so every driver hits it all day, and it's the top frontline complaint (data: BUG-2055), and all 7 drivers in the focus group ranked core-action speed first (data: UXR-12). **Caveat:** the size, 4 s per stop or 700 h a month, rests on assumption A6. **To verify:** time 5 drivers on the current flow against a one-tap prototype. If the saving is 1 s or less, it drops to 175 h a month and we go back to Step 1. |
| Does the value proposition actually remove the obstacle? | For the driver, yes: it removes two screens from every stop. For the coordinator, only partly. Drivers may still text if dashboard status lags 20–60 min (data: BUG-2072), which this change doesn't fix. **Risks:** one tap mustn't skip the photo, so the proof-of-delivery capture rate is a guardrail (target); photo uploads failing silently (data: BUG-2061) stays a separate problem. **Out of scope for now:** "start route" buried (data: BUG-2079; possible extension later), dispatcher–driver sync and routing quality. |

## 7. Finalized hypothesis

> Based on data showing that "mark delivered" takes 3 taps on 3 screens and is the top frontline complaint (data: BUG-2055), that drivers text the dispatcher instead (data: UXR-01), and that all 7 drivers in the focus group put core-action speed first (data: UXR-12), and on the assumption that this costs 4 s per stop, or 700 h of driver time a month across 1,000 drivers (assumptions: A3–A6), I believe that a one-tap close-out from the stop screen, with the proof-of-delivery photo kept in the flow, will let drivers close out every stop in the app instead of texting the dispatcher. This will be measured by close-out time per stop (target set after the 2-week baseline). I will protect Core Dispatch CSAT (≥4.0, target) and the proof-of-delivery capture rate (no drop, target), and will make a go/no-go decision after a 4-week pilot on 3 accounts (project constraint), following a 2-week baseline.

## Link to full artifact

_[link to your Problem Hook Builder export]_
