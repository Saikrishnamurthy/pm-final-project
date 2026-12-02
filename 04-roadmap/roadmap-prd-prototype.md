# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A real-time fleet dispatcher who reassigns routes and tracks drivers live.
- **Primary metric:** Primary metric (leading indicator): the share of delivered stops marked complete in the app by drivers, instead of by text or phone.  Why it fits: It measures the exact workaround in your friction, where drivers text because three taps is too slow. It moves quickly after a release, and it ties to the business risk, because a product that records the work is one that gets renewed. Why "leading": Renewal and churn take months to show up, while this shifts within weeks. Gap to fill: The research gives no baseline for it, so you need to measure how many stops are marked in-app today.  Alternative: the median time to mark a stop delivered. It's easier to measure, but it doesn't show whether drivers have stopped texting.  Guardrail to pair with it (Module 3): keep enterprise admin feature usage stable, so simplifying doesn't hurt the buyers.
- **Moment of misery:** A driver finishes a delivery at the doorstep, one-handed and often in the rain, and the app demands three taps across three screens to mark it done, so they text the dispatcher instead (UXR-01, BUG-2055).
- **Guardrail:** Guardrail metric (M3): weekly usage of admin and reporting features by enterprise accounts must not drop.  Why: Simplifying for drivers must not weaken the depth that enterprise buyers pay for (UXR-10). Second guardrail to consider: the share of stops marked delivered by mistake. A one-tap button makes accidental taps more likely, so this checks that speed doesn't cost accuracy

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 2 | Quick Win | Cut | Not in the research, and it doesn't move in-app stop completion. |
| B2 Smart Daily Report Auto-Fill | 1 | 3 | Time Sinker | Cut | Reporting convenience for admins, away from the core friction. |
| B3 Shift Handoff Wizard | 4 | 3 | Major Project | Next | Not in the research, and it doesn't move in-app stop completion. |
| B4 Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | Cut | Two-tap speed is the right idea, but it's for coordinators, not the driver's delivery ste |
| B5 Step Progress Indicator | 4 | 3 | Major Project | Next | Cheap, but it doesn't touch the three-tap friction. |
| B6 Driver Alert Notifications | 4 | 2 | Quick Win | Now | Reroute alerts address stale routes (UXR-02, BUG-2044), which support in-app use, but they don't directly raise stop completion. |
| B7 Contextual AI ETA Display | 2 | 3 | Time Sinker | Cut | New AI feature with 11% adoption; the focus group ranked speed above new features (UXR-12). |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | A classic Sales/exec request that adds more of what's cluttering the product. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | Enterprise depth with no driver impact. Keep it available, don't build it now. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later | Onboarding pain exists (UXR-08), but for drivers, not coordinators. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B6 Driver Alert Notifications**, Reroute alerts address stale routes (UXR-02, BUG-2044), which support in-app use, but they don't directly raise stop completion.

### NEXT, GA Release (weeks 5-8)
- **B3 Shift Handoff Wizard**, Not in the research, and it doesn't move in-app stop completion.
- **B5 Step Progress Indicator**, Cheap, but it doesn't touch the three-tap friction.

### LATER, backlog
- **B9 Compliance Audit Trail Export**, Enterprise depth with no driver impact. Keep it available, don't build it now.
- **B10 In-App Coordinator Training**, Onboarding pain exists (UXR-08), but for drivers, not coordinators.

### ✂ Cut List
- **B1 One-Click Compliance Checklist**, Not in the research, and it doesn't move in-app stop completion.
- **B2 Smart Daily Report Auto-Fill**, Reporting convenience for admins, away from the core friction.
- **B4 Mobile-First Coordinator Dashboard**, Two-tap speed is the right idea, but it's for coordinators, not the driver's delivery ste
- **B7 Contextual AI ETA Display**, New AI feature with 11% adoption; the focus group ranked speed above new features (UXR-12).
- **B8 Fleet Analytics Manager View**, A classic Sales/exec request that adds more of what's cluttering the product.
