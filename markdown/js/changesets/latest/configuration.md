# Configure packages

Describe the packages of a monorepo, their version files, tags and dependents in a config file, and add your own settings to it from a tool.

A repository with several packages describes them in a config file. In this monorepo, `@me/cli` depends on `@me/core` with `"@me/core": "1.2.0"`, and `release.config.js` finds both packages and re-releases the dependents of a package:

```js
import { defineConfig, packageJsonVersion } from '@wpelevator/changesets';

export default defineConfig( {
	packages: [
		{
			glob: 'packages/*',
			idFrom: 'package.json#name',
			version: { from: packageJsonVersion(), to: [ packageJsonVersion() ] },
		},
	],
	dependents: { bump: 'patch' },
} );
```

With a pending `minor` changeset for `@me/core`, this `plan.js` lists the releases:

```js
import { getChangesetReleasePlan } from '@wpelevator/changesets';

const plan = await getChangesetReleasePlan( {
	cwd: process.cwd(),
	configFile: 'release.config.js',
} );

for ( const release of plan.releases ) {
	console.log(
		`${ release.package.name }: ${ release.currentVersion } → ${
			release.nextVersion
		} (${ release.bump }${
			release.sources ? `, bundles ${ release.sources }` : ''
		})`
	);
}
```

```text
@me/core: 1.2.0 → 1.3.0 (minor)
@me/cli: 0.4.0 → 0.4.1 (patch, bundles @me/core)
```

`@me/cli` releases too, because `1.3.0` is outside its declared range `1.2.0`, and versioning rewrites its dependency to `1.3.0`.

## The config file

