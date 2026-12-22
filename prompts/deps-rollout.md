---
description: Update, verify and push npm upgrades across repositories, including pushes that trigger releases or deployments
argument-hint: "<directory>"
---

Parent directory: `$@`

If missing or ambiguous, ask for the directory first. Expand `~` and resolve relative paths from the current directory. Process only Git repositories rooted in immediate child directories. Don't follow links outside the parent.

## Prepare

- Fetch and identify the default branch via remote HEAD. Require a clean tree and no unpublished commits on either the current or default branch. Switch to the default branch, run `git pull --ff-only` from that remote and branch, and record HEAD. Leave unsafe repositories untouched and group Git problems into one question. Never stash, hard-reset, rebase or force-push.
- Pull all safe repositories first. Then skip monorepos (including workspaces), non-npm projects and repositories without a root `package.json`. Check `packageManager` and lockfiles; ask if they conflict.
- Inspect scripts and CI/CD. Build a dependency graph by package name. Run independent projects in parallel. Finish shared packages before checking their consumers for upgrades. Report cycles and blocked projects without stopping unrelated work.

## Update

1. Record versions and run `npm audit`. An unavailable audit is not a clean result.
2. Upgrade `dependencies`, `devDependencies` and `optionalDependencies` to newer stable `latest` versions, including majors. Use `ncu -u --dep prod,dev,optional --target latest --pre 0 --install never` if installed. Otherwise use `npm view` and edit `package.json` directly. Install no extra tools.
3. Review the diff. Preserve pinning and range operators. Skip `*`, aliases and nonstandard sources (`file:`, `workspace:`, Git, URLs). Leave `peerDependencies`, `overrides`, `engines` and `packageManager` untouched. Never force transitive upgrades.
4. Run `npm i` even without upgrades. Respect `.npmrc`. Add `--no-package-lock` for dependency-free projects without a lockfile. Never delete `node_modules` or existing lockfiles, use `--force` or `--legacy-peer-deps`, or approve blocked scripts.
5. Count lockfile-only transitive version changes as upgrades. If only formatting, metadata or lockfile format changed, revert just those changes. Ask about ambiguous changes.

## Verify

- Repeat `npm audit`. Group findings, trace dependency chains, distinguish runtime from development exposure and suggest fixes. Existing vulnerabilities alone don't block release. Discuss new ones before pushing. No automatic `npm audit fix` or overrides.
- For every upgrade, including patches, check available changelogs and release notes against actual usage, Node.js requirements and dependency compatibility. Reuse research across projects, not conclusions about usage.

Only in projects with upgrades:

- Bump existing versions, including private packages. Use patch for development-only upgrades; otherwise apply SemVer based on consumer impact. Sync the lockfile. Don't create tags.
- Update the changelog only if present, following its style. List runtime and optional upgrades with new versions, summarize development upgrades and describe compatibility fixes separately.
- Run applicable lint, type, test, build and other checks on the final changes, including locally reproducible CI checks, without duplication. Smoke-test in a temporary directory if needed. Ask before destructive or interactive commands.
- Group problems by cause. Propose concrete fixes with minimal diffs. Await approval for source changes, breaking changes or rollbacks. Never disable lint rules, relax type checks or weaken tests. Recheck approved fixes.

## Release

Automatically commit and push only verified upgrades with no unresolved blockers, even when CI publishes or deploys. Never publish or deploy manually.

- Review `git status --short` and the diff before staging only rollout changes. Immediately before committing, verify you're still on the default branch, HEAD matches the commit recorded after pulling, and the full `git diff --cached` matches the verified changes. On any mismatch or unrelated change, stop for that repository and ask without resetting or unstaging anything.
- Make one English Conventional Commit: `chore(deps-dev)` for development-only updates, otherwise `chore(deps)`. Aim for an informative subject within 72 characters. Group all upgrades by type with old → new versions in the body. Explain compatibility fixes separately. Omit agent signatures and co-author trailers.
- Verify this is the only commit since the pull. Push it to the same remote and default branch. Respect hooks and branch protection. Ask if a PR is required.
- Verify the remote commit and its CI/CD runs. Inspect failures and propose fixes. Confirm expected publications with `npm view` at the exact version. Wait until each consumer's registry shows the release as `latest` before proceeding. Allow for CI startup delays and registry caching. Limit retries and wait times. On timeout, report the result as unconfirmed, not failed, and hold affected consumers.

## Report

Use the user's language. Send brief progress updates as projects finish, optionally grouped: project, old → new version, outcome and remaining count.

Recheck all eligible projects for updates without editing files. Report totals, a table of updated projects with version changes and push, CI/CD and npm results, and every dependency change per project (old → new). Include up-to-date projects, skips with reasons, vulnerabilities, unresolved issues and outstanding updates.
