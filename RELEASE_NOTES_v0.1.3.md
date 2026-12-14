# NetMon v0.1.3 — 菜单栏流量显示优化

## 更新内容

- 将菜单栏摘要宽度收窄到 100 pt，重新分配测速栏与今日流量之间的留白。
- 今日流量达到 `1000 MB` 时提前切换到 GB，仍按 1024 换算，显示为 `0.98 GB`。其他单位的读数过宽时，仅缩小今日流量文字，避免裁切。

## 下载与升级

此预览版支持 **macOS 14+、Apple Silicon（arm64）**，采用 ad-hoc 签名，未经过 Apple 公证。

- `NetMon-0.1.3-arm64.dmg`。打开镜像后将 `NetMon.app` 拖入 `Applications`。
- `NetMon-0.1.3-arm64.zip`。解压后将 `NetMon.app` 放入 `/Applications` 或 `~/Applications`。
- `SHA256SUMS`。包含 DMG 与 ZIP 的 SHA-256 校验值。

升级前请退出旧版，再替换应用。

## English

- The menu bar summary now uses 100 pt, with adjusted spacing between live speeds and today's usage.
- At `1000 MB`, today's usage switches to `0.98 GB` using the existing 1024-based conversion. Other wide usage values use a smaller font to stay visible.

This ad-hoc signed, unnotarized pre-release requires **macOS 14 or later on Apple Silicon (arm64)**. Quit the old version before replacing it. Download the DMG or ZIP and use `SHA256SUMS` to verify the download.
