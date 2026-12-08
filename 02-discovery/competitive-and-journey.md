# Competitive Analysis & Journey Map (Module 2) · v0.3: one-tap stop close-out

> **v0.3. Previous version: [competitive-and-journey-v0.2.md](./competitive-and-journey-v0.2.md).** v0.2 followed a pre-departure vehicle check that rested on v0.2-A1, with no interview behind it. v0.3 follows the driver through one stop, to the problem chosen in Step 1: "mark delivered" takes 3 taps on 3 screens (data: BUG-2055).
>
> **Labelling rule:** **(data: source)** = course input data, **(assumption: A#)** = working assumptions in `00-scenario/evidence.md` section 6, **(target)** = goals we set.

## Responses
- **Role, who are you solving for? (the specific user segment or profile):**
  - **Primary, the delivery driver** (Diego, 3 yrs, data: UXR-01). Closes out about 30 stops a day (assumption: A3), often at a doorstep with a package in one hand (data: UXR-01).
  - **Secondary, the dispatch coordinator.** Relies on drivers' status updates to run the day, and today "can't trust the board" (data: UXR-09).
  - **Why these two:** the driver is the only one who can close out a stop, and the coordinator is the one who acts on it. When the driver texts instead of closing out (data: UXR-01), the coordinator gets a message, not a status. That this feeds the untrusted board is an (assumption, see PLAN.md golden thread).
- **Goal, what is this user ultimately trying to achieve?:** Record each delivery once, with proof, and move on to the next stop, without a follow-up text or call.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Closing out a stop takes 3 taps on 3 screens, with no single-tap completion (data: BUG-2055). The driver does this in the rain, at a doorstep, with a package in one hand (data: UXR-01).
- **External tools, the outside platforms or tools the user is forced to use:**
  - Texts to the dispatcher instead of closing out in the app (data: UXR-01).
  - A WhatsApp group that dispatch calls "the real system" (data: UXR-02).
  - A paper manifest, kept by 5 of 7 drivers in the focus group (data: UXR-12).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** (today, one stop)
  1. Arrives at the doorstep and hands over the package, often with one hand full (data: UXR-01).
  2. Opens the stop and taps through 3 screens to mark it delivered (data: BUG-2055, UXR-01).
  3. Takes the proof-of-delivery photo. On weak signal, about 35% of uploads fail silently, so drivers retake up to 3 times (data: BUG-2061, UXR-07). Where the photo sits in the 3-screen flow isn't in the data.
  4. Or skips steps 2–3 and texts the dispatcher instead (data: UXR-01).
  5. The coordinator's board shows the stop "in progress" for up to an hour after delivery (data: UXR-09, BUG-2072), so dispatch can't rely on it.
- **Core frustration, the exact moment the process feels most "broken":** Step 2. Three screens for the action a driver repeats at every stop, about 30 times a day (assumption: A3), at an estimated 4 s extra each (assumption: A6). It's the point where drivers give up on the app and switch to texting (data: UXR-01, BUG-2055).
- **The evidence, a specific quote or behavior from the research that proves this:**
  "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (data: UXR-01, Diego, driver)
  Behaviour: BUG-2055 calls it the top frontline complaint and says it "drives off-platform workarounds" (data). All 7 drivers in the focus group said speed of the core actions matters more than any new feature (data: UXR-12).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [future-state-journey.html](./future-state-journey.html)
