# v0.3 plan: from a blank page to a prototype

> RouteLogic, Scenario 2 (B2B).
>
> **Labels:**
> - **(data: source):** course input data.
> - **(assumption):** ours, not yet validated.
> - **(target):** a goal we set.
> - Unlabelled statements are PM judgement.

## 1. What the repo has, and what it's missing

| Input | Where | Status |
|---|---|---|
| Scenario brief | `00-scenario/Scenario2.txt` | In the repo |
| Working rules | `.github/copilot-instructions.md` | In the repo |
| Interview notes UXR-01–12, bug reports BUG-2031–2090 | `00-scenario/evidence.md` | In the repo, verbatim |
| Snapshots 1–3 | `00-scenario/evidence.md`, screenshots in `00-scenario/snapshots/` | In the repo, transcribed |
| Backlog B1–B10 | `00-scenario/evidence.md` | In the repo, verbatim |
| Course PRD template | `00-scenario/prd-template.md` | In the repo, verbatim. Working copy: `04-roadmap/prd.md` |
| AI synthesis, mindmap | `02-discovery/ai-synthesis-v0.2.md`, `01-product-thinking/routelogic-mindmap-v0.2.md` | Use as reference |
| Pilot design, guardrails, PRD structure, evals | `03-analytics/hypothesis-and-metrics-v0.2.md`, `04-roadmap/prd-v0.2.md` | Reuse the structure, not the content |

## 2. Key evidence

All of it is (data), checked against `00-scenario/evidence.md`. Full tables are there.

- **Snapshot 1, adoption:**
  - Compliance Checklist used daily by 64% of drivers and 77% of coordinators.
  - Live Dispatch Board used by 88% of drivers and 91% of coordinators.
  - Route Optimizer used by 72% of drivers and 85% of coordinators.
  - Scheduling used by 42% of coordinators.
  - AI ETAs used by 11% of drivers.
  - Financial Reporting used by 3% of drivers.
- **Snapshot 2, coordinator workflow** (time against the course benchmark; reach = share of coordinators who get to the step):
  - Route assignment: 8.2 min vs 4.0, 71% reach.
  - **Compliance: 14.6 min vs 3.0, 48% reach.**
  - Shift handoff: 11.3 min vs 4.5, 31% reach.
  - Daily report: 9.7 min vs 3.0, 18% reach.
