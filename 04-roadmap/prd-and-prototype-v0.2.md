# PRD & Prototype Sprint (Module 4) · v2: pre-departure check

> **v2. Previous version: [prd-and-prototype-v0.1.md](./prd-and-prototype-v0.1.md).** It covers B1 reframed as a mobile pre-departure vehicle check. Full PRD: [prd-v0.2.md](./prd-v0.2.md). Prototype: [predeparture-prototype-v0.2.html](./predeparture-prototype-v0.2.html).

## Pick & scope with MoSCoW
- **The "Now" feature I'm scoping (name + one-line core description):** Mobile Pre-Departure Check (B1 v2). Drivers check their van on mobile, starting from its last known state, re-confirm safety in one tap and mark only new damage on a van diagram. Coordinators review the exceptions on a fleet overview.
- **My finalized Must-Haves (after overriding the AI):**
  - **M1:** Carried-over vehicle state (damage map, vehicle data, last check by whom and when) loads when the van is opened.
  - **M2:** Safety items re-confirmed every departure: pre-filled hints, "Confirm all OK" in one tap, a "Fail" per item, never auto-confirmed.
  - **M3:** A top-down van damage diagram with tappable zones. New damage records zone, type, severity and a photo placeholder. "No new damage" is one tap.
  - **M4:** Submitting sets the van to Cleared, New damage or Blocked, and the check becomes the van's new last known state.
  - **M5:** A dispatcher overview of every van's status, new damage and safety fails, with damage sign-off.
- **What I demoted from Must → Should/Won't, and why:**
  - **Offline capture (Should):** depots are assumed to have signal. Rural signal gaps (UXR-06) matter for routes more than for the depot check.
  - **"Request re-check" for dispatchers (Should):** no data shows coordinators need it. A blocked van is already visible to the driver on screen and to dispatch in the overview.
  - **Four-side-view diagram (Could):** more design time and more taps than the top-down view. It would put the ≤2 min driver guardrail (target) at risk.
  - **Full carry-over of safety answers (rejected):** it would turn "no change" back into silence, which is the exact problem behind assumption A1.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** what carries over and what doesn't. Damage and vehicle data carry over, but safety items are never auto-confirmed, and any safety fail always blocks the van. The PRD also labels every number as input data or target, and names the untested assumption (A1: paper checklist, ad-hoc chat photos) that the whole case rests on.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Three gaps, now fixed in [prd-v0.2.md](./prd-v0.2.md):
  1. **Ordering:** when the same van has two departures, the second check could be started before the first, so carry-over would begin from yesterday's state. I added a rule that locks the later departure until the earlier one is checked.
  2. **Unsigned damage:** the PRD didn't say how damage reported that morning but not yet signed off by dispatch should look to the afternoon driver. It now shows as carried over with an "Awaiting sign-off" label, so the driver doesn't report it twice.
  3. **Tap targets:** the wheel zones measured about 31px on a phone, below the 44px rule in the PRD. I added an enlarged invisible hit area (about 50 × 65px), and FR4 now states the minimum.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** [predeparture-prototype-v0.2.html](./predeparture-prototype-v0.2.html). It's a single file that opens in a browser and needs internet for React from a CDN. The GitHub repo is private, so a public link needs GitHub Pages or a host such as Netlify Drop.
