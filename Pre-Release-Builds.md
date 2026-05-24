# Pre-Release Builds

MeedyaDL ships through a **7-channel release pipeline** so testers can opt into different freshness/stability trade-offs. Stable users on `main` are unaffected by everything below — pre-release channels only surface in the in-app updater when you explicitly opt into them.

> **Heads-up.** This page replaces the legacy "meedyadl-v2 / pre-release.yml" docs. That branch and workflow were retired during the v1.x channelisation; everything below reflects the current pipeline as of v1.10.0-alpha.x.

## Channel Overview

| Channel | Branch | Cadence | Driver workflow | Tag suffix |
| --- | --- | --- | --- | --- |
| **Stable** | `main` | Manual / release-please | `release-please.yml` → `release.yml` | none (`v1.10.0`) |
| **Release Candidate** | `release-candidate` | Push-driven | `release-candidate-release.yml` → `release.yml` | `-rc.N` |
| **Beta** | `beta` | Push-driven | `beta-release.yml` → `release.yml` | `-beta.N` |
| **Alpha** | `alpha` | Push-driven | `alpha-release.yml` → `release.yml` | `-alpha.N` |
| **Monthly** | `monthly` | Cron — `0 0 1 * *` (1st of month) | `monthly-release.yml` → `release.yml` | `-monthly.YYYYMMDD` |
| **Weekly** | `weekly` | Cron — `0 0 * * 0` (Sundays) | `weekly-release.yml` → `release.yml` | `-weekly.YYYYMMDD` |
| **Nightly** | `nightly` | Cron — `0 0 * * *` (daily) | `nightly-release.yml` → `release.yml` | `-nightly.YYYYMMDD` |

**Channel promotion (ordering).** Internally the channels are partially ordered: `Nightly < Weekly < Monthly < Alpha < Beta < RC < Stable`. The in-app update checker treats this as **promotion**, not exact match — a user on Beta sees Beta, RC, and Stable updates; a user on Alpha additionally sees Alpha; etc. The backend updater refuses to install a tag that's *below* your selected channel, so a tampered manifest can't downgrade your stability.

## Build Platforms

All channels share the same 6-platform matrix as stable releases:

### Tier 1 — Stable

| Platform | Architecture | Installer |
| --- | --- | --- |
| macOS | Apple Silicon (ARM64) | `.dmg`, `.app` |
| Windows | x64 | `.exe` (NSIS) |
| Windows | ARM64 | `.exe` (NSIS) |
| Linux | x64 | `.deb`, `.AppImage` |

### Tier 2 — Experimental

| Platform | Architecture | Installer |
| --- | --- | --- |
| Linux | ARM64 | `.deb` |
| Linux | ARMv7 | `.deb` |

## How Builds Get Triggered

You almost never need to trigger a build by hand — pushing a `feat:`/`fix:` commit to a channel branch (or letting the cron fire) does the right thing.

### Alpha / Beta / Release Candidate — push-driven

The corresponding `*-release.yml` workflow watches each branch. On every push:

1. Compute a monotonic counter across all existing tags of the channel (`vX.Y.Z-alpha.N`, etc.) — counters never reset across base-version bumps.
2. Bump the version manifests (`package.json`, `tauri.conf.json`, `Cargo.toml`).
3. Commit the version bump and push a new tag.
4. The tag push fires `release.yml`, which builds the 6-platform matrix.
5. The draft GitHub Release is **auto-published** for prereleases (stable drafts stay drafts pending maintainer review).

A per-branch concurrency lock prevents two pushes from racing into the same counter.

### Nightly / Weekly / Monthly — cron-driven

Each cron workflow:

1. Resets its channel branch (`nightly` / `weekly` / `monthly`) to `main`.
2. Merges every `origin/feat/*` branch in turn (skips conflicting branches and opens a tracking issue for each conflict).
3. Bumps version to `X.Y.Z-{channel}.YYYYMMDD`.
4. Force-pushes the channel branch and pushes the tag → `release.yml` fires.

Conflict-issue labels: `nightly-conflict`, `weekly-conflict`, `monthly-conflict`.

### Stable

Goes through `release-please-action`:

1. Push `feat:`/`fix:` commits to `main`.
2. release-please opens a `chore(main): release X.Y.Z` PR with a generated CHANGELOG.
3. **Maintainer rewrites that PR body** into user-facing release notes (this body becomes the GitHub Release body that the in-app update banner surfaces — generated commit subjects are not appropriate as release notes).
4. Merge the PR. release-please tags `vX.Y.Z` and `release.yml` fires.
5. The draft release is reviewed and then manually flipped to non-draft (`gh release edit vX.Y.Z --draft=false`).

For manual hotfixes outside release-please there's `version-bump.yml` which takes a version input and follows the same downstream path.

## Manual Triggers (when you really need them)

All channel workflows support `workflow_dispatch`:

```bash
gh workflow run "Alpha Release" --ref alpha
gh workflow run "Beta Release" --ref beta
gh workflow run "Release Candidate Release" --ref release-candidate
gh workflow run "Nightly Release" --ref main          # optional: -f dry_run=true
gh workflow run "Weekly Release" --ref main
gh workflow run "Monthly Release" --ref main

gh workflow run "Release" -f tag=v1.10.0              # builds a specific stable tag
gh workflow run "Release Please" --ref main           # re-evaluate the release PR
```

> **Note.** `workflow_dispatch` only shows a "Run workflow" button in the GitHub UI for workflows whose YAML is on the default branch. New workflows must be merged to `main` before the UI button appears; until then, trigger via the CLI with an explicit `--ref`.

