# 视频工作台 · Video Workbench

面向 Apple 芯片 Mac 的本地视频工具，支持中英文界面。在同一个项目里下载素材、编辑视频与字幕、制作画中画以及对齐和剪切多机位。

A bilingual macOS video toolkit for Apple silicon. Download media, edit video and subtitles, create picture-in-picture videos, and sync or cut between cameras in one project.

## 安装与更新 · Install and update

1. 从 [GitHub Releases](https://github.com/GPRSokk/video-workbench-releases/releases/latest) 下载 Apple 芯片版 DMG，把「视频工作台.app」拖到「应用程序」或你的应用目录。  
   Download the Apple silicon DMG from Releases and drag the app into Applications or your app folder.
2. 下载和视频处理使用 Homebrew 提供的媒体工具。安装 [Homebrew](https://brew.sh/) 后，在终端运行以下命令。  
   Downloads and video processing use media tools from Homebrew. Install Homebrew, then run:

   ```sh
   brew install ffmpeg-full yt-dlp deno
   ```

3. 此前的本地安装版需要用 DMG 手动升级一次。之后可在 App 菜单选择「检查更新…」，也可打开「自动检查更新」和「自动安装更新」。  
   Replace earlier local builds once using the DMG. From then on, use **Check for Updates…** or enable automatic checks and installation in the app menu.

App 的最低系统版本为 macOS 12，媒体工具还需满足 Homebrew 对当前 macOS 的支持条件。当前公开安装包采用本地代码签名，尚未通过 Apple 公证。Sparkle 使用内置公钥验证更新包来源和完整性。

The app requires macOS 12 or later. Media tools are also subject to Homebrew’s macOS requirements. This release is ad hoc signed and has not been notarized by Apple. Sparkle verifies update archives using the public key embedded in the app.

## 使用帮助 · Help

- App 的「帮助」菜单提供离线中英文手册。 The **Help** menu includes offline user guides.
- 问题反馈请附上 App 版本、macOS 版本和复现步骤。 For bug reports, include the app version, macOS version, and steps to reproduce. [GitHub Issues](https://github.com/GPRSokk/video-workbench-releases/issues)
