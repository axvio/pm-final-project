# Evidence base: RouteLogic (Scenario 2)

> Course input data, copied verbatim. Everything in sections 1–3 is fact: cite it as (data: UXR-xx), (data: BUG-xxxx) or (data: B1).
> Section 4 is our index and analysis, not course data.
> The course PRD template is in [`prd-template.md`](./prd-template.md).
> Still missing: Snapshots 1–3.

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

## 4. Index: who feels which pain (our grouping)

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
- The backlog's 14.6 min (B1), ~6.8 min (B3) and 11% (B7) match the Snapshot figures quoted in v0.1/v0.2. The Snapshots themselves still need checking.
