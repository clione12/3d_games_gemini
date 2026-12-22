Continue developing the current `index.html`. Do not rebuild a different game.

Unless changed below, preserve the existing explorer movement (WASD 4 u/s), explorer appearance (head/torso/arms/legs/backpack), food system (localStorage persistence under key `"expedition_food"`), resource gathering (E key within 3 u), camera follow, title/Enter flow, R reset, C clear expedition, and state export.

## This round: Temple of the Ancients (Final Leg)

The expedition reaches its destination: an ancient temple hidden deep in the jungle. This is the final leg. The explorer must reach the temple entrance and decide whether to enter the inner sanctum to claim the ultimate treasure or settle for the exterior treasure if food supplies are insufficient.

## Remove the distance indicator

**Remove the `Distance to [destination]` field from the HUD entirely.** After four legs of guidance, the explorer must navigate by visual landmarks alone. The HUD must not display any distance measurement, proximity indicator, or directional arrow to the destination. Anywhere in the code that calculates or displays `distanceToCamp`, `distanceToOasis`, or similar must be removed.

## World layout (hard-coded)

Replace the canyon terrain with a jungle temple environment spanning `x ∈ [0, 100]`, `z ∈ [0, 100]`, textured as overgrown stone ruins, moss-covered ground, dense vegetation.

Starting point: `(10, 0, 50)` — the jungle clearing at the temple approach, marked with a weathered stone marker reading `TEMPLE GROUNDS`.

Destination: `(90, 0, 50)` — the temple entrance, a massive stone doorway with carved columns and a visible interior chamber beyond.

Straight-line distance: 80 u, but the path is obstructed by ruins and vegetation.

## The Boss Door mechanic (core of this leg)

At the temple entrance `(90, 0, 50)`, there are **two paths forward:**

### Path 1: The Inner Sanctum (Boss Door)
- A large ornate stone door at the center of the temple entrance, marked with glowing golden runes.
- **Requirement**: the explorer must have **≥ 5 food remaining** to open this door.
- If the explorer presses `E` within 3 u of the door and has ≥ 5 food:
  - The door opens (visible animation: stone slabs slide apart or swing inward).
  - A message appears: `"The Inner Sanctum opens. The ultimate treasure is yours."`
  - Deduct 5 food (representing the final journey through the sanctum).
  - Display the **victory screen** with the grand treasure:
    - `EXPEDITION COMPLETE: ULTIMATE TREASURE CLAIMED`
    - `Food consumed (Sanctum): 5`
    - `Remaining food: Y`
    - `Final score: X`
    - `Grade: S / A / B / C`
- If the explorer presses `E` with < 5 food:
  - The door remains closed.
  - A message appears: `"Insufficient supplies. The Inner Sanctum remains sealed."`
  - The door does not open, and the explorer cannot proceed this way.

### Path 2: The Exterior Treasure (Fallback)
- A smaller stone chest placed to the left of the main door, at position `(85, 0, 45)`.
- **No food requirement**: the explorer can always access this chest.
- If the explorer presses `E` within 3 u of the chest:
  - The chest opens (lid tilts up).
  - A message appears: `"You claim the exterior treasure and depart."`
  - Deduct 0 food.
  - Display the **completion screen** with the lesser treasure:
    - `EXPEDITION COMPLETE: EXTERIOR TREASURE (FALLBACK)`
    - `Food consumed: 0`
    - `Remaining food: Y`
    - `Final score: X - 300 (penalty for not reaching the Sanctum)`
    - `Grade: B / C` (S and A are unattainable without entering the Sanctum)

## Food consumption and scoring

Starting food this round: read from `localStorage.getItem("expedition_food")`.

The player's choice:
- **Conservative route through legs 1–4**: should arrive with 14 food (see ledger below), enough to open the Boss Door and claim +500 bonus.
- **Greedy route through legs 1–4**: should arrive with 3 food, not enough to open the Boss Door, forced to take the exterior chest with -300 penalty.

Scoring:

**If Inner Sanctum opened:**
```
score = remainingFood * 50
      + 500                    // Sanctum bonus
      + floor(timeRemaining) * 3
```

**If Exterior Treasure taken:**
```
score = remainingFood * 50
      - 300                    // Fallback penalty
      + floor(timeRemaining) * 3
```

Grade thresholds:
- `S` if score ≥ 1000 (Sanctum only)
- `A` if score ≥ 800 (Sanctum only)
- `B` if score ≥ 500
- Otherwise `C`

