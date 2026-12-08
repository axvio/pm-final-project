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
  - No Snapshot measures stop close-out time or taps. The 2-week baseline has to.

## 3. Lessons from v0.1 and v0.2

- **The problem changed 3 times** (dispatcher–driver sync → proof of delivery → pre-departure check). Each time it was chosen in Module 1, before the Module 3 data was checked.
  - **Sync:** contradicted by Core Dispatch CSAT of 4.1–4.3 (data: Snapshot 3).
  - **Proof of delivery and pre-departure check:** both depend on what the Compliance Checklist contains, which the data never says.
- **v0.2 rests on one untested assumption,** v0.2-A1: vehicle checks happen on paper and in chat (assumption). Not the same as A1 in `evidence.md`, section 6.
- **Keep from v0.1/v0.2:**
  - the labelling rule
  - one primary metric on one step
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
- **Project constraints (given):** team of 2 engineers, 1 designer and 1 CS lead. Pilot: 4 weeks on 3 accounts, after a 2-week baseline. Use them in every file.

## 5. Steps

### Step 0 · Evidence base
- **Done.** Interview notes, bug reports, the B1–B10 backlog and Snapshots 1–3 are in `00-scenario/evidence.md`; the PRD template is in `00-scenario/prd-template.md`.
- Every number in section 2 points to that file.

### Step 1 · Choose the problem (gate) · Done
Shared fact for every candidate: 4 of 5 churning accounts cite complexity (data: Snapshot 3). Hours per month are from the table below (assumptions A1–A11).

| Candidate | Interview / bug evidence (data) | Snapshot evidence (data) | Backlog | Call |
|---|---|---|---|---|
| **A. Stop close-out: "mark delivered" takes 3 taps on 3 screens** | UXR-01, UXR-12, BUG-2055 | None. Gap: close-out time is measured in the 2-week baseline | None. Needs a new item | **Chosen.** 700 h a month (assumption: A6), the largest pool of lost time. See Decision. |
| B. Pre-departure check (v0.2) | None | Compliance 14.6 vs 3.0 min, 48% reach, CSAT 2.2 | B1, reframed | Reject: rests on v0.2-A1 (assumption). Compliance costs 97–156 h a month |
| C. Dispatcher–driver sync (v0.1) | UXR-02, UXR-09, BUG-2044, BUG-2072 | Core Dispatch CSAT 4.1–4.3 | B6 | **Runner-up.** High CSAT, but reassignment delays cost 140–525 h a month (assumption: A2) |
| D. Routing quality | UXR-04, UXR-05, BUG-2068 | Route assignment 8.2 vs 4.0 min, 71% reach; Velocity pilot already +34% | None | Bold alternative. Needs a case for adding it to the backlog. |
| E. Shift handoff | None: no note or bug report mentions it (`evidence.md`) | 11.3 vs 4.5 min, 31% reach | B3 | Weak: snapshot data only |
| F. Crash and offline reliability | BUG-2031, BUG-2050, UXR-03, UXR-06 | None | None | A must-fix, not the initiative |

- **Output:** a short decision note covering the problem, why it was chosen, what was rejected, and the one assumption with its test.
- **Done when:** the chosen problem has both interview and snapshot data, or the gap is labelled (assumption) with a validation plan.

#### Time lost per problem, per month

Base: 1,000 drivers (assumption: A5), 50 coordinators (assumption: A1), 30 stops per route (assumption: A3), 21 working days (assumption: A4). Assumptions are in `00-scenario/evidence.md`, section 6. Rows overlap, and driver and coordinator hours cost different amounts, so don't add them up.

