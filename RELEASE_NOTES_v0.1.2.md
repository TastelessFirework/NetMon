# NetMon v0.1.2 — 应用图标与文档优化

## 更新内容

- **优化应用图标**：放大主体角色并精简蛛网线条，提升在 Finder、程序坞与启动台中的清晰度。
- **优化中英文文档**：重构并精简 [README](https://github.com/TastelessFirework/NetMon/blob/v0.1.2/README.md)、[English README](https://github.com/TastelessFirework/NetMon/blob/v0.1.2/README_en.md) 与 [人工验收清单](https://github.com/TastelessFirework/NetMon/blob/v0.1.2/TESTING.md)，提升可读性并减少冗余描述。
- **版本更新**：升级至 `0.1.2`（Build 3），重新打包并包含新版图标。

## 下载与升级

支持 **macOS 14+、Apple Silicon / arm64**，继续采用 ad-hoc 签名、未经过 Apple 公证（Pre-release），基于 MIT 许可证开源。

- `NetMon-0.1.2-arm64.dmg`：打开镜像后将 `NetMon.app` 拖入 `Applications`。
- `NetMon-0.1.2-arm64.zip`：解压后将完整的 `NetMon.app` 放入 `/Applications` 或 `~/Applications`。
- `SHA256SUMS`：DMG 与 ZIP 的 SHA-256 校验值。

升级前请先从菜单退出旧版，再替换应用包；历史流量数据、应用设置与登录项状态均会保留。首次打开若被 macOS 阻止，请前往 **系统设置 → 隐私与安全性 → 仍要打开** 放行。

## 验证说明

- 31 项自动测试全部通过；Release 构建（`arm64`、`minos 14.0`）、ad-hoc 签名、新版图标、许可证及 DMG/ZIP 校验和均已验证。
- 本次未安装或重启本机运行实例，完整实机功能矩阵与 macOS 14 最低系统兼容性仍待验收。

---

## English

### What's Changed

- **Refined App Icon**: Larger mascot with cleaner web lines for sharper clarity in Finder, Dock, and Launchpad.
- **Streamlined Documentation**: Reorganized [README](https://github.com/TastelessFirework/NetMon/blob/v0.1.2/README_en.md) and [TESTING.md](https://github.com/TastelessFirework/NetMon/blob/v0.1.2/TESTING.md) for better readability on GitHub with less redundancy.
- **Version Bump**: Updated to `0.1.2` (Build 3) and repackaged with the updated icon.

### Download & Upgrade

Requires **macOS 14+ on Apple Silicon (arm64)**. This is an **ad-hoc signed, unnotarized pre-release** under the MIT License. Quit the existing app before replacing it; usage history, preferences, and login-item state are preserved. Verify downloads against `SHA256SUMS`. All 31 automated tests and release bundle checks passed.
