# Development

The source is TypeScript in `src/`, with tests next to the files they test (`*.test.ts`). The published package contains only the compiled `dist/` with JavaScript and `.d.ts` files; tests and translation fixtures stay in the repository.

```bash
npm run build --workspace @wpelevator/wp-release
npm test --workspace @wpelevator/wp-release
npm run lint --workspace @wpelevator/wp-release
```

- `build` compiles `src/` to `dist/` with `tsc`, leaving out the tests. TypeScript resolves the workspace packages that wp-release depends on, like `@wpelevator/zip`, through their `wpelevator-source` condition, so it checks their source and needs no `dist/` of them. `preserveSymlinks` keeps their files under `node_modules`, so they aren't compiled into wp-release's `dist/`.
- `test` runs the `.ts` tests directly with `node --test`, using Node.js type stripping, so it needs Node.js 22.18 or later but no build. The SVN integration tests in `svn-deploy.integration.test.ts` create repositories with `svnadmin` and deploy to their `file://` URLs; they're skipped when `svn` or `svnadmin` isn't installed.
- `lint` runs ESLint and a `tsc` type check.

The i18n tests in `@wpelevator/wp-gettext` validate gettext round trips, script catalogs and generated PHP data without launching PHP, WP-CLI or WordPress, covering contexts, plural forms, comments, flags, Unicode, escaping and PHP-looking input as data.

The `wpelevator-source` export condition points at `src/index.ts`. The wp-release tests and monorepo CLI scripts use it to work with the source instead of a `dist/` build. Action builds use the declared dependency's default export, which resolves to `dist/` for the workspace copy and the published package. Build wp-release before building the actions.

`execute( 'deploy svn', args, { cwd, logger, svnRunner } )` runs a single-plugin deployment or a configured plan or deployment. The optional `svnRunner` replaces the external command runner in both modes; without it, the command uses its normal runner.

## Architecture

wp-release has two layers, so that it fits any repository layout:

- **Primitives** work on the directory, file or values they're given and know nothing about the repository: `build <dir>`, `zip <dir>`, `checksums`, `sign`, `verify`, `version-check`, `deploy git <dir>`, `deploy svn <dir>`, `i18n pot <dir>`, `i18n audit <dir>` and the `i18n mo`, `i18n json` and `i18n php` compilers.
- **The config layer** reads `wp-release.config.js` for everything about the repository: where packages are (`root` and the package globs), how their versions and tags are named (`version`, `tagFormat`), which files they ship (`files`), how their translations are extracted (`i18n`), where they deploy (`deploy`) and the git `remote`. The changeset commands (with a single-project fallback when no config exists), `deploy git` and `deploy svn --release-ref`, `build --package` and `zip --package`, and `i18n pot` and `i18n audit` with `--package` or `--all` belong to it, and the global `--config` and `--tag-format` options select or adjust the config. `zip` and `checksums` also read caller configuration for integrity settings even without `--package`; verification reads it only when explicitly selected. Only `--release-ref` reads which package and version a ref releases. A primitive with a config mode, like `deploy git --release-ref` beside `deploy git <dir>` or `zip --package` beside `zip <dir>`, only takes the package directory, its files and its targets from the config there, and otherwise works the same.

Configured repositories use the layout and naming conventions their config sets. Config-free changeset releases use the root-only detection and defaults described above.

The GitHub Actions are adapters to these commands: they use the same flag names and `execute()` entry point, with secrets supplied through environment variables. The SVN action injects a command runner that checks or installs SVN only when a deployment runs its first SVN command; config planning and deployment behavior remain in `wp-release`.

The package uses ES modules as its unit of encapsulation, like most Node.js CLI tools: a module exports a few functions and keeps its helpers private, so there's no class to wrap them in. A class is used only when it holds state across steps or binds dependencies, so that callers and tests can replace them:

- **Workflows with steps** are classes, so that their steps share state and dependencies on the instance: `SvnDeploy` shares the temporary working copy across `prepare()`, `checkout()`, `sync()` and `commit()`, `GitDeploy` binds the options and the git runner to its steps, and `ChangesetRelease` binds the repository and the runners to `add()`, `version()` and `tag()`.
- **External commands** run through injectable runners: `createSvnRunner()` and `createGitRunner()` return functions that spawn the binary without a shell. The classes take a runner as an option and create the default one when it's missing, so tests pass a fake runner, or one that wraps the real runner and records some commands, instead of putting fake binaries on the `PATH`. The `Svn` and `ReleaseRepository` classes wrap a runner with the commands of their domain.
- **Domain logic** is plain functions that take their dependencies as arguments, like `discoverPackages( repository, config )`, so that each one can be tested on its own.
- **Commands** in `src/commands/` parse the CLI options and call the library, and `cli.ts` runs a command and sets its exit code, with the global options in `cli-args.ts` and the log formats in `cli-output.ts`. Errors carry their exit code, like `ValidationError` with `2`. Signing lives in `@wpelevator/signatures`, which throws errors with a `code`; `src/signing.ts` wraps it to read `WP_RELEASE_SIGNING_KEY` and to report those errors as `ValidationError`. ZIP archives live in `@wpelevator/zip` in the same way: `src/zip.ts` and `src/unzip.ts` adapt its entries and `zipPath` inputs and report its `ZipError` as `ValidationError`, with the `--force` hint for an existing archive. File selection and syncing live in `@wpelevator/fileset` and checksums in `@wpelevator/checksums`, which throw errors with a `code` in the same way: `src/file-selection.ts`, `src/sync.ts` and `src/checksums.ts` wrap them to report those errors as `ValidationError`, to build the manifest metadata from the plugin or theme slug and version, to select the files from the rules before hashing, and to pass the Git `export-ignore` lister to the fileset package. `src/integrity.ts` wraps the manifest codecs of the checksums package in the same way.
- Constructors only store their options. Work starts in a method call.

