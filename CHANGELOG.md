# Changelog

## [0.3.0]

### Changed

- `/deps-rollout` now searches subdirectories recursively and uses one dependency graph across all discovered repositories. It skips symlinks and `node_modules` and stops at each Git root.

## [0.2.0]

### Changed

- `/deps-rollout` now pushes routine development updates without bumping the package version or editing the changelog. Shared configs still get releases for core tool upgrades.
- Pi skips unnecessary installs and duplicate checks, batches questions and continues independent work while waiting for approval or CI.
- Projects using a shared package wait for npm only when that package needs a release.

## [0.1.4]

### Fixed

- `/deps-rollout` now runs final checks after updating versions and changelogs, and stops before committing if the branch, HEAD or staged changes differ from what was verified.

## [0.1.3]

### Changed

- The README now links to the package on pi.dev and uses a Markdown menu linking directly to each guide on GitHub.

## [0.1.2]

### Changed

- Pi now discovers `/deps-rollout` directly from the `prompts` directory. The prompt itself is unchanged.

## [0.1.1]

### Changed

- The README menu now links to npm packages on npm and repositories on GitHub.

## [0.1.0]

- Add `/deps-rollout` to update, verify and push npm dependency upgrades across Git repositories in dependency order.
