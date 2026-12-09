# v0.3 plan: from a blank page to a launch plan

> RouteLogic Velocity, Scenario 2 (B2B).
>
> **Labels:**
> - **(data: source):** course input data. "Course pages" = the Product School LMS (brief, lab guides, generator).
> - **(assumption):** ours, not yet validated.
> - **(target):** a goal we set.
> - Unlabelled statements are PM judgement.

## 0. Pivot (8 Dec 2026) and decisions

**The pivot.** The initiative moves from the driver's stop close-out to the **coordinator's compliance step, built as backlog item B1 as the course words it**. It keeps v0.2's persona, metric and targets, and drops v0.2's "pre-departure vehicle check" story (v0.2-A1). The close-out drafts stay in git history at commit `54180bc`.

**Why** (data: course pages, unless marked):
- The course sets the RouteLogic goal: "cut compliance friction" (Module 4 Lab 1). Module 5 tests the feature "on compliance/dispatch workflow"; Module 6 launches it "to dispatchers and operations leads".
- The Module 3 pivot check says: "If your persona is currently satisfied (green) in the heatmap, review the red cells." Drivers rate Core Dispatch 4.3 (Strong); coordinators rate Compliance 2.2 (Weak) (data: Snapshot 3). Close-out needed assumption A12 to get round this.
- The generator builds one deck from the problem hook, hypothesis, journey and roadmap. The roadmap was already on B1, so close-out would have shown two initiatives in one deck.
- **What we give up:** close-out had an interview and a bug report behind it (data: UXR-01, BUG-2055). Compliance has none (data: `evidence.md`). We state that gap; we don't fill it with a story.

**Decisions (confirmed 8 Dec 2026):**

| # | Decision | Chosen | Why | Rejected |
|---|---|---|---|---|
| D1 | How B1 pre-fills the form | **Carry over each item's last answer.** The coordinator confirms "no change" in one tap and edits only the exceptions. | Works whatever the checklist contains, fits 2 engineers and a 4-week pilot, and is easy to prototype. If most items change every day, there's little to carry over and −50% is out of reach (see the Step 1 key unknown). | Pre-fill from RouteLogic data (assumes the fields match data it holds). Exceptions reported by drivers (assumes drivers do part of the check, shifts effort to them). |
| D2 | Second guardrail | **Compliance quality:** the share of checks with at least one issue flagged doesn't fall below the baseline (target). | One-tap "no change" invites rubber-stamping. A drop in flagged issues would mean checks got faster by getting worse. It protects what managers value (Compliance CSAT 3.9, data: Snapshot 3). The baseline comes from the 2-week window. | Driver effort (only fits if drivers do part of the check). No second guardrail. |
| D3 | The workaround in the journey map | **State the gap.** The status quo to beat is the current 14.6-min form. 52% of coordinators don't reach the compliance step in the app (data: Snapshot 2, 100% − 48%), and the data doesn't say whether they log it elsewhere or skip it. That becomes the first baseline-interview question. | No new assumption, and the course accepts behaviour data as evidence. | Citing paper and chat patterns from other tasks (UXR-02, UXR-12) as context. A new assumption about where compliance is logged. |

## 1. What the repo has, and what it's missing

| Input | Where | Status |
|---|---|---|
| Course pages: brief, rubric, lab guides, generator | Product School LMS, not in the repo | Key facts below |
| Scenario brief | `00-scenario/Scenario2.txt` | In the repo, but it conflicts with the course (see below) |
| Working rules | `.github/copilot-instructions.md` | In the repo |
| Interview notes UXR-01–12, bug reports BUG-2031–2090 | `00-scenario/evidence.md` | In the repo, verbatim |
| Snapshots 1–3 | `00-scenario/evidence.md`, screenshots in `00-scenario/snapshots/` | In the repo, transcribed |
| Backlog B1–B10 | `00-scenario/evidence.md` | In the repo, verbatim |
| Course PRD template | `00-scenario/prd-template.md` | In the repo, verbatim. Working copy: `04-roadmap/prd.md` |
| AI synthesis, mindmap | `02-discovery/ai-synthesis-v0.2.md`, `01-product-thinking/routelogic-mindmap-v0.2.md` | Use as reference |
| Pilot design, guardrails, PRD structure, evals | `03-analytics/hypothesis-and-metrics-v0.2.md`, `04-roadmap/prd-v0.2.md` | Reuse the structure and the compliance metric, not the vehicle story |

