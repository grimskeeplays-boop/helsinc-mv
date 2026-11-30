# Helsinc MV

A gothic sandbox game by Grimskee. This page holds the builds to play; the newest is always at the links below.

## Download

| Platform | Download |
|---|---|
| Windows (64-bit) | [helsinc-mv-windows.zip](https://github.com/grimskeeplays-boop/helsinc-mv/releases/latest/download/helsinc-mv-windows.zip) |
| macOS (Intel and Apple silicon) | [helsinc-mv-mac.zip](https://github.com/grimskeeplays-boop/helsinc-mv/releases/latest/download/helsinc-mv-mac.zip) |
| Linux (64-bit x86) | [helsinc-mv-linux.zip](https://github.com/grimskeeplays-boop/helsinc-mv/releases/latest/download/helsinc-mv-linux.zip) |
| Android 8.0 or later (64-bit ARM) | [helsinc-mv-android.apk](https://github.com/grimskeeplays-boop/helsinc-mv/releases/latest/download/helsinc-mv-android.apk) |

Every version, with what changed in it, is on the [releases page](https://github.com/grimskeeplays-boop/helsinc-mv/releases).

## Installing

### Windows
1. Unzip the whole download (right-click ▸ *Extract All…*), somewhere you can write to, such as your Documents or Desktop. Don't run it from inside the zip, and don't put it in *Program Files*, or it can't update itself.
2. Open the **Helsinc MV** folder and run **HelsincMV.exe**.
3. The game isn't signed, so the first time Windows may say *"Windows protected your PC"*. Click **More info**, then **Run anyway**.

### macOS
1. Unzip the download and move **Helsinc MV.app** into your *Applications* folder (or any folder of your own).
2. The game isn't notarized by Apple. The first time, **right-click it ▸ Open ▸ Open**, or open it once, then go to *System Settings ▸ Privacy & Security* and click **Open Anyway**.
3. If macOS says the app *"is damaged"*, or it won't start on an Apple silicon Mac, open *Terminal* and run these two lines, then open it again:
   ```
   xattr -dr com.apple.quarantine "/Applications/Helsinc MV.app"
   codesign --force --deep --sign - "/Applications/Helsinc MV.app"
   ```

### Linux
1. Unzip the download, for example `unzip helsinc-mv-linux.zip`.
2. Run `./HelsincMV.x86_64` in the **Helsinc MV** folder. If it won't run, `chmod +x HelsincMV.x86_64` first.

### Android
1. Download **helsinc-mv-android.apk** on the phone or handheld and open it.
2. Android asks for leave to install apps from your browser (or files app) the first time; allow it, then install.

## Updates

On the title screen the game looks here for a newer version. When there is one, a button offers it:
- **On a computer** it downloads and checks the new build, then **Restart into MV …** closes the game, copies the new files over the old ones and starts it again. Your saves and screenshots stay where they are.
- **On Android** the download is handed to Android's installer, which asks you to confirm.
- If the game can't update itself (for example, its folder is read-only), the button opens this page instead.

To play without the check, start the game with `-noupdates`.

## Where your saves are

- **Windows and Linux:** the *Saves* folder next to the game.
- **macOS:** `~/Library/Application Support/Grimskee/Helsinc MV/Saves`.
- **Android:** in the app's own storage.
