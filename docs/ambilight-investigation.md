# Odin 3 Ambilight: investigation and proposed pilot

Status: phases 1–2; no runtime or device configuration changes yet.
Research date: 2026-10-03. Performance estimates below are not measurements.

## Source provenance and device checks

Repositories inspected:

- Armada: `43c0cca880cefbb963d5fdc1554816ffd0a5691f`.
- Bifrost: `1baddf1` (1.3.1).
- OpenGamingCollective Gamescope: `afd6eac6e1b5045119831b63854bad68ec4fd92c`.

Read-only inspection of the Odin confirmed:

- Gamescope reports `3.16.29-ogc2+`; package
  `terra-gamescope-3.16.29^2-1.092414.fc44.armada.aarch64`.
- Installed RGB package is `armada-rgb-0.1.0-1.fc44.armada.aarch64`.
- The installed profile contains the Odin 3's 24 separate LED channels.
- LED brightness attributes are root-owned, mode `0644`.
- Gamescope and PipeWire run as the session user. Their current sockets exist
  in that user's runtime directory. Socket names must be discovered, not baked
  into the product.
- Armada Control's main socket is root-only (`0600`); its session socket is
  group-accessible (`0660`) but does not implement RGB actions.
- The saved RGB state is disabled, brightness 25, white. It was not changed.
- PipeWire is running. `pw-dump`, compiler/development headers, and Cargo were
  not found by the probes; do not install development packages into the image.

The checked-out Gamescope source is newer than the installed package. Its
capture behavior is source evidence, not proof that this installed build accepts
the same format negotiation. A bounded native capability/negotiation probe is a
required gate before claiming the capture path works on-device.

## Phase 1 — existing RGB implementation

### Control path

```
decky/armada-control/src/components/RgbLighting.tsx
  -> frontend getRgb/setRgb
  -> decky/armada-control/main.py
  -> py_modules/armada_control/rgb.py and privileged.py
  -> newline-delimited JSON over /run/armada/control.sock
  -> system_files/usr/libexec/armada/armada-control
  -> /usr/bin/armada-rgb
```

`get_rgb` invokes `armada-rgb get`. `set_rgb` accepts enabled, six-digit color,
saturation 0–100 and brightness 0–100. Enabled invokes `set`; disabled invokes
`off`. The UI coalesces slider changes with a 100 ms interval.

The daemon runs as root. Its group-accessible `/run/armada/session.sock` only
accepts `game_launched` and `reapply_perf`; it is not an RGB API.

`packages/armada-rgb/src/main.rs` exposes `supported`, `get`, `set`, `off`, and
`apply`. There is no RGB D-Bus service, streaming command, transient override,
per-stick CLI option, or lease in the inspected implementation.

`Controller::set` applies hardware and then saves `/etc/armada/rgb.json`.
`off` saves disabled state. `apply` restores the saved state without saving it.
Do not drive animations with repeated `set`: that performs configuration writes
and overwrites the user's normal lighting preferences.

The boot unit `system_files/usr/lib/systemd/system/armada-rgb.service` is a
oneshot `armada-rgb apply`, conditional on the saved file. An inactive oneshot
does not establish an RGB failure. It is not a running hardware broker or a
crash watchdog.

### Hardware, independent zones, and existing library

- `packages/armada-rgb/profiles.json` selects backend `channels` for model
  `AYN Odin 3`.
- Left: `l:r1` through `l:r4`, `l:g1` through `l:g4`, `l:b1` through `l:b4`.
- Right: corresponding `r:r*`, `r:g*`, `r:b*` channels.
- Attributes are `/sys/class/leds/<profile target>/brightness` and
  `max_brightness`, not the multicolor `multi_intensity` interface.
- `packages/kernel/dts/cq8725s-ayn-odin3.dts` describes separate
  `heroic,htr3212` controllers and names these channels.
- `system_files/usr/lib/armada/devices/ayn-odin-3.conf` supplies device identity,
  panel orientation `right`, and HDR target 650 nits. It is not the RGB map.

**The hardware is independently addressable, but today's supported user-facing
API is not.** `packages/armada-rgb/src/backend.rs` applies one `LightingConfig`
to every selected profile target. The public Rust `ChannelBackend` can operate
on a selected target list, and `LightingBackend::apply` does not save state.
Reuse this implementation; do not write another sysfs/I2C driver.

The backend already validates targets, reads maximum brightness, applies saved
saturation/color correction, converts sRGB channels to linear intensity and
scales brightness. Avoid adding a second gamma conversion upstream. Existing
tests include Odin channel isolation, missing targets and partial-write failure.
Changed-channel caching and persistent prepared handles would be a small
optimization inside this backend, not in the capture program.

