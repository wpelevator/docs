# Quickstart

Build chopkit with Docker and turn a PNG into a smaller AVIF from Node.js.

Turn a PNG into a smaller AVIF with a few lines of Node.js. You need Docker, Node.js 22.18 or later and a checkout of the repository. The output below is from a 768 by 512 photo on arm64 Linux.

## 1. Build

In `packages/js/chopkit`:

```sh
npm run build:wasm
```

```sh
npm run build:addon
```

Rust runs in Docker, so you don't install it. `dist/` now holds `chopkit_wasm.wasm` and `chopkit.node`, the add-on. The add-on is built for Linux: on macOS, run Node.js in a container as below, or use the wasm module.

## 2. Resize an image

Save this as `resize.mjs` in `packages/js/chopkit`, next to a `kodim23.png`. That is one of the [Kodak test images](https://r0k.us/graphics/kodak/). Any PNG photo works if you change the file name. Inside `packages/js/chopkit`, the package imports itself by name, and the `wpelevator-source` condition runs its TypeScript source without a build.

```js
import { readFile, writeFile } from 'node:fs/promises';
import { inspect, render } from '@wpelevator/chopkit';

const input = await readFile( 'kodim23.png' );

console.log( await inspect( input ) );

const { data, width, height } = await render( input, {
	format: 'avif',
	resize: { width: 400, height: 267 },
} );

await writeFile( 'small.avif', data );
console.log( width, height, data.length );
```

From `packages/js/chopkit`, on Linux:

```sh
docker run --rm -v "$PWD:/work" -w /work node:22-slim node --conditions=wpelevator-source resize.mjs
```

```text
{
  format: 'png',
  width: 768,
  height: 512,
  orientation: 1,
  frames: 1,
  alpha: false,
  cmyk: false,
  exif: false,
  xmp: false,
  iptc: false,
  icc: false
}
400 267 18360
```

## Without native code

Import from `@wpelevator/chopkit/wasm` instead. The same script prints the same lines, and runs on macOS without a container:

```sh
node --conditions=wpelevator-source resize.mjs
```

The wasm build runs on one thread and blocks while it works.

## Next steps

[Resize and crop images](resize-and-crop.md) has a recipe for each operation, and the [library reference](library.md) lists every job key.
