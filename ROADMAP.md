# Sampling toolkit roadmap to 0.1 on crates.io

Status as of 2026-12-19 (plan checklist updated as PRs merge). Covers five repositories:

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
with publication audits, CI on GitHub Actions and Git tags. The app already
depends on the four tags, so it is the real-world integration test.

What does not exist yet: anything that joins the pieces outside the private app.
No example goes WAVs → instrument → export, and the crates each carry their own
copy of some shared ideas (see "Coherence" below).

## Blockers to publishing 0.1

These stop `cargo publish` or would make a 0.1 we regret.

| # | Repo | Blocker | Why it matters |
| --- | --- | --- | --- |
| B1 | plugin-render-bridge | Depends on `plugin-hostkit` by Git tag. | crates.io rejects Git dependencies. Needs `plugin-hostkit = "0.1"` once hostkit is published, so hostkit must go first. The bridge also re-exports hostkit (`pub use plugin_hostkit;` in `src/lib.rs`), so every breaking hostkit release forces a breaking bridge release. |
| B2 | autosampler, plugin-hostkit, multisample-formats | autosampler and hostkit pin all normal dependencies with `=` (for example `cpal = "=0.17.1"`, `libc = "=0.2.183"`). multisample-formats pins `flate2 = "=1.1.9"` to the version in the source lockfile at extraction. | Exact pins in a library force every downstream app onto those versions and cause resolver conflicts (hostkit's `libc` pin is the most likely to collide). Keep the lockfile for reproducibility; loosen `Cargo.toml` to caret ranges. For flate2, the golden test already compares decompressed Ableton content, so the pin can be dropped. |
| B3 | multisample-formats | `Sf2Exporter` writes a SoundFont with no audio. | A published "SoundFont 2" exporter that produces silent files is a bug report waiting to happen. Either embed samples or mark it experimental/remove it for 0.1. **Needs Matt's call.** |
| B4 | multisample-formats | Five exporters (EXS24, NN-XT, TAL, TX16Wx, 1010music) are structs with inherent `export_*` methods, no `FormatExporter` impl and no `ExportFormat` variant, so they cannot be registered. Several exporters write something other than the target product's native file: NKI (`.nicnt`), Korg, OP-XY and the unregistered EXS24 write JSON descriptors; Bitwig writes a loose `multisample.xml`, not a `.multisample` ZIP. `ExportFormat::extension()` also disagrees with the files written: Kontakt `nki` vs `.nicnt`, Ableton `adv` vs `.adg`, Tonverk `tonverk` vs `.elmulti`. | The public API promises formats it cannot deliver. Adding variants and trait impls is API-breaking, and cheap now, expensive after 0.1. **Needs Matt's call** on each exporter (fix, label experimental, or drop) and on what `extension()` should mean. |
| B5 | all | Public enums (`ExportFormat`, `BitDepth`, error enums, `PluginKind`) are not `#[non_exhaustive]`. | Without it, every new format or error variant after 0.1 is a breaking change. |
| B6 | multisample-formats | The `serde` feature only gates the derive on `ExportFormat` (`src/format.rs`). The instrument model derives serde unconditionally, and the JSON exporters need serde and serde_json. | Users will expect the feature to make serde optional. Either gate the model derives too (bigger change, since the JSON exporters still need serde), or document the feature as "serde for `ExportFormat`". |
| B7 | autosampler, multisample-formats | READMEs (and the packaged `docs/publication-audit.md`) say crates.io publication is out of scope and tell users to depend on the Git tag. | Docs need to switch to `cargo add` once published. |
| B8 | plugin-hostkit, plugin-render-bridge | `BridgeRenderer` and the hostkit scanner look for the `plugin-renderer` and `plugin-scanner` helper binaries beside the running executable. Cargo does not build a library dependency's binary targets. | The READMEs explain the wrapper `main`, but a crates.io user will hit this first. The docs and the end-to-end example (C4) need a clear "ship the helper" recipe. |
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
| autosampler | MIDI message encoding/validation, MIDI input decoding, config negotiation, capture contention, float WAV silence bounds, WAV round trip. | Silence detection is only tested on 32-bit float WAVs; 16- and 24-bit integer input paths are untested. Note-name boundaries (C-1, G9) only spot-checked. The record path has no fake device, so `HardwareRecorder` is only exercised on real hardware. |
| multisample-formats | Golden SHA-256 output for all 16 exporters, 20 validation tests, naming. | No test that any output loads in its target product (stated in README). No round-trip parse tests for text formats (SFZ, DSPreset XML). No macOS CI job. |
| plugin-hostkit | Discovery, scanner CLI and blacklist, presets, SDK ABI check, fixture instrument renders audible audio on Linux. | Editor, instance and COM modules have few unit tests (5, 2 and 9; most behaviour needs a live plugin). Fixture integration runs on Linux only, not macOS. CI uses `stable`, so the declared 1.93 MSRV is not checked, and CI has no `cargo doc` step. |
| plugin-render-bridge | Protocol, deadlines, kill/respawn, buffers, WAV, MIDI, render latency, mock processors. | Fixture integration runs on Linux only, not macOS. |

## macOS (Matt's M4)

autosampler, plugin-hostkit and plugin-render-bridge already run CI on `macos-latest`
(Apple silicon). Gaps: multisample-formats has no macOS job; neither integration
workflow (which builds the Steinberg SDK fixture instrument) runs on macOS; and
docs.rs builds on Linux, so macOS-only items such as the Cocoa editor path will not
appear in the published docs unless `[package.metadata.docs.rs]` adds a macOS target.

## Plan

Work goes in this order. Each line is one small PR unless noted. Since 2026-12-19
each PR is reviewed by a Claude (Fable) reviewer and merged once it approves.
Publishing to crates.io, tagging releases, and the product decisions marked
"Matt's call" stay with Matt.

### Phase 1: tests
- [x] autosampler: silence detection on 16-, 24- and 32-bit integer WAVs (autosampler#2).
- [x] autosampler: note-name boundaries (C-1, G9): already covered by `note_names_spot_check`.
- [x] multisample-formats: add a macOS CI job (multisample-formats#2).
- [ ] All: `cargo publish --dry-run` (or `cargo package`) in CI, so packaging problems show up on every PR.
- [ ] multisample-formats: round-trip parse tests for SFZ and Decent Sampler output.
- [x] plugin-hostkit, multisample-formats: pin CI to 1.93 so MSRV is checked (multisample-formats#2, plugin-hostkit#1).
- [x] plugin-hostkit, plugin-render-bridge: run the SDK fixture integration job on macOS (plugin-hostkit#2, plugin-render-bridge#1). This found that hostkit's fixture test could not pass on macOS: `VstInstance::terminate` dispatches to the main thread there, so the test now runs with `harness = false`.
- [x] plugin-render-bridge: detect a plugin that crashes or hangs during shutdown, with `BridgeRenderer::shutdown` returning the child's exit status (plugin-render-bridge#2).

### Phase 2: docs and examples
- [ ] plugin-render-bridge: crate-level docs from README (current top doc says "Audio buffer management, MIDI generation, and WAV writing").
- [ ] All: crates.io metadata (`keywords`, `categories`, `documentation`, `readme`, `include` for hostkit) and `[package.metadata.docs.rs]`.
- [ ] multisample-formats: `examples/` with build-from-dir → SFZ export.
- [x] plugin-hostkit: add a `cargo doc` step with `-D warnings` (plugin-hostkit#1). multisample-formats already had one.
- [ ] plugin-hostkit: document that on macOS the whole `VstInstance` lifecycle, including `terminate` and drop, must run on the main thread or with a serviced main run loop.
- [ ] All: move CI to `actions/checkout@v5` (Node 20 deprecation warning).
- [ ] B8: "ship the helper binary" recipe in hostkit and bridge docs.
- [ ] All: confirm each published tree matches the intended Git ref; make `main` the default branch on multisample-formats.
- [ ] End-to-end example (C4), after C1/C2 are decided.

### Phase 3: API cleanup (Matt decides the open questions first)
- [ ] B5 `#[non_exhaustive]` on public enums (cheap; do first).
- [ ] B2 loosen `=` pins.
- [ ] B9 logo packaging.
- [ ] B6 serde feature: gate the model derives or document the feature.
- [ ] B3/B4 exporter decisions.
- [ ] C1/C2 shared types and naming, including whether `_rrN` names should parse.
- [ ] B1 switch render-bridge to the crates.io hostkit, then B7 README install steps.

### Release order (for Matt to run)
1. plugin-hostkit
2. plugin-render-bridge (after B1)
3. autosampler and multisample-formats (independent)

## Open questions for Matt

1. **SF2 and descriptor-only exporters (B3, B4):** fix, label experimental, or drop from 0.1? And should `ExportFormat::extension()` describe the target product's file or the file actually written?
2. **Shared types (C1, C2):** new tiny crate, or one of the four owns `BitDepth` and sample naming? Should `_rrN` names start parsing, reversing the extraction-time decision?
3. **Version number:** the Git tags are already `v0.1.0`. Publish these as 0.1.0 after the API changes, or tag 0.2.0 so the Git tag and crates.io version stay distinct?
4. **VST Compatible logo:** hostkit and render-bridge show Steinberg's logo in their READMEs, which crates.io will display, and package the image file although it is not MIT-licensed (B9). Worth confirming that use fits Steinberg's logo terms before publishing.
5. **Windows:** hostkit says Windows is "not validated" and no CI covers it. Declare 0.1 as macOS and Linux only, or add a Windows check?

## Issue tracking

The handoff asks for bn issues in the hub projects. The bn CLI is not available in
the environment this roadmap was written from, so the checklist above is the issue
list for now. Each item maps to one issue per repo when bn is reachable.
