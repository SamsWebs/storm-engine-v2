# Changelog

## [Unreleased]

## [2.8.2] - 2026-12-30

### Fixed

- **`NetSnapshotDelta` overflowed a signed integer.** `Create` subtracted and
  `Apply` added two `int32_t` directly, and `Apply`'s difference is read from a
  peer's packet, so a crafted one was undefined behaviour. Both now work modulo
  2^32; the bytes on the wire are unchanged for every delta that was defined.

## [2.8.0] - 2026-10-06

### Added

- **`TileRecord` + `TileRecordReader` + `WriteTileRecord`** (2.8.4, P39) — the
  `.map` record, in `common/tilemapFormat.h`. The version header moved here in
  2.5.1; the 22-field record was still parsed by hand in two places, and
  `SaveMap` spelled the field order out a third time.

  This fixes **two live bugs in the editor**, not just the duplication:

  - `LoadMap` read no version header, so it read `storm-map` as the first
    record's group name and loaded **zero tiles** out of any map the engine had
    written — the editor could not open a 2.7.0 map.
  - `LoadMap` did `mapFile >> animated;` with no pushback, so a record omitting
    its animation flag consumed the next record's group token and ended the map
    there. The engine's copy had been fixed for exactly this; the editor's had
    not.

  A truncated record is now **reported** rather than silently ending the load.
  16 specs, no file or filesystem required.

- **`common/input/inputHub.h`** (2.8.2, 2.8.3) — an input hub. `ActionMap`
  had specs and no consumer since it landed, and the reason is that every
  game polls SDL itself: the queue is drained by whichever state is on top
  (a state pushed *underneath* freezes, and a pad plugged in behind a child
  screen is never enumerated), hot-plug state is per-state, and edges are
  shared, so a new screen inherits the previous screen's *was down*.

  `InputHub` owns the devices and the poll; each state still owns its own
  `ActionMap`, which is what gives a new screen a clean edge state. The
  split works because `Keyboard` clears only its edges in `BeginFrame()`,
  so within a frame they can be read any number of times — one device, many
  edges. `ActionMap` is unchanged.

  `SDL_QUIT` belongs to no device and to no binding, so once the hub owned
  the poll nothing else would ever see it; `SawQuit()` latches it.

  `examples/shooter` adopts it: one hub in `Game`, one `ActionMap` per
  state, three hand-rolled polling loops and six hand-rolled key flags
  removed. The linked binary now contains exactly one `SDL_PollEvent` call
  site, inside `storm::InputHub::Poll`; it used to have one per state.

  Two limits the conversion exposed, both still true: `ActionMap` binds
  discrete buttons, so a trigger is an analog axis read straight off the
  pad, and `ActionBinding` holds one pad button per action, so "B or X"
  has no expression yet.

- **`common/audio/mixer.h` + `common/audio/soundMixer.h`** (2.8.1) — a mixer.
  The engine decoded and cached sounds and stopped there, so everything after
  `GetSound` was the game's problem, and the one desktop example with audio
  shows the shape of it: `Mix_PlayChannel(-1, chunk, 0)`.

  `-1` is "first free channel". The channel a sound lands on is whatever
  happened to be free, so a burst of quiet moves can occupy every channel and
  leave an explosion with nowhere to go — the loud thing is the one you drop.
  There was also no volume model above SDL_mixer at all.

  New: `SoundPriority`, `kLowestPriority`, `kNormalPriority`,
  `kHighestPriority`, `kFullVolume`, `ChannelVerdict`, `ChannelDecision`,
  `ChannelPolicy`, `VolumeModel`, `SoundMixer`. Bridged in
  `compat/global.h` (204 names).

  **Split the same way the rest of the engine splits.** `mixer.h` is the
  policy — pure, header-only, no SDL_mixer, and therefore spec'd without an
  audio device, which is what CI has. `soundMixer.h` is a thin layer of calls
  SDL_mixer already has. That is the arrangement `common/net/hostAddress.h`
  uses, and the reason is the same: the ranking rule was worth testing and the
  socket was not.

  The channel rules, in order, because the order is the design: a free channel
  is always taken (contention must not become a gate on *starting*); otherwise
  steal the least important busy channel, but only if it is **strictly** less
  important than what is arriving; otherwise drop. Strictly-less is the
  load-bearing word — letting an equal priority cut off its equal makes two
  sounds of the same class fight over one channel forever, with the winner
  decided by frame timing. Ties resolve to the lowest channel index so the
  same frame makes the same choice twice.

  **The engine does not own music.** There is no `PlayMusic`, which is a
  decision rather than a gap: SDL_mixer has one music channel and a game with a
  score or dynamic music needs to hold that handle itself. `ApplyMusicVolume`
  exists so such a game still obeys the same settings screen. Owning the music
  channel on the game's behalf would be the same failure as owning the input
  poll — convenient right up until the game needs the thing it cannot get.

  20 new specs (`specs/audio/mixer.spec.cpp`), 761 total, 3 sabotages all
  caught. `examples/netplay-checkers` converted off `Mix_PlayChannel(-1, ...)`,
  which is the half that makes this not another `actionMap.h`: the three sounds
  are ranked win > capture > move, so a burst of moves can no longer hold
  every channel against the win.

  **What is not spec'd, deliberately:** the device half. `Open`, `Close` and
  the actual `Mix_PlayChannel` call need a sound card, and a case that needs
  hardware to run is a case that will silently stop running — the same
  reasoning `specs/tilemapFormat.spec.cpp` records for the map reader. The
  policy carries the decisions; the device carries none.

  `SoundMixer`, `VolumeModel`, `ChannelPolicy` and `ChannelDecision` are
  pinned in `specs/layout.spec.cpp` (112, 12, 4, 8). None crosses a `.so`
  boundary, so none is an inter-library ABI, but a game holds a mixer and the
  two policy types are small enough to embed in its own settings struct.

## [2.7.0] - 2026-10-04

### Added

