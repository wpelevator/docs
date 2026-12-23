# Release from a script

Add changesets, check a branch for missing ones, version the packages and tag the releases with the library functions or the ChangesetRelease class.

A release has four steps, and each one is a function: `addChangeset()` records a change, `getChangesetStatus()` checks a branch, `versionChangesets()` applies the changesets, and `tagChangesets()` tags the release once the versioned files are committed.

After the version step of the [overview](./index.md) is committed, this `tag.js` tags the release:

```js
import { tagChangesets } from '@wpelevator/changesets';

const { tags } = await tagChangesets( { cwd: process.cwd() } );

for ( const tag of tags ) {
	console.log( `${ tag.title }: ${ tag.created ? 'created' : 'exists' }` );
	console.log( tag.notes );
}
```

```text
1.5.0: created
- Add a settings page.
```

The repository has the tag `v1.5.0`: a single root project tags `v{version}` by default. The notes are the `CHANGELOG.md` section of the version, ready for the body of a GitHub Release.

## Check a branch for a missing changeset

`getChangesetStatus()` lists the packages with files changed since a ref and the ones among them without a changeset. With `uncommitted: true` it also reads the working tree, as before adding a changeset. After a change to `my-plugin.php`:

```js
import { getChangesetStatus } from '@wpelevator/changesets';

const { changedPackages, missingChangesets } = await getChangesetStatus( {
	cwd: process.cwd(),
	since: 'v1.5.0',
	uncommitted: true,
} );

console.log( { changedPackages, missingChangesets } );
```

```text
{
  changedPackages: [ 'my-plugin' ],
  missingChangesets: [ 'my-plugin' ]
}
```

Fail the pull request check when `missingChangesets` isn't empty. Without `since`, the status compares with `<remote>/<baseBranch>` of the config, or lists only the pending releases when there's no `baseBranch`.

## Run several steps on one repository

`ChangesetRelease` has a method for each step and binds the repository and the Git runner to them. Each call reads the config, the packages and the pending changesets again, so one instance can version and then tag:

```js
import { ChangesetRelease } from '@wpelevator/changesets';

const release = new ChangesetRelease( { cwd: process.cwd() } );

const { missingChangesets } = await release.getStatus( { since: 'origin/main' } );
const { releases } = await release.version( { dryRun: true } );
const { tags } = await release.tag( { dryRun: true } );
```

It also has `add()`, `getPlan()`, which lists the pending releases without changing files, `getPackages()`, which lists the packages with their current versions, and `getConfiguredPackages()`, which lists every package of the config with its package group, including the groups without a version. The functions `addChangeset()`, `getChangesetStatus()`, `versionChangesets()`, `tagChangesets()`, `getChangesetReleasePlan()`, `getChangesetPackages()` and `getConfiguredPackages()` create an instance and call its method.

## Options

Every function and the `ChangesetRelease` constructor take the repository options:

| Option | Default | What it sets |
|---|---|---|
| `cwd` | required | The repository root. |
| `configFile` | `wp-release.config.js`, `.mjs` or `.cjs` in `cwd` | The config file, relative to `cwd`. An explicit file that doesn't load fails instead of falling back to detection. |
| `tagFormat` | the `tagFormat` of the config | A tag format that replaces the one of the config. |
| `singleProject` | detected | Settings for a repository without a config file; see [single projects](./configuration.md#single-projects). Fails when a config file exists. |
| `loadConfig` | `loadChangesetConfig()` | A function that loads the config, for tools that add their own settings; see [add your own settings](./configuration.md#add-your-own-settings). |
| `optionNames` | the library names | How error messages name the config and the options, for a tool that sets them another way, like a command line; see [name the options in messages](./configuration.md#name-the-options-in-messages). |
| `git` | spawns `git` | The function that runs Git, a `GitRunner`, so that tests can replace it. |

`addChangeset()` and `add()`:

| Option | What it sets |
|---|---|
| `packages` | The bump of each package, like `{ 'my-plugin': 'minor' }`, by package name or path under the root. Empty for a change that needs no release. |
| `summary` | The release note. |
| `name` | The file name without `.md`, random by default. |

`versionChangesets()` and `version()`:

| Option | Default | What it sets |
|---|---|---|
| `dryRun` | `false` | Plan the releases without changing files. |
| `date` | today, in UTC | The date of the changelog heading, like `2026-12-06`. |
| `packages` | all | Version only these packages, by name or path, and leave the other changesets pending. |
| `dependents` | `true` | Whether the selected packages release their dependents. |
| `prerelease` | none | Release pre-releases with this identifier, like `rc` or `rc.2`. Without a number, it's one above the highest existing tag. |
| `snapshot` | none | Release snapshots with this identifier and the UTC time, like `1.5.0-pr-251.20261012183005`, for builds that aren't committed. |
| `snapshotTime` | now | The time of a snapshot. |

The result has the applied `changesets`, the `releases` with their `package`, `bump`, `currentVersion`, `nextVersion`, `changesets` and `changelog`, the `date`, and `changed`, which is false when there was nothing to release. Pre-releases and snapshots keep the readme `Stable tag` at the last stable version. The [pre-release guide of wp-release](https://wpelevator.github.io/docs/js/wp-release/latest/prereleases.html) explains the numbering.

`getChangesetStatus()` and `getStatus()`:

| Option | Default | What it sets |
|---|---|---|
| `since` | `<remote>/<baseBranch>` of the config | The ref to compare with. |
| `uncommitted` | `false` | Include the uncommitted and untracked files. |

The result has the base ref as `since`, the pending `changesets` and `releases`, `changedPackages`, the changed files of each package in `changedPackageFiles`, `missingChangesets` and `warnings`.

`tagChangesets()` and `tag()`:

| Option | Default | What it sets |
|---|---|---|
| `dryRun` | `false` | Compute the tags and notes without creating tags. |
| `untagged` | `false` | List only the releases without a tag, without creating any. Can't be combined with `push`. |
| `push` | `false` | Push the created tags to the `remote` of the config, `origin` by default. |
| `since` | none | Tag only the packages with files changed since this ref, like the merge base of a release pull request. |
| `packages` | all | Tag only these packages, by name or path. |
| `version` | none | The version that the one package in `packages`, or the only package, must have; it fails for another version. A package versioned by its Git tags gets this version, or else the newest version of its `CHANGELOG.md`. |
| `releaseTitle` | the `releaseTitle` of the config | A title template with `{name}`, `{path}`, `{version}` and `{tag}`. |

Each entry of `tags` has the `package`, `version`, `tag`, `title`, `previousTag`, whether it's a `prerelease`, whether it already `exists` or was `created`, and the release `notes`.

## Next steps

- [Configure packages](./configuration.md) for a monorepo.
- Run the same steps from a terminal or GitHub Actions with the [`changeset` commands of wp-release](https://wpelevator.github.io/docs/js/wp-release/latest/changesets.html).
