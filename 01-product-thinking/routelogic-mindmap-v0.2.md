# Mindmap: RouteLogic Foundations

> Evidence sources: user research notes `UXR-01`–`UXR-12`, bug reports `BUG-2031`–`BUG-2090`, the RouteLogic scenario brief, and [problem-hook-v0.2.md](./problem-hook-v0.2.md).
> ⚠ = strategic tension to debate. *Assumption* = no supporting data in the evidence set.
> Effort ratings are PM estimates without engineering input. Impact ratings come from bug severity and how often an issue recurs in interviews.

```mermaid
mindmap
  root((RouteLogic Foundations))
    1 Jobs to be done
      Driver
        Know my stops with or without signal
        Complete a stop in seconds, one-handed
        Prove the delivery happened
        Report a failed delivery
        Get route changes the moment they happen
      Dispatcher
        Reassign a route and know the driver saw it
        See the true live status of every stop
        ⚠ Handle same-day disruption inside the product
      Ops and regional managers
        Trust the reporting they bought us for
        Get new drivers productive fast
        Show field adoption to justify renewal
    2 Friction points
      Reliability
        Crash past ~40 stops on Android 12/13 loses the route
        Blank route when offline
        Photo uploads fail silently ~35% of the time
      Sync
        Reassignments take 8-15 min with no push
        Dashboard status lags 20-60 min
      Core workflow
        Mark Delivered takes 3 taps on 3 screens
        Start Route buried 2-3 levels deep
        Menus inside menus, help not re-openable
      Routing quality
        Ignores closures, docks, one-way streets
        Daily manual overrides, none saved
      Workarounds
        WhatsApp group as the real system
        Paper manifests and route screenshots
        Texting dispatch instead of marking delivered
    3 Feature ideas by effort vs impact
      Must fix regardless of effort
        Large-route crash fix with local route persistence
      Quick wins - low effort, high impact
        One-tap Mark Delivered
        Push notification on route change
        Upload confirmation and retry queue
        Findable Report Failed Delivery and re-openable help
      Big bets - high effort, high impact
        Offline-first stop list cache
        Real-time driver and dispatch sync
        ⚠ Driver mode with a stripped-down home screen
        ⚠ One-screen disruption re-route
      Medium bets
        Saved local route overrides and access notes
        Live traffic and closure data feeds
      Deprioritize
        GPS arrival-detection tuning
        ⚠ New admin and reporting features
    4 Monetization paths
      Protect the enterprise licence
      ⚠ Lean per-driver Field tier
      Modular core plus add-ons
      ⚠ Premium routing intelligence add-on
      Analytics upsell backed by real field data
    5 Retention risks
      Enterprise churn to a leaner rival
      Renewal blocked by low driver adoption
      Shadow systems become the system of record
      Trust lost after route or photo data loss
      Feature creep keeps burying core actions
      Reporting runs on incomplete field data
```

## 1. Core jobs to be done

| Persona | Job | Evidence |
|---|---|---|
| Driver | Know my stops for the day, with or without signal | UXR-06, BUG-2050, UXR-12 |
| Driver | Complete a stop in seconds, often one-handed at a doorstep | UXR-01, BUG-2055 |
| Driver | Prove the delivery happened and know it registered | UXR-07, BUG-2061 |
| Driver | Report a failed delivery | UXR-08, BUG-2090 |
| Driver | Get route changes the moment they happen | UXR-02, BUG-2044 |
| Dispatcher | Reassign a route and know the driver has seen it | UXR-02, BUG-2044 |
| Dispatcher | See the true live status of every stop | UXR-09, BUG-2072 |
| Dispatcher | ⚠ Handle same-day disruption without leaving the product | UXR-02. The original problem hook's re-route specifics (12+ screens, ~15 min) were not supported by the data. |
| Ops / regional manager | Trust the reporting | UXR-10 |
| Ops / regional manager | Get new drivers productive fast | UXR-08 |
| Ops / regional manager | Show field adoption to justify renewal | UXR-04, UXR-10 |

## 2. Key friction points in existing behavior

- **Reliability.** The app crashes and loses the route on Android 12/13 past ~40 stops (BUG-2031, UXR-03); how many drivers this affects is *unknown*. The route is blank when offline (BUG-2050, UXR-06). About 35% of photo uploads fail silently (BUG-2061, UXR-07).
- **Sync.** Reassignments take 8–15 minutes to reach drivers, with no push notification (BUG-2044, UXR-02). Status updates take 20–60 minutes to reach the dispatcher dashboard (BUG-2072, UXR-09).
- **Core workflow.** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055, UXR-01). Start Route and Mark Delivered are buried 2–3 levels deep (BUG-2079, UXR-11). There are menus inside menus and no re-openable help (UXR-08, BUG-2090).
- **Routing quality.** Route optimization ignores closures and access constraints, and local overrides aren't saved, so drivers override routes daily (BUG-2068, UXR-05).
- **Workarounds this behavior produces.** WhatsApp as the real system (UXR-02), paper manifests (5 of 7 drivers, UXR-12), route screenshots (UXR-06), texting dispatch instead of marking delivered (UXR-01), and retaking photos three times (UXR-07).