- **`common/tilemapFormat.h`** (2.5.1) — `.map` files can declare a format
  version, and one build refuses a version it does not know instead of
  half-reading it.

  New: `kTileMapFormatMagic`, `kTileMapFormatVersion`,
  `kTileMapFormatMinVersion`, `TileMapVersionState`, `TileMapVersion`,
  `ReadTileMapVersion`, `TileMapVersionLine`, `TileMapVersionRefusal`.

  The header is written and read by the *same* function: `SaveMap` and
  `SaveColliders` in the editor call `TileMapVersionLine()` and the engine's
  loader validates exactly what it emits, so the writer cannot stamp a version
  the reader would reject. A map with **no** header reads as version 1 and loads
  unchanged, so every map written before this existed keeps working.

  Header-only and pure — the reader takes a `std::istream`, so no `.cpp` was
  added under `common/` and nothing had to be added to `engine-sources.txt`.
  23 new specs (18 in `specs/tilemapFormat.spec.cpp`, 5 in the loader's), 717
  total. Bridged in `compat/global.h` (188 names).

### Fixed

- **A `.map` whose animation flag was omitted on any record but the last loaded
  as an EMPTY MAP** (2.5.1). The flag is the only optional field in a record,
  and reading it as an int could not tell "this record omitted it" from "the
  file ended" — an int extraction that hits the next record's group token
  (`tiles`) sets failbit exactly as one that hits EOF does, so the only test
  available was `eof()`, which fires on the last record only. Measured on a
  3-record file before the fix: 0 of 3 tiles loaded, with a diagnostic blaming
  truncation. The token is now read as a string and one that is not numeric is
  pushed back as the next record's group. A record that legitimately omits the
  flag is no longer reported as an error either.


- **`NetSocket::Open` failure classification, and a Switch platform init**
  (2.7.2) — `NetSocketsInit()` gains an `#elif defined(__SWITCH__)` arm
  calling `socketInitializeDefault()`, so `socket()` no longer returns -1 on a
  Switch where the `bsd:` service was never started. `Open`'s three failure
  stages now report separately — `PlatformInit`, `Socket`, `Bind` — where one
  shared line made a missing platform init read as a socket problem, which
  reads as a firewall problem. The platform-init line also carries the decoded
  libnx `Result` (`NetResultModule` / `NetResultDescription` /
  `NetResultText`), because "socket init failed" without the code is four
  guesses and a reboot.

  New: `NetSocketOpenFailure`, `NetClassifySocketSetup`,
  `NetSocketOpenFailureMessage`, `NetResultModule`, `NetResultDescription`,
  `NetResultText`. 18 new specs, 694 total. Bridged in `compat/global.h`
  (180 names).

  **Two latent Switch build breaks fixed, both hidden behind `common/net/`
  being excluded from that build until 2026-09-23:**
  `common/net/netSocket.cpp` used `INET_ADDRSTRLEN`, which devkitA64's headers
  do not define, so the file had never compiled for Switch at all; and
  `common/net/hostAddress.cpp` called `getifaddrs` with no Switch
  implementation. The second one falsifies the 2.7.1 entry's claim that
  `hostAddress.cpp` "reaches Switch and Android" — being in
  `engine-sources.txt` gets a file *compiled*, not working. `hostAddress.cpp`
  now has a `__SWITCH__` arm returning no candidates (there is no `ifaddrs.h`
  and no libnx equivalent), so a Switch lobby reports "no address found" rather
  than a stale DHCP guess. The ranking half is pure and still works there.

  Verified: all 14 engine TUs cross-compile under devkitA64 and
  `examples/nx-platformer` links an 8.4 MB `.nro`. **Not** verified: behaviour
  on hardware. Nothing here has run on a console.

- **`common/net/hostAddress.h` / `.cpp`** (2.7.1) — the engine can now tell
  the host its own LAN address, with the ranking rule split into a pure,
  header-only, spec'd header and the enumeration left as a thin platform layer
  (`getifaddrs` on POSIX, Winsock hostname resolution on Windows).

  The rule exists because "the first non-loopback address" is wrong. Every
  machine has several and they are not equally useful: a developer laptop
  carries 127.0.0.1, a docker0, a veth pair, a VPN tunnel, and exactly one
  interface a player on the same network can reach. `getifaddrs` returns them
  in kernel order, so that rule picks the docker bridge on most Linux machines
  and the symptom is "it works on my machine" pointing nowhere near the cause.
  On the machine this was written on the rule picks `wlp82s0` (172.20.2.65)
  over loopback and two container bridges.

  Loopback is never returned. **Public ranks below private**, because a public
  address on an interface is usually the WAN side or a VPN endpoint and the
  player on the sofa reaches neither. A candidate with no address is not a
  candidate. The wireless flag is a nudge *within* a class and never across
  one. `Ranked()` (for a lobby UI — a player on a different subnet may only
  reach the second card) and `ChooseBest()` (for a default) both exist, and the
  spec asserts the answer is **order-independent**.

  14 new specs, 676 total. `.cpp` added to `engine-sources.txt` so it is
  compiled into the Switch and Android builds — see the 2.7.2 entry above:
  compiling it for Switch is what showed there is no `getifaddrs` there, and
  it now returns no candidates rather than pretending to work. Bridged in `compat/global.h` (174 names) — note that
  `Score`, `Ranked` and `Classify` are short and generic, so a 1.x game that
  force-includes the bridge and has its own `Score` must qualify this one.

- **`common/debugOverlay.h`** (2.4.5) — `DebugStats` (the numbers) and
  `DebugOverlay` (the numbers plus visibility and a `Draw()`). FPS, frame time,
  entity count, per-system timings and the last few `Err` lines, toggled by the
  state calling `Toggle()`.

  **`DebugStats` is pure and takes its clock from the caller** — it never calls
  `SDL_GetTicks`. If the clock were inside, every spec would be a timing
  assertion, and a timing assertion is a flaky assertion that gets deleted.

  The rules that are easy to get wrong, all spec'd: fps is a window average
  over the samples **actually fed**, not over the window size (dividing by the
  full window on frame one reports 1/64th of the real rate); the window is a
  **ring**, so one 200ms hitch ages out rather than poisoning the rate forever;
  no elapsed time reports **0, not infinity**; a **negative** delta (a clock
  that jumped backwards on resume) counts as zero rather than being subtracted;
  only the **slowest** system is named; a `BeginSystem` with no `EndSystem` is
  **dropped**, because printing the time since it opened is a confidently wrong
  number; and the last errors are the **most recent, newest first**.

  Register it in the `OverlayList` from 2.4.1 and it is drawn *before* the
  present — an overlay drawn after the present is one nobody ever sees, which
  is a diagnostic worse than none because it looks configured. 11 new specs, 662
  total. Bridged in `compat/global.h` (160 names).

- **`stormengine2/version.h`** (2.4.4), and the release number is now written
  **once**. `Makefile.debian`'s `VERSION ?=` is the single source;
  `scripts/generate-version.py` generates `common/version.h`, `Makefile.win` and
  the seven `data-ver` values in `web/index.html` from it, and `--check` runs in
  `pr-validate.yml` and `scripts/release-check.py`.

  The header gives a binary the ability to answer which engine it was built
  against: `kEngineVersion`, a major/minor/patch triple, `kEngineVersionString`
  ("v2.3.1"), `VersionString()` and an exact `VersionEquals()`. Being a library
  the engine cannot print, so this is the answer a consumer gets;
  `examples/platformer` adopted it in a `--version` switch and the built binary
  reports `v2.3.1`.

  This closes a gap that was live until now: the number was hand-written in four
  places and the release workflow's pre-release gate reads only `Makefile.debian`,
  so a tag could ship green while the project page advertised the previous
  release and its download button copied a package filename that did not exist.
  The page is stamped through its `data-ver` attributes, so the 2.0.0 migration
  notes on the same page stay as the history they are.

  `Makefile.debian` is the source rather than a root `VERSION` file on purpose:
  the release workflow parses that line with a sed, and its own comment records
  that the step once failed *open* on a parse it did not recognise. Rewriting a
  gate documented as having to fail closed, to accommodate a tidier layout, is
  the wrong trade.

  5 new specs, 651 total. **None of them pins the literal version** — a spec
  that pins "2.3.1" fails every release and gets deleted. Bridged in
  `compat/global.h` (158 names).

- **`text.h` grows three verb groups** (2.4.3). All additive; existing
  signatures untouched.
  - **`Text::DrawRight`** — the third alignment, so left/centre/right all exist
    and nobody computes the offset by hand. A hand-computed right offset is off
    by the difference between the measured width and the guess, which is
    invisible until the string changes.
  - **`Text::FitText` / `Text::DrawFitted`** — a measured fit that *marks* a
    truncated string. Drawing a long string anyway and letting it run off the
    edge, or clipping it, both leave the player looking at something that looks
    deliberate. Returns `FittedText{size, text, truncated}` so the drawn pixels
    and the reported truncation cannot disagree. The mark is inside the limit
    (cutting to the limit and *then* appending the mark overflows by the mark's
    width); cutting is on a character boundary (a byte-wise UTF-8 cut leaves a
    lone continuation byte TTF renders as a replacement box); text that fits is
    returned byte-for-byte unchanged; and if not even the mark fits the result
    is empty and still flagged truncated.
  - **`Text::FitFooter` / `Text::DrawFooter`** — a footer as a list of parts,
    broken **only between parts**, with the separator between parts and never at
    the end of a line. A part too wide for the limit gets a line to itself
    whole and is flagged `overflow` rather than cut — a control name sliced in
    half is worse than one that overhangs. Parts past the line budget are
    dropped and flagged. `FooterLayout::width` is the widest line, which is what
    a caller right-aligns against.

  20 new specs against the real font fixture, 646 total. Bridged in
  `compat/global.h` (151 names). **This item found a real bug in its own first
  implementation**: `FitText` began its cut at the empty prefix and only ever
  shrank, so it returned a bare `…` for every width from 40px to 120px. The
  "never wider than the limit" case passed, because `…` is narrower than the
  limit — only a case pinning the surviving text caught it.

- **`stormengine2/ui/scale.h`** (2.4.2). `UiScale(windowHeight)` with `Px(v)` /
  `FontPt(basePt)`, plus the free-function forms `Px(v, h)` / `FontPt(pt, h)` for
  call sites too deep to want a scale object. Pure, SDL-free, header-only, and
  exception-free (Switch compiles with exceptions off).

  It exists because a layout's halves can drift apart on a screen nobody tested
  on: a game that scales fonts but not literal offsets gets a 4K layout whose
  two halves disagree, and a game that scales both by separately-computed
  factors gets the same thing more slowly. Neither announces itself — the layout
  is correct at the resolution it was authored at.

  Reference height **720**, and scaling is the identity there. Rounding is half
  away from zero, so no pixel column loses half a pixel at 1.5×. A positive
  value never rounds to 0 (a 1px border does not vanish at 480p) while 0 stays
  0 and negatives keep their sign (a negative offset is an edge running off the
  screen; clamping it would push it on-screen). The result is monotonic, so
  adjacent columns cannot swap widths between resolutions. A non-positive window
  height is clamped to the reference rather than trusted. The free functions
  agree with the type exactly — a layout picking up two scalings depending on
  which call site wrote it is the original bug in disguise. 11 new specs, 626
  total. Bridged in `compat/global.h` (149 names). No consumer action: opt in.

- **`GameState::Present()` and `OverlayList`** (2.4.1). `Present(renderer_,
  overlays)` draws every registered overlay and then presents the frame, in one
  call, so the ordering cannot be got wrong by the caller. The motivating
  defect: on Android the touch overlay must be drawn *before* the present, and
  a state calling `SDL_RenderPresent` itself ships a menu with invisible
  controls that looks correct on every other platform.

  The overlay list is the **game's** member, not `GameState`'s — `Present`
  takes it by reference and `OverlayList` is a standalone type. That is what
  keeps `Present` non-virtual with no new member, so `GameState`'s size and
  vtable are unchanged and a 2.4.x minor costs no game a layout change it did
  not ask for. Draw order is registration order (later on top); re-adding a
  name replaces in place and keeps its position, so a HUD re-registering every
  frame cannot climb the stack every frame. `Add` refuses an empty name and a
  null callback; `Present` tolerates a null renderer.

  It cannot stop a state calling `SDL_RenderPresent` directly — nothing in C++
  can, short of owning the renderer — and the header says so rather than
  overclaiming. Adopting it is the fix. `OverlayList` is bridged in
  `compat/global.h` (145 names). 11 new specs, 615 total. `examples/platformer`
  adopted it.

- **`tools/screen-sweep.py`** — a controls sweep for the examples. It drives
  any example under a private Xvfb, presses one key per fresh process (a
  keypress that opens a screen otherwise leaves you measuring the next one), and
  reports the changed-pixel count and bounding box against a measured idle
  baseline. Its purpose is to make looking cheap and to catch byte-identical
  frame pairs automatically, because a dead input path is invisible to the spec
  suite, which asserts on state and never presses a key. It reports rather than
  concludes: `examples/puzzle` draws its PAUSED overlay in 1,039 px against a
  6,144 px idle floor, so a threshold would call a working feature dead. Local
  tool, not in CI — the CI image has no Xvfb. No public API change.

- **`docs/RELEASING.md` and `scripts/release-check.py`** — the release
  checklist, and the gate that keeps it honest. The version is hand-written in
  four places and the release workflow validated one of them, so a tag could go
  out green with `web/index.html` advertising the previous release. The script
  asserts the four sites agree, that `engine-sources.txt` still matches
  `find common`, that the compat probe is fresh, and that the checklist's
  coverage claims are still true — a workflow gaining a devkitPro or NDK build,
  or losing a release job, fails the gate instead of leaving the matrix
  quietly wrong. No public API change.

  `sizeof(AssetStore)` 256 → 272 (two `unique_ptr`s); `layout.spec.cpp`
  updated with the reason.

- **`common/assetPath.h` and `docs/assets.md`** (2.5.2) — the asset path
  convention, made public, written down, and completed with the third piece.

  `AssetStore::PackEntryName` was **private**, and that was the whole defect: a
  game cannot reuse a convention it cannot see, so a game reimplemented it,
  spelled one path `"./assets/gfx/x.png"`, and the pack was silently skipped
  for that asset — which reads as "the pack is broken" and sends the next
  person to debug the pack instead of the path. It is now a one-line delegation
  to the shared rule.

  New: `AssetPath`, `AssetFilePath`, `AssetOverridePath`,
  `AssetOverrideExists`, `ResolveAssetFile`, `JoinAssetPath`.

  There is **one** asset path, not several that happen to agree: relative to the
  assets root, and simultaneously the game's logical path and the pack's entry
  name, because a pack's entries *are* relative to the assets root. Two rules a
  reimplementation would get wrong, and both are spec'd: backslashes are
  normalised to forward slashes (a pack built on Windows otherwise misses on
  every other platform), and at most one `assets/` prefix is stripped (a real
  directory can be called `assets`). `..` is deliberately not resolved — a pack
  entry name is a key, not a location.

  `ResolveAssetFile(gamePath, readableBase, writableBase, &which)` is the third
  piece: "shipped content is read-only, the player's replacement lives beside
  the save" as one call instead of a per-game convention. It creates and writes
  nothing, and an empty `writableBase` means "no override support".

  22 new specs, 741 total, 13 sabotages all caught. Bridged in
  `compat/global.h` (194 names). No behavioural change to an existing caller.

- **`AssetStore::ReadBlob` — raw bytes for loads the store does not cache.**
  For a caller that needs a surface, or any loader `AssetStore` does not wrap:
  a pixel-processing pipeline, the window icon, a font the game opens itself.
  `ReadBlob("assets/gfx/x.png", &bytes)` returns the same bytes the texture
  path would have loaded, from the pack when the pack holds the entry and from
  the loose file when it does not — the same `assets/`-stripping convention as
  the `Add*` calls, and the same automatic fallback for anything a built pack
  cannot contain, such as the player's `data/` cache. The bytes are a **copy**:
  two reads of one entry never alias, and a blob outlives the store.

  The bytes are a copy *because* a `std::vector` out-parameter cannot alias,
  which makes it a contract worth stating rather than a fact worth assuming —
  so both halves are now spec'd (`specs/assetStorePack.spec.cpp`).

  **Whose lifetime is the blob?** Every load in the store is either synchronous
  or lazy, and the two have different rules. SDL_image and SDL_mixer decode
  inside the call and free the RWops on every path, so their blobs are dead the
  moment the call returns. **SDL_ttf does not** — it keeps the RWops and reads
  glyphs at *render* time, so a font's bytes must outlive the font, and the
  failure surfaces minutes later as garbage glyphs or a crash with nothing
  pointing back at the load. So: a texture or sound built from a `ReadBlob`
  result can let the vector go immediately; a `TTF_Font` cannot. That rule used
  to live in a downstream game's header comment; it is now a table next to the
  function, measured from the implementations rather than assumed.

- **`AssetStore::AddTextureFromSurface` — the missing half of `ReadBlob`**
  (#81) — `AddTextureFromSurface(renderer, assetId, surface)` takes an
  `SDL_Surface *` you already built and stores it as a texture, so the
  `ReadBlob` → process → load path finally closes.

  `ReadBlob` documents itself as existing for "pixel-processing pipelines", and
  before this a caller that processed the bytes had nowhere to put the result:
  every `Add*` takes a **path**, and the surface-taking `StoreTexture` is
  private. So a palette recolour, a palette swap, or a window icon built from a
  pack entry was reachable up to the last step and blocked on it — a promise in
  a doc comment that the API did not let anyone keep.

  **Ownership: it takes the surface and frees it.** `SDL_CreateTextureFromSurface`
  copies, so the surface is dead the moment the call returns; pass one you own,
  not one you intend to keep. Replace-and-free for the id is unchanged — this is
  a door onto the store's one rule, not a second copy of it.

  Documented here because the entry was missing, not because the API is new:
  the commit that added it landed without a `CHANGELOG.md` line, which is the
  same gap `ReadBlob` had and this file had to be reopened for twice in a day.

- **`AssetStore::LoadPack` — the one-choke-point pack wiring.**
  A game calls `LoadPack("assets.pak")` once at startup; afterwards every
  path-based `AddTexture`/`AddFont`/`AddSound` whose blob is in the pack
  loads from it, with the entry name being the path minus its leading
  `assets/`. Paths the pack does not hold fall back to the loose file, so a
  development tree with a partial pack still works and no call site
  changes. A missing or corrupt pack file is logged and simply leaves the
  loose-file contract standing. The store owns the pack's stream for its
  lifetime — the same lazy-read rule that keeps pack-font blobs alive.
  `sizeof(AssetStore)` 256 → 272 (two `unique_ptr`s); `layout.spec.cpp`
  updated with the reason.

- **One canonical engine source list** (`engine-sources.txt` at the repo
  root). `Makefile.debian`, `Makefile.win`, `examples/nx-platformer` and
  `examples/android-platformer` all read it instead of globbing `common/`
  themselves. The Switch Makefile's non-recursive wildcard used to compile
  only the six top-level `common/*.cpp` files and silently drop all seven
  under `common/net/`; the list has all 13. Adding a `.cpp` under `common/`
  means one line in one file (or a regenerate), not a fix in four build
  systems. `make -f Makefile.debian check-engine-sources` and a
  `pr-validate.yml` step fail the build if the list drifts from
  `find common -name '*.cpp'`. 604 specs.

- **`TileMapLoader` no longer stops mid-file in silence (P17 residual).**
  The editor-format reader put every header field in the `while` condition
  and never checked the optional collider/animation tails. A truncated or
  non-numeric record therefore either dropped the rest of the file with no
  diagnostic, or — when the header had been read and only the tail was cut
  short — pushed a corrupt `Tile` with `hasCollider`/`isAnimated` set and
  the dimensions left at zero. Each tail is now checked: on failure the
  loader logs which record failed and after how many complete tiles, keeps
  the tiles already parsed, and stops without pushing the incomplete record.
  A clean EOF after a full record is still a normal end of file (including
  a last record that omits the animation flag), not an error. Division by
  zero when both the constructor `tileSize` and the record's tile width
  are zero is now reported instead of trapping. 604 specs.

- **The PR gate's source-list check had never matched anything.**
  `pr-validate.yml` filtered blank lines with `grep -v '^[[:space:]]*$$'`,
  and in bash `$$` expands to the PID — so the pattern was
  `^[[:space:]]*<pid>$` and matched nothing. It was latent until the
  canonical-source-list slice regenerated `engine-sources.txt` with a
  leading blank line, at which point **every PR failed** with a diff
  reading "the list is stale" when the list was correct and the filter
  was broken. Both halves fixed: `$$` → `$`, and the stray newline
  removed. The repaired gate was sabotage-tested — deleting a real
  source and appending a phantom one are each still caught.

- **`VersionHeaderSpec` could not see the makefile in the CI image.**
  The spec opened `Makefile.debian` relative to the CWD, but
  `Dockerfile.debian` copies it to `/opt/library/Makefile` — the rename
  being what lets bare `make` work in the image. The `fopen` returned
  null, the helper returned `""`, and the first assertion failed with
  "Expected: false, Actual: 1"; the assertion that actually compares
  `kEngineVersion` never ran. Tried under both names now. It had been
  invisible for as long as the gate above it was failing first, which
  means **the suite had not executed in CI at all** since that slice
  landed.

- **`ci-build-examples.sh` carried a second copy of `LIB`.** The examples
  were linked with a hand-written copy of `base.mk`'s flags that still
  named `-ltinyxml2` and `-llua` after `base.mk` had deliberately dropped
  both, and had lost the `pkg-config gtk+-3.0` half — so the first example
  died on `cannot find -ltinyxml2` with a correct build list in
  `base.mk`. The override existed to keep `-lnfd` off the examples' link
  line, and `-lnfd` has been in `EDITOR_LIB` rather than `LIB` for a
  while, so the reason was already stale when the copy was written. The
  examples now link with `base.mk`'s `LIB`, unmodified.

### Web

- **Center Ice Hockey is now Rink Dynasty**, and it has shipped. The
  hero figure's `alt` text, its tag and its caption all described a
  game that no longer existed under that name.

- **Total Futbol added** to the hero as a second figure, tagged
  `In progress`, linking to its itch.io page. Both games now link to
  itch.io.

- **The two hero figures are one grid item.** `.hero-grid` is a
  two-column grid at ≥1000px; the figures were siblings inside it, so
  the second became a third grid child and wrapped to row 2, column 1 —
  below the install block, in the wrong column. Wrapping them in one
  `.hero-shots` div is what the `.reveal + .reveal` margin rule was
  written for.

- **The spec count on the page was 65 stale** — "676 specs" against a
  suite that runs 741. Corrected here and in `CLAUDE.md`. The counts in
  `docs/TECH_DEBT.md`, `docs/ROADMAP.md` and `PROJECT_REFERENCE.md` are
  point-in-time records and are deliberately left alone.

## [2.3.1] - 2026-09-08

### Added

- **A pack file: the game's assets in one opaque file.**
  `<stormengine2/packFile.h>` — header-only, SDL-free, exception-free.
  `PackWriter` (build-tool side) assembles named blobs into a single file;
  `PackReader` (game side) opens it once and reads blobs back by name with a
  seek and a read. No compression — bytes go in and come out pixel-exact, so
  palette-exact sprite recolouring keeps working — and no encryption: the goal
  is that there is no assets folder to browse or edit, not DRM. Every failure
  is a `bool`, so the Switch build's `-fno-exceptions` is respected, and both
  structs are pure C++ spec'd headless through `std::stringstream`.

  Format v1: `"SPAK"` magic, u32 version, u32 count, per entry {u16 nameLen,
  name, u64 offset, u64 size}, then blobs, all little-endian. Open
  bounds-checks every index entry against the file length (by subtraction, so
  u64 offset+size cannot overflow the check) and refuses a truncated header,
  so no corrupt pack can make `Read` resize to an attacker's number.

- **AssetStore can load from the pack.**
  `AddTexture` / `AddFont` / `AddSound` gain `PackReader` overloads with the
  same error contract as the path loads: a missing entry, an empty blob, an
  oversized one or undecodable bytes log and store nothing. The load was not
  the hard part — the lifetime was. SDL_ttf retains the RWops a font was
  opened with and reads glyphs lazily at render time, closing it only in
  `TTF_CloseFont`, so the store keeps a pack-loaded font's blob alive in a
  new `fontBlobs` map for the font's lifetime (which grows `AssetStore`
  208 → 256 bytes; `layout.spec.cpp` pins the new size). The texture and
  sound loaders decode synchronously, so their blobs can die with the call —
  verified against the vendored SDL sources. The triplicated
  "re-adding an id replaces and frees the old asset" branch is now one
  private `ReplaceOrStore`; pack guards live in one `OpenPackEntry`.
  `assetStore.h` forward-declares `PackReader`, so the pack header's include
  cost on every state TU is zero. 591 specs green; the whole suite run under
  valgrind: 0 invalid reads, 0 definitely lost.

### Fixed

- **The compat probe and the pre-commit hook no longer fight.** The hook
  reformatted the GENERATED `specs/compat/bridgedNames.h` when it was
  committed, but CI byte-compares that file against
  `scripts/generate-compat-probes.py --check` — main failed the check as a
  result. The generated file is restored to the generator's canonical bytes
  and excluded from the hook.

### Web

- Site updated before Labor Day, GitHub links repaired, and the pages
  workflow bumped to `actions/deploy-pages` v5.

### Changed

- **The CI base image is bookworm, owned by this repo, and the binary floor
  moved with it.**
  The old base (`storminator16/igloo-testing:latest`, Debian bullseye,
  provenance unknown) died mid-release when bullseye's LTS ended 2026-08-31:
  its security suite was retired and swept, and `apt-get update` aborted
  three release runs before anything compiled (expired metadata, then 404s
  on the swept pool, then the same in the `.deb` install gate's container).
  The replacement is built from `docker/igloo-testing/Dockerfile` in this
  repo — Debian 12, every build dependency baked in, igloo + snowhouse pinned
  — and published per-arch as `storminator16/igloo-testing:bookworm`.

  The binary floor rises to **Ubuntu 22.04 / Debian 12**: bookworm's
  toolchain emits `GLIBCXX_3.4.29` and `GLIBC_2.32` version refs into the
  `.so` (compiler artifacts, not engine calls), so it cannot load on 20.04's
  glibc 2.31 no matter what `Depends:` says. Ubuntu 20.04 and bullseye leave
  the install gate with it. **Source consumers are unaffected** — the engine
  still compiles and runs against SDL 2.0.10 headers. With a 22.04+ floor the
  derived floors resolve as-is, so the old `2.0.12 → 2.0.10` symbols-file
  rewrite in the release workflow is deleted rather than grown: it existed to
  keep 20.04 installable, and its proof gate left with 20.04. `README`
  states the split plainly: 2.0.10 headers for source, 22.04 binaries.

## [2.3.0] - 2026-09-02

### Added

- **A lighting overlay, with no shaders.**
  `<stormengine2/lighting.h>` — `LightingOverlay::Build(renderer, Params)` once,
  `Draw(renderer)` last over the finished frame.

  Two quarter-resolution RGBA textures, built once and cached: a warm key layer
  whose alpha follows a radial falloff, and a cool vignette layer whose alpha is
  the **inverse** of the same falloff. `Draw` is two `SDL_RenderCopy` calls
  regardless of screen size.

  The pairing is the technique, not a detail. One warm layer is a colour filter;
  the cool layer where the warm one is absent gives the frame two colour
  temperatures with a boundary between them, and the eye reads that boundary as
  illumination. Quarter resolution is why it is cheap and costs nothing
  visually — the upscale's bilinear filter does the smoothing a full-resolution
  falloff would have computed per pixel.

  No shaders means the plain SDL2 renderer, so Switch and Android work as-is,
  which is what makes this engine material rather than a desktop nicety. Like
  `text.h` and `collision/shapes.h` it includes no engine header, so a game with
  no `Registry` can use it.

  It is an **overlay a state drives, not light entities in the ECS** — the
  roadmap listed that as the design question to settle first, and it is settled.
  The technique is one key light and its complement, so there is nothing
  per-entity to store, and a `LightComponent` would imply a compositing pass the
  engine does not have. Light entities stay available later as an additive layer
  on top; the reverse would not have been.

  Draw it last: anything drawn afterwards is unlit, which is right for a HUD and
  wrong for the world. `Build` returns `false` on a null renderer or a
  non-positive size, and `Draw` on an unbuilt overlay is a no-op, so a failure
  costs the lighting rather than the frame.

  It compiles on the **supported SDL2 baseline, 2.0.10** (Ubuntu 20.04 / Linux
  Mint 20). `SDL_SetTextureScaleMode` arrived in 2.0.12, so it sits behind
  `SDL_VERSION_ATLEAST`, with the renderer-wide `SDL_HINT_RENDER_SCALE_QUALITY`
  as the fallback — saved and restored around the texture creation, since a
  game's own textures are none of this header's business.

### Changed

- **`ContactSystem`'s broadphase is a uniform grid**, where it sorted bodies by
  `minX` and stopped the inner loop at the first candidate past the current
  right edge. That is fine when bodies are spread along X and degrades to
  all-pairs when they are not — a column of platforms, a wall of bricks, a
  hockey rink, anything stacked. The grid has no preferred axis.

  Measured on a column of overlapping boxes, the case the sweep was worst at:
  0.13 ms at 500 bodies, 0.27 at 1000, 0.58 at 2000, 1.26 at 4000 — a little
  over 2x per doubling, where the sweep was quadratic on this input.

  **The output is unchanged, and that is pinned rather than asserted.**
  `GetContacts()` reports the same contacts in the same `(a.id, b.id)` order,
  and `SetPairFilter` sees candidate pairs in the same sequence — the specs
  compare a run at the derived cell size against runs at 0.5, 1, 7, 64 and
  100000, and across the small-scene threshold where the grid is skipped for
  all-pairs. A broadphase is an acceleration structure; if the answer depends on
  it, it is wrong.

- **`ContactSystem::SetCellSize(float)`** overrides the grid cell size. The
  default, and any value at or below zero, derives it per frame from the bodies
  present: twice their mean extent. Set it only with a measurement in hand — the
  derived value adapts to a game whose body sizes change between states, and a
  hand-picked one that was right for a level is silently wrong for the next.

  A body far larger than the grid — a level-sized floor collider beside
  player-sized bodies — is tested against everything rather than being written
  into thousands of cells, so it costs O(n) for that one body instead of
  degrading the whole frame.

### Fixed

- **A non-finite transform no longer makes the contact sweep undefined.** A NaN
  in `transform.position`, or a scale that overflowed to infinity, produced
  non-finite collider bounds, and `ContactSystem` sorted those in its
  broadphase. A comparator involving a NaN returns `false` in both directions,
  which reads as "equivalent" while the finite values still order among
  themselves — not a strict weak ordering, and `std::sort` on one is undefined
  behaviour rather than merely a wrong order. In practice it reads past the end
  of the range.

  A body whose resolved shape is not finite is now dropped before it reaches the
  comparator, and every finite body around it pairs exactly as before. The drop
  is per-frame, not a latch: a transform that goes bad and comes back collides
  again, because one bad frame should not ghost an entity permanently.

  It is reported once, throttled like every other ECS diagnostic, naming the
  entity and the usual upstream causes — a zero or overflowed scale, a division
  by a zero delta time, an uninitialised velocity. `RenderColliderSystem` drops
  the same body **silently**, and that asymmetry is deliberate: the sweep
  decides gameplay, so a body vanishing from it is worth a line, while the
  overlay redraws every frame and would print the same line 60 times a second.

  This predates circle colliders — the box path always had it — and no spec had
  ever fed the sweep a NaN. The shapes themselves were never at risk: every
  solver in `collision/shapes.h` tests `!(overlap > 0.0f)` rather than
  `<= 0.0f`, so a NaN already fell out as "no contact" instead of propagating
  into a normal. It was only the ordering step that was exposed.

### Added

- **`storm::IsFinite(const ContactAABB &)` and `storm::IsFinite(const ContactCircle &)`**
  in `<stormengine2/collision/shapes.h>` — the predicate above, exposed for a
  game running its own broadphase, which has the identical problem the moment it
  sorts.

## [2.2.0] - 2026-09-02

Circle colliders reach the ECS sweep, and the debug overlay draws them and takes
a camera.

**One behaviour changed for code that already exists.** `ContactSystem` and
`RenderColliderSystem` now require `TransformComponent` alone, so
`GetSystemEntities()` on either reports every entity carrying a transform rather
than the bodies carrying a collider. Nothing else in the public surface moved —
no signature changed, no type's layout changed, and `GetContacts()` is unchanged
— but a game that walked either system's entity vector expecting bodies has to
read `GetContacts()` instead. Both systems also scan their whole membership each
frame to narrow it back down, which is new per-frame work in a game with
thousands of sprites and a handful of bodies.

### Added

- **Circle colliders reach the ECS sweep.** 2.1.0 added the circle *math* —
  `ContactCircle`, and `Overlaps`/`Manifold` for every shape pairing — but left
  it unreachable from the entity side: `ContactSystem` required
  `BoxColliderComponent`, so a game wanting round bodies had to run its own
  broadphase. `CircleColliderComponent`
  (`<stormengine2/components/circleCollider.h>`) is the missing half, and
  `ContactSystem` now sweeps boxes and circles together and pairs them against
  each other. A round puck against square boards is one system again.

  ```cpp
  entity.AddComponent<CircleColliderComponent>(16.0f, glm::vec2(16, 16));
  //                                           radius, offset to the CENTRE
  ```

  Two conventions differ from `BoxColliderComponent`, both on purpose. The
  offset places the **centre**: a box has a natural top-left to anchor at
  `transform.position` and a circle does not, and anchoring its bounding box's
  corner instead would make the offset that centres a collider on a sprite
  depend on the radius. And the radius is a `float` where a box's extents are
  `int`, because a radius is usually half a sprite cell and rounding 3.5 px to 3
  or 4 is visible on a small body.

  `transform.scale` scales the radius by its larger absolute axis. A circle
  cannot be an ellipse, so a non-uniform scale has no correct answer; taking the
  larger axis never leaves a body quietly smaller than the sprite it stands for,
  where taking `x` would silently discard a deliberate `y` scale. The absolute
  value matters too — a mirrored sprite (`scale.x = -1`) keeps the collider it
  had rather than handing the solvers a negative radius. The offset, like a
  box's, is world pixels and is not scaled.

  An entity carrying **both** collider components is a game bug — the two shapes
  disagree about where the body is — but it resolves deterministically: the box
  wins, which is what leaves every pre-existing entity behaving identically.

  The broadphase sweeps a circle's bounding box and then runs the exact solver
  on whatever survives. That proxy is wrong at the corners, deliberately and
  conservatively: a circle contact always implies its bounding box overlaps, so
  nothing real is rejected before the real test runs.

- **`RenderColliderSystem::Update` takes a camera.**
  `Update(SDL_Renderer *, const SDL_Rect *camera = nullptr)` pans the outlines
  the way `RenderSystem` pans a non-fixed sprite. The overlay was world-space
  only, so a scrolling game drew every outline at the raw world position,
  nowhere near the sprite it belonged to — the debug tool was unusable in
  exactly the games that most need it. The parameter defaults to `nullptr`, so
  every existing `Update(renderer)` call keeps compiling and keeps its current
  behaviour.

  There is no `isFixed` equivalent, unlike `RenderSystem`: a collider is a body
  in the world, never a HUD element, so every outline pans.

- **`RenderColliderSystem` draws circles too.** The debug overlay traces a
  circle collider with a midpoint rasteriser — SDL2 has no circle primitive, and
  a debug outline is not worth a new dependency in the `.deb`. It resolves every
  shape through `ContactSystem::BoundsOf` / `ContactSystem::CircleOf` rather
  than repeating the offset and scale arithmetic, so the overlay and the sweep
  cannot drift: same box-wins rule, same larger-absolute-axis scaling, same
  centre-placing offset. A radius that truncates to zero — including a negative
  one — draws the centre pixel, so a body never vanishes from the overlay turned
  on to explain it.

  Outlines beyond 16384 px of radius, or 1e7 px from the origin, and any that
  are not finite, draw nothing. `static_cast<int>` of a NaN or of a float past
  `INT_MAX` is undefined behaviour, and the rasteriser costs one iteration per
  pixel of radius, so an absurd radius was a per-frame hang rather than a wrong
  picture. Both bounds are far past any window, so no drawable outline is lost —
  a shape past them is a `transform.scale` bug, and the overlay is how you find
  that, not something it can usefully draw. The box path is bounded the same
  way, which it was not before.

### Changed

- **`ContactSystem` now requires `TransformComponent` alone**, where it required
  `Transform + BoxCollider`. This is what makes mixed shapes possible at all: a
  signature is an AND of required components, so it cannot say "transform, plus
  a box collider OR a circle collider", and a system requiring both collider
  types would match neither kind of body. Splitting circles into a second system
  does not work either — a box/circle pair has one side in each, and neither
  system can see the other's entities.

  Three consequences:

  * **`GetSystemEntities()` reports transform entities, not colliders.** That is
    the one observable break. Nothing in the repo read it, and `GetContacts()`
    is unchanged, but a game that walked the system's entity vector expecting
    bodies now gets every entity with a transform.
  * **`Update()` scans every transform entity to narrow to the ones carrying a
    collider.** For a game with thousands of sprites and a handful of bodies,
    that scan is new per-frame work 2.1.x did not do. The *output* is unchanged:
    an entity with no collider produces no contact, exactly as when it was not a
    member at all.
  * **A collider added to a live entity now works**, where 2.1.x silently
    ignored it (KNOWN_ISSUES #5). Membership is decided once, but it is decided
    on the transform, and the narrowing re-reads the collider every frame — so
    an entity admitted with a transform can gain or lose a box or circle
    collider afterwards. This falls out of the widened requirement rather than
    fixing #5: an entity admitted with no transform still never joins, and every
    other system is unchanged.

  `BoundsOf`, `Overlaps`, `Manifold` and `MinimumTranslation` keep their
  existing signatures. `BoundsOf` gains a `(transform, collider)` overload
  alongside the `Entity` one, and `CircleOf` is its circle counterpart in both
  forms.

- **`storm::BoundsOf(const ContactCircle &)`** in
  `<stormengine2/collision/shapes.h>` returns the tight AABB around a circle —
  the broadphase proxy the sweep uses, exposed for a game running its own.

- **`RenderColliderSystem` now requires `TransformComponent` alone** as well,
  for the same reason and with the same two consequences: `GetSystemEntities()`
  reports transform entities rather than bodies, and `Update()` scans them to
  narrow to the ones carrying a collider. A collider added to a live entity is
  drawn from the next frame. The overlay is a debug tool that redraws every
  frame anyway, so the scan is the cheaper half of what it already costs.

## [2.1.2] - 2026-09-01

Packaging again, and for the same underlying reason as 2.1.1: **the package was
verified as built rather than as installed.** 2.1.1 fixed the dependency that
could not be satisfied; this fixes the two remaining ways the install failed for
a real person on a real machine.

### Fixed

- **The command the documentation told you to run could not install
  dependencies.** Every document — `README.md`, the release notes and the
  website — said:

  ```
  sudo dpkg -i libstormenginev2_<version>_amd64.deb
  ```

  `dpkg -i` does not fetch dependencies. On any machine without the SDL2 runtime
  already present it stops, and a graphical installer reports it as

  ```
  Error: Dependency is not satisfiable: libsdl2-2.0-0
  ```

  which reads like a broken package and is not one. The documented command is
  now `sudo apt install ./libstormenginev2_<version>_amd64.deb` — the leading
  `./` is required, or apt looks for a package by that name instead of the file.

  **The CI check could not catch this, because it ran a different command.** The
  install verification added in 2.1.1 used `apt-get install`, which resolves
  dependencies, while every document said `dpkg -i`, which does not. It
  therefore verified a path no user was told to take and stayed green while the
  documented one failed. It now runs the documented command, and additionally
  asserts `libsdl2-2.0-0` is present afterwards — otherwise it would still pass
  on a base image that happened to ship SDL2 already, proving nothing.

- **The package refused to install on Ubuntu 20.04 and Linux Mint 20.**

  ```
  Depends: libsdl2-2.0-0 (>= 2.0.12) but 2.0.10+dfsg1-3 is to be installed
  ```

  That floor was not a real requirement. The library imports exactly four
  symbols from SDL2 proper — `SDL_GetError`, `SDL_FreeSurface`,
  `SDL_DestroyTexture` and `SDL_CreateTextureFromSurface` — and all four have
  existed since SDL 2.0.0. Everything else comes from SDL2_image, SDL2_ttf and
  SDL2_mixer, or is header code your game compiles rather than the shipped
  library. The 2.0.12 came from Debian's `libsdl2-2.0-0` symbols file, which
  stamps a blanket floor rather than per-symbol introduction versions: even
  `SDL_GetError` is listed there as 2.0.12.

  Lowered to `>= 2.0.10`. Every other derived dependency already cleared on
  20.04. **The supported baseline is now SDL2 2.0.10** — Ubuntu 20.04 / Mint 20
  and Debian 11 upward — and `ubuntu:20.04` joins the images the package is
  installed into on every release, so that is a tested claim rather than an
  intention.

  The override is deliberately narrow, because overriding a *derived*
  dependency is what caused the v1.2.1 bug where a hand-written `Depends:`
  omitted tinyxml2 and the package installed and then failed to load. It
  rewrites one named package, only when the derived value is exactly the
  `2.0.12` known to be an artifact, and **fails the build** on anything higher —
  a genuinely newer requirement silently lowered would rebuild that same
  failure.

### Note

No engine code changed. Nothing about the layout of any type moved, so a game
built against 2.1.0 or 2.1.1 does not need rebuilding.

## [2.1.1] - 2026-09-01

Packaging only. No engine API changed, and no game needs a source edit — but
**both shipped packages were broken in ways nothing in CI could see**, and the
`.deb` could not be installed at all on any current Ubuntu or Mint.

### Fixed

- **The `.deb` could not be installed on Ubuntu 22.04 or later.** It unpacked
  and then refused to configure:

  ```
  libstormenginev2 depends on libtinyxml2-8 (>= 8.0.0); however:
   Package libtinyxml2-8 is not installed.
  ```

  That was unsatisfiable rather than a missing package. Debian numbers tinyxml2
  **by ABI** — `libtinyxml2-6a`, `-8`, `-9`, `-10` — so `dpkg-shlibdeps`
  honestly derived whichever the build container had, and the package then
  refused to configure anywhere else. Mint 22 / Ubuntu 24.04 ship `-10` and
  have no `-8` candidate at all. **2.0.0 carries the identical `Depends:` line
  and was equally uninstallable there.**

  Widening `Depends:` to an alternation would have been worse: the soname is in
  the ELF, so `libtinyxml2-10` does not satisfy a `NEEDED libtinyxml2.so.8`, and
  the package would have configured cleanly and then failed to load. Moving the
  build image forward would trade one break for another — the floor is
  `GLIBC_2.14`, which is what makes the package work from bullseye upward.

  tinyxml2 is now **compiled into the library** from `vendor/android/tinyxml2`,
  which both the Windows and Android builds already did. Every remaining soname
  is stable across distros, so one `.deb` is portable. `tinyxml2.h` ships inside
  the package and `xmlLoader.h` includes it by quoted path, because `XmlLoader`
  embeds an `XMLDocument` by value — a consumer's own translation unit emits
  `~XMLDocument` and must agree with the engine on the layout.

- **`libstormenginev2.dll` re-exported `_Unwind_Resume`.** It was linked
  `-static-libgcc -static-libstdc++`, which absorbs libgcc's unwinder into a
  *shared* library, and MinGW exports every symbol by default. Any consumer that
  also linked `-static-libgcc` got `multiple definition of '_Unwind_Resume'`.
  The DLL and its consumers now share one GCC runtime, staged beside them.

  This was invisible for as long as nothing linked the DLL: the spec suite links
  the engine **objects**, and the examples used to compile the engine into
  themselves.

- **`examples/examples.win.mk` had never worked.** It set `-I<root>/common`, so
  `<stormengine2/text.h>` could not resolve — on Linux that prefix comes from
  the installed engine under `/usr/local/include`, and there is no install step
  on Windows. It was an include file with **no includer**: not one example had a
  `Makefile.win`, and no CI job, script or doc referenced it, so an entire
  supported build path could not be reached and nothing would have noticed it
  breaking.

### Added

- **A Windows SDK zip, `stormengine2-<version>-win64.zip`.** No release had ever
  shipped a Windows artifact, though `Makefile.win` has cross-built the DLL for
  some time. It carries `libstormenginev2.dll` and its full import closure, the
  import library (which the link rule never emitted), and the `stormengine2`,
  `SDL2` and `glm` headers — 12 engine headers include `<SDL2/SDL.h>` and 6
  include `<glm/...>`, and Windows has no package manager to fetch them from.
  SDL2's import libraries ship too: a program cannot borrow its library's
  transitive imports, so without them a game fails on `cannot find
  -lSDL2_image`.

- **`examples/windows-platformer`.** The only thing in the tree that builds
  against the **zip** rather than the build tree, the way somebody who
  downloaded a release does. It has no sources of its own — it compiles
  `../platformer/src`, because what it demonstrates is a different way of
  *consuming* the engine, not a different game. It found the missing SDL2
  import libraries on its first run.

- **Seven examples now cross-compile to Windows**, each with the three-line
  `Makefile.win` they were always meant to have, and each linking the engine
  DLL rather than recompiling the engine into itself. `netchat` and
  `netplay-checkers` are excluded: they poll stdin the POSIX way (`select()` on
  `STDIN_FILENO`, `fcntl(O_NONBLOCK)`). That is not a networking limit —
  `netrepl` uses the same net module and builds.

- **CI now checks that a package can be USED, not merely built.** The `.deb` is
  installed in `debian:bullseye`, `debian:bookworm`, `ubuntu:22.04` and
  `ubuntu:24.04` containers and its library checked for unresolved sonames; the
  Windows zip is unpacked, its contents asserted, its DLL's real import table
  read, and `windows-platformer` built against it. Every defect above passed the
  checks that existed before.

## [2.1.0] - 2026-08-31

### Added

- **Circle colliders, and the collision math in a header with no ECS in it.**
  `<stormengine2/collision/shapes.h>` includes glm and nothing else from the
  engine. `ContactAABB` moves there and `ContactCircle` joins it; `Overlaps`
  and `Manifold` are overloaded for AABB/AABB, circle/circle and circle/AABB in
  either order, and `MinimumTranslation` gains a `(normal, depth)` form that a
  game with no ECS can actually call — the existing one takes a `Contact`,
  which holds two `Entity` values.

  The math was always ECS-free and did not look it, sitting as statics on a
  class deriving from `System`. `systems/contact.h` includes the new header and
  keeps `ContactSystem::Overlaps` / `Manifold` / `MinimumTranslation` as
  forwarders, so existing calls are unchanged.

  A circle against a box corner produces a diagonal normal where a box snaps to
  an axis. That is the point: anything round — a puck kept off the boards by
  its edge, characters pushed apart by a separation radius, a shot glancing off
  a post — was previously square math applied to a round body.

  **Circles are reachable through the free functions only.** `ContactSystem`
  requires `BoxColliderComponent` and there is no circle collider component, so
  no circle contact comes out of the ECS sweep.

### Fixed

- **`MinimumTranslation`'s documentation was backwards, and then wrong a second
  way.** It said "how far to move `a` … to separate the pair"; the normal
  points from `a` *into* `b`, so applying it to `a` drives them together. The
  specs pinned the correct vector all along and all three in-tree callers
  already negate — only the prose was wrong. The replacement then overreached
  by calling it a minimum translation unconditionally: for box vs box it is not
  one whenever a box is contained within the other along the chosen axis, where
  the overlap is the inner box's own extent rather than a face distance. Both
  are now stated correctly, with the containment case named.

- **`Overlaps` and `Manifold` could disagree**, which the header documents as
  impossible. They were separate expressions and drifted apart four ways: at
  box corners, `Overlaps` compared squared distances while `Manifold` took a
  square root that could round up to exactly the radius (about 1.8% of
  near-tangent probes); a zero-size `ContactAABB` overlapped by one measure and
  not the other, and zero size is `BoxColliderComponent`'s default; a negative
  radius was squared by one and compared signed by the other; and a NaN
  coordinate produced "yes" from one and "no" from the other. There is now one
  solver per shape pair that both call, so there is nothing left to disagree.

- **A contact could be reported that the caller could not resolve.** Near
  tangency, `depth` could round to exactly 0 while the pair still reported a
  contact, so `MinimumTranslation` returned `(0, 0)`. Contact is now decided on
  the penetration itself, which is what "`depth` is always > 0" requires.

- **`Manifold` wrote its outputs and then returned false** on the circle/AABB
  path, against its own documented contract, leaving a caller holding a normal
  for a contact that was never reported. The reversed overload was worse: it
  returned early without negating, so the stale normal pointed the wrong way
  for the argument order requested.

## [2.0.0] - 2026-08-31

> **This release requires a REBUILD, not a relink.** Four structs changed size
> and one constant changed meaning without changing any size at all. Rebuild the
> library, the editor and every game against the same headers, in one go.
>
> | | 1.3.x | 2.0.0 |
> |---|---|---|
> | `sizeof(Registry)` | 576 | 488 |
> | `sizeof(Entity)` | 16 | 24 |
> | `sizeof(System)` | 32 | 40 |
> | `sizeof(Tile)` | 80 | 104 |
> | `MAX_COMPONENTS` | 32 | **64** |
>
> `MAX_COMPONENTS` is the dangerous row, precisely because nothing moved.
> `sizeof(std::bitset<N>)` is 8 bytes for every `N` up to 64, so `Signature` is
> 8 bytes at either value and no size check anywhere can catch a translation
> unit still compiled against 32. Two objects disagreeing about it disagree
> about what type `Signature` *is*: they link cleanly and misbehave at runtime.
>
> `docs/UPGRADING.md` is the migration guide. The namespace break, which is the
> one that touches every line of every game, is a single line in your build:
> `CXXFLAGS += -include stormengine2/compat/global.h`.

This is the release that spends the whole major-version budget at once. Ten
breaking changes land together, deliberately, so the traps they fix are gone for
good rather than arriving one per release for the next two years. Seven of the
ten entries in `KNOWN_ISSUES.md` are resolved outright and an eighth in part;
the two that remain are named under **Notes** below.

### Breaking

- **Every engine type moved into `namespace storm`.** Ships with
  `<stormengine2/compat/global.h>`, which emits a `using` declaration for every
  public name — including the enumerators of the unscoped enums (`LOG_INFO`,
  `kNetChunkVital`), which a `using` on the enum type alone does not bring
  across. The bridge exists to be deleted: it pulls every name back into the
  global namespace, which is the exact collision the namespace prevents. A
  future major removes it.

- **`Entity` carries a generation.** Ids are recycled, and in 1.x a handle to a
  killed entity kept working against whatever entity later took its id — so
  `bullet.Kill()` after `bullet` died destroyed an unrelated live entity. The
  generation is stamped at creation and bumped when the id is freed, so a stale
  handle now compares unequal and is rejected with a throttled error.
  `sizeof(Entity)` 16 → 24.

  `Entity::operator<` and `operator>` are **deleted** rather than left comparing
  id alone. Order explicitly with `EntityOrder` — `std::set<Entity, EntityOrder>`,
  `std::sort(first, last, EntityOrder{})`. `Registry::GetEntitiesToBeKilled()`
  returns `std::vector<Entity>` as a consequence.

- **`Entity(std::size_t)` is `explicit`.** `registry.KillEntity(88)` no longer
  compiles; wrap it: `registry.KillEntity(Entity(88))`.

- **`CollisionSystem` is deleted.** It only ever killed both entities on
  overlap, which is not collision response and was the first thing every game
  worked around. `ContactSystem` reports begin/end contacts with a normal and a
  penetration depth and leaves the response to the game.

- **Networking objects are no longer copyable.** `NetServer`, `NetClient`,
  `NetConnection` and `NetSocket` `= delete` their copy constructor and copy
  assignment. Each captures `this` in send callbacks and owns a socket
  descriptor, so a copy gave two objects pointing at the original and two
  destructors closing one descriptor.

- **A system that overflows the component cap is latched off.** Membership is
  `(entitySignature & systemSignature) == systemSignature`, so a system left
  with an empty signature matched **every** entity — one that should have seen
  nothing ran on the whole world. It now matches nothing, and
  `System::IsDisabled()` reports it. `sizeof(System)` 32 → 40.

- **`Tile` carries the editor's animation fields.** The editor has always
  written them; `TileMapLoader` parsed and discarded them, so animated tiles
  rendered static and the editor's animation UI did nothing at runtime. `Tile`
  now carries `isAnimated`, `numFrames`, `frameSpeedRate`, `vertical`,
  `isLooped` and `frameOffset`, named to match `AnimationComponent`. The same
  pass found `colliderOffset` being discarded too — a tile whose collider you
  nudged in the editor collided from its unnudged position. `sizeof(Tile)`
  80 → 104.

- **`MAX_COMPONENTS` is 64.** See the note above for why a change that moves
  nothing is the dangerous kind. 64 is the last free step: at 65 the bitset
  doubles to 16 bytes and carries `Registry` and `System` with it.

- **`AddSystem<T>()` takes its arguments by forwarding reference.** The old
  signature took lvalue references, so a temporary could not be passed at all.

- **`GameStateMachine` is no longer copyable.** It owns raw `GameState`
  pointers in two vectors and frees them in `clean()`, so a copy gave two
  machines owning the same pointers and the second `clean()` freed what the
  first already had. The destructor is empty, which is why this never showed
  up at scope exit — it needed both machines to tick. The copy constructor and
  copy assignment are `= delete`d, the same treatment the networking types got.
  Every game holds one by value as a member, which still works; nothing in the
  engine, the examples or the starter template copied one.

- **`System::AddEntityToSystem()` rejects a stale handle.** It is public, so a
  game holding a `System&` from `GetSystem<T>()` reached it directly and
  bypassed the `IsAlive` gate on `Registry::AddEntityToSystems`. Nothing
  removes an entry from a system's list except a matching kill pass, and a
  stale handle never goes through one — so a stale entity added this way was
  iterated by that system every frame, forever. It now logs a throttled error
  and ignores the handle. A bare `Entity` carries no registry to check against
  and still passes through.

### Added

- **`Keyboard`** (`<stormengine2/input/keyboard.h>`) — edge-triggered
  `IsDown` / `WasPressed` / `WasReleased` across the full scancode range. It is
  fed events rather than polling, because the engine owns no main loop and two
  `SDL_PollEvent` sites drain one shared queue, which is how input goes missing.

- **`ActionMap`** (`<stormengine2/input/actionMap.h>`) — binds one game action
  across the keyboard, gamepad, virtual gamepad and touch at once, so a game
  stops writing `if (key || pad || touch)` by hand in every state. Every source
  is optional: a desktop build and a phone build share one binding table and
  differ only in what they pass. Keyboard and gamepad edges come from those
  classes rather than being recomputed, so a key pressed and released inside a
  single frame is still seen as a press.

- **Diagnostics for the traps that used to be silent**, all throttled to a few
  reports per site and on in every build: a component added after
  `Registry::Update()` froze membership; a system registered after matching
  entities already existed; a registry destroyed having never flushed; a stale
  handle used for component access; a sprite whose source rect falls outside its
  texture.

- **The non-throwing halves of the accessors**: `Registry::TryGetSystem<T>()`,
  `TryGetComponent<T>()`, `TryGetEntityByTag()`.

- **A retrofit for a system registered too late**:
  `Registry::AdmitExistingEntitiesTo(system)`,
  `AdmitExistingEntities<T>()`, and `CountEntitiesMissedBySystem(system)` to
  find out whether it happened.

- **`NetServer::GetConnectedClientIds()`** and a configurable per-address
  connection cap (`kNetMaxClientsPerIp`) for internet play, where
  `GetClientCount()` was never a valid loop bound.

- **`specs/layout.spec.cpp`** pins `sizeof(Registry)`, `Entity`, `System`,
  `Signature`, `Tile` and the value of `MAX_COMPONENTS`. These sizes are ABI:
  games allocate `Registry` themselves and iterate `std::vector<Tile>` directly,
  so a size change is emitted at *their* call site. The `MAX_COMPONENTS`
  assertion is there because the size assertions cannot see it.

- **`docs/UPGRADING.md`**, written against what shipped rather than what was
  planned.

- **`scripts/generate-compat-probes.py`**, which generates the check that
  `<stormengine2/compat/global.h>` is complete from the engine headers rather
  than from a hand-written list. The spec that was meant to prove the bridge
  complete named 33 of 133 exports, chosen from the same list that produced the
  bridge — so it could not fail for the case it existed to catch, and two public
  names were in fact missing. CI fails if the generated file is stale.

### Fixed

- The tile editor builds again under GCC 13. Two separate breakages, the second
  only visible once the first was fixed: vendored `ImGuiFileDialog.cpp` used
  `intptr_t` with no header declaring it, and `sol.hpp` includes `<lua.h>`
  unqualified while the include path only reached `vendor/`.

- `vendor/MANIFEST.md` records every vendored dependency's version and upstream,
  the six submodule pins, and the patches carried on top of upstream — so the
  next vendor update does not silently revert one.

- The release workflow no longer mints tags of its own, validates the tag format
  before publishing, and fails closed when it cannot read the version.

### Notes

- `KNOWN_ISSUES.md` item 5 stays open: adding or removing a component after
  `Registry::Update()` still never changes system membership. Re-evaluating on
  every component change means membership can no longer be a flat
  `std::vector<Entity>`, which is an ECS redesign rather than a patch. The new
  diagnostic reports it loudly instead.

- `KNOWN_ISSUES.md` item 8 stays open: `states/gameState.h` still pulls in the
  whole engine. `gameStateBase.h` (1.3.0) is the same interface without the
  convenience includes, at a 45% saving per translation unit, for games that
  want it.

## [1.3.0] - 2026-08-23

> **Upgrading from 1.2.x requires a REBUILD, not just a relink.** `AssetStore`
> gained font and sound caches, so `sizeof(AssetStore)` went from 112 to 208
> bytes. Every game allocates the store in its own code
> (`assetStore = std::make_unique<AssetStore>()`), which emits the size at the
> call site - so a game binary compiled against 1.2.x headers allocates 112
> bytes and then calls a 1.3.0 constructor that initialises out to 208. That is
> a heap overflow, and nothing warns about it.
>
> This is a deliberate, one-off exception to the 1.x layout promise in
> `KNOWN_ISSUES.md`. It is safe in the normal flow: the `.deb` ships headers and
> the `.so` together, so installing a new package and rebuilding gives a
> consistent pair. Do not swap `libstormenginev2.so` underneath an already-built
> game.

### Added

- **A `pkg-config` file, so an installed engine is actually usable.**
  `make install` now generates `$(PREFIX)/lib/pkgconfig/stormengine2.pc` from
  `stormengine2.pc.in`, and the `.deb` ships it. `README.md` previously said
  "after installing, link your project with `-lstormenginev2`" - which fails
  the moment a game calls SDL directly, and every real game does:

      undefined reference to symbol 'SDL_Init'
      libSDL2-2.0.so.0: error adding symbols: DSO missing from command line

  The linker will not let a game borrow the engine's transitive libraries, so
  the game has to name SDL2, SDL2_image, SDL2_ttf, SDL2_mixer and tinyxml2
  itself. Now it does not have to:

      g++ -std=c++17 mygame.cpp $(pkg-config --cflags --libs stormengine2) -o mygame

  `tinyxml2` is in `Requires:` because `XmlLoader` embeds a
  `tinyxml2::XMLDocument` by value, so a game's own translation unit emits
  `~XMLDocument` and must link it. `glm` is deliberately absent: it ships no
  `.pc` file, and naming a missing one makes pkg-config fail outright.

- **A starter game at `/usr/local/share/stormengine2/template/`.**
  Every example's Makefile is `include ../examples.mk`, which needs `base.mk`
  from the source tree - so someone who installed only the `.deb` had no
  Makefile to copy. This one builds with pkg-config and no engine source:

      cp -r /usr/local/share/stormengine2/template ~/mygame
      cd ~/mygame && make run

  It carries the two rules that otherwise bite first: register systems before
  creating entities, and let only the active state poll events.

- **`common/states/gameStateBase.h` - the `GameState` interface without the
  engine attached.** `states/gameState.h` transitively pulls SDL2, every
  component, every system, the AssetStore, the Logger and the TileMapLoader:
  **146,748 preprocessed lines for a 23-line interface**
  (`KNOWN_ISSUES.md` #8). That is a fair trade for a small game that uses most
  of it, and a bad one for a large game that does not.

  The base header is the same interface and nothing else - **80,265 lines, a
  45% saving per translation unit**, and almost all of what remains is SDL2
  itself, which `CapFrameRate` needs for `SDL_GetTicks`/`SDL_Delay`.

  `gameState.h` now includes it and adds the convenience includes on top, so
  existing code sees no change, `sizeof` is unchanged (measured: 40 for a
  minimal subclass, before and after), and the two headers cannot drift.

  Measured against the flagship consumer: Center Ice Hockey includes
  `gameState.h` in 38 files and uses none of the ECS it drags in - about
  **2.5 million preprocessed lines** it never needed. It relies on none of the
  transitive includes either, so the switch is an include swap with no other
  source change.

  A spec includes the base header and nothing else, so the saving cannot
  silently regress.

  **`gameStateMachine.h` moved onto the base header too**, and that is what
  makes any of it real. It uses only `GameState *` but included the convenience
  header, so a state including the slim base *and* the state machine - which is
  every state, since the machine is how states are switched - still pulled the
  whole engine back in: 146,775 preprocessed lines, ECS and all. With the
  change that file is 89,198 lines and ECS-free. Without it `gameStateBase.h`
  is inert.

  This narrows what `gameStateMachine.h` provides transitively. Nothing in the
  repo relied on it - all nine examples, the editor and the suite build
  unchanged - but a game that leaned on it for `ecs.h`, a component or the
  AssetStore now needs its own include. That is the one source-visible change
  in 1.3.0 besides the `AssetStore` rebuild requirement.

- **`GameState::CapFrameRate()` - frame pacing, written once.** Seven states
  had spelled out the same delay-compute-reset block by hand, and five of them
  shadowed the base class's own `millisecondsPreviousFrame` with a member of
  their own to do it. One call replaces the block:

      const double dt = CapFrameRate();

  It sleeps out what is left of the budget, returns the frame time in seconds,
  and rolls the timestamp forward. `maxDeltaSeconds` (default 0.05) clamps a
  hitch so a level load or a window drag cannot teleport everything through a
  wall on the next frame; pass 0 to leave the delta alone.

  `FPS` and `MILLISECS_PER_FRAME` have always been declared in
  `states/gameState.h` while the engine never used them - the constants were
  there and the behaviour was not.

  Non-virtual, and it adds no member, so it changes neither `GameState`'s
  layout nor its vtable.

- **`Gamepad` (`common/input/gamepad.h`) - one physical controller, polled.**
  `examples/shooter` and `examples/strategy` each carried a copy of this, and
  the copies were literal: identical comments, including the hard-won ones
  about `SDL_GameControllerQuit` teardown ordering and SDL not emitting
  `CONTROLLERDEVICEADDED` for a pad that was already plugged in. They had
  already diverged - strategy had shoulder buttons and five extra accessors
  that shooter did not - and `examples/sports` had a third, hand-rolled from
  raw `SDL_GameController`.

  The engine version replaces twenty-odd named accessors with
  `Down(GamepadButton)`, `Pressed(...)` and `Released(...)` over an enum, so a
  new button is a row rather than three more methods. `Current()` exposes the
  analog sticks and triggers, which none of the three copies did.

  `GamepadState` and the three query functions are SDL-free and pure, so edge
  detection and the deadzone maths are spec'd with no device attached.

  This is the shape the virtual gamepad took in 1.2.0: written for a game,
  proved there, then promoted. It is not the same thing as
  `input/virtualGamepad.h`, which is an on-screen touch pad.

- **`AssetStore` now caches fonts and sounds, not just textures.**
  `AddFont(id, path, ptSize)` / `GetFont(id)` and `AddSound(id, path)` /
  `GetSound(id)`, mirroring the existing texture pair; `ClearAssets()` frees all
  three. The engine has always linked `-lSDL2_ttf` and `-lSDL2_mixer` into every
  binary - including the headless console networking examples - while exposing
  no API for either, so four examples hand-rolled their own font loading.

  A `TTF_Font` is rasterised at one point size, so a game registers one id per
  size it draws at (`"hud-18"`, `"hud-32"`). Getters return `nullptr` for a
  missing id rather than throwing, matching `GetTexture`.

  **Call `ClearAssets()` before `TTF_Quit()` / `Mix_CloseAudio()` / `SDL_Quit()`.**
  Those free every open font and chunk themselves, so a store torn down
  afterwards hands already-freed pointers to `TTF_CloseFont`. The store usually
  outlives the state that shut the subsystems down, which is exactly the order
  that goes wrong - `examples/sports` had this bug and is fixed here.

- **`Text` (`common/text.h`) - one line of text, drawn correctly.**
  `Text::Draw`, `Text::DrawCentred` and `Text::Measure`. Header-only, free of
  engine types, null-safe on both the renderer and the font, and it never leaks
  the intermediate surface or texture on any failure path. Fonts come from
  `AssetStore::GetFont`; nothing here opens or closes one.

  `DrawCentred` replaces the hand-guessed offsets (`windowWidth / 2 - 30`) the
  examples were carrying, which drift the moment a string or a point size
  changes.

- **`ContactSystem` (`common/systems/contact.h`) - collision detection that
  reports instead of acting.** `CollisionSystem` could only respond to an
  overlap by killing both movable entities, which is why no example ever
  registered it and why `examples/shooter`, `examples/platformer` and
  `examples/sports` each hand-roll their own AABB pass. `ContactSystem`
  detects the same overlaps and reports them, never touching an entity:

  - `GetContacts()` returns this frame's overlaps as `Contact{a, b, normal,
    depth}`, sorted ascending by `(a.id, b.id)` so a frame is deterministic.
    `a` always holds the lower entity id, so `normal` does not depend on
    iteration order.
  - `ContactSystem::MinimumTranslation(contact)` gives the vector that
    separates a pair. The system does not apply it - there is no scheduler,
    so resolution order is the game's call.
  - `SetOnBeginContact` / `SetOnEndContact` fire once per pair on the
    transitions, not once per frame, matching Box2D's contact-event model.
  - `SetPairFilter` skips pairs wholesale. Layers, masks and sensors all live
    here, which costs none of the 32 process-wide component slots and changes
    no component layout.

  Header-only, so it adds nothing to `libstormenginev2.so`. `Contact`,
  `ContactAABB` and `ContactSystem` join the engine's other global names -
  see `KNOWN_ISSUES.md` #9.

### Changed

- **`CollisionSystem` now shares `ContactSystem`'s bounds math** via
  `ContactSystem::BoundsOf`, so there is one copy of it rather than two.
  Behaviour is unchanged: it still kills both movable entities on contact,
  and its overlap test stays *inclusive*, so a shared edge still counts as a
  collision. `ContactSystem::Overlaps` is strict and does not. All four
  existing specs in `specs/systems/collision.spec.cpp` pass untouched.
- **`CollisionSystem` is deprecated.** It is kept for source compatibility
  with games written against 1.0-1.2 and is a candidate for removal in 2.0.0
  (`KNOWN_ISSUES.md`). New code wants `ContactSystem`.
- `TUTORIAL.md` - the system table claimed `CollisionSystem` requires
  `Transform + Sprite + BoxCollider`. It requires `Transform + BoxCollider`;
  `common/systems/collision.h` has never asked for a sprite.
- **`examples/sports`: gamepad support.** A controller is opened at startup
  and on `SDL_CONTROLLERDEVICEADDED`, released on removal with a fallback to
  any other attached pad. Left stick (proportional, with an 8000-unit
  deadzone) or d-pad to skate, `A` to shoot, `Start`/`Back` to quit. Keyboard
  and pad stay live simultaneously and are merged into one direction vector,
  and the on-screen control hint follows whichever is connected. Shoot is
  edge-triggered from `SDL_CONTROLLERBUTTONDOWN`, not polled, so holding `A`
  fires once rather than every frame. This uses SDL2's own
  `SDL_GameController` directly - `common/input/virtualGamepad.h` is an
  on-screen touch pad, not a physical-controller abstraction.
- **`examples/sports`: a goalie save now whistles the play dead.** `SAVE!`
  shows with a countdown and a fresh faceoff drops at center ice after
  `SAVE_DELAY` (3s), reusing the same pause machinery as a goal.
- **`examples/sports` (hockey) now uses `ContactSystem` for the boards.** The
  rink walls are six collider entities and the bounce is one
  `glm::reflect` about the reported contact normal, so `HockeyPhysicsSystem`
  no longer needs to know the rink layout. It keeps only what is genuinely
  the puck's motion model: integration, drag, and the sleep threshold.

### Fixed

- **`README.md` gave instructions that could not work.** The installation
  section said to link with `-lstormenginev2` and stopped there, and the apt
  prerequisites were listed only under *Building from Source* - the section a
  package user skips. Both are fixed, and the `-dev` packages needed to compile
  against the installed engine are now listed where a package user will see
  them.
- **Every hand-rolled gamepad applied its deadzone by thresholding.** Zero
  inside, raw value outside - so the stick jumped straight to about 24% of full
  travel the instant it crossed the boundary, and a slow walk could not be
  asked for. `GamepadNormaliseStick` subtracts the deadzone and stretches what
  is left back over 0..1, giving a continuous ramp. It is also radial rather
  than per-axis, so a full diagonal no longer outruns a straight push.
- **`examples/netplay-checkers` re-opened its font from disk for every size but
  one.** `DrawText` read `ptSize == 18 ? font_ : TTF_OpenFont(...)`, so sizes
  14, 16, 20 and 40 each cost a file read and a rasteriser build per call, then
  a close. Its three sound effects moved into the store as well. The UTF-8
  truncation is untouched, `TTF_SizeUTF8` included - it measures UTF-8-aware
  while rendering Latin-1, and "fixing" that would move where non-ASCII strings
  get cut.
- **`examples/netplay-checkers` and `examples/jrpg` never cleared the store
  before tearing SDL_ttf down.** jrpg called `ClearAssets()` *after*
  `TTF_Quit()`; checkers never called it at all and relied on the destructor,
  which runs after `onExit()`. Both were harmless only because the store held
  nothing but textures. Both are fixed.
- **`examples/puzzle` re-opened its font from disk on every line of text.**
  `RenderText` called `TTF_OpenFont` - a file read plus a rasteriser build - and
  `TTF_CloseFont` around each of its 15 call sites, every frame. It now uses the
  AssetStore font cache.
- **`examples/sports` silently ignored the point size it was given.**
  `PlayState::DrawText` accepted a `ptSize` argument and never used it, so
  `"GOAL!"` at 28 and `"YOU WIN!"` at 32 rendered at 22 like everything else.
  Size-keyed fonts make that impossible to express.
- **`examples/sports`: the left goal could never be scored.** `CheckGoal`
  tests `px < RINK_X` (60), but `HockeyPhysicsSystem` clamped a free puck to
  `RL + PUCK_HALF` = 70 and `UpdatePuckCarry` put a carried one no further
  left than 68, so neither could reach the line - the AI could not score at
  all. The right goal only worked by accident, its clamp landing at 730 which
  happens to pass `px + PUCK_SIZE > RINK_R`. The boards are now split either
  side of the goal mouth, so a shot on target passes through and both goals
  are reachable.
- **`examples/sports`: a shot puck was re-grabbed on the very next frame.**
  `UpdatePuckCarry` centres the puck exactly on its carrier, so at the moment
  of release the gap between the two centres is zero. One frame of travel at
  `SHOOT_SPEED` is 8.7px, well inside `PICKUP_RADIUS` (22px), so `TryPickup`
  handed it straight back to the shooter and the puck never got away - for
  the AI's shot as much as the player's. `PuckComponent::pickupLock` now
  blocks pickups for `PICKUP_LOCKOUT` (0.35s) after a shot, by which point
  the puck is 137px clear.
- **`examples/sports`: a goalie save deadlocked the game.** `UpdateAI` gives
  the goalie no clearing or shooting logic - it only tracks the puck's Y - so
  once `TryPickup` handed it possession, `ownerTag` stayed 2 forever,
  `UpdatePuckCarry` kept the puck glued to it, and play could never resume.
  The save faceoff above resolves it.
- **`examples/sports`: diagonal skating was sqrt(2) too fast.**
  `UpdatePlayerMovement` added the full per-frame step to each axis
  independently, so holding W+D moved 1.41x faster than either alone. Input is
  now a direction vector clamped to length 1.
- **`examples/sports`: the puck bounced 8px off-centre.**
  `HockeyPhysicsSystem` treated `transform.position` as the puck's centre
  (`position.y - PUCK_HALF`) while `Center()` and `CheckGoal` treat it as the
  top-left, so the puck overshot two boards and stopped short of the other
  two. Its `BoxColliderComponent` now defines the bounds and the two agree.
- **`examples/sports`: `RL`/`RT`/`RR`/`RB` had to be kept in sync with
  `PlayState`'s rink constants by hand**, as the comment above them admitted.
  They are gone.

### Notes

- 22 new specs across `specs/systems/contact.spec.cpp`,
  `contactEvents.spec.cpp` and `contactFiltering.spec.cpp`. Suite is 341
  tests, up from 319. No build-file changes - `TESTSRCS` globs `specs/`.
- End events are deliberately **not** fired for a pair whose entity was
  killed. `Registry::Update()` returns a dead id to the free list in the same
  pass that drops it from the system (`common/ecs.cpp:241-244`), so the id may
  already name a different entity - handing it back is `KNOWN_ISSUES.md` #1
  exactly. Such pairs are dropped silently.

## [1.2.6] - 2026-08-11

### Fixed

- **`make -j` in an example or the editor could report success and produce no
  binary.** `examples/examples.mk` and `editor/Makefile` declared
  `all: clean $(TARGET)`. Prerequisites are unordered, so a parallel make ran
  `clean` and the build concurrently: `clean`'s repo-wide `.o`/`.d`
  find-delete could land mid-compile, and its `rm -f $(BIN_DIR)/*` could remove
  the executable after the link. make exited 0 in every case, so the failure
  was silent - `make -j12` in `examples/shooter` lost the race once in three
  runs. Both now read `all: $(TARGET)`, matching `Makefile.debian` and
  `examples/examples.win.mk`, which were already written without the clean.
  Header tracking in `base.mk` has made the unconditional clean unnecessary
  since `-MMD -MP` landed.

- **Every example failed to link with `cannot find -lnfd`.** NFD is used by
  exactly one file - the editor's `FileDialogWin.cpp` - and is vendored as a
  header only (`vendor/nfd/nfd.h`), with no library shipped. It sat in
  `base.mk`'s shared `LIB`, which `examples/examples.mk` and `editor/Makefile`
  both inherit. `Makefile.debian` stripped it with a `filter-out`, so the
  engine and the spec suite built fine and the breakage was invisible from the
  repo root; every example was unbuildable on any machine without `libnfd`
  installed. It now lives in an `EDITOR_LIB` variable that only the editor
  links, and the redundant `filter-out` is gone.

- **A from-source build failed to link on Debian and Ubuntu.** `base.mk` passed
  `-llua`, and those distributions ship `liblua5.4.so` with no versionless
  `liblua.so`, so the first link produced `/usr/bin/ld: cannot find -llua` - the
  spec suite, and therefore the default goal, never got past `test-target`.
  Nothing in `common/`, `specs/` or `editor/` includes a Lua header or
  references a `lua_`/`luaL_` symbol: the editor's `.lua` project files are
  parsed by hand and `FileLoader.cpp` only checks the extension, so the
  interpreter was never actually linked for a reason. The flag is gone and
  `liblua5.4-dev` has been dropped from the README prerequisites.

- **A one-shot animation could never be detected as finished.**
  `AnimationSystem` clamps a non-looping animation with
  `currentFrame = min(max(frame, 0), min(last, numFrames - 1))`, so
  `currentFrame` never reaches `numFrames` and the obvious
  `currentFrame >= numFrames` test never fires. Any caller culling one-shot
  effects that way leaks an entity per effect for the lifetime of the state.
  Documented in `examples/strategy/README.md`, and `.claude/SKILL.md` now states
  the correct test.

- **`examples/jrpg` had no working collision and no way to report failure.**
  The only building in the level carried two 32x32 rects against a 192x240
  footprint, so the player walked through the shopfront and stood on the roof,
  and the spawn point was itself inside the wall. Three of the four perimeter
  walls could never be touched: the feet box is 24x16 at `pos+(4,48)` and `pos`
  is clamped, so it only ever occupies x 4..1244, y 48..640, and the walls sat
  outside that band. `LoadColliders` also read the width and height from the
  file and discarded them, so a wall had to be spelled out one block at a time.

  Separately, `Game::Initialize` returned void on all three failure paths and
  `main` returned 0 unconditionally, so an SDL, window or renderer failure
  looked like a clean run. A missing tileset was quieter still - `AddTexture`
  logs and adds nothing, `GetTexture` then returns null and the draw is skipped
  - giving an empty green window and a zero exit. Both now report and exit
  non-zero, and the renderer falls back to software when accelerated+vsync is
  unavailable.

  Also fixed there: the render sort keyed only on `zIndex`, so characters never
  occluded by depth; `RenderDialogueBox` left the renderer in
  `SDL_BLENDMODE_BLEND`, which is renderer-wide state; `TTF_Init` had no
  matching `TTF_Quit`; and `event.key.repeat` was unfiltered, so holding the
  interact or debug key strobed it.

- **The JRPG map is generated rather than hand-painted.** Its ground layer was
  32px stamps on an 8px grid, so it had gaps the renderer's clear colour showed
  through, and props were repeated along the edges as walls. The paving was
  stamped at a 16px pitch with 32px tiles, so its pattern never completed.
  `examples/jrpg/assets/tilemaps/retile.py` now rebuilds the map, is idempotent,
  and is the only supported way to change it.

### Added

- **`examples/shooter` is a complete game.** The directory previously held a
  set of unused placeholder assets and a stub. It is now *1945*, a vertically
  scrolling shoot-'em-up with a three-state stack (menu, play, game over),
  wave formations, a barrel roll with invulnerability frames, lives, an
  immediate-mode HUD, and `SDL_GameController` support merged with the
  keyboard. It exercises the parts of the engine the platformer does not:
  high entity churn against the deferred lifecycle, one-shot (non-looping)
  animations, and hand-rolled AABB collision - `CollisionSystem` is
  deliberately unregistered, since it kills *both* entities on contact and
  offers no hook for scoring. `README.md` in that directory explains each
  choice.

- **Artwork credit and licensing.** The shooter's sprites come from Ari
  Feldman's **SpriteLib**, which is **CPL-1.0**, not public domain - its terms
  travel with the files and differ from this repository's WTFPL. The license
  is kept beside the artwork in `examples/shooter/assets/license.rtf` and must
  stay with it. The source sheet is not usable as shipped (33px pitch with 1px
  separators, no alpha), so a prepared sheet plus an `assets/SHEET.md` cell
  index are included. The README gained an **Artwork** section covering this
  and the platformer's CC0 tileset.

- **`examples/strategy` is a complete game.** The directory previously held a
  modern-military helicopter demo in 485 lines. It is now *Realms*, a
  *Dragon Force*-style strategy game: a top-down campaign map of six castles
  where generals march on a day timer, and a side-on mass battle that resolves
  when two armies meet, with a troop-counter triangle and four battle orders.

  It is the first example to **push** a state rather than replace one. The
  overworld calls `pushState`, so it stays alive underneath the battle with its
  `Registry`, entities and day counter intact, and picks up in `resume()` —
  which fires instead of `onEnter()` on `popState`. The campaign model lives
  above both states, in `Game`, so the battle never holds a pointer into a state
  that may be mid-teardown.

  **Strategy example artwork is not in this repository.** The sprites are Tiny Swords by
  Pixel Frog, free to use but explicitly not redistributable, so the example
  ships code only and the pack is fetched once by the user; running without it
  prints the download URL and exits rather than opening a black window. This is
  the only example that does not run from a fresh clone, and the trade is
  deliberate - the traffic goes to the artist. See
  `examples/strategy/assets/README.md`.

## [1.2.5] - 2026-08-09

Documentation-only release - `README.md` had drifted from the codebase in four places. No engine source changed.

### Fixed

- **The README still advertised v1.2.0 as the current release.** Now says v1.2.4, matching the `v1.2.4` tag.
- **The run instructions named a nonexistent `checkers` example.** The directory and binary are `netplay-checkers`; the swap list now points at it.
- **The features list omitted examples.** netchat, netrepl, netplay-checkers and the Switch platformer are now listed alongside the desktop games.

### Added

- **The Windows section now documents the MinGW-w64 cross-build.** `make -f Makefile.win` produces `build/win/libstormenginev2.dll` and the spec suite (`tests.exe`, runnable under Wine); SDL2 and its satellites are cross-built from the vendored Android sources. The section previously claimed native Windows builds were unsupported. The examples are not wired into the Windows build yet.

## [1.2.4] - 2026-08-09

Correctness pass over the networking handshake, the editor and four examples, from a review of `main`. One wire-format change, described under **Changed**.

### Fixed

- **A single lost ACCEPT killed a join permanently.** ACCEPT is the last datagram of the handshake and nothing acknowledges it, so the client re-sends CONNECT_READY until one lands - but the server answered only the first, and its own step-2 retry was unreachable (`step = 2` and `online = true` are set together, so a step-2 slot always took the online branch of `Update`). The client sat re-sending into silence until it timed out, while the server had already counted it connected and fired `onConnect_`. Repeated CONNECT_READY is now answered with a fresh ACCEPT.
- **`onConnect_` could fire twice for one `clientId` with no disconnect between.** A CONNECT for a slot that was already online rotated the nonce and reset `step` to 1 without clearing `online`, so the following CONNECT_READY ran the accept path a second time. In `netplay-checkers` that seated the same player twice and consumed the seat the real second player needed. CONNECT arrives before any nonce is agreed and so cannot be authenticated; an online slot is now left strictly alone.
- **One spoofed datagram could kick any connected player.** `kNetControlClose` was honoured on a source-address match alone, with no cookie check, while `kNetControlConnectReady` seventeen lines above compared both nonces. Everything the cookie handshake protected on the way in was unprotected on the way out.
- **Opening an editor project merged it into the open one and corrupted the save.** `LoadProject` only ever created entities - nothing killed the tiles already in the world, and the tileset vectors were appended to without a clear. Both projects rendered on top of each other, and the next Save walked the `"tiles"` group and wrote every tile from both into whichever `.map` was open, with the other project's tileset entries added to its `.lua`. `CreateNewCanvas` was the only path that cleared, and Open does not go through it. The undo history is still not cleared on Open - it holds commands naming entity ids from the previous project.
- **The editor logged `"Tile ID: " + mTileId`** - pointer arithmetic on a `const char[]`, not concatenation. Once tile ids passed the literal's length the result pointed past the array and `std::string`'s constructor scanned arbitrary rodata for a NUL: garbage in the log, then a segfault once the scan left the mapped page. Three sites.
- **The editor died by SIGFPE on a tile with zero animation frames.** Its `AnimationSystem` shadows the engine's and had dropped the `numFrames <= 0` guard, while the animation panel writes the value straight through. The unsaved map went with it.
- **`RemoveTileCommand::Redo` guarded on the wrong sentinel** - `mTileId == 0` against an unset value of `(size_t)-1`, so it never caught the case it was written for and instead skipped the tile that genuinely had id 0.
- **The hockey example built its entire scene twice.** `PlayState`'s constructor called `onEnter()` and `changeState` called it again, so every entity, both `Tag("player")` calls and two `TTF_OpenFont`s ran twice. The four heap `Entity` handles and the first font leaked, and a frozen duplicate player, goalie and puck sat on the rink for the whole match.
- **The shooter's missing-player guard threw in exactly the case it guarded.** `EntityHasTag(GetEntityByTag("player"), "player")` evaluates the throwing lookup as its own argument. It uses `DoesTagExist` now, and `SpawnBullet`'s unguarded lookup is guarded too.
- **Every tile in the tanks example sampled the wrong tileset cell.** The `SpriteComponent` call omitted the `isFixed` argument, so `srcX` bound to the bool and `srcY` to `srcRectX`. The level rendered as a strip of the tileset's top row, and every tile with a non-zero `srcX` was silently marked screen-fixed.
- **`netrepl` encoded a new client's first delta against the previous occupant's snapshot.** Slot ids are recycled and the per-client base was never reset, so the joiner decoded per-tick diffs as absolute positions - all six players bunched into the corner, permanently, because the bases stayed diverged.

### Changed

- **`kNetControlClose` now carries the sender's cookie pair ahead of the reason string.** This is what authenticates a disconnect. Slots that are not yet online stay exempt: they hold no game state, and a client aborting before CONNECT_ACCEPT has no server nonce to quote - making it wait out the handshake timeout instead would earn it a 60 s IP ban. A pre-1.2.3 peer's clean disconnect is no longer parsed by a current server; the connection timeout still reaps it about ten seconds later.

##  [1.2.2] - 2026-08-05

Memory-safety and correctness pass over the networking layer and the ECS, plus a Windows cross-build. No breaking changes - every addition is additive.

### Added

- `Registry::TryGetComponent<T>()` / `Entity::TryGetComponent<T>()` - return `nullptr` when the component is absent. This is the correct accessor whenever a miss is possible; `GetComponent` must return a reference and therefore cannot report one.
- `Registry::IsAlive(Entity)` and `Registry::DoesTagExist(const std::string &)` - guards for the accessors that cannot fail safely on their own.
- Windows cross-build via MinGW-w64: `Makefile.win`, `cmake/toolchain-mingw64.cmake`, `examples/examples.win.mk`. Builds `libstormenginev2.dll` and the spec suite. Not covered by CI, which builds `Dockerfile.debian` only.
- `VPadStyle` and an optional third argument to `MakeVPadLayout(w, h, style)` - the action diamond is now lettered Xbox-style by default (Y top, X left, B right, A bottom); pass `VPadStyle::Snes` for the previous arrangement. The four touch targets are in identical positions under both, so only the lettering moves; a game binding to `state.a` gets the same button under a different thumb. **Existing calls compile unchanged but move to the Xbox lettering** - pass `VPadStyle::Snes` explicitly to keep the old layout.
- `KNOWN_ISSUES.md` - defects that cannot be fixed within the frozen 1.x API, each with a workaround and the reason. Candidates for 2.0.0.
- README section documenting the 32 component-type limit: it is per binary rather than per `Registry`, and it counts types rather than instances.

### Fixed

- **`NetControlPacket::Unpack` overran its payload buffer.** `payloadSize` was assigned before an unbounded `memcpy`, so a full-MTU control datagram overwrote it with attacker-chosen bytes - up to a 64 KB out-of-bounds read on the client, which then copied it into a `std::string` and logged it. Unauthenticated: one UDP datagram.
- **`NetServer::SendControl` smashed the stack** on a `DisconnectClient` reason longer than the payload buffer.
- **`BufferVital`'s ring wrap** left a tail gap the consumers did not know about, so retransmits carried the wrong bytes after roughly 16 KB of vital traffic.
- **`NetMessageReader::ReadString` leaked the caller's buffer.** An unterminated wire string left stale bytes in `out` and reported success, so a truncated or hostile packet made the caller read what the peer never sent. It now fails closed and null-terminates on every exit path.
- **Handshake nonces were predictable.** `NetRandom32` was a raw xorshift64, and six observed nonces recovered its state - voiding the cookie handshake's anti-spoofing guarantee. A slot's server nonce is also rotated on any CONNECT other than a genuine mid-handshake retry: the nonce is the connection token, travels in cleartext in every packet header, and equality against it is the only authentication on an inbound connected packet.
- **`Registry::GetComponent` returned a shared mutable static on a miss**, so a write through one miss surfaced in every later miss, including across `Registry` instances.
- **`std::bitset` could throw out of `ecs.h`.** Component ids are now range-checked and the accesses use `operator[]`, which removes `__throw_out_of_range_fmt` from the header entirely - it aborted rather than threw under the Switch build's `-fno-exceptions`.
- **`Registry::GetEntitiesByGroup` aborted on an unknown group** (`.at()` on a missing key). Returns an empty vector now.
- **`KillEntity` rejects an already-dead entity in O(1)**, replacing a linear scan on a per-frame path.
- **Networking never compiled on Android.** `app/jni/CMakeLists.txt` globbed `common/*.cpp` non-recursively, silently dropping all seven `common/net/` translation units, and the manifest lacked `android.permission.INTERNET` - which fails at runtime, not at build time. Verified: 490 `Net*` symbols now present in `libmain.so`, both ABIs.
- Non-canonical varints and trailing bytes in `NetSnapshotDelta::Apply` are rejected; snapshot keys with item type ≥ `0x8000` no longer encode as negative varints (receiver-side only, no wire-format change).
- `editor/include/stormengine2/components/sprite.h` was a byte-identical copy shadowing the installed header, where it could only ever hide upstream fixes.
- **Android touch input responded away from where the controls were drawn.** `finger->x`/`y` are normalised over the whole drawable, letterbox bars included, but the example scaled them by the logical width directly. The logical size is a fixed 800x480 (5:3) letterboxed onto a display that is usually wider, so every touch was squashed toward the centre. Now converted with `SDL_RenderWindowToLogical`, which knows the viewport offset and scale.
- **Android movement latched on and never released.** The example accumulated touch state into its movement flags (`moveRight_ = moveRight_ || ...`), and only a `SDL_KEYUP` cleared them. Lifting a finger raises no event - it simply stops appearing in the touch list - so on a device with no keyboard the first touch in a direction pinned the player walking that way forever. Keyboard state is now held separately and the merged flags are rebuilt from scratch each frame.

### Changed

- `examples/android-platformer` now drives the engine's virtual gamepad (`<stormengine2/input/virtualGamepad.h>`) instead of the older three-zone `touchControls.h` scheme: a circular 8-way d-pad bottom-left and an Xbox-lettered action diamond bottom-right. D-pad left/right move, d-pad up and **A** jump; the controls this game does not read are drawn dimmed rather than implying an input that does nothing. The virtual gamepad shipped in 1.2.0 with specs but no consumer - this is its first.
- `examples/android-platformer` follows the phone through all four orientations, including when the system auto-rotate toggle is off. The manifest alone cannot do this: SDL calls `SDLActivity.setOrientationBis()` from native code as the window is created and overwrites `android:screenOrientation`, choosing `SCREEN_ORIENTATION_FULL_USER` for a resizable window - which honours the auto-rotate lock, so the app was pinned to the user's preferred orientation. Setting `SDL_HINT_ORIENTATIONS` does not help; the same path still resolves to `FULL_USER`. `PlatformerActivity` now overrides `setOrientationBis()` and requests `FULL_SENSOR`. Orientation stays a per-game decision, made in the game's own Activity rather than by the engine. In portrait the fixed logical size letterboxes into a band across the middle; the game is playable but small, and the controls sit inside that band because they are positioned in logical space.
- The logger no longer flushes on every line - only on errors. ECS miss diagnostics are throttled, so a game missing every frame no longer does 60 flushed writes a second.
- Removed the dead root `Makefile.nx` (it recursed into a root `Makefile` that does not exist; the working Switch path is `examples/nx-platformer/`), a stray 0-byte `kNetMaxPacketSize` file, and the tracked `editor/imgui.ini` runtime state.
- `.dockerignore` no longer lets host-built object files into the Debian image, where they could be linked stale.
- The join address in `examples/netplay-checkers/README.md` and `docs/networking.md` is a placeholder rather than a literal `192.168.1.10`, which read as something to type verbatim. Both now say to substitute the host's own LAN address (or `localhost` for two processes on one machine) and note that `Connect()` does not wait for the server: pointing a client at an address nothing is listening on succeeds, retries silently, and times out about ten seconds later with no indication the address was wrong.

### Notes

- Suite: 210 → 273 specs. The new coverage is adversarial - truncated and oversize packets, malformed deltas, component-id overflow, recycled-id handles.
- Two ECS defects are deliberately left open because they cannot be fixed without breaking the 1.x ABI: a stale `Entity` handle whose id has been recycled kills the new entity, and a system that overflows the component cap matches every entity instead of none. Both are documented in `KNOWN_ISSUES.md`, and two specs pin the current wrong behaviour so a future fix has to update them.

## [1.2.1] - 2026-07-31

UDP networking, ported from Teeworlds 0.7.5 (zlib). Released as an automatic patch bump; this entry is retroactive.

### Added

- `common/net/` and the umbrella header `<stormengine2/net/net.h>` - client/server LAN play over raw non-blocking UDP sockets, with no SDL_net or enet dependency.
  - `NetServer` / `NetClient` - cookie handshake, per-IP connection caps, bans, kick and timeout handling.
  - `NetConnection` - reliability layer: vital chunks with acks and resends, non-vital chunks that may be dropped or reordered. Owns no socket; the caller supplies a send callback.
  - `NetSnapshot` / `NetSnapshotDelta` / `NetSnapshotCache` - tick state replication with per-client deltas and a 16-tick prediction cache.
  - `NetMessageWriter` / `NetMessageReader` - message packing for game-defined message ids.
  - `NetSocket` - the only OS-touching piece (BSD sockets, winsock behind `_WIN32`).
- Examples: `netchat` (console host/join with reliable echo), `netrepl` (60 Hz authoritative host demonstrating snapshot deltas), `netplay-checkers` (graphical, ECS, full-state broadcast).
- `docs/networking.md` - wire format and integration recipes.

### Notes

- Suite: 137 → 210 specs.
- The module is SDL-free and has no coupling to the ECS or the engine tick; games marshal their own components into snapshots.
- Not included in the Switch or Android builds at this release - both globbed engine sources non-recursively. Fixed for Android in the next release; the Switch path remains homebrew-only via devkitPro.

## [1.2.0] - 2026-07-10

Virtual gamepad promoted from the Android platformer into the engine core.

### Added

- `common/input/touchControls.h` - pure touch primitives: `TouchZone` (rect hit-test), `TouchPoint`, and a simple three-zone (◀ ▶ / action) scheme with `MakeDefaultZones` / `EvalTouches`. First-class engine headers under a new `<stormengine2/input/...>` path.
- `common/input/virtualGamepad.h` - the standard mobile layout: a circular d-pad (8-way via angle sectors, with a deadzone) bottom-left and a SNES-style A/B/X/Y action diamond bottom-right. `MakeVPadLayout(w, h)` + `EvalVPad(layout, fingers)`, all SDL-free. Proven on a real device in the Conan the Caveman Android port.

### Changed

- `examples/android-platformer` now includes the touch controls from the engine (`<stormengine2/input/touchControls.h>`) instead of a local copy.
- Specs moved from `specs/examples/` to `specs/input/`; `Dockerfile.debian` no longer needs to copy the example's input dir.

### Notes

- Suite: 130 → 137 specs (the virtual gamepad's d-pad sectors, deadzone, and action diamond).

## [1.1.1] - 2026-07-09

### Fixed

- `.gitignore` - a bare `main` entry matched the Android example's `app/src/main/` directory, silently excluding the `AndroidManifest.xml` and the `SDLActivity` subclass from the 1.1.0 release (the app couldn't be built from a clean clone). Root-anchored it as `/main` and stopped ignoring the committed `gradlew`/`gradlew.bat`.

## [1.1.0] - 2026-07-09

First minor release of the 1.x line: Android as a platform target.

### Added

- `examples/android-platformer/` - first Android target, verified on real hardware over USB debugging: the desktop platformer built as an APK via Gradle + CMake + NDK, with SDL's `SDLActivity` hosting the engine and game in a single JNI library (SDL2/SDL_image shared, tinyxml2 static). On-screen touch pads (◀ ▶ / A) with pure, spec'd zone logic; APK assets extracted to internal storage at first launch so the engine's plain-file I/O works unchanged; fixed logical resolution letterboxed via `SDL_RenderSetLogicalSize`
- Pinned submodules under `vendor/android/`: SDL2 2.30.11, SDL_image 2.8.8 (stb backend, no libpng), SDL_ttf 2.22.0 (vendored FreeType, no HarfBuzz), SDL_mixer 2.8.1 (wav built-in, mp3 via minimp3, ogg via stb_vorbis - no external codec libs), tinyxml2 10.0.0, glm 1.0.1 - the full desktop SDL surface is available on Android

### Notes

- Suite: 125 → 130 specs (touch-zone layout and multi-finger evaluation)
- Requires Android cmdline-tools + NDK locally to build (see the example README); nothing in the engine core changed

## [1.0.2] - 2026-07-08

### Fixed

- `common/gameStateMachine.cpp` - discarded-state deletion is now **deferred to the machine's next tick** instead of happening inline. `changeState`/`popState` are usually called from inside the state being discarded (the normal pattern for in-game transitions), and 1.0.1's inline delete freed the caller's `this` while its member function was still on the stack - a use-after-free for any game that changes state from within a state. Discarded states land in a defunct list swept at the start of the next `processInput`/`update`; `clean()` also sweeps it. The same-state-id duplicate is still freed immediately (it was never entered and has no live call frames)

### Notes

- The state-machine ownership specs now pin the deferred contract, including that the discarded state survives the `changeState` call that removes it

## [1.0.1] - 2026-07-08

Post-v1 code review: engine memory/correctness fixes, ECS edge-case hardening, and editor bug fixes. No new API surface; one behavioral contract is now enforced (see **Changed**).

### Fixed

- `common/gameStateMachine.cpp` - the machine now owns every state it is handed: `popState()` and `changeState()` delete the state they discard, the same-state-id early return frees the rejected duplicate, and `clean()` deletes the whole stack instead of only the top. Previously **every state transition leaked a state** (see 1.0.2 for a follow-up fix to the deletion timing)
- `common/ecs.cpp` - killed entities now release their tag; a recycled entity id no longer inherits the dead entity's tag (`GetEntityByTag` could return the wrong entity)
- `common/assetStore.cpp` - `AddTexture` checks `IMG_Load`/`SDL_CreateTextureFromSurface` failures instead of silently storing a null texture, and re-adding an existing id replaces (and frees) the old texture instead of leaking the new one
- `common/logger.cpp` - the static in-memory log history is capped at 1000 entries; it previously grew unbounded for the whole session
- `common/ecs.cpp` - `TagEntity` is last-write-wins on both sides (retagging replaces, tag reuse moves), and `GroupEntity` moves an entity between groups; the old `emplace` calls silently no-op'd and left the maps inconsistent
- `common/ecs.h` - `RemoveSystem` no-ops when the system is absent and `GetSystem` throws for a missing system; both previously hit end()-iterator undefined behavior
- `examples/jrpg/` - Y-collision tests from the post-X-move position so diagonal movement can't clip corners; removed the ignored `ptSize` parameter, a dead spawn-time texture tint, and the unused `INTERACT_DIST` constant
- `editor/` - un-swapped width/height when placing box colliders (non-square colliders were saved transposed); fixed string-literal pointer arithmetic in two removal logs (undefined behavior); removed a stray trailing `end` that made Save-as-Lua-table exports invalid Lua; fixed the frame limiter (SDL_Delay was unreachable - only vsync capped the editor); shutdown no longer double-frees the window/renderer and now calls `TTF_Quit`; zoom recomputes the camera cull rect instead of compounding it every wheel tick; `AssetManager` no longer inserts null textures on missing-id lookups or failed loads

### Changed

- `AssetStore::GetTexture` returns `nullptr` for a missing id instead of throwing out of `std::map::at` - matching what call sites already assumed
- `GameStateMachine` **owns the states it is handed** (pass `new`-allocated states and do not delete them yourself). State `onExit()` may now run twice on a transition (machine call + destructor) - keep `onExit` idempotent
- `Entity` and `System` no longer carry unused `Logger` members - `Entity` shrinks from ~90 to 16 bytes and is copied everywhere
- Component pools grow geometrically instead of resizing to exactly-n per entity (was O(n²) copying)

### CI

- `build-and-release.yml` (shipped with the v1.0.0 retag) - the workflow now triggers on `v*.*.*` tag pushes and supports `workflow_dispatch`, runs are serialized via a concurrency group, and the `.deb` Homepage points at the correct repository. This is what restored the missing v1.0.0 release assets

### Notes

- Engine unit test suite expanded from 113 to 125 tests, all passing: state-machine ownership, tag-release-on-kill, tag/group replace semantics, and the asset store error contract
- README: documented two upcoming examples (arena survival, menu-flow skeleton)

## [1.0.0] - 2026-06-21

First stable release. The engine API (`Registry`, `GameStateMachine`, `XmlLoader`, `TileMapLoader`, components, and systems) is now considered locked for the 1.x line.

### Added

- `specs/xmlLoader.spec.cpp` + `specs/assets/xml/states.xml` - full coverage of the `XmlLoader` parser: `IsValid`, `GetTextures`, `GetObjects`, including default values, fractional float attributes, the unknown-attribute map, and missing states/sections
- `specs/registry.spec.cpp` - comprehensive `Registry` coverage: component add/remove/has/get, system management, signature-based entity/system matching, tag management, group management, entity kill with id recycling, and the deferred `Update()` add/kill queue
- `specs/tilemapLoaderEditor.spec.cpp` + `specs/assets/tilemaps/editor.map` - coverage of the editor map format: world-to-grid position math, `tileSize` variants, per-tile scale, and collider flags
- `specs/states/gameStateMachine.spec.cpp` - expanded coverage for `changeState` (including the same-state-id no-op), `resume()` on pop, `clean()`, and empty-stack safety
- `specs/components/animation.spec.cpp`, `specs/components/sprite.spec.cpp` - deeper component coverage: animation `vertical`/`isLooped` constructor argument order, frame offset and start frame; sprite `flip`, `isFixed`, and `offset`

### Notes

- Engine unit test suite expanded from 57 to 113 tests, all passing
- No engine source changes were required for testability - the existing API was already test-friendly via fixtures and direct construction

## [0.5.0] - 2026-06-01

### Added

- `examples/puzzle/` - Tetris-style puzzle game demonstrating ECS usage: board cells and active piece cells are entities, `TetrisCellComponent` stores board coordinates, `TetrisSyncSystem` maps board positions to screen positions, and the engine's `RenderSystem` handles all drawing
- `TUTORIAL.md` - full written tutorial covering ECS concepts, project setup, all built-in components and systems, writing custom components and systems, AssetStore, Logger, tags, groups, and a complete working PlayState example
- `examples/nx-platformer/` - Nintendo Switch homebrew example built with devkitPro; assets embedded via romfs, controller input via libnx `PadState`, fullscreen SDL window; use as a starting point for Switch projects
- `common/xmlLoader.h` + `common/xmlLoader.cpp` - `XmlLoader` promoted to a first-class engine type; parses `<States>/<STATE>/<TEXTURES>` and `<OBJECTS>` from XML, returns plain `XmlTextureDef` / `XmlObjectDef` structs with no ECS or AssetStore coupling
- `common/xmlLoader.h` - `LoadTexturesFromXml` free function: reads texture definitions for a state and loads them directly into the `AssetStore`

### Changed

- `examples/shooter/` - rebuilt as a proper Alien Attack-style scrolling shooter using the engine's ECS; helicopter player with animation, three enemy types, bullet spawning with cooldown, enemy spawn intervals, tiled scrolling cloud background, and DAS (delayed auto-shift) movement
- `examples/shooter/` - switched player sprite to `helicopter.png` and enemy to `helicopter2.png` for correct facing direction; fixed `RenderSystem` to respect `SpriteComponent::flip` (was hardcoded to `SDL_FLIP_NONE`)
- `examples/shooter/` - removed shooter-specific `XmlLoader.h`; spawn logic inlined into `playState.cpp`, texture loading now uses the engine's `LoadTexturesFromXml`
- `base.mk` - removed stray `#!/bin/sh` shebang, fixed `-isystem` flag to `-I/usr/local/include`, changed old-style `.cpp.o` suffix rule to modern `%.o: %.cpp` pattern rule
- `common/systems/collision.h` - fixed copy-paste bug where `entBXmax` and `entBYmax` were both computed using `colliderComponentA` instead of `colliderComponentB`
- `common/gameStateMachine.cpp` - fixed crash in `popState()` when calling `resume()` on an empty state stack
- `common/tilemapLoader.cpp` - added early return after null `IMG_Load` check to prevent null dereference
- `examples/strategy/src/game.cpp` - fixed missing `std::move(assetStore)` argument when constructing `PlayState`
- `examples/strategy/src/states/playState.cpp` - fixed `RenderSystem::Update` call to correctly dereference `AssetStore_Ptr` (`*assetStore_`), fixed `windowWidth` typo
- `README.md` - expanded examples section with per-example resource loading explanations (tile editor `.map`, hard-coded ECS, XML via `XmlLoader`)

### Removed

- `Dockerfile.nx` and the `build-nx` CI job - Switch builds are not released as artifacts; developers targeting Switch should clone the source and build with devkitPro directly

## [0.4.0] - 2023-07-30

### Added

- Map editor: file dialog implemented with NFD (Native File Dialog)

### Changed

- Editor: GTK integration, editor compilation fixes
- Registry: continued paring and refactoring

---

## [0.3.0] - 2023-07-17

### Added

- `examples/strategy/` - strategy game example with `PlayState`, `GameStateMachine` integration, tilemap rendering, tank and truck entities with collision
- `processInput` added to all game states via the `GameState` base interface

### Changed

- Game state machine test completed
- Memory leak fixes

---

## [0.2.0] - 2023-06-04

### Added

- Full ECS implementation: `Registry`, `Entity`, `System`, `Component`, `Pool`
- Built-in components: `TransformComponent`, `RigidBodyComponent`, `SpriteComponent`, `AnimationComponent`, `BoxColliderComponent`
- Built-in systems: `MovementSystem`, `RenderSystem`, `AnimationSystem`, `CollisionSystem`, `RenderColliderSystem`
- `AssetStore` for texture management
- `Logger` with color-coded output and callback support
- Entity tagging and grouping (`Tag`, `Group`, `GetEntityByTag`, `GetEntitiesByGroup`)
- Component tests and Registry unit tests

### Changed

- Build system refactored: Makefiles restructured, dynamic shared library build for engine reuse
- Multi-platform build support added

---

## [0.1.0] - 2023-01-30

### Added

- Initial project setup with LICENSE
- Basic Logger implementation (`Log`, `Err`, timestamped output)
- Spec/test conventions established
- ECS foundation: Pool class, systems logic skeleton
