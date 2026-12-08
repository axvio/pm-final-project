# Competitive Analysis & Journey Map (Module 2) · v2: pre-departure check

> **v2. Previous version: [competitive-and-journey-v0.1.md](./competitive-and-journey-v0.1.md).** v0.1 was built around dispatcher–driver sync. v2 follows the Module 3 pivot to a **pre-departure vehicle check**.
>
> **Labelling rule:** **(data: source)** = input data, **(assumption)** = ours.
>
> **Evidence gap:** no interview or bug report mentions vehicle checks. The workaround below is assumption A1, from the PM, and must be validated with about 5 interviews plus depot observation.

## Responses
- **Role, who are you solving for? (the specific user segment or profile):**
  - **Persona 1, the Departing Driver:** a regional delivery driver who walks around the van before each route, often taking the same van out more than once a day. Their real-world grounding is the paper habit and the demand for speed in UXR-12 (data). Their vehicle-check behaviour is assumption A1.
  - **Persona 2, the Dispatch Coordinator:** releases vehicles after route assignment and logs compliance. They spend 14.6 min on the step against a 3-min benchmark (data: Snapshot 2) and rate it 2.2 (data: Snapshot 3).
  - **Why these two:** the driver is the only one who sees the vehicle, and the coordinator is the one who has to vouch for it. Today nothing connects the two except paper and chat (assumption A1).
- **Goal, what is this user ultimately trying to achieve?:** Send every vehicle out in a known, safe state, recorded once, without the coordinator reconstructing its history.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** No one holds the vehicle's last known state. The driver only reports when something is wrong, so the coordinator has to dig through paper, chat and the app to find the truck's previous condition before signing off (assumption A1).
- **External tools, the outside platforms or tools the user is forced to use:** A paper checklist (or memory), phone photos, and WhatsApp or text messages (assumption A1). The scenario brief says field teams use "phone photos and group texts" (data: scenario brief).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** (assumption A1)
  1. The driver walks around the van with a paper checklist or from memory.
  2. If there's damage, the driver sends a photo or chat message; if not, nothing is sent.
  3. The coordinator opens the compliance step in RouteLogic after route assignment.
  4. The coordinator searches paper, chat and earlier records to find the truck's previous state.
  5. The coordinator signs off, or chases the driver if something doesn't match.
- **Core frustration, the exact moment the process feels most "broken":** Step 4. The coordinator can't tell "no news" from "nobody checked", so every sign-off starts with a search. This is the most likely place for the 14.6 min (data: Snapshot 2) to go (assumption).
- **The evidence, a specific quote or behavior from the research that proves this:** There's no direct quote, which is the main evidence gap. The closest are:
"Five of seven drivers keep a paper manifest 'just in case the app dies.'" (data: UXR-12, about route manifests rather than checklists)
Compliance takes 14.6 min against a 3.0 min benchmark, only 48% of coordinators reach it (data: Snapshot 2), and it comes straight after route assignment (data: Snapshot 2).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [future-state-journey-v0.2.html](./future-state-journey-v0.2.html)
