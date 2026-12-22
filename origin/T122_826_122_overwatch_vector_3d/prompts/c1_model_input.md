# OVERWATCH VECTOR — C1 Model Input

## Task

Create a polished 3D air-command game called **OVERWATCH VECTOR** using Three.js: you fly the radar plane "Overwatch" outside the battle box, and fight the war entirely by vectoring two fighters over a deterministic radar scope.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory — the result must run by double-clicking it through `file://`.

Open on an English title card showing the game name and controls. Simulation is paused there; `Enter` starts the patrol; `R` at any time performs a full reset. Holding `T` fast-forwards the clock ×12 with commands locked.

### The Scope

Two views share the screen, and `C` toggles which one is emphasised.

**The scope** covers a `200 × 200` unit airspace top-down: a rotating sweep line, fading trail history per blip, range rings, and the four corner gates marked on the edge.

**The world view** is a real 3D airspace rendered over the same coordinates — not a picture of one. Every aircraft is a recognizable machine from every angle, never a plain box and never a flat silhouette or billboard standing in for a model:

- Your AWACS: a wide-body airliner shape — fuselage, two swept wings with engine nacelles slung under them, a tailplane, and the rotodome disc riding above the spine. It patrols a racetrack circuit at `(0, −110)`, outside the box, unarmed and untouchable.
- The fighters, callsigns 1 and 2: delta-winged jets with a canopy bubble, twin tailfins, and a visible exhaust nozzle. They start at `(−30, 0)` and `(30, 0)` on layer 2.
- Drones: slimmer swept-wing airframes in a hostile colour, distinct in silhouette from your fighters at any angle.
- Missiles: a slender body with fins, leaving a fading smoke trail.

Secondary motion everywhere: the rotodome rotates at a constant rate, fighters bank into every turn and level out when the turn ends, exhaust nozzles glow brighter under acceleration, missile trails widen then fade, and the four altitude layers read as visibly separated shelves — an aircraft climbing between them is seen to climb.

The scene is a high-altitude daylight airspace: a haze-blue sky, a cloud deck far below on fixed drift paths, and a curved horizon. The exact look, colors, and geometry are up to you; keep one cohesive, cool military-technical stylized 3D art direction — grey airframes, hazard-orange hostiles, phosphor-green scope.

Cameras: the world view rides above and behind the selected aircraft, interpolating smoothly; it must never suddenly flip, shake, clip through any airframe or the cloud deck, or enter a model. Radar tags map one-to-one to entities — shapes and colors never confuse type or layer, and the tag a player clicks is exactly the aircraft that answers.

### Commands (fixed)

Click a friendly blip to select it; the command panel offers:

- `VECTOR` — click any scope point; the fighter turns toward it at `15°/s` and flies straight at `10` units/s.
- `ALT` — climb/descend one of four altitude layers (each change takes `10` s).
- `HOLD` — circle a 0.5-unit radius.

One drone target flies a fixed straight line from `(−80, 40)` toward the sector center at `8` units/s on layer 2. Selecting a fighter and then the drone issues `ENGAGE`: the fighter flies to intercept and, within `15` units, automatically fires one missile. Each fighter carries 4 missiles and 100 fuel units (drain shown on the strip).

The opening patrol: three drones enter one after another on this same line, `40` seconds apart. A drone crossing within `10` units of the sector center undestroyed is a leak — the third leak ends the patrol with a `SECTOR LOST` card, while downing all three shows `PATROL HELD` with the missiles you spent. `Enter` re-runs the patrol from the same start state; `R` returns to the title card.

### HUD, Audio, Determinism, State

HUD: selected-fighter strip (fuel / missiles / layer). Radar tags map one-to-one to entities — shapes and colors never confuse type or layer. Synthesize audio with WebAudio — radio chirps on accepted commands, a launch whoosh, a soft warning tone. Fully deterministic: no randomness, fixed `1/60` s step, identical inputs replay frame-identically. Every frame write the key state into read-only `window.__arena_state`: every aircraft's position/layer/fuel/missiles, the command history, and shot records.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
