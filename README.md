# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for every Rackbops-owned repo that
runs Renovate. **Owned here, consumed by `extends`** -- the same "one standard, several
consumers" shape as `labels.json` / `discord_routing.json` in
[`Rackbops/Tooling`](https://github.com/Rackbops/Tooling#standardized-issue-labels).

## Consuming this preset

A repo's `renovate.json` is one line:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Rackbops/renovate-config"]
}
```

**Changing `default.json` here changes every consumer on Renovate's next run** -- there is
no per-repo copy to drift, and no version pinning on the extends reference. Treat a change
here the same way a change to `labels.json` is treated in Tooling: it is a live, shared
contract, not a one-repo tweak.

## Policy

- `dependencyDashboardApproval: true` -- an ordinary update becomes a PR only when a human
  ticks its checkbox on the repo's Dependency Dashboard issue. **Vulnerability fixes are the
  exception:** Renovate's `vulnerabilityAlerts` defaults set `dependencyDashboardApproval: false`
  and `prCreation: "immediate"`, so a fix for a known vulnerability opens as a `[security]` PR on
  its own (e.g. `Rackbops/kenzen#156`, `Rackbops/Tooling#1432`).
- `automerge: false` -- Renovate never merges anything itself, security PRs included.
- `osvVulnerabilityAlerts: true` -- Renovate also checks dependencies against
  [OSV](https://osv.dev/), not only against GitHub's Dependabot alerts, which can lag a new
  advisory by days. Two limits, per Renovate's docs: OSV alerts cover **direct** dependencies
  only (a vulnerable transitive, such as a lockfile-only `cross-spawn`, still needs a lockfile
  refresh by hand), and the option is marked experimental.
- GitHub Actions bumps group into one PR; Docker (Dockerfile + compose) bumps group into
  another.
- The `docker-compose` manager also reads committed compose templates: any
  `compose*` / `docker-compose*` file ending `.yml.example` or `.yaml.example`. Several repos
  ship their deploy compose only as a `.example` that their deploy docs copy to the server,
  and Renovate's own pattern (`/(^|/)(?:docker-)?compose[^/]*\.ya?ml$/`) stops at
  `.yml`/`.yaml`, so their `image:` pins were never read
  ([Tooling#902](https://github.com/Rackbops/Tooling/issues/902)). `managerFilePatterns` is
  mergeable: this pattern is added to Renovate's default, not a replacement for it.
  - **A bump lands in the committed file only.** Nothing changes the server's copy: whoever
    deploys copies the new line into it (or re-renders it, where a repo renders its compose),
    then recreates that service.
  - **An image gets tag-bump PRs only when its tag is a version** (`cloudflared:2026.9.3`,
    `postgres:18-alpine`). A floating tag (`:latest`, `nginx:alpine`) has no version to bump, a
    service with `build:` is skipped, and so is an app line built from variables, such as
    `${IMAGE}:${IMAGE_TAG:-latest}` (read as the tag `latest`) or `${IMAGE}:${IMAGE_TAG:?...}`.
- `customManagers` cover `node-version:` / `bun-version:` literal pins in workflow YAML,
  which no built-in manager reaches. **Verified 2026-09-07 against a real PR** (Tooling#423,
  `rackbops-discord-bot` PR #145): Renovate's own `bun` manager already moves a
  `"packageManager": "bun@x.y.z"` field in `package.json` in the same PR as the dependency
  bump, so no separate regex rule is needed for that pin -- one was tried and dropped.

## Status

Piloted on `rackbops-discord-bot`
([Tooling#423](https://github.com/Rackbops/Tooling/issues/423)), then rolled out by
[Tooling#428](https://github.com/Rackbops/Tooling/issues/428) (closed 2026-09-07). Every
non-fork repo in `Rackbops/*` and `roshne/*` that has a Renovate config extends this preset
(checked 2026-12-03).
Design:
[`research/software-inventory-and-update-surfacing.md`](https://github.com/Rackbops/Tooling/blob/main/research/software-inventory-and-update-surfacing.md)
in Tooling.

## No CI runner here

This repo is public and carries no self-hosted GitHub Actions runner, and never should --
if a validator workflow is ever added here, it must run on `ubuntu-latest`.
