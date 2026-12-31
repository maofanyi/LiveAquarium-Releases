[简体中文](README.md) | [English](README.en-US.md)

<div align="center">
  <img src="assets/app-icon.png" width="96" alt="Live Aquarium app icon">
  <h1>Live Aquarium</h1>
  <p><strong>Watch six streaming platforms in one window</strong></p>
  <p>Windows 10 / 11 · Up to 20 streams with portrait groups · Record up to 4 streams at once</p>
  <p>
    <a href="https://github.com/maofanyi/LiveAquarium-Releases/releases/latest"><strong>Download latest</strong></a>
    · <a href="https://maofanyi.github.io/LiveAquarium-Releases/">Illustrated guide</a>
    · <a href="#community-and-support">Community and feedback</a>
  </p>
</div>

Live Aquarium brings **Douyu, Bilibili, Douyin, Huya, Twitch and YouTube** together on Windows. Watch a tournament on the main tile and keep player perspectives, commentary and other matches in view alongside it. Public rooms need no sign-in.

| Midnight | Bay Blue |
| :---: | :---: |
| [![Midnight with grouped portrait streams](assets/product-midnight.png)](assets/product-midnight.png) | [![Bay Blue with grouped portrait streams](assets/product-bay-blue.png)](assets/product-bay-blue.png) |

Select either screenshot to enlarge it. Both show the Chinese interface.

## Highlights

| Feature | What you can do |
| --- | --- |
| Layouts | Arrange up to 16 individual streams. Group up to three portrait streams in one tile to fit up to 20 streams overall. Drag to rearrange, resize with Ctrl + mouse wheel and save layouts as presets. |
| Automatic quality | Small tiles favor 720p, enlarged tiles favor 1080p, and single-stream or full-screen views favor the highest available quality. Manual choices take priority. |
| Playback lines | On Douyu, Bilibili, Douyin and Huya, switch lines in the quality menu when more than one line offers the same quality. Manual choices stay locked. Switch back to Automatic to try another line at the same quality after repeated stalls. Douyu and Huya also support switching after a disconnection or sustained severe frame drops. |
| Audio | Click a stream to hear it, or hold Shift to select several. Adjust each volume separately. Optional volume leveling smooths sustained differences while preserving your relative settings. |
| Follows and chat | Sign in to Douyu, Bilibili or Huya to import selected follows and send messages. Toggle on-screen chat globally or per stream. Douyu also supports chat level filters, live events and gift statistics. |
| Highlights and fan badges | Read highlighted messages on Douyu, Bilibili, Huya and Douyin in the chat panel or enable video bubbles. Click for details and set each duration separately. Filter regular messages by minimum badge level on each platform. |
| Recently watched | Use the sort button next to Online to find streams you watched recently. Choose Custom order to restore your list. |
| Replay and recording | Clip up to the last two minutes as a GIF or MP4. Record up to four original streams independently and optionally merge segments when recording ends. |
| Appearance and settings | Switch between Midnight and Bay Blue. The toolbar adapts to tile width. Turn off Auto-compact toolbar in Playback settings to keep all controls visible. Export and import your channel list, groups, settings, presets and layout. |

