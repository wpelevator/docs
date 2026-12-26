# Compatibility with sharp and libvips

What chopkit covers of sharp and libvips, and where the same request gives a different result.

chopkit covers the part of sharp that makes web pictures from uploaded ones: read, orient, rotate, crop, resize, pad, convert colors and encode. It is not a general image processing library, and libvips is one.

Compared with sharp 0.35.5 (libvips 8.18.7). The behavior below is from running both on the same inputs:

```bash
npm run harness -- harness/compat.ts
```

## Formats

| Format | sharp reads | sharp writes | chopkit reads | chopkit writes |
|---|---|---|---|---|
| JPEG | Yes | Yes | Yes, except arithmetic coding | Yes |
| PNG | Yes | Yes | Yes | Yes, 8 bits a channel |
| GIF | Yes | Yes | Yes | Yes |
| WebP | Yes | Yes | Yes | Yes |
| AVIF | Yes | Yes | Yes, 8 and 10 bit | Yes, 8 bit |
| Raw pixels | Yes | Yes | No | RGBA only |
| TIFF | Yes | Yes | No | No |
| SVG | Yes | No | No | No |
| HEIC (HEVC) | Not in the prebuilt binaries | No | No. There is an unpublished decoder, not wired in | No |
| JPEG 2000, JPEG XL, PDF, FITS, OpenSlide, ImageMagick's formats | Only with a custom libvips | Some | No | No |
| Deep Zoom tiles | No | Yes | No | No |

libvips also has CSV, matrix, MATLAB, NIfTI, PPM, QOI, Radiance, UltraHDR, camera raw and OpenEXR support. chopkit has none of these.

## sharp's methods

"No" means there is no way to get the result with chopkit.

| sharp | chopkit | Notes |
|---|---|---|
| `metadata()` | Partly | `inspect` gives format, size, orientation, frame count and whether there is alpha, CMYK, EXIF, XMP, IPTC or ICC. Not color space, channels, bit depth, density, chroma subsampling, loop, delays or the metadata itself |
| `stats()` | No | |
| `resize` | Partly | All five fits, `position` as `gravity`, `withoutEnlargement` as `enlarge: false`, `background`. No corner positions, `entropy`, `withoutReduction` or choice of `kernel` (always Lanczos3) |
| `extract` | Partly | `crop`, only before the resize |
| `extend` | Partly | `pad` centers the picture on a canvas. No separate sides, and no copying or mirroring of edges |
| `autoOrient` | Always on | It can't be turned off |
| `rotate`, `flip`, `flop` | Partly | 0, 90, 180 and 270 degrees. The pixels match sharp's for every EXIF orientation |
| `affine`, `rotate` by another angle | No | |
| `trim` | No | |
| `composite` | No | No watermarks or overlays |
| `flatten` | Yes | A color for any output format. JPEG uses white without it |
| `blur`, `sharpen`, `median`, `dilate`, `erode`, `convolve`, `clahe` | No | |
| `modulate`, `tint`, `greyscale`, `negate`, `normalise`, `gamma`, `linear`, `recomb`, `threshold`, `boolean` | No | |
| `ensureAlpha`, `removeAlpha`, `extractChannel`, `joinChannel`, `bandbool`, `unflatten` | No | |
| `toColourspace`, `pipelineColourspace` | No | Output is sRGB, or the input's profile with `strip: 'metadata'` or `'none'`. CMYK becomes RGB |
| `keepMetadata`, `keepIccProfile` | Yes | `strip: 'none'` and `strip: 'metadata'` |
| `keepExif`, `keepXmp` on their own | No | |
| `withExif`, `withXmp`, `withIccProfile`, `withDensity`, `withMetadata` | No | Nothing can be written that the input did not have |
| `keepGainMap`, `withGainMap` | No | HDR gain maps are lost |
| `toBuffer` | Yes | `render`. The result has `data`, `width` and `height` |
| `toFile`, Node streams | Partly | Bytes in and out. Write files yourself. [The Worker](worker.md) streams |
| `clone` | Yes | `renderAll` makes several outputs of one decode |
| `tile` | No | |
| `timeout` | Yes | `signal: AbortSignal.timeout()`. AVIF and WebP encoders finish once they have the picture |

