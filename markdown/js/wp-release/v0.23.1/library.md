# Library API

Run any wp-release command from a Node.js script and get its result as an object:

```js
import { execute } from '@wpelevator/wp-release';

const { exitCode, result } = await execute( 'zip', [], {
	cwd: '/home/me/my-plugin',
} );

console.log( exitCode, result );
```

```text
/home/me/my-plugin/my-plugin.1.4.2.zip
0 {
  zipPath: '/home/me/my-plugin/my-plugin.1.4.2.zip',
  files: 3,
  slug: 'my-plugin',
  version: '1.4.2'
}
```

`execute( name, args, context )` takes the command name, like `zip` or `changeset version`, the same arguments as the CLI and the working directory. It returns the exit code and the result that `--json` prints, and throws the error instead of printing it. Without a `logger` in the context, it prints like the CLI does, which printed the first line above: plain text on `stdout` and `stderr`, or workflow commands with `--log-format github` or `--ci`, and nothing but errors and warnings with `--quiet`. `--verbose` adds debug messages, and `--json` is as quiet as `--quiet`, because `execute()` returns the result instead of printing it. Pass a `logger` to write the output somewhere else. `run( args, io )` runs the CLI itself, with the command name as the first argument, and returns the exit code.

The rest of this page lists every export of `@wpelevator/wp-release`, grouped by job. Each one follows semantic versioning. The package is an ES module with TypeScript declarations, and CommonJS projects can load it with `require()` on Node.js 22.12 or later.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, dry run, no changes, or help |
| `1` | Unexpected failure, such as a failed svn or git command |
| `2` | Invalid options, failed release checks, an existing SVN tag, a Git tag that exists with another release, or files that don't match the checksums |
| `3` | Missing SVN credentials, or credentials that SVN rejected |

`run()` returns these codes, and the `exitCode` of a thrown `ValidationError` or `CredentialsError` is the code that the CLI exits with.

## Public API