**Course requirements** (data: course pages):
- **Grading:** 4 criteria, each scored 1 Poor (0–49), 2 Sufficient (50–79) or 3 Excellent (80–100): Application of Concepts, Credibility & Reasoning, Clarity, Strategic Thinking.
- **Generator:** the Final Presentation Deliverables Builder reads 6 files only: `problem-hook.md`, `hypothesis-and-metrics.md`, `competitive-and-journey.md`, `roadmap-prd-prototype.md`, `experimentation-plan.md` and `gtm-and-dashboard.md`. For Module 4 it reads **only `roadmap-prd-prototype.md`**, so the roadmap, PRD highlights and prototype link must all be there. The repo must be public for the pull (it is). Individual insights are typed into the generator.
- **Scenario:** every course page frames it as **RouteLogic Velocity**, "reclaim operational simplicity" ("Strip & accelerate"). `Scenario2.txt` describes a "RouteLogic Foundations" initiative instead. Follow the course.
- **Deadline:** the instructor review period closes **Thu 10 Dec 2026**. Later submissions still earn the certificate, but get no written feedback.
- **Module 5** (experimentation plan) is skipped: see Step 10.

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
  - The Snapshot 2 caption calls compliance "the primary driver" of the 31 min a day, but the data doesn't break the 31 min down by step. Quote it as the course's reading, not as a measured share.
  - No Snapshot measures stop close-out time or taps.

## 3. Lessons from v0.1, v0.2 and the first v0.3 pass

- **The problem changed 4 times** (dispatcher–driver sync → proof of delivery → pre-departure check → stop close-out → compliance step). Each time it was chosen before checking all the evidence.
  - **Sync:** contradicted by Core Dispatch CSAT of 4.1–4.3 (data: Snapshot 3).
  - **Proof of delivery and pre-departure check:** both depend on what the Compliance Checklist contains, which the data never says.
  - **Close-out:** chosen on hours lost (700 h a month, assumption: A6) without checking the course's stated goal or its Module 3 pivot check.
- **v0.2 rests on one untested assumption,** v0.2-A1: vehicle checks happen on paper and in chat (assumption). Not the same as A1 in `evidence.md`, section 6. v0.3 keeps v0.2's anchors, not this story.
- **Keep from v0.1/v0.2:**
  - the labelling rule
  - one primary metric on one step
  - two guardrails: Core Dispatch CSAT, plus compliance quality (D2) in place of v0.2's driver walk-around cap
  - scale, pivot and kill rules, plus a 2-week baseline
  - the self-review, decision log and test targets ("evals")
  - the list of AI errors, now grouped under the 2 patterns below

### How the AI fails: our assessment (PM judgement, 8 Dec 2026)

Use these 2 patterns in every field that audits AI output (Steps 2, 4, 7, 8 and 9).

1. **It doesn't separate the signal from the noise.** It treats most inputs as equally important and misses the hierarchy between them. Seen in this project:
   - **Severity copied from bug labels,** not judged on how often or how long users suffer: the crash past ~40 stops ranks top (data: BUG-2031) though nothing says how many routes pass 40 stops.
   - **Single quotes turned into general facts:** one regional manager becomes "buyers" (data: UXR-10).
   - **Every theme gets equal weight,** whether it rests on one quote or on a pattern across notes and bugs, and whether users say it or do it. The course ranks what users do above what they say (data: Class 1 notes).
2. **It doesn't ask for missing data.** It works only with what it's given and never says what's absent or what would change its answer. Seen in this project:
   - It never asks how often a problem happens (how many routes pass 40 stops, how many drivers keep paper), though the notes give almost no frequencies (data: `evidence.md`).
   - It never notices that the notes and bugs are silent on the coordinator's workflow steps (compliance, handoff, daily report), so it can't flag that the evidence base is lopsided toward drivers.
   - It never asks for the business goal or the usage data before ranking, so it can't tell which problem matters most.

**Review rule:** every AI-audit answer is drafted, then reviewed by you before it's final.

## 4. Rules for v0.3

