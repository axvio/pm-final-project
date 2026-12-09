# Hypothesis & Success Metrics (Module 3) · v0.3: the coordinator's compliance step

> **v0.3. Previous version: [hypothesis-and-metrics-v0.2.md](./hypothesis-and-metrics-v0.2.md).** v0.2 targeted the same step through a pre-departure vehicle-check story (v0.2-A1) with no interview behind it. v0.3 keeps v0.2's metric, targets and decision rules, and drops the story. A first v0.3 draft targeted the driver's stop close-out; it moved to compliance on 8 Dec 2026 ([PLAN.md](../PLAN.md), section 0).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set.

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** The dispatch coordinator who logs compliance checks every day. 77% of coordinators use the Compliance Checklist daily (data: Snapshot 1).
- **Goal , what this user is ultimately trying to achieve:** Get through the daily dispatch workflow inside RouteLogic, with compliance logged once and correctly, and get back to running the fleet.
- **Friction / moment of misery , the specific pain blocking their goal:** Logging compliance takes 14.6 min against a 3-min benchmark, only 48% of coordinators get that far in the app, and they rate it 2.2 out of 5 (data: Snapshots 2–3). No interview or bug report describes it, so there's no quote (data: `evidence.md`).
- **Current workaround , the external tool or manual process they rely on (M2):** Not in the data. The status quo to beat is the current in-app form, at 14.6 min (data: Snapshot 2). 52% of coordinators don't reach the step in the app (data: Snapshot 2); whether they log compliance elsewhere or skip it is the first question for the baseline interviews.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must stop enterprise accounts churning over complexity by cutting the coordinator's 14.6-minute compliance step in half, so coordinators get time back on the step they use daily and rate lowest, without losing the compliance depth managers value.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For dispatch coordinators at regional delivery fleets, we will open each compliance check with every item's last answer already filled in, so they confirm "no change" in one tap and edit only the exceptions, because a step they repeat every day takes nearly 5× the benchmark, and complexity is now the reason accounts churn.

## Read your data snapshots

**Verdict: the Snapshots confirm the step and size the pain, but don't explain its cause.** All three point at compliance for coordinators, and it passes the course's pivot check. Why it takes 14.6 min, and what the checklist contains, the data doesn't say.

