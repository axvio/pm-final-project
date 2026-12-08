# Evidence base: RouteLogic (Scenario 2)

> Course input data, copied verbatim. Everything in sections 1–4 is fact: cite it as (data: UXR-xx), (data: BUG-xxxx), (data: B1) or (data: Snapshot n).
> Section 5 is our index and analysis, not course data.
> Section 6 lists our working assumptions. Cite them as (assumption), never as data.
> The course PRD template is in [`prd-template.md`](./prd-template.md). Screenshots of the Snapshots are in [`snapshots/`](./snapshots/).

## 1. User research notes

**UXR-01 · Diego, delivery driver, 3 yrs**
"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."

**UXR-02 · Fleet dispatcher, mid-size 3PL**
"I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."

**UXR-03 · Elena, driver**
"The app crashed mid-route and lost my remaining stops. I had to call the office to read them to me off a screen. Twenty minutes gone."

**UXR-04 · Ops manager, enterprise account**
"It does everything, which is the problem. My frontline people use maybe 5% of it and can't find that 5%. We're evaluating a leaner competitor that just does routing well."

**UXR-05 · Sam, driver**
"Route optimization sent me down a road that's been closed for months. It doesn't know about traffic or the loading dock round the back. I override it every day."

**UXR-06 · Priti, driver, rural routes**
"No signal in half my area and the app is useless offline. Stop list won't load. I screenshot my route every morning as a backup."

**UXR-07 · Warehouse lead**
"Proof-of-delivery photos take forever to upload and half fail. Drivers don't know if it worked, so they retake three times."

**UXR-08 · New driver, week 2**
"Nobody can onboard on this in a day. There are menus inside menus. I still don't know where 'report a failed delivery' is."

**UXR-09 · Dispatcher, night shift**
"Status updates from drivers lag on my dashboard. A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board."

**UXR-10 · Regional manager**
"The admin reporting is genuinely powerful, that's why we bought it. But the daily driver experience is dragging down adoption and now renewal is at risk."

**UXR-11 · Driver, 6 yrs**
"Every update adds a button. Nothing gets removed. The 'start route' I use 30 times a day is now buried under features I've never touched."

**UXR-12 · Driver focus group (aggregate)**
"Five of seven drivers keep a paper manifest 'just in case the app dies.' All seven said speed of the core actions matters more than any new feature."

## 2. Bug reports

| ID | Sev | Report |
|---|---|---|
| BUG-2031 | Critical | App crashes mid-route on Android 12/13 when the stop list exceeds ~40 stops; remaining route is lost and must be reloaded from the server. |
| BUG-2044 | Critical | Dispatch reassignments take 8–15 min to propagate to the driver app; no push notification on route change. Drivers act on stale routes. |
| BUG-2050 | High | Offline mode fails to cache the stop list; app shows a blank route with no connectivity. Blocks rural routes entirely. |
| BUG-2055 | High | "Mark delivered" requires 3 taps across 3 screens; no single-tap completion. Top frontline complaint; drives off-platform workarounds. |
| BUG-2061 | High | Proof-of-delivery photo upload fails silently on weak signal (~35% failure); no retry queue, no success confirmation. |
| BUG-2068 | Medium | Route optimization ignores road closures and known access constraints (loading docks, one-way streets); no way to save local overrides. |
| BUG-2072 | Medium | Driver status changes lag 20–60 min on the dispatcher dashboard; "in progress" shown for completed stops. |
| BUG-2079 | Medium | Core actions (Start Route, Mark Delivered) are buried 2–3 levels deep after recent feature additions; no configurable home screen. |
| BUG-2085 | Low | GPS pin drifts up to 200m in dense urban areas, causing incorrect "arrived at stop" auto-detection. |
| BUG-2090 | Low | New-user onboarding tutorial cannot be re-opened after first launch; no in-app help for "report failed delivery." |

## 3. Backlog: Scenario B · RouteLogic Velocity

