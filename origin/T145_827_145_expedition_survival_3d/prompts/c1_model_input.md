Create a polished 3D survival exploration game called **Expedition Survival** using Three.js.

The player controls an explorer navigating through multiple dangerous biomes on a journey to reach an ancient temple. Each leg of the journey consumes food from a shared supply pool that persists across all stages. The player must balance speed against resource gathering: rushing forward saves time but burns through food, while detours to collect berries and supplies increase the chance of completing the final leg with enough food to unlock the ultimate treasure.

Load Three.js from the local file `./assets/_shared/three/build/three.min.js`. Deliver a single `index.html` (inline CSS/JS is fine) that is fully playable by double-clicking the file from `file://`, with no server, no network requests, and no external assets.

## This round: Forest Passage

The first leg is a trek through a dense forest. The explorer starts with a shared food supply and must walk from the forest entrance to the forest camp. The journey consumes food based on distance traveled. Along the path are optional berry bushes that can be foraged for extra food, but reaching them requires a detour that costs time.

## World layout (world units = u; hard-coded coordinates)

Use a right-handed coordinate system with `+Y` up. The ground is at `y = 0`.

- Terrain: forest floor spanning `x ∈ [0, 80]`, `z ∈ [0, 40]`, textured as dirt and grass.
- Starting point: `(5, 0, 20)` — the forest entrance, marked with a wooden trail sign reading `FOREST ENTRANCE` in English.
- Destination: `(75, 0, 20)` — the forest camp, marked with a visible tent and campfire within a 4 u radius clearing.
- Mandatory path distance (straight line): 70 u from start to destination.
- The explorer is free to roam anywhere within the terrain boundaries.

## Food system (persistent across rounds via localStorage)

The explorer begins the expedition with exactly **20 food units**. This is the total food supply for the entire multi-stage journey, and it persists between rounds.

Food consumption this round:
- **Base cost**: 3 food consumed when the explorer reaches the forest camp, calculated as `distance_to_camp / 25.0` where `distance_to_camp` is measured along the straight-line path (70 u ÷ 25 ≈ 3 food).
- Food is deducted the moment the explorer enters the camp trigger zone (within 4 u of position `(75, 0, 20)`).

Food storage:
- Store the current food value in `localStorage` under the key `"expedition_food"` as a JSON number.
- On load, read `localStorage.getItem("expedition_food")`. If the key exists and contains a valid number, use that value as the starting food. If the key does not exist (first time playing), initialize food to 20 and write it immediately.
- Update localStorage every time food changes (consumption, foraging).

## Berry bushes (optional resource gathering)

Place exactly 2 berry bushes in the forest at these fixed positions:

| Bush | Position | Food yield |
|---|---|---|
| Bush A | `(30, 0, 10)` | +1 food |
| Bush B | `(50, 0, 30)` | +1 food |

- Each bush is a recognizable cluster of leafy branches with visible red or blue berries, not a plain shape.
- The player forages from a bush by walking within 3 u of its center and pressing `E`. Foraging is instant: the bush's berries disappear, the food counter increases by 1, and a brief on-screen message reads `"+1 FOOD"`.
- Each bush can be foraged only once per round. Foraging the same bush again has no effect.
- A detour to both bushes adds roughly 30 seconds compared to walking the straight path.

## Explorer (player character)

Movement:
- `W` / `A` / `S` / `D` move the explorer on the ground plane at 4 u/s, interpreted relative to the camera's forward direction. The explorer model rotates to face the direction of travel.
- The explorer is clamped to the terrain boundaries and cannot leave the playable area.

Appearance:
- A recognizable human explorer: a distinct head, torso, two arms, two legs, and a visible backpack, rather than appearing as a plain box. The model must read as a three-dimensional person from any camera angle and must never be a flat image standing in for geometry.
- Secondary motion: the legs and arms swing in a walking cycle while moving and settle when stationary. The backpack sways slightly during movement.

Interaction:
- Press `E` within 3 u of a berry bush to forage (once per bush).

## Completion and transition

