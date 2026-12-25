# Performance

chopkit time, memory and file size measured against sharp, and what the AVIF speed levels cost.

Measured on 2026-12-24 in Docker on an arm64 Mac, on one CPU, against sharp 0.35.5. The machine was busy, so single timings can be 40% off. These are numbers for the command line tool, resizing to 800 wide, except the AVIF row, which resizes to 1600 wide. "Process" includes startup, which for sharp is Node.js and loading it (about 60 ms here). "Warm" is a repeat call in a running process.

| Input, output | chopkit ms | sharp ms, process | sharp ms, warm | chopkit MB | sharp MB | chopkit bytes | sharp bytes |
|---|---|---|---|---|---|---|---|
| JPEG 4000x3000, JPEG | 66 | 103 | 51 | 4 | 72 | 37506 | 37262 |
| JPEG 12000x8000, JPEG | 296 | 269 | 215 | 4 | 91 | 28427 | 28116 |
| progressive JPEG 4000x3000, JPEG | 183 | 189 | 136 | 39 | 106 | 37506 | 37262 |
| PNG 4000x3000, PNG | 295 | 337 | 292 | 4 | 86 | 439090 | 1109796 |
| WebP 4000x3000, JPEG | 431 | 299 | 255 | 57 | 73 | 37075 | 36733 |
| GIF 1600x1200, GIF | 146 | 250 | 153 | 22 | 88 | 183122 | 197333 |
| JPEG 1600x1200, WebP | 58 | 117 | 64 | 7 | 72 | 12660 | 17620 |
| JPEG 4000x3000, AVIF, 1600 wide | 632 | 304 | 219 | 5 | 146 | 169634 | 164638 |

File sizes are only comparable at equal quality. Run `npm run harness -- harness/bench.ts` to see PSNR beside them and to measure your machine. The AVIF row compares chopkit at speed 2, its default, with sharp at effort 0, its fastest, both at 4:4:4. It was measured on 2026-12-25, as were the other AVIF numbers on this page.

The wasm module is 2.9 MB (1.0 MB gzipped).

## AVIF at equal quality

On the 24 Kodak images, at the same SSIMULACRA2 score, timing the encoder alone (`npm run harness:avif -- harness/kodak.ts`), both at 4:4:4:

| Score | Size, against effort 0 | Time, against effort 0 | Size, against effort 4 | Time, against effort 4 |
|---|---|---|---|---|
| 50 | -13% | 10x | +4% | 0.19x |
| 70 | -9% | 8.0x | +7% | 0.15x |
| 80 | -7% | 5.5x | +9% | 0.10x |

The efforts are sharp's. chopkit is at speed 2, the default.

## AVIF color resolution

4:4:4, the default, against 4:2:0 on the 12 even-numbered Kodak images, which were not used to choose the settings. Size is at the same SSIMULACRA2 score:

| Score | 50 | 70 | 80 | 85 |
|---|---|---|---|---|
| Size of 4:4:4 against 4:2:0 | +0.4% | -0.9% | -2.2% | -4.4% |

On the same photographs saved as 4:2:0 JPEG first, the differences are +0.2%, -1.7%, -1.5% and -2.0%. At 4:4:4 the encoder takes about twice as long: 174 to 230 ms per Kodak image against 90 to 103 ms.

Drawn pictures gain more. A chart with thin colored lines at quality 80 has a PSNR of 43.0 dB at 4:4:4 against 31.3 dB at 4:2:0, for 8% more bytes.

## Lossy WebP at equal quality

Measured the same way (`npm run harness:avif -- harness/kodak.ts webp`). The efforts are sharp's, and 4 is its default.

| Score | Size, against effort 0 | Time, against effort 0 | Size, against effort 4 | Time, against effort 4 |
|---|---|---|---|---|
| 50 | -17% | 3.3x | 0% | 0.84x |
| 70 | -15% | 3.2x | 0% | 0.83x |
| 80 | -11% | 2.7x | +3% | 0.86x |

## AVIF speed levels

On Kodak images not used to choose the settings, against speed 0, at SSIMULACRA2 scores 50, 70 and 80, at 4:4:4 on one thread (`npm run harness:avif -- harness/speed.ts held 5 n1 n2 n3`):

| Speed | Time | Size |
|---|---|---|
| 1 | 0.85x | +0.2%, -0.1%, -0.1% |
| 2 | 0.54x | +0.7%, +1.4%, +1.7% |
| 3 | 0.32x | +3.1%, +4.2%, +5.1% |

Drawn pictures can cost more. In a measurement at 4:2:0, one test pattern was 31% larger at speed 2. Four threads encode a 1600x1200 picture about 3 times faster for 1% to 2% more bytes.

## Where chopkit is weaker

- Animated WebP is often 1.1 to 2.2 times the size of sharp's.
- Animated GIF is about 1 dB behind sharp's at the same size. Still GIF is within 0.6 dB on photographs.
- Lossless WebP is within 1% of sharp's on the test pictures, but 34% larger on a 12 megapixel photograph with synthetic grain. At 4 megapixels it takes about 100 MB in wasm, against about 40 MB for GIF.
- AVIF takes 5 to 10 times as long as sharp at effort 0, for a file 7% to 13% smaller.
- AVIF of screenshots can be much larger than sharp's at the same quality, since chopkit does not use AV1's tools for screen content.
- WebP input is slower than in sharp: 431 ms against 299 ms.
- Large AVIF results are slow in wasm, which has one thread.
