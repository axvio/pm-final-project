# PRD: Mobile Pre-Departure Check (B1 · v2)

**Title:** Mobile Pre-Departure Check · **Author:** Axel Violon · **Status:** Draft · **Target:** High-Fidelity Prototype

> **v2.** It replaces the proof-of-delivery reading of B1. **Labelling rule:** **(data: source)** = input data, **(target)** / **(assumption)** = ours.
>
> **Evidence gap:** no interview or bug report mentions vehicle checks. Current behaviour is **assumption A1**: drivers check on paper or from memory, report problems ad hoc by photo or chat, and stay silent otherwise, so coordinators dig up each truck's previous state. A1 is validated with about 5 interviews plus depot observation before the pilot.

## 1. The Big Picture

**Vision:** Every van leaves the depot in a known, safe state, recorded once by the driver on mobile and carried over to the next route, so coordinators review exceptions instead of searching for history.

**Press release**
> RouteLogic today launched the Mobile Pre-Departure Check. Coordinators used to spend 14.6 minutes a day on compliance checks against a 3-minute benchmark (data: Snapshot 2), and only 48% reached the step in RouteLogic (data: Snapshot 2). The van's real condition lived on paper sheets, in chat photos and in drivers' heads (assumption A1). When nothing was reported, nobody could tell whether the van was fine or simply unchecked.
>
> Now each driver opens their van on their phone and sees its last known state: existing damage on a van diagram, and the safety answers from the last check. They re-confirm the safety items in one tap, tap the diagram only if there's new damage, and submit. Coordinators see every van as Cleared, New damage or Blocked, and sign off only what changed. When the same van goes out again in the afternoon, the check starts from the morning's state.

**Success metrics**
- **Primary:** average compliance-check time per coordinator falls from **14.6 min (data: Snapshot 2) to ≤7.3 min (target: −50%)**, measured against the 2-week baseline in the pilot clusters.
- **Guardrail:** the dispatch team's **Core Dispatch CSAT stays ≥4.0** (target; current 4.1, data: Snapshot 3).
- **Second guardrail:** driver pre-departure check time **≤2 min median** (target), so effort doesn't just shift to drivers.

## 2. The Details

### MoSCoW (input to this PRD)
| | Requirement |
|---|---|
| **Must** | **M1:** Carried-over vehicle state: the damage map, vehicle data and last check (who, when) load when the driver opens the van. |
| | **M2:** Safety section re-confirmed every departure: pre-filled with the last answers, one tap for "All OK" and a "Fail" per item. Never auto-confirmed. |
| | **M3:** Damage map: a top-down van diagram with tappable zones. New damage records zone, type, severity and a photo placeholder. "No new damage" is one tap. |
| | **M4:** Submitting sets the van to Cleared, New damage or Blocked, saves a timestamped check record, and that record becomes the van's new last known state. |
| | **M5:** Dispatcher overview: every van's status, new damage and safety fails, plus a sign-off action for new damage. |
| **Should** | **S1:** "Same or new?" prompt when the driver taps a zone that already has damage. **S2:** Dispatcher "Request re-check" action. **S3:** Offline capture with later sync, since depots and rural routes can lack signal (data: UXR-06, BUG-2050). |
| **Could** | **C1:** Real camera capture with annotation. **C2:** Per-van history timeline. **C3:** Checklists configurable per vehicle type or customer. **C4:** Four-side-view diagram. **C5:** Driver signature. |
| **Won't (now)** | Proof-of-delivery changes · route assignment changes · Core Dispatch board changes · AI damage detection · telematics integration · maintenance ticketing · B2, B3, B4, B6 and B9 · login. |

### User stories

**US1: Start from the last known state** (Driver)
As a driver, I want my van's last known state loaded when I open the check, so that I only look for what changed instead of filling a blank sheet.
- Opening a van shows its existing damage on the diagram in grey, labelled "carried over".
- Safety items are pre-filled with the last answers and show "Last checked by [name] at [time]".
- Safety items start **unconfirmed** on every departure, even when pre-filled.

**US2: Confirm or flag in seconds** (Driver)
As a driver, I want to confirm "no change" in one tap and mark new damage on a van diagram, so that the check takes less time than paper and I don't have to send chat photos.
- "Confirm all OK" marks every safety item OK in one tap. Any item can be switched to "Fail".
- "No new damage" is one tap. Tapping a diagram zone opens a form for type, severity and a photo.
- New damage shows in red on the diagram. Submitting is enabled only when every safety item is answered and damage is either confirmed as none or recorded.
- A **safety fail blocks the van**, and the result screen says "Do not depart, dispatch notified".

