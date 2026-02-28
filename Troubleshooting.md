# Troubleshooting

Common issues and how to resolve them.

## Downloads

### Dolby Atmos / Lossless downloads fail

**Symptom:** Downloads fail with "format not available" or similar codec errors.

**Solution:** MeedyaDL has a built-in fallback chain (Settings > Quality > Fallback). When a preferred codec isn't available for a track, it automatically tries the next codec in your priority order (e.g., Atmos → ALAC → AAC → AAC Legacy).

If fallback isn't working:
1. Open **Settings > Quality** and check that **Enable Fallback Chain** is toggled on
2. Check the **Fallback** tab to verify the codec order
3. Ensure you're running **GAMDL 2.9.1 or later** — the setup wizard installs this automatically

### Cookies expired while the app was open

**Symptom:** Downloads fail after the app has been open for a while, even though cookies were valid at startup.

**Solution:** MeedyaDL checks cookies before every download. If your cookies have expired, you'll see an amber warning banner with a link to **Settings > Cookies** where you can re-import fresh cookies.

### Queue doesn't start automatically

**Symptom:** Downloads stay in "Queued" state and don't start.

**Solution:** Check **Settings > General** — if **Auto-Start Queue** is disabled, you need to click "Start Queue" on the Queue page manually.

## Wrapper

### Wrapper service unreachable

**Symptom:** Yellow toast notification saying "Wrapper service at http://... timed out — check that it is running."

**Solution:** See the detailed troubleshooting steps below.

#### Step 1 — Check the URL

Open **Settings > Advanced** and verify the **Wrapper Account URL**:
- Local wrapper: `http://127.0.0.1:30020`
- Remote wrapper (e.g., Raspberry Pi): `http://192.168.x.x:30020` — use the device's LAN IP, not `127.0.0.1`

#### Step 2 — Test with curl

From a terminal on the machine running MeedyaDL:
```
curl -v http://192.168.x.x:30020
```
- **Response (any status)** → wrapper is reachable, check the URL in MeedyaDL matches exactly
- **"Connection refused"** → nothing listening on that port; wrapper may not be running
- **"Connection timed out"** → host unreachable; check network/firewall
- **"Could not resolve host"** → wrong hostname or IP

#### Step 3 — Check the wrapper is running

SSH into the wrapper host and check:
- **Docker:** `docker ps | grep wrapper` — if no output, start with `docker compose up -d`
- **Systemd:** `systemctl status wrapper`
- **Manual:** `ps aux | grep wrapper`

Check logs: `docker logs <container> --tail 50`

#### Step 4 — Check the port

On the wrapper host:
```
ss -tlnp | grep 30020
```
If it shows `127.0.0.1:30020`, the wrapper only accepts local connections — configure it to bind to `0.0.0.0`.

For Docker, verify port mapping: `docker port <container>` — should show `30020/tcp -> 0.0.0.0:30020`.

#### Step 5 — Check firewalls

- **Linux (ufw):** `sudo ufw allow 30020/tcp`
- **macOS:** System Settings > Network > Firewall
- **Windows:** Windows Defender Firewall > Inbound Rules

#### Step 6 — Verify in MeedyaDL

Click **Test Connection** in Settings > Advanced. You should see "Connected (Xms)".

## Error Reporting

### Viewing the Activity Log

The **Activity Log** (accessible from the Queue page) shows real-time diagnostic messages including:

- Which audio format priority chain GAMDL is using (e.g., "Using GAMDL native format priority: atmos → alac → aac")
- Fallback attempts when a format is unavailable ("Format not available — retrying with: alac")
- Network retry status
- Post-download enrichment progress (Enhanced LRC, artwork, AcousticID, ReplayGain)

### Reporting errors to the developer

When a download fails after exhausting all format fallbacks and retries, MeedyaDL automatically saves an **error report**. You can view and submit these reports in **Settings > Advanced > Error Reporting**:

1. Click **Report** next to the error
2. Review the information that will be shared (no personal data, download history, or account info is included)
3. Click **Open GitHub Issue** — a pre-filled issue opens in your browser
4. Add any additional context and submit

Error reports include: error message, error category, app version, OS/architecture, and GAMDL version. A GitHub account is required to submit.

## Dependencies

### Setup wizard shows tools as "missing"

**Solution:** Click **Install** next to each missing tool, or **Install All**. If a tool is already installed on your system, MeedyaDL will detect and reuse it.

### MP4Box installation fails

**Solution:** MP4Box uses platform-specific installers. If the primary download fails, MeedyaDL falls back to mirror downloads automatically. If both fail, install MP4Box manually from [GPAC](https://gpac.io/downloads/) and set the custom path in Settings > Tools.
