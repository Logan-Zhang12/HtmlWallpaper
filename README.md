# HtmlWallpaper · ChatGPT Logo Spin

Windows 本地 HTML 动态壁纸工具，附带 ChatGPT Logo 旋转盆栽壁纸、动态预览和三个额外示例。

A Windows app for local HTML live wallpapers, bundled with a spinning ChatGPT logo flower wallpaper, an animated preview, and three additional examples.

![ChatGPT Logo 旋转壁纸 / Spinning ChatGPT logo wallpaper](assets/ChatGPT-Logo-Spin-preview.gif)

[下载最新版 / Download latest release](https://github.com/Logan-Zhang12/HtmlWallpaper/releases/latest)

## 壁纸 / Wallpaper

| 中文 | English |
| --- | --- |
| 蓝黑渐变背景，中央是一盆以 ChatGPT Logo 为花朵的盆栽。 | A potted flower with a ChatGPT logo bloom, centered on a dark blue gradient. |
| Logo 每 20 秒匀速旋转一周，花盆和茎叶保持静止。 | The logo completes one rotation every 20 seconds while the pot, stem, and leaves stay still. |
| 单个 HTML 内嵌背景图片和 SVG 图形，无需在线下载素材。 | A single HTML embeds the background image and SVG artwork without downloading assets online. |
| 2560 × 1600 设计画布铺满窗口；其他宽高比可能裁切边缘。 | The 2560 × 1600 design scales to fill the window; other aspect ratios may crop the edges. |

## 快速开始 / Quick start

1. 从本仓库 **Releases** 下载并解压 **HtmlWallpaper-win-x64.zip**。

   Download and extract **HtmlWallpaper-win-x64.zip** from this repository's **Releases**.

2. 运行 **HtmlWallpaper.exe**。原包说明要求 Windows 11 x64 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

   Run **HtmlWallpaper.exe**. The supplied documentation requires Windows 11 x64 and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

3. 点击 **导入 HTML**，打开 **examples/ChatGPT-Logo-Spin.html**；选中壁纸和目标显示器，点击 **应用壁纸**。

   Choose **导入 HTML** (Import HTML), open **examples/ChatGPT-Logo-Spin.html**, select the wallpaper and target display, then click **应用壁纸** (Apply Wallpaper).

直接用浏览器打开 HTML 也可预览动画，但不会设置桌面壁纸。程序界面目前为中文。

Opening the HTML in a browser also previews the animation, but does not set the desktop wallpaper. The app interface is currently in Chinese.

## 程序功能 / App features

以下功能来自原包说明，本次整理未运行验证 Windows 程序。

The following features are described in the supplied documentation. The Windows app has not been runtime-tested during this packaging work.

| 中文 | English |
| --- | --- |
| 导入单个 HTML 或包含 index.html、CSS、JS 与图片的目录。 | Import a single HTML or a folder containing index.html, CSS, JavaScript, and images. |
| 最多两块扩展显示器可共用或独立设置壁纸。 | Share a wallpaper across up to two extended displays or assign one to each. |
| 系统托盘控制、壁纸库和可选登录后自动恢复。 | System tray controls, a wallpaper library, and optional restoration at sign-in. |
| 使用本地素材播放，拦截页面远程请求。 | Use local assets for playback and block remote page requests. |

腾讯桌面整理用户可启用「设置中心 → 桌面整理 → 兼容第三方桌面壁纸」。新安装配置位于 `%LocalAppData%\HtmlWallpaper`；旧版 Paper 安装沿用 `%LocalAppData%\Paper`。

For Tencent DeskGo, enable **兼容第三方桌面壁纸** (Third-party wallpaper compatibility) in its desktop organization settings. New installations store settings in `%LocalAppData%\HtmlWallpaper`; existing Paper installations continue using `%LocalAppData%\Paper`.

## 文件与源码范围 / Files and source availability

| 文件 / File | 内容 / Contents |
| --- | --- |
| `examples/ChatGPT-Logo-Spin.html` | 主壁纸源码 / Main wallpaper source |
| `assets/ChatGPT-Logo-Spin-preview.gif` | 动态预览 / Animated preview |
| `examples/Aurora.html`, `Christmas.html`, `Orbit.html` | 其他壁纸示例 / Additional wallpapers |
| `assets/HtmlWallpaper.png`, `assets/HtmlWallpaper.ico` | 应用图标 / App icons |
| `THIRD-PARTY-NOTICES.md` | 原包第三方声明 / Supplied third-party notices |
| `HtmlWallpaper.exe` | 仅随 Release ZIP 提供的预编译程序 / Prebuilt app supplied in the release ZIP only |

材料来自用户提供的 `HtmlWallpaper-win-x64.zip`。该包包含壁纸 HTML 源码和预编译程序，没有应用 C++ 源码、构建脚本或测试代码，因此无法从本仓库重新构建 EXE。原包 README 指向 [Patr1ckTang/HtmlWallpaper](https://github.com/Patr1ckTang/HtmlWallpaper)，此处作为原包来源记录。

The materials come from the user-supplied `HtmlWallpaper-win-x64.zip`. It contains wallpaper HTML sources and a prebuilt app, but no application C++ sources, build scripts, or tests. The EXE cannot be rebuilt from this repository. The original README points to [Patr1ckTang/HtmlWallpaper](https://github.com/Patr1ckTang/HtmlWallpaper); the link is retained as a record of the supplied package's provenance.

## 标志与声明 / Branding and notices

ChatGPT 标志出现在示例壁纸中。本项目与 OpenAI 无隶属或背书关系。第三方声明见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。原包没有项目级许可证文件，本次整理未额外授予代码、程序或图像许可。

The ChatGPT logo appears in the sample wallpaper. This project is not affiliated with or endorsed by OpenAI. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). The original package contains no project-level license; this packaging work does not grant additional licenses for its code, binary, or artwork.

