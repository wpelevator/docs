# Cache images

What chop sends so caches can keep each image variant, and how to cache it at a CDN or with nginx next to chop.

Every variant of an image is built once and then served from a cache. chop sends what a cache needs: a strong `ETag`, a one year `Cache-Control` and `Vary: Accept`. A request that repeats the `ETag` in `If-None-Match` gets a `304` with no body:

```sh
url='http://localhost:8080/2026/05/photo.jpg?w=300'
etag=$(curl -fsS -D - -o /dev/null "$url" | sed -n 's/^etag: //p' | tr -d '\r')
curl -fsS -D - -o /dev/null -H "If-None-Match: $etag" "$url"
```

```text
HTTP/1.1 304 Not Modified
etag: "<etag>"
cache-control: public, max-age=31536000
vary: Accept
chop-status: transformed
x-content-type-options: nosniff
```

Chop builds the `ETag` from the output bytes, `Chop-Status` and `Chop-Bytes-Saved`. A change to any of them makes the previous `ETag` stale. When a cache sends that stale tag as its only `If-None-Match` value, Chop returns `200` with fresh headers.

By default chop stores nothing, and each request is encoded again. `Vary: Accept` makes a plain cache keep one copy per distinct `Accept` string, so a cache in front has to reduce that to the variants chop makes. chop 0.4.0 can also keep the encoded images and what it learned about them itself, and that works with or without a cache in front.

