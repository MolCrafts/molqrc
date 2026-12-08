# molqrc

[![CI](https://img.shields.io/github/actions/workflow/status/MolCrafts/molqrc/test.yml?label=CI)](https://github.com/MolCrafts/molqrc/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)

molqrc is a QR Code generator library. It encodes text or binary data as a QR
Code symbol (ISO/IEC 18004, Model 2), in versions 1 to 40 and at all four
error-correction levels, and returns the module grid of the symbol; drawing
the grid is left to the caller. molqrc is written in Rust, has no runtime
dependencies and forbids unsafe code. It is used as a Rust crate, or from
JavaScript through the WebAssembly bindings of the `molqrc-wasm` crate, which
add SVG and text renderers. The engine is derived from Project Nayuki's
[qrcodegen](https://www.nayuki.io/page/qr-code-generator-library).

A QR Code encoder has many places where a mistake still produces a symbol that
looks valid: the capacity limit of each version, the width of the
character-count fields, the interleaving of Reed–Solomon blocks, the choice of
mask. molqrc is built so that its correctness is a checked property and not a
matter of inspection. Correctness is defined as agreement with a reference
implementation, qrcodegen: for every input both libraries must return the same
version, error-correction level, mask and modules, or fail with the same
error, and the test suite compares them over every version, level, mode
boundary and mask. The engine is a rewrite of the reference organized by
concern, one module each for segments, capacity tables, Reed–Solomon coding,
module placement and mask scoring, and the compiled WebAssembly build is
compared module for module with native output.

molqrc has not reached 1.0, and breaking changes may be made in a minor
release.

## Building molqrc

Version 0.2.0 is not published on crates.io or npm; molqrc is used from the
repository. In a Cargo project it is declared as a Git dependency:

```toml
[dependencies]
molqrc = { git = "https://github.com/MolCrafts/molqrc" }
```

`master` is the release branch and `dev` the development branch; `branch`,
`tag` or `rev` selects one.

Building from a checkout requires the stable Rust toolchain, which
`rust-toolchain.toml` selects together with the `wasm32-unknown-unknown`
target. The tests fetch qrcodegen from its Git repository at a pinned commit.

```bash
git clone https://github.com/MolCrafts/molqrc.git
cd molqrc
cargo build
cargo test --workspace
```

The WebAssembly bindings are built with `wasm-pack`, and the parity check
additionally needs Node.js:

```bash
wasm-pack build wasm --release --target bundler --scope molcrafts --out-name molqrc
wasm-pack build wasm --release --target web --out-dir ../molqrc_web/pkg --out-name molqrc
./scripts/verify-wasm-parity.sh
```

The first command writes the npm package `@molcrafts/molqrc-wasm` to
`wasm/pkg`; the second writes the ES module that the web application loads.

## Example

A symbol is produced by one call and read one module at a time. The first
passage encodes a text with automatic choice of version and mask and prints
the grid; the second fixes the version and the mask and builds the symbol from
explicit segments:

```rust
use molqrc::{Mask, QrCode, QrCodeEcc, QrSegment, Version};

let qr = QrCode::encode_text("Hello, world!", QrCodeEcc::Medium).unwrap();
for y in 0..qr.size() {
    let row: String = (0..qr.size())
        .map(|x| if qr.get_module(x, y) { '#' } else { ' ' })
        .collect();
    println!("{row}");
}

let segs = QrSegment::make_segments("3141592653589793238462643383");
let qr = QrCode::encode_segments_advanced(
    &segs,
    QrCodeEcc::High,
    Version::new(5),
    Version::new(5),
    Some(Mask::new(2)),
    false,
)
.unwrap();
assert_eq!((qr.version(), qr.mask()), (Version::new(5), Mask::new(2)));
```

In JavaScript the bindings take the error-correction level as an ordinal from
0 (Low) to 3 (High). `qr_encode` returns the grid with the chosen version and
mask, and `qr_svg` returns a complete SVG document:

```js
import init, { qr_encode, qr_svg } from "./pkg/molqrc.js";

await init();

// text, level, minimum version, mask (-1 selects the mask automatically)
const res = qr_encode("Hello, world!", 1, 1, -1);
res.side;     // side length in modules
res.version;  // 1 to 40
res.mask;     // 0 to 7
res.modules;  // Uint8Array, row-major, 1 = dark

// text, level, pixels per module
const svg = qr_svg("Hello, world!", 1, 8);
```

The Rust passages are the examples of the crate documentation, and the import
is the one used by [`molqrc_web/index.html`](molqrc_web/index.html).

## Capabilities

- Encoding
  - Versions: 1 to 40, with the smallest version in a given range chosen
    automatically
  - Error correction: levels Low, Medium, Quartile and High, Reed–Solomon
    coding with block interleaving, optional raising of the level when the
    chosen version still holds the data
  - Masks: all eight patterns, forced or selected by the lowest penalty score
  - Input: Unicode text (`encode_text`), binary data (`encode_binary`),
    segment lists (`encode_segments`, `encode_segments_advanced`) and data
    codewords (`encode_codewords`)
- Segments
  - Modes: numeric, alphanumeric and byte, detected from the text by
    `QrSegment::make_segments`
  - Extended Channel Interpretation designators
  - Mixed-mode symbols from explicit segments
  - Raw segments of any mode through `QrSegment::new`; there is no Kanji
    encoder, and CJK text is encoded as UTF-8 in byte mode
- Output
  - Module grid: `QrCode::size` and `QrCode::get_module`
  - Errors: `DataTooLong`, with the bits needed and the bits available
- WebAssembly bindings
  - Grid with metadata: `qr_encode`
  - Grid only: `qr_modules`, `qr_side`
  - Renderers: `qr_svg` (one path element, four-module quiet zone) and
    `qr_ascii`
- Web application
  - [`molqrc_web/index.html`](molqrc_web/index.html): a static page that
    encodes in the browser, with colour themes, an optional title and
    subtitle, controls for error-correction level, minimum version and mask,
    and PNG and SVG download

## Conformance

The reference is qrcodegen at upstream commit
[`bcfe1b0`](https://github.com/nayuki/QR-Code-generator/tree/bcfe1b018cec5f1f91b5705eca5bb4cdd34e9f8d),
a development dependency of the crate. `cargo test` runs every case below
through both libraries and requires the same version, level, mask and modules,
or the same error with the same numbers.

- [`tests/conformance.rs`](tests/conformance.rs)
  - Capacity: for every version, level and mode, the longest payload that fits
    and one character more; the absolute limits of 7089 digits, 4296
    alphanumeric characters and 2953 bytes
  - Character-count fields: the limits of each field width, across the steps
    at versions 9/10 and 26/27, including Kanji and ECI segments built with
    `QrSegment::new`
  - Every version, level and mask through `encode_codewords`
  - Automatic masking of payloads for which the dark/light balance rule
    decides the mask
  - ECI designators at each change of width
  - Segment factories and mode detection, and mixed segment lists
  - The trial distribution of the batch tester that qrcodegen formerly shipped
- [`tests/panics.rs`](tests/panics.rs): invalid arguments panic where the
  reference panics, and nowhere else
- `src/tests.rs`: known-answer tests of the internal stages
- [`scripts/verify-wasm-parity.sh`](scripts/verify-wasm-parity.sh): the
  compiled WebAssembly build encodes a set of texts at all four levels
  identically to the native library

## Documentation

- The API reference is generated from the source with `cargo doc --open`.
- [CHANGELOG.md](CHANGELOG.md) records the changes of each version.
- The web application is served from a checkout with
  `python3 -m http.server -d molqrc_web 8000`; it does not load from a
  `file://` address.
- [Issue tracker](https://github.com/MolCrafts/molqrc/issues) for bug reports
  and feature requests.

## Directory organization

- [`src`](src): The engine, one module per stage: `segment.rs` and `bits.rs`
  (segments and bit packing), `capacity.rs` (version geometry and codeword
  tables), `reed_solomon.rs` (error correction and interleaving), `canvas.rs`
  (function patterns, codeword placement, masks), `penalty.rs` (mask scoring),
  `qrcode.rs` (the encoding pipeline)
- [`tests`](tests): Conformance and panic tests against qrcodegen
- [`wasm`](wasm): The crate `molqrc-wasm`, WebAssembly bindings and renderers
- [`molqrc_web`](molqrc_web): The web application and a committed WebAssembly
  build of the bindings
- [`examples`](examples): The program that writes native output for the
  WebAssembly parity check
- [`scripts`](scripts): The WebAssembly parity check

## Contributing

Changes are submitted as pull requests against the `dev` branch; `master` is
the release branch. The output of the engine must remain identical to that of
qrcodegen: a change in behaviour is a conformance failure, not a test to be
updated.

## License

molqrc is distributed under the [BSD 3-Clause License](LICENSE); the QR Code
engine derives from Project Nayuki's qrcodegen and retains its MIT notice in
[LICENSE-MIT](LICENSE-MIT).
