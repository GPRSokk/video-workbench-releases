# 视频工作台 · Video Workbench

面向 Apple 芯片 Mac 和 Windows x64 的本地视频工具，支持中英文界面。在同一个项目里下载素材、编辑视频与字幕、制作画中画以及对齐和剪切多机位。

A bilingual video toolkit for Apple silicon Macs and Windows x64. Download media, edit video and subtitles, create picture-in-picture videos, and sync or cut between cameras in one project.

## macOS 安装与更新 · Install and update on macOS

1. 从 [GitHub Releases](https://github.com/GPRSokk/video-workbench-releases/releases/latest) 下载 Apple 芯片版 DMG，把「视频工作台.app」拖到「应用程序」或你的应用目录。  
   Download the Apple silicon DMG from Releases and drag the app into Applications or your app folder.
2. 公开版内置 FFmpeg、FFprobe、yt-dlp 和 Deno。安装后即可使用下载、预览和导出功能，无需为这四项工具安装 Homebrew。  
   FFmpeg, FFprobe, yt-dlp, and Deno are included in the public installer. No separate Homebrew setup is needed for these tools.
3. 此前的本地安装版需要用 DMG 手动升级一次。之后可在 App 菜单选择「检查更新…」，也可打开「自动检查更新」和「自动安装更新」。  
   Replace earlier local builds once using the DMG. From then on, use **Check for Updates…** or enable automatic checks and installation in the app menu.

App 的最低系统版本为 macOS 12。当前公开安装包采用本地代码签名，尚未通过 Apple 公证。Sparkle 使用内置公钥验证更新包来源和完整性。

The app requires macOS 12 or later. This release is ad hoc signed and has not been notarized by Apple. Sparkle verifies update archives using the public key embedded in the app.

## Windows 安装与更新 · Install and update on Windows

Windows 10 或 11 x64。解压整个 ZIP，双击 `Start Video Workbench.cmd`。应用在独立的 Microsoft Edge 窗口中运行。Python、FFmpeg、FFprobe、yt-dlp 和 Deno 已内置。Windows 版通过发行页下载新版升级，项目和任务记录保存在 `%LOCALAPPDATA%/Video Workbench/Projects`。

On Windows 10 or 11 x64, extract the ZIP and double-click `Start Video Workbench.cmd`. The app opens in a dedicated Microsoft Edge window. Python and all four media tools are included. To update, download a new Windows ZIP from Releases.

[Windows x64 下载与校验值 · Download and checksum](https://github.com/GPRSokk/video-workbench-releases/releases/tag/v0.11.1-build36-windows)

## 使用帮助 · Help

- macOS 的「帮助」菜单和 Windows 工具栏的「使用手册」均提供离线中英文手册。 Offline bilingual guides are available from **Help** on macOS and **User Guide** on Windows.
- 问题反馈请附上 App 版本、系统版本和复现步骤。 For bug reports, include the app version, OS version, and steps to reproduce. [GitHub Issues](https://github.com/GPRSokk/video-workbench-releases/issues)

## 第三方组件 · Third-party components

第三方许可随 App 分发。macOS 的 FFmpeg 与 FFprobe 对应源码及构建脚本在发行页的源码附件中。Windows 包中的「第三方来源」列出 Windows 工具的上游构建和源码。

Third-party notices ship with the app. The macOS release assets include the corresponding source and build scripts for FFmpeg and FFprobe. The Windows archive includes upstream build and source references. [Releases](https://github.com/GPRSokk/video-workbench-releases/releases/latest)