| # | Feature | What it does | Origin |
|---|---|---|---|
| B1 | One-Click Compliance Checklist | Collapse the 14.6-min compliance step into a smart pre-filled form | M3 Data |
| B2 | Smart Daily Report Auto-Fill | AI auto-populates the daily report; review & submit in one click | M3 Data |
| B3 | Shift Handoff Wizard | Guided handoff flow, saves ~6.8 min/day | M2 UXR |
| B4 | Mobile-First Coordinator Dashboard | Core dispatch/compliance/handoff in 2 taps | M2 Journey |
| B5 | Step Progress Indicator | Show where you are in the dispatch workflow | M3 Funnel |
| B6 | Driver Alert Notifications | Push alerts on route changes/compliance flags | M2 Interview |
| B7 | Contextual AI ETA Display | Surface predictive ETA inline (current adoption 11%) | M3 Adoption |
| B8 | Fleet Analytics Manager View | Exec dashboard with drill-down | Sales |
| B9 | Compliance Audit Trail Export | One-click PDF for regulatory audits | Legal/CS |
| B10 | In-App Coordinator Training | Guided onboarding for new Coordinators | CS |

## 4. Data snapshots (Module 3, Scenario B · RouteLogic)

### Snapshot 1 of 3 · Feature Adoption by Role (Daily Active Users)
Percentage of Daily Active Users who used each feature, broken down by role. [Screenshot](./snapshots/snapshot-1-adoption.png)

| Feature | Drivers | Coordinators | Managers | Strategic note |
|---|---|---|---|---|
| Live Dispatch Board | 88% | 91% | 34% | Core, used daily by frontline |
| Route Optimizer | 72% | 85% | 28% | Core, high frontline adoption |
| Compliance Checklist | 64% | 77% | 18% | High friction (see Snapshot 2) |
| Financial Reporting Suite | 3% | 8% | 86% | Manager-only universe |
| Shift Scheduling Module | 15% | 42% | 79% | Adoption gap at coordinator level |
| AI Predictive ETAs | 11% | 23% | 9% | Headline feature, low adoption |

**Critical signal (course):** Drivers and Coordinators cluster on 3 core features. Everything else is below 25%. AI Predictive ETAs, a headline investment, is used by only 11% of drivers.

### Snapshot 2 of 3 · Coordinator Daily Dispatch Workflow Completion
Drop-off at each stage, plus time spent on every task vs. best-in-class benchmarks. [Screenshot](./snapshots/snapshot-2-workflow.png)

| Stage | Reach |
|---|---|
| Open RouteLogic | 100% |
| Load Today's Fleet View | 94% |
| Assign Routes via Optimizer | 71% |
| Log Compliance Checks | 48% |
| Complete Shift Handoff | 31% |
| File Daily Report | 18% |

| Workflow step | Avg time (min) | Benchmark | Gap |
|---|---|---|---|
| Open RouteLogic → Load Fleet | 1.5 | 1.0 | +0.5 min |
| Assign Routes via Optimizer | 8.2 | 4.0 | +4.2 min |
| Log Compliance Checks | 14.6 | 3.0 | +11.6 min |
| Complete Shift Handoff | 11.3 | 4.5 | +6.8 min |
| File Daily Report | 9.7 | 3.0 | +6.7 min |

**Critical signal (course):** 69% of Coordinators abandon the workflow after Route Assignment. Compliance Checks take 14.6 min vs. a 3-min benchmark, nearly 5× longer. This is the primary driver of the 31 minutes of daily wasted time surfaced in the NPS data.

### Snapshot 3 of 3 · Account Health & CSAT by Segment
High-level sentiment (NPS) and feature-specific satisfaction (CSAT). The CSAT heatmap is scored on a 5.0 scale. [Screenshot](./snapshots/snapshot-3-csat.png)

