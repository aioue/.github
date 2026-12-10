# Shared workflows

Workflows that the other aioue repositories call, so a fix lands everywhere at once.

## bot-pr-merge

`.github/workflows/bot-pr-merge.yml` merges Dependabot pull requests once every check on the head commit has passed. Then it starts the workflows that a push to the base branch would have started.

Behaviour:

- **Safe in public and private repos.** It runs from `workflow_run`, so it uses the default branch's code with a write token and never checks out PR code. It needs no `pull_request_target`, no branch protection and no native auto-merge, none of which GitHub Free offers on private repositories.
- **Waits for every check, not just the caller's.** It covers CodeQL default setup and other workflows, for up to 30 minutes.
- **Leaves majors for review.** It posts one comment and leaves the PR open for these:
  - semver-major updates (for 0.x, a minor bump counts as major);
  - Docker tag changes such as `3.14-slim` to `3.15-slim`;
  - git SHA bumps.

  A major can break code that PR checks never run, such as a tag-only release workflow. Security updates often carry no update type, so the job compares the "from A to B" versions in the commit message. Opt in to majors with `merge-majors: true`, or allow named packages with `major-allow`.
- **Leaves PRs that a person has changed.** Any commit not made by Dependabot keeps the PR for review.
- **Starts the follow-up workflows.** GITHUB_TOKEN merges raise no push event, so the base branch's CI, image builds and release-please would otherwise never see a bot merge. `dispatch` names the workflows to start, and each needs a `workflow_dispatch` trigger.
- **Does not merge release-please PRs.** Checks on a PR opened with GITHUB_TOKEN raise no `workflow_run`, even after approval. A repo that wants its release PR merged does it in its own release workflow, as pocket-nebula's `release.yml` does (it merges the PR and re-dispatches itself).
- **Handles strict branch protection.** When a PR falls behind an "up to date" rule, it asks Dependabot to rebase, and the rebased commit's CI brings the job back.

### Caller

Copy this to `.github/workflows/bot-pr-merge.yml` and set `workflows` to the name of the PR CI workflow:

```yaml
# Merges Dependabot pull requests once every check on them passes, then starts
# the base branch's CI (bot merges raise no push event). Logic and options:
# https://github.com/aioue/.github
name: Bot PR merge

on:
  workflow_run:
    workflows: [CI]
    types: [completed]

permissions: {}

jobs:
  merge:
    if: >-
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch != github.event.repository.default_branch
    permissions:
      actions: write
      contents: write
      pull-requests: write
      checks: read
      statuses: read
    uses: aioue/.github/.github/workflows/bot-pr-merge.yml@main
    with:
      dispatch: ci.yml
```

### Dependabot defaults

Every repository with dependencies gets the following:

- A weekly schedule.
- Minor and patch updates grouped into one PR per ecosystem.
- A `cooldown`, so a release has to survive a few days before it lands. Most compromised packages are pulled within that window.
- `github-actions` as well as the package ecosystems.

Security updates ignore schedule, groups and cooldown.

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule: {interval: weekly, day: monday, time: "06:00", timezone: Europe/London}
    cooldown: {default-days: 7}
    groups:
      actions-minor-patch: {update-types: [minor, patch]}
  - package-ecosystem: pip   # or uv, npm, gradle, docker, bundler, ...
    directory: /
    schedule: {interval: weekly, day: monday, time: "06:00", timezone: Europe/London}
    # docker, github-actions and some others accept default-days only.
    cooldown: {default-days: 7, semver-patch-days: 3, semver-minor-days: 7, semver-major-days: 14}
    groups:
      minor-patch: {update-types: [minor, patch]}
```

Repository settings: Dependabot alerts and Dependabot security updates on.

Dependabot checks the config on every commit that changes it (the `.github/dependabot.yml` check). An invalid config stops every update in the repository, so look at that check before merging.
