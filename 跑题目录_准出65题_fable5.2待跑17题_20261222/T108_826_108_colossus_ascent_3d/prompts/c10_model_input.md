# COLOSSUS ASCENT — C10 Model Input

## Task

Continue developing the existing ./index.html game. Do not rebuild a different game. Unless changed below, preserve the following existing systems: the title card/Enter/`R`, the valley and shrine, all four colossi and the gauntlet on the C9 constants (4.5 drain, 2.2 s stab, 3.5 s kneel, no warning glow), the two-mode cameras, the HUD, WebAudio, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round binds the hunter ledger.

### The Hunter Ledger (bind)

After a gauntlet, `Tab` opens the ledger:

`Score = colossi slain × 200 (4 = 800) + time bonus max(0, 600 − gauntlet seconds) + deathless bonus 100 − throws × 30 − prayers × 10`

The time bonus applies only to a completed four-colossus gauntlet; an abandoned run (death or leaving) scores no time bonus. Rating: **S ≥ 1100 / A ≥ 900 / B ≥ 700 / C**. Worked anchors: four slain at 300 s, deathless, clean = 1200 → S; four at 380 s, deathless, one throw = 1090 → A; four at 560 s, deathless, three throws and two prayers = 830 → B; died on the fourth colossus (three slain, one throw) = 570 → C. The screen lists each line with its value. `R` performs the master reset back to the title card.

Extend `window.__arena_state` with every ledger line item.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
