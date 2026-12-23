# API reference

Every export of @wpelevator/changesets, grouped by task, and the errors that it throws.

Every export, grouped by task. The package is ESM only and ships its TypeScript types.

```js
import { versionChangesets } from '@wpelevator/changesets';
```

## Release

| Export | What it does |
|---|---|
| `addChangeset( input )` | Writes a changeset file and returns its path. |
| `getChangesetStatus( input )` | Lists the changed packages and the ones without a changeset. |
| `versionChangesets( input )` | Applies the pending changesets to the version files and changelogs. |
| `tagChangesets( input )` | Tags the versioned releases and returns their titles and notes. |
| `getChangesetReleasePlan( input )` | Lists the pending releases, or `undefined` without a config or a detected project. |
| `getChangesetPackages( input )` | Lists the released packages with their current versions. |
| `getConfiguredPackages( input )` | Lists every configured package with its package group. |
| `ChangesetRelease` | A class with a method for each of the above, bound to one repository. |

The options and results are in [Release from a script](./release-from-a-script.md).

## Configuration

| Export | What it does |
|---|---|
| `defineConfig( config )` | Returns the config, with type checking. |
| `loadChangesetConfig( input )` | Loads and checks a config file. |
| `DEFAULT_CONFIG_FILES` | The config file names looked up in the repository root. |
| `packageJsonVersion()`, `composerJsonVersion()`, `wordpressPluginVersion()`, `wordpressThemeVersion()`, `wordpressStableTag()`, `phpConstantVersion()`, `gitTagVersion()`, `fileVersion()`, `customVersion()` | The version descriptors of `version.from` and `version.to`. |
| `resolveSingleProjectConfig( cwd, options, tagFormat, optionNames )` | Returns the config of a repository without a config file. |
| `VERSION_KINDS` | The descriptor kinds that `versionFrom` accepts. |

The keys are in [Configure packages](./configuration.md).

## Changesets and changelogs

| Export | What it does |
|---|---|
| `CHANGESET_BUMPS` | `[ 'patch', 'minor', 'major' ]`. |
| `parseChangeset( contents, fileName )` | Parses a changeset file. |
| `formatChangeset( { packages, summary } )` | Formats a changeset file. |
| `getChangesetBump( changesets, name )` | Returns the largest bump of a package in a list of changesets. |
| `getNextVersion( version, bump )` | Returns the SemVer version after a bump. |
| `formatChangelogEntries( changesets )` | Formats the summaries of changesets as a Markdown list. |
| `formatChangelogList( entries )` | Formats entries as a Markdown list. |

## Packages, tags and versions

| Export | What it does |
|---|---|
| `formatTag( format, pkg, version )` | Formats a tag, or the tag prefix of a package with an empty version. |
| `formatTemplate( format, pkg, version )` | Fills in `{name}`, `{path}` and `{version}`. |
| `DEFAULT_TAG_FORMAT` | `{path}/{version}`. |
| `isVersion()`, `isPrerelease()`, `compareVersions()` | Check and sort versions, including the four-part versions of WordPress plugins. |
| `getPrereleaseVersion()`, `getSnapshotVersion()` | Number pre-releases and snapshots. |

## Errors

| Export | What it does |
|---|---|
| `ValidationError` | An invalid option or config, or a failed release check. |

Every function rejects with a `ValidationError` for an invalid option or config, an unknown package, a missing version or a version mismatch. It has `exitCode` `2`, for command lines, and `problems`, a list of failed checks with a `message` and an optional `file`, `line` and `title`. A failed versioning run puts every file that it changed back before it rejects. A failed Git command rejects with an error that has the command's `stderr`, with the credentials in URLs hidden.

The `git` option takes a function of the `GitRunner` type, which gets the arguments of a Git command as `GitCommandInput` and returns its `GitCommandOutput`, so that tests can replace Git.

## Internal entry

`@wpelevator/changesets/internal` exports the raw WordPress header and PHP constant readers, package discovery and the Git helpers that `@wpelevator/wp-release` reuses. It's for wp-release only and unstable: any release can change or remove its exports, including a patch release. Use the functions above in your own code.