- Choose the problem against all the evidence **and the course's stated goal** before writing any deliverable.
- **Golden thread:** the persona, moment of misery, primary metric and guardrails are worded the same in every file.
- Label every number and claim: (data: source), (assumption) or (target).
- For every assumption, say how it will be tested and what changes if it's false.
- **Never invent what the checklist contains.** Mock content in the PRD and prototype is labelled as mock.
- Fill each deliverable with its lab guide's fields: the generator reads these files.
- Each step ends with the value for the customer and for the business.
- **Project constraints (given):** team of 2 engineers, 1 designer and 1 CS lead. Pilot: 4 weeks on 3 accounts, after a 2-week baseline. Use them in every file.

## 5. Steps

### Step 0 · Evidence base
- **Done.** Interview notes, bug reports, the B1–B10 backlog and Snapshots 1–3 are in `00-scenario/evidence.md`; the PRD template is in `00-scenario/prd-template.md`.
- Every number in section 2 points to that file.

### Step 1 · Choose the problem (gate) · Done, pivoted 8 Dec
Shared fact for every candidate: 4 of 5 churning accounts cite complexity (data: Snapshot 3). Hours per month are from the table below (assumptions A1–A11).

| Candidate | Interview / bug evidence (data) | Snapshot evidence (data) | Backlog | Call |
|---|---|---|---|---|
| A. Stop close-out: "mark delivered" takes 3 taps on 3 screens | UXR-01, UXR-12, BUG-2055 | None. Drivers rate Core Dispatch 4.3, Strong | None. Needs a new item | **Runner-up** (chosen until 8 Dec). The strongest interview evidence; 700 h a month rests on A6 (assumption). Candidate for the next cycle. |
| **B. Compliance step, built as B1 as given** | None (gap) | 14.6 vs 3.0 min, 48% reach; CSAT 2.2 coordinators, 2.8 drivers; used daily by 77% of coordinators and 64% of drivers | B1, as given | **Chosen.** The course's goal, the frontline's weakest daily-used cluster, 97–156 h a month. See Decision. |
| C. Dispatcher–driver sync (v0.1) | UXR-02, UXR-09, BUG-2044, BUG-2072 | Core Dispatch CSAT 4.1–4.3 | B6 | Parked. High CSAT, but reassignment delays cost 140–525 h a month (assumption: A2) |
| D. Routing quality | UXR-04, UXR-05, BUG-2068 | Route assignment 8.2 vs 4.0 min, 71% reach; Velocity pilot already +34% | None | Bold alternative. Needs a case for adding it to the backlog. |
| E. Shift handoff | None: no note or bug report mentions it (`evidence.md`) | 11.3 vs 4.5 min, 31% reach | B3 | Weak: snapshot data only |
| F. Crash and offline reliability | BUG-2031, BUG-2050, UXR-03, UXR-06 | None | None | A must-fix, not the initiative |

- **Output:** a short decision note covering the problem, why it was chosen, what was rejected, and the one unknown with its test.
- **Done when:** the chosen problem has both interview and snapshot data, or the gap is labelled with a validation plan.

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

- **Chosen: #7, the compliance step**, built as **B1 One-Click Compliance Checklist**: "collapse the 14.6-min compliance step into a smart pre-filled form" (data: B1).
  - **The course's goal:** "cut compliance friction" (data: Module 4 Lab 1).
  - **The frontline's weakest daily-used cluster:** 77% of coordinators use it every day and rate it 2.2 out of 5 (data: Snapshots 1, 3).
  - **The biggest gap in the coordinator workflow:** +11.6 min, nearly 5× the 3-min benchmark (data: Snapshot 2). The course calls it "the primary driver" of the 31 min a day lost to workarounds (data: Snapshot 2 caption, not broken down by step).
  - **Size:** 97–156 h of coordinator time a month (data: Snapshots 1–2; assumptions: A1, A4, A5). Smaller than close-out's 700 h, but that figure rests on A6, untested.
  - **Strategic fit:** managers rate Compliance 3.9 (data: Snapshot 3), so it's enterprise depth they value. Cutting the frontline's effort while keeping that depth is the brief's ask: keep "the high-end enterprise capabilities available so they stay out of the everyday user's way" (data: course brief).
