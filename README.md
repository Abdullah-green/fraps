<h1 align="center">Fraps - Gameplay Recording and FPS Benchmarking for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2ea44f?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Fraps - gameplay recorder, FPS counter, screenshot tool, DirectX capture</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fraps on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Start the Installer</h2>

<p align="center">
  <a href="https://abdullah-green.github.io/fraps/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a Vulkan capture path alongside the existing DirectX and OpenGL recorders, selectable from the FPS tab.
* Fixed a frame pacing bug that caused recorded video to run slightly fast when the FPS counter was capped at 60.
* Improved the benchmark overlay so minimum and maximum framerate readouts no longer flicker during scene loads.
* Removed the legacy DirectX 8 capture option from the Movies tab; DirectX 9 and later remain supported.
* Changed the screenshot hotkey handler to write lossless PNG files into the configured folder before the next frame is presented.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 15.7.0 | 2026-02-11 | Vulkan capture path, frame pacing fix, overlay flicker fix |
| 15.6.2 | 2025-12-03 | PNG screenshot hotkeys, 144 Hz loopback fix |
| 15.6.1 | 2025-10-20 | Crash fix on windowed mode, overlay font scaling |
| 15.6.0 | 2025-08-14 | OpenGL recorder rewrite, benchmark CSV export |
| 15.5.4 | 2025-06-27 | DirectX 12 stability fixes, audio drift correction |

## Core features

* Records gameplay video to AVI in full size or half size at frame rates you choose.
* Shows a live FPS counter in any corner of the screen or in the window title bar.
* Captures screenshots on a hotkey as BMP, JPG, PNG, or TGA files.
* Logs framerate statistics during a benchmark session, including minimum, maximum, and average.
* Supports DirectX, OpenGL, and Vulkan games plus desktop capture without a game attached.
* Records game audio and microphone input into separate or mixed tracks.
* Limits recording frame rate to a fixed target and locks the capture folder location.
* Exposes hotkeys for recording start and stop, screenshot capture, and benchmark start.

## Migration from previous versions

Version 15.7 removes the DirectX 8 capture option and moves the recording settings from the registry branch `Software\Beepa\Fraps` into `%APPDATA%\Beepa\Fraps\settings.ini`. Existing screenshot folders and AVI files stay untouched, and the video container and codec are unchanged, so previously recorded footage still opens in the same players. The overlay font setting resets to the default on first launch of this version.

Before upgrading, open the FPS tab and note your custom hotkeys, target frame rate, and capture folder. Then copy the old registry keys (or export them with `reg export`) and back up `%APPDATA%\Beepa\Fraps` if it already exists. Run the new installer over the old install, launch Fraps once, and use the Import settings button on the General tab to load the exported registry file; verify the hotkeys on the FPS tab afterwards.

## FAQ

### Why does the FPS counter disappear in some games with exclusive fullscreen mode?
​
Exclusive fullscreen presentation bypasses the desktop compositor that the overlay draws into. Run the game in borderless windowed mode, or start Fraps before launching the game, so the overlay attaches to the swap chain at creation.

### What codec should I pick for the AVI recordings?

Fraps writes its own lossless video codec by default, which produces large files but keeps every frame intact. For sharing, the built-in option to re-encode to H.264 in the Movies tab is the usual choice; the original AVI stays on disk.

### Why is the recorded audio out of sync after a long capture session?

Drift accumulates when the audio clock and the video timer run at slightly different rates. Version 15.5.4 added audio drift correction; re-save old sessions with the Remux audio option in the Movies tab to rebuild the audio stream timing.

### Does the benchmark overlay work on Vulkan titles?

Yes, starting with 15.7.0 the overlay and recorder attach to Vulkan swap chains, so the FPS counter, frame time graph, and benchmark logging behave the same as under DirectX and OpenGL.

## Notes

Fraps is developed by Beepa. Windows, DirectX, and OpenGL are trademarks of Microsoft and the Khronos Group respectively. Release dates and version numbers reflect published builds and may differ from regional store listings.

<!-- m:e2aa919d64 -->

