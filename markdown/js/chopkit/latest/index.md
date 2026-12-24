# chopkit

chopkit resizes and encodes images from one job object, in Node.js, wasm or a Cloudflare Worker.

Describe the image you want as one object and get it back, from JPEG, PNG, GIF, WebP or AVIF input.

```js
const { data, width, height } = await render( input, {
	format: 'avif',
	resize: { width: 400, height: 267 },
} );

console.log( width, height, data.length );
```

```text
400 267 18360
```

The numbers are `width`, `height` and `data.length` for a 768 by 512 PNG.

chopkit is an early version and is not on npm. It has no SVG, text or compositing.

| You want to | Page |
|---|---|
| Get a first result | [Quickstart](quickstart.md) |
| Crop, cover, pad or make a placeholder | [Resize and crop images](resize-and-crop.md) |
| Look up a job key, function or error | [Library reference](library.md) |
| Resize uploads in a Cloudflare Worker | [Run the Worker](worker.md) |
| Fix an error | [Troubleshooting](troubleshooting.md) |
| Move from sharp | [Move from sharp](from-sharp.md) |
| Compare speed, memory and size | [Performance](performance.md) |
| Build, test or change chopkit | [Development](development.md) |
