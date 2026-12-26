# Development

Build, test and change chopkit, its command line tool, AVIF encoder and third party code.

Rust builds and runs in Docker with pinned versions. You need Docker and Node.js 22.18 or later. Run the commands below in `packages/js/chopkit`.

```sh
npm run build:rust
```

This writes the wasm module `dist/chopkit_wasm.wasm` and the Node.js add-on `dist/chopkit.node`, and builds the command line tool into `.cache/cargo/target/release/chopkit` at the root of the repository. The add-on and the tool are built for Linux.

```sh
docker compose run --rm chopkit-harness ../../../.cache/cargo/target/release/chopkit photo.jpg cli.avif 400 avif 60 2
```

The arguments are input, output (`-` for stdin or stdout), width (0 keeps it), format, quality and optionally the AVIF speed. Put `photo.jpg` in the package directory.

## Layout

`crates/core` holds the pixels and the job, one crate each codec, and `crates/node`, `crates/wasm` and `crates/cli` are bindings. `src/` is the JavaScript API and `worker/` the Worker.

The crates belong to the Cargo workspace at the root of the repository. Run Cargo through `npm run cargo`, which first writes the patched `rav1d` into `.cache/cargo/rav1d`. On a fresh clone, run `node scripts/rav1d.ts` once before a bare `cargo` or rust-analyzer.

## Platform packages

```sh
npm run build:platform -- linux-x64-gnu
```

This writes `.cache/chopkit/npm/linux-x64-gnu/` at the root, the package `@wpelevator/chopkit-linux-x64-gnu`. Targets are `linux-x64-gnu`, `linux-arm64-gnu`, `linux-x64-musl`, `linux-arm64-musl`, `darwin-x64` and `darwin-arm64`. Linux builds in Docker. macOS needs a Mac with rustup. The `chopkit` workflow builds and tests all six and publishes nothing.

## Tests

| Command | Checks |
|---|---|
| `npm run cargo -- test --release` | Rust unit tests of every crate |
| `npm run cargo -- clippy --release --all-targets --workspace --exclude chopkit-wasm` | Lints |
| `npm run test:linux` | The JavaScript API on both backends, after `npm run build:rust` |
| `npm test` | The same on this machine. Skipped unless both backends are built |

On macOS, `npm test` fails after `npm run build:rust` with `ERR_DLOPEN_FAILED`, since `dist/chopkit.node` is a Linux build. Use `npm run test:linux`.

The harnesses compare chopkit with sharp, offline and on one CPU. `npm run harness` builds the wasm module and the command line tool first:

```sh
npm run harness -- harness/png.ts
```

| Script | Checks |
|---|---|
| `harness/png.ts`, `harness/decode.ts`, `harness/encode.ts` | Decoders and encoders against sharp. `encode.ts` needs the Kodak images |
| `harness/fuzz.ts` | Truncated and bit-flipped files do not crash |
| `harness/wasm.ts`, `harness/worker.ts`, `harness/formats.ts` | wasm and the Worker against the native tool |
| `harness/bench.ts` | Time, memory, bytes and PSNR against sharp |
| `harness/kodak.ts`, `harness/speed.ts` | AVIF (and, for `kodak.ts`, lossy WebP) size at equal SSIMULACRA2 score. Needs the Kodak images |

Put the 24 [Kodak images](https://r0k.us/graphics/kodak/) in `.cache/kodak/` at the root as `kodim01.png` to `kodim24.png`. The AVIF decoder and encoder have harnesses of their own, in `crates/avif-decode/harness/`:

```sh
npm run harness:avif -- crates/avif-decode/harness/decode.cjs
```

CI runs `harness/fuzz.ts` and `harness/worker.ts`, which fail on a crash, a timeout, or a Worker answer that differs from the native tool.

Coverage-guided fuzzing uses libFuzzer with AddressSanitizer, in Docker. `render` takes any bytes as an input image, `heic` as a HEIC file or HEVC stream. The corpus and any crashes are under `.cache/chopkit/fuzz` at the root:

```bash
npm run fuzz -- render 600
```

It is not part of CI. Run it after you change a decoder or parser.

After you change `harness/Dockerfile`, run `docker compose --profile chopkit build chopkit-harness`.

## AVIF encoder

`crates/avif` is a still picture AV1 encoder that depends on no other encoder. It writes 8-bit 4:4:4 or 4:2:0 AVIF (AV1 high or main profile), BT.601 full range, intra only, with blocks of 4x4 to 32x32. Speed levels 1 to 3 ask small networks which options to skip, with weights in `crates/avif/models/flickr.bin`, trained on photos by Kaspars Dambis (CC BY 2.0). `crates/train` trains new weights from a folder of pictures. Never train on the Kodak images, which are the test set. The bundled weights were trained on 4:2:0 and are used for 4:4:4 too.

## Third party code

`crates/avif/src/tables/` holds tables from rav1e (BSD 2-Clause, `crates/avif/LICENSE.rav1e`) and, for the quantization matrices, dav1d (BSD 2-Clause, notice in `qm.rs`). Techniques from libaom and SVT-AV1 were written again. No LGPL code is included. `THIRD_PARTY_NOTICES.md` lists what the builds contain: run `npm run notices` after you change a dependency or copy code or tables, and CI checks that it is current. Some behaviour, such as the rounding of GIF delays, matches libvips so that output compares with sharp. `flate2`, `zlib-rs`, `crc32fast`, `weezl`, `image-webp`, `jpeg-decoder` and `libm` do compression, decompression, checksums and part of the decoding. AVIF is decoded with `rav1d` (BSD 2-Clause). `patches/rav1d-1.1.0.patch` holds the changes to it, and `scripts/rav1d.ts` applies them to the published crate. `moxcms` applies color profiles. `crates/vp8` follows libwebp in places, with its notice in `LICENSE.libwebp`.