### Capture alternatives

**Preferred pilot: native Gamescope PipeWire capture, requested-size negotiation.**

Relevant Gamescope source:

- `protocol/gamescope-pipewire.xml`: `gamescope_pipewire` v1 advertises the main
  output's PipeWire node via `stream_node`. Bind and roundtrip; no guessed node ID.
- `src/pipewire_gamescope.hpp`: custom SPA format keys
  `SPA_FORMAT_VIDEO_requested_size = 0x70000` and
  `SPA_FORMAT_VIDEO_gamescope_focus_appid = 0x70001`.
- `src/pipewire.cpp`: requested size bounds the compositor's capture texture,
  preserves aspect ratio and rounds dimensions to even sizes in this revision.
  BGRx and NV12 are advertised; MemFd and DMA-BUF transport are implemented.
- `src/steamcompmgr.cpp::paint_pipewire`: appid zero follows current focus and
  includes an overlay; nonzero selects an app instead of following the display.
  Commits that have not changed do not produce a new image.
- `src/rendervulkan.cpp::vulkan_screenshot`,
  `src/shaders/cs_composite_blit.comp`, and `composite.h`: a reduced render uses
  texture sampling, not a documented half-screen box-average reduction.

Use requested size **32×18**, BGRx and MemFd initially, appid zero. This puts
reduction in Gamescope rather than downloading a full frame. A normal SPA
`VIDEO_size=32×18` alone is insufficient: Gamescope starts with its output size
and reacts to the custom requested-size property. Handle the subsequent format
renegotiation and reject sustained full-resolution fallback.

Do not use 2×1 initially: its two samples cannot reasonably represent the whole
left/right image, and this revision rounds capture dimensions to even values.

This is an existing but **private Gamescope integration**, not a universal
Wayland API. Version/capability validation is mandatory. The stream is a single
Gamescope source with shared format state: concurrent Steam recording or another
capture consumer may contend over requested size/appid. The pilot must detect
other links/consumers and refuse to interfere, rather than renegotiating blindly.

Alternatives:

| Method | Assessment |
| --- | --- |
| Desktop portal → PipeWire | Standard permission workflow, but Gamescope session portal support is not established; no guarantee of early reduction. Consider for a future desktop backend. |
| Generic Wayland screencopy | Must discover advertised protocols; not assume wlroots support. Usually output-sized buffers and no guaranteed downscale. |
| Gamescope screenshot command | Existing diagnostic capture, but full images, filesystem writes/encoding and repeated requests are unsuitable at 20 Hz. |
| DRM/KMS capture | Requires privileged display access and can miss overlay/composition details; unnecessary given Gamescope's capture source. |
| Custom Vulkan/GPU readback | Invasive synchronization/import/color-management work; do not use in this milestone. |

**Important performance limitation:** `paint_pipewire` calls `vulkan_wait` after
submitting capture, on the compositor path. It executes at vblank while the
source streams, not according to the LED loop's desired update rate. Dropping
frames in the client or advertising a 20 Hz fraction does not prove capture
runs at 20 Hz; the inspected producer does not implement such a limiter.

Capture can run as the session user, subject to live PipeWire access policy and
the Gamescope socket. RGB hardware writes cannot run wholly unprivileged with
current permissions. Keep image access unprivileged and use a narrowly scoped
root RGB process backed by the existing library. Do not chmod LED attributes,
open Armada's root control socket to everyone, or grant broad sudo rules.

### Bifrost behavior and license

`app/src/main/java/com/moonbench/bifrost/tools/ScreenAnalyser.kt` uses a 2×1
RGBA `ImageReader`/MediaProjection virtual display in basic dual-color mode.
The application reads one pixel per side; it does not itself calculate an
average over full-resolution pixels. Its single-color capture is 1×1.

Custom dual sampling uses width 32 and an aspect-derived height capped at 32.
It ranks pixels within each half, retains approximately the top 30% by default,
and computes a weighted color. Weight combines brightness, saturation and
colorfulness; bright saturated pixels outrank black bars. It is not an explicit
geometric black-bar detector. Single-color selection takes precedence over the
custom capture-size branch in this revision.

`animations/AmbientAnimation.kt` interpolates RGB and brightness with response
mapped to a per-update factor of 0.1–0.9. Black targets snap immediately to black.
It suppresses identical LED writes and rate-limits output to at most roughly
60 Hz. An independently implemented, time-based filter is preferable here:
its response does not change when the update rate changes, and dark transitions
can fade instead of snapping.