| KPI | Current | 2 years ago | Signal |
|---|---|---|---|
| Coordinator NPS | −12 | +18 | 30-point collapse |
| Avg daily time lost (manual workarounds) | 31 min | ~9 min | 3.4× increase |
| Accounts citing complexity as churn reason | 4 of 5 | 1 of 8 | Structural shift |
| Velocity pilot: route-assign speed | +34% | · | Hypothesis supported |

**CSAT score by role × feature cluster (5.0 scale)**

| Role | Core Dispatch | Compliance | Scheduling | Reporting | AI / Predictions |
|---|---|---|---|---|---|
| Drivers | 4.3 | 2.8 | 1.9 | 1.1 | 2.1 |
| Coordinators | 4.1 | 2.2 | 2.6 | 1.3 | 2.4 |
| Managers | 3.6 | 3.9 | 3.4 | 4.5 | 3.1 |

Bands: Strong (4.0+) · OK (3.5 to 3.9) · Watch (3.0 to 3.4) · Weak (2.0 to 2.9) · Critical (<2.0).

**Critical signal (course):** Compliance and Scheduling are the lowest-rated clusters for Drivers and Coordinators. Managers are satisfied with Reporting (4.5) and Compliance (3.9), but the frontline is struggling, driving the NPS collapse from +18 to −12.

**Pivot check (course, cut off in the screenshot):** "If your persona is currently satisfied (green) in the heatmap, review the red cells. Reconsider whether your initiative is targeting the…"

## 5. Index: who feels which pain (our grouping)

| Theme | Persona | Pain (data) | Sources |
|---|---|---|---|
| Stop close-out | Driver | 3 taps on 3 screens to mark a stop delivered; drivers text the dispatcher instead | UXR-01, BUG-2055 |
| Proof of delivery | Driver, warehouse lead | ~35% of photo uploads fail silently (BUG); "half fail" (UXR); retaken 3 times | UXR-07, BUG-2061 |
| Route changes and live status | Dispatcher | Reassignments take 8–15 min to arrive; dashboard lags 20–60 min; WhatsApp is "the real system" | UXR-02, UXR-09, BUG-2044, BUG-2072 |
| Reliability | Driver | Crash past ~40 stops on Android 12/13 (20 min lost); blank route offline; paper and screenshot backups | UXR-03, UXR-06, UXR-12, BUG-2031, BUG-2050 |
| Routing quality | Driver, ops manager | Ignores closures and loading docks; overridden daily; enterprise account evaluating a routing-only rival | UXR-04, UXR-05, BUG-2068 |
| Bloat and navigation | Driver, ops manager | Core actions 2–3 levels deep; frontline uses "maybe 5%" | UXR-04, UXR-08, UXR-11, BUG-2079 |
| Onboarding | New driver | Can't onboard in a day; tutorial can't be reopened; can't find "report failed delivery" | UXR-08, BUG-2090 |
| Location accuracy | Driver | GPS drifts up to 200 m, so arrival detection is wrong | BUG-2085 |
| Business risk | Manager | Renewal at risk; enterprise account evaluating a competitor | UXR-04, UXR-10 |

**What the raw notes show (fact):**
- No note or bug report mentions vehicle checks, pre-departure checks, compliance or shift handoff.
- Every count here is small and qualitative: 12 notes, 10 bugs and one focus group of 7. The only rates are ~35% upload failure (BUG-2061), 5 of 7 drivers keeping paper (UXR-12) and "maybe 5%" of features used (UXR-04).
- The two upload-failure figures disagree: ~35% (BUG-2061) vs "half fail" (UXR-07). Use the bug report's figure; the quote is an estimate.

**Backlog against the notes and bugs (fact, from comparing sections 1–3):**
- No backlog item targets the top driver complaints: 3-tap "mark delivered" (BUG-2055), failed photo uploads (BUG-2061), routing quality (BUG-2068), crashes (BUG-2031) or offline mode (BUG-2050).
- B1 says what the compliance step costs (14.6 min) but not what the checklist contains.
- B3's origin is "M2 UXR", yet none of UXR-01–12 mentions shift handoff.
- B6 matches UXR-02 and BUG-2044 (route changes take 8–15 min, no push notification).
- B4 and B10 target coordinators. The navigation and onboarding pain in UXR-08, UXR-11 and BUG-2079 comes from drivers.
- The backlog's 14.6 min (B1), ~6.8 min (B3) and 11% (B7) match Snapshots 1–2.

