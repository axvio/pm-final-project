# Hypothesis & Success Metrics (Module 3) · v0.3: one-tap stop close-out

> **v0.3. Previous version: [hypothesis-and-metrics-v0.2.md](./hypothesis-and-metrics-v0.2.md).** v0.2 targeted a pre-departure vehicle check that rested on v0.2-A1, with no interview behind it. v0.3 targets the problem chosen in Step 1: "mark delivered" takes 3 taps on 3 screens (data: BUG-2055).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set.

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** The **delivery driver** (Diego, 3 yrs, data: UXR-01) is primary. Closes out about 30 stops a day (assumption: A3). The **dispatch coordinator** is secondary and relies on drivers' status updates (data: UXR-09).
- **Goal , what this user is ultimately trying to achieve:** Record each delivery once, with proof, and move on to the next stop without a follow-up text or call.
- **Friction / moment of misery , the specific pain blocking their goal:** Closing out a stop takes 3 taps on 3 screens, with no single-tap completion (data: BUG-2055), in the rain, at a doorstep, with a package in one hand (data: UXR-01).
- **Current workaround , the external tool or manual process they rely on (M2):** Texting the dispatcher instead of closing out in the app (data: UXR-01). BUG-2055 says the flow "drives off-platform workarounds" (data). Dispatch runs a WhatsApp group as "the real system" (data: UXR-02).
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must stop enterprise accounts churning over complexity by making "mark delivered" a single tap at the doorstep, so drivers close out every stop in the app instead of texting the dispatcher, and coordinators get a board they can trust.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For delivery drivers at regional fleets, and the dispatch coordinators who track them, we will let drivers close out a stop with one tap from the stop screen, with the proof-of-delivery photo still captured in the same flow, because three screens at a doorstep, repeated at every stop, push drivers to text the dispatcher instead, which costs drivers time and leaves coordinators with a board they can't trust.

## Read your data snapshots

**Verdict: the Snapshots neither confirm nor contradict the hook.** None of them measures stop close-out, so the Step 1 gap stands and the 2-week baseline must fill it. Nothing here triggers the gate back to Step 1.

