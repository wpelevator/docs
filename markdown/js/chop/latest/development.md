# Development

Run the tests, lint and build of the chop package from the monorepo.

Run these from the repository root:

```bash
npm run test --workspace @wpelevator/chop
npm run lint --workspace @wpelevator/chop
npm run build --workspace @wpelevator/chop
npm run format --workspace @wpelevator/chop
docker compose run --rm --no-deps wordpress npm run test --workspace=@wpelevator/chop
```

To run the server from a checkout, use `npm start --workspace @wpelevator/chop -- --data ./uploads`.

The source runs directly with Node's type stripping through the `wpelevator-source` export condition, and `dist` is only for publishing. Tests are co-located `*.test.ts` files that use `node:test`. `src/test-fixtures.ts` creates temporary data directories and generates the images with sharp, so there are no binary fixtures.

## Source layout

Each file in `src/` has one job. `src/index.ts` lists the public API.

| Files | Job |
|---|---|
| `config.ts` | The `ChopSettings` type, the defaults, `createConfig()` and `configWarnings()` |
| `config-checks.ts` | Checks of plain values: integer ranges, widths, schemes, formats and the purge token |
| `config-origins.ts` | Checks of the origin URL, `originAuth` and `allowedHosts` |
| `config-s3.ts` | Checks of the S3 connection and of the cache and index locations |
| `config-env.ts` | `configFromEnv()`, which reads the `CHOP_*` and `AWS_*` variables |
| `errors.ts` | `ChopError`, its codes and the HTTP status of each code |
| `limiter.ts` | `createLimiter()`: the cap on concurrent work and the queue behind it |
| `handler.ts` | `createHandler()`: URL parsing, scheme match, purge and dispatch |
| `responses.ts` | Text, error and image responses, and the `If-None-Match` check |
| `variants.ts` | `createVariants()`: encodes, picks the format and caches the output |
| `variant-keys.ts` | Hashes of originals and variants, and the keys in a store |
| `variant-records.ts` | The records of sizes and choices, and the ETag of an output |
| `records.ts`, `store/` | The index of records, and the disk, S3 and guarded stores |
| `cache-admin.ts`, `cache-cli.ts` | Purge and prune of a store, and the `chop cache` command |
| `scheme*.ts`, `query.ts`, `paths.ts` | URL schemes, query parameters and safe paths |
| `pipeline.ts`, `geometry.ts`, `format.ts`, `encode.ts`, `source.ts`, `accept.ts`, `jpeg-quality.ts` | Image processing and format negotiation |
| `origins/index.ts`, `origins/local.ts`, `origins/types.ts` | The origin of a handler, and the data directory origin |
| `origins/http.ts` | `createHttpOrigin()`: the target of a reference and conditional downloads |
| `origins/http-types.ts` | The settings, request signer and error describer types of the HTTP origin |
| `origins/http-download.ts` | One guarded GET request: pinned addresses, no redirects, size and time limits |
| `origins/http-errors.ts` | Errors of upstream requests |
| `origins/http-validators.ts` | The ETag and `Last-Modified` validators of each URL |
| `origins/allowed-hosts.ts` | The allow-list of hosts, and the parsing and checks of source URLs |
| `origins/ssrf.ts` | Blocked address ranges and the checked DNS lookup |
| `origins/s3.ts`, `origins/sigv4.ts` | The S3 origin and its request signatures |
| `server.ts`, `cli.ts`, `bin/chop.ts` | The `node:http` server and the `chop` command |

Network and file write code stays in `server.ts`, `cli.ts`, `store/`, `origins/http-download.ts` and `origins/ssrf.ts`. A test in `handler.test.ts` checks that the other files of `src/` and `src/origins/` have none.

Imports point one way. `errors.ts` imports nothing, and `limiter.ts` only `errors.ts`. The `config-*.ts` files import only types from `config.ts`, which imports their checks. `origins/` and `store/` import only types from `config.ts`, plus `errors.ts`, `limiter.ts` and `paths.ts`, and never `handler.ts` or `variants.ts`. In `origins/`, the HTTP origin types live in `http-types.ts`, so `http-download.ts` doesn't import `http.ts`.