Each module has one job. The CLI, `verify`, the deploys and the summaries are split into these modules; the package deploy modules are listed with the changeset modules below:

| Module | Responsibility |
|---|---|
| `cli.ts` | `run()`, `execute()` and the runner of a command, with its exit code and its `--json` and `--github-output` result. |
| `cli-commands.ts` | The command table and the lookup of a command by its name or its dashed alias. |
| `cli-args.ts` | The global options, the `--config` and `--tag-format` values and the check for positional arguments that a command doesn't accept. |
| `cli-help.ts` | The help of the CLI, of a command group and of a command. |
| `cli-output.ts` | The `text` and `github` log formats and the GitHub Actions step outputs of `--github-output`. |
| `commands/verify.ts` | The `verify` command, its options and the check of the manifest signature. |
| `commands/verify-target.ts` | The directory that `verify` checks: the source directory, or a local or downloaded ZIP extracted to a temporary directory. |
| `commands/verify-embedded.ts` | The copies of the manifest and its signature that the checked files ship. |
| `commands/verify-files.ts` | The comparison of the files and the version with the manifest, and its report. |
| `git-deploy.ts` | `GitDeploy`, the steps of a Git deploy: the tree, the previous release, the release commit, the tag check and the push. |
| `git-deploy-options.ts` | The Git deploy input and options, the ref name check, and the token and authorization header for a repository on GitHub. |
| `svn-deploy.ts` | `SvnDeploy`, the steps of an SVN deploy, which share the temporary working copy. |
| `svn.ts` | `Svn`, the client with the svn subcommands of a deploy. |
| `svn-runner.ts` | `createSvnRunner()`, which spawns svn without a shell, and `SvnError`. |
| `svn-status.ts` | The parser of the `svn status` output. |
| `summary.ts` | The Markdown helpers of the job summaries and the summaries of problems and errors. |
| `package-summary.ts` | The summaries of a build, a ZIP, a checksums manifest, signatures, a verify run and a version check. |
| `changeset-summary.ts` | The summaries of `changeset version` and `changeset tag`. |
| `deploy-summary.ts` | The summaries of an SVN and a Git deploy. |

The changeset engine lives in [`@wpelevator/changesets`](https://wpelevator.github.io/docs/js/changesets/latest/): changesets, release plans, version files, changelogs, tags, dependents, pre-releases, snapshots and the single-project detection, with its own tests. It owns `ValidationError`, the Git runner and the WordPress header parsing, which wp-release re-exports from `src/errors.ts`, `src/git.ts` and `src/package-meta.ts`, so both packages report errors and read headers the same way. The engine reads the package, version, changelog and dependents settings of the config, and ignores the others. wp-release adapts it in these modules:

| Module | Responsibility |
|---|---|
| `changeset-config.ts` | The wp-release config type, which adds `files`, `deploy`, `i18n` and `integrity` to the config of the engine, and `loadChangesetConfig()`, which passes the engine a `validate` function for those settings. `defineConfig()` and the version helpers come from the engine. |
| `changeset-release.ts` | `ChangesetRelease` and the function form of each operation, which pass the wp-release config loader to the engine as `loadConfig`. |
| `changeset-packages.ts` | `discoverDeployPackages()`, the packages of the groups with deploy targets, and the `ConfiguredDeployPackage` type, a package with its wp-release package group. |
| `changeset-prompt.ts` and `commands/changeset-*.ts` | The `changeset add`, `status`, `version` and `tag` commands, their options and the prompts of `changeset add`. |
| `package-deploy.ts` | The configured Git and SVN deploys of a ref, with their targets and options, for `deploy git` and `deploy svn`, and the deploy plan that groups them by package. |
| `package-deploy-release.ts` | The releases of a ref: the config, the selected packages, the package of a release tag or every package for a branch, and the deploy templates. |
| `package-deploy-files.ts` | The file selection of a configured package, which its deploys use, and the packages with their file selections, for `zip --package`. |
| `package-zip.ts` | `zipPackage()`, the ZIP and checksums manifest of the selected files of a package, for `zip` and the snapshot builds of a monorepo. |

Action builds bundle the `dist/` of wp-release, which imports the `dist/` of `@wpelevator/changesets` like those of the other workspace dependencies, so build the engine before the actions; the root `npm run build` builds the workspaces in that order. wp-release pins the engine with an exact version, so a release of the engine re-releases wp-release as its dependent.

The internationalization modules in `src/i18n/` adapt the standalone `@wpelevator/wp-gettext` package, which owns extraction, catalogs, POT, PO, MO, script JSON, `.l10n.php` and audits:

| Module | Responsibility |
|---|---|
| `packages.ts` | `resolveI18nPackages()`, the config adapter that selects a directory, one package or all packages and resolves their options and POT paths. |
| `generate.ts` | `extractCatalog()`, `generatePackagePot()`, `resolvePotPath()` and `validatePotDestinations()`, all async, which read the headers of the main file with `package-meta.ts` and pass them as `meta` to the generate functions of `@wpelevator/wp-gettext/generate`. |
| `gettext.ts` | The dynamic imports of the optional `@wpelevator/wp-gettext` peer dependency, which turn its absence into a `ValidationError` with the install command and an incompatible version into one with the peer dependency range read from `package.json`, and the functions that wrap it, with their `GettextError` reported as a `ValidationError` with the original error as its `cause`. Only type imports of the package are static, so that the other commands never load it, and the `@typescript-eslint/no-restricted-imports` rule in `eslint.config.mjs` fails `npm run lint` when another module imports it as a value. |