- **Runner-up: #1, "mark delivered" in 3 taps** (data: UXR-01, BUG-2055). The strongest interview evidence, outside backlog B1–B10. The fallback if B1 is re-scoped (see the key unknown), and the case for the next cycle.
- **Golden thread** (worded the same in every file):
  - **Persona:** the dispatch coordinator who logs compliance checks every day. 77% of coordinators use the Compliance Checklist daily (data: Snapshot 1).
  - **Moment of misery:** logging compliance takes 14.6 min against a 3-min benchmark, only 48% of coordinators get that far in the app, and they rate it 2.2 out of 5 (data: Snapshots 2–3). No interview or bug report describes it, so there's no quote (data: `evidence.md`).
  - **Primary metric:** average compliance-check time per coordinator, from 14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%, carried over from v0.2). Supporting signal: in-app reach, from 48% (data: Snapshot 2) to ≥65% (target).
  - **Guardrails:** Core Dispatch CSAT ≥4.0 for drivers and coordinators (target; now 4.3 and 4.1, data: Snapshot 3), and the share of checks with at least one issue flagged doesn't fall below the baseline (target, D2).
  - **Solution:** B1 as given. Each item opens with its last answer; the coordinator confirms "no change" in one tap and edits only the exceptions (D1).
- **Key unknown (fact, not an assumption):** the data never says what the checklist contains or what could be pre-filled. **Test:** during the 2-week baseline, go through the checklist with coordinators in the 3 pilot accounts, and time the step. **If few items carry over from one check to the next,** B1 can't reach −50%: re-scope before building, with close-out as the fallback.
- **Gap:** no quote. The baseline interviews are the first chance to get one.
- **Value:** for the coordinator, ≥7.3 min back on every check (target). For the business, 61–98 h of coordinator time a month at target (7.3 min × 50 coordinators × 21 days × 48–77% reach; assumptions: A1, A4, A5), on the persona whose NPS fell from +18 to −12 (data: Snapshot 3). The link from compliance time to churn is (assumption).

### Step 2 · Module 1, strategic map → `01-product-thinking/strategic-map.md` · Done
- Keep the 3 AI passes and the V1 baseline in the appendix of `routelogic-mindmap.md`.
- Re-run the V3 pass with B1 under Now, and close-out kept as a parked opportunity.
- Answer the 4 prompts against the compliance step.
- **Done when:** the V3 map and the 4 answers name the golden-thread persona and the compliance step.