| # | Problem | Source (data) | Hours lost per month | Basis | Whose time |
|---|---|---|---|---|---|
| 1 | "Mark delivered" takes 3 taps on 3 screens | BUG-2055, UXR-01 | **700 h** (175 h per extra second per stop) | assumption: A6, 4 s | Driver |
| 2 | "Start route" buried 2–3 levels deep | BUG-2079, UXR-11 | **525 h** | assumption: A7, 3 s × 30 uses a day | Driver. Partly overlaps #1 |
| 3 | Coordinators' manual workarounds, all causes | Snapshot 3 | **542 h** | data: 31 min a day × 50 coordinators | Coordinator. Overlaps #7 and #9–12 |
| 4 | Reassigned route takes 8–15 min to reach the driver | BUG-2044, UXR-02 | **140–525 h** | assumption: A2, 1–2 drivers per coordinator a day | Driver, on an outdated route |
| 5 | Proof-of-delivery photos fail silently (~35% on weak signal) | BUG-2061, UXR-07 | **368 h** | assumptions: A8, A9 | Driver |
| 6 | Route ignores closures; drivers override it | BUG-2068, UXR-05 | **175 h** | assumption: A10 | Driver |
| 7 | Compliance step, 11.6 min over benchmark | Snapshot 1, Snapshot 2 | **97–156 h** | data: 48–77% of coordinators | Coordinator |
| 8 | Crash past ~40 stops loses the route | BUG-2031, UXR-03 | **140 h** | assumption: A11, 2% of drivers a day | Driver. Office time to read stops back not counted |
| 9 | Route assignment, 4.2 min over benchmark | Snapshot 2 | 52 h | data: 71% reach | Coordinator |
| 10 | Shift handoff, 6.8 min over benchmark | Snapshot 2 | 37 h | data: 31% reach | Coordinator |
| 11 | Daily report, 6.7 min over benchmark | Snapshot 2 | 21 h | data: 18% reach | Coordinator |
| 12 | Opening the app and fleet view, 0.5 min over benchmark | Snapshot 2 | 8 h | data: 94% reach | Coordinator |
| 13 | Offline blank route, dashboard lag, GPS drift, onboarding | BUG-2050, BUG-2072, BUG-2085, BUG-2090 | Can't size | No time cost in the data | Driver, coordinator |

#### Decision

- **Chosen: #1, "mark delivered" takes 3 taps on 3 screens** (data: BUG-2055, UXR-01). It's the largest pool of lost time at 700 h a month (assumption: A6), it happens at every stop for every driver, and BUG-2055 calls it the top frontline complaint (data).
- **Possible extension later: #2, "start route" buried** (data: BUG-2079, UXR-11). Same users, same cause (core actions too deep), so the same fix may cover both.
- **Golden thread** (worded the same in every file):
  - **Persona:** the driver (Diego, data: UXR-01) is primary. The coordinator benefits second: fewer texts from drivers and a board they can trust (assumption, linked by UXR-01 and BUG-2072).
  - **Moment of misery:** "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand." (data: UXR-01)
  - **Primary metric:** close-out time per stop, from the 2-week baseline (target set after the baseline).
  - **Guardrails:** Core Dispatch CSAT ≥4.0 (target), and the proof-of-delivery capture rate doesn't drop (target), so one tap mustn't skip the photo.
- **Key assumption: A6, 4 s extra per stop.** Test: time 5 drivers on the current flow against a one-tap prototype. If it's 1 s, #1 drops to 175 h a month, level with the compliance step (#7), and the choice should be revisited.
- **Gap:** the Snapshots don't measure close-out time, so the 2-week baseline must capture it. The link to coordinator pain (drivers text the dispatcher instead, data: UXR-01) still needs to be shown.

### Step 2 · Module 1, strategic map → `01-product-thinking/strategic-map.md` · Done
- Run the AI in 3 passes: a raw feature list first, then add jobs to be done, effort/impact and retention. Reference: `routelogic-mindmap-v0.2.md`.
- Answer the 4 prompts.
- **Output:** `01-product-thinking/routelogic-mindmap.md` holds the V3 map with one-tap close-out under Now, plus the V1 baseline in its appendix. `strategic-map.md` answers the 4 prompts.

### Step 3 · Module 1, problem hook → `01-product-thinking/problem-hook.md` · Done (draft, to review)
- Write in order: crisis (NPS, churn, 31 min: data) → moment of misery (Diego, data: UXR-01) → hook → value proposition → self-review → draft hypothesis.
- Show how the driver's problem reaches coordinators and churn: drivers text the dispatcher instead of closing out the stop (data: UXR-01), and the board can't be trusted (data: BUG-2072, UXR-09). The link to churn is (assumption).
- **Done when:** the self-review answers yes to all 3 questions, with caveats labelled.
- **Output:** v0.3 hook on one-tap close-out. The self-review answers yes for the driver and partly for the coordinator: dashboard lag (data: BUG-2072) can keep drivers texting, so it's named as a risk, not fixed.

