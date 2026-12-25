# Performance

chopkit time, memory and file size measured against sharp, and what the AVIF speed levels cost.

Measured on 2026-12-24 in Docker on an arm64 Mac, on one CPU, against sharp 0.35.5. The machine was busy, so single timings can be 40% off. These are numbers for the command line tool, resizing to 800 wide, except the AVIF row, which resizes to 1600 wide. "Process" includes startup, which for sharp is Node.js and loading it (about 60 ms here). "Warm" is a repeat call in a running process.

| Input, output | chopkit ms | sharp ms, process | sharp ms, warm | chopkit MB | sharp MB | chopkit bytes | sharp bytes |
|---|---|---|---|---|---|---|---|
| JPEG 4000x3000, JPEG | 66 | 103 | 51 | 4 | 72 | 37506 | 37262 |
| JPEG 12000x8000, JPEG | 296 | 269 | 215 | 4 | 91 | 28427 | 28116 |
| progressive JPEG 4000x3000, JPEG | 225 | 172 | 120 | 53 | 106 | 37089 | 37262 |
| PNG 4000x3000, PNG | 295 | 337 | 292 | 4 | 86 | 439090 | 1109796 |
| WebP 4000x3000, JPEG | 431 | 299 | 255 | 57 | 73 | 37075 | 36733 |
| GIF 1600x1200, GIF | 93 | 195 | 139 | 6 | 88 | 214209 | 197333 |
| JPEG 1600x1200, WebP | 58 | 117 | 64 | 7 | 72 | 12660 | 17620 |
| JPEG 4000x3000, AVIF, 1600 wide | 1218 | 248 | 182 | 4 | 123 | 151589 | 157117 |

File sizes are only comparable at equal quality. Run `npm run harness -- harness/bench.ts` to see PSNR beside them and to measure your machine. The AVIF row compares chopkit at speed 0, its slowest, with sharp at effort 0, its fastest.

The wasm module is 2.9 MB (1.0 MB gzipped).

## AVIF at equal quality

On the 24 Kodak images, at the same SSIMULACRA2 score, timing the encoder alone (`npm run harness:avif -- harness/kodak.ts`):

| Score | Size, against effort 0 | Time, against effort 0 | Size, against effort 4 | Time, against effort 4 |
|---|---|---|---|---|
| 50 | -15% | 11.1x | +1% | 0.21x |
| 70 | -10% | 10.2x | +5% | 0.19x |
| 80 | -9% | 9.8x | +6% | 0.19x |

The efforts are sharp's. chopkit is at speed 0.

## AVIF speed levels

On Kodak images not used to choose the settings, against speed 0, at SSIMULACRA2 scores 50, 70 and 80, on one thread (`harness/speed.ts`):

| Speed | Time | Size |
|---|---|---|
| 1 | 0.82x | +0.6%, +0.7%, +1.8% |
| 2 | 0.37x | +1.5%, +2.2%, +3.3% |
| 3 | 0.18x | +4.5%, +7.4%, +8.6% |

Drawn pictures can cost more. One test pattern is 31% larger at speed 2. Four threads encode a 1600x1200 picture about 3 times faster for 1% to 2% more bytes.

## Where chopkit is weaker

- Animated WebP is often 1.1 to 2.2 times the size of sharp's.
- The GIF quantizer is weaker than sharp's, by 1 to 4 dB on photographs.
- Lossless WebP is 4% to 9% larger than sharp's on photographs, and 35% larger on a screenshot.
- AVIF at speed 0 takes about 10 times as long as sharp at effort 0, for a file 9% to 15% smaller.
- Progressive JPEG and WebP input are slower than in sharp: 225 ms against 172 ms, and 431 ms against 299 ms.
- Progressive JPEG loses some detail when downscaled: PSNR 33.7 against sharp's 35.1.
- Large AVIF results are slow in wasm, which has one thread.
