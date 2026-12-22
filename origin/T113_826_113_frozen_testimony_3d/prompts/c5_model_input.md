# FROZEN TESTIMONY — C5 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the manor, all eighteen testimonies and the five mirror scenes, the deduction board with submission, collapse, and contradiction marker, the journal, cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round widens the board to the full table.

### The Full Table

The deduction board extends to six people × five slots — 19:00 through 20:20, thirty cells. Submission now scores `N/30`; the collapse threshold rises to `10` or more wrong cells in one submission. The three solved columns from the 18-cell stage can be **locked** with a toggle so stray drags cannot disturb them; locked cells refuse changes. Filling all thirty cells correctly plays the pre-case closed card ("CASE ONE CLOSED").

The full table is determined by the eighteen testimonies alone — the mirror scenes only corroborate cells the testimonies already settle, so no guesswork is required and no mirror is load-bearing. The one correct table, against which `N/30` is scored, is fixed:

| | 19:00 | 19:20 | 19:40 | 20:00 | 20:20 |
|---|---|---|---|---|---|
| butler | kitchen | hall | hall | kitchen | hall |
| lady | piano room | piano room | drawing room | drawing room | study |
| doctor | drawing room | study | study | piano room | piano room |
| maid | hall | kitchen | kitchen | garden | garden |
| guest | study | drawing room | drawing room | drawing room | garden |
| gardener | garden | garden | piano room | kitchen | kitchen |

Every cell of this table is entailed by the testimonies; a player who reads all eighteen can derive it without guessing.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
