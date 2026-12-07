# GIF Wallpaper (Windows): project handoff

Paste this into a new chat to pick up where we left off.

## What this is
A **Windows 11** tray app that plays a GIF, animated WebP or video behind the desktop icons. It lives in the GitHub repo **wyze1/gifwallpaper-windows**, branch **`ccr-f912ad8e-ynokh4`** (`windows/GifWallpaper/`, C# .NET 8 WinForms + WebView2).

The Android live wallpaper was split out into its own repo, **wyze1/gifwallpaper-android**.

## How builds and installs work
- Nothing is built locally (the session container can't download .NET).
- Every push runs GitHub Actions (`.github/workflows/build.yml`). It builds a single-file self-contained `GifWallpaper.exe` and publishes it to the **"latest" release** at github.com/wyze1/gifwallpaper-windows/releases.
- **PC update:** run the new `.exe`. A newer copy tells the running one to quit and takes over, and **Start with Windows** re-points to whichever copy last ran.

## Features
- Pick a file with a file dialog.
- Fill (crop) / Fit (no crop).
- Zoom 10–1000% (log scale), Speed 0.1–5× (log scale).
- Pan with arrow buttons.
- Flip horizontal and vertical.
- Colors, combined into one affine color matrix (in the page JS): hue (±180°), brightness 0–300%, saturation 0–400%, contrast 0–300%, tint color + strength, invert, and color cycling (seconds per rainbow cycle).
- **Breathing:** slow zoom in/out. Depth 1–50%, length 1–30 s. Focus mode is Center, Point 1–4, or Cycle through points. The 4 focal points are stored as image fractions: click on a still frame in Settings.
- **Swirl / twirl warp:** depth −3…+3 turns, size, motion (back-and-forth period), endless **spin** (turns/min, ±60; the inside spins as one piece and fades into the still picture at the edge), center = picture center or a focal point. Drawn by a WebGL layer.
- **UI:** Settings window (double-click the tray icon) with sliders and − / + / Reset, plus right-click tray menu shortcuts. It pauses when a maximized or full-screen app covers it, works on every monitor, and has an app icon (`art/make_icons.py` generates the icons).

## Key files (`windows/GifWallpaper/`)
- `TrayApp` (menu, setters, rebuild)
- `WallpaperForm` (WebView2 page HTML/JS with breathing, swirl and color matrix)
- `SettingsForm`, `PointPicker`, `Settings` (JSON in `%LOCALAPPDATA%\GifWallpaper`)
- `Desktop` (WorkerW / Windows 11 24H2 desktop attach)

## Status / caveats
- The build passes, but **no feature has been tested on a real PC yet**, especially the behind-icons placement on Windows 11 24H2, and the breathing and swirl look.

## Ideas not done yet
- Playlist / rotate wallpapers
- Double-tap to pause
- Frame-rate cap / battery saver options
- Auto-update button
- Presets
