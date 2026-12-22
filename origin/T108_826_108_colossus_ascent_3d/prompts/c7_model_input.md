# COLOSSUS ASCENT — C7 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley, the training colossus, the walker, the shake economy, the kneeler, the armored colossus, the sand swimmer, stamina/sigils, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round opens the shrine properly.

### The Shrine

The central shrine now works: `E` prays to full HP and saves your kill progress. A bestiary wall shows the four colossi as silhouettes with struck-through marks for those defeated and a one-line exposure hint each (kneel window / plate order / surfacing window). A compass rose points toward the four colossi. Defeating all four opens a portal set piece — the gauntlet entrance.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
