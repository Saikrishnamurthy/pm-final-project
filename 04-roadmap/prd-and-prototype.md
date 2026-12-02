# Feature name: One-Tap Deliver  It is a single "Delivered" button that lets a driver mark a stop complete with one tap and one hand, replacing the three-tap, three-screen flow (UXR-01, BUG-2055)., Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** A frontline delivery driver

## 1. The Big Picture
- **Vision:** A driver closes a stop with one tap and one hand, so RouteLogic, not a text message, becomes the record of every delivery.
- **Press release:** RouteLogic Velocity today brings One-Tap Deliver to drivers on regional routes. Until now, marking a stop delivered took three taps across three screens, often at a doorstep, one-handed and in the rain. Drivers stopped using the app for it and texted their dispatcher instead (UXR-01, BUG-2055). One-Tap Deliver puts a single Delivered button where the thumb already is, saves the stop immediately and shows a clear confirmation.

Because one tap can be a mistake, every completion comes with a short undo window. Dispatchers get the status from RouteLogic rather than a text, and enterprise admin and reporting features stay exactly as they are.
- **Success metric:** Primary success metric: the share of delivered stops marked complete in the app by drivers, instead of by text or phone.  The CS lead needs to measure the baseline at the 3 pilot accounts before release, because the research doesn't include one.
- **Guardrail:** Guardrail metric: weekly usage of admin and reporting features by enterprise accounts must not drop.  Second guardrail: the share of stops marked delivered by mistake must not rise above the pre-pilot baseline. This checks that one-tap speed doesn't cost accuracy.

## 2. The Details
### User stories
- As a driver at a doorstep, I want to mark a stop delivered with one tap, so that I don't need to text my dispatcher.
- As a driver who tapped by mistake, I want to undo a completion right away, so that the record stays correct.
- As a driver, I want a clear confirmation that the stop saved, so that I don't retry or text to be sure.
### Screens to build
- My Route (entry point): Route header with stop count, list of stops with status chips (Pending, Delivered), current stop highlighted, "Open stop" button.
- Active Stop (feature core): Stop address and package note, large full-width Delivered button in the bottom thumb zone, secondary "Back" link.
- Stop Complete (confirmation): Check icon, "Stop delivered" with stop name and time, 8-second Undo button with countdown, "Back to route" button.
### Functional requirements
- The Delivered button is full width, at least 56 px tall and placed in the bottom third of the Active Stop screen.
- One tap on Delivered completes the stop, with no confirmation dialog before completion.
- On tap, the stop's status changes to Delivered and a timestamp is stored in state within 300 ms.
- The Stop Complete screen appears in the same interaction as the tap and shows the stop name and time.
- An Undo button with a visible 8-second countdown is shown on the Stop Complete screen.
- Tapping Undo within 8 seconds restores the stop to Pending and returns to Active Stop.
- Repeated taps on Delivered within the same completion count as one completion.
### Smart behaviors (Situation → Outcome)
- Driver taps Delivered once → Stop marked Delivered, Stop Complete screen with Undo.
- Driver taps Delivered twice quickly → One completion; second tap ignored.
- Driver taps Undo within 8 seconds → Stop returns to Pending, driver lands on Active Stop.
- Undo window ends without a tap → Undo disappears and the completion locks.
- Driver completes the last stop → Confirmation reads "Route complete"; no next stop shown.
- Driver returns to My Route after completing → Stop shows Delivered; the next Pending stop is highlighted.
### Technical constraints
- No external APIs and no real backend
- No login or authentication
- useState only: no persistence and no database
- Static sample data for stops, with dispatcher sync simulated and labeled as such
- Mobile viewport only (390 x 844)

## 3. The Logistics
### Features out
- Navigation redesign and role-based mode (on Next in the roadmap)
- Route optimization changes (BUG-2068)
- Driver alert notifications (separate item)
- Dispatcher dashboard sync overhaul (BUG-2072)
- Full offline route cache (BUG-2050)
- Automatic arrival-based completion (GPS drift, BUG-2085)
- Any change to admin or reporting features
### Edge cases & safety guard
- Accidental tap: the 8-second Undo reverses it.
- Tap after the undo window: the completion stays locked, and correcting it is out of scope for the prototype.
- Double tap: it is debounced into one completion.
- No signal (real product): a local queue is a Should Have and isn't built in the prototype.
- Driver leaves the confirmation early: the PRD doesn't say whether Undo keeps running, so decide this before you build.
- What it must NEVER do
- Show real addresses, names or customer data. Use clearly labeled sample data only.
- Imply a live dispatcher update. Anywhere it suggests sync, it must say "simulated".
- Complete a stop without a driver tap, or complete more than one stop from a single tap.
- Remove or hide the Undo before its window ends.
### Decision log
- Undo promoted from Should to Must. A one-tap button raises the risk of accidental completion, and mistaken completions are a guardrail metric. Without undo, the feature could lift the primary metric while breaking the guardrail.
- Auto-advance to the next stop demoted from Must to Should. A driver can complete a stop without it, so it fails the test that every Must addresses the moment of misery. Keeping it out also protects a first sprint for 2 engineers.
### Evals
- Targets are proposals, to confirm against the CS lead's baseline.
- Accuracy: 100% of test completions record the correct stop with one timestamp, with no wrong-stop or duplicate completions.
- Time-on-task: test users complete a stop within 3 seconds of opening Active Stop, using 1 tap on 1 screen (down from 3 taps on 3 screens).
- Safety: 100% of accidental completions in testing are reversible through Undo within 8 seconds, and the mistaken-completion rate in the pilot does not exceed the pre-pilot baseline.

## MoSCoW scope
- **Must:** One-tap Delivered button on the active stop screen, reachable with one thumb; Status sent to the server on tap; Instant on-screen confirmation that the stop saved; Short undo window (about 8 seconds) after completion
- **Should:** Auto-advance to the next stop after completion; Local queue when there is no signal, synced when the connection returns; Optional photo after completion that never blocks it; Event tracking for in-app completions
- **Could:** Swipe-to-complete or hands-free completion; Pinned home screen with Start Route and Delivered; Haptic or audio confirmation; One-tap failed delivery with a reason
- **Won't (now):** Navigation redesign and role-based mode; Route optimization changes; Driver alert notifications; Dispatcher dashboard sync overhaul; Full offline route cache; Automatic arrival-based completion; Changes to admin or reporting features

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
