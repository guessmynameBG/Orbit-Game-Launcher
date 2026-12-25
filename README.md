# Orbit Game Launcher

**Your PC games. One universe. A console-style experience for your TV.**

Orbit brings installed Windows PC games from multiple storefronts into one library. Browse covers, discover game details, filter by genre and controller support, and navigate the entire library from your couch with a DualSense or Xbox-compatible controller.

[![Download Orbit for Windows](https://img.shields.io/badge/Download-Windows%20x64-8b5cf6?style=for-the-badge)](../../releases/latest) [![Report a bug](https://img.shields.io/badge/Feedback-Report%20a%20bug-22c55e?style=for-the-badge)](../../issues/new)

## See Orbit in action

![Orbit 4.7 animated console interface demonstration](Orbit_Demo_4.7.gif)

*Live preview of the actual 4.7 interface, using an intentionally fictional sample library and original demo artwork. Controller, battery, ratings and download data in the preview are simulated. The demonstration shows smooth artwork transitions, expandable Categories, PlayStation/Xbox hints, the new battery indicator, changing download progress, and returning to the main library.*

![Orbit 4.7 TV mode and controller battery](Orbit_4.7_TV_Preview.png)

![Orbit 4.7 Updates & Downloads monitor](Orbit_4.7_Downloads_Preview.png)

[Media Gallery (v1.1 preview)](Orbit_4.3_Gallery_Preview.png) · [Previous demo](Orbit_Demo_4.3.gif)

## What's new in v1.2 (application build 4.7)

- **Compact console UI:** the former right-hand controls are eight icon buttons across the top. One expandable **Categories** button on the left contains automatic genres and personal categories, freeing space for the library.
- **Smooth game selection:** the large hero and library grid remain stable during mouse hover, controller focus and rapid selection. Cover art crossfades smoothly; the dynamic theme samples dominant colors from artwork. Fixed themes and reduced-motion preferences are respected.
- **Adaptive controller hints:** the TV shortcut bar shows PlayStation, Xbox, or generic button labels according to the active SDL-mapped controller; keyboard hints appear without a controller. Multiple attached gamepads switch layout on new input while the active pad is idle. Input inside games is unchanged.
- **Controller battery (SDL3):** the left status panel shows driver-reported battery percentage estimate and power/charging state when available. Not reported is shown instead of a fabricated percentage. Optional enhanced Bluetooth reports for one compatible PlayStation controller require explicit confirmation because they may affect older DirectInput games until the controller is power-cycled.
- **Game ratings:** Steam positive-review percentage and review count, and Metacritic critic score when available. Rate your own games from 1 to 5 stars in Game info, saved locally. Separate rating sort options distinguish the sources.
- **Updates & Downloads:** read local Steam manifests for update flags and download, staging/installing, verification, paused, scheduled and pending states. Show separate byte counts and progress bars only when Steam reports reliable totals. **Update in Steam** opens the selected game in the official client for Update / Resume; **Open Steam Downloads** opens its queue. Steam controls the update; Orbit monitors local status automatically. Other stores remain unknown/check store when reliable data is unavailable. “No update flagged” is not proof of the latest online version.
- **Back to library:** explicit return button and All games filter reset, including when a filtered download queue becomes empty. Controller Circle/B and Escape return to the library without accidentally exiting TV mode.

## What's new in v1.1 (application build 4.3)

- **EXE cover discovery:** automatic title suggestions from file version metadata, cleaned executable names and nearby game-folder names; matches the public Steam catalog without executing the file. Also recognizes local cover.png / cover.jpg. Retry missing standalone covers or supply a Steam catalog title/app link. No guessed matches on ambiguity.
- **Media Gallery:** browse in-game Steam screenshots and Windows Game Bar captures; add exported recordings, filter by game or media type, preview images and open videos. **Share file** copies the original media file to the clipboard for pasting into your preferred app; nothing is uploaded. Orbit does not itself record gameplay.
- **Updates:** checks the official GitHub release on startup or by pressing Updates. If the released Windows asset has a newer build, Download update opens the verified official download URL. Close Orbit and extract the ZIP manually; no automatic execution or installation.
- **Active playtime:** tracks recognized game foreground time while Orbit runs, with manual executable association if needed. No import of historical storefront hours.
- **PC Check:** compare detected CPU, RAM, GPU/VRAM, Windows, DirectX and free space with published minimum and recommended requirements. Confirmed / below / review, not an FPS estimate. Different CPU/GPU models remain review because Orbit has no benchmark database.

## Features

- **One installed-game library:** scan local Steam, Epic Games, Ubisoft Connect, EA app, GOG, Battle.net, Xbox / Microsoft Store, Rockstar and itch.io installations or shortcuts. Add missing titles manually.
- **Console-style TV Mode:** full-screen layout, compact icon toolbar, cinematic artwork, a focused-game hero and visible controller focus.
- **Controller-ready navigation:** D-pad or left stick, Cross/A, Circle/B, favorites, category cycling, on-screen search, game details, and TV Mode toggle.
- **Automatic genre organization:** browse genre sections and multiple genre filters, alongside favorites, recently played titles and personal categories.
- **Game information:** catalog description, release date, developer, publisher, genre, Metacritic score when provided, and local launch history.
- **Controller support badges:** full/partial/not listed/unknown; optional DualSense listing when available. Filter your library by support.
- **Appearance:** dynamic color, Nebula, Aurora, Ember and Midnight themes, plus reduced motion.
- **Power center:** shut down or hibernate your PC with a confirmation dialog. No forced closing or automatic changes to Windows power settings. Hibernation is disabled if unavailable.
- **Portable:** no installer; saved library and settings are kept locally, with optional automatic cover art and information lookup.

## Download and start

1. Download `Orbit_4.7_Windows_x64.zip` from the [latest release](../../releases/latest).
2. Extract **all** files into a folder, then launch `Orbit.exe`. Keep `SDL3.dll` and `WebView2Loader.dll` next to it.
3. Choose **Import games**, select detected games, or add an executable/shortcut manually.
4. Connect your controller via USB or Bluetooth, then select **TV Mode**, press F11, or press Options/Start.

Requires Windows 10/11 x64 and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). This public beta is unsigned; download only from this repository.

### Controller shortcuts

| Control | Action |
| --- | --- |
| D-pad / Left stick | Move focus |
| Cross / A | Select or launch |
| Circle / B | Back / cancel |
| Square / X | Favorite |
| Triangle / Y | Search with on-screen keyboard |
| L1 / R1 (LB / RB) | Previous / next category |
| Create / Share / View | Game information |
| Options / Menu / Start | Toggle TV Mode |

## Important notes

Orbit scans installed local games, not complete cloud-owned game libraries. Some storefronts and custom install locations require manual shortcuts; the original game client may still launch and require its own sign-in. Orbit doesn't remap a game's input. Controller support information reflects the Steam catalog listing; a game edition may differ, and partial support can require a keyboard or mouse. Unknown/not listed is not a verdict that a controller cannot work.

Game titles, Steam IDs and locally inferred title candidates (not complete file paths) are sent to Steam only for enabled cover/information lookups; these can be turned off separately in Settings. Covers and metadata cache locally. Anonymous public review-summary requests use the documented [Steamworks API](https://partner.steamgames.com/doc/webAPI/IUserReviewsService); only aggregate review totals are retained. The game update check reads local Steam manifests without contacting servers or changing games. The Update in Steam button hands off to the Steam client, where the user starts or resumes the transfer. Battery values are driver estimates through the [SDL3 power API](https://wiki.libsdl.org/SDL3/SDL_GetGamepadPowerInfo), not an absolute measurement. Settings and library are stored under `%LOCALAPPDATA%\OrbitGames\library.json`. Playtime and imported-media lists are saved separately in the same folder. Hardware and playtime remain local. The update checker sends no game or hardware data to GitHub.

Save your work before using the power controls. Shutdown and hibernation require confirmation; Orbit does not force apps to close.

## Feedback and bug reports

This is **public release v1.2 (application build 4.7)**. The Windows x64 binary was cross-compiled; the actual interface was tested in Chromium with a simulated native bridge. Real Windows WebView2, controller hardware (including battery reporting and switching multiple physical controllers), game launching, capture discovery, clipboard behavior, update download, playtime tracking and power transitions still need on-device verification. Local Steam update status is read-only, with unknown states retained instead of claiming unsupported stores are current.

Please [open an issue](../../issues/new) if something doesn't work. Include Windows version, Orbit version, controller model and connection type, storefront, steps to reproduce, and any error/screenshot. Please remove private paths and account information from reports.

## Support the project

Orbit is free to download and use. If you enjoy the launcher and would like to support future development, you can optionally contribute any amount via Revolut.

**[Support Orbit via Revolut](https://revolut.me/teodorbqm8)** · Revtag: `@teodorbqm8`

[<img src="revolut-qr.png" alt="Scan to support Orbit via Revolut" width="220">](https://revolut.me/teodorbqm8)

Thank you for supporting the project! Contributions are completely optional and do not unlock features.

## Source and notices

The Windows package includes the source and build instructions, official SDL3 3.4.22 redistribution license, and third-party notices. A separate [source archive](Orbit_4.7_Source.zip) is provided for inspection/building. Third-party notices and licenses are included; no separate project-wide open-source license is declared. Orbit is not affiliated with or endorsed by Valve, Sony, Microsoft, or other storefronts.
