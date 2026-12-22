# C1: Single Rope Bridge with Verlet Physics

Create a polished 3D escape game called **Rope Bridge Escape 3D** using Three.js. The player must flee an erupting volcanic island by crossing a rope bridge to reach a rescue boat. This round establishes the core rope physics using Verlet integration.

## Scene Setup

**Volcanic Island Theme**:
- Starting platform: 20×20 u stone platform, far edge at x = -5 (platform extends from x = -25 to x = -5)
- Ending platform: 20×20 u stone platform, near edge at x = 5 (platform extends from x = 5 to x = 25)
- Chasm between platforms: 10 u wide (from x = -5 to x = 5), visible lava glow from below (y = -20)
- Player starting position: (-8, 0, 0) — on the starting platform
- Rescue boat: docked at (8, 0, 0) — on the ending platform
- Background: volcanic mountain silhouette, dark sky with ash particles (decorative, not affecting physics)
- Environmental objects: 2–3 warning signs, scattered rocks, a wooden supply crate on starting platform at (-6, 0.5, 0) — just west of the bridge anchor, directly in the player's path toward the bridge

The exact colors and geometry details are up to you, but maintain a cohesive, dramatic art direction appropriate for an urgent escape scenario.

## Rope Bridge Physics (Verlet Integration)

Implement a single rope bridge connecting the two platforms using **Verlet integration**:

**Bridge Parameters** (write these exact values into code):
- Particle count: 10
- Particle mass: 0.1 kg each
- Rest length per segment: 1.0 u (total bridge length 9 u when relaxed)
- Gravity: 10 u/s² downward (-Y direction)
- Constraint iterations per frame: 10
- Damping: 0.98 (velocity *= 0.98 each frame)
- Tension calculation (use exactly this formula, no substitutions):
  ```
  T_i = directLoad_i × 10 u/s²

  directLoad_i = 0.1 kg                                        (the segment's own mass)
               + (player standing on particle i   ? 30 kg : 0)  (half the player's 60 kg)
               + (player standing on particle i+1 ? 30 kg : 0)
  ```
  Display the maximum tension across all segments in the HUD. No breaking is enforced this round.

**Fixed Anchor Points**:
- Point A (starting side): (-5, 10, 0) — fixed, never moves
- Point B (ending side): (5, 10, 0) — fixed, never moves
- All intermediate particles (indices 1–8) are free to move under physics

**Verlet Algorithm Requirements**:
1. Each frame: apply gravity to free particles
2. Update positions using Verlet integration: `newPos = pos + (pos - oldPos) * damping + acceleration * dt²`
3. Enforce distance constraints for 10 iterations: for each segment, adjust both particles to maintain rest length 1.0 u
4. Fixed particles (0 and 9) must never move from anchor points

**Visual Representation**:
- Render the rope as a continuous cylindrical mesh (radius 0.05 u) connecting all particles
- Update the mesh geometry every frame based on particle positions
- Use a rope texture (braided or twisted appearance)
- The rope must visibly sag under its own weight when no load is applied

## Player Character

**Appearance**:
- Recognizable humanoid: head, torso, arms, legs (never a plain box)
- Scale: approximately 1.8 u tall, 0.6 u wide
- Color: high-visibility jacket (bright yellow or orange) for contrast against dark environment

**Controls**:
- W: move forward (relative to facing direction) at 4 u/s
- S: move backward at 4 u/s
- A: rotate left at 90°/s
- D: rotate right at 90°/s

**Physics Properties**:
- Mass: 60 kg
- Collision radius: 0.4 u (cylinder approximation)

**Rope Interaction** (critical for physics correctness):
- Detect when player is on the bridge: horizontal distance from bridge centerline < 0.5 u AND y position within 2 u of nearest rope particle
- When on bridge: apply player's weight (60 kg × 10 u/s² = 600 N downward) distributed to the 2 nearest rope particles
- Player's Y position must be constrained to follow the rope: set player.y = (nearest rope particle Y) + 0.5 u (standing height)
- Player cannot walk through the rope or float above/below it — visual position and physics position must agree

**Starting Position**: (-8, 0, 0) on the starting platform, facing +X direction

## Camera

The camera must provide clear view of the bridge and player while maintaining spatial awareness:

- Follow the player smoothly (lerp factor 0.1)
- Position: 8 u behind player, 5 u above player, always facing toward player's forward direction
- Keep the bridge and both platforms visible when player is on bridge
- Must not suddenly flip, shake, clip through scenery, or enter the player model
- Must not clip through the ground or rope bridge

## HUD and Game State

Display in a fixed overlay (top-left corner, clear sans-serif font, white text with black outline for readability):

- "Time Remaining: [X]s" — countdown from 180 seconds
- "Press ENTER to start" — shown on title screen
- "Objective: Cross the bridge!" — shown during gameplay
- When time reaches 0: "Time's Up! Press R to retry"
- When player reaches ending platform: "Escaped! Time: [X]s — Press R to restart"

**Victory Condition**:
- Player position x > 7 AND z within [-10, 10] → player has reached ending platform (platform 1 starts at x=5, boat at x=8) → stop timer, show success message

**Defeat Condition**:
- Timer reaches 0 before player crosses → show failure message

**State Export**:
Every frame, write to `window.__arena_state`:
```javascript
{
  playerPos: {x, y, z},
  ropeParticles: [{x, y, z}, ...], // all 10 particle positions
  timeRemaining: number,
  onBridge: boolean,
  gameState: "title" | "playing" | "won" | "lost"
}
```

## Visual Quality Requirements

- Rope particles and bridge geometry must not interpenetrate the platforms — visible seams and collision seams must agree
- Player model must not interpenetrate the rope or ground
- All scene objects (platforms, rocks, signs) must not interpenetrate each other
- Text in HUD must be clearly readable at all times
- The rope must visibly deform (sag) when the player walks onto it — static straight line indicates physics failure

## Technical Constraints

- Output: single `index.html` file
- Three.js: load from `./assets/_shared/three/build/three.min.js` (local, no CDN)
- No randomness: bridge always starts in the same rest configuration
- Playable via `file://` protocol (double-click to open)
- Language: all UI text in English

## Initial State

When the page loads:
1. Show title screen: "ROPE BRIDGE ESCAPE 3D" + "Press ENTER to start"
2. Bridge is in rest position (sagging slightly under own weight)
3. Timer shows 180s but does not count down until ENTER is pressed
4. Player stands on starting platform

When ENTER is pressed:
- Hide title screen
- Start countdown timer
- Enable player controls
- Begin physics simulation (if not already running)
