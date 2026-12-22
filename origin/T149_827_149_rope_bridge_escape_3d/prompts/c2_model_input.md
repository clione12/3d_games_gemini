# C2: Load Testing with Wooden Crate

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing **rope bridge Verlet physics, player controls, camera system, HUD, victory/defeat conditions, and scene layout**.

This round adds a wooden crate that the player can push onto the bridge to test its load-bearing capacity before crossing.

## Add: Wooden Crate

**Appearance**:
- Recognizable wooden crate: visible planks, corner bracing, rustic texture (never a plain box)
- Size: 1.0 u × 1.0 u × 1.0 u
- Color: weathered brown wood

**Physics Properties** (write exact values):
- Mass: 100 kg
- Collision: box collider 1.0 u per side
- Friction: 0.6 (resists sliding)

**Starting Position**: (-6, 0.5, 0) on the starting platform

**Interaction**:
- When player is within 1.5 u of crate AND facing it (dot product > 0.7) → display prompt "Press E to push"
- When E is pressed: apply push force 150 N in player's facing direction to the crate
- Crate acceleration = force / mass = 150 N / 100 kg = 1.5 u/s²
- Crate can be pushed multiple times (no cooldown)
- Crate obeys gravity and collides with platforms, player, and rope bridge

## Crate-Rope Interaction

**When crate is on the bridge**:
- Detect: crate's horizontal distance from bridge centerline < 0.6 u AND y position within 2 u of nearest rope particle
- Apply crate's weight (100 kg × 10 u/s² = 1000 N downward) distributed to the 2 nearest rope particles
- Crate's Y position must follow the rope: crate.y = (nearest rope particle Y) + 0.5 u (sitting on rope)
- Crate cannot fall through the rope or float above it

**Combined Load**:
- If both player (60 kg) and crate (100 kg) are on the bridge simultaneously:
  - Total load = 160 kg = 1600 N downward
  - Bridge should sag more than with player alone (lowest point y should decrease by at least 0.8 u compared to player-only)
  - This round: the bridge does NOT break regardless of load. Tension is computed and displayed, but no breaking is enforced.
  - Purpose: allow player to test the bridge's response before attempting to cross

## Updated HUD

Add below existing time display:
- "Crate: 100 kg" — shown when player is near crate
- "Player: 60 kg" — shown always during gameplay
- "Total Load: [X] kg" — shown when player and/or crate are on bridge

## Gameplay Strategy

The player can now:
1. **Push crate onto bridge first** to observe how much it sags (test run)
2. **Retrieve the crate** (push it back) if needed
3. **Cross alone** after confirming the bridge can hold weight

**Victory condition unchanged**: player reaches ending platform (x > 7) within 180 seconds

## State Export Update

Add to `window.__arena_state`:
```javascript
{
  // ... existing fields ...
  cratePos: {x, y, z},
  crateOnBridge: boolean,
  totalLoadOnBridge: number, // in kg
}
```

## Visual Quality

- Crate must not interpenetrate platforms, player, or rope
- When crate is on bridge, rope must visibly deform more than with player alone
- Push force direction must match player's facing direction (observable: crate moves away from player)

## Preserve from C1

- All rope physics parameters (10 particles, 1.0 u rest length, 10 iterations, etc.)
- Player controls (WASD movement, 4 u/s speed, 60 kg mass)
- Camera system (smooth follow, no clipping)
- Bridge anchor points at (-5, 10, 0) and (5, 10, 0)
- 180-second timer
- Title screen and victory/defeat messages

## Technical Constraints

- Output: single `index.html` file
- Local three.js: `./assets/_shared/three/build/three.min.js`
- No randomness
- File protocol compatible
- All UI text in English
