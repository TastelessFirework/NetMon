# NetMon

[中文](README.md) | **English**

<img src="Resources/AppIcon.png" alt="NetMon app icon" width="96">

**A local-only macOS menu bar network traffic monitor.**  
Displays live upload/download speeds and today's total traffic for the active network in the menu bar, tracking usage history by Wi-Fi SSID as well as Ethernet, PPP/PPPoE, VPN, and other primary interfaces.

`v0.1.2` · `macOS 14+` · `Apple Silicon (arm64)` · `中文 / English` · `MIT`

---

## Preview

![NetMon menu bar showing live upload/download speeds and today's total traffic](docs/images/menu-bar.png)

Left: live upload and download speeds. Right: custom network name (or `usage` if unset) above today's total traffic for the active network.

<img src="docs/images/main-menu.png" alt="NetMon main menu traffic breakdown" width="360">

> Speeds and totals in screenshots reflect the state at capture time.

## Features

- **Live Monitoring**: Fixed-width menu bar summary with real-time speeds and today's total; values keep updating while the menu is open.
- **Per-Network History**: Groups Wi-Fi by SSID and tracks Ethernet, PPP/PPPoE, VPN, and other primary interfaces across Today, Last 7 Days, This Month, and All Time, plus an "All Networks" combined total.
- **Network Service Order**: Jump to macOS Network Settings or promote a network service to top priority (with administrator authentication) directly from the **Current Network** submenu.
- **Custom Network Names**: Assign up to 6-character labels for Wi-Fi, Ethernet, and PPP/PPPoE networks for display only—system names and SSIDs remain untouched.
- **Bilingual UI**: Switch between **中文** and **English** at the top of **Settings** (Chinese by default). Reopen the menu to apply—no restart required.
- **Built-in Debug View**: Inspect raw interface counters and sampling state, with optional local debug logging.

## Download & Install

Download the latest pre-release (`DMG`, `ZIP`, and `SHA256SUMS`) from **[GitHub Releases](https://github.com/TastelessFirework/NetMon/releases)**:

- **DMG**: Open the disk image and drag `NetMon.app` into `Applications`.
- **ZIP**: Extract and move the complete `NetMon.app` bundle into `/Applications` or `~/Applications`.

> [!NOTE]
> **Gatekeeper & Permissions**
> - Pre-releases are ad-hoc signed and not notarized by Apple. If macOS blocks the first launch, go to **System Settings → Privacy & Security → Open Anyway** and confirm (see [Apple's guide](https://support.apple.com/en-us/102445)).
> - NetMon requests **Location permission** on first launch solely to read the current Wi-Fi SSID. It never reads or stores geographic coordinates; denying permission pauses tracking for unidentified Wi-Fi networks.
> - **Launch at Login is off by default** and can be enabled in Settings (requires installing the app in `/Applications` or `~/Applications`).

## How Counting Works & Limitations

NetMon polls the primary interface's 64-bit byte counters every second and flushes aggregated usage to a local SQLite database every 10 seconds.

- **Primary interface while running only**: Traffic while the app is closed or sleeping, as well as parallel traffic on non-primary interfaces, is not counted.
- **Boundary-safe attribution**: Deltas are recorded only when both ends of an interval share the same network and interface, counters haven't reset, and the gap is ≤ 15 seconds. Switches, disconnects, sleep, or setting changes rebuild the baseline—transitions may slightly undercount rather than misattribute traffic.
- **Grouping**: Wi-Fi is grouped by SSID (regardless of BSSID/AP). For VPNs, NetMon prefers the inferred underlying Wi-Fi/Ethernet interface, which may be imprecise with split tunneling or multi-path routing.
- **Accounting scope**: Totals are grouped by local calendar date (intervals crossing midnight count toward the end date) and include protocol overhead—they are neither per-app stats nor carrier billing figures. An unexpected exit may lose up to ~10 seconds of unflushed data.

## Privacy & Local Data

Everything stays on your Mac. NetMon has no accounts, ads, telemetry, speed tests, or auto-updater.

| Capability | Permission & Mechanism |
| --- | --- |
| Read Wi-Fi SSID | CoreWLAN + Core Location authorization (SSID only; no location updates) |
| Read Traffic Counters | Darwin `NET_RT_IFLIST2` 64-bit interface counters (no packet capture) |
| Change Service Order | SystemConfiguration + admin authorization (per change; passwords are never cached) |
| Launch at Login | `SMAppService.mainApp` (off by default; registered only when enabled) |

Local data files (unencrypted—do not commit them to public repositories):

```text
~/Library/Application Support/SSIDTrafficMonitor/usage.sqlite3   # Usage history & custom names
~/Library/Logs/SSIDTrafficMonitor/debug.log                      # Optional debug log (off by default, no rotation)
```

## Update & Uninstall

- **Update**: Quit NetMon from its menu, replace `NetMon.app` with the new bundle, and reopen. History, preferences, and login-item state are preserved.
- **Uninstall**: Turn off Launch at Login, quit the app, and move `NetMon.app` to Trash. Optionally delete the two directories above to remove history and logs (**Settings → Clear History** also removes custom names and cannot be undone).

## Build from Source

Requirements: Apple Command Line Tools or Xcode with **Swift 6+** (zero third-party SwiftPM dependencies).

```bash
make test      # Run all 31 automated tests
make app       # Release build producing an ad-hoc signed dist/NetMon.app
make install   # Build and install to ~/Applications (override with INSTALL_DIR)
make package   # Create arm64 DMG, ZIP, and SHA256SUMS
```

Launch after installing:

```bash
open ~/Applications/NetMon.app
```

<details>
<summary>Additional build notes & project structure</summary>

- **Other targets**: `make build` (Debug), `make release` (Release binary), `make icon` (regenerate `Resources/AppIcon.icns` after editing `Resources/AppIcon.png`).
- **SDK override**: Scripts use the SDK selected by `xcrun` (with an automatic fallback to macOS 26.5 SDK when CLT defaults to 27.0). Override explicitly via `SSID_TRAFFIC_SDK=/path/to/MacOSX.sdk make app`.
- **Architecture**: Compiles for the host architecture; release packaging requires `arm64` (no Intel or Universal builds).
- **Manual testing**: On-device verification steps (in Chinese) are documented in [TESTING.md](TESTING.md).

| Path | Responsibility |
| --- | --- |
| `Sources/CNetworkStats` | C wrapper for Darwin 64-bit interface counters |
| `Sources/NetMonCore` | Attribution state machine, SQLite store, totals, service order & localization |
| `Sources/NetMon` | AppKit menu bar UI, network resolver, authorization, login item & sampling |
| `Resources` | App icon, `Info.plist` metadata, bilingual permission strings & DMG layout |
| `Scripts/` | Build, test, and release packaging scripts (`build.sh`, `package.sh`) |

</details>

## License

Released under the [MIT License](LICENSE), `Copyright (c) 2026 Eric`. A copy of the license is bundled inside the app.
