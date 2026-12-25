# Library reference

Functions, job keys, defaults and errors of the chopkit JavaScript API.

`@wpelevator/chopkit` runs a native add-on and `@wpelevator/chopkit/wasm` a wasm module. Both export the same functions and take the same job.

```js
import { inspect, render, thumbnail, ChopkitError } from '@wpelevator/chopkit';
```

| Function | Returns |
|---|---|
| `inspect( input, { maxPixels } )` | Header facts, without decoding pixels: `format`, `width`, `height`, `orientation`, `frames`, `alpha`, `cmyk`, `exif`, `xmp`, `iptc`, `icc` |
| `render( input, job )` | `{ data, width, height }` |
| `thumbnail( input, job, side )` | The result of the job as sRGB RGBA pixels, at most `side` wide and high |

`input` is a `Buffer` or `Uint8Array`. All three return promises.

## Job

| Key | Values | Default |
|---|---|---|
| `format` | `jpeg`, `png`, `gif`, `webp`, `avif`, or `raw` for RGBA pixels | required |
| `crop` | `{ left, top, width, height }` | none |
| `resize` | `{ width, height, cover, gravity }`. Without `height` it follows the width, which `cover` does not allow | none |
| `pad` | `{ width, height, color }` | none |
| `quality` | 1 to 100. Larger values become 100 and 0 becomes 1 | 80 |
| `speed` | AVIF only, 0 (smallest files) to 3 | 2 |
| `threads` | AVIF threads of the native add-on, 1 to 16 | 4 |
| `animated` | keep every frame of GIF and WebP | `false` |
| `progressive` | progressive JPEG | `false` |
| `palette` | PNG with at most 256 colors, when that is smaller | `false` |
| `lossless` | lossless WebP | `false` |
| `strip` | `all`, `metadata` or `none` | `all` |
| `maxPixels` | most pixels the source may have, all frames counted, and most the result may have | 100000000 |

Values are whole numbers, and a negative one is refused. A `speed` over 3 becomes 3, and `threads` is kept from 1 to 16. A key that is not in this table is refused.

`speed` and `threads` change AVIF file sizes by a few percent. The wasm build always uses one thread.

## Color and metadata

`strip: 'all'` removes EXIF, XMP, IPTC and the color profile. Colors are not converted, so a wide gamut picture looks different without its profile. Use `strip: 'metadata'` to keep the profile, or `none` to keep the rest too. CMYK input is converted to sRGB. JPEG output puts transparency on white. EXIF orientation is applied to the pixels of still images.

## Errors

A failure is a `ChopkitError` with `code`, `status` and `message`.

| `code` | `status` | Meaning |
|---|---|---|
| `ERR_INVALID_JOB` | 400 | The job is wrong or does not fit the picture |
| `ERR_TOO_LARGE` | 413 | Over `maxPixels` |
| `ERR_UNSUPPORTED` | 415 | Not an image chopkit reads |
| `ERR_MALFORMED` | 422 | Damaged, cut short, or it crashed the decoder |

An add-on that does not load, or an `input` that is not a `Buffer` or `Uint8Array`, fails with a plain `Error`, not a `ChopkitError`.

## Which add-on loads

The native entry point loads the path in `CHOPKIT_ADDON`, else `dist/chopkit.node` in the package, else the package `@wpelevator/chopkit-<platform>`, such as `linux-x64-gnu` or `darwin-arm64`. The native add-on works on libuv's thread pool, so at most `UV_THREADPOOL_SIZE` images (default 4) are processed at once.
