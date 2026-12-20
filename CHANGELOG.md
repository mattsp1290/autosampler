# Changelog

## 0.2.0 (2026-12-20)

Released as commit `107ddf1` on `main`. There is no Git tag or crates.io
release; pin the commit with `rev` (see the README).

### Breaking

- Public enums (`BitDepth`, `MidiInputEvent` and the error enums) are
  `#[non_exhaustive]`: matches outside the crate need a `_` arm (#10).

### Changed

- Dependencies use caret version requirements instead of exact `=` pins (#12).

### Documentation

- crates.io metadata and docs.rs settings (#4).
- The 0.x releases support macOS and Linux (#11).

### Tests

- Silence detection is tested on 16-, 24- and 32-bit integer WAVs (#2).

## 0.1.0

Git tag `v0.1.0` only; not published to crates.io.
