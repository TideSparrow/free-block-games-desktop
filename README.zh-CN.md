<img src="src-tauri/icons/icon.png" width="64" height="64" alt="Free Block Games 应用图标">

# Free Block Games

[English](./README.md)

[![最新版本](https://img.shields.io/github/v/release/TideSparrow/free-block-games-desktop)][releases]

**[FreeBlockGames.com][website]** 的轻量级 Tauri 客户端，支持 Windows、macOS 与 Android。启动即可在独立窗口中畅玩方块解谜、流沙消除、2048 合成、打砖块与体素建造游戏。

客户端使用系统内置 WebView，安装包体积小巧，游戏目录与官网实时同步（需要联网）。

## 下载

| 平台 | 下载链接 | 说明 |
| --- | --- | --- |
| Windows 10/11 (x64) | [Windows 安装包 (.exe)][windows] | 运行安装程序即可使用。 |
| macOS 12+（Apple 芯片） | [Apple 芯片 Mac 版 DMG][mac-arm] | 打开 `.dmg` 并将 `Free Block Games.app` 拖入「应用程序」。 |
| macOS 12+（Intel） | [Intel Mac 版 DMG][mac-intel] | 打开 `.dmg` 并将 `Free Block Games.app` 拖入「应用程序」。 |
| Android | [Android APK][android] | 安装时如提示请允许未知来源安装。 |

> **开源未签名构建提示**：首次启动时 macOS Gatekeeper 或 Windows SmartScreen 可能会提示未知开发者。本仓库完全开源，你可以直接审查代码或自行编译。

## 本地编译

需要 Node.js 22+ 与 Rust（见 `rust-toolchain.toml`）：

```bash
npm install
npm start        # 本地调试运行
npm run build    # 构建正式安装包
```

## 开源协议

客户端源码采用 [MIT 许可证](LICENSE)。Free Block Games 的名称和图标归其权利人所有，网站内容和游戏遵循各自的条款及许可。

[website]: https://freeblockgames.com/?utm_source=github&utm_medium=referral&utm_campaign=free-block-games-readme
[releases]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest
[windows]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-windows-x64-setup.exe
[mac-arm]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-macos-arm64.dmg
[mac-intel]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-macos-x64.dmg
[android]: https://github.com/TideSparrow/free-block-games-desktop/releases/latest/download/Free-Block-Games-android-arm64.apk
[issues]: https://github.com/TideSparrow/free-block-games-desktop/issues
