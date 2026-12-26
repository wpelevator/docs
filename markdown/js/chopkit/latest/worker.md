# Run the Worker

Run the chopkit Worker locally in workerd, send it images with curl, and know its limits.

POST an image and get it back resized, from a Cloudflare Worker running in workerd on your machine.

In `packages/js/chopkit`:

```sh
npm run worker
```

This builds the wasm module and the JavaScript and starts the `chopkit-worker` service.

```sh
curl -sS --data-binary @kodim23.png -o small.avif -D - 'http://127.0.0.1:8787/?width=400&format=avif&quality=60'
```

```text
HTTP/1.1 200 OK
Content-Length: 10733
Content-Type: image/avif
```

It listens on `127.0.0.1:8787`. Set `CHOPKIT_PORT` to use another port, and stop it with `npm run worker:stop`.

## Parameters

For a resize, use these:

| Parameter | Short | Values | Default |
|---|---|---|---|
| `width` | `w` | 1 to 8192, or 0 to keep the source width. The height follows | 0 |
| `format` | `f` | `jpeg` (or `jpg`), `png`, `gif`, `webp`, `avif`, `raw` | `jpeg` |
| `quality` | `q` | 1 to 100 | 80 |
| `speed` | `s` | AVIF only, 0 to 3 | 2 |

For anything else, send `job` with a [job](library.md#job) as JSON. The other parameters are then ignored:

```sh
curl -sS --data-binary @kodim23.png -o square.webp 'http://127.0.0.1:8787/' --url-query 'job={"format":"webp","resize":{"width":200,"height":200,"fit":"cover"}}'
```

The input streams through, so the Worker refuses `animated` and any `strip` other than `all`. It uses the first frame of an animation, applies EXIF orientation and drops all metadata. `threads` has no effect.

## In your own Worker

`@wpelevator/chopkit/worker` is the fetch handler above, and `transform( job )` for your own streams:

```js
import { transform } from '@wpelevator/chopkit/worker';

export default {
	async fetch( request ) {
		const image = await fetch( 'https://example.com/photo.jpg' );
		const job = { format: 'avif', resize: { width: 800 } };

		return new Response( image.body.pipeThrough( transform( job ) ), {
			headers: { 'content-type': 'image/avif' },
		} );
	},
};
```

A refused job throws from `transform()`. Damaged input fails the stream, after the response has started. The handler of the package holds output back so that you get an error status instead.

An upload the client gives up on frees its memory. While the images in progress hold much memory, the handler answers 503 to the next one, so send it again.

`GET /stats` reports wasm memory and the images in progress:

```text
{"wasmMemoryBytes":2424832,"peakWasmMemoryBytes":2424832,"openSessions":0}
```

## Errors

```text
{"error":"width must be 0 to 8192"}
```

| Status | Meaning |
|---|---|
| 400 | A parameter or the job is wrong, or there is no body |
| 405 | A method other than POST or GET |
| 413 | The source or the result is over a limit |
| 415 | Not a JPEG, PNG, GIF, WebP or AVIF image |
| 422 | The file is damaged, too short to tell what it is, or it crashed the decoder |
| 500 | An error outside the image processor |

The limits behind 413:

| Limit | Most |
|---|---|
| Pixels of a source that streams | 100 megapixels |
| Pixels of a buffered source, or of the result | 16 megapixels |
| Bytes of a buffered source | 32 MiB |
| Pixels of a GIF or WebP result | 4 megapixels |

Up to 8 MB of output is held back, so damage anywhere in the input still gets an error status, and a good result has a `Content-Length`. A larger result streams from there with `x-chopkit-streamed: 1` and no `Content-Length`. If the input then turns out to be damaged, the client already has status 200, the response ends normally and the file is cut short. Check such files yourself. The Worker logs the error. AVIF is written at the end, so it always gets a proper status.

## What streams and what buffers

| Input | Memory |
|---|---|
| PNG, not interlaced | Row by row. 12000x8000 uses under 7 MB of wasm memory |
| JPEG, sequential Huffman (the common baseline file) | Row by row, decoded at 1/2, 1/4 or 1/8 size when the result is small enough |
| GIF, not interlaced | Row by row |
| JPEG, progressive, CMYK or several scans | The whole file, then the whole picture or its coefficients. Up to about 115 MB |
| PNG and GIF, interlaced | The whole picture |
| WebP | The whole file and the whole picture. Up to about 76 MB |

| Output | Memory |
|---|---|
| PNG | About 256 KB of rows at a time, or up to 1 MB for a very wide result |
| JPEG | Row by row above 8 megapixels. Below that the coefficients are kept to fit the Huffman tables |
| AVIF | One 64 line row of blocks of input plus the compressed output, sent at the end |
| GIF, WebP | The whole picture, at most 4 megapixels. Lossless WebP takes the most, about 100 MB of wasm memory at that size |

A rotated or flipped source also holds the resized picture until the last row. One request fits in the 128 MB of a Worker. Several buffered requests in one isolate at once could go over it, and workerd does not enforce the limit locally.

## On Cloudflare

The package has no deploy setup. The Workers Free plan is not enough, because its CPU limit cuts off AVIF requests. The paid plan needs `cpu_ms = 30000`, and Cloudflare refuses bodies over 100 MB on it with 413.
