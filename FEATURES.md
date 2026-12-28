# Reusing Mido across the three ports

Search by feature before writing a new implementation. Check both the [engine entry points](src/lib.rs) and the game's `engine/` gitlink. Follow the adapter to the runtime condition that enables it. See the [adoption checks](#adoption-checks) and [title boundaries](#shared-implementations-and-title-boundaries) for testing and per-game responsibilities.

## Snapshot

Public main branches reviewed on 2026-12-28 against [Mido 5bfa7a5](https://github.com/K1ngst0m/Mido/commit/5bfa7a5cf1e4c1ebadc9b95b845dbf9e4eeadbc5). The game links freeze the audited code. The Mido links follow this guide. Release tags can pin different versions.

| Game at review | Mido pin | Release tag and its Mido pin at review |
|---|---|---|
| [Dagda](https://github.com/K1ngst0m/Dagda/tree/5061277298bb2402d93c11273c581a51caca53d0) | `5bfa7a5` | [v0.4.1](https://github.com/K1ngst0m/Dagda/tree/v0.4.1) · `5bfa7a5` |
| [Masakado](https://github.com/K1ngst0m/Masakado/tree/662c0905479bbfdd6e4d4efbb1eb065c235b9a98) | `5bfa7a5` | [v0.3.2](https://github.com/K1ngst0m/Masakado/tree/v0.3.2) · `5bfa7a5` |
| [Demonica](https://github.com/K1ngst0m/Demonica/tree/2aee45c19c3ceeabc117d6c017d086ce8343fbe6) | `5bfa7a5` | [v0.1.3-preview](https://github.com/K1ngst0m/Demonica/tree/v0.1.3-preview) · `5bfa7a5` |

**Used** means a production path reaches the shared implementation, sometimes behind a setting or hardware check. **Part** means only the named subset is shared. **Local** means a distinct game implementation. **Open** means the pin has an entry point with no matching call found and a plausible use worth checking. **Pin** means that version lacks the capability. **Specific** means the format, platform or design has no established need here. **Tool** indicates test or developer support. These are source findings. A call site alone establishes neither performance nor a shipped default.

## Adoption checks

See [manual checks and issue evidence](REGRESSION.md) for the scope of the latest review. Record the player outcome separately from the integration status below.

1. Compare clipped rows, HUD edges and transitions in each title. Check the top transfer separately from the lower screen. [Demonica][sj-main] consumes lower-screen pixels for [field motion][sj-field] and host hit regions.
2. Compare [Demonica][sj-desktop], [Dagda][da-desktop] (see [boot][da-main]) and [Masakado][ma-pacing] using the same display, timed audio and cache state. Separate initial stalls from sustained play. Replay sampling can differ from the live Deck default.
3. Check the selected [Demonica library][sj-packs] after [composing layers][sj-art]. Compare against [Dagda][da-textures] and [Masakado][ma-mods]. Use a private installed library with the same enabled categories. Verify folder-specific decode counts. A generated font or donor portrait can also increment the total.
4. Use the same input, clock and starting save for an empty cache, a warm cache and a forced rebuild. Compare guest PCM, saves, progress and representative UI frames. Record CPU texture timings separately from whole-process startup.

## Runtime and display

| Feature and Mido entry point | Dagda | Masakado | Demonica | Boundary |
|---|---|---|---|---|
| [AOT](vendor/zakuro-aot), [ABI](vendor/recomp-abi) and [CPU](vendor/zakuro-cpu) | Used | Used | Used | Use [bind_image](src/lib.rs) after applying code mods. Keep probe lists, overrides and game-specific ABI checks in each caller. |
| [AOT image I/O](vendor/zakuro-aot/src/runtime.rs) · `AotImage::write_to`, `LoadedAot::read_streaming` | Open | Open | Open | All three currently compile the title at startup. Serialization exists. A safe, compatible persistent cache would require more work. |
| [System](vendor/zakuro-core), [common types](vendor/zakuro-common) and [filesystem](vendor/zakuro-fs) | Used | Used | Used | Boot, input, services, audio, archives and layered files. Games select content, DLC and data roots. |
| [GPU](vendor/zakuro-gpu) rendering, scale and interpolation | Used | Used | Used | [Device controls](vendor/zakuro-gpu/src/lib.rs) and [draw matching](vendor/zakuro-gpu/src/interpolation.rs). Keep HUD exclusions and scene detection local. |
| [Vulkan pipeline cache](vendor/zakuro-gpu/src/raster/hardware.rs) and [vertex warm-up](vendor/zakuro-gpu/src/raster/hardware/warm.rs) | Used | Used | Used | [Hardware startup](vendor/zakuro-core/src/loader.rs) activates this path with caching available. Keep title, device and driver compatibility. The vertex cache stores translation inputs. |
| [Fragment pipeline warm-up](vendor/zakuro-gpu/src/raster/hardware/fragments.rs) · `Gpu::prewarm_fragments` | Used | Used | Used | [Dagda][da-main], [Masakado][ma-main] and [Demonica][sj-main] supply a title profile and the active layer attachment at desktop boot. Applies to CPU-placed geometry on dynamic-blend Vulkan devices, including hybrid rendering on Deck. See [collecting profiles](#fragment-profiles). |
| [Scissor and viewport](vendor/zakuro-gpu/src/raster.rs) · [registers](vendor/zakuro-gpu/src/registers.rs) | Used | Used | Used | Includes the last pixel and distinguishes adjacent draws. |
| [SDL startup and recovery](src/presenter.rs) · `run_with_software` | Used | Used | Used | Each main enters the renderer fallback sequence. Games decide which features need hardware. |
| [Window composition](src/presenter.rs) · `FrameTexture`, `surface`, `target` | Used | Used | Used | Shared SDL/Vulkan target and lifetime. Keep drawable layout and pointer transforms paired. |
| [Session and crash reports](src/support.rs) | Used | Used | Used | Start before SDL initialization. Collect a local report via `--logs` or the error dialog. An interrupted report does not identify the fault. |
| [Volume and mute](src/pacing.rs) | Used | Used | Used | `gain` preserves volume while muted. Games keep their own menu layout and existing preferences. |
| [SDL file picker](src/profile.rs) | Used | Used | Used | `pick_file` handles cancellation. The caller provides translated filters, parent window and content checks. |
| [Optional files](adapters/content.rs) | Used | Used | Specific | [Dagda DLC][da-dlc] and [Masakado update and DLC][ma-addons] use standalone selections. Explicit files and launcher choices take precedence. This does not enable add-ons for Strange Journey. |
| [Playback](src/pacing.rs) · audio, drift, present timing | Used | Used | Used | Games supply fast-forward rate, reserves and suspend policy. Playback tracks persistent device drift outside the normal queue swing. Check short PCM gaps with both fast and slow clocks and compare guest PCM separately. |
| [Cadence](src/pacing.rs) · `sampling`, `request_sample`, `recover` | Used | Used | Used | Use the shared sampling and recovery clock. A cut with no valid pair can hold a still frame for a refresh. Demonica keeps its lower-screen motion and input paired. |
| [Deck and ARM ramp defaults](src/pacing.rs) · `prefer_ramp` | Used | Used | Used | Eligible live interpolated sessions use the hardware check. Record the sampling mode for benchmarks. |
| [Direct transfers](vendor/zakuro-gpu/src/lib.rs) · `compose_transfers` | Used | Used | Used | IV and IVA can compose both screens. Demonica uses `compose_top_transfers` and retains the lower pixels for motion and hit regions. |
| [Anisotropic sampling](vendor/zakuro-gpu/src/lib.rs) · `enable_anisotropy` | Used | Used | Used | Opt in on Demonica. Check dungeon surfaces, sprite edges and handheld cost separately. |
| [Display layers](vendor/zakuro-gpu/src/lib.rs) · `prewarm_display_layers`, `display_layers` | Used | Used | Used | The three manifests expose effects. The [adapter](adapters/display.rs) consumes title-specific profiles. Validate protected UI pixels and foreground masks for each scene. |
| [Movie readback](vendor/zakuro-gpu/src/lib.rs) · `movie_playback` | Used | Specific | Specific | [Dagda's film detector][da-film] controls the transfer. Verify a decoder path before porting it. |
| [Camera rig](src/camera.rs) and [relative mouse capture](src/camera/mouse.rs) | Used | Used | Specific | The IV games share orbit and focus handling. Grid turns in Strange Journey have different semantics. |
| [Sprite placement](src/sprites.rs) · `fit`, `scale_about` | Used | Used | Specific | IV-family overlays. Demonica composes cropped panels from two screen sources. |
| [LZ11](src/art.rs) · `decompress` | Used | Used | Used | Shared bounds checks and decompression. [Demonica][sj-unpack] keeps its LZ10 and RLE30 formats and rejects zero sizes. |
| [HUD sampling](src/art.rs) · `taps`, `over`, `sample_pairs` | Used | Used | Specific | Check premultiplication and pixel rounding against the intended rendering path. |
| [Host keyboard requests](vendor/zakuro-core/src/lib.rs) | Used | Part | Specific | [Masakado][ma-main] retains a fixed applet answer. Its [playable naming grid][ma-entry] receives SDL text, backspace and enter and emits guest touches. |

## Fragment profiles

Use a cold desktop run with `ZAKURO_FRAGMENT_HINTS=0`, `ZAKURO_CPU_SHADERS=1` and `RUST_LOG=zakuro_gpu::fragments=debug` to collect first requests. Keep the numeric payload of each distinct line in the game's `profiles/usa.fragments`. Each line contains the depth attachment bit followed by 29 masked hexadecimal specialization values. Put frequently drawn states first. The loader reads up to 96 valid rows. A draw requesting a queued pipeline moves it ahead of unused predictions. The profile contains no shader program or driver cache.

A leading `+` also requests a translated mesh variant through `Gpu::prewarm_mesh`. [Dagda][da-mesh] reads its first field program from the player's RomFS. The engine uses the normal vertex cache, checks the live instructions and operands before use, and falls back on a miss. Only add a program after verifying the bound draw against a cold capture. Keep program bytes out of profiles.

On Linux the Vulkan and vertex JIT compiler threads [lower their own scheduling priority](vendor/zakuro-gpu/src/lib.rs). The drawing thread keeps its priority, including when a shader must compile synchronously. For a cold scene compare time spent waiting for vertex work, the audio reserve and the point when each pipeline becomes available.

Calling `compose_transfers` prepares the standard display pipelines ahead of the first paced frame. With both screens composed on a hybrid renderer, matching in-place RGB565 bloom transfers can [stay on the GPU](vendor/zakuro-gpu/src/raster/hardware/halve.rs). The regular path handles different layouts, stale surfaces and unrecognized overlaps. Verify the entire guest allocation including padding, plus real and interpolated light effects.

At startup, [solid attachment uploads](vendor/zakuro-gpu/src/raster/hardware.rs) clear the full render target at its final scale. A CPU [display transfer](vendor/zakuro-gpu/src/lib.rs) can fill a linear screen directly from a uniform tiled source of the same size. Both paths compare every pixel, including alpha or stencil. Test a changed final pixel, a padded destination and depth readback before extending either case.

With `compose_top_transfers`, the [lower LCD readback](vendor/zakuro-gpu/src/raster/hardware/display.rs) can run in the transfer batch at 1–4× scale. This path learns which full-size 320×240 views the host actually reads. The native and interpolated views count separately. Crops and queue misses keep the synchronous path. Verify a moving lower panel and a repeated still on the same input, including the frame that changes which buffer is visible.

Compare identical new and warm cache runs on the target device with the normal shader mode restored. Check the transition separately from steady play. Include both display layer configurations, a changed effect, input, audio reserve and saved data. Keep profiles in the consumer so titles can select their own scenes and update their hints independently.

## Content, language and saves

The IV games include [the framework](adapters/framework.rs) in [Dagda's mods module][da-mods] and [Masakado's packages module][ma-packages]. [Demonica][sj-packages] imports the installer and selection modules directly. `selection.rs` includes `package_menu.rs`. Looking only for `mido::` misses these calls. Masakado's `crate::mido` also names a local fusion controller.

| Feature and Mido entry point | Dagda | Masakado | Demonica | Boundary |
|---|---|---|---|---|
| [Sessions, backups and restore](src/saves.rs) | Used | Used | Used | `Session`, `backup`, `check`, `Prepared`, `publish` protect the tree. `backup` keeps the 50 newest. Slot parsing, previews and campaign routing stay local. |
| [File transactions](src/mods/transaction.rs) and [staging leases](src/mods/transaction/staging.rs) | Used | Used | Used | Use `Batch` to publish, promote and recover under the session lock. A worker may outlive its menu. |
| [Loose mods](vendor/zakuro-core/src/mods.rs) and [layered RomFS](vendor/zakuro-fs/src/layered.rs) | Used | Used | Used | The title loader consumes the selected roots and donors. Honor the active profile, disabled content and safe mode. |
| [Manifest, dependencies, conflicts and file claims](src/mods/mod.rs) | Used | Used | Used | `Profile`, `Manifest`, `safe_path`, `claim`. Check title capabilities before exposing a field. |
| [Controller file browser](src/mods/browser.rs) | Used | Used | Used | `Browser`, `Pick`, `read_archive`. Supply accepted extensions and destination. |
| [Package installation](adapters/install.rs), [selection](adapters/selection.rs) and [actions](adapters/package_menu.rs) | Used | Used | Used | Includes ZIP checks, catalog, review and apply. Menu layout and launcher input types stay local. |
| [Per-launch content and recovery](adapters/framework.rs) | Used | Used | Local | Demonica builds a separate image over a possible Classic donor and validates the final tree. |
| [Bundled examples](adapters/bundled.rs) | Used | Used | Local | Demonica ships an external example through its packager and rejects IV example hooks. |
| [Host menus](src/i18n.rs) and [fallback font](vendor/menu-font.ttf) | Used | Used | Used | `Catalog` supplies common labels. [Demonica's menu][sj-language] supplements the shared set. |
| [Language file collection and validation](src/mods/language.rs) | Used | Used | Used | Keep archive revisions, supported languages and locale selection with the game. |
| [MSG2 message edits](src/mods/message.rs) | Used | Used | Part | [Demonica's MBM adapter][sj-mbm] normalizes a TBB1 bank, calls `message::patch` and rebuilds aligned banks. |
| [Custom alphabet and font rasterization](src/mods/charset.rs) | Used | Used | Specific | IV Shift-JIS and A4/A8 sheets. Demonica uses the default message codec and rejects custom mod fonts. |
| [Model validation](src/mods/model.rs) and [code patches](src/mods/code.rs) | Used | Used | Specific | Demonica rejects these manifest fields. A package installer alone cannot enable them. |
| [Reward, experience and cost rules](adapters/logic.rs) | Used | Used | Local | IV hooks support revision mapping. [Demonica's multipliers][sj-boost] follow game-specific settlement rules. |
| [SDDS4G archive edits](src/mods/archive.rs) | Used | Specific | Specific | The `ARCHIVE` flag is true only in Dagda. |
| [Texture library](adapters/textures/library.rs), [import](adapters/textures/import.rs) and [tests](adapters/textures/tests.rs) | Used | Used | Used | ZIP/folder staging, categories, active entry and mount counts. Games set filtering and defaults. |
| [Texture menu](adapters/pack_menu.rs) | Used | Used | Part | Share [ImportJob](adapters/textures/library.rs) and cancellation. [Demonica’s menu][sj-texture-menu] rolls back a live mount on commit failure. |
| [Pack selection and overlays](vendor/zakuro-gpu/src/pack.rs) | Used | Used | Used | Entries, layers, per-material rules and decodes. Demonica prioritizes generated fonts over user art and user portraits over DS portraits. |
| [First-use history](src/mods/prewarm.rs) · `anticipate` | Used | Used | Used | Resolves eligible keys using `cache/texture-order.bin`. Distinguish history, material eligibility and generated file persistence. |
| [GPU upload staging](vendor/zakuro-gpu/src/raster/hardware/staging.rs) · `stage_replacements` | Used | Used | Used | A bounded head start for decoded textures. Check first-use latency and upload pressure separately. |
| [Dialogue sheet registration](vendor/zakuro-gpu/src/lib.rs) · `set_dialogue_sheets` | Used | Used | Specific | Requires the right sheet identities, locale and replacement policy. |

## Replays, diagnostics and distribution

[Live HID capture](adapters/hid.rs) can record the boot clock and final guest input in a new file. The [effects adapter](adapters/display.rs) reads opt-in layer settings for Vulkan composition. Supply texture identities per game and classify the effective font pages after overlays. Keep the lower-screen sampling path independent.


| Feature and Mido entry point | Dagda | Masakado | Demonica | Boundary |
|---|---|---|---|---|
| [Fixed clock and HID replay](vendor/zakuro-core/src/replay.rs) · `Replay` | Tool | Tool | Tool | All three open recordings. Match the raw input path and the original starting tree. |
| [HID capture](vendor/zakuro-core/src/replay.rs) · `Recorder` | Tool | Tool | Tool | The IV games use the [HID adapter](adapters/hid.rs) for a new recording in an explicit desktop profile. [Demonica][sj-main] also supports takeover. Keep recordings out of player integrations. |
| [Headless scene checkpoints](src/scene.rs) | Tool | Tool | Tool | `Scene::begin` and `finish_frame` relocate open file handles. Pair with matching disk state and allow presentation warm-up. |
| [Frame telemetry](src/metrics.rs) · `Trace`, `Tick` | Tool | Tool | Tool | `mido.tsv` tracks present intervals, work, audio reserve and drops. Monitor scanout needs separate measurement. |
| [Texture telemetry](src/metrics.rs) · `texture_summary` | Tool | Tool | Tool | Check total decodes and Demonica’s separate managed-library count. Font and donor decodes can inflate totals. |
| [Paired regressions](scripts/regress-pair.py) | Tool | Tool | Specific | IV and IVA fixture paths and clock checks. Add a separate campaign driver before using with Demonica. |
| [Replay benchmarks](scripts/replay-bench.py) and [tests](scripts/test_replay_bench.py) | Tool | Tool | Tool | Use survey, select and record for IV and IVA. Use `sj` for Redux or Classic with its own fixtures and optional managed pack. For `record` and `sj`, pass `--sampling ramp` to measure the 60 Hz Steam Deck live interpolation policy. Keep the default for reference replay comparisons. Check queue statistics separately from real-device playback. |
| [Release build wrapper](scripts/build.sh) | Used | Used | Used | Run at the game root with the pinned engine checkout. |
| [Linux x64](scripts/build-linux.sh), [container](scripts/Containerfile) and [packages](scripts/linux-packages.txt) | Used | Used | Used | Portable build with read-only inputs and a separate target directory. |
| [Windows toolchain](scripts/windows-common.sh) | Used | Used | Used | Frontends pass the program name. Keep program resources and notices with each game. |
| [SDL CMake wrapper](scripts/cmake-sdl), [buffers](scripts/sdl.cmake) and [presentation](scripts/sdl-present.cmake) | Used | Used | Used | Check the SDL version linked into the artifact when testing presentation. |
| [Linux architecture checks and packaging](scripts/linux_package.py) | Used | Used | Used | `target`, `strip_debug`, `archive`. Validate platform and machine before assigning an artifact name. |
| [Steam Deck AppImage](scripts/linux_package.py) | Used | Used | Local | Dagda and Masakado accept a pinned [uruntime](scripts/LICENSE-uruntime). Check the actual packaged image in Game Mode. Demonica uses appimagetool. |
| [Linux ARM64](scripts/build-linux-arm64.sh) | Used | Used | Used | Build support alone gives no evidence of release or playability on the target. |
| [Menu font subset](scripts/subset-font.py) | Tool | Tool | Tool | [menu_font](scripts/menu_font.py) checks sources, weight and coverage. [Demonica][sj-subset] keeps its supplemental glyph selection. |
| [Local tests](scripts/test.sh) | Tool | Tool | Tool | Run `./scripts/test.sh` from Mido or `./engine/scripts/test.sh` from a game root. Each game uses its own engine checkout. |
| [Generated assets](src/cache.rs) · `Assets::bytes`, `load_or_build` | Used | Used | Used | Cache larger static [sheets](src/art.rs), generated language pages and [Demonica’s HD pack][sj-cache]. Revalidate sources and bound the output. Keep transient effects, poses, game state and executable images out. |

## Shared implementations and title boundaries

These shared entry points serve the pinned ports. Validate each caller independently.

### Small extractions

| Priority and source | Shared entry point | Keep and verify in each game |
|---|---|---|
| 1 · [Dagda startup][da-engine], [Masakado startup][ma-engine] and [Demonica startup][sj-engine] | Use [bind_image](src/lib.rs) to reject empty or unordered entries, attach overrides and plugin state and check for stale code. | Preserve post-mod code selection, probes, hints and per-game hooks. Measure startup before considering persistence. Never load untrusted executable caches. Recheck ABI, host, compiler options, content and override identity. |
| 2 · [Dagda assets][da-assets] and [Masakado art][ma-art] | Use [art](src/art.rs) for layered RomFS, STEX bounds, LZ11 and premultiplied decode. Cache larger derived images with [Assets](src/cache.rs). | Preserve each renderer's alpha conversion, portrait names and cache. Compare mod precedence, truncation and translucent edges. |
| 3 · [Masakado bindings][ma-bind], [Demonica bindings][sj-bind] and [Dagda preferences][da-prefs] | Use [assign](src/lib.rs) for swap-on-conflict. Keep each binding table and device legend local. | The IV action tables include Mapper. Demonica has separate map, touch peek and fast-forward keys with different X/Y positions. Check reconnect and gamepad labels. |
| 4 · [Dagda package][da-package], [Masakado package][ma-package] and [Demonica package][sj-package] | Use [package_common](scripts/package_common.py) for Cargo and SDL notices and SHA-256 sidecars. Check each executable and its own manifest. | Keep extra licenses, bundle contents, signing, archive ownership and executable names local. Reject wrong architecture and test extracted manifests. |
| 5 · [Dagda discovery][da-import] and [Demonica discovery][sj-import] | Use [emulators and scan_profiles](src/saves.rs) for ID0/ID1 discovery across Citra, Azahar and Flatpak. | Separate archive IDs, locks, slot headers and multi-file pairing. Demonica has two distinct `sj00.sav` files. Masakado's [two-slot cartridge][ma-saves] has different needs. |
| 6 · [Shared subset](scripts/subset-font.py) and [Demonica subset][sj-subset] | Use [menu_font](scripts/menu_font.py) for source validation, coverage and weight 550 subsetting. | Keep each alphabet, existing font subtraction, font naming and license output. Test without installed CJK fonts. |
| 7 · [Dagda projection][da-proj] and [Masakado projection][ma-proj] | Use [camera::projection](src/camera.rs) for aspect constants and plugin state. | Revision-specific hook addresses, matrix sites and movie exclusions stay local. Check updated Masakado as well as base. |

### Startup and support

[Session reports](src/support.rs) record bounded, local, structured milestones and an explicit terminal status. A missing end marker means an interrupted session, without identifying its cause. Use the desktop error dialog or `--logs`. Use `--diagnose` or the launcher's Diagnostics setting for a [local support ZIP](src/support/diagnostics.rs). The three game parsers consume `support::diagnostics::arguments()` for normal play and setup. Record numeric settings, flags without values, content and texture counts, display and audio summaries. Disabled texture mask bits 0–6 mean demons, portraits, backgrounds, models, fonts, interface and other. No user files are attached. The **Open Diagnostic Reports** launcher action opens `{data}/diagnostics` outside the cloud save folders. Standalone archives live under `--logs` in the diagnostics folder. Check the last complete ZIP after forced exit, a normal exit, missing content, player privacy and launcher Play/Prepare with the switch on and off. The [profile picker](src/profile.rs) handles SDL selection and cancellation. The [content adapter](adapters/content.rs) preserves local path selections separately from portable settings. Only titles with matching file formats include it. Never infer successful mounting from preparation.

### Stateful extractions

| Feature and source | Shared work | Keep and verify in each game |
|---|---|---|
| Launcher setup · [Dagda][da-setup], [Masakado][ma-setup], [Demonica][sj-setup] | Use [profile](src/profile.rs) for single-line input errors and [Batch::receipt](src/mods/transaction.rs) for transactional setup metadata. | Keep title revision and optional file rules local. Test a wrong optional input, then confirm that installation, the prior receipt and saves survive a failed retry. |
| Settings and launcher · [Dagda][da-launch], [Masakado][ma-launch], [Demonica][sj-launch] | Use [profile](src/profile.rs) for host paths and editable TOML reads. Stage writes with [stage_text](src/mods/transaction.rs). Dagda deserializes typed settings and retains unknown fields. | [Dagda][da-prefs] flattens unknown fields. [Masakado][ma-settings] and [Demonica][sj-settings] edit documents. Preserve defaults, legacy keys, CLI precedence, Big Picture session state and both Demonica save roots. |
| Controller and window lifecycle · [Dagda][da-desktop], [Masakado][ma-desktop], [Demonica][sj-desktop] | Use [input](src/input.rs) for focus recovery, held keys and controller reconnection. Keep live mouse capture and per-title shortcuts with the caller. | Camera capture, right-stick actions, held actions and the first click after changing device depend on live game state. Use focused SDL windows. |
| Fast-forward · [Dagda][da-speed], [Masakado][ma-pacing], [Demonica][sj-speed] | Use [pacing](src/pacing.rs) for fractional display phases, submit timing and FIFO recovery. | Dagda carries a missed draw when late. Masakado alternates at 2×. Demonica has right-stick input and audio drain. A benchmark requiring every picture cannot validate skipping. |
| [IV texture manager](adapters/pack_menu.rs) and [Demonica jobs][sj-texture-menu] | Use [ImportJob](adapters/textures/library.rs) for cancellation, progress and result ownership. | Demonica hot-loads before commit and remounts the previous art on failure. Test cancel, immediate retry, failed publication and restart. |
| [Dagda DLC][da-dlc] and [Masakado add-ons][ma-addons] | Use [check_dlc](src/mods/mod.rs) for bounded partition validation and title checks before mounting. | Title IDs, updates, expected executable and quest tables vary. Verify optional inputs one at a time. |
| [IV backup UI][ma-history] and [Demonica history][sj-history] | Use [timestamp](src/saves.rs) to interpret backup IDs. Render the list and slot metadata in each game. | Preview metadata, recovery ordering, overwrite warnings and campaign isolation are game decisions. |

### Asset lifetime and other adapters

- **Persistent generated assets.** [Demonica’s pack][sj-cache] uses a directory, lock and verified masks. [The shared cache](src/cache.rs) also supports bounded individual derivatives. Use versioned inputs including the effective source bytes, rendering parameters affecting output and generator identity. Keep disposable files in the local profile outside user trees, cloud saves, backups and packages.
- **Replay video.** [Demonica's exporter][sj-capture] combines rendered frames and guest audio. Extract the encoder pipe, temporary file cleanup and final mux when needed. Preserve each compositor's pixels and guest sample count. [Dagda's film code][da-film] plays in-game movies.
- **Launcher achievements.** [Dagda][da-ach] is the reference for SDK lifetime and eligibility. Share a transport only with another verified consumer. Game rules own event detection, save previews and unlock conditions. Replays and diagnostics must stay isolated from profiles.
- **Discord presence.** [Masakado][ma-presence] owns the public implementation at this snapshot. Reuse the IPC worker, reconnect and shutdown behavior after checking pending engine work. Keep opt-in policy, app IDs and game status text local.
- **Developer capture.** [Demonica's LCD review][sj-review] replays paired pictures through its layout. A shared fixture reader and report can help other games. Verify live inputs and presentation history separately.

## Maintaining the guide

1. Check the pin with `git ls-tree HEAD engine` in the game. Search this page, `src`, `adapters` and `vendor` before adding a parallel helper. Check for indirect imports, guards, explicit flags and fallbacks.
2. Update the feature row with its entry point and verification boundary when Mido changes. When a game adopts it, update that game's snapshot, caller links and states together. Recheck the release tag separately. A local branch or green candidate run cannot move a game pin.
3. Run `python3 scripts/check-features.py`. The [offline check](scripts/check-features.py) covers shared Rust modules, adapters, script files, vendored crates and local links. With the three named repositories under one directory, run `python3 scripts/check-features.py --games /path/to/checkouts` to check the referenced commits, source paths and current HEAD pins. Manual review still owns runtime gates and suitability.
4. Use matching private recordings, baselines and save copies. Compare each game to itself. Test Redux and Classic separately. Keep assets, saves and local paths out of the guide. Follow [the verification rules](AGENTS.md) before changing behavior.

[da-ach]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/achievements.rs
[da-assets]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/ui/assets.rs
[da-desktop]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/desktop.rs
[da-dlc]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/dlc.rs
[da-engine]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/engine.rs
[da-film]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/film.rs
[da-import]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/saves/emulator.rs
[da-launch]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/recomplauncher.json
[da-main]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/main.rs
[da-mesh]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/display.rs
[da-mods]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/mods/mod.rs
[da-package]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/scripts/package.py
[da-prefs]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/preferences.rs
[da-proj]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/projection.rs
[da-setup]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/setup.rs
[da-speed]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/desktop/speed.rs
[da-textures]: https://github.com/K1ngst0m/Dagda/blob/5061277298bb2402d93c11273c581a51caca53d0/src/mods/textures.rs
[ma-addons]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/addons.rs
[ma-art]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/iv_art.rs
[ma-bind]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/desktop/bindings.rs
[ma-desktop]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/desktop.rs
[ma-engine]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/iv.rs
[ma-history]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/saves/browser.rs
[ma-launch]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/recomplauncher.json
[ma-main]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/main.rs
[ma-mods]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/mods.rs
[ma-pacing]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/pacing.rs
[ma-package]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/scripts/package.py
[ma-packages]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/packages.rs
[ma-presence]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/presence.rs
[ma-proj]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/projection.rs
[ma-saves]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/saves.rs
[ma-settings]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/settings.rs
[ma-setup]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/setup.rs
[sj-art]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/ds/art.rs
[sj-bind]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/desktop/bindings.rs
[sj-boost]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/boost.rs
[sj-cache]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/hd_font/cache.rs
[sj-capture]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/capture.rs
[sj-desktop]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/desktop.rs
[sj-engine]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/redux.rs
[sj-field]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/field/motion.rs
[sj-history]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/desktop/menu/history.rs
[sj-import]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/backups/import.rs
[sj-language]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/desktop/menu/language.rs
[sj-launch]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/recomplauncher.json
[sj-main]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/main.rs
[sj-mbm]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/packages/mbm.rs
[sj-package]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/scripts/package.py
[sj-packages]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/packages.rs
[sj-packs]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/packs.rs
[sj-review]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/review.rs
[sj-settings]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/settings.rs
[sj-setup]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/setup.rs
[sj-speed]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/desktop/speed.rs
[sj-subset]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/scripts/subset-menu.py
[sj-texture-menu]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/desktop/menu/textures.rs
[sj-unpack]: https://github.com/K1ngst0m/Demonica/blob/2aee45c19c3ceeabc117d6c017d086ce8343fbe6/src/compression.rs
[ma-entry]: https://github.com/K1ngst0m/Masakado/blob/662c0905479bbfdd6e4d4efbb1eb065c235b9a98/src/ui/entry.rs

### Interrupted graphics sessions and software audio

[Startup](src/presenter.rs) can try a separate GPU device on the next interactive launch after an interrupted shared startup, then software if the independent device also fails. The IV opening after name confirmation signals a second vulnerable interval. A normal exit clears the recovery path. Explicit `MIDO_RENDERER=shared`, `upload` or `software` selects the starting mode for diagnosis. Preserve the original report and compare the effective guest renderer.

[Playback](src/pacing.rs) enables [waveform overlap](src/pacing/slow.rs) only for a software guest renderer running below real time at normal speed. All three adapters report the actual backend after boot. Check a slow section and the return to ordinary playback with an isolated output device. The guest audio trace is recorded before this correction.
