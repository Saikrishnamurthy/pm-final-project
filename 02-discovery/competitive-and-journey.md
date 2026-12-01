# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A frontline delivery driver completing stops on regional routes, often one-handed at a doorstep.
- **Goal, what is this user ultimately trying to achieve?:** To complete each stop and start the next one quickly, without the app slowing them down or losing their route.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Marking a stop delivered takes three taps across three screens, with "Start Route" buried under features they never use, so they text their dispatcher instead (UXR-01, UXR-11, BUG-2055).
- **External tools, the outside platforms or tools the user is forced to use:** Text messages to the dispatcher: The driver reports a delivery by text instead of tapping through three screens (UXR-01).
WhatsApp group: The dispatcher says the team keeps one as "the real system" (UXR-02). That quote is from a dispatcher, so I'm assuming drivers use the group too.
Paper manifest: Five of seven drivers in the focus group carry one in case the app dies (UXR-12).
Morning route screenshots: A rural driver screenshots the route every day because the stop list won't load offline (UXR-06).
Phone calls to the office: After a crash, a driver had the stops read out to them, which cost about twenty minutes (UXR-03).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Skip the app at the doorstep.
2. Text the dispatcher. They message "stop done" instead (UXR-01). This is the core hack, and the report now lives outside RouteLogic.
Find the next stop from a backup. The driver opens a screenshot taken that morning or the paper manifest, because the app may be buried, offline or crashed (UXR-06, UXR-12).
Reach for the phone when the route breaks. If the app crashes or a reassignment doesn't show up, they call or message the office to get the stops (UXR-03, UXR-02). The reassignment case is inferred from the dispatcher's quote.
Wait for the dispatcher to update the board by hand. The dispatcher has to reconcile texts with a dashboard that already lags 20-60 minutes (UXR-09, BUG-2072). The notes don't describe this step directly.
- **Core frustration, the exact moment the process feels most “broken”:** The moment a driver finishes a delivery at the doorstep, one-handed and often in the rain, and the app demands three taps across three screens to mark it done, so they text the dispatcher instead.
- **The evidence, a specific quote or behavior from the research that proves this:** it happens on every stop, and it's where the driver stops using RouteLogic as the system of record (UXR-01, BUG-2055).
Backing behavior: BUG-2055 (High) confirms "Mark delivered" takes 3 taps across 3 screens with no single-tap option. It is logged as the top frontline complaint driving off-platform workarounds.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** _(not filled in)_


  </section>

  <p class="foot">Future-state steps are proposed design concepts, not research findings. Evidence tags refer to the sample user research notes and bug reports.</p>
</div>
</body>
</html>
