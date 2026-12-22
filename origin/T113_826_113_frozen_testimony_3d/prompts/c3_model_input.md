# FROZEN TESTIMONY — C3 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the frozen manor, the twelve testimonies and journal, the 6×3 deduction board with submission and collapse rule, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the last six testimonies — co-presence and chain constraints covering the two late slots — and the contradiction marker. With all eighteen collected, every one of the thirty cells follows from the testimonies alone.

### The Last Six

13. Two place settings laid in the kitchen at 20:00 — the **butler and the gardener** were both in the kitchen at 20:00.
14. A chessboard mid-game in the drawing room at 20:00 — the **lady and the guest** were both in the drawing room at 20:00.
15. One trail of footprints crossed the garden at 20:00 and no new prints lay over it at 20:20 — **only the maid** was in the garden at 20:00, and she **had not left it by 20:20**.
16. The piano lid was closed at 20:00 and the bench was still warm at 20:20 — **only the doctor** was in the piano room at 20:00, and he **had not left it by 20:20**.
17. The front bolt was drawn at 20:20 and the kitchen range was still hot — the **butler** was in the hall at 20:20 and the **gardener** in the kitchen at 20:20.
18. A candle nearly burnt out in the study at 20:20, and the garden door swinging on its hinge — the **lady** was in the study at 20:20 and the **guest** in the garden at 20:20.

### The Contradiction Marker

When a token is dropped into a cell, the board checks it against every **collected** testimony: a placement contradicting a collected constraint instantly draws a red cross on that cell. Placements consistent with all collected evidence draw nothing. The marker only reads evidence you have already found.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
