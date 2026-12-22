# COLOSSUS ASCENT — C9 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley and shrine, all four colossi and the gauntlet (constants excepted below), the two-mode cameras, the HUD, the shake economy, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round retunes three constants and removes the warning glow.

### Tuning (modify)

- Hanging drain rises from `4` to **`4.5`** per second — a 20-second hold now costs `90`, and the C5 worked example now totals about `606` (six platform rests).
- The charged-stab window lengthens from `2.0` to **`2.2`** s.
- The kneeler's kneel window shortens from `4` to **`3.5`** s — the bait-and-board gets tighter.

### Remove the Warning Glow (remove)

REMOVE the red pre-shake warning glow entirely, zero residue — reading a shake now means the colossus's wind-up animation and your memory of its rhythm. No toggle or key may bring the glow back.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
