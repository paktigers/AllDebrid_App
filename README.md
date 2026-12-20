<p align="center">
  <img src="docs/hero.png" alt="AllDebrid Mobile: links, torrents, downloads and a 4K player" width="100%">
</p>

<h1 align="center">AllDebrid Mobile</h1>

<p align="center">
  <b>Premium links, torrents and a 4K player for Android.</b><br>
  An unofficial Android app for your <a href="https://alldebrid.com">AllDebrid</a> account: generate links in bulk, manage torrents,
  download with pause / resume, and stream with a built-in player.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Download the latest APK" src="https://img.shields.io/badge/Download-latest%20APK-7c6cff?style=for-the-badge&logo=android&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white">
  <img alt="Player: Media3 ExoPlayer" src="https://img.shields.io/badge/player-Media3%20ExoPlayer-22d3ee">
  <img alt="Decoders: FFmpeg" src="https://img.shields.io/badge/decoders-FFmpeg-4c8ef7">
  <img alt="Chromecast" src="https://img.shields.io/badge/Chromecast-supported-fbbf24">
  <img alt="Theme: dark and light" src="https://img.shields.io/badge/theme-dark%20%26%20light-7c6cff">
</p>

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screens/01_generate.png" width="200"><br><sub><b>Paste &amp; generate</b></sub></td>
    <td align="center"><img src="docs/screens/02_results.png" width="200"><br><sub><b>Tap for actions</b></sub></td>
    <td align="center"><img src="docs/screens/03_torrents.png" width="200"><br><sub><b>Torrent manager</b></sub></td>
    <td align="center"><img src="docs/screens/04_downloads.png" width="200"><br><sub><b>Pause, resume, stop</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screens/05_history.png" width="200"><br><sub><b>History</b></sub></td>
    <td align="center"><img src="docs/screens/07_usage.png" width="200"><br><sub><b>Usage &amp; quota</b></sub></td>
    <td align="center"><img src="docs/screens/08_settings.png" width="200"><br><sub><b>Settings, app lock, updates</b></sub></td>
    <td align="center"><img src="docs/screens/light_03_torrents.png" width="200"><br><sub><b>Light theme</b></sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screens/09_player_illustration.png" width="640"><br>
  <sub>The built-in player (illustration of the controls).</sub>
</p>

## Features

**Links and torrents**
- Paste hoster links and magnets in one box (or pick a `.txt` / `.torrent` file); the app recognises each type.
- **Bulk generate** with password support, a **link check** that tells dead from alive without using quota, and a clear list of unsupported hosts.
- **Clipboard detect:** copy a link, open the app, and it offers to generate it.
- Open `.torrent` files and `magnet:` links straight from your file manager or browser, or share links to the app.
- **Torrent manager:** filters (All / Ready / Active / Error) with counts, choose only some files, restart, delete, live progress, speed and seeders.

**Downloads**
- Own download manager with **Pause, Resume and Stop** under every file, parallel downloads and automatic retry.
- Keeps running in the background with a progress notification; unfinished downloads wait as *paused* after you close the app.
- When a direct link expires, **Retry** makes a fresh one and continues the same partly downloaded file.

**Built-in player**
- **4K / HDR**, hardware decoding first, with **FFmpeg software decoders** (DTS, AC3, E-AC3, TrueHD, HEVC, VP9, ...) as an automatic fallback.
- Subtitles: embedded tracks or your own `.srt` / `.vtt` / `.ass`, with **style** (size, colour, background, edge) and **delay**.
- Audio track, quality and aspect-ratio pickers, playback speed, media info, **resume** where you stopped.
- **Chromecast:** the original file is sent to your TV, and the app tells you what your Chromecast model will do with it.

**More**
- **History** of generated links and torrents with copy, share, CSV export and re-download.
- **Usage & quota:** premium days left, host quotas and a 14-day graph.
- **App lock** with your phone's lock (fingerprint, face, PIN, pattern) or an app PIN.
- Multiple API keys and browser PIN login, dark and light theme.
- **In-app updates** that install over the old app, with the release notes shown before you update.

## Player controls

| Gesture / button | Action |
|---|---|
| Double-tap right / left side | +10 s / -10 s |
| Swipe up or down on the right half | Volume |
| Swipe up or down on the left half | Brightness |
| Pinch with two fingers | Zoom (up to 5x) |
| Lock icon (bottom bar) | Ignore all touches; tap the screen and press the unlock icon to unlock |
| Mute icon, `Aspect`, `CC`, `Audio`, `Quality` | Mute, aspect ratio, subtitles, audio track, quality |
| `...` menu | Media info, subtitle style, subtitle delay, speed, decoder, reset zoom, open in another player |
| Cast icon | Play on your TV |

## Install

1. Open the **[Releases](../../releases)** page and download `AllDebrid.apk` from the newest release.
2. Open the file. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Start the app and add your API key: tap the key button, then **Add API key** (get it at <https://alldebrid.com/apikeys>) or use **Browser PIN login**.
4. You need an AllDebrid **premium** account.

### Updating

Open the app: it checks for new releases by itself (or use **Settings > Check for updates**). The update window shows what changed;
tap **Download & install**. Your keys, history and settings stay.

## For maintainers

- Every build is published as a GitHub Release with notes taken from [`RELEASE_NOTES.md`](RELEASE_NOTES.md) plus the list of commits.
  Edit that file before each release; [`CHANGELOG.md`](CHANGELOG.md) keeps the history.
- Changing only documentation (`docs/`, any `.md` file) does **not** start a build.
- Signing key, secrets and the update flow: [`docs/UPDATING.md`](docs/UPDATING.md).
- Building the APK yourself (GitHub Actions or Android Studio): [`docs/BUILD.md`](docs/BUILD.md).

## Troubleshooting

| Problem | What to do |
|---|---|
| *Decoding failed* / no picture or sound | The player switches to software decoding by itself. You can also use `...` > **Decoder** > *Software first*, or **Open in another player**. |
| 4K stutters | Use `...` > **Decoder** > *Hardware first*. Software decoding of 4K needs a fast phone. |
| TV looks softer than the phone | The Chromecast decodes the file itself. Older models show 1080p at most and cannot play HEVC; a Chromecast Ultra or Google TV is needed for 4K. |
| Link says *expired* | Press **Retry** under the download: it makes a fresh link and continues. |
| Forgot the app PIN | Use *Unlock with phone lock* on the lock screen (if you enabled it); otherwise clear the app data. |

## Privacy and permissions

- Your API key stays on your phone. The app talks only to AllDebrid, GitHub (update check) and Google Cast. There are no analytics or ads.
- Permissions: Internet; notifications and a foreground service (download progress); *Install unknown apps* (only for updates); storage on Android 9 and older.

## Built with

Android (Java, WebView interface), [Media3 / ExoPlayer](https://developer.android.com/media/media3), [NextLib](https://github.com/anilbeesetti/nextlib) (FFmpeg decoders), Google Cast, the [AllDebrid API](https://docs.alldebrid.com).

## Disclaimer

This is an **unofficial** app. It is not affiliated with, endorsed by or sponsored by AllDebrid. The AllDebrid name and logo belong to their owners.
Use it only for content you have the right to access.

## License

Add a `LICENSE` file before sharing builds publicly. The bundled FFmpeg decoders are licensed under the GPL-3.0, so GPL-3.0 is the safe choice for this project.