## 3. Feature ideas ranked by effort vs. impact

| Rank | Idea | Effort | Impact | Evidence |
|---|---|---|---|---|
| — | **Must fix:** large-route crash fix plus local route persistence | Unknown | Critical | BUG-2031, UXR-03 |
| 1 | One-tap Mark Delivered | Low | High | BUG-2055, UXR-01, UXR-12 |
| 2 | Push notification on route change | Low–Med | High | BUG-2044, UXR-02 |
| 3 | Upload confirmation and retry queue for photos | Med | High | BUG-2061, UXR-07 |
| 4 | Findable "Report failed delivery" and re-openable help | Low | Medium | UXR-08, BUG-2090 |
| 5 | Offline-first stop list cache | High | High | BUG-2050, UXR-06 |
| 6 | Real-time driver ↔ dispatch sync | High | High | BUG-2044, BUG-2072, UXR-09 |
| 7 | ⚠ Driver mode: stripped-down home screen with core actions | Med–High | High | BUG-2079, UXR-04, UXR-11 |
| 8 | ⚠ One-screen disruption re-route | High | Medium (*assumed*; the evidence is about propagation, not re-route screen count) | UXR-02 |
| 9 | Saved local route overrides and access notes | Med | Med–High | BUG-2068, UXR-05 |
| 10 | Live traffic and closure data feeds | High | Medium | UXR-05 |
| 11 | GPS arrival-detection tuning | Med | Low | BUG-2085 |
| 12 | ⚠ New admin and reporting features | — | Negative for drivers right now | UXR-11, UXR-12 |

## 4. Monetization paths with tradeoffs

> None of the evidence covers pricing or willingness to pay, so every path here is a *hypothesis*.

- **Protect the enterprise licence.** *Pro:* this is what customers say they bought (UXR-10). *Con:* the buyer isn't the daily user, and renewals depend on adoption the buyer can't force (UXR-10).
- **⚠ Lean per-driver Field tier.** *Pro:* competes head-on with the leaner rival (UXR-04). *Con:* it may cannibalize the enterprise bundle and implies the core product was too heavy.
- **Modular core plus add-ons** (compliance, executive reporting). *Pro:* customers pay for the "5%" they use (UXR-04). *Con:* revenue per account may drop, and packaging gets more complex.
- **⚠ Premium routing intelligence add-on** (traffic, closures, local knowledge). *Pro:* routing is the battleground (UXR-04). *Con:* it charges for something drivers already expect to work (UXR-05).
- **Analytics upsell backed by real field data.** *Pro:* builds on the existing strength (UXR-10). *Con:* only credible once workarounds stop draining data from the system (UXR-01, UXR-02).

## 5. Retention risks and how to address them

| Risk | Evidence | How to address it |
|---|---|---|
| Enterprise churn to a leaner rival | UXR-04 | Close the speed gap on core actions and routing before adding scope |
| Renewal at risk from low driver adoption | UXR-10 | Make field adoption measurable and visible to the buyer |
| Shadow systems become the system of record | UXR-02, UXR-12 | Reliability and sync must at least match a WhatsApp message for speed and certainty |
| Trust lost after route or photo data loss | UXR-03, UXR-07, BUG-2031, BUG-2050, BUG-2061 | Offline-first behavior, local persistence, explicit success confirmation |
| Feature creep keeps burying core actions | UXR-11, BUG-2079 | A feature-removal / home-screen governance rule for the driver surface |
| New drivers fail onboarding | UXR-08 | Simpler driver navigation and re-openable, contextual help |
| Reporting runs on incomplete field data | *Inferred* from UXR-01, UXR-02, UXR-12 | Measure the share of stops completed in-app versus off-platform |

## ⚠ Strategic tensions to debate

1. **Enterprise depth vs. field simplicity.** The scenario requires keeping the depth enterprise customers pay for, but frontline users find only 5% of it useful and can't find that 5% (UXR-04). Who is the primary customer: the buyer (UXR-10) or the daily user?
2. **Sync loop vs. driver core actions.** The [problem hook](./problem-hook-v0.2.md) now targets the broken dispatcher–driver loop (sync, offline and crash resilience). Core-action speed, such as one-tap Mark Delivered, is the top frontline complaint (UXR-01, UXR-12, BUG-2055), but it only sits partly inside that hook. Does the initiative take on both, or sequence them?
3. **Stabilize vs. ship new value.** All 7 drivers in the focus group said speed of core actions matters more than any new feature (UXR-12). Leadership may still expect a visible new capability for the Foundations initiative.
4. **Separate driver app vs. a mode within one product.** A separate app is cleaner for drivers but opens up the cannibalization question in monetization (path 2).
5. **Algorithm vs. driver local knowledge.** Saving driver overrides fixes daily frustration (UXR-05), but it moves authority away from the optimizer and could fragment routing quality.
6. **Replace WhatsApp vs. integrate with it.** Building in-app messaging competes with a habit users already have. Fixing sync may make the side channel unnecessary on its own.
7. **Charge for routing intelligence vs. treat it as table stakes.** Routing is where the rival wins (UXR-04), so pricing a fix as premium risks reinforcing the churn reason.