- **Does the low adoption confirm your persona is burdened by tools they don't use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:**
  - **Yes, for drivers.** They cluster on 3 features: Live Dispatch Board 88%, Route Optimizer 72%, Compliance Checklist 64% (data: Snapshot 1). They barely touch the rest: Shift Scheduling 15%, AI Predictive ETAs 11%, Financial Reporting 3% (data: Snapshot 1). That matches "Every update adds a button" (data: UXR-11) and "my frontline people use maybe 5% of it" (data: UXR-04).
  - **Scheduling (42%) doesn't map.** It's a coordinator figure (data: Snapshot 1), and our moment of misery is a driver's close-out.
  - **Gap:** Snapshot 1 has no row for close-out, so it can't show how drivers use it.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:**
  - **No direct match.** Snapshot 2 tracks the coordinator's daily workflow (data: Snapshot 2), not a driver's stops, so it can't show the 3-screen close-out or the switch to texting.
  - **Indirect link:** coordinators lose 31 min a day to manual workarounds (data: Snapshot 3). How much of that comes from drivers texting instead of closing out isn't in the data. Our working view is that some of it does (assumption, see PLAN.md golden thread); the baseline tests it.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona's friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:**
  - **No cell maps directly.** The heatmap has no close-out cluster.
  - **Drivers rate Core Dispatch Strong** (4.3, data: Snapshot 3). We read Core Dispatch as not covering one-tap close-out (assumption: A12). So that score doesn't mean drivers are satisfied with close-out. It stays our guardrail, so the change mustn't damage what already works.
  - **Drivers' red cells** are Reporting 1.1 and Scheduling 1.9 (data: Snapshot 3). No driver interview note or bug report is about either (data: `evidence.md`).
  - **Urgency:** coordinator NPS fell from +18 to −12, workaround time rose 3.4× to 31 min a day, and 4 of 5 churning accounts cite complexity (data: Snapshot 3, small sample). A renewal is at risk because of driver adoption (data: UXR-10).

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:**
  "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (data: UXR-01)
  BUG-2055 calls it the top frontline complaint (data). All 7 drivers in the focus group said speed of the core actions matters more than any new feature (data: UXR-12).
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:**
  - **No Snapshot measures close-out.** This is the main evidence gap.
  - **Size (assumptions):** about 4 s extra per stop (assumption: A6) × 30 stops a day (assumption: A3) × 1,000 drivers (assumption: A5) × 21 days (assumption: A4) = **700 h of driver time a month**. Each second is worth 175 h a month.
  - **Context (data):** 31 min a day lost to workarounds, coordinator NPS −12, 4 of 5 churning accounts cite complexity (data: Snapshot 3).
  - **To confirm before building:** time 5 drivers on 3 versions (A6 test): the current 3-tap flow, a one-tap button, and an arrival alert that opens that stop's "Delivered" button when the driver reaches the stop. Then measure close-out time per stop over the 2-week baseline.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:**
  - **Role:** delivery driver (data: UXR-01), with the dispatch coordinator as secondary user (data: UXR-09).
  - **Goal:** record each delivery once, with proof, and move on.
  - **Friction:** 3 taps on 3 screens at every stop (data: BUG-2055). Confirmed by interviews and bug reports, not by the Snapshots, which don't measure it.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Closing out a delivery takes 3 taps on 3 screens at the doorstep (data: BUG-2055), so drivers text the dispatcher instead of recording it in the app (data: UXR-01).
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:**
  - **Behaviour change:** drivers close out every stop in the app, in one tap with the photo, instead of texting the dispatcher.
  - **Driver time:** up to 700 h a month back across 1,000 drivers (assumptions: A3–A6).
  - **Coordinator:** fewer texts to reconcile and a board that matches reality. That's an (assumption, see PLAN.md golden thread), and dashboard lag (data: BUG-2072) stays open.
  - **Retention:** daily driver experience is the stated renewal risk (data: UXR-10), and complexity is the top churn reason (data: Snapshot 3). Visibly faster core actions answer both. That this cuts churn is an (assumption) the 4-week pilot can't prove; it shows adoption, which is the leading signal.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** **Close-out time per stop**, from arriving at the stop screen to the stop showing as delivered, with the photo. Baseline from the 2-week baseline (target set after the baseline). The scale bar below is a saving of at least 4 s per stop (target, proposed, tied to assumption A6).
  Supporting signal: share of stops closed out in the app by the driver (target set after the baseline). It shows whether texting goes down.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:**
  1. **Core Dispatch CSAT ≥4.0** for drivers and coordinators (target; current 4.3 and 4.1, data: Snapshot 3).
  2. **Proof-of-delivery capture rate doesn't drop** from the baseline (target). One tap mustn't skip the photo. Measured as photos captured, not uploaded, because uploads fail on weak signal for reasons outside this change (data: BUG-2061).
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:**
  - **Before building:** the A6 timing test with 5 drivers. If the saving is 1 s per stop or less, go back to Step 1 (PLAN.md gate).
  - **Baseline:** 2 weeks of close-out time per stop, photo capture rate and the share of stops closed in the app, in the 3 pilot accounts (and comparison accounts where data allows).
  - **Pilot:** 4 weeks on 3 accounts (project constraint), compared with each account's own baseline and, where data allows, with similar accounts outside the pilot. Whole accounts let us see the coordinator effect too. Team: 2 engineers, 1 designer, 1 CS lead (project constraint).
  - **Scale:** saving ≥4 s per stop and both guardrails hold (target, proposed: the A6 estimate).
  - **Pivot:** saving between 1 s and 4 s. Extend to "start route" (BUG-2079), the same users with the same cause, to reach a worthwhile pool of time.
  - **Kill:** saving ≤1 s per stop, or either guardrail is breached.
  - **Minimum to proceed:** more than 1 s saved per stop (PLAN.md gate).
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on data showing that "mark delivered" takes 3 taps on 3 screens and is the top frontline complaint (data: BUG-2055), that drivers text the dispatcher instead (data: UXR-01), and that all 7 drivers in the focus group put core-action speed first (data: UXR-12), and on the assumption that this costs 4 s per stop, or 700 h of driver time a month across 1,000 drivers (assumptions: A3–A6), I believe that a one-tap close-out from the stop screen, with the proof-of-delivery photo kept in the flow, will let drivers close out every stop in the app instead of texting the dispatcher. This will be measured by close-out time per stop, from the 2-week baseline (target set after the baseline). I will protect Core Dispatch CSAT (≥4.0, target) and the proof-of-delivery capture rate (no drop, target), and will make a go/no-go decision after a 4-week pilot on 3 accounts (project constraint), following a 2-week baseline.