| Where the cache runs | Where to read |
| --- | --- |
| Inside chop, in a directory or an S3 bucket | [Cache in chop](#cache-in-chop) below |
| Next to chop, on your own server | [Cache with nginx](nginx-cache.md) |
| At a CDN in front of your server | [At a CDN](#at-a-cdn) below |

## Cache in chop

Give chop a directory, or an `s3://bucket/prefix`, and it keeps every encoded image there:

```sh
chop --data ./uploads --cache ./chop-cache
```

The first request for a variant is a `miss`, and the next ones are a `hit` that skips the encoder:

```sh
url='http://localhost:8080/2026/05/photo.jpg?w=300'
curl -sS -D - -o /dev/null -H 'Accept: image/avif,image/webp' "$url" | grep -i '^chop-'
curl -sS -D - -o /dev/null -H 'Accept: image/avif,image/webp' "$url" | grep -i '^chop-'
```

```text
chop-status: transformed
chop-candidates: avif=4342,webp=10654,jpeg=12071
chop-cache: miss
chop-bytes-saved: 1407601
chop-status: transformed
chop-candidates: avif=4342,webp=10654,jpeg=12071
chop-cache: hit
chop-bytes-saved: 1407601
```

A `304` for a hit is answered from the stored `ETag`, without reading the cached image or encoding anything.

- **What is stored.** One file per encoded image, which is only the format that was chosen, and a few small JSON files that hold the sizes of each format and the choice. Everything for one original is in one directory, `b/<xx>/<hash of the original>/` for the images, and `m/` and `d/` for the JSON files, so that it can be purged together. An S3 bucket gets the same keys below its prefix. chop prunes and purges only files with those names, never other files in the directory.
- **When an original changes.** The key includes the modification time and size of a file. For an HTTPS or S3 origin it includes the `ETag` and `Last-Modified` of the original, or a hash of the downloaded bytes when the origin sends neither, so an edited original is a new variant. chop remembers those validators in memory and asks the origin with `If-None-Match` (or `If-Modified-Since`), so a request for an original that didn't change gets a small `304` and downloads nothing unless it has to encode. The first request for a URL after a start downloads the original, because the validators aren't kept on disk. An origin that sends no validators is downloaded on every request.
- **The same variant, one entry.** `?w=300&format=auto` and `/cdn-cgi/image/width=300,format=auto/` have the same operations, so they share an entry. The key also covers the quality settings and the version of the encoder, so an upgrade of sharp makes new entries.
- **Size limit.** `CHOP_CACHE_MAX_BYTES` (default 1 GiB, `0` for no limit) caps each directory. When it is over, chop deletes the least recently used files until 75% is left. An S3 bucket has no limit in chop, so add a lifecycle rule that expires old objects.
- **Several instances.** They can share one S3 bucket. Two instances that encode the same variant at the same time may write different bytes, since an encoder isn't guaranteed to be deterministic. The last write wins, and every response carries the ETag of the choice that was stored, so a client that revalidates still gets a 304.
- **Failures.** A cache that can't be read or written is reported to the standard error and the request is answered by encoding, so a full disk or a bucket without write access slows chop down and doesn't break it.
- **Container.** The cache directory is the only place that chop writes to, so a `--read-only` container needs a writable volume there. See [Run chop in Docker](docker.md).
- **S3.** The `s3*` settings and credentials are shared with an `s3://` origin, and a cache in S3 needs credentials with `s3:GetObject` and `s3:PutObject` on the prefix. See [Serve images from S3](s3.md).

`CHOP_CACHE=./chop-cache` is the same as the flag, and `CHOP_INDEX` keeps only the sizes, as the next section shows.

### Keep the sizes without the images

Behind a proxy or a CDN you may not want chop to store images. The sizes of each format are what let `format=auto` serve the smallest, and they are small. chop keeps them in memory by default (`CHOP_INDEX_ENTRIES`, 200000 records), and `--index` keeps them in a directory or an S3 location too, so that a restart or a new container doesn't encode every candidate again:

```sh
chop --data ./uploads --index ./chop-index
```

`--cache` keeps the sizes in the same place unless you also set `--index`. See [Serve the smallest format](formats.md#serve-the-smallest-format).

### Purge and prune

`chop cache` deletes what chop keeps, which is what you can't do nicely with a cache of nginx. Run it with the same `CHOP_*` environment as the server, so that it finds the same cache and index. `purge` deletes every size and format of the originals that you name, and `--dry-run` shows what it would delete:

```sh
chop cache purge --dry-run /2026/05/photo.jpg
chop cache purge /2026/05/photo.jpg
```

```text
/home/me/chop-cache: would delete 10 files, 30.0 KB
/home/me/chop-cache: deleted 10 files, 30.0 KB
```

A path is the path of the image URL, without the query string, and a URL source is the URL itself. `chop cache purge --all` deletes everything in the cache and the index. `prune` deletes entries that weren't written or used for a time, with `--max-age` (`90m`, `12h`, `30d` or `2w`), and the oldest images over a size, with `--max-bytes`. The small records of sizes and choices go after the images, and only if they alone are over the size:

```sh
chop cache prune --max-age 30d
chop cache prune --max-bytes 500000000
```

```text
/home/me/chop-cache: deleted 0 files, 0 B, 10 files, 30.0 KB left
```

It works on a directory and on an S3 bucket, for the cache and for the index. On S3 the age is the time of the last write, since S3 doesn't tell when an object was read, and the account needs `s3:ListBucket` and `s3:DeleteObject`. A running server needs no restart. It keeps the sizes of what you purged in memory and reads the stores again when it needs an image that is gone, so the next request encodes it again. To forget the sizes in memory as well, purge over HTTP.

### Purge over HTTP

Set `CHOP_PURGE_TOKEN` (16 to 256 characters) and chop answers `PURGE` and `DELETE` requests for an image URL. They delete everything kept for that original, in every size and format, whatever the query string, and the running server forgets its sizes in memory too:

```sh
curl -i -X PURGE -H "Authorization: Bearer $CHOP_PURGE_TOKEN" http://localhost:8080/2026/05/other.jpg
```

```text
HTTP/1.1 200 OK
content-type: text/plain; charset=utf-8
cache-control: no-store

Purged 10 files.
```

Without the token a request is a `401` with `WWW-Authenticate: Bearer`, and without the setting those methods are a `405`. A purge of an original that was deleted or never cached works and says `Purged 0 files.`, so you can call it when a media file is replaced. This purges chop only. Purge the proxy or CDN in front of it with its own API, because a response there stays until it expires. Only the proxy should reach chop, so the token is not sent over the internet.

## At a CDN

Responses depend on the `Accept` header, so the CDN must use it in the cache key, or at least whether it lists `image/avif` and `image/webp`. Every response has `Vary: Accept`, but many CDNs ignore `Vary` unless configured, and without it a cached AVIF can be sent to a browser that can't display it. Normalizing `Accept` at the edge to a small set of values (`image/avif,image/webp`, `image/webp` and none) keeps the number of cached variants low.

The responses are immutable by design (`Cache-Control: public, max-age=31536000` by default and a strong `ETag`), so change the URL, for example with `?ver=3`, when an original changes, which also holds for a remote origin, since chop doesn't cache originals and doesn't look at the cache headers of the origin. Set `allowedWidths` to the widths of your `srcset` so that the server can't be used to generate unbounded variants, and put the server behind the CDN only. Use `/healthz` for health checks.

The [nginx recipe](nginx-cache.md) shows the same normalization for a cache that runs next to chop.

### Avoid stampedes at a CDN

Many requests for a variant that isn't cached yet each make chop build it, unless the cache collapses them. If your CDN has request collapsing (also called a cache lock or request coalescing), turn it on, and use a tiered cache or an origin shield if it has one, so that misses from different locations reach chop once. Check that the collapsed requests wait as long as chop may take, because a lock that gives up early sends them all to chop. Warm the variants after a purge. [Avoid stampedes](nginx-cache.md#avoid-stampedes) lists the same measures for nginx.

## Upgrade from `X-Bytes-Saved`

Switch clients to `Chop-Bytes-Saved`. ETags issued before the rename become stale after the upgrade. Caches can still serve fresh entries with `X-Bytes-Saved` until they expire. If clients need the new header immediately, purge the cached image variants or change the image URLs to bypass caches you cannot purge.

## Reference

- Only the `Accept` header and the URL select a variant. A cache can key on the URL and one of the buckets of the `Accept` header, which is up to five: `avif` first, `webp` first, only `avif`, only `webp` or neither, depending on what the client accepts and in which order.
- Errors have `Cache-Control: no-store`. Don't cache a `502` or a `504`, because they mean the origin failed for a moment.
- `/healthz` answers `ok` for health checks and has `Cache-Control: no-store`.
- A `HEAD` request gets the headers of a `GET` with `Content-Length`. chop makes the choice of the variant for it, but doesn't read the image from the cache. Don't forward `HEAD` requests for remote originals from a proxy unless you need them.