## Obstacles and hazards

Place 8 obstacles in the temple grounds:

| Obstacle | Type | Position | Effect |
|---|---|---|---|
| Fallen column 1 | Stone pillar | `(30, 0, 55)` | Blocks movement |
| Fallen column 2 | Stone pillar | `(50, 0, 45)` | Blocks movement |
| Fallen column 3 | Stone pillar | `(70, 0, 60)` | Blocks movement |
| Overgrowth 1 | Dense vines | `(40, 0, 35)` circle r=5u | Slows to 2 u/s |
| Overgrowth 2 | Dense vines | `(60, 0, 65)` circle r=5u | Slows to 2 u/s |
| Rubble pile 1 | Broken stones | `(45, 0, 50)` | Blocks movement |
| Rubble pile 2 | Broken stones | `(65, 0, 50)` | Blocks movement |
| Ancient statue | Carved figure | `(50, 0, 70)` | Blocks movement (landmark) |

Fallen columns are recognizable stone pillars with carved details, partially covered in moss. Overgrowth zones are visibly thick with vines and roots (darker green, tangled). The ancient statue is a large carved figure (head/torso visible), serving as a landmark to guide the player toward the temple.

## No optional pickups

This leg contains **no berry bushes, crates, caches, or canteens**. The food the player arrives with is all they have. This forces the consequences of earlier decisions to matter.

## Completion

The round ends when the player either:
1. Opens the Inner Sanctum door (≥ 5 food), or
2. Opens the Exterior Treasure chest.

Display the appropriate end screen as described above, with the final score, grade, and a message: `Press C to reset the entire expedition and try again.`

## Timer and HUD

Time limit: 120 seconds.

HUD:
- `Food: X`
- `Time: X s`
- **Remove**: `Distance to Camp` or any distance/proximity indicator (this is the removal requirement for C5).
- Display a warning if food < 5: `WARNING: Low food. Sanctum may be unreachable.`

All text in English, high-contrast, readable against jungle stone.

## Flow and controls

- Title card: **Expedition Survival**, objective: `"Leg 5: Reach the temple. Claim your destiny."` Press `Enter` to start.
- `R` resets this leg: restores food to start-of-leg-5 value, resets timer to 120 s, resets door state and chest state, returns explorer to starting position.
- `C` clears localStorage and resets entire expedition to leg 1 from the beginning.

## Camera

Same smooth follow: 10 u back, 6 u up, damped, no flipping or clipping. The camera must handle the dense temple environment (columns, statues) gracefully.

## Art direction and scene dressing

Use a cohesive ancient-temple art direction: moss-covered stone, carved columns with intricate patterns, jungle vegetation reclaiming the ruins, filtered green-gold sunlight through the canopy, mysterious atmosphere.

Dress the scene with 6–8 props:
- The massive temple entrance with carved door frame, glowing golden runes on the Boss Door, and visible interior darkness beyond.
- The exterior treasure chest (stone with metal bands, less ornate than the Sanctum door).
- Fallen stone columns and rubble piles as described.
- Overgrowth zones thick with vines, roots, and ferns.
- The ancient carved statue as a central landmark.
- Stone markers or broken altars scattered around the grounds.
- Distant jungle trees and vines framing the scene.
- Possibly torch sconces (unlit) or carved reliefs on the temple walls for atmosphere.

Visible and collision seams must agree. The Boss Door and the chest must be visually distinct and clearly interactive (glowing runes on door, visible keyhole or latch on chest).

## Preserved behavior tested this round

Every mechanic from legs 1–4 must still function correctly:
- Food persistence via localStorage (the entire expedition's food ledger is validated here).
- Explorer movement, appearance, and controls unchanged.
- Camera follow behavior identical to earlier legs.
- R reset and C clear expedition work as specified.

## State export

```
{
  phase: "title" | "playing" | "complete_sanctum" | "complete_exterior" | "failed",
  currentLeg: 5,
  foodRemaining: <float>,
  timeRemaining: <float>,
  doorOpened: <boolean>,
  chestOpened: <boolean>,
  canOpenDoor: <boolean>,      // true if foodRemaining >= 5
  explorerPosition: { x, y, z },
  score: <int>,
  grade: "S" | "A" | "B" | "C" | null
}
```

## Output requirements

- One self-contained `index.html`, playable by double-clicking from `file://`.
- Three.js loaded from `./assets/_shared/three/build/three.min.js`.
- No randomness.
- All UI text in English.
