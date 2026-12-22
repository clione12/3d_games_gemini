# COLOSSUS ASCENT — C8 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley and shrine with bestiary and compass, all four colossi with their exposure conditions, the shake economy, stamina/sigils, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds the gauntlet.

### The Gauntlet

Enter the portal for the four-colossus gauntlet: walker → kneeler → armored → swimmer, in order, each keeping its own rules, HP, and shake tables (no crosstalk). A total clock runs with per-colossus splits on the HUD. Dying returns you to the shrine and zeroes the clock. The standing rule holds across all four in one run: **while attached, zero relative slip between the player and the mount point; the world may lurch, the sword in your hand may not drift.** Finishing plays the total-and-splits banner.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
