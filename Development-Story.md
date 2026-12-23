# Development Story

Tank Commander VR was written by [Claude Code](https://claude.com/claude-code)
on the Agile Lens fleet, largely overnight, in a series of sessions —
verified on desktop via a self-playing screenshot harness before ever
touching a headset, then exported straight to Quest for real on-device
checks.

## v0.1 — the tank works (night 1)
Procedural world, T-72-style physically-operated cockpit, enemy tanks and
planes. Verified by a scripted screenshot loop before ever touching a
headset.

## v0.2 — Kids Edition (night 2)
Main menu with laser pointers, 5 battlefields, cockpit v2 from a real APC
reference photo, jeeps/infantry/mortars, difficulty modes, layered
soundtrack, Dad-voice tank computer, plane mode, LAN co-op & versus.

## v0.3 — the fun pass (night 2, later)
Weather with random rainstorms and lightning, DAD FM talk radio, silly
modes (low-g / underwater / balloon / paintball), the cardboard gymnasium,
Rec Room-style multiplayer avatars, and a natural-disaster easter egg
(squeeze everything + A).

## v0.4 — the wild pass (night 2, even later)
Four more battlefields (beach resort with calypso, island, volcano bridge
network over live lava, and the baby room). Three more vehicles (biplane,
helicopter, and The Runner with arm-swing sprinting). Night Ops with a real
stealth loop. 201 lines of dialogue. A `tuning.cfg` so playtest feedback
turns into numbers, not rewrites.

## v0.6.x — App Lab, hand tracking, on-foot mode (2026-07-02 → 2026-07-03)
Shipped to Meta App Lab for one-click headset install. Several rounds of
real on-device debugging around controller model rendering and
hand-tracking hand-position accuracy — including a diagnostic-HUD-first
approach (ship instrumentation, read the real numbers, then fix) rather
than guessing repeatedly from code review alone.

The night of 2026-07-03 specifically, several parallel sessions landed:
on-foot locomotion mode built on
[godot-xr-tools](https://github.com/GodotVR/godot-xr-tools) (grapple, climb,
sprint, seat exit/re-entry), a full procedural Rec-Room-style multiplayer
avatar system, a headless gameplay-QA harness (21/21 checks), a live
2-instance co-op netcode test, an enemy-AI patrol bias fix (tanks were
patrolling with zero bias toward the player, reading as "no AI" to anyone
who didn't drive out looking for a fight), a mesh-winding audit that caught
and fixed inverted normals on several vehicles plus the sea/lava geometry,
and a synthetic VR-interaction test harness that — while testing something
else entirely — surfaced a grab/poke discovery bug (fixed the same week;
see below).

Multiple concurrent Claude Code sessions worked in isolated git worktrees
that same night, coordinating through explicit hand-off notes and
pathspec-only commits rather than `git add -A`, specifically so
simultaneous work on `xr_rig.gd`, `game.gd`, and the mesh/audio systems
didn't collide.

## THE winding fix (v0.6.6, 2026-07-03)
Alex, in the headset, playing the actual build: **"I conservatively
estimate about 70% of the normals are inverted. You need to trust me on
this — I have depth perception."** He was right — proven with a one-triangle
test scene, not documentation. The custom mesh-building helper
(`MeshKit`) had been winding triangles counter-clockwise (the OpenGL
convention) since the very first commit, when Godot's front faces are
clockwise. Roughly 70% of the game's geometry had been rendering
inside-out for the project's entire life, and the team's own automated
mesh-audit tool shared the same wrong assumption, so it had been
validating broken geometry the whole time too. Same session: the
`vrcontrols`-group grab/poke discovery bug from the section above was
fixed (a one-line `add_to_group` call that nothing in the codebase had
ever made) — physical lever/switch/knob/button interaction has worked in
the real headset ever since.

## The live-playtest era (2026-07-04 → 2026-07-07)
A run of sessions built around a tight loop: Alex plays a real build in
the headset, reports what's wrong in plain language, the next session
root-causes it against the actual engine rather than guessing. Notable
finds from this stretch: `XRController3D` pose names turned out to be the
*action-map* names (`"grip_pose"`) instead of the *engine* names
(`"grip"`) — a mismatch that silently killed controller tracking with zero
console errors, breaking hatch grabs, glove visibility, and on-foot
movement all at once, and was only found by reading Godot's own engine
source. A "wide establishing shot" on level start, the JEEP vehicle, a
live thermal sight (SubViewport + Camera3D panning with the turret), a
driver/gunner seat-swap hinge, and a crash-safety log auto-uploader (which
later paid for itself — see below) all landed in this window too.

## Root-causing a black screen with real data, not re-guessing (2026-07-07)
Alex reported the game still black-screened on foot after an earlier
"hardened" fix. Rather than iterate on the same theory again, that session
pulled real device logs from the Cloudflare log-sink the project had built
for exactly this purpose, and found the actual bug one function away from
where the previous fix had been aimed: an on-foot camera branch was
unconditionally zeroing `position`, which is correct for a seated rig
(local offset from a rotating anchor) but teleports an on-foot rig — which
is parented directly to the level, not a seat — straight to world origin.
The lesson carried forward explicitly in later sessions: when a fix ships
as "hardened but unverified," treat it as still open and re-check with
real data the moment any is available, rather than letting it quietly
become the presumed answer.

## The release-prep blitz (2026-07-16 → 2026-07-17)
Alex opened the token budget and asked for a broad QA/polish pass toward
public release, run as a multi-agent parallel sweep (deep-review agents on
the lifecycle state machine and the multiplayer/relay RPC layer, plus
specialists on vehicle controls, docs accuracy, VO/TTS, easter-egg design,
and a store-readiness researcher), with every fix applied serially in the
main session between headless smoke tests. Biggest finds: three buttons
were secretly double-bound (recalibrating your seat also silently reset
your entire run via the same code path as a full restart), five
multiplayer RPCs were silently no-ops over the internet relay transport
(the tank was literally undrivable online after a mid-game seat swap), and
the APK was shipping ~40MB of files it never needed to. New content: two
radio stations including a Good-Morning-Vietnam-style DJ station voiced
with a local TTS pipeline, and five easter eggs.

Immediately after, this session's own camera-cycle addition turned out to
have a deeper problem: an on-foot detached chase-camera worked fine on
desktop but was fundamentally incompatible with real XR hardware, because
an XR camera's transform gets rewritten from the actual headset pose every
physics frame — a "detached" camera fights that instead of working with
it. This was caught not by manual play but by a second Claude Code session
running live scripted QA against a real streamed headset connection
(coordinated over a real-time inter-session message bus rather than a
shared doc), which decoded the actual video frames the headset was seeing
and could tell the difference between "looks fine on my desktop screen"
and "is actually black in the device." Fixed by removing the feature
outright rather than patching around a fundamental incompatibility
(v0.6.28).

## The visual identity pass (2026-07-30)
Alex, after weeks of gameplay-focused fixes: "how are you feeling about
the game?" — and pointed at his own social bookmarks on Godot lighting/GI
techniques as a starting point. The resulting research (a multi-model fan
out — one deep-research pass on visual identity, two audits on tooling and
engine currency) surfaced two findings that reframed the whole session:
foveated rendering, a Quest performance feature the project had been
"using" since early on, had almost certainly never actually been engaging
— the per-eye density setting was there, but the newer engine flag that
the Vulkan renderer needs to act on it wasn't, a one-line gap that had
likely been costing real GPU headroom the entire time. Separately, every
light in the shipped game ran shadowless, even though the project's own
marketing-screenshot tool had shadows turned on — meaning the official
screenshots had genuinely looked better than the real game for its entire
life. Both were fixed, along with a broader pass replacing a
distance-*darkening* terrain shader (which made the horizon read as a flat
brown wall) with real atmospheric haze, adding a distinct lighting
personality to each of the game's thirteen battlefields instead of one
global noon, procedural cloud cover generated at boot with no imported
textures, and a round of "juice" on the explosion effects — all verified
by capturing real screenshots through the actual game's own screenshot
harness before and after, the same discipline used since v0.1.

For screenshots from earlier passes, see `docs/screenshots/` in the repo —
files are prefixed by the run that took them (`gym_`, `balloon_`, `paint_`,
`disaster_`, `beach_`, `volcano_`, `babyroom_`). Current store-quality art
in `docs/store-art/` is regenerated periodically via
`tools/store_capture.gd` against whatever the game actually looks like at
the time, not hand-touched-up.

## The key that wasn't backed up (2026-10-11)
After the visual-identity pass, the next upload (v0.6.30, built from the cockpit-reach audit) was rejected by Meta: *the APK is signed with a
different certificate.* The signing key behind the live alpha had been Godot's auto-generated **debug keystore** — a single copy in a shared
engine folder, never backed up, never fingerprinted — and Godot had silently generated a fresh one at the same path, so every export since
had "succeeded" on the wrong identity. The original vanished sometime between 2026-07-31 and 2026-09-01. A day-long hunt (the build machine,
Google Drive three ways, a MacBook, backups, the NTFS journal, and every agent transcript) found nothing, and Meta's own docs are clear that a
lost key means an app can never be updated again.

So the project moved to a **new Meta app** with a **new, purpose-made key**: backed up in three places (two local volumes plus a private
repo) and restore-drilled from a fresh clone; the build tool now refuses to export unless the key's fingerprint matches the registered one and
then verifies the finished APK's real signer; signing secrets were removed from the (public) export preset; and a fleet-wide runbook,
registry and verifier now check key custody. The audit that followed found the same dead key had also signed a second App Lab app and
fifteen test builds — the real lesson being that *a valid signature on the wrong identity is exactly how a lost key hides.* v0.7.0 is the
first build of the new app.

## v0.8.0: testing without a headset (2026-12-23)

Headless suites, a seeded solo soak and two-process multiplayer scenarios, plus Meta's XR Simulator driven through
[xrsim](https://github.com/ibrews/xrsim), turned up bugs that months of headset play had not pinned down: online guests starting solo games,
enemies freezing after a vehicle swap, Volcano destroying the tank at spawn, and a fog setting that veiled every scene. The fog one is a useful
Godot 4 trap: height fog does not depend on distance, so it tints your own hands.
