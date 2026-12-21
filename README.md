<p align="center">
  <img src="https://raw.githubusercontent.com/aston314/hongguo-tv/main/assets/branding/hongguo-icon-circle.svg" width="88" height="88" alt="红果短剧 TV">
</p>

<h1 align="center">红果短剧 TV</h1>

<p align="center">Android TV · webOS · macOS · Windows · Linux</p>

此仓库提供各平台安装包、版本说明和校验文件。

## 当前版本

Android TV 和 webOS 的“找剧”支持收藏手机扫码页。手机与电视在同一局域网时，可以重复发送剧名。

本版移除普通内容页顶部的空白区域并将页面内容上移；推荐页和播放器页保留各自的顶部信息。

默认播放规则会自动更新，也可在“设置 → 播放保障”手动检查，无需重启应用。保留原有可选 JS 修复与原生兜底；繁体界面新增剧名、简介的本地转换。

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [hongguo-tv-x64.7z](../../releases) | Run installer → launch 红果短剧 TV |
| **Linux x64** | [hongguo-tv-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [hongguo-tv-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

- macOS 需要 11 或更高版本。
- Windows 需要 Microsoft Edge WebView2 Runtime。

## 桌面版

桌面版 0.2.192 支持小窗播放，横竖屏自动适配，拖动缩放保持视频比例。本版移除普通内容页顶部的空白区域并将页面内容上移；推荐页和播放器页保留各自的顶部信息。默认播放 HEVC 依赖系统 HEVC Video Extensions；如仍无法播放，可在“设置 → 播放解码”选择“CPU 软解（WASM）”，下次播放或切集生效。软解支持 HEVC/H.264，不支持 ByteVC2，流畅度取决于 CPU，倍速暂时会改变音调。
