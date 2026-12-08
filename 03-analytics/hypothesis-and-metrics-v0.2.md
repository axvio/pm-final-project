# Hypothesis & Success Metrics (Module 3) · v2: pre-departure check

> **v2. Previous version: [hypothesis-and-metrics-v0.1.md](./hypothesis-and-metrics-v0.1.md).** v0.1 targeted proof-of-delivery compliance. The source data never defines the Compliance Checklist, and the funnel places it right after route assignment, so v2 reinterprets it as a **pre-departure vehicle check**.
>
> **Labelling rule:** every number is marked **(data: source)** if it comes from the input data, or **(target)** / **(assumption)** if it's ours.

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Two linked roles. The **driver** does the pre-departure walk-around of the vehicle before each route. The **dispatch coordinator** needs to know each vehicle's current state before releasing it, and logs compliance.
- **Goal , what this user is ultimately trying to achieve:** Send every vehicle out in a known, safe condition, without anyone having to reconstruct its state from scratch.
- **Friction / moment of misery , the specific pain blocking their goal:** Nobody has the vehicle's last known state in one place. Drivers check on paper or from memory and only speak up when something is wrong, so the coordinator has to dig up the truck's previous state before signing off compliance (assumption A1).
- **Current workaround , the external tool or manual process they rely on (M2):** A paper checklist (or memory) for the walk-around, ad-hoc photos and chat messages when there's damage, and silence otherwise (assumption A1). The paper habit mirrors UXR-12 (5 of 7 drivers keep a paper manifest, data: UXR-12), though that quote is about route manifests, not vehicle checks.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must stop enterprise accounts churning over complexity by making the pre-departure vehicle check a fast, mobile step that carries each vehicle's state from one route to the next, so coordinators stop reconstructing it from paper, photos and chat.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For drivers and dispatch coordinators at regional delivery fleets, we will turn the pre-departure check into a quick mobile walk-around that starts from the vehicle's last known state and flags only what changed, with damage marked on a van diagram, because when "no news" is the only signal, coordinators lose time hunting for each truck's history and complexity becomes the reason accounts churn.

## Assumptions this version rests on
- **A1, current behaviour (assumption, from the PM):** drivers do the walk-around on a paper checklist or from memory, and skip the app checklist or tick it afterwards. They report problems ad hoc by photo or chat. Otherwise nothing is shared, and the coordinator assumes the truck is unchanged. When a check is needed, the coordinator digs up the previous state across paper, chat and the app, and that search is where the coordinator's time goes.
- **A2, effort mechanism (assumption, design logic):**
  1. The app holds each vehicle's last known state, so nobody searches for it.
  2. "No change" becomes an explicit one-tap confirmation instead of silence.
  3. Exceptions arrive structured on a damage map instead of as chat photos.
  4. The app replaces the paper sheet, so the inspection is recorded once, where it happens.
- **Evidence gap:** no interview or bug report mentions pre-departure or vehicle checks. The case rests on the Module 3 data below plus A1.

