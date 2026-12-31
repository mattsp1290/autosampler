# Sampling toolkit roadmap to the 0.2.0 release

Status as of 2026-12-31 (plan checklist updated as PRs merge; survey tables, audited refs and the blocker table are the 2026-12-18 snapshot). Covers five repositories:

| Repo | Kind | Lines of Rust (src) | Tests | Git tag |
| --- | --- | --- | --- | --- |
| [autosampler](https://github.com/mattsp1290/autosampler) | library | ~1.5k | 21 (1 ignored, needs hardware) | v0.1.0 |
| [multisample-formats](https://github.com/mattsp1290/multisample-formats) | library | ~4.1k | 73 (74 with `--all-features`) + golden hashes | v0.1.0 |
| [plugin-hostkit](https://github.com/mattsp1290/plugin-hostkit) | library + `plugin-scanner` bin | ~10.7k | 63 (plugin-dependent ones skip without a fixture) | v0.1.0 |
| [plugin-render-bridge](https://github.com/mattsp1290/plugin-render-bridge) | library + `plugin-renderer` bin | ~2.6k | 42 (84 with the `testing` feature) | v0.1.0 |
| multisamples (private) | Tauri desktop app, the consumer | n/a | n/a | none |

None of the four crate names is taken on crates.io (checked 2026-12-18).

Audited refs: each repo's default branch on 2026-12-18. For autosampler and
plugin-hostkit, `main` is the `v0.1.0` tag. For multisample-formats, the tag
(`f7fc9e9`), the default branch `implement/multisample-formats-plan-72yq` and
`main` (`ab22942`) are different commits with identical trees. For
plugin-render-bridge, `main` (`8c08cf6`) is two commits and one file ahead of
the tag (`5e853c8`).

## Where things stand

autosampler is at version 0.2.0 and the other three crates are at 0.2.1, all
with changelogs. Since 2026-12-20 each
release is a pinned commit instead of a crates.io release, and users depend
on it with `rev` (see "Release steps" below). The render bridge depends on
plugin-hostkit's 0.2.1 commit. The open questions were decided on 2026-12-19 (see "Decisions").

## How the pieces fit together

```text
                      multisamples (private Tauri app)
                 ms-vst3   ms-audio            ms-export
                    │      │       │               │
                    ▼      ▼       ▼               ▼
            plugin-hostkit ◄── plugin-render-bridge   autosampler   multisample-formats
            (load, scan,       (offline note render,  (MIDI out to   (Instrument model,
             process, state,    crash-isolated child   hardware, WAV   16 exporters,
             editor views)      over JSON lines)       capture, trim)  sample naming)
```

Two ways to get audio, one way to package it:

1. **Software instruments:** `plugin-hostkit` hosts a VST3; `plugin-render-bridge`
   runs it in a child process and writes one WAV per note/velocity.
2. **Hardware instruments:** `autosampler` sends MIDI to a synth, records the audio
   interface, and finds silence bounds.
3. **Packaging:** `multisample-formats` builds an `Instrument` from those WAVs
   (`builder::build_instrument_from_dir`) and exports SFZ, Decent Sampler, Bitwig,
   MPC keygroup, Ableton, and so on.

All four were extracted from multisamples revision `a220778` on 2026-10-03/04,
with publication audits, CI on GitHub Actions and Git tags. The app
depends on the pinned release commits, so it is the real-world integration test.

What does not exist yet: anything that joins the pieces outside the private app.
No example joins the crates end to end (render → WAV dir → instrument → export), and the crates each carry their own
copy of some shared ideas (see "Coherence" below).

## Blockers to publishing

This table is the 2026-12-18 snapshot, when the first release was planned as
0.1; see "Phase 3" and "Decisions" for how each was resolved.

These stopped `cargo publish` or would have made a 0.1 we regret. crates.io
is no longer the target (2026-12-20), so B1 and B7 are resolved by pinned-commit
releases.

| # | Repo | Blocker | Why it matters |
| --- | --- | --- | --- |
| B1 | plugin-render-bridge | Depends on `plugin-hostkit` by Git tag. | crates.io rejects Git dependencies. Needs `plugin-hostkit = "0.1"` once hostkit is published, so hostkit must go first. The bridge also re-exports hostkit (`pub use plugin_hostkit;` in `src/lib.rs`), so every breaking hostkit release forces a breaking bridge release. |
| B2 | autosampler, plugin-hostkit, multisample-formats | autosampler and hostkit pin all normal dependencies with `=` (for example `cpal = "=0.17.1"`, `libc = "=0.2.183"`). multisample-formats pins `flate2 = "=1.1.9"` to the version in the source lockfile at extraction. | Exact pins in a library force every downstream app onto those versions and cause resolver conflicts (hostkit's `libc` pin is the most likely to collide). Keep the lockfile for reproducibility; loosen `Cargo.toml` to caret ranges. For flate2, the golden test already compares decompressed Ableton content, so the pin can be dropped. |
| B3 | multisample-formats | `Sf2Exporter` writes a SoundFont with no audio. | A published "SoundFont 2" exporter that produces silent files is a bug report waiting to happen. Either embed samples or mark it experimental/remove it for 0.1. **Needs Matt's call.** |
| B4 | multisample-formats | Five exporters (EXS24, NN-XT, TAL, TX16Wx, 1010music) are structs with inherent `export_*` methods, no `FormatExporter` impl and no `ExportFormat` variant, so they cannot be registered. Several exporters write something other than the target product's native file: NKI (`.nicnt`), Korg, OP-XY and the unregistered EXS24 write JSON descriptors; Bitwig writes a loose `multisample.xml`, not a `.multisample` ZIP. `ExportFormat::extension()` also disagrees with the files written: Kontakt `nki` vs `.nicnt`, Ableton `adv` vs `.adg`, Tonverk `tonverk` vs `.elmulti`. | The public API promises formats it cannot deliver. Adding variants and trait impls is API-breaking, and cheap now, expensive after 0.1. **Needs Matt's call** on each exporter (fix, label experimental, or drop) and on what `extension()` should mean. |
| B5 | all | Public enums (`ExportFormat`, `BitDepth`, error enums, `PluginKind`) are not `#[non_exhaustive]`. | Without it, every new format or error variant after 0.1 is a breaking change. |
| B6 | multisample-formats | The `serde` feature only gates the derive on `ExportFormat` (`src/format.rs`). The instrument model derives serde unconditionally, and the JSON exporters need serde and serde_json. | Users will expect the feature to make serde optional. Either gate the model derives too (bigger change, since the JSON exporters still need serde), or document the feature as "serde for `ExportFormat`". |
| B7 | autosampler, multisample-formats | READMEs (and the packaged `docs/publication-audit.md`) say crates.io publication is out of scope and tell users to depend on the Git tag. | Docs need to switch to `cargo add` once published. |
| B8 | plugin-hostkit, plugin-render-bridge | `BridgeRenderer` and the hostkit scanner look for the `plugin-renderer` and `plugin-scanner` helper binaries beside the running executable. Cargo does not build a library dependency's binary targets. | Docs done: hostkit's `scanner` module docs (plugin-hostkit#8) and the bridge's crate docs (plugin-render-bridge#3) give the recipe. The end-to-end example (C4) should show it too. |
| B9 | plugin-hostkit, plugin-render-bridge | `assets/compatible-logo.png` is packaged in both crates, but hostkit's `THIRD-PARTY-NOTICES.md` says it is not covered by the MIT license. | Exclude `assets/` from the package and link the README image by URL, or confirm the logo terms (open question 4). |

## Coherence across the crates

| # | Finding | Proposal |
| --- | --- | --- |
| C1 | `BitDepth` is defined three times: autosampler, plugin-render-bridge, and the app's ms-core. | Pick one owner. **Architecture choice for Matt:** a tiny shared crate, or let one crate re-export it. |
| C2 | Sample-file naming (`C4_v127.wav`) has three writers: autosampler's private recorder helper, `multisample_formats::naming::render_sample_filename`, and the export-side `util::sample_filename`. Formats' parser rejects the `_rrN` names its writer produces. That rejection was explicitly accepted during extraction (`docs/naming-decision.md`) and is already tested (`naming.rs`, `rendered_filename_source_behavior`). | One naming module for input names. Whether to reverse the accepted `_rrN` behaviour is **Matt's call** (Phase 3). |
| C3 | Silence trimming lives in autosampler; the bridge has its own tail-silence threshold. | Fine to keep separate for 0.1, but document which to use for rendered plugin audio. |
| C4 | No end-to-end example. | Add `examples/render_and_export.rs` (bridge → WAV dir → instrument → SFZ) once the dependency direction is settled. |

## Test coverage

| Repo | Covered well | Gaps |
| --- | --- | --- |
| autosampler | MIDI message encoding/validation, MIDI input decoding, config negotiation, capture contention, silence bounds for float and 16/24/32-bit integer WAVs, note-name boundaries, WAV round trip. | The record path has no fake device, so `HardwareRecorder` is only exercised on real hardware. |
| multisample-formats | Golden SHA-256 output for all 16 exporters, 20 validation tests, naming, round-trip parse tests for SFZ and Decent Sampler output, XML well-formedness for the 8 XML exporters. | No test that any output loads in its target product (stated in README). |
| plugin-hostkit | Discovery, scanner CLI and blacklist, presets, SDK ABI check, fixture instrument renders audible audio on macOS and Linux, MSRV and docs checked in CI. | Editor, instance and COM modules have few unit tests (5, 2 and 9; most behaviour needs a live plugin). |
| plugin-render-bridge | Protocol, deadlines, kill/respawn, clean shutdown status, buffers, WAV, MIDI, render latency, mock processors; fixture render, kill, respawn and clean shutdown on macOS and Linux. | Nothing major for 0.1. |

## macOS (Matt's M4)

All four crates run CI on `macos-latest` (Apple silicon), and both integration
workflows build the Steinberg SDK fixture instrument and run it on macOS.
`[package.metadata.docs.rs]` lists `aarch64-apple-darwin` first for autosampler,
hostkit and the bridge, so docs.rs would show macOS-only items such as the Cocoa
editor path if the crates were ever published; locally, `cargo doc` on a Mac
shows them.

## Plan

Work goes in this order. Each line is one small PR unless noted. Since 2026-12-19
each PR is reviewed by a Claude (Fable) reviewer and merged once it approves.
Since 2026-12-19 the Phase 3 decisions are made in this plan (see "Decisions").

### Phase 1: tests
- [x] autosampler: silence detection on 16-, 24- and 32-bit integer WAVs (autosampler#2).
- [x] autosampler: note-name boundaries (C-1, G9): already covered by `note_names_spot_check`. Preview-filename and velocity boundaries dropped: `sample_filename` is a one-line `format!`.
- [x] multisample-formats: add a macOS CI job (multisample-formats#2, on the default branch `implement/multisample-formats-plan-72yq`; `main` has diverged).
- [x] `cargo package --locked` in CI for autosampler, multisample-formats and plugin-hostkit (autosampler#7, multisample-formats#8, plugin-hostkit#7). plugin-render-bridge cannot package until B1 is fixed.
- [x] multisample-formats: round-trip parse tests for SFZ and Decent Sampler output (multisample-formats#3). They exposed two exporter bugs, both fixed:
  - [x] No XML escaping in any of the 8 XML exporters, so a name like "Keys & Pads" wrote malformed files (multisample-formats#4).
  - [x] Round robin never cycled: SFZ lacked `seq_length`, Decent Sampler lacked `seqMode`/`seqLength` (multisample-formats#5). A set is every zone with the same key and velocity ranges across the instrument; this is documented on `Zone::round_robin` and reversible.
- [x] plugin-hostkit, multisample-formats: pin CI to 1.93 so MSRV is checked (multisample-formats#2, plugin-hostkit#1).
- [x] plugin-hostkit, plugin-render-bridge: run the SDK fixture integration job on macOS (plugin-hostkit#2, plugin-render-bridge#1). This found that hostkit's fixture test could not pass on macOS: `VstInstance::terminate` dispatches to the main thread there, so the test now runs with `harness = false`.
- [x] plugin-render-bridge: detect a plugin that crashes or hangs during shutdown, with `BridgeRenderer::shutdown` returning the child's exit status (plugin-render-bridge#2).

### Phase 2: docs and examples
- [x] plugin-render-bridge: crate-level docs (plugin-render-bridge#3), written by hand because the README's relative logo image would break on docs.rs.
- [x] All: crates.io metadata and `[package.metadata.docs.rs]` (plugin-hostkit#3, plugin-render-bridge#4, autosampler#4, multisample-formats#6). hostkit's `include` is left for the logo decision (B9).
- [x] All: replace yanked `serde`/`serde_core`/`serde_derive` 1.0.229 and `pin-project-lite` 0.2.17 in `Cargo.lock` (plugin-hostkit#4, plugin-render-bridge#5, multisample-formats#7, autosampler#5).
- [x] multisample-formats: `examples/dir_to_sfz.rs`, build-from-dir → SFZ and Decent Sampler export, run in CI and shipped in the crate (multisample-formats#9).
- [x] plugin-hostkit: add a `cargo doc` step with `-D warnings` (plugin-hostkit#1). multisample-formats already had one.
- [x] plugin-hostkit: document the macOS main-thread rule for `terminate` and drop (plugin-hostkit#5).
- [x] plugin-hostkit: on macOS, `terminate` from a worker with no running main loop now returns an error instead of panicking after marking the instance terminated, and drop keeps the library and host context alive instead of unloading them under a live plugin (plugin-hostkit#6).
- [x] All: move CI to `actions/checkout@v5` (autosampler#7, multisample-formats#8, plugin-hostkit#7, plugin-render-bridge#6).
- [x] B8: "ship the helper binary" recipe in the hostkit `scanner` docs and README, and the default lookup now finds `plugin-scanner.exe` on Windows (plugin-hostkit#8). The bridge's crate docs cover `plugin-renderer` and `find_renderer_bin` (plugin-render-bridge#3). The end-to-end example (C4) still needs to show both.
- [x] All: confirm each package's contents during review of each 0.2.0 PR (`cargo package --locked` for three crates; `cargo package --list` for the bridge, which can't package until hostkit is published). Making `main` the default branch on multisample-formats moved to "Left for after 0.2.0".
- [ ] End-to-end example (C4); moved to "Left for after 0.2.0".

### Follow-ups found along the way
- [x] plugin-render-bridge: depended on the plugin-hostkit `v0.1.0` tag; it now builds against hostkit 0.2.0 (plugin-render-bridge#9).
- [x] plugin-hostkit: a panic inside `terminate`'s dispatch no longer lets drop unload the library under the plugin; a separate `released` flag is set only when the dispatch finishes (plugin-hostkit#9).
- [ ] plugin-hostkit: dispatch waits, rather than failing, while the main run loop is in a non-default mode (modal or tracking loop).
- [x] multisample-formats: SFZ names can no longer add opcodes, headers or comments, and unsafe sample paths are rejected (multisample-formats#11); the 8 XML exporters and Tonverk TOML now write control characters validly (multisample-formats#12).
- [ ] multisample-formats: SFZ `group_label` can still hold `/*` or `#include`, which some players read as a block comment or directive; leading and trailing spaces in sample paths are not handled.
- [x] multisample-formats: SFZ backward and ping-pong loops use `loop_type=backward`/`alternate`; the old `loop_reverse` was not an SFZ value and ping-pong played forward (multisample-formats#11).
- [x] multisample-formats: tuning is rounded instead of truncated in six exporters, and Decent Sampler's `tuning` is now written in semitones; it was written in cents, so 25 cents played 25 semitones sharp (multisample-formats#10). The golden test now lists deliberate output fixes as replacements that must undo to the source bytes.
- [x] multisample-formats: ten exporters without round robin layered all takes; they now keep the first take per set (multisample-formats#15). TX16Wx, EXS24, NKI and the WAV bundle still pass a bare position (see "Left for after 0.2.0").
- [ ] multisamples: the app's note plan counts round robins from 0, while `Zone::round_robin` uses 0 for "not round robin". Line these up before wiring rendered takes into zones.

### Phase 3: API cleanup
- [x] B5 `#[non_exhaustive]` on every public enum (autosampler#10, multisample-formats#13, plugin-hostkit#10, plugin-render-bridge#7). Structs with all-public fields are left as they are; adding a field to one is still breaking.
- [x] B2 caret ranges instead of `=` pins for normal dependencies; lockfiles unchanged (autosampler#12, plugin-hostkit#12, multisample-formats#16). Dev-dependencies in autosampler and plugin-hostkit still use `=` pins, which don't affect users.
- [x] B9 VST Compatible logo removed from both repos and packages; hostkit's package is limited by an `include` list (plugin-hostkit#11, plugin-render-bridge#8).
- [x] B6 serde feature documented as "serde derives on `ExportFormat`"; the model always uses serde (multisample-formats#17).
- [x] B3/B4 SoundFont 2, Ableton, MPC, Bitwig, Kontakt, Korg and OP-XY marked experimental with `ExportFormat::is_experimental()`, and the five unregistered exporters documented as experimental; `extension()` now names the file actually written (multisample-formats#14).
- [x] C2 `_rrN` names parse (`naming::parse_rendered_filename`), `build_instrument_from_dir` reads round-robin takes, and exporters without round robin keep one take per set (multisample-formats#15). C1: `BitDepth` stays separate in each crate for 0.x.
- [x] Platforms: macOS and Linux supported, Windows not, stated in the README for autosampler#11 (its crate docs are the README) and in the README and crate docs for plugin-hostkit#11 and plugin-render-bridge#8.
- [x] B7 version 0.2.0, changelogs and install steps (autosampler#13, multisample-formats#17, plugin-hostkit#13, plugin-render-bridge#9); on 2026-12-20 install steps moved to Git tags, then to pinned commits (`rev`) when tag pushes were refused.
- [x] B1, first half: the bridge depends on `plugin-hostkit = { version = "0.2", git, rev }` at hostkit 0.2.0 (plugin-render-bridge#9).
- [x] B1, second half: the bridge depends on plugin-hostkit's 0.2.0 release commit `2373022` (plugin-render-bridge#12).

### 0.2.1 (2026-12-31)
- [x] plugin-hostkit: `.vstpreset` files are read by their chunk list. Before, the controller state, metadata and the list itself were returned as component state (plugin-hostkit#18).
- [x] multisample-formats: a re-export under the same name replaces the old audio, and a missing sample is an error for every format that copies samples (multisample-formats#22).
- [x] plugin-render-bridge: depends on plugin-hostkit 0.2.1 (plugin-render-bridge#14).
- [x] multisamples: the app moved from the `v0.1.0` tags to these commits (multisamples#55). It builds and its tests pass on Linux; no commercial plug-in or sampler was tried.

### Left for after 0.2.0
- [ ] multisample-formats: TX16Wx, EXS24, NKI and the WAV bundle pass a bare round-robin position instead of a set; export_single copies unreferenced take WAVs into the samples folder.
- [ ] multisample-formats: SFZ `group_label` can still hold `/*` or `#include`; leading and trailing spaces in sample paths are not handled.
- [ ] multisample-formats: make `main` the default branch again (it has diverged from `implement/multisample-formats-plan-72yq`).
- [ ] plugin-hostkit: dispatch waits while the main run loop is in a non-default mode.
- [ ] C3 document which silence trimming to use for rendered plugin audio; C4 end-to-end example (bridge → WAV dir → instrument → SFZ).
- [ ] multisamples: the app's 0-based round-robin count needs lining up with `Zone::round_robin` before it records several takes per note.
- [ ] CI: one job without `--locked`, to catch breakage from new dependency releases.

### Release steps
Since 2026-12-20 a release is a commit on the default branch whose
`Cargo.toml` has the new version. Each README gives the `rev` to pin and each
CHANGELOG names the commit. There are no 0.2.x Git tags or GitHub releases: this
environment can push branches but GitHub refuses its tag pushes and release
creation. The owner can add tags at any time, each named for the version its
commit is listed with below; nothing depends on them. The crates.io publish workflows were removed
(plugin-render-bridge#12 for the bridge).
`cargo package --locked` stays in CI for autosampler, multisample-formats and
plugin-hostkit, so those stay publishable if that changes (the bridge can't
package while it depends on Git).

| Crate | Version | Commit | Branch |
| --- | --- | --- | --- |
| plugin-hostkit | 0.2.1 | `7751034f42aa8b71310a91199f5a3c795b34d2b5` | `main` |
| autosampler | 0.2.0 | `107ddf155404911091723cc070884294d3aabd66` | `main` |
| multisample-formats | 0.2.1 | `51b6dad5b241ea144752fa0490653e393e2db972` | `implement/multisample-formats-plan-72yq` |
| plugin-render-bridge | 0.2.1 | `b54c246d0a42e31542cc0db95a40e6b3fffc12e1` | `main` |

The 0.2.0 commits of the crates now at 0.2.1 were hostkit
`2373022791629214c2a062cf551cebc46d65421b`, formats
`92dc4e2bf1111c78f923562f34b91461277e32de` and bridge
`f5e9109ea957820cda7f6f317ac71429b8e61a6c`.

Example: `autosampler = { git = "https://github.com/mattsp1290/autosampler", rev = "107ddf155404911091723cc070884294d3aabd66" }`.

## Decisions (2026-12-19)

1. **SF2 and descriptor-only exporters (B3, B4):** kept in 0.2.0, marked experimental; `extension()` describes the file actually written.
2. **Shared types (C1, C2):** no new crate. `_rrN` names parse beside the existing names; `BitDepth` stays per crate for 0.x.
3. **Version number:** the release is 0.2.0, so the `v0.1.0` Git tags keep their meaning. (2026-12-20: released as pinned commits, not on crates.io.)
4. **VST Compatible logo:** removed until Steinberg's logo terms are checked.
5. **Windows:** 0.x supports macOS and Linux only.

## Issue tracking

The handoff asks for bn issues in the hub projects. The bn CLI is not available in
the environment this roadmap was written from, so the checklist above is the issue
list for now. Each item maps to one issue per repo when bn is reachable.
