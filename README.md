## Running it

- **Easiest:** double-click `index.html`. It works over `file://` and needs internet access for the Three.js CDN.
- **Or serve it locally:** `npx serve .` or `python -m http.server`, then open the printed URL.

Use a recent version of Chrome, Edge, Firefox or Safari.

## Controls (defaults, all remappable)

| Action | Keys |
|---|---|
| Move | `W A S D` / arrow keys |
| Clear | `Space` / `J` |
| Smash (jump) | `K` (only on high shuttles) |
| Drop | `L` |
| Net shot / tumble | `U` |
| Net kill / tap | `I` (near the net, shuttle above the tape) |
| Lift | `O` |
| Drive | `P` |
| Cross-court | hold `Shift` while hitting |
| Short serve / high serve | `N` / `M` (`U` and `Space` also work while serving) |
| Aim | direction keys held at contact (left/right = side, forward = deeper, back = shorter) |
| Camera | `C` cycles Broadcast, Side, Top-down, Low (first person) |
| Pause | `Esc` (`P` is Drive, so pause has its own key). The game also pauses when the window loses focus. |
| Mute | `X` |
| Skip replay / intro | `Enter` |

How hitting works: press the shot key as the shuttle approaches. The shot is held for up to 0.5 s and fires when the shuttle enters your racket zone, at the best contact point. A good hit has the shuttle slightly in front of you, at the right height, with you balanced and rested. A late, stretched or tired hit is weaker and less accurate, and shows **MISTIMED**.

Touch devices get an on-screen joystick and shot buttons (add `?touch` to force them on).

## Tweaking (everything is in the `CONFIG` object at the top of the script)

| Section | What it controls |
|---|---|
| `CONFIG.physics` | `gravity`, `dragK` (quadratic drag; terminal velocity = √(g/k) ≈ 6.75 m/s), fixed timestep, net-cord chance |
| `CONFIG.court` | BWF dimensions (13.4 × 6.1 m, singles 5.18 m, net 1.55 m at the posts and 1.524 m at the centre) |
| `CONFIG.rules` | `pointsToWin` (15), `winBy` (2), `cap` (17), `setsToWin` (2), delays. Points and cap can also be changed in Settings. |
| `CONFIG.player` | Speed, acceleration, slide grip, reach, jump, stamina costs, recovery times |
| `CONFIG.shots` | For each shot: launch angle or speed, target depth range, net clearance, error |
| `CONFIG.idealHeight` | Best contact height (and tolerance) for each shot |
| `CONFIG.difficulty` | The bot table, see below |
| `CONFIG.bindings` | Key remapping (`KeyboardEvent.code` values) |
| `CONFIG.camera` / `CONFIG.fx` | Camera smoothing, shake, shuttle visual scale, replays, assists |

### Bot difficulty table (`CONFIG.difficulty.easy|medium|hard`)

| Key | Meaning |
|---|---|
| `reaction`, `smashReactExtra` | Seconds before the bot starts reading a new shot |
| `moveSpeed`, `accel` | Footwork speed (m/s) and acceleration |
| `accuracy` | Aiming error sigma (m) |
| `judgeError`, `judgePersist` | How badly it misjudges the landing spot, and how much of that error never gets corrected |
| `timingJitter` | Swing-timing noise (s) |
| `errorRate`, `pressureMult` | Chance of an unforced error (net, long, wide), multiplied when under pressure |
| `leaveSkill`, `leaveMargin` | How reliably it leaves shuttles that are going out |
| `jumpHeight`, `smashPower` | Jump-smash height and power |
| `aggression`, `tactics`, `crossCourt` | Intercepting early, reading your position, attacking open space |
| `weights` | Base probability of each shot |
| `longServeProb`, `serveErrorRate`, `basePos` | Serving style and where it recovers to |

The bot uses the same physics, reach and shot rules as you. It reads the trajectory from the shuttle's real state after its reaction delay, with prediction noise, and has to run and time its swing.

## Physics

The shuttle carries position and velocity vectors and is integrated at 240 Hz with `a = g − k|v|v`. Each shot is produced by a numeric solver: for a given target it searches for the launch speed (or angle) that lands the shuttle there, raising the trajectory when it wouldn't clear the net. Measured with the default settings:

| Shot | Launch speed | Flight time |
|---|---|---|
| Smash | ~80 m/s | ~0.5 s |
| Clear | ~50 m/s | ~2.3 s (apex ~7.5 m, steep final drop) |
| Drop | ~15 m/s | ~1.1 s |
| Net tumble | ~6 m/s | — |

Collisions: the net is a sagging surface with a tape band, so the shuttle can be caught by the net or trickle over as a net cord. Floor contact triggers the line call. Lines count as in.

## Testing

`test/run.mjs` drives headless Chrome through the DevTools protocol (it uses Node 18+'s built-in `WebSocket`).

```
node test/run.mjs "autotest=all"  --wait-autotest   # AI-vs-AI full matches at every difficulty + scoring unit tests
node test/run.mjs "start=hard&autoplay=hard" --shots=3000,8000   # screenshots + console error check
```

`?autotest=` runs headless matches with an AI on the human side (at the same level as the bot, or `&pai=<level>`). It repeats until it gets a 3-set match for each difficulty, and checks the rules on every point:

- the rally winner scores and serves next
- the serve comes from the correct court for the server's score
- each set ends at exactly the right score (win by 2, cap 17)
- the match ends at 2 sets

Results are written to `test/autotest-result.json`. The latest run had no rule violations and no console errors, with a full 3-set match at every level:

| Difficulty | 3-set match | Note |
|---|---|---|
| Easy | 10-15, 15-4, 15-13 | |
| Medium | 14-16, 15-8, 15-10 | Set 1 went past 15 (win by 2) |
| Hard | 7-15, 15-11, 11-15 | An earlier run also produced a 17-16 cap finish |

With the Medium AI on the human side, it won 6 of 6 matches against Easy (about 15-2 per set) and lost 3 of 3 against Hard.

Other URL options: `?start=easy|medium|hard` (skip the menu), `?autoplay=<level>` (AI plays for you), `?quality=low|medium|high`, `?cam=N`, `?speed=N`.

## Notes and limitations

- Players stay on the same end in every set. The camera always sits behind you, so there is no change of ends.
- The visible shuttle is drawn 1.5× real size so it's easier to see on screen. Physics uses the real size. Change `fx.shuttleVisualScale` to adjust.
- Racket contact is a reach-envelope test around the body (height, reach, lunge, jump), not a per-triangle racket mesh test.
