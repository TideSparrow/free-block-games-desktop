<img src="src-tauri/icons/icon.png" width="64" height="64" alt="Free Block Games app icon">

# Free Block Games

[简体中文](./README.zh-CN.md)

[![Latest release](https://img.shields.io/github/v/release/TideSparrow/free-block-games-desktop)][releases]

Play curated block puzzles, falling-sand games, 2048 & merge challenges, brick breakers, and voxel craft worlds from **[FreeBlockGames.com][website]** in a lightweight dedicated Tauri app for Windows, macOS, and Android.

The app uses your system WebView to keep downloads small. The catalog updates live with the website and requires an internet connection.

## Download

| Platform | Download | Notes |
| --- | --- | --- |
| Windows 10/11 (x64) | [Windows Installer (.exe)][windows] | Run the installer to launch Free Block Games. |
| macOS 12+ (Apple silicon) | [Apple silicon DMG][mac-arm] | Open the `.dmg` and drag `Free Block Games.app` into Applications. |
| macOS 12+ (Intel) | [Intel Mac DMG][mac-intel] | Open the `.dmg` and drag `Free Block Games.app` into Applications. |
| Android | [Android APK][android] | Enable installing from unknown sources if prompted. |

> **Unsigned open-source builds**: macOS Gatekeeper or Windows SmartScreen may show a warning on first launch. You can inspect the full source code in this repository or build it yourself below.

## Build from Source

Requires Node.js 22+ and Rust (see `rust-toolchain.toml`).

```bash
npm install
npm start        # Run in development mode
npm run build    # Build native installer / bundle
```

## License

The app source code uses the [MIT License](LICENSE). The Free Block Games name and icon remain the property of their owner. Website content and games are subject to their respective terms and licenses.

[website]: https://freeblockgames.com/?utm_source=github&utm_medium=referral&utm_campaign=free-block-games-readme
[releases]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest
[windows]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-windows-x64-setup.exe
[mac-arm]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-macos-arm64.dmg
[mac-intel]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-macos-x64.dmg
[android]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-android-arm64.apk
[issues]: https://github.com/TideSparrow/free-block-games-desktop/issues
