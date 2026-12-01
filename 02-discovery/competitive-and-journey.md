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


<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RouteLogic Velocity: driver future-state journey</title>
<style>
  :root { --bg:#ffffff; --card:#f7f6fb; --ink:#1f1d2b; --muted:#5b5870; --line:#cfcbe6; --accent:#534AB7; --accent-soft:#eeedfe; --pain:#993C1D; --pain-soft:#faece7; }
  @media (prefers-color-scheme: dark) {
    :root { --bg:#16151d; --card:#1f1e29; --ink:#ecebf5; --muted:#a8a5bd; --line:#3a3852; --accent:#afa9ec; --accent-soft:#2a2750; --pain:#f0997b; --pain-soft:#3a2219; }
  }
  * { box-sizing: border-box; }
  body { margin:0; padding:32px 28px 40px; background:var(--bg); color:var(--ink); font:15px/1.5 system-ui, -apple-system, "Segoe UI", sans-serif; }
  .wrap { max-width:1180px; margin:0 auto; }
  h1 { font-size:24px; font-weight:600; margin:0 0 4px; }
  .sub { color:var(--muted); margin:0 0 20px; }
  .brief { display:grid; grid-template-columns:repeat(auto-fit, minmax(260px, 1fr)); gap:12px; margin-bottom:32px; }
  .brief div { background:var(--card); border:1px solid var(--line); border-radius:10px; padding:12px 14px; font-size:13.5px; }
  .brief b { display:block; font-size:11px; letter-spacing:.06em; text-transform:uppercase; color:var(--accent); margin-bottom:2px; font-weight:600; }
  ol.timeline { list-style:none; margin:0; padding:0; display:grid; grid-template-columns:repeat(4, 1fr); gap:16px; position:relative; counter-reset:stage; }
  ol.timeline::before { content:""; position:absolute; top:19px; left:6%; right:6%; height:2px; background:var(--line); }
  ol.timeline li { position:relative; counter-increment:stage; padding-top:0; }
  .dot { position:relative; z-index:1; width:40px; height:40px; margin:0 auto 12px; border-radius:50%; background:var(--accent); color:#fff; display:flex; align-items:center; justify-content:center; font-weight:600; font-size:17px; border:4px solid var(--bg); box-sizing:content-box; }
  @media (prefers-color-scheme: dark) { .dot { color:#16151d; } }
  .card { background:var(--card); border:1px solid var(--line); border-radius:12px; padding:14px 14px 12px; height:calc(100% - 56px); }
  .card h2 { font-size:16px; font-weight:600; margin:0 0 10px; text-align:center; }
  .label { font-size:11px; letter-spacing:.06em; text-transform:uppercase; color:var(--muted); font-weight:600; margin:10px 0 3px; }
  .card ul { margin:0; padding-left:16px; font-size:13.5px; }
  .card ul li { margin-bottom:4px; }
  .card p { margin:0; font-size:13.5px; }
  .pain { background:var(--pain-soft); border-radius:8px; padding:8px 10px; margin-top:12px; }
  .pain .label { color:var(--pain); margin-top:0; }
  .adv { margin-top:32px; }
  .adv h2 { font-size:17px; font-weight:600; margin:0 0 10px; }
  .adv ol { margin:0; padding:0; list-style:none; display:grid; grid-template-columns:repeat(auto-fit, minmax(260px, 1fr)); gap:12px; counter-reset:adv; }
  .adv li { counter-increment:adv; background:var(--accent-soft); border-radius:10px; padding:12px 14px 12px 44px; position:relative; font-size:14px; }
  .adv li::before { content:counter(adv); position:absolute; left:12px; top:11px; width:22px; height:22px; border-radius:50%; background:var(--accent); color:#fff; font-size:12px; font-weight:600; display:flex; align-items:center; justify-content:center; }
  @media (prefers-color-scheme: dark) { .adv li::before { color:#16151d; } }
  .foot { margin-top:20px; font-size:12px; color:var(--muted); }
  @media (max-width: 900px) {
    ol.timeline { grid-template-columns:1fr; }
    ol.timeline::before { display:none; }
    .dot { margin:0 0 10px; }
    .card { height:auto; }
  }
  @media print {
    body { padding:12px; font-size:12px; }
    @page { size: A4 landscape; margin: 10mm; }
  }
</style>
</head>
<body>
<div class="wrap">
  <h1>RouteLogic Velocity: future-state driver journey</h1>
  <p class="sub">One delivery stop, from route start to the next stop, with the core workflow restored.</p>

  <div class="brief">
    <div><b>Persona</b>Frontline delivery driver on regional routes, often one-handed at a doorstep.</div>
    <div><b>Goal</b>Complete each stop and start the next quickly, without the app slowing them down or losing the route.</div>
    <div><b>Strategy</b>Strip legacy noise so the core workflow is the fastest tool for everyday work, with enterprise depth kept out of the way.</div>
  </div>

  <ol class="timeline">
    <li>
      <div class="dot">1</div>
      <div class="card">
        <h2>Start the route</h2>
        <div class="label">User action</div>
        <ul>
          <li>Taps Start Route on the home screen → route opens immediately.</li>
        </ul>
        <div class="label">Internal state</div>
        <p>Confident: the app is ready and out of the way.</p>
        <div class="pain">
          <div class="label">Pain point addressed</div>
          <p>Start Route buried under unused features (UXR-11, BUG-2079).</p>
        </div>
      </div>
    </li>
    <li>
      <div class="dot">2</div>
      <div class="card">
        <h2>Drive to the stop</h2>
        <div class="label">User action</div>
        <ul>
          <li>Glances at the next-stop view → no menu digging while driving.</li>
          <li>Route stays on screen without signal → no paper backup needed.</li>
        </ul>
        <div class="label">Internal state</div>
        <p>Calm and focused: trusts the route will not vanish.</p>
        <div class="pain">
          <div class="label">Pain point addressed</div>
          <p>Blank route offline; paper manifests and screenshots (BUG-2050, UXR-06, UXR-12).</p>
        </div>
      </div>
    </li>
    <li>
      <div class="dot">3</div>
      <div class="card">
        <h2>Complete the stop</h2>
        <div class="label">User action</div>
        <ul>
          <li>Taps one Delivered button with one hand → stop closes instantly.</li>
          <li>Dispatcher board updates automatically → no text message needed.</li>
        </ul>
        <div class="label">Internal state</div>
        <p>Relieved: one hand, one tap, job closed.</p>
        <div class="pain">
          <div class="label">Pain point addressed</div>
          <p>Three taps across three screens; driver texts instead (UXR-01, BUG-2055).</p>
        </div>
      </div>
    </li>
    <li>
      <div class="dot">4</div>
      <div class="card">
        <h2>Roll on, stay in sync</h2>
        <div class="label">User action</div>
        <ul>
          <li>Next stop appears automatically → no screenshots or paper list.</li>
          <li>Reroutes arrive as alerts → no wrong turns on stale routes.</li>
        </ul>
        <div class="label">Internal state</div>
        <p>In flow: the app is the single source of truth.</p>
        <div class="pain">
          <div class="label">Pain point addressed</div>
          <p>Reroutes take 8-15 minutes; WhatsApp becomes the real system (UXR-02, BUG-2044).</p>
        </div>
      </div>
    </li>
  </ol>

  <section class="adv">
    <h2>Competitive advantages over the manual workaround</h2>
    <ol>
      <li>Faster than texting → one tap replaces typing a message one-handed.</li>
      <li>One source of truth → dispatchers stop reconciling texts, WhatsApp and the board.</li>
      <li>Works without signal → offline route replaces paper and screenshots.</li>
    </ol>
  </section>

  <p class="foot">Future-state steps are proposed design concepts, not research findings. Evidence tags refer to the sample user research notes and bug reports.</p>
</div>
</body>
</html>
