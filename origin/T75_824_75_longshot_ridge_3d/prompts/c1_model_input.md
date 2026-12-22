# Longshot Ridge — C1 Model Input

## Task

Create a polished 3D sniper marksmanship simulator called **Longshot Ridge** using Three.js.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### The Ridge and the Valley

The player lies prone at a fixed firing position on a granite ridge, looking north across a wide mountain valley. Build the firing position as a recognizable sniper hide: sandbag rest, rolled sleeping mat, spare ammunition boxes, a few tufts of dry grass — never a plain box. Across the valley floor sits the firing range: three parallel target lines at exactly `200`, `400`, and `600` meters downrange (measured from the firing position), each line carrying three fixed steel targets spaced `40` meters apart, centered on the valley axis. Each target is a circular steel plate `1.7` meters in diameter on a wooden post, painted with clearly distinguishable concentric rings, tilted slightly back like a real range plate. Dress the valley with an earth impact berm behind the 600-meter line, range distance marker boards reading "200", "400", "600", scattered pine clusters, a shallow stream, scree fields on the ridge flanks, and snow-capped peaks on the horizon. The exact layout, colors, and geometry of the dressing are up to you. Use a cohesive, cold steel-blue mountain-military art direction: granite, snow, olive drab, and pale dawn sky.

Keep secondary motion alive in the scene: the rifle in view recoils visibly on every shot and its bolt animates when cycled; grass tufts and pine tops sway gently; thin mist drifts along the stream. All such motion is fixed-pattern animation — never randomized.

### The Rifle, Ballistics, and Controls

The rifle is a bolt-action marksman rifle. The player cannot move: aiming is mouse-look only (Pointer Lock), rotating the view from the fixed prone position. Controls:

- Mouse: aim. Left click: fire one round.
- `V`: toggle the telescopic sight.
- `F`: cycle the bolt after a shot; the rifle cannot fire again until the `0.6`-second bolt cycle completes.
- Hold `Shift`: hold breath (see below).
- `Enter`: start from the Ready screen. `R`: from the results board, return to the exact initial Ready state. `P`: pause/resume.

Every fired bullet is a simulated projectile, not a raycast result: it leaves the muzzle at a hardcoded muzzle speed of `300` m/s along the exact aim direction and is integrated step by step under gravity `g = 9.8` m/s² acting straight down, with no drag and no randomness. The bullet drops as it flies, so a shot aimed dead-center at a distant target lands low: at `400` meters the time of flight is `400/300 ≈ 1.33` seconds and the bullet falls `½·9.8·1.33² ≈ 8.7` meters. Bullets that strike a target plate score; bullets that hit ground or berm kick up a small dirt puff. Impacts are judged against visible surfaces exactly: a plate's scoring surface is its visible disc and terrain hits land where the ground is visibly struck — visible surfaces and hit-test surfaces must always agree, with no invisible collision volumes. Synthesize all sound with WebAudio — a sharp rifle crack on firing, a metallic bolt clack, a steel ping on plate hits, a soft thud on ground impacts. No external audio files.

### The Scope

The telescopic sight gives exactly `4×` magnification (the field of view narrows by a factor of 4, e.g. from 70 degrees unscoped to 17.5 degrees scoped). While scoped, the view is framed by a dark circular vignette and carries a fixed **milliradian (mil) reticle**: a center crosshair, vertical stadia marks below the crosshair spaced every `0.5` mil, and horizontal stadia marks left and right spaced every `1` mil, where 1 mil subtends 1 meter at 1000 meters. The reticle is drawn as a fixed overlay and stays perfectly steady relative to the view. Unscoped aiming shows the rifle model at the lower right of the view with no reticle.

### Breathing and Hold Breath

While the rifle is held, the aim point sways with fixed hardcoded parameters on top of the player's mouse aim: a vertical sway of `±1.2` mil amplitude with a `4.0`-second sine period, plus a horizontal sway of `±0.6` mil amplitude with a `5.6`-second sine period. Both sway phases start at exactly zero the moment the drill begins, so identical play reproduces identical sway. Holding `Shift` holds the breath: the sway freezes completely at its current offset for as long as it is held, up to a hard limit of `4.0` seconds. A breath meter on the HUD shows remaining hold time. When the limit is reached (or the key is released after any hold), the breath recovers: while recovering, sway amplitude doubles for `2.0` seconds and `Shift` has no effect; after recovery, normal sway resumes.

### Scoring Drill and Results

On `Enter`, the drill begins: all nine targets are live. Each target allows exactly `3` shots; once a target's three shots are spent it locks (its plate dims slightly) and further hits on it score nothing. Ring scores are hardcoded by distance of the impact from the plate center: within `0.2` m = `10`, within `0.5` m = `8`, within `0.85` m = `5`, on the plate otherwise = `2`; a shot missing the plate entirely scores `0`. The drill ends when all 27 shots have been fired; the game then freezes into a **results board** listing, for each of the nine targets, its three ring scores and its subtotal, plus a grand total. The board must be readable without scrolling. `R` on the board restores the exact initial Ready state.

### Camera, Ready, HUD, Determinism, and State Export

The camera is the player's view from the prone position: mouse-look rotation only, no positional movement. It must never flip, shake abnormally, or clip through the sandbags or terrain. The scene must stay readable at all ranges: targets must be visible (small) unscoped and clearly resolvable through the 4× sight.

Open in a fully frozen Ready state with the English title, the controls list, and **"Press Enter to Begin"**. The English HUD shows: total score, shots remaining on the current target row summary, muzzle speed in m/s, the breath meter, and bolt status (READY / CYCLING). While paused, everything freezes — sway, timers, animations — and all input except `P` is ignored.

All positions, timings, ballistics, and scores are hardcoded constants: every reload of the same build plays identically, and identical input produces identical shot outcomes. Every frame, write a read-only debugging object `window.__arena_state` containing at least: phase, drill time, score, shots fired, remaining shots per target, ring scores per target, muzzle speed, breath remaining, sway on/off, and the last shot's fire time, aim direction, impact position, impact range in meters, vertical drop from the aim line in meters, and which target (if any) was hit with its ring score. This object must never change gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
