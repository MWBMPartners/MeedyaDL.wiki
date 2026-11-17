# Troubleshooting

Common problems and how to fix them. The in-app Help has a longer **Troubleshooting** page, which is the main guide. When something goes wrong, MeedyaDL shows a short message, with the technical text folded under **Details**. Open **Details** when you report a problem.

Three quick checks fix many problems:

1. Check that you are online.
2. Re-import your cookies.
3. Look at the **Activity** page in the sidebar. It shows what MeedyaDL was doing.

## Downloads

### "Authentication failed"

Your Apple Music cookies have run out. Sign in to Apple Music in your browser, export your cookies again, and import the new file in **Settings > Cookies**. MeedyaDL checks cookies before every download and shows a warning with a link to Settings if they have expired.

### A format is not available

Not every track comes in every format. Turn on **Enable Fallback Chain** in **Settings > Codec & Resolution** so MeedyaDL tries the next format on your list. ALAC (lossless) is offered for the most tracks. Video resolution never causes this error, because it is only a ceiling.

### Only some tracks of an album downloaded

The special format you chose (such as Dolby Atmos) is not offered for every track. MeedyaDL downloads the missing tracks in a more common format and the Activity page shows "Gap-fill complete". If that also fails, choose a common format such as ALAC or AAC.

### An extra-format copy is missing

- A file with the same name was already there. Extra copies never replace a file. Move or rename the old file and download again.
- The format is not offered for that song. The Activity page says so.
- Downloading an album again does not refresh extra copies that are already in the folder.

### "Download queued, no internet right now"

If you are offline, the download is still added to the queue and starts by itself when the connection returns. If **Auto-Start Downloads** is off, press **Start** on the Queue page. Downloads that fail only because of your connection do not create an error report.

### Connection errors

MeedyaDL tries again by itself up to three more times. If your connection is down, all tries fail, so wait until you are back online and retry the item. If you use a VPN or work network and downloads fail, try turning the VPN off, or check that Apple Music is allowed.

### "Output directory is not writable"

MeedyaDL checks that it can write to your output folder before queueing. Common causes: a disconnected cloud or network drive, a full disk, missing permission, or a read-only drive. Check the folder opens in Finder or Explorer, check free space, or choose another folder in **Settings > General**.

### Content not found

The item was removed from Apple Music, the link is wrong, or it is not offered in your region. Open the link in your browser to check. If you paste a link from another country, MeedyaDL retries once with your own region. You can turn that off in **Settings > General**.

### Too many requests

Apple limits how many requests one account can make in a short time, usually part-way through a big album or discography. MeedyaDL pauses the queue by itself. Wait (often 1 to 2 hours or more), then press **Resume** on the Queue page. Only missing tracks are fetched. Download smaller batches to avoid it.

### The queue does not start

If **Auto-Start Downloads** is off in **Settings > General**, press **Start** on the Queue page.

### Retrying

- Every failed item has a **Retry** button on the Queue and History pages. Wrapper items also have **Retry without Wrapper**.
- **Retry all failed** is in the Queue page's **More** menu, and at the top of History.
- Retrying a partly downloaded album fetches only the missing songs. The **Library** page's **Re-download** button does the same for older albums.

## Wrapper

The wrapper is an optional extra program that most people do not need. See the setup guides in the sidebar and the in-app Help page **Wrapper Authentication**.

### "Wrapper unreachable" warning

A yellow message says MeedyaDL cannot reach the wrapper. It goes away by itself once the wrapper answers on a later download.

1. **Check the addresses** in **Settings > Advanced > Wrapper**. A wrapper on this computer uses `127.0.0.1`. A wrapper on another computer needs that computer's network address, never `127.0.0.1`.
2. **Check the wrapper is running.** With Docker, run `docker ps`. If it is missing, start it with `docker compose up -d`.
3. **Press Test Connection** in the same settings page. You should see "Connected" with a time.
4. **Check the firewall** on the wrapper's computer lets other computers connect, and that the wrapper accepts connections from other computers, not only itself.

