# Emporium â€” The Wallpaper

A live music visualizer and lyric viewer that runs on your Windows desktop wallpaper.

## Download & Install

1. Open the **[Latest Release](https://github.com/CorbInTheCode/Emporium-The-Wallpaper/releases/latest)**.
2. Download **`Emporium 2.0 Setup.exe`** (and optionally **`SHA256SUMS.txt`** to verify the download).
3. Run `Emporium 2.0 Setup.exe` â€” installs per-user into `%LOCALAPPDATA%\Programs\Emporium 2.0` with no admin prompt required.

## Built-in Updates

Emporium automatically checks this repository's GitHub Releases for new versions:

- By default, Emporium notifies you inside **Settings â†’ Updates** (and with a slim banner at the top of the settings window) when a newer release is available, and installs it when you click **Install & Restart**.
- You can optionally enable **Auto-install updates** in **Settings â†’ Updates** to download and install updates in the background.
- Every downloaded installer is verified against the release's `SHA256SUMS.txt` before it runs, and your settings in `%APPDATA%\Lumen\config.json` are preserved across updates.

## Verify a Download Manually (PowerShell)

```powershell
Get-FileHash ".\Emporium 2.0 Setup.exe" -Algorithm SHA256
```

Compare the output against `SHA256SUMS.txt` from the same release.
