# PRD & Prototype Sprint (Module 4)

> v0.3. Full PRD: [prd.md](./prd.md). Roadmap: [roadmap-prd-prototype.md](./roadmap-prd-prototype.md). **Labelling rule:** (data: source) = course input data, (target) = goals we set.

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B1 One-Click Compliance Checklist: each compliance check opens with every item's last answer, so the coordinator confirms "no change" in one tap, decides on any issue still open, and flags only what's new.
- **My finalized Must-Haves (after overriding the AI):**
  - **M1** Last answers carried over, with who and when; each item starts "Not confirmed".
  - **M2** One-tap **Confirm all unchanged** for items last answered OK.
  - **M3** Issues still open from the last check need their own decision: Still open / Resolved.
  - **M4** A new issue needs a note.
  - **M5** Submitting saves a timestamped record (duration, answers, counts) that becomes the next check's starting point.
- **What I demoted from Must → Should/Won’t, and why:** AI baseline (the course's MoSCoW prompt, fresh session): Must = auto-fill from system data, copy forward yesterday's answers marked "not confirmed", per-vehicle "Confirm all clear", save to the compliance record. Demoted: the AI's "auto-fill from system data" (vehicle, driver, route, document and inspection expiry dates) → Won't (now). It assumes the checklist is about vehicles and documents, which the data never says: pattern 2, the AI filled the gap with a guess instead of asking, the same trap as our v0.2 vehicle check. It also needs integration work the 4-week pilot can't carry (D1). Changed: the AI's per-vehicle "Confirm all clear" → one "Confirm all unchanged" per check, since the unit of a check isn't in the data. Demoted the AI's same-day undo (Should) → Could. Promoted: the AI's "items flagged yesterday need their own confirmation" (Should) → Must (M3). It's how the flagged-issue guardrail (D2) holds; the AI ranked it below fleet-wide bulk confirm, pattern 1. Kept from the AI: copy forward the last answers, "not confirmed" until tapped, save to the record, and its Won't list (no auto-submit, no AI answers, no driver app changes).

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** That "one-click" must never mean "no decision". The backlog says only "a smart pre-filled form" (data: B1). The PRD makes explicit that no item is confirmed without a tap, that issues still open from the last check are never confirmed in bulk (FR2, FR3), and that the share of checks with an issue flagged is a guardrail (target), so a faster check can't quietly become a worse one.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Four gaps, all fixed in [prd.md](./prd.md) and marked "added after prototyping". 1. "Still open" didn't say what happens to the last note: it keeps it, and updating it is now a Could (C5). 2. On a first check "No change" means nothing: the answer is "OK". 3. The confirmation counts weren't defined: FR7 now defines unchanged, edited and flagged. 4. "Confirm all unchanged" could have overwritten a flag whose note was still being typed: it now skips it. The builder also added a "Discard check" link, kept with a confirmation. Unlike the synthesis and MoSCoW runs, the AI builder listed what the PRD left unclear, because the prompt told it to: pattern 2 can be offset by asking the AI to name what's missing.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** Live prototype: https://axvio.github.io/pm-final-project/04-roadmap/compliance-prototype.html (source: [compliance-prototype.html](./compliance-prototype.html)), one HTML file built from the PRD with the course's builder hook.
