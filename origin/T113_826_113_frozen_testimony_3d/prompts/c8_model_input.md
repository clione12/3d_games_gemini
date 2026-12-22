# FROZEN TESTIMONY — C8 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`H`, both cases with their testimonies and mirrors, the full board, submission, collapse, locking, the contradiction marker, the movement checker, the journal, cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the final accusations and the unfreezing.

### The Accusation

Solving a case's 30/30 unlocks its **final accusation**: two fixed dropdown questions — case one asks "Who broke the vase?" (answer: the guest) and "Who took the pocket watch?" (answer: the doctor); case two asks "Who lost the blue earring?" (answer: the maid) and "Who snuffed the study candle?" (answer: the gardener). Answering both correctly plays the unfreezing: time resumes — the six people animate out of their frozen poses in a short scripted sequence, and a truth-recap scroll lists the solved timeline against the truth table. A wrong pick only shows "ACCUSATION ERROR" and lets you choose again — no collapse, no penalty.

After the unfreezing you may still press `H` to review either case freely.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
