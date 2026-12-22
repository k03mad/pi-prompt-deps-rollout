# Changelog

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