## Read your data snapshots
- **Does the low adoption confirm your persona is burdened by tools they don't use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes. Drivers barely touch Financial Reporting (3%, data: Snapshot 1) or AI ETAs (11%, data: Snapshot 1). The Compliance Checklist is used daily by 64% of drivers and 77% of coordinators (data: Snapshot 1), which places it in the frontline's core work. Under A1, "used" means opened, not that the real inspection is recorded there. Scheduling (42%, data: Snapshot 1) isn't conclusive, because it may not be a daily task.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Partly. Compliance comes straight after route assignment (data: Snapshot 2), which fits a pre-departure check before the van leaves. It takes 14.6 min against a 3.0 min benchmark (data: Snapshot 2), and only 48% of coordinators reach it (data: Snapshot 2). Under A1, the time goes on finding each truck's previous state. The data shows the gap, but not its cause.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona's friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Coordinators × Compliance (2.2, data: Snapshot 3) and Drivers × Compliance (2.8, data: Snapshot 3), against Managers at 3.9 (data: Snapshot 3). Core Dispatch is Strong for both frontline roles (4.3 and 4.1, data: Snapshot 3), so the pain isn't the dispatch board. Urgency: coordinator NPS fell from +18 to −12 (data: Snapshot 3), time lost to workarounds rose to 31 min a day (data: Snapshot 3), and 4 of 5 churning accounts cite complexity (data: Snapshot 3, small sample).

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** No interview mentions vehicle checks; this is the main evidence gap. The closest signals are the paper habit and the complexity complaints:
"Five of seven drivers keep a paper manifest 'just in case the app dies.' All seven said speed of the core actions matters more than any new feature." (UXR-12)
"My frontline people use maybe 5% of it and can't find that 5%." (UXR-04)
Current behaviour is assumption A1, to be validated by about 5 interviews and depot observation before the pilot.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:**
  - **Time:** Log Compliance Checks takes 14.6 min against a 3.0 min benchmark, a gap of +11.6 min (data: Snapshot 2).
  - **Reach:** 48% of coordinators reach the compliance step, down from 71% at route assignment (data: Snapshot 2).
  - **Daily use:** 64% of drivers and 77% of coordinators use the Compliance Checklist daily (data: Snapshot 1).
  - **Satisfaction:** compliance CSAT is 2.2 for coordinators and 2.8 for drivers (data: Snapshot 3).
  - **Urgency:** coordinator NPS fell from +18 to −12, workaround time is 31 min a day, and 4 of 5 churning accounts cite complexity (data: Snapshot 3).
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role: a dispatch coordinator who must know each vehicle's condition before releasing it, working with drivers who do the walk-around.
Goal: release every vehicle in a known, safe state without reconstructing its history.
Friction: the vehicle's last known state lives on paper, in chat photos or in people's heads, so the coordinator spends 14.6 min (data: Snapshot 2) on compliance and only 48% (data: Snapshot 2) get to it in-app. The cause is assumption A1.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** There's no carried-over record of each vehicle's state, so every pre-departure check starts from zero and every coordinator sign-off starts with a search.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers record the walk-around on mobile, starting from the vehicle's last known state and flagging only changes. Coordinators review exceptions instead of reconstructing history. That cuts the complexity behind 4 of 5 churn reasons (data: Snapshot 3) and part of the 31-min daily workaround time (data: Snapshot 3). It also gives managers an auditable vehicle history.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Average compliance-check time per coordinator falls from 14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%).
Supporting signal: in-app compliance reach rises from 48% (data: Snapshot 2) to ≥65% (target).
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:**
1. Core Dispatch CSAT for the dispatch team stays ≥4.0 (target; current 4.1, data: Snapshot 3).
2. Driver pre-departure check time stays ≤2 min median per departure (target). This stops effort from simply shifting to drivers. A paper walk-around isn't timed today, so the cap is absolute. Once depot observation gives a paper baseline, it becomes "no slower than paper".
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** A 3-week pilot on dispatch clusters covering 10% of drivers (target), about 15 working days. Each cluster is a dispatch team plus the drivers and vehicles it manages, compared with similar clusters outside the pilot.

Before launch:
- At least 2 weeks of baseline measurement for both pilot and comparison clusters: coordinator compliance time, in-app reach, and driver walk-around time from depot observation.
- About 5 interviews to validate A1.

Rules:
- **Scale:** coordinator time is down ≥50%, reach is ≥65%, and both guardrails hold.
- **Pivot:** coordinator time is down <30%, or reach doesn't move.
- **Kill:** either guardrail is breached.
- **Minimum to proceed:** a 30% reduction in coordinator time (target).
- **Pivot out before the pilot:** if the A1 interviews show the checklist isn't a vehicle check, stop and re-scope before building.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on data showing coordinators spend 14.6 min on compliance checks against a 3-min benchmark, with only 48% reaching the step and a CSAT of 2.2, and on the assumption that vehicle state lives on paper and in ad-hoc chat photos, I believe that a mobile pre-departure check that carries each vehicle's last known state across routes, so drivers confirm "no change" in one tap and flag only new damage, will let dispatch coordinators review exceptions instead of reconstructing each truck's history. This will be measured by a 50% reduction in average compliance-check time (14.6 → ≤7.3 min). I will protect the dispatch team's Core Dispatch CSAT (≥4.0) and a driver check time of ≤2 min, and will make a go/no-go decision after a 3-week pilot on dispatch clusters covering 10% of drivers, following at least 2 weeks of baseline measurement.
