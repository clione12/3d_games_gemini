# FROZEN TESTIMONY — C2 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the frozen manor and its six people, the six examinable testimonies and journal, the sample question, the cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the deduction board and six more testimonies.

### The Board

`Tab` opens the deduction board: a grid of six people × the first three time slots (19:00 / 19:20 / 19:40), each cell taking room tiles — drag a person's token into cells; a cell may hold several people or none. Six further testimonies are now examinable. Together with testimony 1 they pin the whole 19:00 column, and they close out 19:20 and 19:40 as well — after these twelve the first three slots are fully determined, so a correct board scores `18/18`:

7. A coat over the study chair at 19:00 — the **guest** was in the study at 19:00.
8. The drawing-room hearth already lit at 19:00 — the **doctor** was in the drawing room at 19:00.
9. Prep underway on the kitchen block at 19:00 — the **butler** was in the kitchen at 19:00.
10. The welcome mat turned at 19:00 — the **maid** was in the hall at 19:00.
11. Pruning shears left out at 19:00 — the **gardener** was in the garden at 19:00.
12. The housekeeper's day-book logs three details: the piano stool still drawn out at 19:20, the guest's shawl over a drawing-room chair at 19:20, and soil crumbs swept from the piano-room floor at 19:40 — the **lady** was in the piano room at 19:20, the **guest** in the drawing room at 19:20, and the **gardener** in the piano room at 19:40.

### Submission

A SUBMIT button scores the filled 18 cells: it shows only "`N/18` correct" — never which cell is wrong. If 6 or more cells are wrong, the board collapses (a shuffle animation, the board resets, a collapse counter ticks up). The journal shows each collected testimony as a clickable constraint card that highlights its board row and column.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
