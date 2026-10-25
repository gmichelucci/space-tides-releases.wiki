# 💻 Launcher & Platform Guide

Space Tides is engineered with Godot Engine 4 to run across multiple operating systems and platforms seamlessly.

---

## 🪟 Windows Desktop Client & Auto-Updater

The Windows version is packaged with a dedicated standalone launcher that guarantees you always run the latest build without manual downloads.

1. **Download**: Grab `SpaceTidesLauncher.exe` from the latest [GitHub Releases](https://github.com/gmichelucci/space-tides-releases/releases/latest).
2. **First Run**: Launch the executable. The launcher automatically contacts the release manifest, verifies file checksums (`SHA256`), and downloads missing game binaries.
3. **Auto-Updating**: When a new patch drops, the launcher detects it on startup, updates changed assets, and launches the game at smooth 60fps desktop performance.

---

## 🌐 Web Browser Version (Itch.io)

For immediate play without downloading:
* Visit [v0idgames.itch.io/space-tides](https://v0idgames.itch.io/space-tides).
* Compatible with modern WebGL2-enabled browsers (Chrome, Edge, Firefox, Brave).
* Supports **Guest Mode** for immediate matches and full account login with Supabase to persist fleet progress.

---

## 📱 Android APK Installation

1. Download `SpaceTides.apk` from [GitHub Releases](https://github.com/gmichelucci/space-tides-releases/releases/latest).
2. Enable "Install from unknown sources" on your Android device settings.
3. Install the APK and launch in landscape mode with dedicated touchscreen tactical controls.