### Step 3 · Module 1, problem hook → `01-product-thinking/problem-hook.md` · Done (draft, to review)
- Use the structure of `problem-hook-v0.2.md` (the repo template's headings), without v0.2-A1 or the vehicle story.
- Write in order: chosen scenario → strategic crisis (NPS, churn, 31 min, data: Snapshot 3; UXR-04, UXR-10) → moment of misery (golden thread) → hook → value proposition → cold-read self-review → draft hypothesis.
- Keep enterprise depth in the hook: managers value Compliance (3.9, data: Snapshot 3), so the hook cuts the frontline's effort, not the capability.
- **Done when:** the self-review answers yes to all 3 questions, with the missing quote and the checklist's unknown content named as caveats.

### Step 4 · Module 2, AI synthesis → `02-discovery/ai-synthesis.md` · Done
- Keep the run and the prompt. Rewrite the audit answers around the 2 failure patterns in section 3.
- Replace the red flags that led to BUG-2055 with the complexity red flags behind the crisis: "use maybe 5%" (UXR-04), core actions buried (UXR-11, BUG-2079), renewal at risk (UXR-10).
- **Add the audit's main finding:** the notes and bugs never mention compliance, so no synthesis of them could surface the chosen problem. It shows up only in the Module 3 data. This is why the course weighs behaviour data over what users say.
- **Done when:** the file's red flags and audit match the chosen problem, and nothing in it argues for close-out as the initiative.

### Step 5 · Module 2, journey map → `02-discovery/competitive-and-journey.md` + `future-state-journey.html` · Done (draft, to review)
- Follow the coordinator through Snapshot 2's daily workflow (open → fleet view → assign routes → **compliance** → handoff → report), zooming in on compliance.
- Fill the lab's fields: persona (role, goal, friction) → external tools → 3–5 manual steps → the broken moment → the evidence → a 4-stage future state in "Action → Benefit" form → 3 advantages over the status quo.
- **Evidence:** the course accepts "a specific quote or behavior". Use behaviour: 14.6 min against 3.0, and only 48% reach the step in the app (data: Snapshot 2). Say there's no quote.
- **Workaround (D3):** not in the data. The external-tools and manual-steps fields say so: 52% of coordinators don't reach the step in the app (data: Snapshot 2), and whether they log compliance elsewhere or skip it is the first baseline-interview question. Don't cite other tasks' workarounds (UXR-02, UXR-12) here.
- **Status quo to beat:** the current 14.6-min form. The leaner rival in UXR-04 is the external competitor.
- **Done when:** the evidence field cites behaviour data, and the missing quote is stated, not filled.

### Step 6 · Module 3, hypothesis and metrics → `03-analytics/hypothesis-and-metrics.md` · Done (draft, to review)
- Fill the lab's fields: the pre-work table, one reflection per Snapshot, then the Step 3 table and the hypothesis sentence. Structure from `hypothesis-and-metrics-v0.2.md`, without v0.2-A1.
- **Reflections:** Snapshot 1 confirms the step is daily core work (77%); Snapshot 2 gives the gap (14.6 vs 3.0, 48% reach); Snapshot 3 passes the pivot check (Compliance 2.2 is Weak, not green). Quote the "primary driver" caption as the course's reading, and the "69% abandon" signal only with its caveat (it's 100% − 31%, data: `evidence.md`).
- **Success metrics table** (repo template):
  - North star: coordinator time lost to workarounds, 31 min a day (data: Snapshot 3). Target set after the baseline.
  - Leading indicator: the golden-thread primary metric and supporting signal.
  - Guardrails: Core Dispatch CSAT ≥4.0 (target), and the flagged-issue share at or above the baseline (target, D2).
- **Decision window:** 2-week baseline + 4-week pilot on 3 accounts (project constraint). Compare them with similar accounts outside the pilot over the same weeks, or before and after if there are none. The course offers both when there's too little traffic for an A/B test (data: Class 3 notes).
- **Rules** (target, from v0.2):
  - **Scale:** coordinator time down ≥50%, reach ≥65%, and both guardrails hold.
  - **Iterate:** coordinator time down 30–50% with both guardrails holding: keep the pilot running or sharpen the pre-fill.
  - **Pivot:** coordinator time down <30%, or reach doesn't move.
  - **Kill:** either guardrail is breached.
  - **Minimum to proceed:** −30% coordinator time.
  - **Re-scope before the pilot:** if the baseline shows few checklist items carry over (Step 1 key unknown).
- **Done when:** the hypothesis follows the course sentence and names the persona, metric, guardrails and window.

### Step 7 · Module 4, roadmap → `04-roadmap/roadmap-prd-prototype.md` + `velocity-roadmap.html` · Done
- **Already done:** B1–B10 scored as given against the compliance metric. B1 in Now (Major Project, 5/3), B4 in Next (4/5), B6 and B9 in Later, B2, B3, B5, B7, B8 and B10 cut. Effort is an assumption.
- **Update:**
  - Remove the "Mismatch with the project's initiative" note. The roadmap now carries the golden thread; close-out is mentioned only as the runner-up.
  - Add the second guardrail: the flagged-issue share at or above the baseline (target, D2).
  - Add 2 sections the generator needs: **PRD highlights** (from Step 8) and **Prototype link** (from Step 9).
  - Make the same changes in `velocity-roadmap.html`.

