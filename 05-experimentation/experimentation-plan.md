# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

**The Module 5 lab was skipped.** There's no A/B test: with 3 pilot accounts there isn't enough traffic for one (the course suggests about 1,000 users per arm, data: Class 3 notes). The validation plan is the pilot set out in the Module 3 hypothesis, summarised below.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | A compliance checklist that opens with each item's last answer, so coordinators confirm "no change" in one tap and edit only the exceptions, halves the compliance step: 14.6 min (data: Snapshot 2) → ≤7.3 min (target) |
| Experiment design (A/B, etc.) | Pilot against a comparison group, one of the methods the course offers when there's too little traffic for an A/B test (data: Class 3 notes). A 2-week baseline, then a 4-week pilot on 3 accounts (project constraint), compared with similar accounts outside the pilot over the same weeks, or before and after if there are none |
| Primary metric | Average compliance-check time per coordinator, 14.6 → ≤7.3 min (target). Supporting: in-app reach, 48% (data: Snapshot 2) → ≥65% (target) |
| Guardrail metric | Core Dispatch CSAT ≥4.0 for drivers and coordinators (target), and the share of checks with at least one issue flagged doesn't fall below the baseline (target) |
| Decision rule (ship / kill / pivot) | **Scale:** time down ≥50%, reach ≥65%, both guardrails hold. **Iterate:** time down 30–50%, guardrails hold. **Pivot:** time down <30%, or reach doesn't move. **Kill:** either guardrail breached. All thresholds are targets, set before the pilot starts |

## Findings & decision _(after running it)_

Not run yet.
