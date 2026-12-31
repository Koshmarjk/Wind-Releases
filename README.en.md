[Русская версия](README.md)

<a href="https://github.com/Koshmarjk/Wind-Releases/releases/latest"><img src="assets/banner.png" alt="Wind — your music. Your rules. Your style." width="100%"></a>

# <img src="assets/icon.png" width="44" height="44" alt=""> Wind

**Your music. Your rules. Your style.**

[![Download latest APK](https://img.shields.io/badge/download-latest%20APK-ff5f9e?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Koshmarjk/Wind-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)](#install)
[![License](https://img.shields.io/badge/license-KANC%20v1.0-111111?style=for-the-badge)](LICENSE)
[![Not affiliated with Spotify](https://img.shields.io/badge/not%20affiliated-Spotify%20AB-ff5f9e?style=for-the-badge)](#disclaimer)

[Download latest](https://github.com/Koshmarjk/Wind-Releases/releases/latest) · [All releases](https://github.com/Koshmarjk/Wind-Releases/releases) · [Issues](https://github.com/Koshmarjk/Wind-Releases/issues)

---

**Wind** is an independent player for Android 8.0 and newer: a lightweight shell around the official Spotify web player, rebuilt for a phone, plus its own offline library. No patched APKs, no root, no traffic interception. Works with a regular Spotify account, including Free.

Wind is not affiliated with Spotify AB and does not unlock Spotify Premium. Ads still play: during ad breaks Wind only mutes audio and adapts the layout.

> **Official builds** are published only here, in [Wind-Releases](https://github.com/Koshmarjk/Wind-Releases/releases). Each release ships `wind-v<version>.apk`, `SHA256SUMS.txt` and `wind-v<version>.apk.sha256`.

---

## Screenshots

Captured on Android in the Russian locale. The Wind interface follows your system language (**English** or **Russian**); Spotify's own content stays in your account's language.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/home.jpg" width="230" alt="Home"><br><b>Home</b></td>
    <td align="center"><img src="assets/screenshots/now-playing.jpg" width="230" alt="Now Playing"><br><b>Now Playing</b></td>
    <td align="center"><img src="assets/screenshots/lyrics.jpg" width="230" alt="Lyrics"><br><b>Full-screen lyrics</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/search.jpg" width="230" alt="Search"><br><b>Search</b></td>
    <td align="center"><img src="assets/screenshots/library.jpg" width="230" alt="Library"><br><b>Library</b></td>
    <td align="center"><img src="assets/screenshots/palette.jpg" width="230" alt="Palettes"><br><b>Color palettes</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/queue.webp" width="230" alt="Queue"><br><b>Queue</b></td>
    <td align="center"><img src="assets/screenshots/hub.webp" width="230" alt="Wind Hub"><br><b>Wind Hub</b></td>
    <td align="center"><img src="assets/screenshots/media-art.jpg" width="230" alt="Player artwork"><br><b>Player artwork</b></td>
  </tr>
</table>

---

## Features

### Interface

- **A mobile layout that fits** — bottom navigation for **Home / Search / Library**, large cards, readable lists, a redesigned mini-player, and working **Queue** and **Connect to a device** panels.
- **Figma-style Now Playing** — prominent cover art, centered title and artist, timecodes and large controls; consistent queue, repeat, shuffle and full-screen icons.
- **Synced ♥ and playback states** — the heart reads the track's real state from Spotify's menu and lights up when the song is in Liked Songs; active shuffle and repeat are accented (repeat-one gets a “1” badge).
- **Full-screen lyrics** — open lyrics under the controls, then expand to a full-screen view with large scrolling lines.
- **12 palettes + custom colors** — AMOLED, Classic, Ocean, Iris, Berry, Amber, Graphite and more; or build your own **HEX/RGB** slots for Accent, Header and Cards with live preview and automatic contrast.
- **Site-wide background gradient** — 4 presets (Sunset, Aurora, Neon, Forest), three HEX/RGB stops, angle 0–360° and preview.
- **Large lists and cards** — enlarged track rows, labels, chips and search field.

### Android integration

- **Background playback** — Wind pauses hidden player rendering; local files use no Wi-Fi lock; energy saver is optional in the menu.
- **Media controls** — notification, lock screen and system media session with title, artist and cover art; headset and Bluetooth buttons work.
- **Fast, stable SPA navigation** — early viewport and CSS at `document-start`, Spotify route detection, smooth transitions without desktop flashes and last-route restore.
- **Clear failure handling** — offline banner backed by a real network check, a 504 screen with **Retry** and **Open Search**, one fallback `/` → `/search` per session.
- **English & Russian UI** — strings, menus, dialogs and injected labels follow the Android system language; other locales fall back to English.
- **Updates** — built-in GitHub check on launch and on request; installation only after signature, SHA-256 and user approval.
- **Local library and queue** — your own MP3/FLAC files and downloads, reorderable queue, three shuffle modes, repeat.

---

## Install

1. Open the [latest release](https://github.com/Koshmarjk/Wind-Releases/releases/latest) and download `wind-v<version>.apk`.
2. Compare the file's SHA-256 with `SHA256SUMS.txt` from the release.
3. Verify the APK signature (see below) — the certificate must match Wind's fingerprint.
4. Allow installing from unknown sources for your browser or file manager, open the APK and confirm installation. You can revoke the permission afterwards.
5. Sign in to Spotify with your **email and password** on the official login page. Google sign-in does not work in the embedded WebView. In some regions a VPN is required — Wind shows a hint if Spotify answers “not available in your region”.

| | |
|---|---|
| **Android** | 8.0+ (minSdk 26, targetSdk 34), current Android System WebView recommended |
| **Package** | `com.koshmarjk.koshplay` |
| **Version** | 3.6.12 (`versionCode 372`) |
| **Signing** | official Wind release key (fingerprint below) |
| **Checksums** | `SHA256SUMS.txt` and `wind-vX.Y.Z.apk.sha256` in release assets |
| **Updating from v2.x** | the package changed from `com.spotify.desktop.mobile` to `com.koshmarjk.koshplay`; Wind installs alongside the old app and saved settings/palettes do **not** migrate automatically |

### Verifying authenticity

```powershell
# Windows PowerShell
Get-FileHash .\wind-v3.6.12.apk -Algorithm SHA256
```

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt

# Signature (Android SDK Build Tools)
apksigner verify --print-certs wind-v3.6.12.apk
```

Wind certificate SHA-256:

```text
C9:63:A0:3F:2C:D4:6A:EF:D2:56:3E:CA:44:80:56:65:6E:B5:E9:3D:83:3C:C0:21:53:CD:F3:43:A6:3E:6E:BB
```

A build signed with any other key is not an official Wind release. Automatically generated GitHub archives of this repository contain accompanying materials only.

---

## Updates

- **In the app:** menu “⋯” → **Check for updates**. Wind reads the latest stable release from this repository, verifies the tag, size, SHA-256, package, version and APK signature, and only then offers installation.
- **Obtainium:** you can track [Wind-Releases](https://github.com/Koshmarjk/Wind-Releases/releases/latest) in [Obtainium](https://github.com/ImranR98/Obtainium).
- **Manually:** download the APK from a new release and install it over the previous one — the signature is the same, so data and settings are kept.

If Android reports an incompatible signature, do not uninstall your copy: save your files and settings first. Updating over a test build signed with a different key is not possible.

---

## FAQ

**Is this a cracked Spotify?** No. Wind does not patch Spotify or bypass its limits: it is an Android shell around the official `open.spotify.com` web player with its own mobile layout and native Android features.

**Are there ads?** Yes. Free accounts are supported and ads still play; Wind only mutes audio during ad breaks and adapts the interface. It does not unlock Premium.

**Do I need a VPN?** In some regions Spotify is unavailable without a VPN — Wind shows a hint then. The app itself uses no proxy and does not intercept traffic.

**What data leaves the device?** Login goes directly to Spotify. The update check contacts `api.github.com` (GitHub sees your IP and the `Wind-Android` User-Agent). Notification artwork is fetched from Spotify's CDN. Your local library and settings stay on the device.

**Why did a Spotify element break?** Wind depends on the web player's DOM, and Spotify changes it without notice. The goal is “breaks rarely, fixed quickly”, not a lifetime guarantee. Report issues in [Issues](https://github.com/Koshmarjk/Wind-Releases/issues).

**Which languages are supported?** Russian and English, following the Android system language. Other locales fall back to English.

---

## Source code

Wind is a **closed-source** project: development happens in the private `Koshmarjk/Wind` repository. Only official builds, checksums and signatures are published publicly — in this repository, [Wind-Releases](https://github.com/Koshmarjk/Wind-Releases/releases). There is no source code here, but there is everything you need to verify APK authenticity and follow updates.

---

## Author & credits

<table>
<tr>
<td width="130"><img src="assets/author-avatar.jpg" width="120" alt="Koshmarjk"></td>
<td valign="top">
<b>Koshmarjk</b> · GitHub: <a href="https://github.com/Koshmarjk">@Koshmarjk</a><br>
Idea, Android shell, mobile UI, theming, integration and documentation.<br>
Community contributions from <a href="https://github.com/prodav509">prodav509</a>: PRs #1–#6 (phone controls, stable themes, custom colors, seamless SPA routes).<br>
Wind is the new name of the <code>Koshmarjk/spotify-desktop-mobile</code> project (formerly KoshPlay); attribution files (<code>LICENSE</code>, <code>NOTICE</code>, <code>AUTHORS.md</code>) are preserved.
</td>
</tr>
</table>

Like Wind? Star the repo, share it with a friend, or open a useful issue. 💚

---

## Disclaimer

- Wind is an **unofficial** project. It is **not affiliated with, endorsed by or sponsored by Spotify AB**. “Spotify” and the Spotify logo are trademarks of Spotify AB; Wind does not use Spotify's logo as its brand identity.
- Wind **does not block, skip or bypass advertisements** and does not unlock Premium features. Free accounts are supported; ads still play. During ad breaks Wind mutes audio and adapts the layout.
- Spotify's Terms of Service and your local laws still apply. Use Wind only with your own account and at your own discretion.
- The author is not liable for account restrictions, data loss or any other damage. There is no warranty — see [LICENSE](LICENSE) (KANC v1.0).
- Wind depends on the official web player's DOM; Spotify can change it at any time.

---

© 2026 [Koshmarjk](https://github.com/Koshmarjk) · [Original project](https://github.com/Koshmarjk/koshplay) · [KANC v1.0](LICENSE) · [NOTICE](NOTICE) · [AUTHORS](AUTHORS.md)
