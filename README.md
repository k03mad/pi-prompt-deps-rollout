<p align="center">
  <a href="https://github.com/k03mad/pi-cmd-btw">cmd-btw</a> · <a href="https://github.com/k03mad/pi-cmd-context">cmd-context</a><br>
  <a href="https://github.com/k03mad/pi-prompt-code-audit">prompt-code-audit</a> · <a href="https://github.com/k03mad/pi-prompt-codex-image">prompt-codex-image</a> · <strong><code>prompt-deps-rollout</code></strong><br>
  <a href="https://github.com/k03mad/pi-tool-background">tool-background</a> · <a href="https://github.com/k03mad/pi-tool-recall">tool-recall</a> · <a href="https://github.com/k03mad/pi-tool-reload">tool-reload</a> · <a href="https://github.com/k03mad/pi-tool-todo">tool-todo</a> · <a href="https://github.com/k03mad/pi-tool-web">tool-web</a><br>
  <a href="https://github.com/k03mad/pi-ui-bell">ui-bell</a> · <a href="https://github.com/k03mad/pi-ui-clean-copy">ui-clean-copy</a> · <a href="https://github.com/k03mad/pi-ui-edit">ui-edit</a> · <a href="https://github.com/k03mad/pi-ui-footer">ui-footer</a> · <a href="https://github.com/k03mad/pi-ui-rounded">ui-rounded</a> · <a href="https://github.com/k03mad/pi-ui-shell">ui-shell</a> · <a href="https://github.com/k03mad/pi-ui-sidebar">ui-sidebar</a> · <a href="https://github.com/k03mad/pi-ui-timer">ui-timer</a><br>
  <a href="https://github.com/k03mad/pi-session-name">session-name</a> · <a href="https://github.com/k03mad/pi-session-temp">session-temp</a><br>
  <a href="https://github.com/k03mad/pi-agents-md">agents-md</a> · <a href="https://github.com/k03mad/pi-config-backup">config-backup</a> · <a href="https://github.com/k03mad/pi-openai-fast">openai-fast</a>
</p>

# Pi Prompt Deps Rollout

Update npm dependencies across Git repositories with [Pi](https://pi.dev). `/deps-rollout` asks Pi to update shared packages first and wait for their releases to reach npm before updating projects that depend on them.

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

Pass the parent directory of your repositories. Without a path, Pi asks for one. It looks only one level deep and pulls clean repositories with no unpublished commits. For monorepos, non-npm projects and repositories without a root `package.json`, it stops after the pull.

Pi uses `ncu` if installed or `npm view` otherwise. It checks for stable releases including majors, runs `npm i`, compares audit results and runs project checks. The prompt asks Pi to get approval before applying code fixes or accepting breaking changes.

The final report lists dependency changes, CI/CD and npm results, skipped projects and unresolved issues.
