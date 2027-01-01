---
description: Verify and push npm upgrades across repositories
argument-hint: "<directory>"
---

Parent directory: `$@`

Ask if missing or ambiguous. Expand `~`; resolve relative paths from cwd. Search recursively below the parent for Git roots. Stop descending each branch at the first directory containing a `.git` directory or file. Skip symlinks and `node_modules`.

Work autonomously. Avoid duplication, batch questions and continue independent work while awaiting approval.

## Prepare

- Fetch once; identify default via remote HEAD. Require clean trees and no unpublished commits on current/default branches. Switch to default, `git merge --ff-only` its fetched upstream and record HEAD. Skip unsafe repositories and ask. Never stash, hard-reset, rebase or force-push.
- Skip monorepos/workspaces, non-npm projects and repositories without root `package.json`. Ask about `packageManager` and lockfile conflicts.
- Build one package-name graph across all discovered repositories. Parallelize independent projects, shared packages first. If no release is needed, unblock consumers immediately. Report cycles/blockers.

## Update

- Skip dependency-free projects. Inspect scripts, hooks and CI/CD. Record versions and run `npm audit`. Unavailable isn't clean.
- Run `ncu -u --dep prod,dev,optional --target latest --pre 0 --install never` once. If unavailable, use `npm view` and edit directly. Install nothing extra.
- Review diffs. Accept newer stable `latest` versions including majors. Preserve pins/range operators. Exclude `*`, aliases, nonstandard sources, peers, overrides, engines and packageManager. If unchanged, report audit results and skip installation.
- Run `npm i` respecting `.npmrc`. Never delete `node_modules` or lockfiles, force transitives, use `--force`/`--legacy-peer-deps` or approve blocked scripts. Count transitive upgrades; revert only unrelated formatting/metadata churn. Ask if ambiguous.

## Verify

- Repeat audit only for changed trees. Group findings, trace runtime vs dev exposure and suggest fixes. Discuss new findings before pushing. Existing findings alone don't block. No automatic fixes or overrides.
- Review release notes once per runtime, optional, major or risky upgrade. Check usage and Node.js/dependency compatibility per project. Investigate routine dev/transitive changes only on risk signals or failures.
- Run applicable lint, types, tests, builds and reproducible CI checks once locally, counting mandatory hooks. Never bypass hooks. Reserve `npm ci` for troubleshooting. Ask before destructive or interactive commands.
- Distinguish regressions from existing failures. Propose minimal fixes by cause. Require approval for source/test edits, breaking changes or rollbacks. Never weaken checks.
- Decide from the final diff, including fixes. Release for direct runtime/optional upgrades or changes to behavior, consumer compatibility or shipped builds. Release shared configs for core tool upgrades (`oxlint`/`oxfmt` in `oxlint-config`), not consumers automatically. Otherwise commit dev-only, lockfile-only or nonfunctional changes without releasing.
- Only for releases, bump existing versions by SemVer (including private projects), sync lockfiles and update changelogs only if present, matching their style: runtime/optional versions, dev summary, separate fixes. Never create tags. Rerun affected checks after edits.

## Commit and push

- Review `git status --short` and diff. Stage only rollout changes. Immediately before committing verify default branch, recorded HEAD and full `git diff --cached` against reviewed changes. On mismatch or unrelated changes stop and ask without resetting or unstaging.
- One English Conventional Commit: `chore(deps-dev)` for dev-only updates, otherwise `chore(deps)`. Aim for ≤72 characters. Group upgrades by type (old → new) in the body. Explain fixes separately. No agent signatures or co-authors.
- After successful checks, verify exactly one new commit. Auto-push to the original remote/default branch even without a bump. Allow automatic deployments. Ask if branch protection requires a PR. Never publish or deploy manually.
- Verify remote SHA. Track CI/CD asynchronously including publish/deploy steps. Inspect failures and suggest fixes. Only for releases with local consumers, verify exact version and `latest` via `npm view` per distinct consumer registry before proceeding. Limit retries; report timeouts as unconfirmed and hold affected consumers.

## Report

Use the user's language. Group progress updates with remaining counts. Finalize only when all checks finish or time out and every project is complete, skipped or blocked. Tabulate versions, push/CI/CD/npm results and upgrades (old → new) per project. Include totals, vulnerabilities, up-to-date projects, skips and outstanding issues. Omit incidental transitives from commits and reports.
