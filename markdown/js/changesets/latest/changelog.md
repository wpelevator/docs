# Changelog

What changed in each release.

## 0.2.0 (2026-12-12)

- Add the `changesets` command line for projects with their own `changesets.config.js`, the `fileVersion()` and `customVersion()` version resolvers, and an `initialVersion` for `gitTagVersion()`. ([`0601e70`](https://github.com/wpelevator/basement/commit/0601e70d17c0fc1c081ba38bd2d1627ec3f889ce))

## 0.1.0 (2026-12-06)

- First release: the changeset engine of wp-release as a standalone library.
  
  - Version packages from changesets in `package.json`, `composer.json`, WordPress plugin and theme headers, the readme `Stable tag` and PHP constants.
  - Write changelogs, tag releases and build their release notes.
  - Release monorepos, with dependents, pre-releases and snapshots.
  - Extend the config for your own tool: add settings with the `validate` and `loadConfig` options, and name the config and its options in messages with `label` and `optionNames`.
  
  It's a library. The command line is `wp-release changeset`. ([`fc2a24f`](https://github.com/wpelevator/basement/commit/fc2a24fc9c4816f0e383a2995d345c3ed93ca7fc))

