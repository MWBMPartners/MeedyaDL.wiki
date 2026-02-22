# Pre-Release Builds

Pre-release builds allow testing new features and changes before they reach the stable release channel. They are built from the `meedyadl-v2` feature branch and published as pre-release GitHub Releases.

## Overview

| | Stable Releases | Pre-Releases |
| --- | --- | --- |
| **Branch** | `main` | `meedyadl-v2` |
| **Workflow** | `release.yml` | `pre-release.yml` |
| **Trigger** | Merge Release PR → tag push | Pre-release tag push or manual dispatch |
| **GitHub Release type** | Draft (publish manually) | Published immediately (marked as pre-release) |
| **Auto-updater** | Shown to all users | Only shown when "Include Pre-Release Versions" is enabled |
| **Version format** | `v0.3.22` | `v0.4.0-alpha.1`, `v0.4.0-beta.2`, `v0.4.0-rc.1` |

## Build Platforms

Pre-release builds use the same 6-platform build matrix as stable releases:

### Tier 1 — Stable

| Platform | Architecture | Installer |
| --- | --- | --- |
| macOS | Apple Silicon (ARM64) | `.dmg`, `.app` |
| Windows | x64 (64-bit) | `.exe` (NSIS) |
| Windows | ARM64 | `.exe` (NSIS) |
| Linux | x64 | `.deb`, `.AppImage` |

### Tier 2 — Experimental

| Platform | Architecture | Installer |
| --- | --- | --- |
| Linux | ARM64 | `.deb`, `.rpm` |
| Linux | ARMv7 | `.deb`, `.rpm` |

## How to Trigger a Pre-Release Build

There are three ways to trigger a pre-release build:

### Option A: Push a Tag (Recommended)

Create a pre-release tag on the `meedyadl-v2` branch and push it. The workflow triggers automatically.

**In VS Code:**

