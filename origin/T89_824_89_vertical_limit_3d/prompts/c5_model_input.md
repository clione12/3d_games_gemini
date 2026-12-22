# Vertical Limit — C5 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, "The Ramp" (20 holds) and "The Pendulum" (16 holds) with all STRONG/NORMAL/WEAK class behavior, strong-hold resting, weak-hold crumble/re-form timers, the fling rule (`50°` release threshold, `4.0` m/s launch, `1.5` m/s upward kick, `1.6` m fling reach, `1.2` s window), all checkpoint platforms and the fall-respawn-to-highest-platform-below rule, chalk bags, route selection with `1`/`2`, step-off and mantle verbs, the current stamina drain rates, TOP OUT settlement and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round unlocks a **third route** whose signature is **dynamic holds** — grips mounted on swinging arms that sweep back and forth on a fixed schedule, so every catch is a timing problem.

### Dynamic Holds

A dynamic hold is a grip knob at the end of a visible rigid arm bolted to the rock. The arm sweeps the grip horizontally back and forth forever on a hardcoded sinusoid — never randomized, driven by the current route's run clock `t` (seconds since that route started):

`gripX(t) = anchorX + 0.9 × sin(2π·t / 2.4 + φ)`

Every dynamic hold has amplitude `0.9` m and period `2.4` s; each carries its own hardcoded phase `φ` listed below. Render the anchor bolt, the arm, and the grip knob so the sweep is readable from any camera angle; a faint arc marking the sweep path on the rock helps.

Grabbing rules:
- A dynamic hold is grabbed exactly like a static one: it must be within `0.8` m of the body center (or `1.6` m during a fling) at the moment of the press, measured to the grip's **current** moving position. Because the grip moves, the grab is a timing window.
- While a hand holds a dynamic hold, the hand rides the grip. For a one-hand hang on a dynamic hold, the pendulum pivot moves with the grip; the swing equation gains the pivot's horizontal acceleration as forcing: `θ'' = −(9.8/0.7)·sinθ − 0.5·θ' + input − (a_pivotX/0.7)·cosθ`, where `a_pivotX` is the grip's horizontal acceleration from the sinusoid. The moving hold actively shakes the climber, who must counter-pump or get whipped around.
- With one static hand and one dynamic hand, the body hangs from the midpoint of the two grips' live positions and is dragged into a sway by the moving one.
- Dynamic holds are class **NORMAL**: they never break and never provide rest.

### The Third Route — "The Live Wire"

Add the third route to the left of The Ramp: a shadowed corner face carrying exactly `20` hardcoded holds (never randomized), of which holds 5, 8, 11, 14, 17, and 20 are dynamic. Coordinates `(x, y)` in meters; dynamic entries give the anchor position and phase `φ`:

| Hold | x | y | Class/φ | | Hold | x | y | Class/φ |
|---|---|---|---|---|---|---|---|---|
| 1 | -3.6 | 1.4 | STRONG | | 11 | -3.2 | 7.9 | DYN, φ=π |
| 2 | -2.8 | 2.05 | STRONG | | 12 | -3.6 | 8.55 | WEAK |
| 3 | -3.7 | 2.7 | NORMAL | | 13 | -2.8 | 9.2 | STRONG |
| 4 | -2.7 | 3.35 | WEAK | | 14 | -3.2 | 9.85 | DYN, φ=3π/2 |
| 5 | -3.2 | 4.0 | DYN, φ=0 | | 15 | -3.7 | 10.5 | NORMAL |
| 6 | -3.6 | 4.65 | NORMAL | | 16 | -2.7 | 11.15 | WEAK |
| 7 | -2.8 | 5.3 | WEAK | | 17 | -3.2 | 11.8 | DYN, φ=π/4 |
| 8 | -3.2 | 5.95 | DYN, φ=π/2 | | 18 | -3.6 | 12.45 | NORMAL |
| 9 | -3.7 | 6.6 | STRONG | | 19 | -2.8 | 13.1 | WEAK |
| 10 | -2.7 | 7.25 | NORMAL | | 20 | -3.2 | 13.75 | DYN, φ=π/3 |

Static holds obey all existing class rules (STRONG rests `+4`/s two-handed, WEAK crumbles `3` s after touch, re-forms `20` s later).

Platforms for The Live Wire: the shared base ledge at `y = 0`; one **checkpoint platform** at `y = 7.5`, spanning `x ∈ [-4.2, -2.2]`, bolted-portaledge look with red pennant; and a **summit ledge** at `y = 14.4`, spanning `x ∈ [-4.2, -2.2]`. Mantling onto it tops out this route. Falls respawn on the highest platform at or below the fall point. Chalk and all stamina rules apply unchanged.

### Route Selection

Route selection now offers `1` The Ramp, `2` The Pendulum, `3` The Live Wire; the Ready screen lists all three and the HUD names the current route. Each route keeps its own independent state; the dynamic holds of The Live Wire sweep on that route's own run clock.

### HUD and State

The HUD keeps all existing rows. `window.__arena_state` additionally reports, for each dynamic hold: its id, anchor position, current grip position, period, and phase, plus `heldDynamic` (which dynamic hold is currently held, if any). The object stays read-only and must never change gameplay.

All positions, phases, and periods remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