### Step 8 · Module 4, MoSCoW and PRD → `04-roadmap/prd-and-prototype.md` + `04-roadmap/prd.md` · Done
- MoSCoW (Must / Should / Could / Won't) on B1, with the course's MoSCoW prompt. Record what you overrode in the AI's list, and why.
- **Must-haves follow D1:** carry over last answers, one-tap "no change", edit the exceptions. Every Must cuts compliance-check time or protects a guardrail.
- Fill in `04-roadmap/prd.md`, following the course template's section order:
  - **Big Picture:** vision, press release, success metric, guardrail (list both of ours in that one field)
  - **Details:** 3 user stories with acceptance criteria; exactly 3 screens (entry point, feature core, confirmation); 5–8 functional requirements (data: PRD template); smart behaviours (situation → outcome); technical constraints (no external APIs, no login, useState only, mock data)
  - **Logistics:** features out; edge cases and safety guard: no item is marked "OK" without the coordinator confirming it, and the checklist items are labelled mock data because the real content is unknown; a decision log with 2 scope-protecting choices; 3 evals
  - **MoSCoW scope**
- Copy the PRD highlights into `roadmap-prd-prototype.md` (the generator reads only that file for Module 4).
- **Done when:** there are 5–8 functional requirements, each maps to a Must, and every eval maps to the primary metric or a guardrail.

### Step 9 · Prototype → `04-roadmap/compliance-prototype.html` · Done; live on GitHub Pages (https://axvio.github.io/pm-final-project/04-roadmap/compliance-prototype.html)
- Build it from the PRD with the course's builder hook (single HTML file, Lovable or Bolt). The core flow: open today's check → items pre-filled → confirm "no change" in one tap → edit the exceptions → submit.
- Test the main path and the edge cases, and time the core path against the evals.
- Log the PRD gaps the prototype exposed, and fix the PRD.
- Publish it with GitHub Pages or Netlify Drop (GitHub shows `.html` files as source code). Link it in `roadmap-prd-prototype.md` (generator) and `prd-and-prototype.md`.
- **Done when:** the evals pass and the PRD matches what was built.

### Step 10 · Module 5, experimentation plan → `05-experimentation/experimentation-plan.md` · Lab skipped; file summarises the pilot
- The Module 5 lab (A/B experiment brief) is out of scope for v0.3: 3 pilot accounts are too few for an A/B test.
- The file says so and summarises the Step 6 pilot (design, metrics, guardrails, scale / iterate / pivot / kill rules), so the generator's Validation slide isn't blank.

### Step 11 · Module 6, GTM and success dashboard → `06-launch/gtm-and-dashboard.md` · Done (draft, to review)
- Launch B1, the feature from the PRD. Follow the lab's 7 parts (data: Module 6 guide):
  - **Goal, then audience.** Pick one: engagement or conversion. The course warns against awareness for a feature inside the existing product. Conversion here would mean keeping at-risk accounts (data: UXR-10).
  - **Launch tier:** S, M, L or XL, justified by reach, revenue impact and the risk of saying nothing.
  - **3 channels**, across owned, earned and paid, where the coordinators already are.
  - **Enablement:** a brief for the CS lead and account teams: what B1 is, how it works, objections, what changes and what doesn't.
  - **Ownership and budget:** a named person per activity, from the team of 2 engineers, 1 designer, 1 CS lead and the PM.
  - **Timeline:** beta (the 4-week pilot on 3 accounts) → launch → post-launch.
  - **Success metrics:** 2–3 that match the goal, each with the bad signal that would show it isn't working.
- **"What the experiment told you":** Module 5 is skipped, so say so and point to the Step 6 pilot rules.
- **Success dashboard** (repo template): KPI, baseline, target, window. Reuse the golden-thread metrics and labels.
- **Done when:** every KPI has a labelled baseline, target and window, and each activity has a named owner.

### Step 12 · Final presentation and submission · Insights written; generator and submission are yours, by Thu 10 Dec 2026
- Write `06-launch/individual-insights.md`: friction points, aha moment, key learnings. Paste them into the generator.
- Run the generator on the public repo URL. Check that all 5 deliverable cards fill (no "not found"), and expect the Module 5 card to show "still the template".
- Download `final-presentation.html`, commit it, and submit the repo URL plus the presentation on the learning platform.

## 6. Before Module 6
- Check the golden thread across every deliverable file: `strategic-map.md`, `routelogic-mindmap.md`, `problem-hook.md`, `ai-synthesis.md`, `competitive-and-journey.md` + `future-state-journey.html`, `hypothesis-and-metrics.md`, `roadmap-prd-prototype.md` + `velocity-roadmap.html`, `prd-and-prototype.md`, `prd.md`, `gtm-and-dashboard.md`.
- Check that close-out appears only as the runner-up.
- Check that all links work.
- Check that every number is labelled.