1. Make sure you're on the `meedyadl-v2` branch (check the bottom-left status bar).
2. Open the integrated terminal (<kbd>Ctrl</kbd>+<kbd>`</kbd> or **Terminal > New Terminal**).
3. Create and push the tag:

   ```bash
   git tag v0.4.0-alpha.1
   git push origin v0.4.0-alpha.1
   ```

4. Go to **GitHub > Actions > Pre-Release** to watch the build progress.

**One-liner:**

```bash
git tag v0.4.0-alpha.1 && git push origin v0.4.0-alpha.1
```

### Option B: Manual Dispatch (CLI)

No tag needed — run the workflow directly:

```bash
gh workflow run "Pre-Release" --ref meedyadl-v2 -f version=0.4.0-alpha.1
```

### Option C: Manual Dispatch (GitHub UI)

1. Go to **GitHub > Actions > Pre-Release**.
2. Click **"Run workflow"**.
3. Select the `meedyadl-v2` branch.
4. Enter the version (e.g., `0.4.0-alpha.1`) — **without** the `v` prefix.
5. Click **"Run workflow"**.

## Version Naming Convention

| Stage | Example | When to Use |
| --- | --- | --- |
| Alpha | `v0.4.0-alpha.1` | Early development, features incomplete |
| Alpha | `v0.4.0-alpha.2` | Increment for each new alpha build |
| Beta | `v0.4.0-beta.1` | Feature-complete, still testing |
| RC | `v0.4.0-rc.1` | Release candidate, nearly ready for stable |
| Stable | `v0.4.0` | Merged to `main`, handled by `release.yml` |

The version **must** match the format `X.Y.Z-(alpha|beta|rc).N`. The workflow validates this and will fail if the format is wrong.

### Progression Example

A typical pre-release cycle:

```
v0.4.0-alpha.1  →  First test build
v0.4.0-alpha.2  →  Bug fixes
v0.4.0-alpha.3  →  More features added
v0.4.0-beta.1   →  Feature-complete, testing
v0.4.0-beta.2   →  Bug fixes from beta testing
v0.4.0-rc.1     →  Release candidate
v0.4.0-rc.2     →  Final fix
v0.4.0           →  Stable release (via release.yml on main)
```

## Installing a Pre-Release

### From GitHub Releases

1. Go to [All Releases](https://github.com/MWBMPartners/MeedyaDL/releases).
2. Pre-releases are marked with a **"Pre-release"** badge.
3. Download the installer for your platform from the release assets.
4. Install as normal — it replaces the existing MeedyaDL installation.

### Via In-App Updater

1. Open MeedyaDL.
2. Go to **Settings > General > Preferences** (or **Updates > Update Preferences**).
3. Enable **"Include Pre-Release Versions"**.
4. Click **"Check for Updates"** (or wait for the next automatic check).
5. The update banner will show available pre-release versions with an amber **"Pre-Release"** badge.
6. Click **"Download & Install"**, then **"Restart Now"** when prompted.

> **Note:** Pre-release updates show a warning: *"This is a pre-release version and may contain bugs or incomplete features. Not recommended for production use."*

## Rolling Back to Stable

If a pre-release has issues, you can roll back to the latest stable release:

### Method 1: In-App Rollback Toggle

1. When running a pre-release version, the **Updates** page shows a **"Pre-Release Version"** indicator with a rollback toggle.
2. Enable the **"Roll back to official release"** toggle.
3. The app immediately re-checks for updates and offers the latest stable release as a rollback target.
4. Click **"Roll Back to Stable"**, then **"Restart Now"**.

### Method 2: Manual Download

1. Go to [Latest Stable Release](https://github.com/MWBMPartners/MeedyaDL/releases/latest).
2. Download the installer for your platform.
3. Install it — it replaces the pre-release version.

### Method 3: Disable Pre-Release Channel

1. Go to **Settings > General > Preferences** (or **Updates > Update Preferences**).
2. Disable **"Include Pre-Release Versions"**.
3. Future update checks will only show stable releases.

## How It Works Under the Hood

- Pre-release tags (`v*-alpha.*`, `v*-beta.*`, `v*-rc.*`) trigger `pre-release.yml` automatically.
- These same tags are **excluded** from `release.yml` (via `!v*-alpha.*` etc.) so only one workflow runs.
- The workflow uses the same 6-platform build matrix and signing secrets as the main release.
- Builds are published as `prerelease: true` (not draft), so they appear on the Releases page immediately.
- The app's "Include Pre-Release Versions" setting controls whether users see these versions in the update checker.
- All pre-release builds bundle dependencies (Python, GAMDL, FFmpeg, etc.) just like stable releases — users get a zero-setup experience.

## Deleting a Tag (Mistakes)

If you created a tag with the wrong version:

```bash
# Delete locally
git tag -d v0.4.0-alpha.1

# Delete from GitHub
git push origin --delete v0.4.0-alpha.1
```

Then delete the GitHub Release manually (if one was created), recreate the tag with the correct name, and push again.

## Troubleshooting

### Build fails with version format error

The version must match `X.Y.Z-(alpha|beta|rc).N` exactly. Common mistakes:

- `v0.4.0-Alpha.1` — stage must be lowercase
- `v0.4.0-dev.1` — `dev` is not a valid stage; use `alpha`
- `0.4.0-alpha.1` — missing `v` prefix (for tag push; manual dispatch omits the `v`)
- `v0.4.0-alpha` — missing the `.N` build number

### Builds succeed but no installers appear

Check the GitHub Actions logs. The release is created before builds complete. Wait for all 6 platform jobs to finish (~15-20 minutes). If a job fails, re-run it from the Actions tab.

### macOS build fails at signing

Ensure all 6 Apple signing secrets are configured in the repository settings. See [Required GitHub Secrets](https://github.com/MWBMPartners/MeedyaDL/blob/main/DEV_NOTES.md#required-github-secrets) in DEV_NOTES.md.

### Windows ARM64 "http status: 504"

Transient GitHub CDN timeout. Re-run the failed job — this is a network issue, not a code problem.

### Users don't see the pre-release update

Users must enable **"Include Pre-Release Versions"** in Settings > General > Preferences. This setting is off by default.
