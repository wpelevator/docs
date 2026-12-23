# Serve AVIF and WebP

Serve AVIF or WebP to browsers that accept them and the original format to the rest, from one URL, with chop's format negotiation.

chop picks the output format from the `Accept` header, so one URL gives each browser the smallest format it can display. No argument is needed, because `format=auto` is the default.

The same URL, `/2026/05/photo.jpg?w=300`, requested with three different headers:

| `Accept` header | `content-type` | `content-length` |
| --- | --- | --- |
| `image/avif,image/webp` | `image/avif` | 2364 |
| `image/webp` | `image/webp` | 2144 |
| none | `image/jpeg` | 4548 |

The test image is a synthetic gradient, so the sizes are small and the ranking depends on the image. Every one of these responses has `vary: Accept`, so a cache keeps one copy per header. See [Cache images](caching.md).

## Common tasks

### Force a format

`?format=webp` is used even when `Accept` doesn't list it. `jpeg`, `png`, `webp`, `avif` and `gif` work the same way, and the choice isn't limited by `CHOP_AUTO_FORMATS`.

### Get a ThumbHash placeholder

`?format=thumbhash` answers with the [ThumbHash](https://evanw.github.io/thumbhash/) of the image as base64 text, not with an image. It's about 25 bytes of data that a `thumbhash` decoder turns into a blurred preview to show while the image loads:

```sh
curl 'http://localhost:8080/2026/05/photo.jpg?format=thumbhash'
```

```text
H+kBRYqQvGhimImrV6Z5d3CABxiX
```

The resize, crop and pad arguments apply first, so pass the same ones as for the image to get a placeholder of the same crop. An animation gives the hash of its first frame. `quality`, `lossy` and `strip` don't change the colors, and `auto` never chooses this format. Only the query arguments have it, not the `/cdn-cgi/image/` form.

The response is cached like an image. Request it when you build the page, such as when an image is uploaded, and write the text into the markup, so that the browser doesn't need a second request.

### Turn AVIF off

AVIF costs more CPU to encode than WebP. `CHOP_AUTO_FORMATS` (chop 0.2.0 or later) set to `webp` stops `auto` from choosing it, and `CHOP_AVIF=false` does the same, also when `CHOP_AUTO_FORMATS` lists `avif`. An explicit `format=avif` still works. `CHOP_AUTO_FORMATS=none` turns all upgrades off, so `auto` always gives the fallback format.

### Accept only some source formats

`CHOP_ALLOWED_INPUT_FORMATS=jpeg,png,webp` makes any other source a `415` before a pixel is decoded. `jpg` is accepted as an alias of `jpeg`, and the format is detected from the content of the file, never the extension. The `415` message is the same as for any unsupported file, so it doesn't reveal which formats are allowed.

### Set the quality or keep the original bytes

See [Set quality and strip metadata](quality-and-metadata.md).

### Serve the smallest format

chop 0.4.0 compares what the client accepts. A browser that lists AVIF and WebP can get AVIF, WebP or the original format, and `auto` serves whichever is smallest. The `Chop-Candidates` header lists the sizes that were compared, in order of preference:

```text
HTTP/1.1 200 OK
content-type: image/avif
content-length: 4342
chop-candidates: avif=4342,webp=10654,jpeg=12071
```

The first request for a variant encodes each format that its client accepts and keeps the sizes. Later requests encode only the smallest, or nothing with a [cache](caching.md#cache-in-chop). The sizes are kept in memory, in a directory or in S3 (`--index`), so the same URL keeps getting the same format, which the one year `Cache-Control` needs. A client that accepts only WebP is compared on WebP and the original format, and never causes an AVIF encode.

The first request is slower, because it encodes up to three formats. By default, a format later in the order of `autoFormats` replaces an earlier one only when it is more than 5% smaller, so near-ties keep the better-supported format. Set `CHOP_AUTO_TOLERANCE` to another percent to change that, or to `0` to always take the smallest. To go back to the order of `autoFormats` without comparing, set `CHOP_AUTO_SELECT=preference`.

### Serve transparent PNGs and animated GIFs

See [Serve transparent and animated images](animated-and-transparent.md).

## Reference

### How `auto` chooses

For a still image, the candidates are the formats of `autoFormats` (`avif,webp` by default) that the client accepts, then the fallback format. AVIF is a candidate if it's listed and the output is lossy, and WebP if it's listed and the output fits the 16383 pixel limit of WebP. The fallback is GIF for a GIF source, PNG for lossless or transparent output, and JPEG otherwise.

The candidates are ordered by the `q` of the client, and the earlier format of `autoFormats` comes first for equal values. Browsers send no `q` for image types, so the order is the order of `autoFormats`, and a header like `image/avif;q=0.5,image/webp` puts WebP first. With `autoSelect=preference` the first candidate is served. With the default, `smallest`, every candidate is encoded once, and the smallest is served. A later candidate has to be smaller by more than `autoTolerance` percent (5 by default) to replace an earlier one, so equal sizes go to the earlier format.

The header is parsed per RFC 9110, ignoring whitespace and case, and a type with `q=0` is not accepted. Entries with an invalid `q` are ignored, and a listed type counts only if every entry of it has `q` above 0. `image/*` and `*/*` never make AVIF or WebP acceptable. Only a listed `image/avif` or `image/webp` does, so clients that don't list them get a format that they can display.

The table shows what the candidates are, and with `autoSelect=preference` the first one is served. With the default, `smallest`, the smallest of the candidates is served, so a PNG that compresses better than its lossless WebP stays a PNG.

| Source | `Accept` lists `image/avif` and `image/webp` | `Accept` lists `image/webp` | No `Accept`, or `image/*` |
| --- | --- | --- | --- |
| JPEG, lossy WebP, AVIF | AVIF, WebP, JPEG | WebP, JPEG | JPEG (PNG with transparency) |
| PNG, lossless WebP | Lossless WebP, PNG | Lossless WebP, PNG | PNG |
| GIF | Lossless WebP, GIF | Lossless WebP, GIF | GIF |
| Animated GIF or WebP | Animated WebP, GIF | Animated WebP, GIF | GIF |

Every successful response has `Vary: Accept`, also when it ends up in the source format. JPEG, PNG, GIF, WebP and AVIF are read. Other content is a `415`, and an unreadable or corrupt file is a `422`. The encoders use the sharp defaults, except for progressive JPEG, WebP `effort` 4 and PNG `compressionLevel` 9.
