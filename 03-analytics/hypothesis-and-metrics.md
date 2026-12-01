# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Dispatcher or fleet coordinator handling real-time operations
- **Goal , what this user is ultimately trying to achieve:** Assign, reroute and track deliveries quickly with minimal clicks
- **Friction / moment of misery , the specific pain blocking their goal:** Admin-heavy, cluttered UI slows time-sensitive decisions
- **Current workaround , the external tool or manual process they rely on (M2):** Spreadsheets, phone calls, messaging apps, a leaner competitor tool
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic's feature sprawl has made it an administrative burden for daily users, putting its largest account and its core usage at risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** RouteLogic Velocity strips legacy noise so coordinators run the fastest, simplest workflow while enterprise features stay out of the way.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Partly. Coordinators concentrate on three core features (Dispatch Board 91%, Route Optimizer 85%, Compliance 77%). Everything else is at or below 42%, and the headline AI ETAs sit at 23%. That fits "feature sprawl they don't use." But low adoption alone doesn't prove burden. Unused features may just be irrelevant to their role.

Scheduling at 42%: does it match my M2 misery? It adds nuance rather than confirming. It's the only non-core feature with meaningful coordinator use, and it's well below managers (79%).
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Largely yes, and it sharpens it. The workflow collapses after route assignment: 71% reach it, 48% log compliance, 31% complete handoff, 18% file the report. The steps people skip are the administrative ones, which is where a coordinator would fall back on a spreadsheet, a call or a message. That is consistent with the M2 workaround of doing the "real" work in RouteLogic and the paperwork elsewhere.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Cell: Coordinators × Compliance (2.2, Weak). Coordinators rate Core Dispatch at 4.1, so the pain is the mandatory admin layer, not the core. It also matches the biggest workflow leak: compliance logging takes 14.6 min vs a 3.0 benchmark, and only 48% complete it.

NPS and urgency: Coordinator NPS fell from +18 to -12, a 30-point collapse. Daily time lost rose from ~9 to 31 min, and 4 of 5 accounts now cite complexity as a churn reason (vs 1 of 8). That confirms the Problem Hook is a live retention risk, not a UX nuisance, especially with the largest account trialing a leaner competitor.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Coordinators say compliance logging, shift handoff and daily reporting feel like "administrative burden that slows their most time-sensitive work," so they do the real-time dispatching in RouteLogic and push the paperwork into spreadsheets, calls and messages.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Coordinators take 14.6 min to log compliance checks vs a 3.0 min benchmark (nearly 5x), and only 48% complete that step, down from 71% at route assignment. Coordinator CSAT for Compliance is 2.2/5, and coordinator NPS fell from +18 to -12.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Persona: Fleet Coordinator at a regional delivery operation.

Goal: Assign, reroute and hand off deliveries quickly and keep the fleet moving in real time.

Confirmed friction: The mandatory admin chain after route assignment. Compliance logging takes 14.6 min vs a 3.0 benchmark, and completion falls from 71% to 48% to 31% (handoff) to 18% (report). Core Dispatch is rated 4.1, but Compliance is 2.2, so the pain is the admin layer, not the core product.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Fleet coordinators lose about 31 minutes a day because RouteLogic's compliance, handoff and reporting steps are so slow and cluttered that they skip them or move them to manual workarounds.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Expected behavior change: Coordinators complete the full daily workflow (compliance, handoff, report) inside RouteLogic instead of dropping to spreadsheets and calls. Completion rises from 31% at handoff toward the benchmark, and time on compliance falls from 14.6 min toward 3 min.

Business mapping:

Retention: Faster, simpler daily work lifts coordinator NPS back from -12, which reduces the complexity-driven churn risk (4 of 5 accounts cite it).
Churn: Keeping the largest enterprise account off the leaner competitor protects its renewal.
Revenue: Retained accounts keep their contract revenue, and a simplified core strengthens the case for expansion, since managers keep the full admin features.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Primary success metric: Coordinator daily workflow completion rate, meaning the share of coordinators who finish the full chain (route assignment through compliance, handoff and report) inside RouteLogic.

Baseline to target: Handoff completion is 31% today and report filing is 18%. Track movement toward the benchmark.

Supporting signal: Compliance logging time falling from 14.6 min toward the 3.0 min benchmark.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Guardrail metric: Manager satisfaction and usage of the Financial Reporting Suite and compliance features (Reporting CSAT 4.5, Compliance CSAT 3.9; Reporting adoption 86% among managers).

Why: Simplifying the frontline workflow must not strip or degrade the enterprise capabilities that managers rely on and that justify the contract.

Secondary guardrail: Coordinator Core Dispatch CSAT (4.1) and Live Dispatch Board adoption (91%), so the strongest part of the product isn't harmed.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Decision window: 6 weeks of pilot data with a cohort of coordinators (about 2 full shift cycles per week, enough to see weekly workflow patterns). These numbers are my proposal, so adjust them to your pilot size.

Minimum threshold to scale:

Handoff completion rises from 31% to at least 50%.
Compliance logging time falls from 14.6 min to 8 min or less (roughly halfway to the 3.0 benchmark).
Guardrails hold: manager Reporting and Compliance CSAT stay at or above 4.5 and 3.9, and Core Dispatch CSAT stays at 4.1 or above.

Pivot: If time drops but completion doesn't move, the friction is elsewhere (likely handoff or reporting), so refocus there.

Kill: If neither metric improves meaningfully after 6 weeks, or a guardrail drops, stop and rethink the approach.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on M2 research showing coordinators skip or move compliance, handoff and reporting work outside RouteLogic, and on data showing compliance logging takes 14.6 min vs a 3.0 min benchmark (Compliance CSAT 2.2, coordinator NPS down from +18 to -12), I believe that simplifying the post-assignment admin workflow for fleet coordinators will result in coordinators completing their full daily workflow inside RouteLogic, as measured by a 19-point increase (31% to 50%) in shift handoff completion. It will protect manager Reporting CSAT (4.5), manager Compliance CSAT (3.9) and coordinator Core Dispatch CSAT (4.1), and will make a go/no-go decision after 6 weeks of pilot data.

The 50% target and 6-week window are my proposals, so change them if your pilot differs.