- **Does the low adoption confirm your persona is burdened by tools they don't use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:**
  - **The burden is a tool they must use, not one they ignore.** 77% of coordinators use the Compliance Checklist daily, behind only the Live Dispatch Board (91%) and the Route Optimizer (85%) (data: Snapshot 1).
  - **The unused tools are real noise,** but not this friction: coordinators barely touch Financial Reporting (8%) or AI Predictive ETAs (23%) (data: Snapshot 1). That matches "my frontline people use maybe 5% of it" (data: UXR-04).
  - **Scheduling (42%) doesn't map** to our moment of misery, and the data doesn't say why the other 58% don't use it.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:**
  - **Yes, on time and reach.** Compliance is the largest time gap in the coordinator's day: 14.6 min against 3.0, +11.6 min or nearly 5× (data: Snapshot 2). Reach falls from 71% to 48% at the step, tied for the largest drop in the funnel (data: Snapshot 2).
  - **The course calls it "the primary driver"** of the 31 min a day lost to workarounds (data: Snapshot 2 caption). The data doesn't break the 31 min down by step, so we quote it as the course's reading.
  - **Caveat:** the course's signal "69% of Coordinators abandon the workflow after Route Assignment" doesn't match its own funnel: 69% is 100% − 31% (the handoff reach). The drop from route assignment to compliance is 23 points (data: `evidence.md`).
  - **Not in the data:** why the step takes 14.6 min, and what the 52% who don't reach it in the app do instead.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona's friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:**
  - **Coordinators × Compliance: 2.2, Weak** (data: Snapshot 3). Drivers rate it 2.8, also Weak. It passes the course's pivot check: the persona isn't satisfied (green) on this cluster (data: Module 3 guide).
  - **Managers rate Compliance 3.9** (data: Snapshot 3), so it's depth to keep while cutting the effort.
  - **Coordinators rate Core Dispatch 4.1, Strong** (data: Snapshot 3): that's what the change must not damage, so it's our first guardrail.
  - **Urgency:** coordinator NPS fell from +18 to −12, workaround time rose 3.4× to 31 min a day, and 4 of 5 churning accounts cite complexity (data: Snapshot 3, small sample). A renewal is at risk (data: UXR-10).

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** There's no quote: no interview or bug report mentions compliance (data: `evidence.md`). The qualitative evidence supports the crisis, not the step:
  - "My frontline people use maybe 5% of it and can't find that 5%. We're evaluating a leaner competitor that just does routing well." (data: UXR-04)
  - "Every update adds a button. Nothing gets removed." (data: UXR-11)
  - "The daily driver experience is dragging down adoption and now renewal is at risk." (data: UXR-10)

  The baseline interviews in the 3 pilot accounts are the first chance to get a quote on the step itself.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:**
  - **Time:** 14.6 min against a 3.0-min benchmark, nearly 5× (data: Snapshot 2).
  - **Reach:** 48% of coordinators get to the step in the app, down from 71% at route assignment (data: Snapshot 2).
  - **Use:** 77% of coordinators and 64% of drivers use the checklist daily (data: Snapshot 1).
  - **Satisfaction:** CSAT 2.2 for coordinators, 2.8 for drivers (data: Snapshot 3).
  - **Size:** 97–156 h of coordinator time a month over benchmark (data: Snapshots 1–2; assumptions: A1, A4, A5).
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:**
  - **Role:** the dispatch coordinator who logs compliance checks every day (data: Snapshot 1).
  - **Goal:** get through the daily workflow in the app, with compliance logged once and correctly.
  - **Friction:** 14.6 min against 3.0, 48% reach, CSAT 2.2 (data: Snapshots 2–3). Confirmed by all three Snapshots, not by interviews or bug reports, which don't mention it.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Logging compliance takes 14.6 min, nearly 5× the benchmark, on a step 77% of coordinators do every day (data: Snapshots 1–2).
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:**
  - **Behaviour change:** coordinators confirm unchanged items in one tap and spend their time on the exceptions, and more of them finish compliance in the app.
  - **Coordinator time:** 61–98 h a month back across 50 coordinators at target (7.3 min × 21 days × 48–77% reach; assumptions: A1, A4, A5).
  - **Managers:** more complete compliance records in the app, the depth they rate 3.9 (data: Snapshot 3).
  - **Retention:** complexity is the top churn reason (4 of 5, data: Snapshot 3), and coordinator NPS fell 30 points (data: Snapshot 3). A faster daily step answers both, but the data doesn't show that compliance time causes churn. The 4-week pilot shows the leading signals (time and reach), not churn.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** **Average compliance-check time per coordinator**, from opening the check to submitting it: 14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%, carried over from v0.2).
  Supporting signal: in-app reach of the compliance step, from 48% (data: Snapshot 2) to ≥65% (target).
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:**
  1. **Core Dispatch CSAT ≥4.0** for drivers and coordinators (target; current 4.3 and 4.1, data: Snapshot 3).
  2. **The share of checks with at least one issue flagged doesn't fall below the baseline** (target). One-tap "no change" invites rubber-stamping; a drop would mean checks got faster by getting worse.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:**
  - **Before building (during the baseline):** go through the checklist with coordinators in the 3 pilot accounts: which items it holds, and how many carry over from one check to the next. Ask where the 52% who don't reach it in the app log compliance. **If few items carry over,** B1 can't reach −50%: re-scope before building, with the driver's stop close-out as the fallback.
  - **Baseline:** 2 weeks of compliance-check time, in-app reach and flagged-issue share, in the 3 pilot accounts and in similar accounts outside the pilot.
  - **Pilot:** 4 weeks on 3 accounts (project constraint), compared with the similar accounts over the same weeks, or before and after if there are none. The course offers both when there's too little traffic for an A/B test (data: Class 3 notes). Team: 2 engineers, 1 designer, 1 CS lead (project constraint).
  - **Scale:** coordinator time down ≥50%, reach ≥65%, and both guardrails hold (target).
  - **Iterate:** time down 30–50% with both guardrails holding: keep the pilot running or sharpen the pre-fill before scaling (target).
  - **Pivot:** time down <30%, or reach doesn't move (target).
  - **Kill:** either guardrail is breached (target).
  - **Minimum to proceed:** −30% coordinator time (target).
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on data showing coordinators spend 14.6 min on compliance checks against a 3-min benchmark, with only 48% reaching the step in the app (data: Snapshot 2) and a CSAT of 2.2 (data: Snapshot 3), I believe that a compliance checklist that opens with each item's last answer, so coordinators confirm "no change" in one tap and edit only the exceptions, will give dispatch coordinators time back on the step they use daily and rate lowest. This will be measured by a 50% reduction in average compliance-check time per coordinator (14.6 → ≤7.3 min, target), with in-app reach rising from 48% to ≥65% (target). I will protect Core Dispatch CSAT (≥4.0 for drivers and coordinators, target) and the share of checks with at least one issue flagged (no fall below the baseline, target), and will make a go/no-go decision after a 4-week pilot on 3 accounts (project constraint), following a 2-week baseline.

## Success metrics

| Metric | Type | Baseline | Target | Why it matters |
|---|---|---|---|---|
| Coordinator time lost to manual workarounds, per day | North star (output, lagging) | 31 min (data: Snapshot 3) | Set after the 2-week baseline | The outcome coordinators feel; the course calls compliance its "primary driver" (data: Snapshot 2 caption) |
| Average compliance-check time per coordinator | Leading indicator (input) | 14.6 min (data: Snapshot 2) | ≤7.3 min (target) | What B1 moves directly |
| In-app reach of the compliance step | Leading indicator (input) | 48% (data: Snapshot 2) | ≥65% (target) | Complete records for managers |
| Core Dispatch CSAT, drivers and coordinators | Guardrail | 4.3 and 4.1 (data: Snapshot 3) | ≥4.0 (target) | Protects the only cluster the frontline rates Strong |
| Share of checks with at least one issue flagged | Guardrail | From the 2-week baseline | No fall below the baseline (target) | Catches checks that get faster by getting worse |
