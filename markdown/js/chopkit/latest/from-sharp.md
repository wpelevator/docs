# Move from sharp

Map sharp calls to chopkit job keys, and the differences that change output.

chopkit takes one object instead of a chain.

```js
// sharp
await sharp( input ).rotate().resize( 300, 300, { fit: 'cover' } ).jpeg( { quality: 80 } ).toBuffer();

// chopkit
( await render( input, { format: 'jpeg', quality: 80, resize: { width: 300, height: 300, fit: 'cover' } } ) ).data;
```

| sharp | chopkit |
|---|---|
| `metadata()` | `inspect( input )` |
| `resize( w, h, { fit: 'fill' } )` | `resize: { width, height }` |
| `resize( w, h, { fit, position, withoutEnlargement, background } )` | `resize: { width, height, fit, gravity, enlarge, background }`. The default `fit` is `inside`, not `cover` |
| `rotate( 90 )`, `flip()`, `flop()` | `rotate`, `flip`, `flop`. Only 0, 90, 180 and 270 degrees |
| `flatten( { background: '#222222' } )` | `flatten: '222222'` |
| `extract( region )` | `crop` |
| `extend()` | `pad`, which centers the picture on a canvas of a given size |
| `jpeg( { quality, progressive } )` | `format: 'jpeg'`, `quality`, `progressive` |
| `png( { palette: true } )` | `format: 'png'`, `palette` |
| `webp( { lossless: true } )` | `format: 'webp'`, `lossless` |
| `avif( { effort } )` | `format: 'avif'`, `speed` (higher is faster, the reverse of `effort`) |
| `avif( { chromaSubsampling } )` | `chromaSubsampling`, `4:4:4` by default in both |
| `keepIccProfile()` | `strip: 'metadata'` |
| `keepMetadata()` | `strip: 'none'` |
| `{ limitInputPixels }` | `maxPixels` |
| `{ animated: true }` | `animated: true` |
| `raw().toBuffer()` | `format: 'raw'`, always RGBA |

## Differences that change output

- Colors are converted to sRGB when the profile is dropped, as sharp does by default. Keep the profile with `strip: 'metadata'` for wide gamut output. For sharp's `ignoreIcc`, set `ignoreIcc` in the job.
- EXIF orientation is applied without asking.
- `cover` and `contain` need both sides.
- The default quality is 80 for every format. The same number does not mean the same quality in two encoders, so compare results before you pick one.
- There is no SVG, text, compositing, blur, sharpen or color adjustment. [Compatibility](compatibility.md) lists everything that is missing or behaves differently.
