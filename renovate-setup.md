# Renovate Setup for Hylla

Renovate is the version-bump bot we use across all Hylla repos. When a shared
repo (`stil`, `stil-swift`, `hylla-shared`, `hylla-vim`, `hylla-brand`)
publishes a new version, Renovate auto-PRs the bump into every consumer
repo. You review, CI runs, you merge. No manual version-chasing.

This is the GitHub-notification-style flow you asked for — Renovate emails
you when a PR opens, you decide.

## One-time install (Mend Renovate GitHub App)

1. Go to https://github.com/apps/renovate
2. Click **Install**.
3. Choose the `hylla-io` organization.
4. Pick **All repositories** (recommended) or select specific ones.
5. After install, Renovate opens a "Configure Renovate" PR in each repo
   on first run. Merge that PR to enable. The PR adds a `renovate.json`
   at repo root with default config.

Free for open-source repos. No payment, no API key, no GitHub Actions
minutes consumed.

## Per-repo `renovate.json` (after the onboarding PR)

The defaults are sane. Recommended overrides go in `renovate.json` at
each repo root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended",
    ":semanticCommits",
    ":dependencyDashboard",
    "schedule:weekly"
  ],
  "labels": ["dependencies"],
  "prHourlyLimit": 4,
  "prConcurrentLimit": 8,
  "rangeStrategy": "bump",
  "packageRules": [
    {
      "matchPackagePatterns": ["^@hylla/"],
      "groupName": "hylla shared",
      "schedule": ["at any time"]
    },
    {
      "matchUpdateTypes": ["patch"],
      "automerge": true,
      "automergeType": "branch"
    }
  ]
}
```

What this gets you:

- **Conventional-commit PR titles** — Renovate writes `chore(deps): bump
  @hylla/stil-swift to 0.4.12` style commits, matching Hylla's commit
  rules.
- **Dependency Dashboard issue** — Renovate opens one issue per repo
  listing all pending bumps. Single inbox per repo.
- **Weekly schedule** — most bumps batched, except the `@hylla/*`
  internal packages which fire immediately (you usually want to know
  about your own version bumps fast).
- **Auto-merge for patches** — bug-fix-only bumps merge themselves once
  CI is green; minor and major still require human review.

## Renovate config we don't want

- 4.1 `extends: ["config:base"]` — outdated, replaced by `config:recommended`.
- 4.2 `automerge: true` at the top level — too aggressive; only auto-merge patches.
- 4.3 `rangeStrategy: "auto"` — confusing default, prefer explicit `bump`.

## Cross-repo coordination

For changes that need *coordinated* version bumps across multiple repos
(e.g., a stil token change requires synchronized bumps in stil-swift,
stil-solid, hylla-brand, hylla-website), use `changesets` *inside the
shared repo's PR* to declare which downstream packages need bumps.
Renovate then opens the PRs in dependency order.

Pattern:

1. Make change in `stil/main`. Add a changeset file describing what
   bumped (major/minor/patch) and which downstream packages need to
   react.
2. Merge `stil/main` PR. Renovate sees the new `stil` version.
3. Renovate opens PRs in `stil-swift`, `stil-solid`, `hylla-brand`,
   `hylla-website` bumping `@hylla/stil`. CI runs in each.
4. Patches auto-merge; minor/major bumps wait for human review.

## Notifications

By default Renovate emails the dependency-dashboard issue to whoever
configured it. To get notifications:

- Watch each repo on GitHub (Settings → Notifications).
- Subscribe to the Dependency Dashboard issue Renovate creates per repo.
- Or set up GitHub Mobile push notifications for issue/PR activity.

This gives you the "remind me to update affected repos" workflow you
asked about — without having to build a custom system.

## When something breaks

- Renovate's own log lives at https://app.renovatebot.com/dashboard
  (sign in with GitHub). Shows the last run for each repo.
- For a stuck PR, comment `@renovate-bot rebase` on it. Renovate
  rebuilds from latest main.
- For repo-wide problems, check the Dependency Dashboard issue —
  Renovate documents what it's blocked on.

## References

- [Mend Renovate GitHub App](https://github.com/apps/renovate)
- [Renovate docs](https://docs.renovatebot.com/)
- [Renovate config schema](https://docs.renovatebot.com/configuration-options/)
- [Self-hosted alternative](https://github.com/renovatebot/github-action) — only if the App doesn't fit
- [changesets — coordinated version bumps](https://github.com/changesets/changesets)