| Job | Functions and constants | Types |
|---|---|---|
| Run the CLI | `run()`, `execute()` | `CliIo`, `InputStream`, `ExecuteContext`, `CommandResults`, `CommandName`, `CommandOutcome`, `ZipResult`, `BuildResult`, `ChecksumsResult`, `SignResult`, `KeygenResult`, `DeploySvnResult`, `PackageDeployOutcome`, `PackageDeployPlanItem`, `ChangesetAddResult`, `ChangesetStatusCommandResult`, `ChangesetVersionCommandResult`, `I18nCommandResult` |
| Write the output elsewhere | `Logger`, `TextWriter`, `GitHubActionsWriter` | `LogWriter`, `LogEntry`, `LogLevel`, `Annotation`, `LoggerOptions`, `OutputStream`, `SummaryBuilder`, `SummaryContext`, `TextWriterOptions`, `GitHubActionsWriterOptions` |
| Configure releases | `defineConfig()`, `loadChangesetConfig()`, `packageJsonVersion()`, `composerJsonVersion()`, `wordpressPluginVersion()`, `wordpressThemeVersion()`, `wordpressStableTag()`, `gitTagVersion()`, `phpConstantVersion()`, `wordpressCodec`, `sha256sumCodec` | `WpReleaseConfig`, `ChangesetConfig`, `ChangesetPackageGroup`, `PackageFilesConfig`, `PackageDeployConfig`, `GitDeployTarget`, `SvnDeployTarget`, `DeployTemplate`, `DeployTargetInput`, `DeployPackage`, `PackageVersionConfig`, `PackageVersionSource`, `PackageVersionTarget`, `PackageIdSource`, `NextVersionInput`, `ReleaseCommit`, `ReleaseTitleInput`, `ReleaseNotesInput`, `ChangelogEntryInput`, `DependentsChangelogInput`, `DependentsConfig`, `PackageJsonVersionOptions`, `ComposerJsonVersionOptions`, `WordPressVersionFileOptions`, `GitTagVersionOptions`, `PhpConstantVersionOptions`, `LoadChangesetConfigInput`, `IntegrityConfig`, `ManifestCodec` |
| Build a ZIP or a build directory | `zipPackage()`, `buildPackage()` | `ZipPackageInput`, `ZipPackageResult`, `BuildPackageInput`, `BuildPackageResult` |
| Select the distributed files | `resolveFileSelection()`, `loadFileRules()`, `selectFiles()` | `FileSelectionInput`, `FileSelection`, `FileRules` |
| Write and verify checksums | `createChecksums()`, `writeChecksums()`, `readChecksums()`, `verifyChecksums()`, `CHECKSUMS_EXTENSION` | `ChecksumsManifest`, `CreateChecksumsInput`, `VerifyChecksumsInput`, `ChecksumsComparison`, `ChecksumAlgorithm`, `PackageType` |
| Sign and verify files | `signFiles()`, `verifyFileSignature()`, `generateSigningKeyPair()`, `parseSigningKey()`, `parsePublicKey()`, `getPublicKey()`, `getSignaturePath()`, `SIGNING_KEY_ENV`, `SIGNATURE_FORMATS`, `DEFAULT_SIGNATURE_FORMAT` | `SignatureFormat`, `SignFilesInput`, `SignFilesResult` |
| Check versions | `readPackageMeta()`, `findVersionMismatches()` | `PackageMeta`, `ReadPackageMetaInput`, `ReadmeMeta`, `HeaderValues`, `FindVersionMismatchesInput`, `VersionCheckResult`, `VersionMismatch` |
| Deploy | `deploySvn()`, `deployGit()` | `DeployInput`, `DeployResult`, `SvnStatusEntry`, `SvnStatusType`, `GitDeployInput`, `GitDeployResult`, `DeployContext` |
| Release with changesets | `ChangesetRelease`, `addChangeset()`, `getChangesetStatus()`, `versionChangesets()`, `tagChangesets()`, `getChangesetReleasePlan()`, `getChangesetPackages()`, `getConfiguredPackages()` | `ChangesetRepository`, `ChangesetReleaseOptions`, `ChangesetAddOptions`, `ChangesetVersionOptions`, `ChangesetTagOptions`, `ChangesetStatusOptions`, `ChangesetStatusResult`, `ChangesetVersionInput`, `VersionChangesetsResult`, `ChangesetTagInput`, `ChangesetTagResult`, `ConfiguredDeployPackage`, `Changeset`, `ChangesetBump`, `ChangesetPackage`, `ChangesetPackages`, `ChangesetPackageType`, `PackageRelease`, `VersionedRelease`, `ChangesetReleasePlan`, `SingleProjectOptions` |
| Translations | `extractCatalog()`, `generatePackagePot()`, `validatePotDestinations()`, `resolveI18nPackages()`, `discoverI18nFiles()`, `compileTranslations()` | `ExtractCatalogInput`, `ExtractCatalogResult`, `PackagePotInput`, `PackagePotResult`, `I18nPackageInput`, `I18nPackage`, `CompileTranslationsInput`, `CompileTranslationsResult`, `Catalog`, `CatalogMessage`, `ExtractedMessage`, `SourceReference`, `I18nDiagnostic`, `ExtractionResult`, `CatalogResult`, `ParseSourceInput`, `I18nHeaders`, `I18nOptions`, `TranslatedCatalog`, `ScriptTranslationMap`, `ScriptTranslationOutput` |
| Handle errors | `ValidationError`, `CredentialsError`, `VersionMismatchError`, `SvnError`, `GitError` | `Problem` |

## Write the output elsewhere

`execute()`, `deploySvn()` and `deployGit()` write their progress and problems to a `Logger`. The default logger prints plain text, or workflow commands with `--log-format github`. To send the output elsewhere, like to a custom CI system, give them a `Logger` with your own `LogWriter`:

```js
import { Logger, execute } from '@wpelevator/wp-release';

const lines = [];
const logger = new Logger( {
	writer: {
		write: ( { level, message } ) => lines.push( `${ level }: ${ message }` ),
		startGroup: ( title ) => lines.push( `group: ${ title }` ),
		endGroup: () => undefined,
		summary: () => undefined,
	},
} );

await execute( 'zip', [], { cwd: '/home/me/my-plugin', logger } );

console.log( lines );
```

```text
[ 'info: /home/me/my-plugin/my-plugin.1.4.2.zip' ]
```

A `LogWriter` receives each message that passes the `quiet` and `verbose` filters of the `Logger` with its `level` (`debug`, `info`, `notice`, `warning` or `error`) and an optional file annotation. `TextWriter` and `GitHubActionsWriter` are the built-in writers, which you can wrap. A `Logger` passed in the context is used as it is: the `--quiet`, `--verbose`, `--log-format` and `--ci` options in the arguments only build the default logger.