This is the official repository for installers, guides and checksums. The application source code is private. See the [release notes](https://github.com/maofanyi/LiveAquarium-Releases/releases) for changes in each version.

## Download and Install

Current version: **1.18.0**

| Channel | Installer | Notes |
| --- | --- | --- |
| [GitHub Releases](https://github.com/maofanyi/LiveAquarium-Releases/releases/latest) | `LiveAquarium-Setup-1.18.0.exe` | Full installer; recommended |
| [Gitee Releases](https://gitee.com/ntrmao/DouyuMonitor-Releases/releases) | `LiveAquarium-Setup-1.18.0-Lite.exe` | Lite installer; downloads and verifies `yt-dlp` when YouTube or Twitch is first used |

Requires 64-bit Windows 10 or Windows 11. A GPU with D3D11VA support and a current stable driver is recommended. Multiple simultaneous streams consume GPU, CPU, memory, and network bandwidth.

<details>
<summary><strong>Installer verification and Windows security notice</strong></summary>

The app does not currently have an Authenticode signature, so Windows may show an “Unknown publisher” warning on first launch. Download only from the official release pages above and verify SHA-256 when needed:

```powershell
Get-FileHash -Algorithm SHA256 '.\LiveAquarium-Setup-1.18.0.exe'
```

GitHub full installer:

```text
2c0fe4ac9e52fee1c46ed2efd23f8eccb4f583229b3a23ec9b454fbf7cad258f
```

Gitee lite installer:

```text
176ccad6a164f375008fbefa85711154082ca92566a3f0ca18623677a8d8ca6a
```

</details>

## Get Started in Three Steps

1. Select **Add Streamer** and paste a supported live-room URL.
2. Choose or adjust a layout, then drag streamers into place.
3. Click a tile to switch audio focus; hold Shift to select multiple audio rooms.

To import follows, open **Settings → Personal account**, choose Douyu, Bilibili or Huya, then sign in on the platform’s own page and select the channels to add.

Press `Ctrl+Alt+B` to mute and hide the app. Press it again or click the tray icon to restore the window.

- [Illustrated online guide](https://maofanyi.github.io/LiveAquarium-Releases/)
- [Chinese text guide](docs/使用说明.md)
- [Illustrated offline guide](docs/user-guide-english.html) — download the repository and open it in a browser

Replay the onboarding guide and multi-room audio tips under **Settings → Help**. Press / for mouse and keyboard shortcuts.

## Community and Support

<table>
  <tr>
    <td align="center" width="240">
      <strong>Official community and feedback</strong><br><br>
      <img src="assets/official-community-qq.png" width="180" alt="QR code for the official Live Aquarium QQ group"><br><br>
      QQ group: <code>796651138</code><br>
      Share feedback, report issues, or suggest improvements
    </td>
    <td align="center" width="240">
      <strong>Support the author</strong><br><br>
      <img src="assets/alipay-support-qr.png" width="180" alt="Alipay QR code for supporting the author"><br><br>
      Voluntary support only<br>
      No app features or commercial license are attached
    </td>
  </tr>
</table>

When reporting an issue, include the app version, reproduction steps, and a diagnostics summary you have reviewed. Do not publish accounts, passwords, cookies, verification codes, complete logs, or other personal information.

## Data and Privacy

<details>
<summary><strong>Local data, anonymous statistics, and replay-cache details</strong></summary>

- Settings are stored in `%LocalAppData%\LiveAquarium\settings.json`.
- Logs are stored in `%LocalAppData%\LiveAquarium\logs\monitor-YYYYMMDD.log`.
- Each platform uses a separate local sign-in profile. Configuration exports exclude sign-in credentials, recordings and replay caches.
- Douyu gift amounts are estimates based on listed prices. Gift records stay on this device for today and the previous two days. Gift details, amounts and user identities are not uploaded.
- Anonymous statistics use a randomly generated installation ID and send one daily summary of usage time, platform and layout features, and the country/region code from Windows regional settings. Unsent data is retained locally for up to 14 days.
- Your recent viewing order stays on this device. Anonymous summaries include counts for highlights and fan badges received and displayed, sort mode changes, shortcut tips and use, and video color processing categories. They exclude viewing order, nicknames, message text and amounts.
- Ordinary errors remain aggregated locally. At most one clearly fatal error is sent automatically per installation per day, and users can explicitly send a redacted report from Diagnostics. Sentry may infer country/region from the connection source IP, but the app does not put the IP into telemetry fields.
- Anonymous telemetry excludes room IDs, streamer names, live titles, stream URLs, danmaku, Windows usernames, hardware identifiers, full local paths, complete settings and complete logs.
- With replay enabled, each playing room keeps up to 120 seconds of compressed audio and video in memory. The cache is never uploaded and is released when the app exits.
- Replay previews and exports may create temporary files that are cleaned up afterward. GIF/MP4 output defaults to the app’s `Highlights` folder and can be changed in Settings.
- Uninstalling does not automatically remove settings, logs, or exported media.

</details>

Do not repackage the installer, present modified builds as official, or distribute unofficial installers under the project name or icon without permission.
