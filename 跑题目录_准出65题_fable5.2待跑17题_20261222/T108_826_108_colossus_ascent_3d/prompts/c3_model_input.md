# COLOSSUS ASCENT — C3 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley, the training colossus, the walker with its animated-skeleton attachment, stamina and sigils, the camera modes, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the shake economy.

### Shakes

While calm, a colossus shakes for `3` seconds every `25` s. Each sigil strike raises an agitation tier (max 3); in tier 1+ the interval shortens to every `15` s. Only living colossi shake; the training giant stays still. During a shake, grip drains `20`/s (replacing the passive hang drain) — anchor: three seconds of calm-phase shaking costs `60` stamina, so a full bar survives one shake with `40` left, and a half bar does not survive it. Releasing onto a stone platform before the shake keeps you safe (platforms don't shake); riding it out requires the budget. Two seconds before every shake, a red warning glow rims the grab-point lattice. The standing rule on every colossus: **while attached, zero relative slip between the player and the mount point; the world may lurch, the sword in your hand may not drift.**

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
