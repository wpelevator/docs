# Resize and crop images

Recipes for resize, crop, padding, rotation, transparency, smaller files and placeholders with chopkit.

Every change is a key of the job. Operations apply in this order, on the picture as displayed, starting from the picture with its EXIF orientation applied: `flip` and `flop`, `rotate`, `crop`, `resize`, `pad`. `crop` and `resize` count in the turned picture.

```js
const { data, width, height } = await render( input, {
	format: 'jpeg',
	resize: { width: 300, height: 300, fit: 'cover', gravity: 'attention' },
} );
```

For a 768 by 512 photo, `width` and `height` are 300 and `data.length` is 15392.

## Common tasks

### Fit a width and keep the shape

`resize` needs both sides. Get the source size from `inspect()` and compute the other one. `orientation` 5 to 8 swaps width and height.

```js
const info = await inspect( input );
const [ w, h ] = info.orientation >= 5 ? [ info.height, info.width ] : [ info.width, info.height ];
const job = { format: 'jpeg', resize: { width: 400, height: Math.round( ( h * 400 ) / w ) } };
```

### Fill a box

`fit` says what happens when the size has another shape than the picture:

| `fit` | Result |
|---|---|
| `inside` (default) | Keeps the shape, at most the size |
| `outside` | Keeps the shape, at least the size |
| `cover` | Fills the size and cuts off the rest |
| `contain` | At most the size, with `background` around it |
| `fill` | Stretches to the size |

`gravity` chooses what `cover` keeps: `center` (default), `north`, `south`, `east`, `west` or `attention`, which looks for edges, saturated color and skin tones. `enlarge: false` keeps the result no larger than the source.

### Cut a region

```js
{ format: 'png', crop: { left: 0, top: 0, width: 200, height: 100 } }
```

The region must be inside the picture.

A small region of a large JPEG takes less time than the whole picture, since only the pixels of the region are computed. The whole file is still read, so damage outside the region is an error too. CMYK files are decoded whole, and so is a file when another of the `outputs` uses all of the picture.

### Center on a canvas

```js
{ format: 'png', resize: { width: 300, height: 200 }, pad: { width: 320, height: 320, color: 'ffffff' } }
```

`color` is six hexadecimal digits, without `#`.

### Turn or mirror

```js
{ format: 'jpeg', rotate: 90, resize: { width: 300, height: 300 } }
```

`rotate` turns clockwise by 90, 180 or 270 degrees. `flip: true` mirrors top to bottom and `flop: true` left to right, both before the rotation, as in sharp. Other angles are not supported.

### Replace transparency

```js
{ format: 'png', flatten: '222222' }
```

`flatten` puts transparent pixels onto a color and writes no alpha channel. JPEG has no alpha, so it uses white unless you set a color.

### Make a smaller file

```js
{ format: 'png', palette: true }
```

The test photo goes from 574130 to 167149 bytes. chopkit keeps the full color file when the palette one is larger. `progressive: true` writes a progressive JPEG, `lossless: true` a lossless WebP, and `speed: 3` a faster AVIF encode with a somewhat larger file.

### Make a placeholder

```js
const { data, width, height } = await thumbnail( input, { format: 'png' }, 100 );
```

For the test photo, `width` and `height` are 100 and 67, and `data` holds 26800 bytes of sRGB RGBA pixels, which is what a ThumbHash is made from. `format` is required and does not change the pixels.

Leave `resize` and `pad` out unless the placeholder has to show what they do. The picture is then scaled once, and a JPEG is decoded at a reduced size: one of 99 megapixels takes 10 MB in `chopkit/wasm`, the 8 MB file included.

### Keep an animation

`animated: true` keeps every frame for GIF and WebP output. `flip`, `flop`, `rotate`, `crop`, `resize` and `flatten` apply to each frame. `pad` and EXIF orientation do not, and `attention` falls back to `center`.

## Next steps

[Library reference](library.md)