### The decryption address

The **Wrapper Decryption Address** can stay blank. MeedyaDL then works it out from the wrapper's address (the same computer, standard port `10020`). Type your own only if your wrapper uses a different address or port. Which address fields you see depends on your GAMDL version.

### Every track is skipped when the wrapper is on

The wrapper's Apple Music sign-in has probably run out even though it looks like it is running. Sign in again (with the newer wrapper, press **Sign in to wrapper**), then retry.

### Running the wrapper on another computer

Change every address field to that computer's address. If only some point at it, downloads start and then fail part-way through.

### Auto-Retry without Wrapper

Turn on **Auto-Retry without Wrapper** in **Settings > Advanced > Wrapper** to re-queue a failed wrapper download using your cookies instead.

## Notifications

Messages always appear inside MeedyaDL. If a system notification does not appear, check in **Settings > General > Notifications** that:

- **System Notifications** is on and **Notification Style** is not "In-app only".
- The **when** setting allows it. By default a system notification only appears while MeedyaDL is not in front or your pointer is on another screen.
- The **which messages** setting includes that kind of message, and the switch for that event is on.
- You pressed **Save Changes**.

Also check your computer's own notification settings for MeedyaDL. **Send Test Notification** tries it straight away.

## App Problems

### MeedyaDL will not open

- **macOS:** Official downloads are signed and checked by Apple and should open without a warning. If you still see one, you may have an older download (disk images before September 2026 were not fully checked), a build you made yourself, or a download that was cut short. Download the current version again. If you must open an older one, right-click the app, choose **Open**, then click **Open**; or use **Open Anyway** in **System Settings > Privacy & Security**. Please do not run `xattr -cr`.
- **Windows:** If SmartScreen stops it, click **More info**, then **Run anyway**.
- **Linux:** Install the missing system libraries with your package manager. For the AppImage, make it runnable with `chmod +x` first.

### MeedyaDL closes right after opening

1. Update to the latest version.
2. Delete `queue.json` from the app data folder. This clears the queue only.
3. If it still fails, delete `settings.json` from the same folder to go back to default settings.

| System | App data folder |
| --- | --- |
| macOS | `~/Library/Application Support/com.meedyasuite.meedyadl/` |
| Windows | `%APPDATA%/com.meedyasuite.meedyadl/` |
| Linux | `~/.local/share/com.meedyasuite.meedyadl/` |

### Settings do not save

MeedyaDL probably cannot write to its app data folder. Make sure your account can write there, or delete `settings.json` there to go back to defaults.

## Helper Tools

### A tool shows as missing

Open **Settings > Advanced > Setup** and press **Re-run Setup Wizard**, or press **Install** or **Reinstall** next to the tool in **Settings > Tools**. If you installed a tool yourself with a package manager, MeedyaDL uses that copy and leaves its updates to the package manager.

### MP4Box will not install

If the first download fails, MeedyaDL tries another source. If both fail, install MP4Box yourself from [GPAC](https://gpac.io/downloads/) and choose its location in **Settings > Tools**.

### Python stopped working after a system update

If you told MeedyaDL to use a Python already on your computer and later upgraded it, reopen the **Python** step of the setup wizard. MeedyaDL offers a **Rebuild** button, or you can pick another Python.

### Downloads fail after trying GAMDL 4

GAMDL 4 is an untested trial. Turn off **Synced Lyrics Only** (Settings > Lyrics), make sure you are on 4.0.2 or newer, and if it still fails go back to GAMDL 3.9.1 in **Settings > Tools > GAMDL Version Management**. Please report what happened.

## Reporting a Problem

When a download fails for good, MeedyaDL saves an error report. In **Settings > Advanced > Error Reporting**, press **Report** next to it, check the preview of what would be shared (no download history or account details), and choose **Open GitHub Issue**. A GitHub account is needed to submit it.
