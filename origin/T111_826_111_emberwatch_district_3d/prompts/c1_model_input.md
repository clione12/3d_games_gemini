# EMBERWATCH — C1 Model Input

## Task

Create a polished 3D first-person firefighting game called **EMBERWATCH** using Three.js: a night street, one burning street-front room, a hose with a limited tank, and a deterministic grid fire you drown cell by cell.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory — the result must run by double-clicking it through `file://`.

Open on an English title card showing the game name and controls. Simulation is paused there; `Enter` starts the incident. `R` at any time performs a full reset back to the title card with the fire, tank, and clock restored.

### The Night Street

A cohesive, warm stylized 3D night scene, ember-orange against deep blue: a brick tenement rowhouse, its street-front corner shop burning behind glowing windows, a red fire engine parked at the curb (recognizable cab, body, ladder rack, and pump panel — never a plain box), two working street lamps, scattered crates and refuse, dark rooftops behind, a smoky moon. The exact layout, colors, and geometry are up to you.

### The Firefighter

First-person controls: `WASD` to move at 3.2 u/s (`Shift` 4.8), mouse to look with pointer lock, pitch clamped to ±85°. The camera glides without flipping, shaking, or clipping through walls, and never enters the player model. `C` toggles an external follow camera about 3.5 u behind and above — it shows a complete firefighter: helmet with brim, yellow turnout coat, air tank, boots, gloved hands holding a brass nozzle; a recognizable person with head, torso, and limbs, never a plain box and never flat images standing in for a model.

Secondary motion everywhere: the hose line sways and lags as you turn; the stream is a fan of ballistic droplets with splash bursts where it lands; flame tongues flicker and scale on deterministic sine waves of the game clock; smoke rises and drifts; the engine's beacons rotate; walking adds a subtle camera bob; looking down shows the coat, boots, and tank.

### The Burning Room and the Fire Grid (all numbers fixed)

The shop's floor is a 10×5 grid of 1×1 u cells, south-west corner at world (6, 0) — cells x 6–15, z 0–4. The entrance gap sits on the street wall at x=9. Fixed ignition: six FLAMING cells at x 8–10, z 1–2 (heat 60, burn timers 0) and ten SMOLDER cells ringing them — (7,1), (7,2), (11,1), (11,2), (8,0), (9,0), (10,0), (8,3), (9,3), (10,3) — each at heat 30, water 0.

Cell state machine (per-cell variables: state, heat clamped to [−40, 120], water, burn time):

- DRY → SMOLDER as soon as heat > 0.
- SMOLDER → FLAMING at heat ≥ 60.
- FLAMING → SMOLDER at water ≥ 150.
- SMOLDER → EXTINGUISHED when heat < 0 AND water ≥ 60.
- FLAMING → CHARRED when its accumulated flaming time reaches 45 s (the timer only advances while the cell is FLAMING).
- EXTINGUISHED and CHARRED are terminal.

In this incident the cells hold these states, and their heat and water change only through your hose.

### The Hose

Hold the left mouse button to spray. The stream leaves the nozzle at 12 u/s along the aim direction under gravity 10 u/s² — a visible droop: aimed level at a wall 5 u away it strikes about 0.87 u below the aim line. The cell under the stream cools at 20 heat/s and wets at 25 water/s. Hand checks: a flaming cell (heat 60) hosed continuously goes out in 6 s (water reaches 150, heat is long below 0 — a steam burst and the flames die); a smolder cell (heat 30) goes out in 2.4 s. Tank: 100 units, spraying drains 4/s (25 s of spray); at 0 the stream stops with an EMPTY banner. Stand within 2 u of the fire engine to refill at 25/s — empty to full in 4 s.

When no FLAMING or SMOLDER cell remains, show ROOM CLEAR with the extinguished and burned-out counts and the clock. Knocking all six flaming cells down before t = 45 s leaves BURNED OUT 0 — 36 s of hosing plus one 4 s refill still fits inside 45 s.

Visual-collision consistency: cells that render flame tongues are exactly the FLAMING cells; smolder cells render smoke only; extinguished and charred cells render neither; the visible splash sits on the cell actually being wetted. No invisible fire, no fake flames, no invisible walls.

### HUD, Audio, Determinism, State

HUD: tank gauge, spray indicator, live fire counts (flaming / smolder / extinguished / charred), incident clock, the heat and water of the cell under the stream, and a thermal view on `V` (flaming cells glow white-hot, smolder gray-hot). Synthesize all audio with the WebAudio API — no external files: a filtered white-noise hiss while spraying, a low flame roar that falls with distance to the nearest flaming cell, an SCBA breathing loop (inhale/exhale about every 4 s), and a steam burst when a cell goes out. `T` toggles a 12× time scale (12 simulation steps per rendered frame) for quick observation; it changes no rule.

Fully deterministic: fixed 1/60 s step, no randomness anywhere, identical inputs replay frame-identically. Every frame write the key state into read-only `window.__arena_state`: phase, clock, time scale, player position and facing, tank, spraying flag, camera mode, and every cell's state, heat, water, and burn time.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
