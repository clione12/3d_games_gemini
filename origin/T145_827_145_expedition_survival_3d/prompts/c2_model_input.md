Continue developing the current `index.html`. Do not rebuild a different game.

Unless changed below, preserve the existing explorer movement (WASD 4 u/s), explorer appearance (head/torso/arms/legs/backpack), food system (localStorage persistence under key `"expedition_food"`), berry foraging (E key within 3 u), camera follow, title/Enter flow, R reset, C clear expedition, state export, and all visual elements.

## This round: Snow Mountain Ascent

The expedition continues from the forest into a steep snow-covered mountain pass. The explorer must choose between two routes to the mountain camp: a shorter but steeper route that costs more food, or a longer but gentler route that costs less food and contains supply crates with bonus food.

## World and route layout (hard-coded)

Replace the forest terrain with a snow mountain environment spanning `x ∈ [0, 120]`, `z ∈ [0, 60]`, textured as snow, ice, and exposed rock.

Starting point: `(10, 0, 30)` — the mountain base, marked with a wooden sign reading `MOUNTAIN BASE`.

**Two distinct routes to the destination:**

### Route A: Steep Shortcut
- Path: straight line from `(10, 0, 30)` to `(90, 0, 30)`.
- Distance: 80 u.
- Food cost: **5 food** (deducted on arrival).
- Visual markers: place 3 red flag poles along the route at positions `(30, 0, 30)`, `(50, 0, 30)`, `(70, 0, 30)` with signs reading `ROUTE A` in English.
- Contains no supply crates or pickups.

### Route B: Long Gentle Path
- Path: curves from `(10, 0, 30)` → `(40, 0, 10)` → `(70, 0, 10)` → `(90, 0, 30)`.
- Approximate distance: 120 u.
- Food cost: **3 food** (deducted on arrival).
- Visual markers: place 3 blue flag poles along the route at positions `(40, 0, 10)`, `(70, 0, 10)`, `(90, 0, 15)` with signs reading `ROUTE B` in English.
- Contains 2 supply crates with food:

| Crate | Position | Food yield |
|---|---|---|
| Crate 1 | `(40, 0, 10)` | +2 food |
| Crate 2 | `(70, 0, 10)` | +2 food |

Each crate is a recognizable wooden box with visible metal bands or rope bindings, not a plain cube. The player opens a crate by walking within 3 u and pressing `E`. Opening is instant: the crate opens (lid visibly tilts or separates), the food counter increases, and a message reads `"+2 FOOD"`. Each crate can be opened only once per round.

Destination (both routes): `(90, 0, 30)` — the mountain camp, marked with a visible tent, a supply cache, and a warming fire within a 4 u radius clearing.

## Food consumption and persistence

Starting food this round: read from `localStorage.getItem("expedition_food")`. The explorer begins this leg with whatever food remained from the previous leg.

Food consumption depends on which route the explorer takes:
- If the explorer reaches the destination camp primarily via Route A markers (spent more time near A flags): deduct **5 food**.
- If the explorer reaches the destination camp primarily via Route B markers (spent more time near B flags or visited both crates): deduct **3 food**.

Route detection: track which route the explorer has used by checking proximity to key waypoints. If the explorer passes within 10 u of position `(50, 0, 30)` (center of Route A), flag Route A as used. If the explorer passes within 10 u of position `(55, 0, 10)` (center of Route B curve), flag Route B as used. If both are flagged, use the most recent. If neither is flagged (player took a completely off-path route), deduct 5 food (default to steep cost).

Update `localStorage` with the new food value when the camp is reached.

## Obstacles and hazards (optional difficulty)

Place 4 ice patches and 3 rock formations as obstacles:

| Obstacle | Type | Position | Behavior |
|---|---|---|---|
| Ice patch 1 | Circle r = 4 u | `(25, 0, 25)` | Explorer slides (speed ×1.5, reduced turning) |
| Ice patch 2 | Circle r = 4 u | `(60, 0, 35)` | Explorer slides |
| Ice patch 3 | Circle r = 3 u | `(45, 0, 15)` | Explorer slides |
| Ice patch 4 | Circle r = 3 u | `(75, 0, 20)` | Explorer slides |
| Rock 1 | Jagged boulder | `(35, 0, 30)` | Blocks movement |
| Rock 2 | Jagged boulder | `(55, 0, 25)` | Blocks movement |
| Rock 3 | Jagged boulder | `(80, 0, 15)` | Blocks movement |

Ice patches are visually distinct (shiny, light blue) and cause the explorer to move faster but turn more slowly while standing on them. Rocks are solid and impassable.

## Completion and transition

When the explorer enters the mountain camp zone (distance ≤ 4 u from `(90, 0, 30)`):
- Detect which route was taken and deduct the appropriate food (5 for A, 3 for B).
- Update localStorage.
- Display an end screen showing:
  - Current leg: `LEG 2: SNOW MOUNTAIN COMPLETE`
  - Route taken: `ROUTE A` or `ROUTE B`
  - Food consumed: `5` or `3`
  - Crates opened: `X / 2`
  - Remaining food: `Y`
  - Message: `Press R to restart this leg.`

## Timer and HUD

Time limit: 150 seconds.

HUD updates:
- `Food: X`
- `Time: X s`
- `Route: (detected route)` or `Route: —` if not yet determined
- `Crates: X / 2` (only visible on Route B)
- `Distance to Camp: X u`

All HUD text in English, high-contrast, readable against snow.

## Flow and controls

- On load, show title card: **Expedition Survival** with objective `"Leg 2: Cross the snow mountain. Choose your route wisely."` Press `Enter` to start.
- `R` resets this leg: restores food to its value at the start of leg 2 (from localStorage before this leg began), resets timer to 150 s, resets crates and route flags, and returns explorer to starting position `(10, 0, 30)`.
- `C` clears localStorage and resets the entire expedition to leg 1.

## Camera

Same smooth follow behavior as leg 1: 10 u back, 6 u up, damped interpolation, never flips or clips.

## Art direction and scene dressing

Use a cohesive cold-mountain art direction: snow-covered terrain, exposed gray rock, clear blue sky, bright sunlight with long shadows, icy highlights.

Dress the scene with 6–8 landmark props:
- Wooden signs at the mountain base indicating the two routes.
- Red and blue flag poles marking each route.
- Jagged rock formations and ice patches as described.
- The mountain camp with a tent, supply cache, and warming fire.
- Distant mountain peaks visible in the background for scale.
- Possibly scattered evergreen trees dusted with snow near the lower elevations.

The exact layout, colors, and geometry are up to you. Visible and collision seams must agree.

## Scoring and grade

```
score = remainingFood * 50
      + cratesOpened * 40
      + floor(timeRemaining) * 2
      + (routeTaken == "B" ? 50 : 0)   // bonus for taking the efficient route
```

Grade thresholds: `S` if score ≥ 1200, `A` if score ≥ 1050, `B` if score ≥ 900, otherwise `C`.

## State export

```
{
  phase: "title" | "playing" | "complete" | "failed",
  currentLeg: 2,
  foodRemaining: <float>,
  timeRemaining: <float>,
  routeTaken: "A" | "B" | null,
  cratesOpened: <int>,
  distanceToCamp: <float>,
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