## Configure releases

`defineConfig()` and the version helpers write `wp-release.config.js`, as in [Release a monorepo](monorepo-releases.md) and [Configuration](configuration.md). `loadChangesetConfig( { cwd } )` reads it and checks the `files`, `deploy`, `i18n` and `integrity` settings that wp-release adds to the config of the changeset engine. `wordpressCodec` and `sha256sumCodec` are the built-in checksums manifest formats, for a custom `integrity.codec` that wraps one of them.

## Build a ZIP

```js
import { resolveFileSelection, zipPackage } from '@wpelevator/wp-release';

const result = await zipPackage( {
	sourceDir: 'my-plugin',
	selection: resolveFileSelection( {
		cwd: process.cwd(),
		sourceDir: 'my-plugin',
	} ),
	zipPath: 'out/my-plugin.1.4.2.zip',
	rootFolder: 'my-plugin',
	slug: 'my-plugin',
	version: '1.4.2',
	checksums: true,
} );

console.log( result );
```

```text
{
  zipPath: 'out/my-plugin.1.4.2.zip',
  checksumsPath: '/home/me/out/my-plugin.1.4.2.checksums.json',
  files: 3
}
```

`zipPackage()` writes the same ZIP as [`zip`](build-a-zip.md), with the optional checksums manifest, embedded manifest and manifest signatures of its `checksums`, `embedChecksums`, `integrity` and `signChecksums` options. `buildPackage()` copies the same files to a directory, like [`build`](build-a-zip.md). `resolveFileSelection()` applies the defaults of the `--distignore`, `--no-distignore`, `--exclude` and `--exclude-gitattributes` options, `loadFileRules()` reads the ignore file into a gitignore matcher, and `selectFiles( dir, rules )` lists the files that it doesn't ignore.

## Write and verify checksums

```js
import {
	createChecksums,
	loadFileRules,
	readChecksums,
	resolveFileSelection,
	verifyChecksums,
	writeChecksums,
} from '@wpelevator/wp-release';

const rules = await loadFileRules(
	resolveFileSelection( { cwd: process.cwd(), sourceDir: 'my-plugin' } )
);
const manifest = await createChecksums( {
	sourceDir: 'my-plugin',
	rules,
	slug: 'my-plugin',
	version: '1.4.2',
} );

await writeChecksums( 'out/manifest.checksums.json', manifest );

const { valid, changed, missing, extra } = await verifyChecksums( {
	sourceDir: 'my-plugin',
	manifest: await readChecksums( 'out/manifest.checksums.json' ),
	rules,
} );

console.log( { valid, changed, missing, extra } );
```

```text
{ valid: true, changed: [], missing: [], extra: [] }
```