### Step 4 · Module 2, AI synthesis → `02-discovery/ai-synthesis.md` · Done (draft, to review)
- Re-run the synthesis on the Step 0 evidence.
- Name 3 red flags that lead to the chosen problem (BUG-2055), and 2 AI errors.
- Keep the critique that the AI rated routing only Medium (data: `ai-synthesis-v0.2.md`). "A bad route costs an hour" is (assumption).
- **Output:** fresh run on sections 1–2 of `evidence.md`. It caught BUG-2055 but ranked it High, below the crash (BUG-2031). AI errors: severity copied from bug labels, and single quotes turned into general facts. The prompt is in the appendix.

### Step 5 · Module 2, journey map → `02-discovery/competitive-and-journey.md` + journey HTML · Done (draft, to review)
- Follow the driver through one stop: persona → goal → friction → tools → 3–5 manual steps → the broken moment (close-out) → a real quote (UXR-01) → a future-state map.
- **Done when:** the evidence field quotes an interview note, not an assumption.
- **Output:** one stop, today vs future. The evidence field quotes UXR-01 and BUG-2055. The map is `02-discovery/future-state-journey.html`, with 4 stages: hand over, one tap with the photo kept, a status instead of a text, repeated ~30 times. Dashboard lag (BUG-2072) and photo failures (BUG-2061) are out of scope.

### Step 6 · Module 3, hypothesis and metrics → `03-analytics/hypothesis-and-metrics.md` · Done (draft, to review)
- Test the hook against Snapshots 1–3.
- **Primary metric:** close-out time per stop. Baseline from the 2-week baseline; the 4 s extra per stop is (assumption: A6). Set the target after the baseline.
- **Guardrails:** Core Dispatch CSAT ≥4.0 (target), and the proof-of-delivery capture rate doesn't drop (target).
- **Decision window:** 2-week baseline + 4-week pilot on 3 accounts (project constraint), with scale, pivot and kill rules.
- **Gate:** if the data contradicts the hook, or the baseline shows a saving of 1 s or less per stop (A6 false), go back to Step 1.
- **Output:** the Snapshots neither confirm nor contradict the hook, because none measures close-out, so the gate isn't triggered. Core Dispatch is read as not covering close-out (assumption: A12). Rules (target, proposed): scale at ≥4 s saved per stop with guardrails held; pivot at 1–4 s by extending to "start route" (BUG-2079); kill at ≤1 s or a guardrail breach.

### Step 7 · Module 4, roadmap → `04-roadmap/roadmap-prd-prototype.md` + roadmap HTML · Done (draft, to review)
- **Exercise goal (given):** cut compliance friction. Use backlog B1–B10 as given; don't add or change items.
- **Anchors:** the dispatch coordinator; compliance-check time per coordinator, 14.6 min (data: Snapshot 2); Core Dispatch CSAT ≥4.0 as the guardrail (target). This is the only step that doesn't use the golden thread.
- **Mismatch note:** the roadmap must say that the project's initiative stays one-tap close-out, which no backlog item covers.
- Score B1–B10 on value and effort. Effort is an assumption (no engineering input).
- Apply one quadrant rule throughout.
- Sort into Now, Next, Later and Cut, each tied to the compliance metric, within the team and pilot constraints.
- **Output:** B1 One-Click Compliance Checklist in Now (Major Project, 5/3), B4 Mobile-First Coordinator Dashboard in Next (Major Project, 4/5), B6 and B9 in Later, and B2, B3, B5, B7, B8, B10 cut. Effort is an assumption. The roadmap includes the mismatch note.

### Step 8 · Module 4, MoSCoW and PRD → `04-roadmap/prd-and-prototype.md` + `04-roadmap/prd.md`
- MoSCoW (Must / Should / Could / Won't) on one-tap close-out. Record what you overrode in the AI's list, and why.
- The photo step stays in the flow (guardrail).
- **Solution options:** a one-tap button, and an arrival alert that opens that stop's "Delivered" button when the driver reaches the stop. Choose between them with the A6 timing test (3 versions). The alert must fire from the phone, because the route is blank offline (data: BUG-2050).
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

### Step 10 · Module 5, experimentation plan → `05-experimentation/experimentation-plan.md` · Skipped
- Out of scope for v0.3. Leave the file as the blank template.
- The pilot's scale, pivot and kill rules stay in Step 6 (Module 3).
- The Final Presentation Generator still reads this file for its Validation slide (data: Module 6 generator page), so that card will show as "still the template".

## 6. Before Module 6
- Check the golden thread across the 8 deliverable files.
- Check that all links work.
- Check that every number is labelled.
