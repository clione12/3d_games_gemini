# C5: Three Bridges + Reconstruction + Final Escape

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing **two rope bridges, Verlet physics for both, tension calculation, breaking mechanism (600 N threshold), wind on bridge 2, player controls, wooden crate system, respawn mechanic, HUD, scene layout, and all previous features**.

This round adds a third bridge, implements bridge reconstruction after breaking, and increases time pressure for the final escape challenge.

## Add: Third Bridge

**Bridge 3 Location**:
- Connects platform 2 (from C4) to new platform 3 (final rescue point)
- Platform 2: extends from x = 35 to x = 55 (far edge at x = 55)
- Platform 3 (new, final): 20×20 u stone platform, near edge at x = 65 (extends from x = 65 to x = 85) — contains the rescue boat
- Bridge 3 anchor points:
  - Anchor A: (55, 10, 0) — fixed (at platform 2's far edge)
  - Anchor B: (65, 10, 0) — fixed (at platform 3's near edge)
- Bridge 3 parameters: 10 particles, 1.0 u rest length, **400 N breaking threshold** (weaker than bridges 1–2), 10 iterations

**Bridge 3 Characteristics**:
- No wind (calm conditions like bridge 1)
- Lower weight capacity: 400 N per segment vs 600 N for bridges 1–2
- Consequence: crate alone (100 kg ≈ 501 N per segment) exceeds 400 N threshold → will break bridge 3
- Strategy: player must cross bridge 3 alone (leave crate behind, or let it fall and respawn)

**Updated Level Layout**:
- Starting platform (platform 0): x = -25 to x = -5
- Bridge 1 (calm, 600 N capacity, anchors -5 to 5): connects platform 0 to platform 1
- Platform 1: x = 5 to x = 25
- Bridge 2 (windy, 600 N capacity, anchors 25 to 35): connects platform 1 to platform 2
- Platform 2: x = 35 to x = 55
- Bridge 3 (calm, 400 N capacity, anchors 55 to 65): connects platform 2 to platform 3
- Platform 3 (final rescue point): x = 65 to x = 85
- **Victory condition**: player x > 63 AND z within [-10, 10] → player reaches rescue boat on platform 3

## Add: Bridge Reconstruction System

**When any bridge breaks**:
1. **Detect break**: any segment tension exceeds threshold for 0.5s → segment breaks (existing C3 mechanic)
2. **Spawn NPC engineer**: a visible NPC character appears on the nearest platform
   - Appearance: humanoid figure with tool belt and hard hat (recognizable, not a box)
   - Position: on the platform closest to the broken bridge
   - Animation: walks toward bridge anchor, kneels, "works" on rope (arm motion)
3. **Reconstruction timer**: 30 seconds
   - Display HUD message: "Bridge rebuilding... [X]s remaining"
   - Show progress bar above engineer NPC (optional but recommended)
4. **Rebuild completion**: after 30 seconds:
   - Bridge resets to initial rest state (all segments intact, all particles at rest positions)
   - NPC engineer disappears
   - Display HUD message for 2 seconds: "Bridge repaired!"
   - Player can now cross again

**Reconstruction Rules**:
- Only one bridge can be under reconstruction at a time
- If a second bridge breaks while first is rebuilding: queue the second (rebuild it after first completes)
- Player CANNOT cross a broken bridge (no walkable surface exists)
- If player is ON a bridge when it breaks: player falls and respawns (existing C3 mechanic)

## Time Pressure and Scoring

**Total time limit**: 180 seconds (unchanged)

**Time cost breakdown** (example conservative playthrough):
- Bridge 1 (careful crossing: push crate, then walk): 35 seconds
- Bridge 2 (wait for low sway, then cross): 20 seconds
- Bridge 3 (analyze, cross alone carefully): 25 seconds
- **Total: 80 seconds → 100 seconds remaining → A grade**

**If player breaks a bridge**:
- Respawn time penalty: 10 seconds (existing)
- Reconstruction wait: 30 seconds
- **Total penalty: 40 seconds** → this can drop grade from A to C or cause failure

**Grade Thresholds** (based on remaining time when player reaches rescue boat):
- **S grade**: ≥90 seconds remaining (completed in ≤90s) AND zero bridges broken
- **A grade**: ≥60 seconds remaining (completed in ≤120s) AND ≤1 bridge broken
- **B grade**: ≥30 seconds remaining (completed in ≤150s)
- **C grade**: >0 seconds remaining (completed in >150s but <180s)
- **Failure**: timer reaches 0 before reaching rescue boat

## Add: Third Wooden Crate

**Crate 3 location**: (58, 0.5, 0) on platform 2, near bridge 3 starting anchor

**Purpose**: player can use crate 3 to test bridge 3's weak capacity before crossing

## Updated HUD

**Permanent displays**:
- "Time Remaining: [X]s" — top-left
- "Bridges Crossed: [X] / 3" — top-left, below timer
- "Bridge Capacity:" — shows capacity of nearest bridge:
  - Bridge 1: 600 N
  - Bridge 2: 600 N (windy)
  - Bridge 3: 400 N (weak)

**Contextual displays**:
- "Tension: [X] N" — when on a bridge, color-coded (green/yellow/red)
- "Bridge rebuilding... [X]s" — when any bridge is under reconstruction
- "Wind: 5 u/s²" — when near bridge 2

**End-game results screen** (when player reaches rescue boat):
```
ESCAPED!
Time: [X]s
Grade: [S/A/B/C]
Bridges Broken: [X]

S: < 90s, 0 breaks
A: < 120s, ≤1 break
B: < 150s
C: < 180s

Press R to restart
```

## State Export Update

Add to `window.__arena_state`:
```javascript
{
  // ... existing fields ...
  bridge3Particles: [{x, y, z}, ...],
  bridge3Tensions: [T0, T1, ...],
  bridgesBroken: [false, false, false], // status of bridges 1, 2, 3
  reconstructionActive: boolean,
  reconstructionTimeRemaining: number, // seconds
  bridgesCrossed: number, // 0–3
  finalGrade: "S" | "A" | "B" | "C" | null,
}
```

## Visual Quality Requirements

- NPC engineer must be a recognizable humanoid (head, torso, limbs, tool belt) — never a plain box
- Engineer's "working" animation must be visible (arm motion, tool usage)
- During reconstruction, broken bridge segments should gradually reappear (fade in over 2 seconds at end of 30s timer)
- All three bridges must independently handle physics, tension, breaking, and reconstruction
- Camera must frame all active elements: when player is between bridges, both nearby bridges should be partially visible

## Full Playthrough Verification

**Conservative strategy** (expected A grade):
1. Bridge 1: push crate 1 across (test), walk across empty-handed: 35s
2. Platform 1 → Bridge 2: wait for sway < 1u, cross: 20s
3. Bridge 3: push crate 3 to test (might break), wait 30s for rebuild, cross alone: 55s
4. **Total: 110s → 70s remaining → A grade ✓**

**Aggressive strategy** (expected S grade):
1. Bridge 1: ignore crate, rush across alone: 15s
2. Bridge 2: cross during high sway (risky but fast): 12s
3. Bridge 3: observe bridge 2 lesson (don't bring crate), cross alone: 10s
4. **Total: 37s → 143s remaining → S grade ✓**

**Failure scenario** (time runs out):
1. Bridge 1: bring crate + player → breaks → 40s penalty (respawn + rebuild)
2. Bridge 2: repeat mistake → breaks → another 40s penalty
3. Bridge 3: careful but too late → timer expires at bridge 3 midpoint → failure

## Preserve from C1–C4

- All bridge physics: Verlet integration, 10 particles per bridge, 1.0 u rest length, 10 iterations
- Bridge 1: 600 N threshold, no wind
- Bridge 2: 600 N threshold, +Z wind 5 u/s², swaying
- Player: 60 kg, 4 u/s speed, WASD controls, respawn when y < -5 with -10s penalty
- Crates: 100 kg each, 150 N push force, E key interaction
- Tension calculation, color-coded HUD
- Camera: smooth follow, no clipping
- Breaking propagation: segments break, particles fall with preserved velocity

## Technical Constraints

- Output: single `index.html`
- Local three.js: `./assets/_shared/three/build/three.min.js`
- No randomness (all bridges start intact, break deterministically, reconstruct in fixed 30s)
- File protocol compatible
- All UI text in English

## Regression Testing Checklist

To verify all previous features still work:
- [ ] Bridge 1 (C1 scenario): player alone, 60 kg, crosses safely in calm conditions
- [ ] Bridge 1 (C2 scenario): crate pushed first, then player, both safe
- [ ] Bridge 1 (C3 scenario): player + crate together → breaks within 3s
- [ ] Bridge 2 (C4 scenario): swaying with ~4s period, ~3u amplitude, wind does not affect bridge 1
- [ ] Respawn (C3 scenario): player falls → respawns at start, -10s penalty
- [ ] All HUD elements: timer, tension display, objective text, grade calculation
