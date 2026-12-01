# Problem Hook & Value Proposition: RouteLogic Velocity

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 2 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

It's close to my day job (fulfilment and replenishment planning at scale), so I can judge a usability crisis in an ops tool from experience.

> _Grounded in Module 2 user research (`UXR-01`–`UXR-12`) and bug reports (`BUG-2031`–`BUG-2090`). The evidence is qualitative. Anything marked **To verify** still needs quantitative data._

## 2. The strategic crisis

> If we do nothing for 12 months, we lose the enterprise accounts that bought RouteLogic for its reporting. Low adoption of the daily driver experience is already putting a renewal at risk (UXR-10), and an enterprise account is evaluating a leaner competitor that "just does routing well" (UXR-04). Daily execution, which is where the stickiness comes from, has already moved to WhatsApp, phone calls and paper (UXR-02, UXR-03, UXR-12). RouteLogic is shrinking to a back-office system of record, and it is likely being fed incomplete field data (_inference_).

## 3. The moment of misery

> Dispatchers and drivers are currently forced to leave RouteLogic whenever the plan changes or the signal drops. A dispatcher's reassignment takes 8–15 minutes to reach the driver, with no push alert, so the driver has already driven the wrong way (UXR-02, BUG-2044). In the other direction, a driver's completed stops take 20–60 minutes to appear on the dispatcher board (UXR-09, BUG-2072). Some completions never get recorded at all: marking a stop delivered takes three screens (UXR-01, BUG-2055), the app can crash mid-route and lose the remaining stops (UXR-03, BUG-2031), and the route goes blank without signal (UXR-06, BUG-2050). So both sides run the day on WhatsApp, texts, phone calls, screenshots and paper manifests (UXR-01, UXR-02, UXR-03, UXR-06, UXR-12), and the plan in RouteLogic stops matching what is happening on the road.

## 4. Problem hook

> We must stop enterprise accounts churning to leaner rivals by making RouteLogic the fastest and most reliable way for dispatchers and drivers to keep each other in sync during the day, so neither side needs WhatsApp, a phone call or a paper manifest to know where things stand.

## 5. Value proposition

> For **dispatchers and drivers at regional delivery fleets**, we will **make every route change and every stop completion reach the other side in near real time, and keep the driver's route working offline and through a crash** because **when the two sides can't trust what they see, the real system becomes WhatsApp and paper, and the enterprise buyer ends up renewing reporting built on data that never arrived**.

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. One renewal is explicitly at risk because of driver adoption (UXR-10), and one enterprise account is evaluating a leaner competitor (UXR-04). **To verify:** the ARR of the at-risk accounts, and whether sync, reliability or speed appear in churn and downgrade reasons. |
| Is the moment of misery systemic, or just an edge case? | Systemic in the qualitative evidence. Dispatchers run a WhatsApp group as "the real system" (UXR-02), 5 of 7 drivers keep a paper manifest (UXR-12), and the two Critical bugs both break this loop (BUG-2031, BUG-2044). **Caveats:** only 12 interviews, and how many drivers hit the crash is unknown (it needs Android 12/13 and ~40+ stops). **To verify:** the share of stops completed in-app versus off-platform, and the distribution of route sizes and devices. |
| Does the value proposition actually remove the obstacle? | Partly. Sync plus offline and crash resilience remove the main reason to keep a backup channel. **Risks:** core-action friction (UXR-01, BUG-2055, BUG-2079) also drives workarounds, so Velocity must include one-tap completion or drivers will keep texting dispatch. Routing quality (UXR-05, BUG-2068) is out of scope, and it is exactly where the competitor wins (UXR-04). |

## 7. Finalized hypothesis _(complete in Module 3)_

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Link to full artifact

_[link to your Problem Hook Builder export]_
