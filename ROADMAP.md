# Sampling toolkit roadmap to 0.1 on crates.io

Status as of 2026-12-18. Covers five repositories:

| Repo | Kind | Lines of Rust (src) | Tests | Git tag |
| --- | --- | --- | --- | --- |
| [autosampler](https://github.com/mattsp1290/autosampler) | library | ~1.5k | 21 (1 ignored, needs hardware) | v0.1.0 |
| [multisample-formats](https://github.com/mattsp1290/multisample-formats) | library | ~4.1k | 74 + golden hashes | v0.1.0 |
| [plugin-hostkit](https://github.com/mattsp1290/plugin-hostkit) | library + `plugin-scanner` bin | ~10.7k | 63 (plugin-dependent ones skip without a fixture) | v0.1.0 |
| [plugin-render-bridge](https://github.com/mattsp1290/plugin-render-bridge) | library + `plugin-renderer` bin | ~2.6k | 84 (behind `testing` feature) | v0.1.0 |
| multisamples (private) | Tauri desktop app, the consumer | n/a | n/a | none |

None of the four crate names is taken on crates.io (checked 2026-12-18).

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
| B1 | plugin-render-bridge | Depends on `plugin-hostkit` by Git tag. | crates.io rejects Git dependencies. Needs `plugin-hostkit = "0.1"` once hostkit is published, so hostkit must go first. |
| B2 | autosampler, plugin-hostkit | Every dependency is pinned with `=` (for example `cpal = "=0.17.1"`). | Exact pins in a library force every downstream app onto those versions and cause resolver conflicts. Keep the lockfile for reproducibility; loosen `Cargo.toml` to caret ranges. |
| B3 | multisample-formats | `Sf2Exporter` writes a SoundFont with no audio. | A published "SoundFont 2" exporter that produces silent files is a bug report waiting to happen. Either embed samples or mark it experimental/remove it for 0.1. **Needs Matt's call.** |
| B4 | multisample-formats | Five exporters (EXS24, NN-XT, TAL, TX16Wx, 1010music) have no `ExportFormat` variant, so they cannot be registered. NKI and EXS24 write JSON descriptors, not native files. | The public API promises formats it cannot deliver. Adding variants is API-breaking, and cheap now, expensive after 0.1. **Needs Matt's call.** |
| B5 | all | Public enums (`ExportFormat`, `BitDepth`, error enums, `PluginKind`) are not `#[non_exhaustive]`. | Without it, every new format or error variant after 0.1 is a breaking change. |
| B6 | multisample-formats | `serde` feature is empty while `serde` is an unconditional dependency. | The feature flag does not do what its name says. Make serde optional or drop the feature. |
| B7 | autosampler, multisample-formats | READMEs say "crates.io publication is outside this plan" and tell users to depend on the Git tag. | Docs need to switch to `cargo add` once published. |

## Coherence across the crates

| # | Finding | Proposal |
| --- | --- | --- |
| C1 | `BitDepth` is defined three times: autosampler, plugin-render-bridge, and the app's ms-core. | Pick one owner. **Architecture choice for Matt:** a tiny shared crate, or let one crate re-export it. |
| C2 | Sample-file naming (`C4_v127.wav`) is implemented privately in autosampler's recorder and publicly in `multisample_formats::naming`. Formats' parser rejects `_rr1` round-robin names that its own writer produces. | One naming module, used by both writers, and a parser that accepts round-robin suffixes. |
| C3 | Silence trimming lives in autosampler; the bridge has its own tail-silence threshold. | Fine to keep separate for 0.1, but document which to use for rendered plugin audio. |
| C4 | No end-to-end example. | Add `examples/render_and_export.rs` (bridge → WAV dir → instrument → SFZ) once the dependency direction is settled. |

## Test coverage

| Repo | Covered well | Gaps |
| --- | --- | --- |
| autosampler | MIDI message encoding/validation, MIDI input decoding, config negotiation, capture contention, float WAV silence bounds, WAV round trip. | Silence detection is only tested on 32-bit float WAVs; 16- and 24-bit integer input paths are untested. Note-name boundaries (C-1, G9) only spot-checked. The record path has no fake device, so `HardwareRecorder` is only exercised on real hardware. |
| multisample-formats | Golden SHA-256 output for all 16 exporters, 20 validation tests, naming. | No test that any output loads in its target product (stated in README). No round-trip parse tests for text formats (SFZ, DSPreset XML). No macOS CI job. |
| plugin-hostkit | Discovery, scanner CLI and blacklist, presets, SDK ABI check, fixture instrument renders audible audio on Linux. | Editor, instance and COM modules have almost no unit tests (they need a live plugin). Fixture integration runs on Linux only, not macOS. CI uses `stable`, so the declared 1.93 MSRV is not checked. |
| plugin-render-bridge | Protocol, deadlines, kill/respawn, buffers, WAV, MIDI, render latency, mock processors. | Fixture integration runs on Linux only, not macOS. |

## macOS (Matt's M4)

autosampler, plugin-hostkit and plugin-render-bridge already run CI on `macos-latest`
(Apple silicon). Gaps: multisample-formats has no macOS job; neither integration
workflow (which builds the Steinberg SDK fixture instrument) runs on macOS; and
docs.rs builds on Linux, so macOS-only items such as the Cocoa editor path will not
appear in the published docs unless `[package.metadata.docs.rs]` adds a macOS target.

## Plan

Work goes in this order. Each line is one small PR unless noted. Matt reviews and
merges every PR; nothing is published or tagged by Claude.

### Phase 1: tests
- [ ] autosampler: silence detection on 16-bit and 24-bit integer WAVs.
- [ ] autosampler: note-name and preview-filename boundaries (C-1, G9, velocity 0/127).
- [ ] multisample-formats: add a macOS CI job.
- [ ] multisample-formats: round-trip parse tests for SFZ and Decent Sampler output.
- [ ] multisample-formats: round-trip `naming` writer → parser, including `_rrN` (documents C2).
- [ ] plugin-hostkit, multisample-formats: pin CI to 1.93 so MSRV is checked.
- [ ] plugin-hostkit, plugin-render-bridge: run the SDK fixture integration job on macOS.

### Phase 2: docs and examples
- [ ] plugin-render-bridge: crate-level docs from README (current top doc says "Audio buffer management, MIDI generation, and WAV writing").
- [ ] All: crates.io metadata (`keywords`, `categories`, `documentation`, `readme`, `include` for hostkit) and `[package.metadata.docs.rs]`.
- [ ] multisample-formats: `examples/` with build-from-dir → SFZ export.
- [ ] All: `cargo package --list` review, then `cargo publish --dry-run` in CI.
- [ ] End-to-end example (C4), after C1/C2 are decided.

### Phase 3: API cleanup (needs Matt's sign-off first)
- [ ] B2 loosen `=` pins.
- [ ] B5 `#[non_exhaustive]` on public enums.
- [ ] B6 optional serde.
- [ ] B3/B4 exporter decisions.
- [ ] C1/C2 shared types and naming.
- [ ] B1 switch render-bridge to the crates.io hostkit, then B7 README install steps.

### Release order (for Matt to run)
1. plugin-hostkit
2. plugin-render-bridge (after B1)
3. autosampler and multisample-formats (independent)

## Open questions for Matt

1. **SF2 and descriptor-only exporters (B3, B4):** fix, label experimental, or drop from 0.1?
2. **Shared types (C1, C2):** new tiny crate, or one of the four owns `BitDepth` and sample naming?
3. **Version number:** the Git tags are already `v0.1.0`. Publish these as 0.1.0 after the API changes, or tag 0.2.0 so the Git tag and crates.io version stay distinct?
4. **VST Compatible logo:** hostkit and render-bridge show Steinberg's logo in their READMEs, which crates.io will display. Worth confirming that use fits Steinberg's logo terms before publishing.

## Issue tracking

The handoff asks for bn issues in the hub projects. The bn CLI is not available in
the environment this roadmap was written from, so the checklist above is the issue
list for now. Each item maps to one issue per repo when bn is reachable.
