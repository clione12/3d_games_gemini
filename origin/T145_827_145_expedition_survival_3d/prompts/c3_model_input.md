Continue developing the current `index.html`. Do not rebuild a different game.

Unless changed below, preserve the existing explorer movement (WASD 4 u/s), explorer appearance (head/torso/arms/legs/backpack), food system (localStorage persistence under key `"expedition_food"`), resource gathering (E key within 3 u), camera follow, title/Enter flow, R reset, C clear expedition, state export, and all visual elements.

## This round: Desert Crossing

The expedition descends from the mountain into a scorching desert. The explorer must cross the desert wasteland to reach the desert oasis camp. The intense heat causes higher food consumption during the day, but traveling at night reduces the drain. The player must decide whether to rush forward immediately or wait for nightfall.

## World layout (hard-coded)

Replace the mountain terrain with a desert environment spanning `x ∈ [0, 100]`, `z ∈ [0, 60]`, textured as sand dunes, cracked earth, and scattered rocks.

Starting point: `(10, 0, 30)` — the desert edge, marked with a weather-worn wooden post reading `DESERT CROSSING`.

Destination: `(90, 0, 30)` — the oasis camp, marked with a visible palm tree cluster, a blue water pool, a tent, and a campfire within a 5 u radius clearing.

Straight-line distance: 80 u.

## Day/night cycle and food cost

This leg introduces a **time-of-day system** that affects food consumption.

Game time:
- The round starts at game time `12:00` (noon).
- Game time advances at a rate of 1 game-hour per 10 real-world seconds (so 1 game day = 240 real seconds).
- Display current game time in the HUD as `Time of Day: HH:MM`.

Day vs. Night:
- **Day**: game time from `06:00` to `18:00`. Sky is bright, sun is visible, sand is hot yellow-orange.
- **Night**: game time from `18:00` to `06:00`. Sky is dark blue-purple, moon or stars visible, sand is cool blue-gray.

Food consumption:
- **If the explorer reaches the oasis during the day** (arrives while game time is between `06:00` and `18:00`): deduct **5 food** (intense heat).
- **If the explorer reaches the oasis during the night** (arrives while game time is between `18:00` and `06:00`): deduct **4 food** (cooler, less exhausting).

The decision: The explorer can leave immediately at noon and arrive around game time `14:00`–`15:00` (day travel, 5 food cost), or wait near the starting point until game time `18:00` and then travel (night travel, 4 food cost, but uses more real-world seconds of the timer).

Waiting mechanic:
- The explorer can stand still and let game time pass. Display a message when game time crosses `18:00`: `"Nightfall. Travel is now safer."`
- Real-world timer continues counting down even while waiting.

Starting food this round: read from `localStorage.getItem("expedition_food")`.

Update `localStorage` with the new food value when the oasis is reached.

## Hazards and obstacles

Place 5 hazards in the desert:

| Hazard | Type | Position | Effect |
|---|---|---|---|
| Cactus 1 | Spiky cactus | `(30, 0, 35)` | Blocks movement |
| Cactus 2 | Spiky cactus | `(50, 0, 25)` | Blocks movement |
| Cactus 3 | Spiky cactus | `(70, 0, 40)` | Blocks movement |
| Quicksand 1 | Circle r = 5 u | `(40, 0, 20)` | Slows movement to 2 u/s |
| Quicksand 2 | Circle r = 4 u | `(65, 0, 35)` | Slows movement to 2 u/s |

Cacti are recognizable spiky plants with thick trunks and spines, not plain cylinders. Quicksand patches are visually distinct (darker, rippled sand texture) and reduce the explorer's movement speed to 2 u/s while inside them.

## Optional water canteen (hidden pickup)

Place 1 hidden water canteen at position `(55, 0, 15)` (off the direct path).

- Appearance: a recognizable metal or leather canteen, visibly placed on the sand.
- The player collects it by walking within 3 u and pressing `E`.
- Effect: **reduces food cost by 1** when reaching the oasis (so day travel costs 4 instead of 5, night travel costs 3 instead of 4).
- Displays message `"+1 WATER CANTEEN: Food cost reduced by 1"` when collected.
- Can be collected only once per round.

## Completion and transition

When the explorer enters the oasis camp zone (distance ≤ 5 u from `(90, 0, 30)`):
- Detect current game time (day or night).
- Calculate food cost: base 5 (day) or 4 (night), minus 1 if canteen was collected.
- Deduct food and update localStorage.
- Display end screen:
  - Current leg: `LEG 3: DESERT COMPLETE`
  - Arrival time: `DAY` or `NIGHT`
  - Food consumed: `X`
  - Canteen found: `YES` or `NO`
  - Remaining food: `Y`
  - Message: `Press R to restart this leg.`

## Timer and HUD

Real-world time limit: 180 seconds.

HUD:
- `Food: X`
- `Real Time: X s` (real-world countdown)
- `Game Time: HH:MM` (in-game time of day)
- `Day/Night: DAY` or `NIGHT`
- `Canteen: YES` or `NO`
- `Distance to Oasis: X u`

All text in English, high-contrast, readable against sand.

## Flow and controls

- Title card: **Expedition Survival**, objective: `"Leg 3: Cross the desert. Travel by night to save food."` Press `Enter` to start at game time 12:00.
- `R` resets this leg: restores food to start-of-leg-3 value, resets real timer to 180 s, resets game time to 12:00, resets canteen pickup, returns explorer to starting position.
- `C` clears localStorage and resets entire expedition.

## Camera

Same smooth follow: 10 u back, 6 u up, damped, no flipping or clipping.

## Art direction and scene dressing

Use a cohesive desert art direction: golden sand dunes, harsh sunlight during day, soft moonlight during night, visible heat shimmer effect during day (optional distortion), cool blue tones at night.

Lighting must change with time of day:
- Day: bright directional sun, long shadows, warm color temperature.
- Night: soft ambient moon/starlight, cool color temperature, reduced visibility range.

Dress the scene with 5–8 props:
- Weather-worn wooden post at desert edge.
- Spiky cacti and quicksand patches as described.
- Scattered rocks and small dunes for terrain variation.
- The oasis with palm trees, a visible blue water pool, tent, and campfire.
- Distant mesas or rock formations on the horizon for scale.
- The hidden canteen placed visibly on the sand (must be discoverable by exploration).

Visible and collision seams must agree.

## Scoring and grade

```
score = remainingFood * 50
      + (arrivalTime == "NIGHT" ? 80 : 0)
      + (canteenFound ? 40 : 0)
      + floor(realTimeRemaining) * 2
```

Grade thresholds: `S` if score ≥ 1150, `A` if score ≥ 1000, `B` if score ≥ 850, otherwise `C`.

## State export

```
{
  phase: "title" | "playing" | "complete" | "failed",
  currentLeg: 3,
  foodRemaining: <float>,
  realTimeRemaining: <float>,
  gameTime: <string, "HH:MM">,
  timeOfDay: "day" | "night",
  canteenFound: <boolean>,
  distanceToOasis: <float>,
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
