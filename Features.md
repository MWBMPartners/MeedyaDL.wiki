# Features Guide

A tour of what MeedyaDL can do. For fixes, see [Troubleshooting](Troubleshooting). The in-app Help has the full detail for each setting.

MeedyaDL downloads from **Apple Music**: songs, albums, playlists, artist pages, music videos and your personal library. Other services are planned but are not available yet.

---

## Quality and Fallback

**Audio.** Pick the format you want, such as Lossless (ALAC), Dolby Atmos or AAC. If a format is not offered for a track, MeedyaDL tries the next one on your fallback list. The default order is:

> ALAC, then Atmos, then AC3, then AAC Binaural, then AAC, then AAC Legacy

Turn the fallback list on and reorder it in **Settings > Codec & Resolution**. You can also remove a format from the list and add it back later. The list can never be left empty.

If only some tracks of an album come back in your chosen format, MeedyaDL fills the gaps with a more common format and leaves the files that already worked alone.

**Video.** Resolution is a ceiling: you get the best the video has at or below your choice. The video format list (for example H.265 then H.264) is set in the same place.

**Artist pages.** When you paste an artist link, choose which kinds of releases to get (main albums, singles and EPs, compilations, live albums, top songs, music videos). MeedyaDL also avoids downloading the same song twice across those choices.

---

## Extra-Format Copies

**Companion Downloads** (in **Settings > Codec & Resolution**) give you more than one format of the same music in one go, for example a Dolby Atmos copy for good equipment and a lossless one that works everywhere.

| Mode | What it does |
| --- | --- |
| **Disabled** | No extra copies. |
| **Atmos to Lossless** (default) | A Dolby Atmos download also gets an ALAC copy. |
| **Atmos to Lossless + Lossy; ALAC to Lossy** | Atmos also gets ALAC and AAC copies. An ALAC download also gets an AAC copy. |
| **Specialist to Lossy** | Atmos or ALAC downloads also get an AAC copy. |
| **Atmos to All Formats** | Atmos also gets AC3, ALAC and AAC copies. |
| **Custom** | You tick exactly which formats you want. |

- Extra copies are made after the main download's lyrics and file names are finished.
- **They never replace a file.** If a file with the same name is already there, that copy is skipped and the Activity page says so. Downloading an album again does not refresh extra copies already in the folder.
- Each extra copy gets the same lyrics files as the main download.
- Files get a short label such as `[Dolby Atmos]` or `[Lossless]` so copies can sit side by side. Standard AAC has no label.

**Music video companions.** Optionally, MeedyaDL also fetches the music video for a track when Apple Music has one. This is in **Settings > Codec & Resolution > Video Quality** and needs your developer details (see the in-app Help, Animated Artwork).

---

## Lyrics

Configure in **Settings > Lyrics**.

- **Word-by-word lyrics (Enhanced LRC)** are on by default. Where Apple Music has word-by-word timing, you get karaoke-style lyrics. Other songs get ordinary line-by-line lyrics. A **Test word-level lyrics connection** button checks it works for you.
- The order is: word-by-word lyrics first, then the other lyric files made from them, then file renaming last.
- **Extra-format copies get the same lyrics** as the main download, and a better set of lyrics found with an extra copy can improve the main file's lyrics.
- **Lyrics format fallback** (on by default) tries other lyric formats when the first does not cover every track.
- **Other formats:** WebVTT, Rich SRT (styled subtitles, on by default), ASS, subtitles embedded in the file, and the open Lyricsfile (`.lyrics`) format. Most are off by default.

---

## Tags in Your Files

After a download, MeedyaDL adds extra information to your files, such as record label, copyright, release dates, advisory label and Apple Digital Master status.

