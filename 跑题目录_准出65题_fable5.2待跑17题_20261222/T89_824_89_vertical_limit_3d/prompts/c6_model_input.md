# Vertical Limit — C6 Model Input

## Task

Continue developing the current **Vertical Limit** `index.html`. Do not rebuild a different game. Unless changed below, preserve the existing dawn crag scenery, all three routes — The Ramp (20 holds), The Pendulum (16 holds), The Live Wire (20 holds with the six dynamic swinging holds on their `2.4` s sinusoids and per-hold phases) — with all STRONG/NORMAL/WEAK class behavior, strong-hold resting, weak-hold crumble/re-form timers, the fling rule, all checkpoint platforms and the fall-respawn rule, chalk bags, route selection `1`/`2`/`3`, step-off and mantle verbs, TOP OUT settlement and `R` reset, the climbing camera, Ready, HUD, determinism, and the `window.__arena_state` export.

Keep the existing local classic Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

`index.html` must remain directly runnable by double-clicking it through `file://`, and the complete game must stay in this single `index.html`.

This round makes the whole wall hungrier — stamina drains faster everywhere — and bolts an **overhang** into The Pendulum where one-armed hangs are brutally expensive.

### Modify: Stamina Drain +20%

CHANGE the stamina drain rates from `0.8`/s two-handed and `1.6`/s one-handed to `0.96`/s two-handed and `1.92`/s one-handed. This single parameter change applies everywhere, to every route and state. Everything that references these drains derives from the new values: chalk-halved drains become `0.48`/s two-handed and `0.96`/s one-handed while active. Do not touch the strong-hold rest rate (still `+4`/s) or anything else in this modify.

### Add: The Overhang

Reshape the middle of The Pendulum: between `y = 7.5` and `y = 11.5` across `x ∈ [1.9, 4.1]`, the wall leans outward — a visibly tilted slab of rock at a `15°` overhang, so the face hangs over empty air below. Render the slab as a distinct darker band of rock tilting toward the camera side; holds 8 through 12 of The Pendulum mount on this tilted surface, and the climber's body must visibly hang clear of the rock (legs dangling over air, not pressed against a vertical face) while inside the band. Visible geometry and hang posture must agree.

Hardcoded rule for the overhang band (body center inside `y ∈ [7.5, 11.5]` and `x ∈ [1.9, 4.1]` while on The Pendulum):

- While hanging **one-handed** inside the band, the one-hand drain is multiplied by a further `×1.5`: `1.92 × 1.5 = 2.88` stamina/s (and `1.44`/s while chalk is active).
- Two-handed hangs inside the band use the normal two-handed rate; the multiplier applies to one-hand hangs only.
- Standing platforms, flinging through the band, and all other rules are unaffected.

The HUD shows an `OVERHANG` warning tag whenever the one-hand multiplier is currently applying, and the stamina bar must visibly bleed much faster there than on vertical rock.

### HUD and State

The HUD keeps all existing rows plus the overhang warning tag. `window.__arena_state` additionally reports `inOverhang` (boolean), `effectiveDrainPerSec` (the signed stamina rate currently applying, negative when draining), and the updated drain constants. The object stays read-only and must never change gameplay.

All band boundaries and rates remain hardcoded and identical on every reload.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
