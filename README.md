[cmd-btw](https://github.com/k03mad/pi-cmd-btw/blob/master/README.md) · [cmd-context](https://github.com/k03mad/pi-cmd-context/blob/master/README.md)\
[prompt-code-audit](https://github.com/k03mad/pi-prompt-code-audit/blob/master/README.md) · **`prompt-deps-rollout`**\
[tool-background](https://github.com/k03mad/pi-tool-background/blob/master/README.md) · [tool-reload](https://github.com/k03mad/pi-tool-reload/blob/master/README.md) · [tool-subagent](https://github.com/k03mad/pi-tool-subagent/blob/master/README.md) · [tool-todo](https://github.com/k03mad/pi-tool-todo/blob/master/README.md) · [tool-web](https://github.com/k03mad/pi-tool-web/blob/master/README.md)\
[ui-bell](https://github.com/k03mad/pi-ui-bell/blob/master/README.md) · [ui-clean-copy](https://github.com/k03mad/pi-ui-clean-copy/blob/master/README.md) · [ui-edit](https://github.com/k03mad/pi-ui-edit/blob/master/README.md) · [ui-editor](https://github.com/k03mad/pi-ui-editor/blob/master/README.md) · [ui-footer](https://github.com/k03mad/pi-ui-footer/blob/master/README.md) · [ui-rounded](https://github.com/k03mad/pi-ui-rounded/blob/master/README.md) · [ui-shell](https://github.com/k03mad/pi-ui-shell/blob/master/README.md) · [ui-sidebar](https://github.com/k03mad/pi-ui-sidebar/blob/master/README.md)\
[session-memory](https://github.com/k03mad/pi-session-memory/blob/master/README.md) · [session-name](https://github.com/k03mad/pi-session-name/blob/master/README.md) · [session-temp](https://github.com/k03mad/pi-session-temp/blob/master/README.md)\
[agents-md](https://github.com/k03mad/pi-agents-md/blob/master/README.md) · [config-backup](https://github.com/k03mad/pi-config-backup/blob/master/README.md) · [openai-extras](https://github.com/k03mad/pi-openai-extras/blob/master/README.md)

# [Pi Prompt Deps Rollout](https://pi.dev/packages/@k03mad/pi-prompt-deps-rollout)

Update npm dependencies across Git repositories with [Pi](https://pi.dev). `/deps-rollout` prioritizes shared packages and runs independent updates in parallel. Dependent projects wait for npm only when a shared package needs a release.

> [!WARNING]
> The prompt instructs Pi to commit and push verified upgrades to each repository’s default branch without asking for confirmation. These pushes can trigger automatic releases and deployments.

## Install

```bash
pi install npm:@k03mad/pi-prompt-deps-rollout
```

## Usage

```text
/deps-rollout ~/git
/deps-rollout "work/open source"
```

Pass the parent directory of your repositories. Without a path, Pi asks for one. Pi searches subdirectories recursively, skipping symlinks and `node_modules`. It stops at each Git root, so repositories inside other repositories are excluded. Pi pulls clean repositories with no unpublished commits. For monorepos, non-npm projects and repositories without a root `package.json`, it stops after the pull.

Pi checks for stable releases including majors using `ncu` or `npm view`. It runs `npm i` only for projects with upgrades, compares audit results and runs project checks. Pi asks before editing code or tests or accepting breaking changes.

Routine development updates are pushed without a version bump or changelog entry. Pi bumps versions for runtime or optional dependency upgrades, changes to behavior, compatibility or shipped builds, and core tool upgrades in shared configs.

The final report lists dependency changes, CI/CD and npm results, skipped projects and unresolved issues.
