# Vertical Limit — C4 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, "The Ramp" with its 20-hold table and STRONG/NORMAL/WEAK classes, strong-hold resting at `+4`/s, weak holds crumbling at `3` s and re-forming at `20` s, Checkpoint A (`y=6.0`) and Checkpoint B (`y=10.6`) with the fall-respawn-to-highest-platform-below rule, chalk bags (`3` per attempt, `C` to use, `5` s of halved drain), the base and summit ledges, the climber figure, the `F`/`J` hand toggles with `0.8` m reach, the one-hand pendulum swing physics, `S` step-off and `Space` mantle, the stamina drains, TOP OUT settlement and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round bolts a **second, harder route** onto the wall and teaches the climber to **fling** — releasing a fully-pumped swing to throw the body across gaps too wide to reach any other way.

### The Fling

The pendulum already lets the climber swing on a single held hand. Formalize and extend it with a hardcoded momentum rule:

- The swing amplitude is capped at `60°`. Holding `A`/`D` keeps pumping up to that cap.
- When the climber hangs by **one hand** and the player releases that hand while the swing amplitude is at least `50°`, the climber does **not** simply fall. Instead the body **flings**: it launches horizontally toward the side the swing is displaced (`sign` of the swing angle) at a fixed `4.0` m/s, plus an upward kick of `1.5` m/s. Gravity then applies normally.
- During a fling, the grab reach of both free hands extends from `0.8` m to `1.6` m. Pressing `F` or `J` during the fling attempts a grab with that hand at the extended reach. A successful grab leaves the climber hanging one-handed from the new hold.
- The fling window ends after `1.2` seconds or the instant the body drops `0.5` m below its launch height, whichever comes first. If nothing is grabbed by then, the climber falls as usual.
- Releasing a one-hand hang at amplitude below `50°` still just drops the climber. Releasing a hand while the other still holds never flings.

So the traversal for wide gaps is: hang one-handed, pump `A`/`D` to at least `50°` toward the next hold, release, and grab mid-flight. A small on-screen arc or motion trail during the fling must make the launch readable.

### The Second Route — "The Pendulum"

Add a second route to the right of The Ramp: a steeper, more exposed face carrying exactly `16` hardcoded holds (never randomized), with much wider lateral spacing so that the fling is mandatory. Coordinates `(x, y)` in meters:

| Hold | x | y | Class | | Hold | x | y | Class |
|---|---|---|---|---|---|---|---|---|
| 1 | 2.4 | 1.4 | STRONG | | 9 | 2.0 | 7.7 | NORMAL |
| 2 | 3.6 | 1.4 | STRONG | | 10 | 4.0 | 8.6 | WEAK |
| 3 | 1.9 | 2.3 | WEAK | | 11 | 1.9 | 9.5 | NORMAL |
| 4 | 4.1 | 3.2 | NORMAL | | 12 | 4.1 | 10.4 | STRONG |
| 5 | 2.0 | 4.1 | NORMAL | | 13 | 2.0 | 11.3 | WEAK |
| 6 | 4.0 | 5.0 | WEAK | | 14 | 4.0 | 12.2 | NORMAL |
| 7 | 1.9 | 5.9 | STRONG | | 15 | 2.6 | 13.1 | WEAK |
| 8 | 4.1 | 6.8 | WEAK | | 16 | 3.4 | 13.8 | STRONG |

The consecutive holds sit roughly `2.2` m apart laterally — beyond the `1.41` m a normal swing-plus-reach can cover but inside the `1.6` m fling reach, so each transition must be a committed fling. Class rules are identical to The Ramp: STRONG rests `+4`/s two-handed, WEAK crumbles `3` s after touch and re-forms `20` s later.

Give The Pendulum its own standable platforms:
- The shared **base ledge** at `y = 0` serves as its start.
- One **checkpoint platform** at `y = 7.0`, spanning `x ∈ [2.4, 4.2]`, protruding `0.8` m, same bolted-portaledge look with a red pennant.
- A **summit ledge** at `y = 14.4`, a flat shelf capping The Pendulum. Mantling onto it tops out this route.

Falls on The Pendulum respawn on the highest platform at or below the fall point among the base ledge and the `y = 7.0` checkpoint. Chalk bags, stamina drains, and all existing rules apply to this route unchanged.

### Route Selection

At the Ready state, pressing `1` selects **The Ramp** and pressing `2` selects **The Pendulum**; the Ready screen and HUD state which route is selected. Enter begins the selected route from its start. Each route keeps its own independent hold/crumble/chalk state; selecting a route on the Ready screen resets that route's holds to their initial condition. The TOP OUT settlement shows which route was topped.

### HUD and State

The HUD keeps all existing rows and adds the selected-route name and a small fling indicator that lights while the climber is mid-fling. `window.__arena_state` additionally reports `routeId` (`1` or `2`), `flingActive` (boolean), `flingTimeRemaining`, and `lastReleaseAmplitudeDegrees`. The object stays read-only and must never change gameplay.

All hold positions, the fling constants, and route geometry remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
