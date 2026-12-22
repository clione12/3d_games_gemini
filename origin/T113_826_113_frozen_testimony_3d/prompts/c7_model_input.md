# FROZEN TESTIMONY — C7 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the manor, the board, submission, collapse, locking, the contradiction marker, the movement checker, the journal, cameras, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round adds the second case — "The Night of the Blue Earring".

### Case Two

`H` swaps the manor to a different frozen night — **The Night of the Blue Earring**. Same six rooms, same six people, a new truth table, a new set of eighteen testimonies, and five new mirror scenes. The board resets to an empty 6×5 with its own independent collapse counter; the first case's journal stays readable behind a case tab, and reopening case one lets you re-solve it unchanged, on its own untouched evidence.

### The Second Night's Eighteen Testimonies (fixed, exact text)

The first twelve settle 19:00, 19:20 and 19:40 (`18/18` on those three slots); all eighteen settle the full thirty cells.

1. A single earring clasp on the drawing-room rug at 19:00 — **only the lady** was in the drawing room at 19:00.
2. The same wine cork under the kitchen dresser, dusted at 19:20 and still there at 19:40 — the **butler** was in the kitchen at 19:20 **and had not left by 19:40**.
3. A glove left on the piano at 19:20 and its pair beside it at 19:40 — the **doctor** was in the piano room at 19:20 **and** at 19:40.
4. The hall runner rucked at 19:20 and a chair pushed back in the study — the **maid** was in the hall at 19:20 and the **guest** in the study at 19:20.
5. Burnt letter ash in the study grate at 19:40, and greenhouse mud on the garden steps — the **lady** was in the study at 19:40 and the **maid** in the garden at 19:40.
6. Pruning twine cut in the garden at 19:20 and a crate set down in the kitchen at 19:40 — the **gardener** was in the garden at 19:20 and in the kitchen at 19:40.
7. Cat fur on the piano bench at 19:00 — the **guest** was in the piano room at 19:00.
8. A dropped pen beside the study desk at 19:00 — the **doctor** was in the study at 19:00.
9. The hall lamp already lit at 19:00 — the **butler** was in the hall at 19:00.
10. Flour on the kitchen block at 19:00 — the **maid** was in the kitchen at 19:00.
11. A watering can filled at 19:00 — the **gardener** was in the garden at 19:00.
12. The drawing-room cushion undisturbed from 19:00 through 19:20, and a second wine glass carried in at 19:40 — the **lady did not leave the drawing room between 19:00 and 19:20**, and the **guest** was in the drawing room at 19:40.
13. The drawing-room decanter drawn at 20:00 and still out at 20:20 — the **butler** was in the drawing room at 20:00 **and had not left by 20:20**.
14. The study blotter still damp from 19:40 through 20:00 — the **lady did not leave the study between 19:40 and 20:00**.
15. Greenhouse mud tracked in one direction only from 19:40 through 20:20 — the **maid did not leave the garden between 19:40 and 20:20**.
16. A kettle set on the kitchen range at 20:00 and the hall bolt drawn at 20:20 — the **doctor** was in the kitchen at 20:00 and in the hall at 20:20.
17. The visitors' book signed in the hall at 20:00 and the piano lid raised — the **guest** was in the hall at 20:00 and the **gardener** in the piano room at 20:00.
18. At 20:20 the piano stool was warm, the kitchen door stood ajar, and a chair was drawn up to the study desk — the **lady** was in the piano room, the **guest** in the kitchen, and the **gardener** in the study.

### The Second Night's Truth Table (fixed; `N/30` is scored against exactly this)

| | 19:00 | 19:20 | 19:40 | 20:00 | 20:20 |
|---|---|---|---|---|---|
| butler | hall | kitchen | kitchen | drawing room | drawing room |
| lady | drawing room | drawing room | study | study | piano room |
| doctor | study | piano room | piano room | kitchen | hall |
| maid | kitchen | hall | garden | garden | garden |
| guest | piano room | study | drawing room | hall | kitchen |
| gardener | garden | garden | kitchen | piano room | study |

Every cell above is entailed by the eighteen testimonies; a player who reads them all can derive the table without guessing.

### The Second Night's Five Mirror Scenes (fixed)

Same rule as case one — each tableau shows that person moving toward the room they occupy in that slot, and only corroborates what the testimonies already settle:

- 19:00 — the doctor stepping toward the study stairs.
- 19:20 — the maid crossing toward the hall.
- 19:40 — the gardener carrying a crate toward the kitchen.
- 20:00 — the guest walking toward the hall.
- 20:20 — the lady moving toward the piano room.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
