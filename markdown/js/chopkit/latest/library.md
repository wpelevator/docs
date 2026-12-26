# Library reference

Functions, job keys, defaults and errors of the chopkit JavaScript API.

`@wpelevator/chopkit` runs a native add-on and `@wpelevator/chopkit/wasm` a wasm module. Both export the same functions and take the same job.

```js
import { inspect, plan, render, renderAll, thumbnail, ChopkitError } from '@wpelevator/chopkit';
```

| Function | Returns |
|---|---|
| `inspect( input, { maxPixels } )` | Header facts, without decoding pixels: `format`, `width`, `height`, `orientation`, `frames`, `alpha`, `cmyk`, `exif`, `xmp`, `iptc`, `icc` |
| `plan( input, job )` | What the job would do, without decoding. See [Plan a job](#plan-a-job) |
| `render( input, job )` | `{ data, width, height }` |
| `renderAll( input, job )` | One `{ data, width, height }` for each of the job's `outputs` |
| `thumbnail( input, job, side )` | The result of the job as sRGB RGBA pixels, at most `side` wide and high |

`input` is a `Buffer` or `Uint8Array`. All of them return promises.

## Job

| Key | Values | Default |
|---|---|---|
| `format` | `jpeg`, `png`, `gif`, `webp`, `avif`, or `raw` for RGBA pixels | required |
| `flip`, `flop` | mirror top to bottom, and left to right | `false` |
| `rotate` | 0, 90, 180 or 270 degrees clockwise. See [Turn or mirror](resize-and-crop.md#turn-or-mirror) | 0 |
| `crop` | `{ left, top, width, height }` | none |
| `resize` | `{ width, height, fit, gravity, enlarge, background }`. One side can be left out, except with `cover` and `contain`. See [Resize and crop images](resize-and-crop.md) | none |
| `pad` | `{ width, height, color }` | none |
| `flatten` | color to put transparency onto, six hexadecimal digits | none, and white for JPEG |
| `quality` | 1 to 100. Larger values become 100 and 0 becomes 1 | 80 |
| `speed` | AVIF only, 0 (smallest files) to 3 | 2 |
| `chromaSubsampling` | AVIF only, `4:4:4` or `4:2:0`. See [AVIF color resolution](#avif-color-resolution) | `4:4:4` |
| `threads` | AVIF threads of the native add-on, 1 to 16 | 4 |
| `animated` | keep every frame of GIF and WebP | `false` |
| `progressive` | progressive JPEG | `false` |
| `palette` | PNG with at most 256 colors, when that is smaller | `false` |
| `lossless` | lossless WebP | `false` |
| `strip` | `all`, `metadata` or `none` | `all` |
| `ignoreIcc` | leave the colors as stored instead of converting with the input's profile | `false` |
| `maxPixels` | most pixels the source may have, all frames counted, and most the result may have | 100000000 |
| `maxMemoryBytes` | refuse a job whose [plan](#plan-a-job) needs more memory than this | none |

Values are whole numbers, and a negative one is refused. A `speed` over 3 becomes 3, and `threads` is kept from 1 to 16. A key that is not in this table is refused.

`speed` and `threads` change AVIF file sizes by a few percent. The wasm build always uses one thread.

The same keys are in [`job.schema.json`](../job.schema.json), a JSON Schema to validate jobs or to complete them in an editor. It is exported as `@wpelevator/chopkit/job.schema.json`.

## Stop a render

`render()`, `renderAll()` and `thumbnail()` take a `signal`, and reject with its reason:

```js
await render( input, job, { signal: AbortSignal.timeout( 5000 ) } );
```

The work stops between rows and frames. An AVIF or WebP encoder that already has the whole picture finishes it first. `chopkit/wasm` runs on the calling thread, so it only checks the signal before it starts.

## AVIF color resolution

`chromaSubsampling` sets how much color detail an AVIF file keeps.

```js
const { data } = await render( input, { format: 'avif', chromaSubsampling: '4:2:0' } );
```

- `4:4:4`, the default, keeps color at full resolution, so colored text and thin lines stay sharp. Photographs are about the same size as with `4:2:0`, or smaller, at the same SSIMULACRA2 score. Encoding takes about twice as long, and the files use AV1's High profile. See [the measurements](performance.md#avif-color-resolution).
- `4:2:0` halves the color each way. Use it for a decoder that only reads AV1's Main profile, such as some hardware decoders, or to encode faster.

The same `quality` writes a somewhat larger and closer picture at `4:4:4`. The alpha channel is the same in both.

## Several outputs

`renderAll()` reads and decodes the input once. Each entry of `outputs` is a job, and the keys beside the list are the defaults of all of them. `maxPixels` and `maxMemoryBytes` can only be beside the list.

```js
const [ large, small ] = await renderAll( input, {
	quality: 80,
	outputs: [
		{ format: 'webp', resize: { width: 1600 } },
		{ format: 'jpeg', resize: { width: 400 } },
	],
} );
```

A job takes up to 32 outputs. Each is resized from what the largest of them needs, so a small one can differ slightly from the same job rendered alone. The stream of `chopkit/worker` takes one output.

For four widths from a 4000x3000 PNG or WebP, one call takes about half the time of four calls. For a JPEG source it saves 10% to 15%.

## Plan a job

`plan()` reads the header and takes a job with or without `outputs`. It refuses what `render()` would refuse for the job and the size of the source. It can't see damage further into the file.

```js
const { streams, memoryBytes, outputs } = await plan( input, {
	format: 'webp',
	resize: { width: 800 },
} );
```

| Key | Meaning |
|---|---|
| `outputs` | `{ format, width, height }` of each result |
| `streams` | The source can be read row by row |
| `memoryBytes` | An estimate of the peak working memory. It counts the input file when the decoder has to hold it, but not your buffers |

The estimate is fitted to the wasm backend. Over 168 jobs, it was never under the measured peak, and at most 40 MB over it.

## Color and metadata

`strip: 'all'` removes EXIF, XMP, IPTC and the color profile. Colors are converted to sRGB when the output carries no profile, which is also the case for GIF and raw pixels. `strip: 'metadata'` keeps the profile and the colors as they are, and `none` keeps the rest too. GIF color profiles are not read. CMYK input is converted to sRGB. JPEG output puts transparency on white. EXIF orientation is applied to the pixels of still images.

## Errors

A failure is a `ChopkitError` with `code`, `status` and `message`.

| `code` | `status` | Meaning |
|---|---|---|
| `ERR_INVALID_JOB` | 400 | The job is wrong or does not fit the picture |
| `ERR_TOO_LARGE` | 413 | Over `maxPixels` or `maxMemoryBytes` |
| `ERR_UNSUPPORTED` | 415 | Not an image chopkit reads |
| `ERR_MALFORMED` | 422 | Damaged, cut short, or it crashed the decoder |
| `ERR_BUSY` | 503 | The Worker is full of other images. Try again |

An add-on that does not load, or an `input` that is not a `Buffer` or `Uint8Array`, fails with a plain `Error`, not a `ChopkitError`.

## Which add-on loads

The native entry point loads the path in `CHOPKIT_ADDON`, else `dist/chopkit.node` in the package, else the package `@wpelevator/chopkit-<platform>`, such as `linux-x64-gnu` or `darwin-arm64`. The native add-on works on libuv's thread pool, so at most `UV_THREADPOOL_SIZE` images (default 4) are processed at once.
