# Renovate preset

`.github/renovate.json` is this repo's Renovate config and the canonical
dependency-update shape for shikanime-labs repos.

## Contents

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:best-practices", "security:openssf-scorecard"],
  "nix": { "enabled": true }
}
```

- `config:best-practices` — Renovate's official recommended base preset
  (scheduling, grouping, pin digest policy).
- `security:openssf-scorecard` — official preset that adds OSSF
  Scorecard badges to matching dependency PRs.
- `nix.enabled` — turns on the nix manager so `flake.nix` inputs and
  `flake.lock` get updates. Pins in other Nix files, such as
  `package.nix`, are not touched.

## Propagation

Sibling repos do not extend this file with a `github>` preset reference.
Each repo carries an inline copy of the same shape in its own
`.github/renovate.json` (verified across machines, knix, colemak, dotfiles,
and enhancements). A change to the canonical shape therefore propagates as
an org-wide batch: one identical PR per repo that carries the copy.

## No post-upgrade tasks

The preset deliberately carries no `postUpgradeTasks`. It used to run
`nix fmt` over `**/*.nix` in branch mode, but the Mend-hosted Renovate app
only executes post-upgrade commands present on its global allowlist and
`nix fmt` is not on it. The task never ran; every renovate PR instead
reported `renovate/artifacts` = "Artifact file update failure". Formatting
is gated by CI (`nix flake check`), so nothing depended on the task. The
block was removed from all 19 carrying repos in
[shikanime-labs/.github#40](https://github.com/shikanime-labs/.github/pull/40).

## History

- [#33](https://github.com/shikanime-labs/.github/pull/33) moved the preset
  from the repo root to `.github/renovate.json` and removed the root stub.
- [#40](https://github.com/shikanime-labs/.github/pull/40) removed
  `postUpgradeTasks` org-wide.
