# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Dispatcher + Mid-Route Driver
- **Goal , what this user is ultimately trying to achieve:** Stay in sync and run routes effectively
- **Friction / moment of misery , the specific pain blocking their goal:** The communication breaks in both direction. The dispatcher can't reassign quickly and doesn't always have a real-time update on deliveries
- **Current workaround , the external tool or manual process they rely on (M2):** Whatsapp group and screenshotting
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must stop enterprise accounts churning to leaner rivals by making RouteLogic the fastest and most reliable way for dispatchers and drivers to keep each other in sync during the day, so neither side needs WhatsApp, a phone call or a paper manifest to know where things stand.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For dispatchers and drivers at regional delivery fleets, we will make every route change and every stop completion reach the other side in near real time, and keep the driver's route working offline and through a crash. When the two sides can't trust what they see, the real system becomes WhatsApp and paper, and the enterprise buyer ends up renewing reporting built on data that never arrived.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** yes, they are burdened by features they don't need. And the scheduling shift module is not used a lot but maybe it's not needed every day for every driver so it's not conclusive.
Also, high adoption, doesn't mean they use it, they could be forced to use it for the reporting layer.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** yes, because they don't get the data in the app (whatsapp & screenshots), it takes a lot of time to complete the next steps of the funnel (compliance checks) - they need to reconsolidate all those whatsapp mesages.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** The friction is about compliance, which can be about confirming the deliveries and photo upload.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** "To mark a stop delivered I tap through three screens… I've started just texting my dispatcher instead." (UXR-01, driver)
"Proof-of-delivery photos take forever to upload and half fail. Drivers don't know if it worked, so they retake three times." (UXR-07, warehouse lead)
Backed by BUG-2055 (3-tap completion) and BUG-2061 (about 35% of photo uploads fail silently).
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Time: Log Compliance Checks takes 14.6 min against a 3.0 min benchmark, a gap of 11.6 min, nearly 5× the benchmark.
Completion: only 48% of coordinators complete compliance, down from 71% at route assignment.
Satisfaction: compliance CSAT is 2.2 for coordinators and 2.8 for drivers, against 3.9 for managers.
Urgency: coordinator NPS fell from +18 to −12, workaround time is 31 min a day, and 4 of 5 churning accounts cite complexity.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role: a frontline dispatch coordinator who logs compliance for every stop, working with drivers who produce the proof.
Goal: close every stop with valid proof of delivery inside RouteLogic, without chasing drivers.
Friction: confirming deliveries and photos is slow and unreliable. Drivers tap through three screens and photos fail silently, so coordinators spend 14.6 min a day on compliance and more than half don't finish it in-app.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Proof-of-delivery compliance (confirming the stop and its photo) is slow and fails silently, so coordinators and drivers abandon it or move it to texts.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers and coordinators complete delivery confirmation and photo proof in-app as part of the stop, not as a separate admin task. That cuts the 31-minute daily time tax and the complexity complaint behind 4 of 5 churn reasons. It protects enterprise renewals (UXR-10) and makes the reporting customers pay for complete.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Median compliance-check time per coordinator falls from 14.6 to ≤7.3 min (−50%).
Supporting signal: first-attempt photo upload success rises from about 65% to ≥95% (the baseline is from BUG-2061).
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Manager Compliance CSAT stays ≥3.9
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** A 6-week pilot with a few accounts, about 30 working days of the daily workflow.

Scale: time is down at least 50%, completion is at least 65%, and the guardrails hold.
Pivot: time is down less than 30%, or completion doesn't move.
Kill: a guardrail is breached.
Minimum threshold to proceed: a 30% time reduction, in line with the Velocity pilot's +34%.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on driver interviews showing delivery confirmation takes three screens and proof photos fail and get retaken three times (UXR-01, UXR-07), and on data showing coordinators spend 14.6 min on compliance checks against a 3-min benchmark, with only 48% completing them and a CSAT of 2.2, I believe that making proof-of-delivery compliance a fast, confirmed, in-app step for frontline dispatch coordinators and their drivers will result in compliance being completed inside RouteLogic instead of abandoned or moved to texts. This will be measured by a 50% reduction in median compliance-check time (14.6 → ≤7.3 min). I will protect Manager Compliance CSAT (≥3.9) and will make a go/no-go decision after a 6-week pilot, scaling only if time falls at least 50% and in-app completion reaches at least 65%.