- **Last-updated date.** Files record the date Apple Music last updated the release, as it stood when you downloaded it. Library Scan uses this to tell when an album has changed.
- **Apple Music IDs.** Files also record the album's Apple Music number (and the song's number), including earlier numbers if Apple Music changed them, so a release can still be recognised later.
- **Album by album.** When one download covers several albums, each file is tagged from its own album.
- **Explicit and Clean labels** are added to album folders and file names (on by default).
- Optional extras: cover art saved with your chosen file name, a cover art upgrade from another catalogue (off by default), animated cover art, loudness (ReplayGain) tags, AcoustID fingerprinting, links to the same album on other music services (needs an access key), and MusicBrainz video discovery.
- **Language lists.** Metadata language and the interface language lists show real language names, in a sensible order. The app runs in English; German and French translations are not complete yet, so they are only kept for people who chose them earlier.

---

## Library Scan

The **Library** page looks through a folder of music you have already downloaded with MeedyaDL. For each album it shows whether songs or formats are missing, and whether Apple Music has updated the album since.

Press **Re-download** on a row:

- **Missing songs or formats:** only what is missing is fetched. Songs already in the folder are kept.
- **Only "Content updated":** the album is downloaded again only if **Overwrite Existing Files** is on in **Settings > General > Preferences**.
- If your files carry labels such as `[Explicit]` or `[Lossless]`, a re-download may add a second copy beside them, so MeedyaDL asks first.

---

## The Queue

- The queue is saved, so it survives closing the app. Waiting downloads resume on restart. Failed ones are kept so you can review and retry them.
- Export the queue to a `.meedyadl` file and import it on another computer.
- Albums that only partly downloaded can be retried for just the missing songs.
- **After Queue Completes** can do nothing, open the folder, play a sound, close MeedyaDL, or restart, sleep or shut down the computer.
- Before a download, MeedyaDL checks your internet connection and that the output folder can be written to. If you are offline, downloads wait in the queue and start when you are back online.
- If a feature or service is ever paused for a while, the app shows a clear notice and it comes back by itself.

---

## Notifications

Messages always appear inside MeedyaDL. In **Settings > General > Notifications** you decide when your computer also shows them as system notifications:

- **When:** by default, only while MeedyaDL is not in front or your pointer is on another screen. You can also choose another-screen only, or always.
- **Which:** by default, only important messages (downloads finishing or failing, the queue finishing, a copied link, a shut-down warning, an update). You can widen this.
- **Style:** in-app only, system and in-app (default), or system only.
- Each kind of event has its own on/off switch. When several downloads finish close together, they are summed up in one notification.

---

## Keyboard Shortcuts

Use **Cmd** on a Mac and **Ctrl** on Windows and Linux.

| Shortcut | What it does |
| --- | --- |
| Cmd/Ctrl + D | Download page |
| Cmd/Ctrl + J | Queue |
| Cmd/Ctrl + L | Library |
| Cmd/Ctrl + Y | History |
| Cmd/Ctrl + K | Activity |
| Cmd/Ctrl + , | Settings |
| Cmd/Ctrl + Shift + . | Abort every active and waiting download (asks first) |
| Cmd/Ctrl + Shift + ? | Show the list of shortcuts |

---

## GAMDL Versions

MeedyaDL uses a download tool called GAMDL. See your version in **Settings > Tools**.

- **Recommended: 3.9.1.** This is the newest version MeedyaDL has tested.
- **GAMDL 3.9.0 is refused** because it cannot download the AAC Legacy formats.
- **GAMDL 4 is an optional, untested trial.** It is never installed unless you ask for it in **Settings > Tools > GAMDL Version Management**. Use **4.0.2** or newer: 4.0.0 and 4.0.1 are refused because of known problems. If anything goes wrong, go back to 3.9.1 and please report it. See the in-app Help, External Tools.
- Windows on ARM and 32-bit ARM Linux stay on older versions that can be installed there.

---

## Crash Reporting

- Crash and error reports are saved on your own computer, and old ones are cleaned up automatically.
- In **Settings > Advanced > Error Reporting** you can report a problem to GitHub. A pre-filled issue opens in your browser, and you see exactly what would be shared first.
- Optional anonymous crash reporting is **off** until you switch it on. MeedyaDL asks once after setup, and you can change your answer in **Settings > Advanced**.
