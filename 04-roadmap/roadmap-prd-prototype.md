# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A frontline dispatch coordinator at a regional delivery fleet who logs compliance for every stop and depends on drivers to produce the proof of delivery. Their goal is to close every stop with valid proof inside RouteLogic, without chasing drivers.
- **Primary metric:** Average compliance-check time per coordinator falls from 14.6 to ≤7.3 min (−50%), against a 3-min benchmark. Supporting signals: in-app compliance completion rises from 48% to ≥65%, and first-attempt photo upload success rises from about 65% to ≥95%.
- **Moment of misery:** Proof of delivery is slow and fails silently. Drivers tap through three screens to mark a stop delivered, so some text dispatch instead (UXR-01, BUG-2055), and about 35% of proof photos fail to upload without warning, so drivers retake them up to three times (UXR-07, BUG-2061). Coordinators then rebuild the record from WhatsApp and screenshots, and fewer than half complete compliance in-app.
- **Guardrail:** The dispatch team's Core Dispatch CSAT stays ≥4.0 (currently 4.1 for coordinators). It's the only area the frontline rates Strong, so the change mustn't break it.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 3 | Major Project | Now | Directly targets the primary metric (14.6 → ≤7.3 min) |
| B2 Smart Daily Report Auto-Fill | 2 | 4 | Time Sinker | Later | The gap is real (+6.7 min, 18% complete, CSAT 1.3), but it's costly, and report completion may rise on its own if compliance and handoff get faster |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Next | Second-largest time gap (+6.8 min, 31% complete). It comes right after compliance in the funnel, so it's the natural next step. |
| B4 Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | Next | Compliance in 2 taps, but too big for the pilot. Build it once B1 shows where the time actually goes, and watch the Core Dispatch CSAT guardrail. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Cut | Coordinators drop off because steps are slow, not because they're lost |
| B6 Driver Alert Notifications | 4 | 2 | Quick Win | Now | The only feature on the list that reaches drivers about missing or failed proof while they're still at the stop. Cheap. |
| B7 Contextual AI ETA Display | 1 | 2 | Fill-In | Cut | Unrelated to compliance, 11% adoption, and it clutters the screen the guardrail protects |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | A Sales request; reporting already rates 4.5 with managers |
| B9 Compliance Audit Trail Export | 2 | 2 | Fill-In | Later | Cheap and protects the buyer side, but it doesn't speed up compliance logging |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Cut | Teaches the current slow flow, and no interview supports it for coordinators. Revisit after B4. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, Directly targets the primary metric (14.6 → ≤7.3 min)
- **B6 Driver Alert Notifications**, The only feature on the list that reaches drivers about missing or failed proof while they're still at the stop. Cheap.

### NEXT, GA Release (weeks 5-8)
- **B3 Shift Handoff Wizard**, Second-largest time gap (+6.8 min, 31% complete). It comes right after compliance in the funnel, so it's the natural next step.
- **B4 Mobile-First Coordinator Dashboard**, Compliance in 2 taps, but too big for the pilot. Build it once B1 shows where the time actually goes, and watch the Core Dispatch CSAT guardrail.

### LATER, backlog
- **B2 Smart Daily Report Auto-Fill**, The gap is real (+6.7 min, 18% complete, CSAT 1.3), but it's costly, and report completion may rise on its own if compliance and handoff get faster
- **B9 Compliance Audit Trail Export**, Cheap and protects the buyer side, but it doesn't speed up compliance logging

### ✂ Cut List
- **B5 Step Progress Indicator**, Coordinators drop off because steps are slow, not because they're lost
- **B7 Contextual AI ETA Display**, Unrelated to compliance, 11% adoption, and it clutters the screen the guardrail protects
- **B8 Fleet Analytics Manager View**, A Sales request; reporting already rates 4.5 with managers
- **B10 In-App Coordinator Training**, Teaches the current slow flow, and no interview supports it for coordinators. Revisit after B4.