## sharp's options

| sharp | chopkit |
|---|---|
| Input `limitInputPixels` (268 million) | `maxPixels` (100 million) |
| Input `failOn` | Damaged input is always refused |
| Input `animated` | `animated: true` |
| Input `pages`, `page` | No |
| Input `ignoreIcc` | `ignoreIcc` |
| Input `raw`, `create`, `text`, `join`, `density` | No. The input is an encoded file |
| JPEG `quality`, `progressive` | Same names. Always 4:2:0 |
| JPEG `chromaSubsampling`, `mozjpeg`, `trellisQuantisation`, quantization tables | No |
| PNG `palette` | `palette`, used only when smaller |
| PNG `compressionLevel`, `adaptiveFiltering`, `progressive`, `colours`, `dither` | No |
| WebP `quality`, `lossless` | Same names |
| WebP `nearLossless`, `alphaQuality`, `effort`, `preset`, `smartSubsample` | No |
| AVIF `quality`, `chromaSubsampling` | Same names |
| AVIF `effort` (0 to 9, higher is smaller) | `speed` (0 to 3, lower is smaller) |
| AVIF `lossless`, `bitdepth` | No |
| GIF `colours`, `dither`, `effort`, `reuse` | No |
| GIF and WebP `loop`, `delay` | Kept from the input. They can't be set |
| `sharp.cache`, `sharp.concurrency`, `sharp.simd` | None needed. `threads` sets AVIF's threads |

## Same request, different result

Check these before you switch.

| Request | sharp | chopkit |
|---|---|---|
| A JPEG with EXIF orientation 6 | Keeps the stored pixels unless you call `autoOrient` | Turns the picture |
| Transparency to JPEG | Black | White |
| AVIF with no quality set | Quality 50 | Quality 80, so about three times the bytes on a photo |
| `fit: 'fill'` with one side | Keeps the other side of the source | Scales it in proportion |
| Grayscale input to JPEG or PNG | Three channels | One channel |
| `quality` of 0 or over 100 | Error | Clamped to 1 to 100 |
| A very large result, such as a thin strip to `cover` 1999 by 1001 | Made | Refused when the scaled picture passes `maxPixels` |

These match: output sizes for `inside` and `contain`, `outside` and `cover` apart from the case above, `cover` crops (mean difference under 0.4 of 255), downscaled pixels (0.5), JPEG chroma subsampling and size at the same quality, which metadata each format keeps, refusal of truncated files, and animation frames, delays and loop count. Upscaled pixels differ more (mean 2.2).

## libvips

libvips has around 300 operations. Outside loading and saving:

| Group | Examples | chopkit |
|---|---|---|
| Resample | `resize`, `thumbnail`, `reduce`, `shrink`, `affine`, `similarity`, `mapim` | Resize and thumbnail only |
| Geometry | `extract_area`, `embed`, `smartcrop`, `rot`, `flip`, `insert`, `arrayjoin` | Crop, pad, attention crop, flips and quarter turns |
| Color | `colourspace`, `icc_transform`, `dE00`, `falsecolour`, `flatten`, `premultiply` | Conversion to sRGB, flattening |
| Convolution | `gaussblur`, `sharpen`, `sobel`, `canny`, `conv` | None |
| Arithmetic and boolean | `add`, `linear`, `math`, `relational`, `ifthenelse` | None |
| Histogram and statistics | `stats`, `hist_find`, `hist_equal`, `maplut` | None |
| Morphology | `morph`, `rank` | None |
| Draw, text and composite | `draw_rect`, `text`, `composite` | None |
| Frequency, mosaicing, generators | `fwfft`, `mosaic`, `gaussnoise`, `perlin` | None |

## For chop

`chop` accepts JPEG, PNG, GIF, WebP and AVIF, all of which chopkit reads. Its opt-in chopkit engine uses it for resizing and encoding and passed 408 of chop's 411 tests; the other three expect particular file sizes from tiny pictures. The engine still reads headers with sharp. `inspect` appears to report what chop needs from them, which has not been tried.
