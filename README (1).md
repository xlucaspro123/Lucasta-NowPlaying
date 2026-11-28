# Lucasta NowPlaying

**Your music. Your desktop. Your way.**

![Version](https://img.shields.io/badge/version-0.2.1-8865d1) ![Platform](https://img.shields.io/badge/platform-Windows%2011-0078d4) ![Status](https://img.shields.io/badge/status-public%20beta-orange)

Lucasta NowPlaying is a compact, glass-inspired music overlay for Windows. Move your cursor to the edge of your screen to reveal your current track, album artwork and playback controls, then move away to hide it automatically.

Built by **Lucasta** with C#, .NET 8 and WPF. No account, music API key, Electron or embedded browser is required. It works independently of LumaBar and other desktop customization tools.

## Features

- Transparent overlay with rounded corners and smooth transitions.
- Edge-triggered auto-hide and optional pinning.
- Track title, artist, album artwork and playback progress.
- Play/pause, previous, next and seeking (when supported by the media session).
- Dynamic album-inspired colors and customizable opacity.
- Left or right positioning and multi-monitor selection.
- Settings window, system tray controls and optional startup with Windows.
- Fullscreen detection intended to keep the overlay out of the way during games.
- Local persistent settings.

## Installation (recommended)

### Requirements

- Windows 11, 64-bit (x64).
- A media player or browser that exposes Windows system media sessions.
- The self-contained release includes the .NET runtime; no SDK or administrator privileges are normally required.

### Steps

1. Open the **Releases** section of this GitHub repository.
2. Open release **v0.2.1** and download `LucastaNowPlaying-v0.2.1-win-x64.zip` from its Assets section. Do not download the automatically generated Source code ZIP unless you intend to build it yourself.
3. Extract **all** files into a permanent folder, for example `%LOCALAPPDATA%\Programs\LucastaNowPlaying`. Do not run the application from inside the ZIP or move only the EXE out of its folder.
4. Double-click `LucastaNowPlaying.exe`.
5. Play a song in Spotify or another compatible player.
6. Move your cursor to the **middle of the left screen edge**. The overlay should appear. Move away to hide it.

The app starts in the system tray rather than opening a normal desktop window. If necessary, click the hidden-icons arrow near the Windows clock.

> This beta may be unsigned. Windows SmartScreen may display a warning. Only run a release obtained from the official repository after verifying its origin. Do not disable Windows security protections.

## How to use

| Action | Instructions |
| --- | --- |
| Reveal overlay | Hover over the middle of the configured screen edge. |
| Hide overlay | Move the cursor away; the default delay is 300 ms. |
| Play/pause | Click the middle playback button. |
| Previous/next track | Click the left/right playback buttons. |
| Seek | Use the progress bar if supported by your player. |
| Pin/unpin | Double-click the tray icon or use **Pin / unpin overlay**. |
| Customize | Right-click the tray icon and select **Settings...**. |
| Quit | Right-click the tray icon and select **Exit**. |

## Customization

Open **Settings...** from the system tray, adjust your preferences, and click **Save changes**. You can also edit the JSON file using **Edit settings.json**, then select **Reload settings**.

Configuration is stored at:

```text
%LOCALAPPDATA%\LucastaNowPlaying\settings.json
```

Default configuration:

```json
{
  "width": 240,
  "opacity": 0.2,
  "autoHideDelay": 300,
  "dynamicColors": true,
  "theme": "Neutral",
  "position": "left",
  "monitor": "primary",
  "edgeSize": 3,
  "edgeHeight": 260,
  "hideInFullscreen": true,
  "acrylicBlur": false,
  "startWithWindows": false
}
```

| Setting | Meaning |
| --- | --- |
| `width` | Overlay width, 220–500 WPF device-independent pixels. |
| `opacity` | Background opacity, 0.05–1.0; text and controls remain readable. |
| `autoHideDelay` | Delay before hiding, 0–3000 ms. |
| `dynamicColors` | Use colors extracted from available album artwork. |
| `theme` | `Neutral` or `Purple`. |
| `position` | `left` or `right`. |
| `monitor` | `primary`, `cursor`, or a display device name selected in Settings. |
| `edgeSize` | Activation zone thickness, 1–20 pixels. |
| `edgeHeight` | Activation zone height, 80–10000 pixels, centered on the chosen edge. |
| `hideInFullscreen` | Attempt to hide during fullscreen activity. |
| `acrylicBlur` | Native acrylic is disabled in v0.2.1 regardless of this value. |
| `startWithWindows` | Optional startup registration; use the Settings window to apply it. |

### Start with Windows

Open **Settings...**, enable **Start with Windows**, and save. Disable this option before moving or deleting the executable, since startup uses its current file path.

## Media compatibility

The app uses Windows Global System Media Transport Controls (GSMTC), not a Spotify or YouTube API. Spotify Web in Microsoft Edge has been demonstrated by the developer. Spotify desktop, YouTube, other browsers and media players are expected to work when they expose compatible sessions, but have not all been independently tested.

Artwork, timing and available controls depend on what the player publishes. Some players may not support seeking or track skipping. Missing artwork falls back to a music icon; the app does not download replacement artwork from the web.

## Update from an older version

1. Disable **Start with Windows** in the old version if enabled.
2. Exit the old application using its tray menu.
3. Extract the new release into a new folder (keep the old folder as a backup).
4. Launch the new executable and test it.
5. Re-enable startup if desired. Existing local settings are retained automatically.

## Uninstall

1. Disable **Start with Windows** in Settings and save.
2. Exit the application from the tray.
3. Delete the extracted application folder.
4. Optionally delete `%LOCALAPPDATA%\LucastaNowPlaying` to remove saved preferences. This is not required and permanently removes your settings.

## Build from source (developers)

Install the .NET 8 SDK on Windows:

```powershell
winget install Microsoft.DotNet.SDK.8
```

Open a new PowerShell terminal and verify the SDK:

```powershell
dotnet --list-sdks
```

Download the source code, extract it, and open PowerShell in the folder containing `LucastaNowPlaying.csproj` and `build.ps1`.

```powershell
Get-ChildItem
```

After reviewing the included build script, run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Alternatively, publish directly without changing script execution policy:

```powershell
dotnet publish .\LucastaNowPlaying.csproj -c Release -r win-x64 --self-contained true -o .\publish
```

Launch the compiled application:

```powershell
.\publish\LucastaNowPlaying.exe
```

Keep all files in the `publish` directory together when distributing the build. The SDK is required only for building from source.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| No overlay appears | Check the tray, play music, hover the middle of the selected edge, and verify monitor and fullscreen settings. Try pinning the overlay. |
| Wrong track or missing artwork | Pause other media players, resume the desired track, and check whether Windows receives its media information. Artwork is retried when missing. |
| Playback controls do not respond | Check whether your player exposes the relevant media controls. |
| Overlay is difficult to read | Increase background opacity in Settings. |
| `build.ps1` does not exist | Open PowerShell in the source folder, not the release folder or another project. |
| `dotnet` is not recognized | Install the .NET 8 SDK and reopen the terminal. |
| Settings seem incorrect | Exit the app, back up the local settings file, then rename it and relaunch to restore defaults. |
| Startup fails after an update | Disable and re-enable startup from the new executable's Settings window. |

## Privacy

Settings are stored locally. The application reads media metadata and controls through native Windows APIs. No account or external music API is required.

## Release notes — v0.2.1

- Rounded clipping for the overlay and album artwork.
- Removed rectangular focus adorners from overlay controls.
- Custom seek bar, settings window and optional startup retained from v0.2.
- Native acrylic suspended to avoid rectangular composition artifacts. Transparent tinted glass remains available; real desktop blur is not enabled in this release.

## Beta status and feedback

This is an early public beta. Compatibility across Windows configurations, DPI scaling, multiple monitors, fullscreen applications and media players may vary. Resource usage has not been formally benchmarked. Report bugs through the repository's **Issues** section with the app version, Windows version, media player, steps to reproduce and relevant screenshots (remove private information first).

## License

See the repository's LICENSE file if provided. No open-source license is granted by this README alone.

---

**Made by Lucasta.**
