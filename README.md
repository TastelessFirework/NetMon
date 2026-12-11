# NetMon

**中文** | [English](README_en.md)

<img src="Resources/AppIcon.png" alt="NetMon 应用图标" width="96">

**纯本地的 macOS 菜单栏网络流量统计工具。**  
在菜单栏实时显示上传/下载速度与当前网络今日总流量，按 Wi-Fi 名称（SSID）及 Ethernet、PPP/PPPoE、VPN 等主接口分别记录历史用量。

`v0.1.2` · `macOS 14+` · `Apple Silicon (arm64)` · `中文 / English` · `MIT`

---

## 界面预览

![NetMon 菜单栏：实时上传/下载速度与今日总流量](docs/images/menu-bar.png)

左侧显示实时上传与下载速度；右侧上方为自定义网络名称（未命名时显示 `usage`），下方为当前网络今日总流量。

<img src="docs/images/main-menu.png" alt="NetMon 下拉菜单流量明细" width="360">

> 截图中的网速与用量仅为拍摄时的实时状态。

## 核心功能

- **实时监控**：菜单栏固定宽度展示上传/下载速度与今日用量，菜单展开期间数值持续动态刷新。
- **按网络分类统计**：Wi-Fi 按 SSID 分组，支持 Ethernet、PPP/PPPoE、VPN 及其他主接口；可查看单网络与“所有网络”合计的今日、最近 7 天、本月及全部历史。
- **网络服务顺序管理**：在“当前网络”子菜单中直达系统网络设置，或经管理员认证后调整 macOS 网络服务优先级。
- **自定义网络名称**：可为 Wi-Fi、Ethernet、PPP/PPPoE 设置最多 6 个字符的简称，仅用于界面展示，不修改系统配置。
- **双语界面**：在“设置 / Settings”顶部随时切换 **中文 / English**（默认中文），重新打开菜单即生效，无需重启。
- **内置 Debug 视图**：实时查看接口计数器与采样状态，按需开启本地调试日志。

## 下载与安装

前往 **[GitHub Releases](https://github.com/TastelessFirework/NetMon/releases)** 下载最新预览版（含 `DMG`、`ZIP` 及 `SHA256SUMS` 校验文件）：

- **DMG**：打开镜像后，将 `NetMon.app` 拖入 `Applications`。
- **ZIP**：解压后，将完整的 `NetMon.app` 放入 `/Applications` 或 `~/Applications`。

> [!NOTE]
> **关于未公证与权限提示**
> - 当前版本使用 ad-hoc 签名，未经过 Apple 公证。首次打开若被 macOS 阻止，请前往 **系统设置 → 隐私与安全性** 点击 **仍要打开** 并确认（详情见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)）。
> - 首次启动会请求**位置权限**，仅用于读取当前 Wi-Fi SSID，不获取也不保存经纬度；拒绝后无法识别名称的 Wi-Fi 将暂停统计。
> - **登录时启动默认关闭**，可在“设置”中按需开启（需将应用安装至 `/Applications` 或 `~/Applications`）。

## 统计方式与限制

NetMon 每秒读取一次主接口的 64 位系统字节计数器，并每 10 秒批量写入本地 SQLite 数据库。

- **仅统计运行期间的主接口流量**：不补记应用关闭或睡眠期间的用量，也不并行统计多接口流量。
- **宁可边界少记，绝不跨网串账**：仅当采样区间两端网络与接口一致、计数器未回退且间隔 ≤ 15 秒时才计入差值；切换网络、断线、睡眠或修改设置会重建基线。
- **分组规则**：Wi-Fi 按 SSID 合并（不区分 BSSID/AP）；VPN 优先统计推断的底层 Wi-Fi/Ethernet 接口（分流 VPN 或多路径场景可能存在偏差）。
- **统计口径**：按本地日期汇总（跨午夜区间计入结束日），包含底层协议开销，不等同于逐应用统计或运营商账单；异常退出可能丢失约 10 秒未落盘数据。

## 隐私与本地数据

所有数据仅保存在本机，无账号、无广告、无 Telemetry，也不含测速或自动更新服务。

| 能力 | 权限与实现 |
| --- | --- |
| 读取 Wi-Fi SSID | CoreWLAN + Core Location 授权（仅读取 SSID，不开启定位更新） |
| 读取接口流量 | Darwin `NET_RT_IFLIST2` 64 位计数器（无抓包） |
| 调整网络服务顺序 | SystemConfiguration + 管理员认证（每次按需认证，不缓存密码） |
| 登录时启动 | `SMAppService.mainApp`（默认关闭，用户主动开启才注册） |

本地文件位置（均为未加密的本地文件，请勿提交至公开仓库）：

```text
~/Library/Application Support/SSIDTrafficMonitor/usage.sqlite3   # 历史流量与自定义名称
~/Library/Logs/SSIDTrafficMonitor/debug.log                      # 调试日志（默认关闭，无自动轮转）
```

## 更新与卸载

- **更新**：从菜单退出 NetMon，替换为新版 `NetMon.app` 后重新打开；历史数据、设置与登录项状态均会保留。
- **卸载**：先关闭“登录时启动”并退出应用，再将应用移至废纸篓；如需清理数据，删除上方两个目录即可（“设置 → 清除历史数据”也会同时清除自定义名称，不可撤销）。

## 从源码构建

环境要求：Apple Command Line Tools 或 Xcode，**Swift 6+**（无第三方 SwiftPM 依赖）。

```bash
make test      # 运行全部 31 项自动测试
make app       # Release 构建，生成 ad-hoc 签名的 dist/NetMon.app
make install   # 构建并安装到 ~/Applications（可用 INSTALL_DIR 覆盖）
make package   # 生成 arm64 DMG、ZIP 与 SHA256SUMS
```

安装后可直接启动：

```bash
open ~/Applications/NetMon.app
```

<details>
<summary>更多构建说明与项目结构</summary>

- **其他命令**：`make build`（Debug）、`make release`（Release 可执行文件）、`make icon`（修改 `Resources/AppIcon.png` 后重新生成 `Resources/AppIcon.icns`）。
- **SDK 覆盖**：构建脚本默认使用 `xcrun` 选中的 SDK（若为 macOS 27.0 CLT 且本机存在 26.5 SDK 会自动回退），也可通过 `SSID_TRAFFIC_SDK=/path/to/MacOSX.sdk make app` 指定。
- **架构限制**：默认按主机原生架构编译；发布打包要求 `arm64`，不提供 Intel 或 Universal 构建。
- **人工验收**：真实网络切换、菜单交互、权限与双语切换验收步骤见 [TESTING.md](TESTING.md)。

| 路径 | 职责 |
| --- | --- |
| `Sources/CNetworkStats` | Darwin 64 位接口计数器 C 封装 |
| `Sources/NetMonCore` | 流量归属状态机、SQLite 持久化、汇总、服务排序与多语言 |
| `Sources/NetMon` | AppKit 菜单栏 UI、网络解析、授权、登录项与采样调度 |
| `Resources` | 应用图标、`Info.plist` 版本信息、双语权限文案与 DMG 布局 |
| `Scripts/` | 构建、测试与分发打包脚本（`build.sh`、`package.sh`） |

</details>

## 许可证

基于 [MIT License](LICENSE) 开源，`Copyright (c) 2026 Eric`。应用包内附带许可证副本。