When the explorer enters the forest camp zone (distance ≤ 4 u from `(75, 0, 20)`):
- Deduct 3 food from the current total.
- Update localStorage with the new food value.
- Display an end screen showing:
  - Current leg: `LEG 1: FOREST COMPLETE`
  - Food consumed: `3`
  - Berries foraged: `X / 2`
  - Remaining food: `Y`
  - Message: `Press R to restart this leg.`
- The round is complete. Do not advance to the next leg (that will come in future rounds).

## Timer and HUD

- Time limit: 120 seconds, counting down from the moment the round starts.
- If time reaches 0 before reaching camp, show `TIME EXPIRED` and display the same stats screen with remaining food unchanged.
- HUD (on screen during play, in high-contrast legible text):
  - `Food: X` (current food, updated live)
  - `Time: X s` (countdown timer)
  - `Berries: X / 2` (number foraged this round)
  - `Distance to Camp: X u` (straight-line distance to destination)
- All HUD text must be readable against the forest floor.

## Flow and controls

- On load, show a title card reading **Expedition Survival** with a brief objective: `"Leg 1: Reach the forest camp. Starting food: 20."` and the control list (`WASD` to move, `E` to forage, `Enter` to start). Press `Enter` to begin immediately.
- Press `R` at any time to reset the current leg: restore food to its value at the start of this leg (20 for leg 1), reset the timer to 120 s, reset berry bushes to unforaged, and return the explorer to the starting position.
- Press `C` to clear localStorage and reset the entire expedition (food back to 20, all legs reset). Show a confirmation message `"Expedition reset."` on screen for 2 seconds.

## Camera

The camera follows the explorer from behind and above at a fixed offset of roughly 10 u back and 6 u up, smoothly interpolating toward its target position and look-at point to create a damped follow rather than a rigid lock. The camera always keeps the explorer and the terrain ahead visible. The camera must not suddenly flip, shake, clip through terrain or trees, or enter the explorer model. It stays above `y = 1` at all times.

## Art direction and scene dressing

Use a cohesive, naturalistic 3D art direction: dense forest greens, dappled sunlight filtering through a canopy, soft directional lighting, and clearly readable silhouettes for all interactive objects.

Dress the forest with 5–8 landmark props for navigation and atmosphere:
- Tall trees with recognizable trunks and leafy canopies scattered throughout the scene.
- Fallen logs, moss-covered rocks, and patches of ferns near the path.
- A wooden trail sign at the starting point reading `FOREST ENTRANCE`.
- A tent with a visible campfire (glowing embers or small flame) at the destination camp.
- Possibly a distant mountain or cliff visible through gaps in the trees for a sense of scale.

The exact layout, colors, and geometry of the props are up to you, but:
- Props must not intersect one another or block the mandatory path between start and destination.
- Visible seams and collision seams must agree: if a tree looks solid, the explorer cannot walk through it. If a rock looks solid, it blocks the explorer.
- Interactive objects (berry bushes, camp zone) must be visually distinct so the player can identify them at a glance.

## Scoring and grade

Final score, computed as:

```
score = remainingFood * 50
      + berriesForaged * 30
      + floor(timeRemaining) * 2
```

- Grade thresholds: `S` if score ≥ 1150, `A` if score ≥ 1000, `B` if score ≥ 850, otherwise `C`.
- Display the grade letter and score breakdown on the end screen.

## State export (for inspection, not gameplay)

Every frame, write the live state to `window.__arena_state` as a plain object with at least these fields:

```
{
  phase: "title" | "playing" | "complete" | "failed",
  currentLeg: 1,
  foodRemaining: <float>,
  timeRemaining: <float>,
  berriesForaged: <int>,
  distanceToCamp: <float>,
  explorerPosition: { x, y, z },
  score: <int>,
  grade: "S" | "A" | "B" | "C" | null
}
```

## Output requirements

- One self-contained `index.html`, playable by double-clicking from `file://`.
- Three.js loaded from `./assets/_shared/three/build/three.min.js`; no other external dependencies, no network access.
- No randomness: two reloads with the same localStorage state must produce identical behavior.
- All UI text in English.
