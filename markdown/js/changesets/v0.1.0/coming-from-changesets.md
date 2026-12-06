# Coming from @changesets/cli

Map the commands, config keys and files of @changesets/cli to the functions of @wpelevator/changesets and the wp-release changeset commands.

Keep your `.changeset` directory and your pending changesets: add a config file that names packages by their `package.json` name, and the functions read the files that `@changesets/cli` wrote.

| @changesets/cli | Library | Command line |
|---|---|---|
| `changeset` or `changeset add` | `addChangeset()` | `wp-release changeset add` |
| `changeset add --empty` | `addChangeset()` with `packages: {}` | `wp-release changeset add --empty` |
| `changeset status` | `getChangesetStatus()` | `wp-release changeset status` |
| `changeset version` | `versionChangesets()` | `wp-release changeset version` |
| `changeset version --snapshot <tag>` | `versionChangesets()` with `snapshot` | `wp-release changeset version --snapshot <id>` |
| `changeset pre enter <tag>`, then `changeset version` | `versionChangesets()` with `prerelease`, without a pre mode | `wp-release changeset version --prerelease <id>` |
| `changeset tag` | `tagChangesets()` | `wp-release changeset tag` |
| `changeset publish` | none: run `npm publish` after tagging | none |

The command line is the `changeset` command of [`@wpelevator/wp-release`](https://wpelevator.github.io/docs/js/wp-release/latest/changesets.html), which calls this library.

## Read your existing changesets

In a monorepo set up for `@changesets/cli`, with `@me/core` and `@me/cli` in `packages/`, a `.changeset/config.json`, its `README.md`, a pending `brave-dogs-sing.md` with `"@me/core": minor` and an empty `quiet-cats-nap.md` from `changeset add --empty`, add `wp-release.config.js`:

```js
import { defineConfig, packageJsonVersion } from '@wpelevator/changesets';

export default defineConfig( {
	baseBranch: 'main',
	packages: [
		{
			glob: 'packages/*',
			idFrom: 'package.json#name',
			version: { from: packageJsonVersion(), to: [ packageJsonVersion() ] },
		},
	],
} );
```

Then version with a `release.js`:

```js
import { versionChangesets } from '@wpelevator/changesets';

const { releases } = await versionChangesets( { cwd: process.cwd() } );

for ( const release of releases ) {
	console.log(
		`${ release.package.name }: ${ release.currentVersion } → ${ release.nextVersion }`
	);
}
```

```sh
node release.js
```

```text
@me/core: 1.0.0 → 1.1.0
```

Both changeset files are gone, and `config.json` and `README.md` are left alone. The new entry goes above the entries that `@changesets/cli` wrote in `packages/core/CHANGELOG.md`:

```text
# @me/core

## 1.1.0 (<date>)

- Add a retry option.

## 1.0.0

### Major Changes

- 1a2b3c4: First release.
```

Without `idFrom: 'package.json#name'`, packages are named by their path, like `packages/core`, and the run fails:

```text
ValidationError: Changeset brave-dogs-sing.md refers to unknown package "@me/core".
```

## The changeset files

The functions read every `.md` file of the changeset directory, `.changeset` by default, except the ones whose names start with `README`. Each file is the format of `@changesets/cli`:

- frontmatter between `---` lines, with one `name: bump` line for each package, where the name is bare, in double quotes or in single quotes, and the bump is `patch`, `minor` or `major`;
- the release note after the frontmatter.

Frontmatter without lines is an empty changeset, which releases nothing, and which `getChangesetStatus()` counts as the changeset of a branch that needs no release. The frontmatter is read line by line, not as YAML: a `none` bump, a comment or any other line fails with `Invalid package bump on line <n> of changeset <file>`. Other files in the directory, like `config.json` and the `pre.json` of a pre mode, aren't read.

`addChangeset()` writes the same format, with the names in double quotes.

## The config

The config is a JavaScript file, `wp-release.config.js`, `.mjs` or `.cjs`, instead of `.changeset/config.json`, and each package group says which files hold its version; see [Configure packages](./configuration.md).

| `.changeset/config.json` | `wp-release.config.js` |
|---|---|
| `baseBranch` | `baseBranch`, with `remote`, `origin` by default. |
| `changelog` | `changelogEntry`, a callback that formats the entry of each changeset, and `releaseNotes` for the notes of a tag. |
| `updateInternalDependencies` | No match. `dependents` re-releases the packages that depend on a released package when its next version is outside their declared range, or always, and updates their range. |
| `ignore` | `exclude` of a package group leaves the package out. |
| `fixed`, `linked` | None. |
| `access`, `commit`, `privatePackages` | None: the functions don't publish or commit. |

The changelog differs too. Each version heading has the date, like `## 1.1.0 (2026-12-06)`, and the entries are one list, without the `### Minor Changes` groups and the commit hashes. A `changelogEntry` callback can add a link to the commit that added each changeset.

## Next steps

- [Release from a script](./release-from-a-script.md): add, check, version and tag.
- [Configure packages](./configuration.md): version files, dependents and the callbacks.
