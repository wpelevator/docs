# Release from the command line

Release a project from the terminal with npx changesets, a JavaScript config and your own version files.

`npx changesets` records release notes, bumps the version, writes the changelog and tags the release of a project that has Node.js, whatever language it's written in.

```sh
npm install --save-dev @wpelevator/changesets
npx changesets init
npx changesets add --bump minor --summary "Add CSV export."
```

```text
Created changesets.config.mjs.
Created /home/me/my-app/.changeset/<id>.md.
```

The config that `init` writes reads the current version from the newest Git tag like `v1.2.0`. Commit the config and the changeset, then apply it:

```sh
npx changesets version
```

```text
my-app: 1.2.0 → 1.3.0 (minor)
```

`CHANGELOG.md` has the entry and the changeset file is gone. Commit both, then create the tag:

```sh
npx changesets tag
```

```text
created v1.3.0
```

Install the package before you run `npx changesets`. In a project without it, `npx` downloads a different npm package that has the name `changesets`.

## Write the version into a file

Use `fileVersion()` with the file and an expression whose first group matches the version. Here a `VERSION` file holds it:

```js
// changesets.config.mjs
import { defineConfig, fileVersion } from '@wpelevator/changesets';

const version = fileVersion( { file: 'VERSION', pattern: /^(\S+)/ } );

export default defineConfig( {
	tagFormat: 'v{version}',
	packages: [
		{ glob: '.', id: 'my-app', version: { from: version, to: [ version ] } },
	],
} );
```

`from` is where the current version is read, and `to` lists every file that gets the next one. For other formats, such as `/^version = "(.+)"/m` for a TOML file, change the file and the expression.

## Resolve the version with your own code

`customVersion()` takes a `read` function, and a `write` function when it's a target. Call `remember()` with each file before you write it, so that a failed run restores it:

```js
import { readFile, writeFile } from 'node:fs/promises';
import { join } from 'node:path';
import { customVersion } from '@wpelevator/changesets';

const release = customVersion( {
	async read( { directory } ) {
		const contents = await readFile( join( directory, 'release.json' ), 'utf8' );

		return JSON.parse( contents ).release;
	},
	async write( { directory, version, remember } ) {
		const file = join( directory, 'release.json' );

		await remember( file );
		await writeFile( file, `${ JSON.stringify( { release: version } ) }\n` );
	},
} );
```

Both get the package `directory`, `name` and `path`. Only files passed to `remember()` are restored.

## Require a changeset in pull requests

```sh
npx changesets status --since main
```

```text
Changed package "my-app" has no changeset.
```

The command exits with `2`. A change that needs no release gets an empty changeset from `npx changesets add --empty`. In CI, fetch the base branch with its history and pass it, like `--since origin/main`.

## Reference

The command line reads `changesets.config.js`, `.mjs` or `.cjs` in the working directory, or the file of `--config`. It doesn't read `wp-release.config.*` and doesn't detect a project without a config. The keys are those of [Configure packages](./configuration.md).

| Command | Options |
|---|---|
| `init` | None. Writes `changesets.config.mjs` and fails when it exists. |
| `add` | `--package <name>` and `--bump <patch\|minor\|major>` in pairs, `--summary <text>`, `--empty`, `--name <file name>`. |
| `status` | `--since <ref>`, `<remote>/<baseBranch>` of the config by default. |
| `version` | `--dry-run`, `--package <name>`, `--date <YYYY-MM-DD>` (today), `--prerelease <id>`, `--snapshot <id>`. |
| `tag` | `--dry-run`, `--push`, `--package <name>`, `--version <version>`, `--untagged`, `--since <ref>`. |

Every command but `init` takes `--config <path>` and `--json`, which prints the result as JSON. `add` with a single `--bump` and no `--package` releases the only package. In a terminal, `add` without `--bump` or `--empty` asks for the bump of each package and the release note. `--summary` is needed with `--bump`.

The exit status is `0` on success, `1` on an error and `2` when `status` finds a changed package without a changeset.

## Next steps

- [Configure packages](./configuration.md) for monorepos and tag formats.
- [Release from a script](./release-from-a-script.md) to call the same functions from your own code.
