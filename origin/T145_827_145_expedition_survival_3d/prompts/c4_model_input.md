Continue developing the current `index.html`. Do not rebuild a different game.

Unless changed below, preserve the existing explorer movement (WASD 4 u/s), explorer appearance (head/torso/arms/legs/backpack), food system (localStorage persistence under key `"expedition_food"`), resource gathering (E key within 3 u), camera follow, title/Enter flow, R reset, C clear expedition, state export, and all visual elements.

## This round: Canyon Traverse

The expedition continues from the desert into a deep rocky canyon. The explorer must navigate a winding path through the canyon to reach the canyon camp. Along the way is an optional supply cache containing bonus food, but reaching it requires a detour up a side ravine.

## World layout (hard-coded)

Replace the desert terrain with a canyon environment spanning `x ∈ [0, 100]`, `z ∈ [0, 80]`, textured as red-orange rock walls, sandy canyon floor, and scattered boulders.

Canyon walls:
- Two tall rock walls run parallel, creating a corridor. The walls are not passable; the explorer is confined to the canyon floor path.
- Western wall: roughly along `x = 15` from `z = 0` to `z = 80`.
- Eastern wall: roughly along `x = 85` from `z = 0` to `z = 80`.
- Walls are 10–15 u tall, visibly textured as layered sedimentary rock.

Starting point: `(50, 0, 10)` — the canyon entrance, marked with a wooden sign reading `CANYON PASS`.

Main path:
- The canyon floor winds from `(50, 0, 10)` → `(30, 0, 30)` → `(50, 0, 50)` → `(70, 0, 70)` → `(50, 0, 75)`.
- Approximate total distance: 100 u.

Destination: `(50, 0, 75)` — the canyon camp, marked with a visible tent, a supply cart, and a campfire within a 4 u radius clearing.

## Food consumption

Starting food this round: read from `localStorage.getItem("expedition_food")`.

Food cost: **4 food** consumed when the explorer reaches the canyon camp.

Update `localStorage` with the new food value on arrival.

## Optional supply cache (detour)

Place 1 supply cache at position `(70, 0, 35)` (up a side ravine, off the main path).

- Appearance: a wooden crate with rope bindings and a faded red cross symbol, recognizably a supply container.
- The player opens it by walking within 3 u and pressing `E`.
- Effect: **+2 food** added to the current total.
- Displays message `"+2 FOOD: Emergency supplies"` when opened.
- Can be opened only once per round.
- Detour distance: approximately 25 u out and 25 u back, adding roughly 20 seconds compared to staying on the main path.

## Hazards and obstacles

Place 6 obstacles in the canyon:

| Obstacle | Type | Position | Effect |
|---|---|---|---|
| Boulder 1 | Large rock | `(40, 0, 20)` | Blocks movement |
| Boulder 2 | Large rock | `(35, 0, 40)` | Blocks movement |
| Boulder 3 | Large rock | `(55, 0, 55)` | Blocks movement |
| Rockfall zone 1 | Circle r = 6 u | `(30, 0, 25)` | Slows movement to 2.5 u/s |
| Rockfall zone 2 | Circle r = 5 u | `(60, 0, 60)` | Slows movement to 2.5 u/s |
| Narrow ledge | Path segment | `(50, 0, 50)` ± 3 u | Width narrows to 6 u |

Boulders are recognizable large angular rocks, not plain spheres. Rockfall zones are marked by piles of loose stones (visibly unstable terrain) that slow the explorer. The narrow ledge section visually narrows the canyon floor, requiring careful navigation.

## Wind gusts (environmental effect)

Add a periodic wind effect:
- Every 15 seconds of real-world time, a wind gust blows through the canyon.
- During a gust (lasting 3 seconds), the explorer's movement is pushed in the `+X` direction by 1.5 u/s (added to the player's input velocity).
- Visual/audio cue: dust particles blow across the screen, a brief whooshing sound (if audio is implemented), and the explorer model leans slightly against the wind.
- Gusts do not directly consume food but make navigation harder, especially near the canyon walls or narrow sections.

## Completion and transition

When the explorer enters the canyon camp zone (distance ≤ 4 u from `(50, 0, 75)`):
- Deduct 4 food.
- Update localStorage.
- Display end screen:
  - Current leg: `LEG 4: CANYON COMPLETE`
  - Food consumed: `4`
  - Cache found: `YES` or `NO`
  - Remaining food: `Y`
  - Message: `Press R to restart this leg.`

## Timer and HUD

Time limit: 140 seconds.

HUD:
- `Food: X`
- `Time: X s`
- `Cache: YES` or `NO`
- `Distance to Camp: X u`
- `Wind: ACTIVE` or `—` (displayed during gusts)

All text in English, high-contrast, readable against canyon walls.

## Flow and controls

- Title card: **Expedition Survival**, objective: `"Leg 4: Navigate the canyon. Watch for wind gusts."` Press `Enter` to start.
- `R` resets this leg: restores food to start-of-leg-4 value, resets timer to 140 s, resets cache pickup, resets wind gust cycle, returns explorer to starting position.
- `C` clears localStorage and resets entire expedition.

## Camera

Same smooth follow: 10 u back, 6 u up, damped, no flipping or clipping. The camera must handle narrow canyon sections gracefully (may need to adjust position slightly to avoid clipping through walls, but maintain consistent follow behavior).

## Art direction and scene dressing

Use a cohesive canyon art direction: red-orange layered rock walls, deep shadows in narrow sections, warm afternoon sunlight from above, dramatic vertical scale.

Dress the scene with 6–8 props:
- Layered sedimentary rock walls with visible strata.
- Scattered boulders and rockfall zones as described.
- The supply cache crate placed visibly up a side ravine (must be discoverable).
- A wooden sign at the canyon entrance.
- The canyon camp with tent, supply cart, and campfire.
- Possibly ancient petroglyphs or faded markings on some rock faces for atmosphere.
- Distant sky visible above the canyon rim for scale.
- Dust particles and tumbleweeds (optional) that move with wind gusts.

Visible and collision seams must agree. Canyon walls must be impassable.

## Scoring and grade

```
score = remainingFood * 50
      + (cacheFound ? 50 : 0)
      + floor(timeRemaining) * 2
```

Grade thresholds: `S` if score ≥ 1100, `A` if score ≥ 950, `B` if score ≥ 800, otherwise `C`.

## State export

```
{
  phase: "title" | "playing" | "complete" | "failed",
  currentLeg: 4,
  foodRemaining: <float>,
  timeRemaining: <float>,
  cacheFound: <boolean>,
  windActive: <boolean>,
  distanceToCamp: <float>,
  explorerPosition: { x, y, z },
  score: <int>,
  grade: "S" | "A" | "B" | "C" | null
}
```

## Output requirements

- One self-contained `index.html`, playable by double-clicking from `file://`.
- Three.js loaded from `./assets/_shared/three/build/three.min.js`.
- No randomness (wind gust timing is fixed: starts at 15 s, repeats every 15 s).
- All UI text in English.
