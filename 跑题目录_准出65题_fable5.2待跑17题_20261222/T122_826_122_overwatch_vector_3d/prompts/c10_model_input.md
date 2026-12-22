# OVERWATCH VECTOR — C10 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`/`T`/`G`, the scope and every system on the C9 constants (drones 8.8, jamming 75 s, burn 4.4, no lead-point circle), the ten-wave campaign with feints, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds the campaign score.

### The Battle Ledger (bind)

After the campaign, `Tab` opens the ledger:

`Score = kills × 100 (14 = 1400) + HVT survived 400 + zero-leak bonus 200 − leaks × 100`

Rating: **S ≥ 1300 / A ≥ 1000 / B ≥ 750 / C**. Worked anchors: 14 kills + HVT alive + 2 leaks = 1600 → S; 14 kills + HVT alive, clean = 2000 → S; 9 kills + HVT alive + 1 leak = 1200 → A; 8 kills + HVT lost, clean = 800 → B; 7 kills + HVT lost + 1 leak = 600 → C. A drone downed while feinting still counts as a kill — the ledger pays for fallen metal, not judgment. The screen lists each line with its value. `R` from the ledger performs the master reset back to the title card.

Extend `window.__arena_state` with every ledger line item.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
