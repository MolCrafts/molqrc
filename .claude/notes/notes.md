# Notes

Evolving decisions captured by `/mol:note`.

## Conformance to upstream is the correctness argument (2026-11-16)

Supersedes the 2026-08-06 "byte-identical vendored file" decision. The user
asked for a refactor of molqrc in Rust that passes every corner case of Nayuki's
QR-Code-generator.
- **Engine:** now a modular rewrite in `src/`.
- **Correctness:** defined by agreement with `qrcodegen` itself, pulled in as a
  git dev-dependency pinned to upstream `bcfe1b0`. Do not use crates.io 1.8.0:
  it predates several upstream changes.
- **What `tests/conformance.rs` compares:** version, level, mask and every module
  on success; error variant, numbers and message on failure.
- **Cases:**
  - every capacity boundary (version × level × mode);
  - character-count field limits at 9/10 and 26/27;
  - every mask through `encode_codewords`;
  - sparse payloads where the N4 balance rule decides the mask (random dense
    payloads almost never reach it; found when an N4 mutant survived);
  - ECI widths;
  - mode detection;
  - mixed segments;
  - the trial distribution of Nayuki's removed `qrcodegen-batch-test.py`.
- **Panics:** `tests/panics.rs` checks panic-for-panic parity.
- **Mutation check:** 51 injected single-line bugs, each killed by the suite.

The fidelity script, `upstream.expected.diff`, `fmt.sh` and the Clippy allow-list
are gone. `cargo fmt --all` and full Clippy apply to the whole crate.

## Licence declaration (2026-12-08)

The project is licensed **BSD-3-Clause**; the text is `LICENSE`.

- The eleven engine files in `src/` derived from Project Nayuki's `qrcodegen`
  (every file there except `tests.rs`) carry its MIT notice: each header names
  `LICENSE-MIT`, which reproduces the notice.
- Both `Cargo.toml` manifests and `molqrc_web/pkg/package.json` declare
  `license = "BSD-3-Clause"`. `wasm/` and `molqrc_web/pkg/` hold copies of
  `LICENSE` and `LICENSE-MIT`, since the compiled `.wasm` links the engine.
- `LICENSE-BSD-3-CLAUSE` is gone; its text is in `LICENSE`.

This replaces the 2026-08-07 decision to license file by file as
`MIT AND BSD-3-Clause`, which the 0.2.0 entry of `CHANGELOG.md` records.

## Two independent verification layers (2026-08-06)

1. `tests/conformance.rs` — output equals the reference implementation.
2. `verify-wasm-parity.sh` — the compiled wasm encodes identically to native
   (32 text×ECL cases × 3 APIs), catching wasm-bindgen/wasm-opt regressions that
   native tests cannot see.
