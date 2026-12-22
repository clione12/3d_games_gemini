# FROZEN TESTIMONY — C9 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`H`, both cases with all testimonies and mirrors, the full board, submission and collapse, column locking, the movement checker, the final accusations and unfreezing, the journal, cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round retunes three constants and removes the contradiction marker.

### Tuning (modify)

- The movement checker's walking speed tightens from `1.2` to **`1.05`** units/s — every readout shifts (hall↔kitchen across the wings: `12/1.05 ≈ 11.4` s), so hypothesis routes get harder to excuse.
- The corridor mirrors drop from five scenes to **four** in **both** cases — case one loses its 19:40 scene (the lady toward the drawing room), case two loses its 19:40 scene (the gardener toward the kitchen). Both cases stay fully solvable: the mirrors only ever corroborated cells the eighteen testimonies already settle, so every one of the thirty cells is still derivable from testimony alone. What is lost is the cross-check, not the answer.
- The collapse penalty rises from `−20` to **`−25`** in the final scoring.

### Remove the Contradiction Marker (remove)

REMOVE the red-cross contradiction marker entirely, zero residue: dropping a token checks nothing — conflicts surface only through the submission count `N/30`. No toggle or key may bring the marker back. Both cases follow the same rule.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
