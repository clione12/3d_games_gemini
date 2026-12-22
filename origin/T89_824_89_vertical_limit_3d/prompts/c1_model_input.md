# Vertical Limit — C1 Model Input

## Task

Create a polished 3D big-wall climbing game called **Vertical Limit** using Three.js. This is a climbing game about continuous attached movement: there is **no jumping**. The climber's only way up the wall is to alternately grip hardcoded holds with the left and right hands, swing the body on the arms to reach the next hold, and manage a stamina reserve that drains the whole time they hang off the rock.

Use the shared classic local Three.js runtime:

```html
<script src="./assets/_shared/three/build/three.min.js"></script>
```

Keep the complete game in a single `index.html` in the current directory, directly runnable by double-clicking it through `file://`.

### The Crag — "The Ramp"

Set the game at the base of a tall granite big wall at dawn. Dress the scene with a cracked granite face streaked with chalk dust, a boulder-strewn ledge at the base, a few weather-bent pines clinging to the foot of the crag, distant haze over a valley, and a pale morning sky. The exact layout, colors, and geometry are up to you. Use a cohesive, warm, sun-on-granite stylized 3D outdoor art direction.

The climbable **route** up the wall is a straight vertical face carrying exactly `20` hardcoded holds plus two platforms. All hold positions are a hardcoded table in the code — never randomized. Coordinates are `(x, y)` in meters on the wall plane, `x` lateral and `y` height above the base ledge:

| Hold | x | y | | Hold | x | y |
|---|---|---|---|---|---|---|
| 1 | -0.4 | 1.4 | | 11 | -0.5 | 7.3 |
| 2 | 0.4 | 1.7 | | 12 | 0.5 | 7.9 |
| 3 | -0.5 | 2.5 | | 13 | -0.4 | 8.5 |
| 4 | 0.5 | 3.1 | | 14 | 0.4 | 9.1 |
| 5 | -0.4 | 3.7 | | 15 | -0.5 | 9.7 |
| 6 | 0.4 | 4.3 | | 16 | 0.5 | 10.3 |
| 7 | -0.5 | 4.9 | | 17 | -0.4 | 10.9 |
| 8 | 0.5 | 5.5 | | 18 | 0.4 | 11.5 |
| 9 | -0.4 | 6.1 | | 19 | -0.5 | 12.2 |
| 10 | 0.4 | 6.7 | | 20 | 0.3 | 13.0 |

Render every hold as a distinct, graspable 3D shape bolted to the rock — a recognizable crimp, jug, or sloper silhouette rather than a flat sprite or a plain cube from any camera angle. Holds must read as physically attached: visible contact with the rock face, no floating.

Two flat standable **platforms** exist on this route:
- The **base ledge** at `y = 0`, spanning the foot of the wall, where the climber starts standing.
- The **summit ledge** at `y = 13.8`, a broad flat shelf capping the top of the route. Reaching it is the goal.

### The Climber

The climber is a small figure rendered from primitives with a recognizable head, torso, two arms, and two legs — never a plain box or capsule from any camera angle. The arms visibly reach toward whichever holds the hands are gripping, and the legs trail or flag against the rock. Keep secondary motion alive: the body sways with the swing, the legs kick slightly while hanging one-handed, and chalk dust puffs briefly when a hand grabs a hold.

The body is a point mass at the body center for physics; the rendered figure follows it.

### Grip, Reach, and Movement

Two keys drive the hands. `F` controls the **left hand** and `J` controls the **right hand**. Each is a toggle:
- Pressing a hand key while that hand is **free** makes it grab the **nearest hold within `0.8` m of the body center** that is not already held by the other hand. If no such hold exists, the grab whiffs: a short reach animation plays, nothing is held, and nothing else changes.
- Pressing a hand key while that hand is **holding** releases that hold.

Movement is a pendulum swing; there is no jump key and no free flight. The physics is hardcoded and deterministic:
- **One hand holding** — the body hangs as a pendulum from that hold at a fixed arm length of `0.7` m. The swing angle `θ` from vertical obeys `θ'' = -(9.8 / 0.7) · sin θ − 0.5 · θ' + input`, where holding `A` applies a leftward angular torque and holding `D` applies a rightward angular torque, each of magnitude `6 rad/s²`. This is how the player pumps the swing to carry the body toward the next hold.
- **Two hands holding** — the body is suspended stably at the midpoint of the two held holds, dropped `0.4` m below that midpoint. The body may sway gently but does not travel; to move, the player must release one hand and swing.
- **Zero hands holding while not standing** — the climber falls (see below).

Because the grab reach of `0.8` m is measured from the moving body center, a well-timed grab at the top of a swing reaches a hold that a static hang cannot.

### Platforms: Standing, Stepping Off, Mantling

While **standing** on a platform the climber is stable: no stamina drains. From a platform, pressing a hand key grabs any hold within `0.8` m of the standing body center (the standing body center is `0.9` m above the platform surface). 

- `S` — **step off**: while standing and holding at least one hold, `S` walks the climber off the platform edge into a hang from the held hand(s).
- `Space` — **mantle**: while hanging, if at least one held hand grips a hold whose height is within `1.0` m below a platform surface and the body center is within `1.2` m of that platform face, `Space` pulls the climber up onto the platform into a stand. This is how the climber tops out onto the summit ledge.

### Stamina and Falling

Stamina runs from `0` to `100` and starts at `100`. It drains **only while hanging** (not while standing on a platform):
- Two hands holding: `0.8` stamina per second.
- One hand holding: `1.6` stamina per second.

Stamina only ever goes down while hanging; nothing in the game restores it. If stamina reaches `0`, the climber's grip fails and they fall. The climber also falls if both hands release while not standing on a platform.

On a **fall**, the climber drops under gravity and respawns standing on the **base ledge**. On respawn, stamina resets to `100` and the fall counter increments by `1`. Falling costs progress and time but is not fatal.

### Summit

When the climber mantles onto the **summit ledge**, the run ends: freeze into a **"TOP OUT"** settlement banner showing the elapsed climb time and the fall count. Pressing `R` on this banner restores the exact initial Ready state with stamina `100`, fall count `0`, and the climber back on the base ledge.

### Camera

Use a smooth third-person climbing camera that follows the climber up the wall, keeping the climber and the holds above readable at all times, framed slightly below center so the route ahead is visible. The camera must not flip, shake, clip through the rock, or enter the climber's model.

### Ready, HUD, Determinism, and State Export

Open in a fully frozen Ready state with the English title, the controls, and **"Press Enter to Start"**. Enter begins the climb from the base ledge. The English HUD shows a stamina bar, current height in meters, elapsed time, fall count, and which hold each hand is holding (or "free").

All hold positions, the physics constants, and every drain rate are fixed: every reload of the same build plays identically. Never use `Math.random()`. Every frame, write the key state into a read-only debugging object `window.__arena_state`: `phase` ("ready" | "climbing" | "falling" | "summit"), `time`, `stamina`, `falls`, `leftHold` and `rightHold` (hold id or `null`), `bodyX`, `bodyY`, `swingAngle`, `swingVelocity`, and `standing` (boolean). This object must never change gameplay.

Keep all in-game interface text in English. The result must be a real 3D game rendered and run with Three.js.

## Output

Implement the complete game in `./index.html` in the current working directory. Keep the complete game implementation in this single HTML file. Never use `Math.random()` or any other source of randomness anywhere in the game.