Bifrost ships GPL-3.0 license text. Armada's repository defaults to
GPL-2.0-or-later; `armada-rgb` specifically declares **GPL-3.0-or-later** in
Cargo.toml and its RPM spec. Copying Bifrost implementation code would impose
GPLv3 obligations on the resulting derivative, with the exact only/or-later
grant requiring review. GPL-2.0-or-later can be used under GPLv3, unlike
GPL-2.0-only. No Bifrost code has been copied. Independently implement the
sampling/filter behavior and retain existing RGB licensing. Linking the RGB
library already makes its GPLv3 terms relevant; independence from Bifrost is
not an exemption from Armada RGB's license. Preserve upstream notices for
any distributed Wayland protocol definitions.

## Phase 2 — smallest robust architecture

```
Gamescope's advertised PipeWire node
  -> requested-size BGRx/MemFd stream (initially 32×18)
  -> bounded latest-frame mailbox, no screenshot files
  -> two half-image samples, optional near-black rejection/saturation weighting
  -> time-based exponential smoothing, deadband and duplicate suppression
  -> persistent transient writer using armada-rgb's backend
  -> existing Odin profile split into explicit left/right zones
```

Native capture client: a small C client using libwayland-client/libpipewire and
generated Gamescope protocol bindings is a straightforward fit for SPA format
negotiation. Keep sampling/filter code independently written. Rust remains the
RGB implementation; no Python frame loop or Android runtime.

Start at 20 LED updates/sec, adjustable 1–30 Hz for the pilot. Use
`alpha = 1 - exp(-elapsed/tau)` with initial tau approximately 120 ms. Clamp
large elapsed intervals after resume, clear stale images and reinitialize the
filter. Optional weighting should be simple and linear-time over the small grid;
do not reproduce Bifrost's repeated top-K scans or exact weighting constants.
All-black halves must produce black, not retain a previous saturated color.
Near-black rejection must be optional because black scene pixels and bars cannot
always be distinguished. Compare the basic grid average against this mode.

### Necessary small RGB extension, not a second hardware implementation

Add a transient streaming/session entrypoint to `armada-rgb`, with explicit
Odin zone mapping from its profile. It accepts two colors, brightness and a
bounded heartbeat. It does not modify the saved JSON. It uses existing gamma,
correction and hardware error handling. Prepare channels once and skip writes
whose scaled values have not changed where feasible.

A single-owner lease must serialize transient writes with `set`, `off`, and
`apply`. A manual Armada RGB change should revoke the transient session and win.
This is necessary even when a change saves exactly the previous config: watching
only config contents cannot detect that intent. Do not implement two competing
writers and call that integration complete.

Use a supervised service, not just a signal handler:

- EOF, invalid input, lost producer or expired heartbeat releases the override
  and reapplies the latest saved RGB state.
- SIGTERM/SIGINT follows the same path.
- The supervisor/systemd `ExecStopPost` reapplies saved RGB after worker crashes
  or SIGKILL. Do not rely on destructors with this package's `panic=abort` profile.
- No restart loop by default; log a bounded error and restore normal lighting.
- Capture stream disconnect/format failure stops output rather than emitting
  old mailbox data.

### Lifecycle

The Odin can use Armada's **fake suspend**, not just kernel suspend. Inspected
`system_files/usr/libexec/armada/fake-suspend` creates
`/run/armada/fake-suspend.active`, blanks the display and freezes app.slice.
Do not place the only cleanup/watchdog process in that frozen slice.

Honor logind's sleep lifecycle for real suspend and the existing fake-suspend
marker for this platform; coordinate with systemd suspend lifecycle rather than
depending only on a no-frames timeout. Release/blank the transient override
before freeze. Reconnect on wake and require a fresh frame before reacquiring
lighting. If normal saved lighting is enabled, define whether it should be
temporarily blanked during sleep and restored on wake; do not persist sleep off.

Default capture follows current focus, so exiting a game naturally samples the
Steam UI instead of a pinned app's last frame. This is useful for the first
manual Ambilight mode. A future game-only policy can release on game exit using
Armada's existing game lifetime tracking (`PerfManager`/pidfd and per-game
configuration), not guessed Steam process names. Document that Steam UI is
sampled by the initial mode, including its overlays as supported by capture.

Unchanged commits can mean a legitimate static scene. Treat frame silence as
staleness only under an explicit conservative timeout policy; distinguish stream
disconnect, suspend and game lifecycle from static content.

### Costs and measurement gates

- At 32×18 BGRx: 2,304 bytes of visible pixels/frame, approximately 45 KiB/s at
  20 frames/sec or 270 KiB/s at 120. Four payload buffers are about 9 KiB, but
  Vulkan allocation granularity and PipeWire/library/process memory add more.
- CPU sampling at 20 Hz touches 11,520 pixels/sec. Expected arithmetic overhead
  is small; process CPU, driver/sysfs time and actual RSS must be measured.
  Do not advertise an unmeasured sub-1% CPU number.
