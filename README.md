# Emporium — The Wallpaper

A GPU-accelerated live music visualizer, synced lyric viewer, and reactive desktop wallpaper for Windows.

Emporium renders behind your desktop icons using Direct3D 11 and DirectComposition, reacting in real time to your system audio and currently playing track.

---

## Features

### Visualizers & Lyric Modes
- **Kinetic V2:** Choreographed, beat-reactive lyric typography with multiple layouts and word animations, optional info HUD, ticker, idle clock, and bundled custom visual scenes for select songs.
- **Kinetic:** Classic kinetic lyric mode with custom font selection, mood gradient ink, and drop shadows.
- **Bars:** Real-time spectrum visualizer with **Columns**, **Blocks**, **Dots**, and **Line** styles.
- **Waveform & Ring:** Audio-reactive waveform and circular ring visualizers.
- **Sphere:** 3D-style reactive sphere with configurable audio-band routing (spin, drift, sway, bob, shear, movement, twist, and displacement).

### Environments & Screen Glow
- **Environments:** **Living** (flowing silk/bokeh light field), **Aurora**, **Ocean**, **Embers**, **Rain**, or **Off** (use your own wallpaper or album art backdrop).
- **Glow Modes:** **Edge** (audio-reactive perimeter rim), **Scan** (dual opposing edge comets with corner bloom), and **Taskbar** (reactive bottom glow).

### Mood Colors, Cards & Profiles
- **Mood Colors:** Automatically builds a live color palette from the current track's album artwork and audio spectrum, or lets you pick a fixed accent color.
- **Desktop Cards & Lyrics:** Optional **Now playing**, **Calendar**, **Weather**, and **System monitor** cards, plus synced **Line** and **Trail** lyric overlays.
- **Profiles & Auto-Switching:** Create profiles (such as Day, Party, and Night) and switch **by hand**, **by time of day**, or **by the app in front**.
- **High-Refresh Friendly:** Supports uncapped refresh rates or frame caps (**60**, **120**, or **144 FPS**) and multi-monitor spanning.

---

## Requirements

- Windows 10 or Windows 11 (64-bit)
- Direct3D 11-capable GPU
- Any Windows audio source / media player that exposes Now Playing metadata (Spotify, browsers, etc.)

---

## Download & Install

1. Open the **[Latest Release](https://github.com/CorbInTheCode/Emporium-The-Wallpaper/releases/latest)**.
2. Download **`Emporium 2.0 Setup.exe`** (and optionally **`SHA256SUMS.txt`** to verify the file).
3. Run `Emporium 2.0 Setup.exe` — installs per-user into `%LOCALAPPDATA%\Programs\Emporium 2.0` with no administrator prompt required.

> **Windows SmartScreen Note:** Because the installer is not currently signed with a commercial code-signing certificate, Windows SmartScreen may show a *"Windows protected your PC"* prompt on first run. You can verify the file's SHA256 checksum against `SHA256SUMS.txt` below, then click **More info → Run anyway**.

---

## Built-in Updates

Emporium checks this repository's GitHub Releases automatically for new versions:

- **Notify & Install (Default):** When a newer release is available, Emporium shows a slim banner at the top of the settings window and an update card under **Settings → Updates**. Click **Install & Restart** to apply it.
- **Auto-Install (Optional):** Turn on **Auto-install updates** in **Settings → Updates** to download and install new releases automatically in the background.
- **Verified & Safe:** Every downloaded installer is verified against the release's `SHA256SUMS.txt` before running, and your saved profiles and settings in `%APPDATA%\Lumen\config.json` are preserved across updates.

---

## Verify a Download Manually (PowerShell)

```powershell
Get-FileHash ".\Emporium 2.0 Setup.exe" -Algorithm SHA256
```

Compare the hash against `SHA256SUMS.txt` from the same release.

---

## File Locations

- **Install folder:** `%LOCALAPPDATA%\Programs\Emporium 2.0`
- **Settings & profiles:** `%APPDATA%\Lumen\config.json`
- **Logs:** `%LOCALAPPDATA%\Lumen\lumen.log`
- **Downloaded updates:** `%LOCALAPPDATA%\Lumen\updates`
