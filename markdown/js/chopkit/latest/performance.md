# Performance

chopkit time, memory and file size measured against sharp, and what the AVIF speed levels cost.

Measured on 2026-12-23 in Docker on an arm64 Mac, on one CPU. These are numbers for the command line tool, resizing to 800 wide, except the AVIF row, which resizes to 1600 wide. "Process" includes startup, which for sharp is Node.js and loading it (70 ms here). "Warm" is a repeat call in a running process.

| Input, output | chopkit ms | sharp ms, process | sharp ms, warm | chopkit MB | sharp MB | chopkit bytes | sharp bytes |
|---|---|---|---|---|---|---|---|
| JPEG 4000x3000, JPEG | 76 | 152 | 53 | 4 | 77 | 37506 | 37262 |
| JPEG 12000x8000, JPEG | 295 | 286 | 234 | 4 | 96 | 28427 | 28116 |
| progressive JPEG 4000x3000, JPEG | 249 | 212 | 131 | 53 | 110 | 37089 | 37262 |
| PNG 4000x3000, PNG | 312 | 370 | 294 | 4 | 89 | 439090 | 1109796 |
| WebP 4000x3000, JPEG | 452 | 318 | 262 | 57 | 79 | 37075 | 36733 |
| GIF 1600x1200, GIF | 105 | 219 | 142 | 6 | 93 | 214209 | 197333 |
| JPEG 4000x3000, AVIF, 1600 wide | 1211 | 273 | 201 | 4 | 128 | 151589 | 157117 |

File sizes are only comparable at equal quality. Run `npm run harness -- harness/bench.ts` to see PSNR beside them and to measure your machine. The AVIF row compares chopkit at speed 0, its slowest, with sharp at effort 0, its fastest. The speed levels below are much faster.

The wasm module is 2.9 MB (1.0 MB gzipped).

## AVIF speed levels

On Kodak images not used to choose the settings, against speed 0, at SSIMULACRA2 scores 50, 70 and 80, on one thread (`harness/speed.ts`):

| Speed | Time | Size |
|---|---|---|
| 1 | 0.71x | -0.3%, -0.1%, +1.0% |
| 2 | 0.36x | -0.1%, +0.9%, +2.5% |
| 3 | 0.20x | +2.1%, +3.8%, +6.6% |

Drawn pictures can cost more. One test pattern is 31% larger at speed 2. Four threads encode a 1600x1200 picture about 3 times faster for 1% to 2% more bytes.

## Where chopkit is weaker

- Animated WebP is often 1.1 to 2.2 times the size of sharp's.
- The GIF quantizer is weaker than sharp's, by 1 to 3 dB on photographs.
- AVIF at speed 0 takes about 6 times as long as sharp at effort 0, for a similar size.
- Progressive JPEG and WebP input are slower than in sharp: 249 ms against 212 ms, and 452 ms against 318 ms.
- Large AVIF results are slow in wasm, which has one thread.