- **Snapshot 3, satisfaction (CSAT, out of 5) and urgency:**
  - Compliance CSAT: 2.2 coordinators, 2.8 drivers, 3.9 managers.
  - Core Dispatch CSAT: 4.3 drivers, 4.1 coordinators, 3.6 managers. The frontline's only Strong cluster.
  - Scheduling CSAT: 1.9 drivers, 2.6 coordinators.
  - Reporting CSAT: 4.5 managers, 1.3 coordinators, 1.1 drivers.
  - Coordinator NPS fell from +18 to −12.
  - Workarounds cost 31 min a day, 3.4× more than two years ago.
  - 4 of 5 churning accounts cite complexity, up from 1 of 8 (small samples).
  - Velocity pilot sped up route assignment by 34% ("hypothesis supported"; the pilot design isn't given).
- **Interviews and bug reports:**
  - The app crashes and loses the remaining stops past about 40 stops on Android 12/13 (BUG-2031, UXR-03). How many drivers this affects is unknown.
  - About 35% of photo uploads fail silently (BUG-2061, UXR-07).
  - Marking a stop delivered takes 3 taps on 3 screens (BUG-2055, UXR-01).
  - Route changes take 8–15 min to reach the driver, with no push notification (BUG-2044, UXR-02).
  - The route is blank when offline (BUG-2050, UXR-06).
  - The dispatcher dashboard lags 20–60 min (BUG-2072, UXR-09).
  - Routing ignores closures, and drivers' corrections aren't saved (BUG-2068, UXR-05).
  - Core actions are 2–3 levels deep (BUG-2079, UXR-11).
  - Drivers and dispatchers work around the app with WhatsApp, screenshots and paper manifests; 5 of 7 drivers keep paper (UXR-02, UXR-06, UXR-12).
  - An enterprise account is evaluating a rival that "just does routing well" (UXR-04), and a renewal is "at risk" (UXR-10).
- **Gaps (fact):**
  - No interview or bug report mentions vehicle or pre-departure checks, compliance or shift handoff (`evidence.md`).
  - The data never says what the Compliance Checklist contains.

## 3. Lessons from v0.1 and v0.2

- **The problem changed 3 times** (dispatcher–driver sync → proof of delivery → pre-departure check). Each time it was chosen in Module 1, before the Module 3 data was checked.
  - **Sync:** contradicted by Core Dispatch CSAT of 4.1–4.3 (data: Snapshot 3).
  - **Proof of delivery and pre-departure check:** both depend on what the Compliance Checklist contains, which the data never says.
- **v0.2 rests on one untested assumption,** A1: vehicle checks happen on paper and in chat (assumption).
- **Keep from v0.1/v0.2:**
  - the labelling rule
  - one primary metric on one workflow step
  - two guardrails, one on driver effort
  - scale, pivot and kill rules, plus a 2-week baseline
  - the self-review, decision log and test targets ("evals")
  - the list of AI errors

## 4. Rules for v0.3

- Choose the problem against all the evidence **before** writing any deliverable.
- **Golden thread:** the persona, moment of misery, primary metric and guardrails are worded the same in every file.
- Label every number and claim: (data: source), (assumption) or (target).
- For every assumption, say how it will be tested and what changes if it's false.
- Each step ends with the value for the customer and for the business.

## 5. Steps

### Step 0 · Evidence base
- **Done.** Interview notes, bug reports, the B1–B10 backlog and Snapshots 1–3 are in `00-scenario/evidence.md`; the PRD template is in `00-scenario/prd-template.md`.
- Every number in section 2 points to that file.

### Step 1 · Choose the problem (gate)
Shared fact for every candidate: 4 of 5 churning accounts cite complexity (data: Snapshot 3).

| Candidate | Interview / bug evidence (data) | Snapshot evidence (data) | Backlog | Call |
|---|---|---|---|---|
| **A. Stop close-out and proof of delivery, which feed the compliance step** | UXR-01, UXR-07, UXR-12, BUG-2055, BUG-2061 | Compliance 14.6 vs 3.0 min, 48% reach, CSAT 2.2 | None directly. B1 only if close-out feeds compliance (assumption) | **Recommended.** The pain is backed by data, but no backlog item targets it. The link to the Compliance Checklist is (assumption). |
| B. Pre-departure check (v0.2) | None | Same compliance data | B1, reframed | Reject: rests on A1 (assumption) |
| C. Dispatcher–driver sync (v0.1) | UXR-02, UXR-09, BUG-2044, BUG-2072 | Contradicted: Core Dispatch CSAT 4.1–4.3 | B6 | Reject |
| D. Routing quality | UXR-04, UXR-05, BUG-2068 | Route assignment 8.2 vs 4.0 min, 71% reach; Velocity pilot already +34% | None | Bold alternative. Needs a case for adding it to the backlog. |
| E. Shift handoff | None: no note or bug report mentions it (`evidence.md`) | 11.3 vs 4.5 min, 31% reach | B3 | Weak: snapshot data only |
| F. Crash and offline reliability | BUG-2031, BUG-2050, UXR-03, UXR-06 | None | None | A must-fix, not the initiative |

- **Output:** a short decision note covering the problem, why it was chosen, what was rejected, and the one assumption with its test.
- **Done when:** the chosen problem has both interview and snapshot data, or the gap is labelled (assumption) with a validation plan.

### Step 2 · Module 1, strategic map → `01-product-thinking/strategic-map.md`
- Run the AI in 3 passes: a raw feature list first, then add jobs to be done, effort/impact and retention. Reference: `routelogic-mindmap-v0.2.md`.
- Answer the 4 prompts.

### Step 3 · Module 1, problem hook → `01-product-thinking/problem-hook.md`
- Write in order: crisis (NPS, churn, 31 min: data) → moment of misery (one persona, one quote) → hook → value proposition → self-review → draft hypothesis.
- **Done when:** the self-review answers yes to all 3 questions, with caveats labelled.

### Step 4 · Module 2, AI synthesis → `02-discovery/ai-synthesis.md`
- Re-run the synthesis on the Step 0 evidence.
- Name 3 red flags that lead to the chosen problem, and 2 AI errors.
- Keep the critique that the AI rated routing only Medium (data: `ai-synthesis-v0.2.md`). "A bad route costs an hour" is (assumption).

### Step 5 · Module 2, journey map → `02-discovery/competitive-and-journey.md` + journey HTML
- Persona → goal → friction → tools → 3–5 manual steps → the broken moment → a real quote → a future-state map.
- **Done when:** the evidence field quotes an interview note, not an assumption.

### Step 6 · Module 3, hypothesis and metrics → `03-analytics/hypothesis-and-metrics.md`
- Test the hook against Snapshots 1–3.
- **Primary metric:** the time and reach of one workflow step.
- **Guardrails:** Core Dispatch CSAT ≥4.0 (target), plus a cap on driver effort (target).
- **Decision window:** 2-week baseline + 3-week pilot on 10% of drivers (target, carried over from v0.2), with scale, pivot and kill rules.
- **Gate:** if the data contradicts the hook, go back to Step 1.

### Step 7 · Module 4, roadmap → `04-roadmap/roadmap-prd-prototype.md` + roadmap HTML
- Anchors = the golden thread.
- Score B1–B10 on value and effort. Effort is an assumption (no engineering input).
- Apply one quadrant rule throughout.
- Sort into Now (one feature), Next, Later and Cut, each tied to the primary metric.

### Step 8 · Module 4, MoSCoW and PRD → `04-roadmap/prd-and-prototype.md` + `04-roadmap/prd.md`
- MoSCoW (Must / Should / Could / Won't) on the Now feature. Record what you overrode in the AI's list, and why.
- Fill in `04-roadmap/prd.md`, following the course template's section order:
  - **Big Picture:** vision, press release, success metric, guardrail (list both of ours in that one field)
  - **Details:** user stories, 3 screens, 5–8 functional requirements (data: PRD template), smart behaviours (situation → outcome), technical constraints (useState only, mock data, no backend)
  - **Logistics:** features out, edge cases and safety guard (including a guard against invented data), decision log, evals
  - **MoSCoW scope**
- **Done when:** there are 5–8 functional requirements, each maps to a Must, and every eval maps to the primary metric or a guardrail.

### Step 9 · Prototype
- Build it from the PRD with the template's builder hook prompt (single HTML file, Lovable or Bolt).
- Test the main path and the edge cases, and time the core path against the test targets.
- Log the PRD gaps the prototype exposed, and fix the PRD.
- Publish it with GitHub Pages or Netlify Drop (GitHub shows `.html` files as source code), and link it in `prd-and-prototype.md`.
- **Done when:** the test targets pass and the PRD matches what was built.

## 6. Before Module 5
- Check the golden thread across the 8 deliverable files.
- Check that all links work.
- Check that every number is labelled.