- Twenty-four channel writes per changed dual-color output imply up to 480
  sysfs writes/sec at 20 Hz before caching. Hardware bus/driver cost is unknown
  and could dominate sampling. Preserve profile/gamma behavior in the RGB layer.
- A 32×18 capture dispatch has few workgroups, but submission and synchronous
  GPU completion may dominate its cost and add compositor frame latency.
  Capture can occur at display refresh even when LEDs update at 20 Hz.
- Consumer and producer may briefly negotiate output-sized initial buffers;
  bound this startup and reject unsupported requested-size negotiation.
- LED update spacing (50 ms) and smoothing add intentional visual lag, not
  necessarily game latency. GPU wait and compositor scheduling may add game
  latency; only A/B measurements can establish whether it is acceptable.

Expose accepted format, requested/actual size, stream state, received frame rate,
LED tick rate, changed-write rate, sample age, processing/write time histograms,
process CPU time, RSS, reconnect/drop counts and restore outcome. Log summaries
periodically, not per frame. No images or game pixels in logs.

Before accepting the method, benchmark three separate cases: capture only,
synthetic colors to LEDs only, and complete pipeline. Use consistent in-game
scenes with baseline/on/off runs, p50/p95/p99 frame time, compositor CPU, GPU
utilization and battery discharge under matched brightness/power conditions.
If capture's GPU wait materially affects tail frame time, stop: a client-side
FPS limit is not a fix. Then consider a small upstream producer-side throttle
or asynchronous reduction API, rather than fall back to continuous screenshots.

## Phase 3 gate

Before implementation/install, agree on the native pilot and coordinate device
capture/LED ownership. First run a bounded unprivileged registry/format probe,
then a capture-only test without changing LEDs. Do not install packages, replace
the system RGB binary, restart Steam, launch a game, or write hardware just to
prove assumptions. Build in an external Linux/aarch64 environment and stage a
separate pilot binary after approval.

## Phase 4 validation plan

Exact runnable commands will accompany the prototype, after its actual CLI and
unit names exist; there are deliberately no invented prototype commands here.

1. Fake LED filesystem tests: opposite left/right colors, correct gamma and
   brightness boundaries, disabled state, invalid colors/targets, missing nodes,
   partial-write failure, unchanged saved JSON, manual takeover and restoration.
2. Pure sampler tests: split red/blue, all black, single-color output, 4:3
   pillarboxing, letterboxing, very dark nonblack scenes, saturated patches,
   rate-independent smoothing, zero smoothing and resume reset.
3. Bounded capture-only pilot: verify the advertised node, BGRx byte order,
   orientation and actual reduced dimensions on Steam UI. Check no other capture
   consumer was affected and no game/input/focus changes occurred.
4. Synthetic left-red/right-blue output with the user visually confirming stick
   identity, then stop and confirm saved settings/hash and actual hardware state.
5. User-operated fullscreen and 4:3 games: observe expected colors and compare
   basic/ignore-near-black modes; no unattended gameplay/input.
6. Steam overlays and game exit: confirm focus-following behavior, never frozen
   last-game colors after stream disconnect.
7. User-operated fake suspend and available real suspend: LEDs stop updating
   before freeze, remain in the intended sleep state, no busy loop, fresh frames
   and filter reset after resume.
8. Terminate capture, RGB worker and supervisor separately with TERM and KILL;
   disconnect PipeWire/Gamescope only in a dedicated approved session. Verify
   watchdog/ExecStopPost restoration, no orphan writer and no stale lease.
9. Consistent gameplay baseline/capture-only/LED-only/full-pipeline measurements.
   Process CPU alone cannot establish negligible game or battery impact.

## UI integration after the pilot

Prefer extending Armada Control's existing RGB section/backend after validating
the pipeline. UI operations start/stop/configure one native service; never send
per-frame colors from Decky. Reuse privileged control transport for management,
keep capture as the session user, and keep hardware ownership in armada-rgb.
Controls: enabled, brightness, saturation boost, time-constant smoothing, update
rate, independent/single color and near-black/custom sampling. Persist those
settings separately from normal RGB state. Surface unavailable/conflicting
capture and restoration failures to the user. No polished UI in the pilot.

## Unresolved questions

1. Does the installed Gamescope build accept requested-size negotiation and
   produce the expected oriented, focus-following BGRx stream without conflicts?
2. Are capture synchronization and HTR3212 channel writes cheap enough during
   real gameplay, including tail frame times and battery consumption?
3. Is a bounded native capture/LED pilot approved now, and who owns the device
   during visual, suspend and gameplay checks?
