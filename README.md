# Orbit Game Launcher

**Your PC games. One universe. A console-style experience for your TV.**

Orbit brings installed Windows PC games from multiple storefronts into one library. Browse covers, discover game details, filter by genre and controller support, and navigate the entire library from your couch with a DualSense or Xbox-compatible controller.

[![Download Orbit for Windows](https://img.shields.io/badge/Download-Windows%20x64-8b5cf6?style=for-the-badge)](../../releases/latest) [![Report a bug](https://img.shields.io/badge/Feedback-Report%20a%20bug-22c55e?style=for-the-badge)](../../issues/new)

## See Orbit in action

![Orbit animated console interface demonstration](Orbit_Demo.gif)

*Actual interface preview with a sample game library and simulated controller/Windows bridge. Game covers are the respective publishers' artwork; they are retrieved from the Steam catalog at runtime and are not bundled in the app.*

![Orbit TV mode screenshot](Orbit_4.1_TV_Preview.png)

## Features

- **One installed-game library:** scan local Steam, Epic Games, Ubisoft Connect, EA app, GOG, Battle.net, Xbox / Microsoft Store, Rockstar and itch.io installations or shortcuts. Add missing titles manually.
- **Console-style TV Mode:** full-screen layout, large illustrated menus, cinematic artwork, a focused-game hero and visible controller focus.
- **Controller-ready navigation:** D-pad or left stick, Cross/A, Circle/B, favorites, category cycling, on-screen search, game details, and TV Mode toggle.
- **Automatic genre organization:** browse genre sections and multiple genre filters, alongside favorites, recently played titles and personal categories.
- **Game information:** catalog description, release date, developer, publisher, genre, Metacritic score when provided, and local launch history.
- **Controller support badges:** full/partial/not listed/unknown; optional DualSense listing when available. Filter your library by support.
- **Appearance:** dynamic color, Nebula, Aurora, Ember and Midnight themes, plus reduced motion.
- **Power center:** shut down or hibernate your PC with a confirmation dialog. No forced closing or automatic changes to Windows power settings. Hibernation is disabled if unavailable.
- **Portable:** no installer; saved library and settings are kept locally, with optional automatic cover art and information lookup.

## Download and start

1. Download `Orbit_4.1_Windows_x64.zip` from the [latest release](../../releases/latest).
2. Extract **all** files into a folder, then launch `Orbit.exe`. Keep `SDL2.dll` and `WebView2Loader.dll` next to it.
3. Choose **Import games**, select detected games, or add an executable/shortcut manually.
4. Connect your controller via USB or Bluetooth, then select **TV Mode**, press F11, or press Options/Start.

Requires Windows 10/11 x64 and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). This initial public beta is unsigned; download only from this repository.

### Controller shortcuts

| Control | Action |
| --- | --- |
| D-pad / Left stick | Move focus |
| Cross / A | Select or launch |
| Circle / B | Back / cancel |
| Square / X | Favorite |
| Triangle / Y | Search with on-screen keyboard |
| L1 / R1 (LB / RB) | Previous / next category |
| Create / Select | Game information |
| Options / Start | Toggle TV Mode |

## Important notes

Orbit scans installed local games, not complete cloud-owned game libraries. Some storefronts and custom install locations require manual shortcuts; the original game client may still launch and require its own sign-in. Orbit doesn't remap a game's input. Controller support information reflects the Steam catalog listing; a game edition may differ, and partial support can require a keyboard or mouse. Unknown/not listed is not a verdict that a controller cannot work.

Game titles or Steam IDs are sent to Steam only for enabled cover/information lookups; these can be turned off separately in Settings. Covers and metadata cache locally. Settings and library are stored under `%LOCALAPPDATA%\OrbitGames\library.json`.

Save your work before using the power controls. Shutdown and hibernation require confirmation; Orbit does not force apps to close.

## Feedback and bug reports

This is the **first public release (v1.0, application build 4.1)**. The Windows x64 binary was cross-compiled; the actual interface was tested in Chromium with a simulated native bridge. Real Windows WebView2, controller hardware, game launching and power transitions still need on-device verification.

Please [open an issue](../../issues/new) if something doesn't work. Include Windows version, Orbit version, controller model and connection type, storefront, steps to reproduce, and any error/screenshot. Please remove private paths and account information from reports.

## Support the project

Orbit is free to download and use. If you enjoy the launcher and would like to support future development, you can optionally contribute any amount via Revolut.

**[Support Orbit via Revolut](https://revolut.me/teodorbqm8)** · Revtag: `@teodorbqm8`

[<img src="revolut-qr.png" alt="Scan to support Orbit via Revolut" width="220">](https://revolut.me/teodorbqm8)

Thank you for supporting the project! Contributions are completely optional and do not unlock features.

## Source and notices

The Windows package includes the source and build instructions. A separate [source archive](Orbit_4.1_Source.zip) is provided for inspection/building. Third-party notices and licenses are included; no separate project-wide open-source license is declared. Orbit is not affiliated with or endorsed by Valve, Sony, Microsoft, or other storefronts.
