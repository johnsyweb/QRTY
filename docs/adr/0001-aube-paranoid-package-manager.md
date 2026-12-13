---
status: accepted
---

# aube with paranoid mode for package management

This repository used mise with `.tool-versions` and pnpm (`pnpm-lock.yaml`) plus Dependabot. We adopt the same paranoid aube posture as ambassy, eventuate, parkrun-by-lga and crashcourse.

## Decision

1. **aube is the sole package manager** — `aube-lock.yaml` is the only lockfile; local development, CI and the aube-lock workflow all use frozen installs (`aube ci` via `script/ci-install`).
2. **`paranoid: true`** in `aube-workspace.yaml` — jailed builds, strict store integrity, strict dependency-build review, advisory checks and a seven-day minimum release age (aligned with Renovate; see ADR 0002).
3. **Explicit build approval** — lifecycle scripts run only when listed in `allowBuilds` (currently `esbuild` and `unrs-resolver`). Playwright browsers are installed explicitly via `playwright install`, not npm lifecycle.
4. **Trust policy exclude for `chromium-bidi`** — Chrome-for-Testing releases drop OIDC trusted-publisher evidence; exempted like eventuate so Playwright’s transitive tree still installs under `paranoid`.
5. **Version pinning** — `aube` is pinned in `mise.toml` and `packageManager` in `package.json`, with `packageManagerStrictVersion: true`.
6. **Supported architectures** — `supportedArchitectures` lives in `aube-workspace.yaml` (darwin and linux, x64 and arm64), so a Linux lockfile refresh still records macOS native binaries.
7. **CVE audit** — `script/audit` runs `aube audit --audit-level moderate --ignore-unfixable`; run it with `mise run audit`.
8. **Husky removed** — git hooks that shelled out to `pnpm` are dropped; use `mise run cibuild` / `mise run lint` before push instead.

## Considered options

**Keep pnpm-lock.yaml with aube as a runner only (rejected)** — two lockfile formats and Dependabot still cannot refresh aube.

**Leave aube on `latest` (rejected)** — a moving tool version undermines reproducible installs and lockfile regeneration.

**aube without paranoid mode (rejected)** — faster installs, but weaker protection against freshly published malicious packages and unreviewed lifecycle scripts.

## Consequences

- Contributors need [mise](https://mise.jdx.dev/); aube upgrades are deliberate commits that change `mise.toml` and `package.json` together.
- New dependencies with lifecycle scripts need an explicit `allowBuilds` entry before CI passes.
- `pnpm-lock.yaml`, `pnpm-workspace.yaml` and `.tool-versions` are removed.
