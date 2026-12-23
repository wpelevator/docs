# changesets

Record changesets, then version packages, write changelogs and tag releases from a script, in single projects and monorepos.

Release WordPress plugins and themes, Composer packages, npm packages and projects in other languages from changeset files, with `npx changesets` or in your own scripts. It reads and writes the `.changeset/*.md` files of `@changesets/cli`, but where `@changesets/cli` versions `package.json`, this library writes each release to every file that holds the version:

- `package.json` and `composer.json`;
- the `Version` header of a plugin's main file or a theme's `style.css`;
- the readme `Stable tag`, which keeps the last stable version for a pre-release;
- PHP constants, set with `define()` or `const`;
- any other file or source, with [`fileVersion()` and `customVersion()`](./cli.md#write-the-version-into-a-file);
- and, for packages without a version file, it reads the version from their Git tags.

In a monorepo, it re-releases the dependents of a released package, the packages that bundle it, and updates their declared dependency. Callbacks in the config handle what differs between projects: `nextVersion` for versions outside SemVer, `changelogEntry` for the changelog entries, `dependents.changelog`, `dependents.dependency.find` and `dependents.dependency.update` for the dependents, and `releaseTitle` and `releaseNotes` for the tags.

What it doesn't do:

- Its [command line](./cli.md) covers releases only. For builds, ZIPs and deploys, use the `changeset` commands of [`@wpelevator/wp-release`](https://wpelevator.github.io/docs/js/wp-release/latest/changesets.html), which call this library.
- It doesn't publish to npm or create GitHub Releases. `tagChangesets()` creates the tags and returns the title and notes of each release, for the step of your workflow that publishes it.
- It's ESM only and needs Node.js 22.12 or later and Git.

Coming from `@changesets/cli`? See [Coming from @changesets/cli](./coming-from-changesets.md) for the commands, the config and the file format.

In a plugin repository with `Version: 1.4.2` in `my-plugin.php`, `Stable tag: 1.4.2` in `readme.txt` and no config file, this `release.js` records a changeset and applies it:

```js
import { addChangeset, versionChangesets } from '@wpelevator/changesets';

// Without a config file, the package is named after the checkout directory,
// so name it to keep the example working in any clone.
const repository = {
	cwd: process.cwd(),
	singleProject: { projectName: 'my-plugin' },
};

await addChangeset( {
	...repository,
	packages: { 'my-plugin': 'minor' },
	summary: 'Add a settings page.',
} );

const { releases } = await versionChangesets( repository );

for ( const release of releases ) {
	console.log(
		`${ release.package.name }: ${ release.currentVersion } → ${ release.nextVersion }`
	);
	console.log( release.changelog );
}
```

```sh
node release.js
```

```text
my-plugin: 1.4.2 → 1.5.0
- Add a settings page.
```

The plugin header and the readme now say `1.5.0`, the changeset file is gone, and `CHANGELOG.md` has the entry:

```text
## 1.5.0 (<date>)

- Add a settings page.
```

## What it does

- **Records changesets** in the Markdown format of [Changesets](https://github.com/changesets/changesets): the packages, their `patch`, `minor` or `major` bump and a release note, and checks a branch for a missing one.
- **Versions packages** from their changesets: it bumps every configured version file, writes the changelogs, deletes the applied changesets, and puts every file back when a step fails.
- **Tags releases** with their title and release notes.
- **Releases monorepos**, with package globs and a tag format.
- **Pre-releases and snapshots**, like `1.5.0-rc.1` and `1.5.0-pr-251.20261012183005`.

Without a config file it detects a single root project, as above. A repository with several packages describes them in `wp-release.config.js`, the same file that the `wp-release` command line reads.

## Install

```bash
npm install --save-dev @wpelevator/changesets
```

Requires Node.js 22.12 or later and Git. Its only dependency is `semver`.

To run the release from a terminal, see [Release from the command line](./cli.md).

## Guides

- [Release from the command line](./cli.md): `npx changesets`, its config and custom version files.
- [Release from a script](./release-from-a-script.md): add, check, version and tag, with every option.
- [Coming from @changesets/cli](./coming-from-changesets.md): the commands, config keys and files of `@changesets/cli`, and what differs.
- [Configure packages](./configuration.md): monorepos, version files, dependents, and tools that add their own settings.
- [API reference](./api.md): every export, grouped by task, and the errors.
