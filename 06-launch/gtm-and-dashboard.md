# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | _(not filled in)_ |
| Goal | Engagement |
| Launch tier | L, Multi-channel |

## Goal & Audience
- **Goal:** Engagement, One-Tap Deliver is for drivers at accounts that already have RouteLogic, so there's nothing to acquire. The problem is that drivers have stopped using the app for the one action they repeat all day and text their dispatcher instead (UXR-01, BUG-2055). Deepening adoption means moving that behavior back into the app, which is exactly what your primary metric measures: the share of stops marked complete in-app. It also matters now because falling usage is what puts the largest account's renewal at risk (UXR-10), and an acquisition goal wouldn't address that.
- **Target audience:** Frontline delivery drivers on regional routes at the 3 pilot accounts, often one-handed at a doorstep.

Primary segment: Drivers who now text their dispatcher to report deliveries instead of using the app (UXR-01).
Secondary audience: The dispatchers who receive those texts, and the ops and regional managers who decide renewals (UXR-02, UXR-04, UXR-10). Drivers use the feature, but managers see the result.

## Launch Tier
- **L, Multi-channel**, Reach: The pilot covers drivers at 3 accounts. The scenario says 95% of customers rely on RouteLogic daily, so the same behavior, texting instead of tapping, is likely to be common beyond the pilot. This is an inference, and the pilot baseline will show how widespread it is.
Revenue impact: The revenue at stake is renewal, not new sales. The regional manager says driver experience is dragging down adoption and putting renewal at risk (UXR-10), and the largest account is trialing a leaner competitor (UXR-04). I have no account values, so add the pilot accounts' annual contract value if you can get it. Without that figure, argue from "largest enterprise account" alone and don't state a number.
What silence would risk: If drivers aren't told about the change, they keep texting out of habit, the metric doesn't move, and the competitor trial continues to look like a faster tool. A launch with no announcement also gives the CS lead no basis to show the account that the problem was fixed.

## Channels
1. **Owned: In-house App**
2. **Owned: In-house App**
3. **Owned: In-house App**

## Enablement & Assets
Assets to build

In-app announcement and a one-time highlight on the Delivered button.
One-page quick guide for drivers (screenshot of the button and the Undo step).
Dispatcher note: "mark it in the app" instead of replying to texts.
CS briefing deck, 3 to 5 slides, with the before/after tap count.
Support FAQ.
Baseline and weekly pilot report template for the metric and both guardrails.

## Ownership, Budget & Timeline
- **Ownership & budget:** Owners

Baseline of in-app completion at the 3 accounts, CS briefings, dispatcher talk track: CS lead [name]
In-app announcement and Delivered button highlight: Engineer 1 [name]
Driver quick guide and CS deck design: Designer [name]
Support FAQ, pilot metric and guardrail report, renewal story: PM [your name]

I moved the FAQ to you so the CS lead isn't overloaded.

Extra cost: None. Every channel is owned or earned and the assets come from the existing team, so write "no paid spend; internal time only."

Asset gaps:

No named account manager for the renewal story.
No localization budget if drivers at any pilot account don't work in English. I don't know whether that applies.
- **Timeline:** Phase 1: Beta (pilot, weeks 1-4)

Before release: CS lead measures the in-app completion baseline at the 3 accounts, and CS briefs dispatchers and managers.
Release: One-Tap Deliver goes live to the pilot drivers, with the in-app announcement and the quick guide.
Weekly: PM reports the primary metric and both guardrails, and CS collects accidental-tap feedback.

Phase 2: Launch moment (week 5)

Decision: Pilot read-out, then go or no-go for wider release based on the metric and guardrails.
If go: Roll out to the GA release (weeks 5-8 on your roadmap), with the renewal story shared with the at-risk account and the Support FAQ live.

Phase 3: Post-launch (weeks 6-8 and beyond)

Track: The primary metric and guardrails continue weekly, and mistaken-completion reports are reviewed.
Follow up: Collect driver and dispatcher feedback, then use it to decide on the "Next" items (offline cache, auto-advance).
Close the loop: Show the account the before-and-after completion rate.

The dates assume your pilot starts the week the feature ships. Adjust them if the start date moves.

## Success Metrics
- **Metrics:** Your goal is deepening adoption, so these metrics measure behavior inside the app, not reach or sign-ups.

In-app completion rate (primary): the share of delivered stops marked complete in the app instead of by text or phone. Compare against the baseline the CS lead measures before release.
Active driver adoption: the share of pilot drivers who complete at least one stop with One-Tap Deliver each week. It shows whether the habit is spreading beyond a few drivers.
Mistaken-completion rate (guardrail): the share of stops marked delivered by mistake, using Undo use and later corrections as a signal. It must not rise above the pre-pilot baseline.

Enterprise admin and reporting usage is your other guardrail. Report it alongside these, but it doesn't measure whether adoption deepened.
- **Bad signal to watch for:** Bad signal to watch for: the in-app completion rate rises while the mistaken-completion rate rises with it, for example a jump in Undo use or in stops reopened after the window.  That pattern means the one-tap button is boosting the metric by capturing accidental taps, not by recovering the texting habit. A clean rise in completions on its own can hide it, so always read the two numbers together.  Related warning: the in-app rate stays flat while dispatchers keep receiving texts. That means the habit hasn't moved, and the fix is more enablement, not a different feature.
- **Likely post-launch decision:** Most likely post-launch decision: Expand One-Tap Deliver beyond the 3 pilot accounts to the GA release, if the in-app completion rate rose against the baseline and the mistaken-completion rate and admin usage held.  The decision that would change it: If the metric rose but mistaken completions also rose, iterate before expanding, for example by lengthening the Undo window or adding a safeguard on the button.  What the pilot read-out would also inform: whether to promote auto-advance or the offline cache from "Next", depending on what drivers and dispatchers report.
