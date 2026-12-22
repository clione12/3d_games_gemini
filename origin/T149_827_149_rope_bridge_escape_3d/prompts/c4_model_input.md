# C4: Wind Force and Bridge Swaying

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing **rope bridge Verlet physics, tension calculation, breaking mechanism (600 N threshold), player controls, wooden crate, respawn system, HUD, scene layout, and all previous features**.

This round adds a second bridge affected by lateral wind, causing periodic swaying that challenges crossing timing.

## Add: Second Bridge

**Bridge 2 Location**:
- Connects ending platform (from C1) to new platform 2
- Ending platform (now called platform 1): extends from x = 5 to x = 25 (far edge at x = 25)
- Platform 2 (new): 20×20 u stone platform, near edge at x = 35 (extends from x = 35 to x = 55)
- Bridge 2 anchor points:
  - Anchor A: (25, 10, 0) — fixed (at platform 1's far edge)
  - Anchor B: (35, 10, 0) — fixed (at platform 2's near edge)
- Bridge 2 uses same parameters as bridge 1: 10 particles, 1.0 u rest length, 600 N breaking threshold, 10 iterations

**Level Layout**:
- Player starts at (-8, 0, 0) on starting platform (platform 0, extends x = -25 to x = -5)
- Bridge 1 (anchors -5 to 5): connects platform 0 to platform 1
- Platform 1: extends x = 5 to x = 25 — contains rescue boat at (8, 0, 0) from C1
- Bridge 2 (anchors 25 to 35): connects platform 1 to platform 2
- Platform 2: extends x = 35 to x = 55 — new destination this round
- Victory condition: player x > 33 (reached platform 2)

## Wind Force System

**Bridge 1 (no wind)**:
- Bridge 1 remains in calm conditions (same as C1–C3)
- No wind force applied to bridge 1 particles

**Bridge 2 (lateral wind)**:
- Apply constant wind force to **free particles only** (particles 1–8, NOT anchors 0 and 9)
- Wind direction: +Z axis (perpendicular to bridge length, which is along +X)
- Wind force magnitude: 5 u/s² = 0.5 N per 0.1 kg particle
- **Exact implementation**: each frame, add `windAccel = (0, 0, 5)` to each free particle's acceleration before Verlet integration

**Wind Effect**:
- Bridge 2 sways perpendicular to its length (oscillates in Z direction)
- Sway amplitude: approximately 3 u peak-to-peak at bridge center
- Sway period: approximately 4 seconds (derived from pendulum physics: T ≈ 2π√(L/g) ≈ 2π√(10/10) ≈ 6.3s, damped to ~4s)
- Sway is continuous and periodic (not random gusts)

## Player Interaction with Swaying Bridge

**When player is on bridge 2**:
- Player's Z position must follow the rope: `player.z = (nearest rope particle Z) + 0`
- Player sways with the bridge (lateral motion synchronized with rope)
- **Challenge**: if player walks onto bridge when sway amplitude is large (|z| > 2 u), player may lose balance:
  - Optional mechanic: add slight control difficulty (reduce movement speed by 30% when |bridge_z| > 2)
  - OR: player can simply wait for bridge to sway toward center before crossing

**Visual Feedback**:
- Player model should tilt slightly in direction of bridge sway (lean into the swing)
- Camera should follow player's Z position smoothly to show swaying motion

## Crate on Bridge 2

**Wooden crate behavior**:
- Place second crate at (28, 0.5, 0) on platform 1 (near bridge 2's anchor)
- Crate on bridge 2 also follows rope Z position (sways with bridge)
- Crate + player on same swaying bridge: combined load still applies (can break if >600 N)

## Updated HUD

Add:
- "Bridge 1: Calm | Bridge 2: Windy" — status indicator showing which bridge player is near
- "Wind Speed: 5 u/s²" — shown when player is on or near bridge 2
- Optional: visual arrow indicating wind direction (pointing +Z)

## State Export Update

Add to `window.__arena_state`:
```javascript
{
  // ... existing fields ...
  bridge2Particles: [{x, y, z}, ...], // bridge 2's 10 particle positions
  bridge2Tensions: [T0, T1, ...], // bridge 2 segment tensions
  bridge2SwayAmplitude: number, // current Z displacement of bridge 2 center particle
  windActive: boolean, // true when wind is applied to bridge 2
}
```

## Visual Quality Requirements

- Bridge 1 must remain stationary (Z displacement < 0.1 u) — wind does NOT affect bridge 1
- Bridge 2 must visibly sway with smooth periodic motion (not jittery or erratic)
- When player is on bridge 2, player's lateral (Z) motion must match bridge motion — player cannot float in static air while bridge moves beneath them
- Both bridges must remain independently functional: breaking one does not affect the other

## Timing Strategy

**Conservative approach** (example playthrough):
1. Cross bridge 1 carefully (push crate first, then walk): 35 seconds
2. Wait on platform 2 for bridge 2 to sway toward center (|z| < 1 u): 5 seconds
3. Cross bridge 2 during low-amplitude phase: 15 seconds
4. Total: 55 seconds → **125 seconds remaining → A grade**

**Aggressive approach**:
1. Cross bridge 1 alone (risky, no testing): 15 seconds
2. Cross bridge 2 immediately without waiting for sway: 12 seconds
3. Total: 27 seconds → **153 seconds remaining → S grade**

## Preserve from C1–C3

- Bridge 1 physics: 10 particles, 1.0 u rest length, 600 N threshold, breaking mechanism
- Player: 60 kg, 4 u/s speed, WASD controls, respawn at (-8, 0, 0) when y < -5
- Crate: 100 kg, 150 N push force, E key interaction
- Tension calculation and display (color-coded HUD)
- Camera: smooth follow, no clipping
- 180-second timer

## Technical Constraints

- Output: single `index.html`
- Local three.js: `./assets/_shared/three/build/three.min.js`
- No randomness (wind force is constant, sway is deterministic)
- File protocol compatible
- All UI text in English

## Physics Verification Note

To verify wind is working correctly:
- Bridge 2 center particle (index 5) Z position should oscillate: measure time between two successive peaks → should be ~4 seconds
- Bridge 2 peak Z displacement (max |z|) should be approximately 3 u
- Bridge 1 particles should have Z displacement < 0.1 u at all times (proving wind isolation)
