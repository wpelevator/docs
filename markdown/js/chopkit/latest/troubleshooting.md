# Troubleshooting

chopkit error messages, what causes them and how to fix them.

Search for the message you got.

```text
invalid request: job: unknown field `qualty`, expected one of `format`, `crop`, `resize`, `pad`, `quality`, `speed`, `threads`, `animated`, `progressive`, `palette`, `lossless`, `strip`, `maxPixels` at line 1 column 24
```

| Message | Cause | Fix |
|---|---|---|
| ``job: unknown field `qualty` `` | A key is misspelled or unsupported | Use a key from the [job table](library.md#job) |
| ``job: missing field `format` `` | The job has no `format` | Add it |
| `invalid request: crop is outside the image` | The region passes an edge of the picture as displayed | Check the size with `inspect()` |
| `invalid request: resize to nothing` | A side of `resize` is 0 | Give both sides |
| `invalid request: color must be six hexadecimal digits` | A color name or `#` in `pad.color` | Write `ffffff` |
| `unsupported input: not a supported image` | Not JPEG, PNG, GIF, WebP or AVIF | Convert it first |
| `unsupported AVIF: a grid of this many tiles smaller than 64x64` | An AVIF put together from more than 64 tiles that are under 64 pixels wide or high, which the format does not allow | Write it again with tiles of 64x64 or more, or as one picture |
| `damaged input: PNG ends early` (or `JPEG ends early`) | The file is cut short | Fetch the whole file |
| `damaged input: input is too short to be an image` | The Worker got a few bytes only, or an empty upload. The library answers `unsupported input` | Check what you send |
| `not a JPEG, PNG, GIF, WebP or AVIF image` | The same as `not a supported image` | Convert it first |
| `invalid request: padding is smaller than the image` | `pad` is narrower or lower than the picture | Resize first, or give a larger canvas |
| `too large: the image has too many pixels` | Over `maxPixels` | Raise it if you trust the source and have the memory |
| `too large: output would be WxH` | The result is over `maxPixels` | Ask for a smaller size, or raise it |
| `too large: the animation would have too many pixels` | All frames together are too large | Resize smaller, or drop `animated` |
| `too large: 3000x3000 is too large for this output format` | GIF and WebP limit the size | Resize smaller, or write JPEG, PNG or AVIF |
| `the image could not be processed` | The decoder or encoder failed on this file | Report it with the file |

## The add-on does not load

A `Cannot find module '@wpelevator/chopkit-...'` error means there is no build for this platform. Build it with `npm run build:addon` on Linux, set `CHOPKIT_ADDON` to a built `.node` file, or import `@wpelevator/chopkit/wasm`.

`ERR_DLOPEN_FAILED` with `not a valid mach-o file` means macOS found a Linux build in `dist/chopkit.node`. Run in a Linux container, or import the wasm module.

## A response from the Worker is cut short

See [errors](worker.md#errors). Damage found after streaming started cannot change the status.