**US3: Review exceptions, not history** (Coordinator)
As a dispatch coordinator, I want every van's check status in one overview with only the changes highlighted, so that I can release vehicles without searching paper and chat.
- Each van shows its status (Not checked, Cleared, New damage, Blocked), driver, route, check time and the number of new damage items.
- Selecting a van shows its diagram, with carried-over damage in grey and new damage in red, plus any failed safety items.
- "Sign off damage" acknowledges new damage. Once signed off, that damage turns grey and carries over to the next check.

### Screens to build
The template asks for exactly 3 screens. They're the driver's mobile flow. The dispatcher overview (M5) is a **companion screen**, added because the coordinator is the persona the primary metric measures.

**Screen 1: Entry point (Driver · Today's Departures)** · mobile, ≤420px
- Header: driver name, date and a "Pre-departure checks" title.
- One card per departure: van ID, route and time, the last check summary ("Checked 07:52 by Diego · 2 known damages"), a status chip and a "Start check" button.
- The same van appears twice (Route A morning, Route B afternoon) to demonstrate carry-over.

**Screen 2: Feature core (Driver · Pre-Departure Check)** · mobile
- Header: van ID, route and a "Back" link.
- Vehicle card (carried over): plate, odometer at the last check and "Last checked by X at Y".
- Safety section: 6 items (tyres, lights, brakes, fluids, mirrors, horn), each with OK / Fail toggles pre-filled from the last answer but unconfirmed. Includes a "Confirm all OK" button.
- Damage section: a top-down van SVG with 9 zones (front, rear, roof, left, right and the 4 wheels). Carried-over damage shows as grey dots, new damage as red dots. A "No new damage" button sits under the diagram, and a damage form (zone, type, severity, "Add photo" placeholder) appears when a zone is tapped.
- Sticky footer: a progress line ("Safety 6/6 · Damage confirmed") and a "Submit check" button.

**Screen 3: Success / confirmation (Driver · Check Result)** · mobile
- A large status banner: Cleared (green) / Cleared · new damage reported (amber) / Blocked: do not depart (red).
- A summary: safety items OK, new damage count, check time in seconds, timestamp.
- The text "Saved. This becomes the starting point for [next route] in [van]".
- A "Back to departures" button.

**Companion screen: Dispatcher Fleet Overview** · desktop
- Summary tiles: vans checked / total, Blocked, New damage awaiting sign-off, and coordinator review time against the 7:18 target.
- A van table: van, route, driver, status chip, last check time, new damage count, safety fails.
- A detail panel: read-only van diagram, damage list with "carried over" or "new" labels, failed safety items, and "Sign off damage".

### Functional requirements
| # | Rule (from MUST HAVE) |
|---|---|
| FR1 | Opening a van loads 100% of its carried-over damage and the last safety answers from that van's most recent saved check. (M1) |
| FR2 | On every new check, safety items start unconfirmed, even when pre-filled. 0 items are auto-confirmed. (M2) |
| FR3 | "Confirm all OK" sets all 6 safety items to OK in one tap, and any item can then be changed to Fail. (M2) |
| FR4 | The diagram has 9 tappable zones, each with a tap area ≥44px (wheels get an enlarged invisible hit area). A new damage record requires zone, type and severity, and is shown in red. Carried-over damage is shown in grey and can't be deleted by the driver. (M3) |
| FR5 | Submit is disabled until all 6 safety items are answered and damage is either recorded or confirmed as "No new damage". (M2, M3) |
| FR6 | The result is **Blocked** if ≥1 safety item fails, **New damage** if there are no fails and ≥1 new damage item, and **Cleared** otherwise. (M4) |
| FR7 | A submitted check is saved with van, route, driver, timestamp and duration, and becomes the van's last known state for its next departure. (M1, M4) |
| FR8 | The dispatcher overview shows every van's latest status. Signing off new damage turns it into carried-over damage for future checks. (M5) |

### Smart behaviors
| Situation (If…) | Outcome (Then…) |
|---|---|
| The driver opens a van checked earlier today | Its damage map and safety answers are pre-filled, with "Last checked by X at Y" |
| The driver opens a van with no previous check | The diagram is empty, safety items have no pre-fill, and a "First check for this van" note shows |
| The driver taps "Confirm all OK" | All 6 safety items show OK, and the progress line reads "Safety 6/6" |
| The driver taps a zone that already has carried-over damage | Prompt: "Same damage as before, or new?" Same = nothing added; New = damage form |
| The driver marks a safety item as Fail | A reason field is required, and the result will be Blocked |
| The driver reports new damage without a safety fail | Result: New damage. The van can depart, and dispatch sees it for sign-off |
| A van is Blocked | The dispatcher overview shows it in red at the top of the table and flags "Do not release" |
| The dispatcher signs off new damage | The damage turns grey (carried over) for the van's next check |
| The same van's afternoon check opens | It starts from the morning check, including damage reported that morning |
| The same van has an earlier departure today that hasn't been checked | The later departure is locked ("Available after Route A check"), so carry-over never starts from a stale state *(added after prototyping)* |
| Damage reported earlier today hasn't been signed off by dispatch yet | The next driver sees it as carried over (grey), labelled "Awaiting sign-off", and doesn't need to report it again *(added after prototyping)* |

### Technical constraints (what not to build)
- **State and data:** React with **useState only**. No useReducer, Context, Redux, localStorage or router.
- **No external APIs and no backend.** All data is hard-coded mock data: 4 vans and 5 departures today (Van 12 runs Route A and Route B), with 2 known damages on Van 12 and 1 on Van 07. React loads from a public CDN as a library, not as a data API.
- **No login.** A role switch (Driver / Dispatcher) stands in for two signed-in users, and the names are hard-coded.
- **No real camera or image upload.** "Add photo" attaches a placeholder.
- **No maps, telematics or notifications.** The diagram is an inline SVG.
- **Layout:** driver screens are mobile-first, ≤420px wide with tap targets ≥44px. The dispatcher screen is desktop.

## 3. The Logistics

### Features out (from WON'T HAVE)
- **Proof-of-delivery changes** (one-tap Mark Delivered, photo retry): v0.1 scope, not this initiative.
- **Route assignment and Core Dispatch board changes.** The board is guardrail territory.
- **AI damage detection** from photos, and **telematics integration** (automatic odometer, fuel, fault codes).
- **Maintenance or workshop ticketing** for blocked vans.
- **B2, B3, B4, B6 and B9:** later roadmap items. B6 (driver alerts) isn't needed for the check, because a blocked van already shows on the driver's screen and on the dispatcher overview.
- **Login and user management.**

### Edge cases
| Unhappy path | Handling |
|---|---|
| The van has no previous check | It starts empty, with the note "First check for this van", and every item must be answered |
| The driver taps Submit twice | The button disables on the first tap, and one record is saved |
| The driver leaves mid-check | The draft is lost (useState only), and the prototype warns before leaving |
| A Blocked van is opened again by the driver | It starts a new check; the block clears only if all safety items pass |
| The dispatcher opens a van that hasn't been checked | The status is "Not checked", and the last known state from the previous check is shown read-only |
| **Safety / hallucination guard** | Safety items are **never auto-confirmed**, so carry-over pre-fills answers but each departure needs an explicit tap. The driver can't delete carried-over damage. The app never infers damage or condition: everything shown comes from a saved check or the driver's input on this check. Any safety fail always results in Blocked. |

### Decision log
1. **Safety items are re-confirmed on every departure; only the damage map and vehicle data carry over fully.** Full carry-over would be faster, but "no change" would become silence again, which is the problem we're removing (assumption A1). One extra tap for "Confirm all OK" keeps the check valid and stays within the ≤2 min driver guardrail (target).
2. **A top-down diagram, plus a minimal dispatcher overview inside B1.** Four side views (like a rental-car form) would capture more detail but need more design time and more taps. A fuller coordinator dashboard is B4 in Next. Both choices keep the pilot buildable for 2 engineers and 1 designer.

### Evals
| Eval | Target |
|---|---|
| **Carry-over accuracy** | In 100% of test runs, the second check on the same van shows every damage item and safety answer from the first check, and 0 items that weren't recorded |
| **Time-on-task** | The driver's "no change" path (open → Confirm all OK → No new damage → Submit) takes **≤4 taps and ≤30 s** in usability tests, well within the ≤2 min guardrail (target). Coordinator review of all vans takes **≤7.3 min** (target). |
| **Safety trigger** | 0 vans reach Cleared or New damage with a failed safety item, and 0 safety items are confirmed without a driver tap, across all test runs |
