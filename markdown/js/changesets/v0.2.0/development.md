# Development

How the source of @wpelevator/changesets is organized into modules, to find the code of a setting or an operation and to build and test it.

The source is TypeScript in `src/`, with tests next to the files they test (`*.test.ts`). The published package contains only the compiled `dist/` and the docs.

```bash
npm run build --workspace @wpelevator/changesets
npm test --workspace @wpelevator/changesets
npm run lint --workspace @wpelevator/changesets
```

`test` runs the `.ts` files directly with `node --test`, so it needs no build. `lint` runs ESLint, a `tsc` type check, `publint` and `attw`.

## Source layout

Each module does one job, and modules import each other directly, without barrel files. `src/index.ts` is the public entry and `src/internal.ts` the unstable `@wpelevator/changesets/internal` entry. `src/exports.test.ts` fails when either of them gains or loses a value export. Type exports are erased at runtime, so the test doesn't see them: check the `index.ts` and `internal.ts` diff and run `npm run lint`, whose `tsc` and `attw` steps catch a type that a consumer can no longer import.

### Release operations

`ChangesetRelease` binds the repository, the config loader and the Git runner to `add()`, `version()`, `tag()` and `getStatus()`. It loads the configuration and delegates each operation to the functions of the modules below, which take the repository and the release context as arguments.

| Module | Responsibility |
|---|---|
| `changeset-release.ts` | `ChangesetRelease`, the function form of each operation, and loading the config, with the single-project fallback. |
| `changeset-release-types.ts` | The option and result types of the operations, and the `ReleaseContext` that they share. |
| `release-plan.ts` | Planning the releases of the pending changesets, and the status of the changed packages. |
| `release-versions.ts` | Selecting the releases that `version()` applies, as pre-releases or snapshots when asked. |
| `release-write.ts` | Writing the versions, dependency specs and changelogs of the releases, and putting every file back when a step fails. |
| `release-tagging.ts` | Creating and pushing the release tags with their titles and notes. |
| `release-tags.ts`, `release-title.ts` | Which packages and versions a tag run covers, and the title and notes of a release. |
| `release-repository.ts`, `git.ts` | Git commands behind a runner, so that tests can replace Git. |

### Configuration

| Module | Responsibility |
|---|---|
| `changeset-config-types.ts` | The types of the config: package groups, version descriptors, dependents and the callbacks. |
| `changeset-config.ts` | `defineConfig()`, `loadChangesetConfig()` and the config file lookup. |
| `version-descriptors.ts` | The helpers that describe where a version is read from and written to, like `packageJsonVersion()`. |
| `validate-config.ts` | Checking the shape and the settings of a loaded config, in the order that errors are reported. |
| `validate-dependents.ts` | Checking the `dependents` policy. |
| `validate-package-groups.ts` | Checking the package groups and their version descriptors. |
| `errors.ts` | `ValidationError` and the `Problem` that it lists, with its exit code `2`. |
| `single-project.ts`, `option-names.ts` | The config of a repository without a config file, and the names that messages use for the options. |

### Packages and versions

| Module | Responsibility |
|---|---|
| `changeset-packages.ts` | Discovering the packages of the groups, finding them by name or path, and the packages that a diff changes. |
| `package-globs.ts` | Matching package globs and scanning the directories. |
| `version-files.ts`, `wordpress-files.ts`, `json-files.ts` | Reading, writing and verifying the versions in `package.json`, `composer.json`, plugin and theme headers, readme `Stable tag` and PHP constants. |
| `versions.ts`, `tag-format.ts` | Comparing versions, numbering pre-releases and snapshots, and formatting tags. |
| `file-journal.ts` | Remembering files before they're written, to roll a failed run back. |

### Changesets and changelogs

| Module | Responsibility |
|---|---|
| `changesets.ts` | The changeset types, parsing and formatting changeset files, and the next version of a bump. |
| `changeset-files.ts` | Reading, writing and consuming the changeset files of a directory. |
| `changelog-entries.ts` | Formatting the changelog entries of each release with the configured formatters. |
| `changelog.ts` | Reading and writing `CHANGELOG.md` and the changelog of a plugin readme. |

### Dependents

The dependents policy re-releases the packages that bundle a released package.

| Module | Responsibility |
|---|---|
| `changeset-dependents.ts` | Adding the releases of dependents to a plan, selecting a plan for some packages, and checking that no dependent releases before its sources. |
| `dependents-policy.ts` | The rules: whether a dependent releases, is excluded or follows the version of its source, and the warnings about pins that the policy can't resolve. |
| `dependency-specs.ts` | Finding the specs through which a package declares a source, in `package.json` and through the config hook. |
| `dependency-ranges.ts` | Whether a spec resolves the current version of a source, and whether the next version falls outside it. |
| `dependency-rewrite.ts` | Rewriting the declared specs to the released version, with the config hook or the built-in rewrite. |
| `bundled-pins.ts` | Finding the packages whose only change is the pin of a source that releases, which need no changeset of their own. |
