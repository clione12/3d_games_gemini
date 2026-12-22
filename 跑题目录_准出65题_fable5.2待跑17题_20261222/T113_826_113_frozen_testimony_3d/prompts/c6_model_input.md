# FROZEN TESTIMONY — C6 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the manor, testimonies, mirror scenes, the full 6×5 board with submission, collapse, locking, and the contradiction marker, the journal, cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the movement checker inside the board.

### The Movement Checker

Select any two adjacent-slot cells of the same person (room A at slot N, room B at slot N+1); the checker prints the walking time from A to B on the fixed manor map:

- walking speed `1.2` units/s; adjacent rooms on the same floor `4` units apart; hall↔kitchen across the wings `12` units; any floor change adds `8` s of stairs; garden↔any interior `6` units.

Every readout is hand-checkable (hall→piano room = stairs `8` s + corridor `6/1.2 = 5` s → `13` s). With 20-minute slots every real transition is feasible — the checker never overturns the truth; it exists to expose **hypotheses** whose implied route would take longer than the gap between two constraints. It displays the seconds plainly and interferes with nothing else on the board.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