**Snapshots against the rest (fact, from comparing sections 1–4):**
- **Every Snapshot figure quoted in v0.1/v0.2 matches,** with one correction: the "daily report CSAT 1.3" quote is the Coordinator **Reporting** cluster score, not a daily report score.
- **The course's own signals don't add up exactly.** "69% abandon after Route Assignment" equals 100% − 31% (the Shift Handoff reach). The drop from Route Assignment (71%) to Compliance (48%) is 23 points.
- **"Primary driver of the 31 minutes" is the course's interpretation.** The Snapshot doesn't break the 31 min down by step.
- **Core Dispatch is the only Strong cluster for the frontline** (4.3 drivers, 4.1 coordinators). Managers rate it 3.6.
- **Compliance is used daily but rated Weak by the frontline:** 64% of drivers and 77% of coordinators use it, with CSAT 2.8 and 2.2.
- **Scheduling is rated Critical by drivers (1.9).** Only 15% of drivers use it, so the score rests on few users.
- **Route assignment is still 4.2 min over its benchmark,** although the Velocity pilot sped it up by 34% (the Snapshot doesn't give the pilot's design).

## 6. Working assumptions (not course data)

| ID | Assumption | Basis | How to test | If false |
|---|---|---|---|---|
| A1 | **1 coordinator per 20 drivers** at a typical RouteLogic customer site. | No course data gives coordinator or driver headcounts. We found no published last-mile benchmark. Closest web references (unverified secondary sources): ~1 dispatcher per 28 drivers in long-haul trucking (MIT CTL, 2021, one carrier, quoted by ainora.lt); 5–19 drivers per dispatcher from a model on the Locus blog, depending on how often drivers need help; Amazon delivery partners run 20–40 vans with 30–70 drivers (Amazon UK DSP page). | Ask 3–5 pilot customers for their coordinator and driver headcounts. | Coordinators per account = drivers ÷ 20, and the 14.6 min compliance step (data: Snapshot 2) is measured per coordinator. Fewer drivers per coordinator (e.g. 1:10) means more coordinators per account, so time saved per account goes up. More drivers per coordinator (e.g. 1:28) means it goes down. Recalculate any per-account savings. |
| A2 | **Dispatch reassignments are rare: 1–2 drivers per coordinator per day**, i.e. about 5–10% of routes with A1's 20 drivers. This counts reroutes sent by the dispatcher, not drivers changing the order of their own stops. | No course data gives a count. UXR-02 and BUG-2044 show reassignments happen and take 8–15 min to reach the driver, but not how often. Web references measure other things (unverified secondary sources): 69% of companies say they frequently adjust routes in real time, 39% several times a day (ORTEC survey, 2025, vendor-run); 4 in 5 US routes left the planned stop order (MIT CTL, 2019), which counts driver deviations, not reassignments. | Pull reassignment events per coordinator per day from Core Dispatch logs for 2 weeks, or ask 3–5 pilot customers. | If reassignments are more frequent, the 8–15 min delay (BUG-2044) hits more drivers each day, and push alerts on route changes (B6) become worth more. If they are even rarer, B6 stays low priority. |
| A3 | **30 stops per route on average** (one route per driver per day). | No course data gives stops per route. BUG-2031 (crash past ~40 stops) suggests some routes run longer than 40 but not most, which fits a 30-stop average. Web references are much higher, but they're US parcel delivery (unverified secondary sources except the first): mean 142–148 stops per route across 9,184 Amazon routes (Amazon Last Mile Routing Research Challenge data set, MIT CTL, 2022); UPS about 125 stops a day (UPS figure quoted by mywayroute.com); Amazon delivery partners 120–200+ (drivers' reports, routerra.io). | Pull the stops-per-route distribution from route data, or ask 3–5 pilot customers. | Per-stop problems scale with this number: "mark delivered" taps (BUG-2055), photo upload failures (BUG-2061) and GPS arrival detection (BUG-2085). Each extra second per stop costs 30 s per driver per day, or 10 min per A1 team. At 140 stops that becomes 47 min per team. Also check what share of routes go over 40 stops: that sets how often BUG-2031 crashes. |
| A4 | **21 working days per month.** Use it to turn daily time losses into monthly ones. | No course data gives operating days. Chosen by the PM as a standard 5-day week. Last-mile fleets often run 6–7 days a week. | Ask 3–5 pilot customers how many days a month their drivers and coordinators work. | Monthly figures scale in proportion: 26 days (6-day week) adds 24%, 30 days adds 43%. The ranking of problems doesn't change. |
| A5 | **1,000 drivers** on RouteLogic, used as the company-wide base for sizing problems. With A1 that's 50 coordinators; with A3, 30,000 stops a day. | No course data gives a driver count. Set by the PM as a round sizing base. | Pull active driver counts from account data. | All company-wide hours scale in proportion. The ranking of problems doesn't change. |
| A6 | **"Mark delivered" costs 4 s extra per stop** against a one-tap close-out. | BUG-2055 and UXR-01 give 3 taps on 3 screens, but no time. PM estimate. | Time the current flow against a one-tap prototype with 5 drivers. | Each second is 175 h a month (A3–A5). At 4 s: 700 h a month. |
| A7 | **"Start route" costs 3 s extra per use** because it's buried 2–3 levels deep. Assumes every driver uses it 30 times a day. | BUG-2079 gives the depth; the 30 uses a day come from one driver (UXR-11). PM estimate for the time. | Usage logs for "start route", plus timing it with 5 drivers. | At 3 s and 30 uses a day: 525 h a month (A4, A5). Overlaps with A6 if both come from the same menu depth. |
| A8 | **10% of stops are made on weak signal**, and every stop needs a proof-of-delivery photo. | BUG-2061 gives ~35% failure on weak signal, but not how many stops are on weak signal. PM estimate. | Upload logs: share of stops with weak signal and with a photo. | Sets how many uploads fail: 30,000 × 10% × 35% ≈ 1,050 failed uploads a day. |
| A9 | **Each failed photo upload costs 1 min** (retaking and waiting). | UXR-07: drivers retake up to 3 times, with no time given. PM estimate. | Time retakes during a ride-along or in upload logs. | With A8: 368 h a month. Each extra minute adds the same again. |
| A10 | **10% of drivers lose 5 min a day** overriding the route. | UXR-05: one driver overrides "every day"; BUG-2068 gives no rate. PM estimate. | Count manual reorders or deviations in route logs. | 175 h a month. Routing quality (candidate D) moves up or down with it. |
| A11 | **2% of drivers have a crash that loses the route each day,** at 20 min each. | BUG-2031 (crash past ~40 stops on Android 12/13) and UXR-03 (20 min lost) give no rate. With A3 (30 stops), only longer routes hit it. | Crash logs by Android version and route length. | 140 h a month, plus office time spent reading stops back. Each 1% of drivers is 70 h a month. |
| A12 | **The Core Dispatch CSAT cluster doesn't cover stop close-out** ("mark delivered"). Drivers' 4.3 for Core Dispatch says nothing about close-out. | PM call. Snapshot 3 doesn't define what each cluster contains. BUG-2055 calls close-out the top frontline complaint, which would be odd inside a cluster rated Strong. | Get the CSAT survey's cluster definitions from the research team, or ask 5 drivers to rate close-out on its own during the baseline. | If close-out is part of Core Dispatch, drivers are broadly satisfied there, which is the course's pivot warning. Revisit the choice in Step 1, and keep Core Dispatch CSAT ≥4.0 as the guardrail either way. |
