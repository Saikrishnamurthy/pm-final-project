# RouteLogic Velocity: Future-State Driver Journey

**Persona:** Frontline delivery driver on regional routes, often one-handed at a doorstep.
**Goal:** Complete each stop and start the next quickly, without the app slowing them down or losing the route.
**Strategy:** Strip legacy noise so the core workflow is the fastest tool for everyday work, with enterprise depth kept out of the way.

## Timeline

```
 (1) Start the route  -->  (2) Drive to the stop  -->  (3) Complete the stop  -->  (4) Roll on, stay in sync
```

## Stages

### 1. Start the route
- **User action:**
  - Taps Start Route on the home screen → route opens immediately.
- **Internal state:** Confident: the app is ready and out of the way.
- **Pain point addressed:** Start Route buried under unused features (UXR-11, BUG-2079).

### 2. Drive to the stop
- **User action:**
  - Glances at the next-stop view → no menu digging while driving.
  - Route stays on screen without signal → no paper backup needed.
- **Internal state:** Calm and focused: trusts the route will not vanish.
- **Pain point addressed:** Blank route offline; paper manifests and screenshots (BUG-2050, UXR-06, UXR-12).

### 3. Complete the stop
- **User action:**
  - Taps one Delivered button with one hand → stop closes instantly.
  - Dispatcher board updates automatically → no text message needed.
- **Internal state:** Relieved: one hand, one tap, job closed.
- **Pain point addressed:** Three taps across three screens; driver texts instead (UXR-01, BUG-2055).

### 4. Roll on, stay in sync
- **User action:**
  - Next stop appears automatically → no screenshots or paper list.
  - Reroutes arrive as alerts → no wrong turns on stale routes.
- **Internal state:** In flow: the app is the single source of truth.
- **Pain point addressed:** Reroutes take 8-15 minutes; WhatsApp becomes the real system (UXR-02, BUG-2044).

## Competitive advantages over the manual workaround
1. Faster than texting → one tap replaces typing a message one-handed.
2. One source of truth → dispatchers stop reconciling texts, WhatsApp and the board.
3. Works without signal → offline route replaces paper and screenshots.

---
*Future-state steps are proposed design concepts, not research findings. Evidence tags refer to the sample user research notes and bug reports.*