The manifest uses the WordPress.org plugin checksums format, like [`checksums`](checksums.md). Hashing, the other manifest formats and the comparison of plain hash maps are in [`@wpelevator/checksums`](https://www.npmjs.com/package/@wpelevator/checksums).

## Sign and verify files

```js
import {
	generateSigningKeyPair,
	getSignaturePath,
	parsePublicKey,
	signFiles,
	verifyFileSignature,
} from '@wpelevator/wp-release';

const { privateKey, publicKey } = generateSigningKeyPair();
const zip = 'out/my-plugin.1.4.2.zip';
const { signatures } = await signFiles( {
	paths: [ `${ process.cwd() }/${ zip }` ],
	key: privateKey,
} );

console.log(
	signatures.length,
	await verifyFileSignature( zip, getSignaturePath( zip ), parsePublicKey( publicKey ) )
);
```

```text
1 true
```

`signFiles()` reads the key from `WP_RELEASE_SIGNING_KEY` (`SIGNING_KEY_ENV`) when the input has no `key`, writes the WordPress `.sig` by default and the other `SIGNATURE_FORMATS` on request, and reports invalid input as a `ValidationError` with the original error as its `cause`. `verifyFileSignature()` returns whether a signature matches. See [Sign releases](signing.md) for the formats. The bytes-first functions, the minisign and OpenSSH helpers and the error guards are in [`@wpelevator/signatures`](https://www.npmjs.com/package/@wpelevator/signatures).

## Check versions

```js
import { findVersionMismatches, readPackageMeta } from '@wpelevator/wp-release';

const meta = await readPackageMeta( { dir: 'my-plugin', slug: 'my-plugin' } );
const { version, mismatches } = await findVersionMismatches( {
	sourceDir: 'my-plugin',
	meta,
	slug: 'my-plugin',
} );

console.log( version, mismatches );
```

```text
1.4.2 [
  {
    source: 'Stable tag',
    file: 'readme.txt',
    line: 2,
    actual: '1.4.1',
    message: 'Stable tag in readme.txt is 1.4.1, expected 1.4.2.'
  }
]
```

`findVersionMismatches()` compares the `Version` header with the readme `Stable tag`, the PHP constants in `constants` and the Git tag in `gitTag`, like [`version-check`](version-check.md). It returns every mismatch instead of throwing.

## Deploy

`deployGit()` releases a directory to a Git repository, like [`deploy git`](deploy-git.md). This one releases `packages/my-plugin` of a monorepo to a local bare repository, which needs no network (`git init --bare --initial-branch=main /home/me/my-plugin.git` creates it). Run it in the monorepo, a Git repository with `packages/my-plugin` committed:

```js
import { deployGit } from '@wpelevator/wp-release';

const input = {
	sourceDir: 'packages/my-plugin',
	gitUrl: 'file:///home/me/my-plugin.git',
	branch: 'main',
	tag: '1.2.0',
	splitPrefix: 'packages/my-plugin',
};

console.log( await deployGit( input ) );
console.log( await deployGit( input ) );
```

```text
Deploying /home/me/monorepo/packages/my-plugin to file:///home/me/my-plugin.git
Created release <release commit>.
Pushed <release commit> to refs/heads/main, refs/tags/1.2.0.
{
  revision: '<release commit>',
  previous: null,
  created: true,
  outdated: false,
  planned: [ 'refs/heads/main', 'refs/tags/1.2.0' ],
  pushed: [ 'refs/heads/main', 'refs/tags/1.2.0' ],
  files: 2
}
Deploying /home/me/monorepo/packages/my-plugin to file:///home/me/my-plugin.git
Tag 1.2.0 already has these files, nothing to push.
No changes to push.
{
  revision: '<release commit>',
  previous: '<release commit>',
  created: false,
  outdated: false,
  planned: [],
  pushed: [],
  files: 2
}
```

The second call changes nothing, because the release has the same files. With `dryRun: true`, `planned` lists the refs that a call would write and `pushed` stays empty.

`deploySvn()` deploys a plugin to the WordPress.org plugin repository, like [`deploy svn`](deploy-svn.md). A dry run needs no credentials. This one checks out a local repository with `trunk/` and `tags/` (`svnadmin create /home/me/svn-repo`, then `svn mkdir` for the two directories), previews the release of `dist/`, and passes a quiet `Logger` so that only the result prints:

```js
import { Logger, deploySvn } from '@wpelevator/wp-release';

const result = await deploySvn(
	{
		slug: 'my-plugin',
		sourceDir: 'dist',
		svnUrl: 'file:///home/me/svn-repo',
		trunk: true,
		svnTag: '1.2.0',
		dryRun: true,
	},
	{ logger: new Logger( { quiet: true } ) }
);

console.log( result );
```

```text
{
  committed: false,
  revision: null,
  version: '1.2.0',
  changes: [
    { status: 'added', path: 'tags/1.2.0' },
    { status: 'added', path: 'tags/1.2.0/my-plugin.php' },
    { status: 'added', path: 'tags/1.2.0/readme.txt' },
    { status: 'added', path: 'trunk/my-plugin.php' },
    { status: 'added', path: 'trunk/readme.txt' }
  ]
}
```

Without `dryRun`, the same call commits and returns `committed: true` with the `revision`. Without `svnUrl`, `deploySvn()` uses the WordPress.org repository of the `slug`.

`deploySvn()` and `deployGit()` take the options of `deploy svn` and `deploy git` in camelCase, with the same defaults and checks, and log their progress like the CLI. They reject invalid options with a `ValidationError` before they run svn or git. `deploySvn()` throws a `CredentialsError` when it commits to a repository that isn't a `file://` URL without `svnUsername` and `svnPassword` (or `SVN_USERNAME` and `SVN_PASSWORD`), which a dry run never does, and an `SvnError` with exit code `3` when SVN rejects the credentials. The `deployGit()` result has `outdated` when the branch wasn't moved for older source history, the refs to write in `planned` and the refs that were pushed in `pushed`. To deploy the packages of `wp-release.config.js`, run `execute( 'deploy git', [ '--release-ref', ref ], { cwd } )`, or add `--list` to get the deploys that the ref makes as `result.packages`.

## Release with changesets

Changeset releases come from [`@wpelevator/changesets`](https://wpelevator.github.io/docs/js/changesets/latest/), the changeset engine that `@wpelevator/wp-release` depends on:

```js
import { ChangesetRelease } from '@wpelevator/wp-release';

const release = new ChangesetRelease( { cwd: process.cwd() } );

const { missingChangesets } = await release.getStatus( { since: 'origin/main' } );
const { releases } = await release.version( { dryRun: true } );
const { tags } = await release.tag( { dryRun: true } );
```

`ChangesetRelease` runs the `changeset` commands: `add()`, `getStatus()`, `version()` and `tag()`, plus `getPlan()`, `getPackages()` and `getConfiguredPackages()`. Each call reads the configuration, packages and pending changesets again, so one instance can version and then tag. `getConfiguredPackages()` returns package directories with their resolved release group metadata. Without a config file, it detects a single root project. Its optional `singleProject` settings accept `versions` (the existing version descriptors), `versionFrom` (the same selector as `--version-from`), `baseBranch`, `remote`, `changesets`, `readmeChangelog` and `changelogInsertAfter`; `tagFormat` remains a repository option. The functions `addChangeset()`, `getChangesetStatus()`, `versionChangesets()`, `tagChangesets()`, `getChangesetReleasePlan()`, `getChangesetPackages()` and `getConfiguredPackages()` do the same in one call. The `ChangesetRelease` class and these functions of wp-release load the config with its `loadChangesetConfig()`, which also checks the wp-release settings. The engine documents the [options and results](https://wpelevator.github.io/docs/js/changesets/latest/release-from-a-script.html) and [its config keys](https://wpelevator.github.io/docs/js/changesets/latest/configuration.html).

wp-release re-exports the engine types that its config and results use, like `ChangesetPackage` and `VersionedRelease`. Import the engine functions, like `parseChangeset()`, `formatChangelogList()`, `formatTag()`, `formatTemplate()` and `createGitRunner()`, from `@wpelevator/changesets`.

## Translations

Extracting translatable strings from PHP, JavaScript and `block.json` sources, building catalogs, writing POT files, compiling PO files to MO, script JSON and `.l10n.php`, and auditing live in the [`@wpelevator/wp-gettext`](https://www.npmjs.com/package/@wpelevator/wp-gettext) package, an optional peer dependency of `@wpelevator/wp-release`. Install it with `npm install --save-dev @wpelevator/wp-gettext` to use translations. `@wpelevator/wp-release` imports it only when a translation function runs, so importing `@wpelevator/wp-release` and calling any other function work without it. TypeScript projects still need it installed for the types: the declarations of the translation functions import types from `@wpelevator/wp-gettext`, so type checking with `skipLibCheck: false` fails with `TS2307: Cannot find module '@wpelevator/wp-gettext'` without it.

`@wpelevator/wp-release` exports the async functions that combine wp-gettext with the package metadata and config: `extractCatalog()`, `generatePackagePot()`, `validatePotDestinations()`, `resolveI18nPackages()`, `discoverI18nFiles()` and `compileTranslations()`. They report invalid input as a `ValidationError` with the original error as its `cause`, and reject with a `ValidationError` that names the install command when `@wpelevator/wp-gettext` isn't installed, or the supported version range when the installed version is incompatible. Since version 0.23.0, import the synchronous functions and constants from `@wpelevator/wp-gettext` itself: `aggregateCatalog()`, `hasFatalDiagnostics()`, `parseMetadataTranslations()`, `extractHeaderTranslations()`, `resolveI18nOptions()`, `DEFAULT_I18N_INCLUDE` and `DEFAULT_I18N_EXCLUDE` from the main entry, `parsePhpTranslations()` from `/php`, `parseJavascriptTranslations()` from `/javascript`, `auditCatalog()` from `/audit`, `serializePot()` from `/pot`, `parseTranslatedPo()` and `compileMo()` from `/po`, `compileScriptTranslations()` from `/json`, `compilePhpTranslations()` from `/l10n-php` and `resolvePotPath()` from `/generate`. They throw a `GettextError` with a `code` instead of a `ValidationError`. The wp-gettext package doesn't read plugin and theme headers: it takes the header details as a `meta` input, which `@wpelevator/wp-release` reads from the main file with its own package metadata reader. `resolveI18nPackages()`, which selects the configured packages, stays in `@wpelevator/wp-release`. Importing the main entry of `@wpelevator/wp-gettext` doesn't load the PHP and JavaScript parsers, which are in the `/php` and `/javascript` sub-paths.

```js
import { extractCatalog, generatePackagePot } from '@wpelevator/wp-release';
import { auditCatalog } from '@wpelevator/wp-gettext/audit';
import { serializePot } from '@wpelevator/wp-gettext/pot';

const { catalog, diagnostics, files } = await extractCatalog( {
	sourceDir: '/project/plugin',
	options: { domain: 'my-plugin' },
} );
const findings = auditCatalog( catalog );
const pot = serializePot( catalog );
const result = await generatePackagePot( { sourceDir: '/project/plugin', check: true } );
```

Parsers return messages and structured diagnostics with stable codes, severity and source-relative locations. Catalog messages retain IDs, contexts, plurals, translations, translator comments, flags and structured references. The translation functions don't log, read process arguments or set exit codes. Of the whole API, only `run()`, `execute()`, `deploySvn()` and `deployGit()` write progress, to a `Logger`, and only `run()` and `execute()` parse CLI arguments; the `wp-release` binary is the only code that sets `process.exitCode`. Extraction results report unique files consulted, including the main plugin/theme file used for headers and header strings even when source globs exclude it. `compileTranslations()` compiles a PO file to MO, script JSON or `.l10n.php` like the `i18n` compiler commands, and `parseTranslatedPo()`, `compileMo()`, `compileScriptTranslations()` and `compilePhpTranslations()` of `@wpelevator/wp-gettext` expose the same operations one step at a time.

## Handle errors

```js
import { execute, ValidationError } from '@wpelevator/wp-release';

try {
	await execute( 'zip', [ 'missing-dir' ], { cwd: process.cwd() } );
} catch ( error ) {
	console.log( error instanceof ValidationError, error.exitCode, error.message );
}
```

```text
true 2 /home/me/missing-dir is not a directory.
```

A `ValidationError` has the `exitCode` `2` and can list `problems`, each with a `message` and an optional `file`, `line` and `title`. A `VersionMismatchError` is a `ValidationError` with the `mismatches` of a failed version check, as `deploy svn` throws it. A `CredentialsError` has the `exitCode` `3`. `SvnError` and `GitError` report a failed svn or git command, with exit code `1`.

## The internal entry

`@wpelevator/wp-release/internal` exports the building blocks that the [GitHub Actions](github-actions.md) and the release tools of the wp-release repository use, like `executeInternal()`, which takes an SVN command runner, `logError()` and the planning functions of the configured deploys. It is unstable: any release can change or remove its exports. Scripts should use the main entry.

## Migrate from 0.22

Version 0.23.0 removed the exports that were building blocks of the commands. Use these instead:

| Removed | Use instead |
|---|---|
| `resolveDeployOptions()`, `getDeployInputFromArgs()`, `SVN_URL`, `isPrerelease()`, `normalizeTag()`, `isTagRef()`, `isValidSlug()`, `isValidVersion()`, `getDeployOptionErrors()`, `getDeployOptionWarnings()` | `deploySvn()`, which applies the same defaults and checks, or `execute( 'deploy svn', args, { cwd } )` |
| `SvnDeploy`, `Svn`, `createSvnRunner()`, `parseStatus()`, `toSvnPath()` | `deploySvn()` runs the whole deploy, and its `dryRun: true` returns the planned `changes` without committing. There is no replacement for the steps of `SvnDeploy` (`prepare()`, `checkVersions()`, `checkout()`, `sync()`, `commit()` and `getPlan()`), for a custom SVN runner or for the svn client, status parser and path helper. The deploy SVN action of this repository uses `executeInternal()` of the internal entry to pass its runner |
| `syncDirectory()`, `copyFileIfChanged()` | [`@wpelevator/fileset`](https://www.npmjs.com/package/@wpelevator/fileset) |
| `ASSET_MIME_TYPES` | No replacement |
| `GitDeploy`, `resolveGitDeployOptions()`, `getGitDeployInputFromArgs()` | `deployGit()`, or `execute( 'deploy git', args, { cwd } )` |
| `getDefaultToken()`, `getGitAuthEnv()`, `isValidRefName()`, `parseRepositoryUrl()` | No replacement. `deployGit()` takes the `token` option and checks the branch and tag names itself |
| `getDeployPackages()`, `getGitDeploys()`, `getSvnDeploys()` | `execute( 'deploy git', [ '--release-ref', ref, '--list' ], { cwd } )` or the same with `deploy svn`, whose result is `{ packages }` with the deploys that the ref makes, as in [Deploy configured packages](deploy-packages.md#choose-a-mode) |
| `getPackageFiles()` | No replacement for the file list of a configured package. `zip --package <name>` and `build --package <name>` write those files, and `selectFiles()` lists the files of a directory with `resolveFileSelection()` and `loadFileRules()` |
| `createZip()`, `extractZip()`, `readZipEntries()`, `getZipEntryErrors()`, `ZIP_MTIME`, `ZIP_FILE_MODE` | `zipPackage()` to build a ZIP, or [`@wpelevator/zip`](https://www.npmjs.com/package/@wpelevator/zip) for these functions |
| `downloadFile()`, `isUrl()` | No replacement |
| `parseExclude()`, `DISTIGNORE_FILENAME` | `resolveFileSelection()`, or [`@wpelevator/fileset`](https://www.npmjs.com/package/@wpelevator/fileset) |
| `hashFile()`, `hashFiles()`, `parseChecksums()`, `compareChecksums()`, `CHECKSUM_ALGORITHMS` | `createChecksums()`, `readChecksums()` and `verifyChecksums()`, or [`@wpelevator/checksums`](https://www.npmjs.com/package/@wpelevator/checksums) |
| `resolveManifestCodec()`, `readIntegrity()` | No replacement. The `integrity` config selects the manifest format |
| `signFile()`, `writeSignature()`, `getPublicKeys()`, `getFileDigest()`, `isSignatureFormat()`, `SIGNATURE_EXTENSION`, `MINISIGN_EXTENSION`, `SSH_SIGNATURE_EXTENSION`, `SSH_SIGNATURE_NAMESPACE`, `createMinisignSignature()`, `createSshSignature()`, `getMinisignPublicKey()`, `getSshPublicKey()`, `parseMinisignPublicKey()`, `parseSshPublicKey()`, `verifyMinisignSignature()`, `verifySshSignature()`, `SignatureFormatHandler` | `signFiles()` and `verifyFileSignature()`, or [`@wpelevator/signatures`](https://www.npmjs.com/package/@wpelevator/signatures) |
| `parseFileHeaders()`, `parseReadmeHeaders()`, `readFileStart()`, `findFileHeaderLine()`, `findReadmeHeaderLine()`, `findMainPluginFile()`, `HEADER_BYTES`, `PLUGIN_HEADERS`, `THEME_HEADERS`, `README_HEADERS`, `README_FILENAMES` | `readPackageMeta()` |
| `getGitTagVersion()`, `findConstantValues()`, `findConstantDefinitions()`, `getVersionMismatchProblems()`, `GIT_TAG_FORMAT` | `findVersionMismatches()` |
| `FILENAME_FORMAT`, `formatFilename()` | The `--filename-format` option of `execute()` |
| `CHANGESET_BUMPS`, `parseChangeset()`, `formatChangeset()`, `formatChangelogEntries()`, `formatChangelogList()`, `getChangesetBump()`, `getNextVersion()`, `formatTag()`, `formatTemplate()` | The same functions of [`@wpelevator/changesets`](https://wpelevator.github.io/docs/js/changesets/latest/api.html). Install it as a dependency of your project, since a package manager with strict resolution, like pnpm, doesn't let you import the dependency of `@wpelevator/wp-release` |
| `createGitRunner()`, `redactUrls()` | `@wpelevator/changesets/internal`, which is unstable and needs the same install |
| `commands`, `getHelp()`, `getCommandHelp()` | No replacement for the command list or the help text as data. `run( [ '--help' ], { stdout } )` and `run( [ '<command>', '--help' ], { stdout } )` write the help to `stdout` |
| `logError()`, `logProblems()` | No replacement in the main entry. `execute()` and `deploySvn()` throw errors with their `message`, `exitCode` and `problems`, and the unstable internal entry has both |
| The types of the removed functions and classes, like `Command`, `CommandContext`, `DeployOptions`, `SvnRunner` and `GitRunner` | No replacement |
