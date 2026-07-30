# Known Issues

*Last synced with the codebase: 2026-07-30, v0.6.29.*

## No bare-hand equivalent for analog thumbstick input

Hand tracking (no physical controllers) currently supports pinch (fire) and
whole-hand squeeze (grab attempt), via `XR_FB_hand_tracking_aim`'s
per-finger pinch strengths. There's no hand-tracking equivalent for the
physical thumbstick axes, so driving and turret aim require a physical
controller today. On-foot arm-swing sprinting works hands-free either way.

## Controller model doesn't render on Quest 3S

`XR_FB_render_model` (the zero-asset way to fetch a real controller model
from the runtime) is confirmed unsupported on Quest 3S specifically, even
though it works on Quest 1/2/3/Pro. Worked around with a bundled
MIT-licensed controller model (`assets/controllers/`), mechanically
animated by real input — but it will render as invisible/absent on 3S if
that fallback path regresses.

## Foveation and shadow cost need a fresh on-device perf pass (v0.6.29)

v0.6.29's visual-identity work found that foveated rendering had likely
never actually been engaging in any prior build — `Viewport.vrs_mode` (the
flag the Vulkan Mobile renderer needs to use it) was never set, even though
`foveation_level` was. That's now fixed (`main.gd`, `_setup_rig()`), and
`project.godot` turns on `foveation_dynamic`. Real-time sun shadows were
also enabled for the first time in the shipped game (previously the game
ran shadowless while `tools/store_capture.gd`'s marketing screenshots
always had shadows on — the store art looked better than the game).
Neither of these has been verified on real headset hardware yet: confirm
in logcat that foveation actually engages (glow can auto-disable the
subsampled-images path — worth an A/B), and re-measure the frame budget
now that shadows are a real cost. The README's performance numbers predate
this and are flagged there as needing a refresh.

## Store screenshot/cover-art upload

Meta's App Lab store-listing assets (screenshots, hero image) need the web
dashboard; browser-automation upload hit a hard sandboxing wall when the
automation session and the asset files lived on different physical
machines. This is a manual step for whoever has hands-on-keyboard access to
both the files and a browser session on the same machine — not something
worth re-attempting through automation.

## Reporting something new

If you find something else while using this as a sample project, check
first whether it's a thumbstick-vs-physical-control gap before assuming
it's a design bug — several "why doesn't X work" reports during
development turned out to be incomplete test assumptions, not engine bugs
(see [Architecture](Architecture)'s QA harness section). Physical grab/poke
(levers, switches, knobs, buttons) has been fully working since v0.6.6 —
an earlier version of this page tracked a discovery bug there
(`vrcontrols` group never populated) that was fixed that same session; if
you're reading an older mirror of this page and it still says otherwise,
that's stale.
