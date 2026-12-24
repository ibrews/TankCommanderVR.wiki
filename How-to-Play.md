# How to Play

*Last synced with the codebase: 2026-12-23, v0.8.2.*

## Modes

- **Solo** waves across 13 battlefields — outdoor, city, town, mudpit,
  castle, gymnasium, beach, island, archipelago, volcano (flowing lava,
  lethal eruptions), baby room (a giant baby villain that hunts you: it turns slowly and stops to laugh after a stomp), and moon — plus a
  **DEBUG: KITCHEN SINK** level with one of every enemy type at close
  range, for fast smoke-testing. Easy / medium / hard difficulty. Day /
  golden hour / night-ops stealth (each level now has its own lighting
  personality, not one global noon — see [Architecture](Architecture)).
  Weather (fog/rain/storm) and silly mutators (low-g, underwater, balloon,
  paintball) layer on top.
- **ENDLESS TOUR** hops to a random new battlefield every three cleared
  waves and keeps your score rolling.
- **Seven vehicles**: tank, jeep, boat (gunboat), plane, biplane,
  helicopter, and The Runner (on-foot).
- **On-foot mode**: dismount your vehicle and walk, sprint (arm-swing or a
  stick-sprint toggle), grapple-swing, and climb — using pickable items
  found in the world (grapple hook, climbing gloves, energy drink,
  coffee). Climbing works on terrain, buildings, rocks, trees, and castle
  walls. Walk back to your abandoned vehicle's seat and squeeze either grip
  (or hold left trigger) to climb back in.
- **Co-op**: LAN if a host is on the network, otherwise the game falls back
  to an online relay automatically — no manual setup either way. One
  headset drives + machine-guns, the other runs the turret (seat-swap
  hotkey to trade). Both players render as full Rec-Room-style procedural
  avatars to each other (hip/head/hand IK, no imported skeletal assets),
  seated or on-foot, with names and team colors.
- **Versus**: tank/jeep/boat/plane duel, first to five (or most kills at
  time up), then a result board and an automatic rematch. Host god-mode (change map/mode/difficulty, spawn
  bots on the fly).
- New players get voice coaching and cockpit hints; veterans can switch
  **HELP: OFF** in the menu and the tank computer stops repeating itself.

## Fighting and rewards

- Kills pop their points where they happen; chain them for double, triple
  and rampage bonuses.
- A red marker at the edge of your view points at whatever just hit you.
- Wrecks can leave **repair** or **ammo** crates (solo). Drive over them.
- Your best score and wave are kept for every battlefield.
- The pause board has **Quit to hangar**, and says whether START will resume,
  swap your vehicle or begin a new mission.

## Controls

### Global (any vehicle, on foot, or in the menu)

| Input | Action |
|---|---|
| Right stick click | Cycle camera — 1st / 3rd / far-3rd person (**seated only**; on-foot is first-person) |
| Left stick click | Restart level (solo) / leave to hangar (multiplayer) |
| Left Y — tap | Recalibrate seated position · hold ~1s respawns/resets the run |
| Right B — tap | Fire rocket salvo (stick fallback) · hold ~1s toggles the cockpit HUD |
| Right A — tap | Cycle radio station · hold = coax machine gun |
| Hold left trigger ~1s (seated, empty hand) | Exit the current vehicle |
| Hold left trigger (on foot, near an abandoned seat) | Climb back in |
| Either menu button | Pause (solo only) |

### Seated in the tank

| Input | Action |
|---|---|
| Twin floor tillers (grab), or left stick + right trigger | Drive |
| Turret joystick (grab), or right stick | Aim |
| Trigger (gripping the stick) / grip (empty hand) | Fire cannon |
| Breech lever (grab + pull) | Reload |
| Rocket console: safety cover → ARM → red button | Fire a 2-rocket salvo |
| Battery → hold green STARTER → gear to D, or X | Start (X skips the ritual) |
| Grips + Y | Swap driver ↔ gunner seat |

Every other vehicle (jeep, boat, plane, biplane, helicopter) has its own
physically-modeled control set — see
[docs/CONTROLS.md](https://github.com/ibrews/TankCommanderVR/blob/master/docs/CONTROLS.md)
in the repo for the full per-vehicle table, including the helicopter's
distinct collective/cyclic/pedal scheme.

### Physical grab/poke

The cockpit is built entirely from real `VRControl` levers, switches,
knobs, and buttons meant to be grabbed and poked by hand — flip the
battery switch, pull the starter, work the tillers, cycle the breech
lever, turn the radio knob, grab the jeep's steering wheel. This has been
fully working since v0.6.6 (an earlier version of this page tracked a
discovery bug here — see [Known Issues](Known-Issues) for the correction).
Follow the yellow hints on the front wall the first time through.

### Hand tracking

Put the controllers down — pinch = trigger (fire), whole-hand squeeze =
grab. There's no bare-hand equivalent for the analog thumbsticks yet, so
**driving/turret-aim currently need a physical controller** — hand
tracking alone can fire but can't steer. On-foot sprinting (arm-swing)
works hands-free either way.

## Playtest tuning

Every gameplay number lives in `tuning.cfg`, auto-created in the app's
files directory. On Quest:

```
/sdcard/Android/data/com.agilelens.tankcommander/files/tuning.cfg
```

Edit it, restart the app, and the new values take effect immediately — no
rebuild needed.

## Performance (measured on Quest 3S)

Golden-hour beach, full combat demo, glow + fill-light on: locked 72/72
fps, App GPU 9.2 ms average of the 13.8 ms budget (v0.6.0). This number
predates v0.6.29, which found foveated rendering had likely never actually
been engaging (a required viewport flag was missing) and which turned on
real-time shadows for the first time — see
[Known Issues](Known-Issues) for the re-measurement note. Foveation, glow,
and 40+ gameplay dials are runtime-tunable via `tuning.cfg` above;
`autostart.cfg` in the same directory boots the game into a self-playing
demo scene for hands-off profiling:

```
[auto]
level="beach"
time=1        ; 0 day, 1 golden hour, 2 night
demo=true
delay=6.0
```

## Getting the game

**[Get it on App Lab](https://www.meta.com/s/53lmhEPTk)** (recommended) —
open that link on your headset, accept the invite, and install like any
other Quest app; future updates then show up as a normal "Update" in your
App Lab library. *New app as of v0.7.0: the original alpha (v0.6.29) is frozen and can no longer be updated. The new build uses the package name `com.agilelens.tankcommandervr`, so it installs alongside the old one — uninstall the old build if you don't want both.*

Or sideload the APK from
[Releases](https://github.com/ibrews/TankCommanderVR/releases) onto a
Quest 2/3/Pro:

```
adb install -r -g TankCommanderVR.apk
```
