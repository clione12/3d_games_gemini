# FROZEN TESTIMONY — C10 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`H`, both cases on the C9 constants (checker 1.05, four mirror scenes, no contradiction marker, collapse penalty 25), the full board, submission, locking, the movement checker, the accusations and unfreezing, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds the detective agency score.

### The Agency Ledger (bind)

`Tab` outside the board opens the ledger:

`Score = cases solved × 400 (two = 800) + zero-collapse bonus 200 − collapses × 25 − wrong cells accumulated × 5`

The wrong-cell count sums every submission's wrong cells across both cases, including those before a collapse reset. Rating: **S ≥ 950 / A ≥ 780 / B ≥ 640 / C**. Worked anchors: both cases, zero collapses, zero wrong cells = 1000 → S; both cases, one collapse, no wrong cells = 775 → A; both cases, ten wrong cells = 750 → B. The screen lists each line with its value. `R` from the ledger performs the master reset — both cases, journals, and counters all clear back to the title card.

Extend `window.__arena_state` with every ledger line item.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
