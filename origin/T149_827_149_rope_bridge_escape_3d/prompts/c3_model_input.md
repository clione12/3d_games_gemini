# C3: Bridge Breaking Mechanism

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing **rope bridge Verlet physics, player controls, camera system, wooden crate pushing, HUD, scene layout, and all physics parameters**.

This round introduces an aging bridge with reduced load capacity and implements rope breaking when tension exceeds threshold.

## CHANGE: Bridge Load Capacity

**Modify the bridge's breaking threshold**:
- Old threshold (C1–C2): 500 N per segment (never enforced, was for reference only)
- **New threshold (C3 onward): 600 N per segment**
- Reason: the bridge has aged and weathered, reducing its structural integrity

**Visual Indication**:
- Bridge rope color: change to darker, frayed appearance (brownish-gray)
- Optional: add visible wear marks or loose fibers at segment joints

## Implement: Tension Calculation and Breaking

**Per-Segment Tension Formula**

For each segment `i` (the constraint between particle `i` and particle `i+1`), compute tension once per frame after the Verlet constraint iterations have finished:

```
T_i = directLoad_i × 10 u/s²
```

where `directLoad_i` is the mass directly loading that segment, in kg:

```
directLoad_i = segmentOwnMass 
             + (player or crate on particle i ? half their mass : 0)
             + (player or crate on particle i+1 ? half their mass : 0)

segmentOwnMass = 0.1 kg
```

An object (player or crate) is "on" a particle if its horizontal distance to that particle is less than 0.5 u and its Y position is within 1 u of the particle's Y position.

Store `T_i` in `segmentTensions[i]` for display and breaking logic.

**Expected Tension Values**

With the formula above:
- Rope alone: T ≈ 1 N per segment (0.1 kg × 10)
- Player (60 kg) at bridge center, standing on particles 4 and 5: T₄ = (0.1 + 30) × 10 = 301 N, T₅ = 301 N
- Crate (100 kg) at center: T₄ = (0.1 + 50) × 10 = 501 N, T₅ = 501 N
- Player + crate together at center: T₄ = (0.1 + 30 + 50) × 10 = 801 N, T₅ = 801 N

**Breaking Logic**

For each segment, each frame:
- If segment tension T > 600 N for **0.5 seconds continuously** (30 frames at 60 FPS):
  - Mark segment as broken
  - Remove the distance constraint between particle `i` and particle `i+1`
  - Both particles become free to move under gravity (unless they are fixed anchors)
  - Visually, the rope mesh disappears between those two particles, showing frayed ends

**Breaking Propagation**

When segment `i` breaks, the rope splits into two independent chains:
- **Chain A**: particles 0 through `i` (anchor at 0, free particles 1 through `i`)
- **Chain B**: particles `i+1` through 9 (free particles `i+1` through 8, anchor at 9)

Both chains continue physics simulation independently. Each chain sags or swings from its remaining anchor. Broken particles retain their velocity at the moment of breaking — no sudden stop or teleport.

## Player/Crate Response to Breaking

**When player is on a broken segment**:
- Player is no longer constrained to the rope's Y position
- Player falls under gravity (10 u/s²)
- When player.y < -5 (fallen into chasm): **respawn**

**Respawn Mechanic**:
- Teleport player to starting position (-8, 0, 0)
- Reset player velocity to zero
- Deduct 10 seconds from timer as penalty
- Display message for 2 seconds: "Fell into chasm! -10s penalty"
- Bridge remains broken (does not auto-repair this round)

**When crate is on a broken segment**:
- Crate falls into chasm (y < -5)
- Crate respawns at starting position (-6, 0.5, 0)
- No time penalty for crate falling

## Expected Gameplay Outcomes

**Player alone (60 kg)**: T ≈ 301 N < 600 N → bridge holds → player can cross safely

**Crate alone (100 kg)**: T ≈ 501 N < 600 N → bridge holds → crate can be pushed across safely

**Player + crate together**: T ≈ 801 N > 600 N → bridge breaks after 0.5 s → both fall


**Strategic approach** (two-trip solution):
1. Push crate onto bridge and across to far side (safe: 501 N < 600 N)
2. Return to near side
3. Cross alone (safe: 301 N < 600 N)

## Updated HUD

Add below existing displays:
- "Bridge Capacity: 600 N per segment" — shown always
- "Tension: [X] N" — shown when player or crate on bridge, displays max tension across all segments
- Color-code tension display:
  - Green: T < 250 N (safe)
  - Yellow: 250 N ≤ T < 600 N (caution)
  - Red: T ≥ 600 N (breaking imminent)

## State Export Update

Add to `window.__arena_state`:
```javascript
{
  // ... existing fields ...
  segmentTensions: [T0, T1, T2, ...], // tension in Newtons for each of 9 segments
  brokenSegments: [false, false, true, ...], // boolean array, true = segment broken
  playerFalling: boolean,
}
```

## Visual Quality Requirements

- When a segment breaks, both visual rope mesh and physics constraint must disappear **at the same location** — visible break point and physics break point must agree within 0.5 u
- Broken rope ends should show frayed fibers or snapped appearance (not clean cut)
- Particles on broken chains must continue moving (falling/swinging) — they must not freeze in midair or vanish
- When player is falling, player model must rotate/tumble realistically (not stay upright)

## Preserve from C1–C2

- Rope parameters: 10 particles, 1.0 u rest length, 10 constraint iterations, 0.98 damping
- Player: 60 kg, 4 u/s speed, WASD controls
- Crate: 100 kg, 150 N push force
- Camera: smooth follow, no clipping
- Bridge anchors: (-5, 10, 0) and (5, 10, 0)
- 180-second timer
- Victory condition: player x > 7

## Technical Constraints

- Output: single `index.html`
- Local three.js: `./assets/_shared/three/build/three.min.js`
- No randomness (bridge always starts intact, breaks deterministically based on load)
- File protocol compatible
- All UI text in English