Without a `configFile` option, the functions read `wp-release.config.js`, `.mjs` or `.cjs` in the repository root, in that order, so a repository that uses the [`wp-release` command line](https://wpelevator.github.io/docs/js/wp-release/latest/monorepo-releases.html) has one config file for both. The file default-exports the config, as an ES module or with `module.exports`. `defineConfig()` returns the config as it is and adds type checking in editors.

`loadChangesetConfig( { cwd, configFile } )` loads and checks a config file the same way, and returns `{ config, file }`, or `undefined` when there's no file. It fails with a `ValidationError` that names the file and the setting for an invalid config. It takes `configFiles`, a list of file names to look for instead of `DEFAULT_CONFIG_FILES`.

## Config reference

Only `packages` is required.

| Key | Default | What it sets |
|---|---|---|
| `packages` | required | The package groups to discover and release. |
| `root` | `.` | The directory that package globs and `{path}` are relative to. |
| `tagFormat` | `{path}/{version}` | The release tag, with `{name}`, `{path}` and `{version}`. A package at the root has an empty `{path}`, so its tag is the version. |
| `releaseTitle` | `{name}@{version}`, or the version for a package at the root | The title of a release: a template with `{name}`, `{path}`, `{version}` and `{tag}`, or a callback. |
| `releaseNotes` | the changelog section, or the commits without one | A callback that formats the release notes of a tag. It gets the `package`, `version`, `tag`, `previousTag`, `changelog`, `commits` and the default `notes`. |
| `changelogEntry` | the summary | A callback that formats the `CHANGELOG.md` entry of a changeset. It gets the `package`, the `changeset` and the `commit` that added it. |
| `nextVersion` | a SemVer bump | A callback that calculates the next version, for example of a four-part version. |
| `readmeChangelog` | `false` | Whether the `== Changelog ==` section of a plugin readme gets the entries too. |
| `changelogInsertAfter` | none | A literal marker in `CHANGELOG.md` that new entries go after. |
| `changesets` | `.changeset` | The changeset directory. |
| `baseBranch` | none | The branch that the status compares with. |
| `remote` | `origin` | The remote of the base branch, and where tags are pushed. |
| `dependents` | none | Packages that re-release when a package that they bundle releases. |

Each entry of `packages` is a group of package directories with the same release settings:

| Key | What it sets |
|---|---|
| `glob` | The package directories, like `plugins/*`, with `*` and `?` inside a path segment and `**` for any number of segments, or `.` for the root. |
| `exclude` | Package paths or globs to leave out. |
| `id` | The name of the package in changesets, for a group with exactly one package. |
| `idFrom` | Where the name comes from: `path` (the default), `package.json#name` or `composer.json#name`. |
| `version` | Where the version is read from (`from`) and the files that get the next version (`to`). A group without it isn't released with changesets, and `getConfiguredPackages()` still lists its packages. |

## Version files

`version.from` and `version.to` take these helpers:

| Helper | Version in |
|---|---|
| `packageJsonVersion( { file } )` | `package.json`, or `file`. |
| `composerJsonVersion( { file, ifPresent } )` | `composer.json`. With `ifPresent: true`, the default, a manifest without a `version` is left as it is. |
| `wordpressPluginVersion( { file } )` | The `Version` header of the main plugin file: the top-level `.php` file with a `Plugin Name` header. |
| `wordpressThemeVersion( { file } )` | The `Version` header of `style.css`. |
| `wordpressStableTag( { file, ifPresent } )` | The `Stable tag` of `readme.txt` or `readme.md`. Pre-releases and snapshots leave it at the last stable version. `ifPresent: true` skips a missing readme. |
| `phpConstantVersion( { file, constant } )` | A PHP `define()` or `const`. |
| `gitTagVersion( { pattern, initialVersion } )` | The newest Git tag that matches `pattern`, `{path}/{version}` by default. A source only, for packages without a version file. `initialVersion` is the current version before the first tag, and `tag` creates no tag until a release is versioned. |
| `fileVersion( { file, pattern } )` | The first group of the expression `pattern` in any text file. |
| `customVersion( { read, write } )` | Whatever your [`read` and `write` functions](./cli.md#resolve-the-version-with-your-own-code) return and write. A target needs `write`. |

## Dependents

`dependents` re-releases the packages that depend on a released package, so that their build bundles the new version:

| Key | Default | What it sets |
|---|---|---|
| `bump` | `patch` | The bump of a dependent without its own changeset. |
| `when` | `out-of-range` | Release dependents when the next version is outside their declared range, or `always`. |
| `sections` | `dependencies` and `optionalDependencies` | The `package.json` sections to read: also `peerDependencies` and `devDependencies`. |
| `exclude` | none | Packages never re-released as dependents. |
| `follow` | none | Dependents that take the version of the package that they bundle instead of a bump. |
| `dependency` | the npm lookup | `find` and `update` callbacks for dependencies that other manifests declare, like `composer.json`. |
| `changelog` | `Bundle <source> <version>.`, with the part of the source name after the last `/` | A callback that writes the changelog entry of a dependent. |

The [monorepo guide of wp-release](https://wpelevator.github.io/docs/js/wp-release/latest/monorepo-releases.html#re-release-packages-that-bundle-a-package) covers the range rule and the callbacks with examples.

## Single projects

Without a config file, the functions detect a root project and release it with the tag `v{version}`. They read, in the repository root:

- a `.php` file with a `Plugin Name` header, and the `Stable tag` of `readme.txt` or `readme.md` as a second target;
- a `style.css` with a `Theme Name` header;
- a `package.json` or `composer.json` with a `version`.

More than one of them fails with "Cannot choose among multiple root version sources", and a `package.json` with `workspaces` asks for a config. The `singleProject` option replaces the detection:

| Setting | What it sets |
|---|---|
| `versions` | The version descriptors, from the helpers above. |
| `versionFrom` | Which descriptor is the source when there are several: the kind, like `wordpress-plugin`, optionally with `:<file>`, or `:<file>#<constant>` for a PHP constant. The kinds are the keys of `VERSION_KINDS`. |
| `projectName` | The name of the package, instead of the manifest name or the directory name. |
| `baseBranch`, `remote`, `changesets`, `readmeChangelog`, `changelogInsertAfter` | The same settings as the config. |

`resolveSingleProjectConfig( cwd, singleProject )` returns the config that the functions would use, or `undefined` when nothing is detected.

## Add your own settings

A tool can add settings to the config and its package groups, like wp-release adds deploy targets. The engine ignores keys that it doesn't know. Pass a `loadConfig` function that checks them with the `validate` option of `loadChangesetConfig()`. The validator runs after the engine has checked its own settings and applied the `tagFormat` option, and gets the config, the file and the label of the config in messages. A `ValidationError` that it throws rejects the release functions as it is, with its `problems`:

```js
import {
	ChangesetRelease,
	ValidationError,
	loadChangesetConfig,
} from '@wpelevator/changesets';

// A tool that adds a `publish` setting to each package group.
const loadConfig = ( input ) =>
	loadChangesetConfig( {
		...input,
		configFiles: [ 'release.config.js' ],
		validate: ( config, file, label ) => {
			config.packages.forEach( ( group, index ) => {
				if (
					undefined !== group.publish &&
					'boolean' !== typeof group.publish
				) {
					throw new ValidationError(
						`${ label } ${ file }.packages[${ index }].publish must be a boolean.`
					);
				}
			} );
		},
	} );

const release = new ChangesetRelease( { cwd: process.cwd(), loadConfig } );

console.log( ( await release.getPackages() ).map( ( pkg ) => pkg.name ) );
```

```text
[ '@me/cli', '@me/core' ]
```

With `publish: 'yes'` in the group, `getPackages()` rejects with:

```text
ValidationError: changeset config /home/me/monorepo/release.config.js.packages[0].publish must be a boolean.
```

`loadChangesetConfig()` also takes `configFiles`, the file names to look up in `cwd` in order, `wp-release.config.js`, `.mjs` and `.cjs` by default, so the defaults aren't read when you pass your own, and `label`, the name of the config in its messages, `changeset config` by default.

In TypeScript, pass the type of your config. `ChangesetConfig< Group >` takes the type of your package groups, which extends `ChangesetPackageGroup`. Then `loadChangesetConfig< Config >()` types the validator and the loaded config, and `ChangesetRelease< Config >`, with a `ChangesetConfigLoader< Config >`, returns the packages of `getConfiguredPackages()` with your group type. Keep the settings that you add optional, since a repository without a config file gets a detected config without them:

```ts
import {
	ChangesetRelease,
	ValidationError,
	loadChangesetConfig,
} from '@wpelevator/changesets';
import type {
	ChangesetConfig,
	ChangesetConfigLoader,
	ChangesetPackageGroup,
} from '@wpelevator/changesets';

interface PublishGroup extends ChangesetPackageGroup {
	publish?: boolean;
}

type PublishConfig = ChangesetConfig< PublishGroup >;

const loadConfig: ChangesetConfigLoader< PublishConfig > = ( input ) =>
	loadChangesetConfig< PublishConfig >( {
		...input,
		configFiles: [ 'release.config.js' ],
		// `group` is a PublishGroup here, but `publish` isn't checked yet.
		validate: ( config, file, label ) =>
			config.packages.forEach( ( group, index ) => {
				if ( ! [ undefined, true, false ].includes( group.publish ) ) {
					throw new ValidationError(
						`${ label } ${ file }.packages[${ index }].publish must be a boolean.`
					);
				}
			} ),
	} );

const release = new ChangesetRelease< PublishConfig >( {
	cwd: process.cwd(),
	loadConfig,
} );

for ( const pkg of await release.getConfiguredPackages() ) {
	console.log( pkg.name, pkg.group.publish );
}
```

```text
@me/cli true
@me/core true
```

## Name the options in messages

Error messages name the options of the library, like `singleProject.versions` or `dependents: false`. A tool that sets them another way, like the flags of a command line, passes its own names in the `optionNames` repository option, so that its users read the names that they typed:

| Name | Default | Example of wp-release |
|---|---|---|
| `config` | `changeset config` | `wp-release config` |
| `configFileName` | `wp-release.config.js` | `wp-release.config.js` |
| `configFile` | `configFile` | `--config <path>` |
| `versions` | `singleProject.versions` | `--version-*` |
| `versionFrom` | `singleProject.versionFrom` | `--version-from` |
| `noDependents` | `dependents: false` | `--no-dependents` |
| `releaseTitle` | `releaseTitle` | `--release-title` |

The `config` name is also the `label` that the release functions pass to `loadConfig`. `resolveSingleProjectConfig()` takes the names as its fourth argument.

## Next steps

- [Release from a script](./release-from-a-script.md) with this config.
- [API reference](./api.md).
