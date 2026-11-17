# Pre-Release Builds

MeedyaDL comes in four release channels, from least finished to most finished. Most people should stay on **Stable**. Pre-release channels only appear in the updater if you choose them.

> The in-app Help page **Release Channels** is the main guide. This page covers the same ground.

## The Four Channels

| Channel | Who it is for | Version ending |
| --- | --- | --- |
| **Alpha** | Early previews with rough edges. For invited testers, and not shown in the picker by default. | `-alpha.N` |
| **Beta** | Features that are nearly ready. | `-beta.N` |
| **RC** (Release Candidate) | The last check before a release becomes Stable. | `-rc.N` |
| **Stable** | Most people. The finished, tested version. | none |

Choosing a channel also includes everything more finished than it. For example, Beta also offers RC and Stable releases, but never Alpha ones.

New Alpha, Beta and RC builds come out whenever new work is ready, not on a fixed schedule. (Older Nightly, Weekly and Monthly channels no longer exist.)

## Supported Computers

| Computer | Installer |
| --- | --- |
| macOS, Apple Silicon | `.dmg` |
| Windows 64-bit | `.exe` |
| Windows on ARM | `.exe` |
| Linux 64-bit | `.deb`, `.rpm`, `.AppImage` |
| Linux ARM64 and 32-bit ARM (experimental) | `.deb`, `.rpm` |

macOS downloads are signed and checked by Apple, so they should open without a warning. Please do not run `xattr -cr` on the app.

## Switching Channels

1. Open **Settings > General** and scroll to the update settings at the bottom of **Preferences**.
2. Choose a channel from the **Update Channel** list. The channel alone decides which updates you are offered.
3. Save, then use **Check for Updates** (or wait for the next automatic check).
4. When an update is shown, choose **Download & Install**, then **Restart Now**.

Moving to a less finished channel is always your choice, and the app asks you to confirm. MeedyaDL never changes your channel for you.

You can also download any release from the [Releases page](https://github.com/MWBMPartners/MeedyaDL/releases). Pre-releases carry a "Pre-release" badge.

## You Are Never Moved to a Less Finished Version

- An update check only shows releases from your channel, or a more finished one.
- If you are sent a link to a less finished build (for example an Alpha link while you are on Stable), the installer refuses it and says why. Change your channel first if you really want that build.

## Rolling Back to Stable

1. Open **Settings > General** and set **Update Channel** to **Stable**.
2. Click **Check for Updates**. The next Stable release is offered.
3. If you are running a pre-release, the **Updates** page may also offer a roll-back to the latest Stable release.

Or download the [latest stable release](https://github.com/MWBMPartners/MeedyaDL/releases/latest) and run the installer. It replaces the pre-release.

## Version Names

```text
1.13.0             Stable
1.13.0-rc.1        Release candidate
1.13.0-beta.1      Beta
1.13.0-alpha.56    Alpha
```

The number after the channel name goes up with each build. You do not pick it.

## Reporting Problems on a Pre-Release

Please include:

- The exact version, as shown on the **About** page in Help (including the ending, for example `-alpha.56`).
- Which **Update Channel** you chose.
- The steps that cause the problem, and the relevant lines from the logs. **Settings > Advanced > Diagnostics** has an **Open folder** button that shows where the logs are.

## Common Questions

**I do not see the pre-release update.** You must choose a channel that includes it. Stable users never see Alpha, Beta or RC updates.

**Installers are missing from a new release.** Builds for all computers take a while to finish. Check again after a little time.
