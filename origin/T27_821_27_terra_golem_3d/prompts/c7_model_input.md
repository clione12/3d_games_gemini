# Terra Golem — C7 Model Input

## Task

Continue developing the current `index.html`. Do not rebuild a different game. Unless changed below, preserve every existing system: the 48×48 terrain grid with Q/E sculpting, mana costs, 1.2-second wind-up, 0.8-second recovery and heartstone refusal; the deterministic water simulation with flow rates and split-halves; both waterwheels and mills; the bloomable plots with watering and wilt rules; the five sprites with their 120-second day, walkability, live re-routing, stranding refusal, flood panic and lava loss; the 180-second rain cycle with 6 storm drains; the lava simulation, obsidian forging and the vault; all banners; the golem, camera, HUD, R reset, and `window.__arena_state`.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`, with no network requests.

This round binds the year into one told story: a three-act Seasons Campaign with a final Reckoning.

## Campaign structure

- Replace the Ready screen with a campaign menu: "SEASONS CAMPAIGN" (Enter) and "FREE GARDEN" (F). Free Garden is exactly the existing sandbox with everything active.
- The campaign plays three acts in sequence on the same island, each act starting from a checkpoint snapshot. At the start of every act (and every retry), the rain and eruption calendars restart from zero act time. Between acts, show an act-complete screen with that act's stats; Enter continues. If an act is failed, show the failure reason; Enter retries that act from its checkpoint — never from Act I.

## Act I — Spring Waters (no rain, no eruptions)

- Goal within 240 seconds: all three plots bloomed, both wheels at speed 2 simultaneously for 10 continuous seconds, and all five sprites completing one full day loop. Fail if the timer expires or a sprite is lost.

## Act II — Summer Floods (rain active, no eruptions)

- Starts from the Act I end state. The act lasts exactly two storm cycles (360 seconds). Goal: end the act with no sprite lost and at least two plots bloomed at the final whistle; wilted plots may be re-bloomed within the act. Fail on any sprite lost.

## Act III — The Burning (rain and eruptions both active)

- Starts from the Act II end state. The act lasts exactly 520 seconds, spanning the act's first two eruption windows. Goal: finish with no sprite lost, both wheels alive, at least 6 obsidian tiles forged, and the vault opened. Fail on any sprite lost or a wheel destroyed.

## Duty of the gardener

No sprite may ever be stranded with no walkable path to its home. This holds in every act and in Free Garden, with the same refusal rule and live re-routing.

## The Reckoning

- Throughout the campaign, tally these live (visible in a slide-out panel on Tab): sprites alive, plots currently bloomed, total blooms earned, total wilts suffered, cumulative waterwheel revolutions (integrate wheel speed over time), obsidian tiles forged, sprites lost, and casts refused (mana + heartstone + stranding, each also listed separately).
- When Act III is won, show the "RECKONING" screen: all tallies above, a final grade from A to D by fixed thresholds — A: zero sprites lost and zero wilts; B: zero sprites lost; C: one sprite lost; D: otherwise — and a "THE GARDEN LIVES" line under the grade.

## Regression sweep

Everything must still work in Free Garden exactly as before: sculpting economics, water and lava physics, obsidian forging, wheels, plots, sprites, weather and eruption calendars, banners, R reset, and the full `window.__arena_state` export.

## State export

Extend `window.__arena_state` with `campaign` (mode, act, actTime, actGoalsMet), and `reckoning` (all tallies listed above).

The world, timings, and simulation must remain identical on every load. Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
