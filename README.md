# VoiceInput-assets

本仓库为 [AmatsuZero/VoiceInput](https://github.com/AmatsuZero/VoiceInput) 宣传页与对外分发的**专用静态媒体资源仓**，通过 jsDelivr 全球 CDN 对外提供视频、封面帧与高清 2× Retina 产品截图，避免将大体积二进制宣传物料写入主代码仓库的 Git 历史。

## CDN 引用格式

```text
https://cdn.jsdelivr.net/gh/AmatsuZero/VoiceInput-assets@main/videos/<filename>.mp4
https://cdn.jsdelivr.net/gh/AmatsuZero/VoiceInput-assets@main/posters/<filename>.jpg
https://cdn.jsdelivr.net/gh/AmatsuZero/VoiceInput-assets@main/screenshots/<filename>.png
```

## 目录结构

- `videos/`：四支简体中文宣传成片（H.264 `yuv420p` + AAC 48 kHz，均小于 jsDelivr 单文件 20 MB 限制）
  - `VoiceInput_Website_Promo_16x9_zh.mp4`（官网跨平台完整宣传片，16:9，73.05s）
  - `VoiceInput_AppStore_Preview_16x9_zh.mp4`（Mac App Store 纯 macOS 合规预览片，16:9，29.06s）
  - `VoiceInput_Windows_Preview_16x9_zh.mp4`（Windows 11 原生视觉预览片，16:9，31.55s）
  - `VoiceInput_Vertical_Ad_9x16_zh.mp4`（竖屏短视频信息流投放版，9:16，47.72s）
- `posters/`：四支宣传成片的高清首屏封面帧
- `screenshots/`：桌面客户端、全主流浏览器扩展及 Xcode XCTest 实测性能图表（2× Retina）

> 请勿随意删除或重命名已发布文件路径，以免宣传页或外链失效。
