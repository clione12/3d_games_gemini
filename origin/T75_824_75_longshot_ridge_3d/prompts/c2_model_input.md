# Longshot Ridge — C2 Model Input

## Task

Continue developing the current **Longshot Ridge** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing ridge firing position and valley scenery, the fixed prone mouse-look aiming, the bolt-action rifle with its `0.6`-second bolt cycle, the simulated projectile ballistics at `300` m/s with gravity `9.8` m/s², the `4×` scope with its mil reticle, the breathing sway (`±1.2` mil / 4.0 s vertical, `±0.6` mil / 5.6 s horizontal) and the 4.0-second breath hold with its recovery rule, the nine fixed targets at 200/400/600 meters with the 3-shots-per-target and 10/8/5/2 ring scoring, the results board, the WebAudio sound set, Pause/Resume, Ready/Enter, `R` reset, the HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds a moving-target drill on a rail cart, with head/torso hit zones, and refines hit reporting.

### The Rail-Cart Drill

Add a straight rail track running east–west across the valley, crossing the range axis at the `400`-meter line. The track is `120` meters long, centered on the range axis, with visible rails, ties, and end buffers. A flatbed rail cart rides the track: a recognizable cart with a frame, four wheels that rotate as it moves, and a mounting pole — never a plain box. On the pole stands a humanoid target silhouette `1.7` meters tall with clearly distinct parts: a round head `0.30` meters in diameter above a torso plate `1.10` meters tall and `0.55` meters wide with cut shoulders, readable as head and torso from any angle.

The drill is toggled from the Ready screen: select the rail drill (key `M` from Ready) and press `Enter` to begin it instead of the static drill; key `1` still selects the static drill. The cart speed is chosen before starting with keys `7` / `8` / `9`, which set exactly `3`, `5`, or `8` m/s.

### Passes, Shots, and Moving-Target Scoring

Once the rail drill starts, the cart runs back and forth along the full 120-meter track at the chosen constant speed, reversing direction instantly at each buffer. The drill consists of exactly `5` passes; each pass begins when the cart leaves a buffer and ends when it reaches the opposite buffer. During each pass the player may fire exactly `3` shots at the cart; unused shots do not carry over. The static drill's ring scoring does not apply to the cart — instead, hit zones are: a bullet striking the head scores `10`, the torso scores `5`, the cart body or pole scores `0`, and a complete miss scores `0`. Hits are judged against the cart's actual simulated position at the moment the bullet arrives — because the bullet takes real time of flight to arrive (about `1.33` seconds at 400 meters), the shooter must aim ahead of a moving cart by roughly speed × time of flight to hit.

After all 5 passes, the drill freezes into the same results board style: per-pass hits with zone breakdown, totals for head hits, torso hits, misses, and the drill score. `R` returns to the exact initial Ready state.

### Refined Hit Reporting

For every shot in both drills, the HUD briefly flashes an impact report line: range in meters, vertical deviation and horizontal deviation of the impact from the aim point in meters (signed, up/right positive). `window.__arena_state` additionally reports: the rail drill's current speed setting, pass number, cart position and direction, per-pass shot results with hit zone (head/torso/cart/miss), and for every shot the impact's vertical and horizontal deviation from the aim line at the impact plane. The object stays read-only and must never change gameplay.

The static drill, ballistics, sway, breath, ring scoring, and all other existing behavior remain unchanged. All timings, speeds, and scores are hardcoded; every reload behaves identically.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