## Installing a Pre-Release

### From GitHub Releases

1. Open [All Releases](https://github.com/MWBMPartners/MeedyaDL/releases).
2. Pre-releases carry a **"Pre-release"** badge in the GitHub UI.
3. Download the installer for your platform from the release assets.
4. Install as normal — it replaces the existing MeedyaDL installation.

### Via In-App Updater (recommended)

1. Open MeedyaDL.
2. Go to **Settings > General > Updates**.
3. Use the **Update Channel** selector to choose your channel (Stable / Release Candidate / Beta / Alpha / Monthly / Weekly / Nightly).
   - The four pre-release channels under Alpha (Monthly, Weekly, Nightly) are gated behind **Developer Access** — activate it via the Konami sequence (↑↑↓↓←→←→BA) on any settings tab; you'll be prompted for the dev passphrase.
   - Switching to a pre-release channel pops a confirmation modal explaining the trade-offs.
4. Click **Check for Updates** (or wait for the next periodic check; cadence configurable in the same panel).
5. When an update is available, the update banner shows the new version and channel.
6. Click **Download & Install**, then **Restart Now** when prompted.

## Rolling Back to Stable

If a pre-release misbehaves you have three ways back:

### Method 1 — In-app rollback (recommended)

When you're running a pre-release build, the **Updates** page surfaces a **"Rollback to Stable"** affordance. The backend computes the latest stable tag that's `<=` your current version and offers it as an install target. Click **Roll Back to Stable** then **Restart Now**.

### Method 2 — Switch your channel back

1. **Settings > General > Updates > Update Channel** → **Stable**.
2. Click **Check for Updates**. The next stable tag will be offered.
3. The backend's per-channel install guard refuses to install anything below your selected channel, so once you're back on Stable you can't accidentally re-install a pre-release.

### Method 3 — Manual download

1. Grab the [latest stable release](https://github.com/MWBMPartners/MeedyaDL/releases/latest).
2. Run the installer — it replaces the pre-release.

## Version Naming Quick Reference

```text
v1.10.0                  → Stable
v1.10.0-rc.1             → Release candidate
v1.10.0-beta.1           → Beta
v1.10.0-alpha.14         → Alpha (current as of 2026-05-24)
v1.10.0-monthly.20260501 → Monthly (cron, dated)
v1.10.0-weekly.20260518  → Weekly (cron, dated)
v1.10.0-nightly.20260524 → Nightly (cron, dated)
```

The push-driven channels (alpha/beta/rc) use a monotonic per-channel counter (`-alpha.1`, `-alpha.2`, …). The cron channels use `YYYYMMDD` so the tag is self-documenting. Both shapes are derived automatically — you don't pick the number.

## How It Works Under the Hood

- Long-lived channel branches are protected by two split rulesets in `.github/rulesets/`:
  - `protected-stable-branches.json` — `main` / `release-candidate` / `beta` / `alpha` (no bypass actor, fast-forward only).
  - `protected-cron-channels.json` — `nightly` / `weekly` / `monthly` (admin-bypass enabled so cron pushes can force-update them).
- `auto-delete-merged-branches.yml` exempts the channel names from the standard PR-merge cleanup.
- `release.yml` derives the `prerelease` flag from the tag suffix at runtime (`prerelease: contains(tag, '-')`).
- The macOS codesign `--timestamp` wrapper (see DEV_NOTES.md) is included in `release.yml` to work around an upstream `tauri-macos-sign` issue. It can be removed once the upstream Tauri fix lands.
- All builds bundle their own dependencies (Python, GAMDL, FFmpeg, etc.) so installers are zero-setup.

## Conserving GitHub Actions Minutes

Do **not** put `[skip ci]` in commit messages unless explicitly requested — every push to `main` should run CI. If you need to manually re-run a workflow that didn't auto-fire (e.g., release-please was skipped because a previous `[skip ci]` propagated through a PR body), use the explicit `gh workflow run` commands listed above.

## Troubleshooting

### Build fails with version format error

The version must match `X.Y.Z` or `X.Y.Z-(alpha|beta|rc).N` (for the push channels) or `X.Y.Z-(nightly|weekly|monthly).YYYYMMDD` (for the cron channels). The release-counter and date-suffix logic is automated — manual `workflow_dispatch` calls inherit the same parser, so mistakes are caught fast.

### Builds succeed but no installers appear

The GitHub Release object is created before per-platform builds finish. Wait ~15-20 min for all 6 jobs. If a job fails, re-run it from the Actions tab; transient flakes (especially Windows ARM64) are common.

### macOS build fails at signing

Ensure all 6 Apple signing secrets are configured. See [Required GitHub Secrets](https://github.com/MWBMPartners/MeedyaDL/blob/main/DEV_NOTES.md#required-github-secrets) in DEV_NOTES.md.

### Users don't see the pre-release update

Users must explicitly switch the **Update Channel** in Settings to a channel that includes the pre-release. Stable users will never see Alpha/Beta/RC/cron-channel updates — that's by design (the in-app updater filters by channel, with promotion).

### Cron-channel branch is stuck

The cron workflows force-reset their channel branch to `main` on every run, so a botched merge state self-heals on the next cron tick. To force a manual re-sync without waiting:

```bash
gh workflow run "Nightly Release" --ref main -f dry_run=true   # smoke-test only
gh workflow run "Nightly Release" --ref main                   # real run
```
