<p align="center">
  <img alt="Gongmai Studio — Free Industrial Protocol Simulation & Debugging Workbench" src="./assets/gongmai-studio.svg" width="88" />
</p>

<h1 align="center">Gongmai Studio</h1>

<p align="center">
  <strong>Free Forever · 100% Local & Zero Telemetry · Cross-Platform Native Desktop Industrial Protocol Workbench</strong>
</p>

<p align="center">
  <a href="https://github.com/jmuerlab/gongmai-studio/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/jmuerlab/gongmai-studio?label=Download&color=2563EB" /></a>
  <a href="https://docs.jmuer.cn/en/gongmai/studio/"><img alt="Documentation" src="https://img.shields.io/badge/Docs-docs.jmuer.cn-2563EB" /></a>
  <a href="https://docs.jmuer.cn/en/gongmai/studio/user-manual"><img alt="User Manual" src="https://img.shields.io/badge/Manual-User%20Guide-0EA5E9" /></a>
  <a href="./LICENSE"><img alt="Free Desktop License" src="https://img.shields.io/badge/License-Free%20Desktop%20Client-10B981" /></a>
  <a href="https://www.jmuer.cn/"><img alt="JMUER" src="https://img.shields.io/badge/Website-www.jmuer.cn-0F172A" /></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> ｜ <strong>English</strong>
</p>

---

> 📦 **Download Now**: Get the latest **macOS / Windows / Linux** installers from [GitHub Releases](https://github.com/jmuerlab/gongmai-studio/releases/latest)
> 📚 **Documentation**: [Overview & Installation](https://docs.jmuer.cn/en/gongmai/studio/) ｜ [Complete User Manual](https://docs.jmuer.cn/en/gongmai/studio/user-manual) ｜ [Changelog](./CHANGELOG.md)
> ℹ️ **About This Repository**: This is the **official public binary distribution repository** for Gongmai Studio installers, documentation, and issue tracking. Proprietary source code is not hosted in this repository.

---

## Key Capabilities

- **Free Forever · 100% Local · Zero Telemetry**: No license key, no account sign-in, and zero outbound network calls—safe for air-gapped factories and regulated OT networks.
- **Native Desktop Window, Zero Runtime Setup**: Lightweight standalone desktop client for macOS, Windows, and Linux. Double-click to open directly in a native window; configurations persist locally at `~/.gongmai-studio/config.db` while live register values, packets, and discovery observations remain strictly in RAM.
- **Multi-Protocol Simulation Workstation**: Simulate Modbus, Siemens S7, Mitsubishi MC, Omron FINS, OPC UA, BACnet, IEC 104, MQTT, EtherNet/IP, serial protocols, and more—complete with hierarchical device groups, four-endianness Block Memory Editor, 16-bit bitfield LED matrix, tag collision checks, **7 built-in industry templates**, local virtual serial PTY pairs, and microsecond **FaultProxy** fault injection.
- **Industrial Data Fitting & 60fps Oscilloscope**: 10 signal fitting modes (Sine, Linear, Polynomial, Piecewise Recipe, Gaussian, Square, Triangle, Step, Random, Constant), cross-instance `IF → THEN` interlock rules, and a 60fps multi-channel oscilloscope with overlaid threshold lines.
- **Live Safe Debugger (Read-Only Safety Lock by Default)**: Every live connection starts strictly read-only, requiring typed session ID confirmation to unlock writes, backed by a global **Emergency Lock All** button, poll groups with sparklines, a 200-entry write audit log, and one-click cloning of live PLCs into local offline simulators.
- **Device & Point Discovery Workbench**: Import PCAP/PCAPNG captures offline, analyze WireTap live frames, or run explicitly authorized controlled active read-only probing to infer data types and endianness with raw packet evidence—then convert in one click into a simulator, read-only live debugger, or standard **LINKVERO Profile**.
- **WireTap Analyzer, Gateway Config Check & M10 Toolbox**: 250,000-frame ring recorder, CSV/NDJSON export, multi-speed offline replay, 4-column structured protocol decoding, multi-endian byte diagnoser, 5 industrial checksums, and local serial port scanner.

---

## Screenshots

| Dashboard & Live Topology | Multi-Protocol Simulation Workstation |
| :---: | :---: |
| ![Dashboard](./assets/screenshots/01-dashboard.png) | ![Simulation Workstation](./assets/screenshots/02-workstation-oscilloscope.png) |

| 60fps Real-Time Oscilloscope & Rules | Live Safe Debugger & Read-Only Lock |
| :---: | :---: |
| ![Signals & Oscilloscope](./assets/screenshots/04-signals-rules.png) | ![Live Safe Debugger](./assets/screenshots/05-live-debugger.png) |

| Device & Point Discovery Workbench | WireTap Packet Analyzer & Decoder |
| :---: | :---: |
| ![Discovery Workbench](./assets/screenshots/07-discovery-points.png) | ![WireTap Analyzer](./assets/screenshots/08-wiretap-decode.png) |

---

## Download & Installation

Download the installer for your OS from [GitHub Releases](https://github.com/jmuerlab/gongmai-studio/releases/latest) and verify integrity using `checksums.txt`:

| OS | Architecture | Format | Quick Install |
| :--- | :---: | :---: | :--- |
| **macOS** | Apple Silicon (`arm64`) / Intel (`amd64`) | `.dmg` / `.app.zip` | Drag **Gongmai Studio.app** to `Applications`. If Gatekeeper prompts on first launch, run `xattr -dr com.apple.quarantine "/Applications/Gongmai Studio.app"` |
| **Windows** | x64 (`amd64`) / ARM64 (`arm64`) | `.zip` | Extract and run `powershell -ExecutionPolicy Bypass -File .\Install-Gongmai-Studio.ps1 -Launch` (no admin required), or double-click `gongmai-studio.exe` directly |
| **Linux** | x64 (`amd64`) / ARM64 (`arm64`) | `.deb` / `.tar.gz` | Debian/Ubuntu/UOS/Kylin: `sudo dpkg -i gongmai-studio_*_linux_amd64.deb`; Other distros: extract `.tar.gz` and run `./install.sh` (or `sudo ./install.sh`) |

---

## Related Products

- **[LINKVERO Fleet Connectivity Platform](https://docs.jmuer.cn/en/linkvero/)**: Bidirectional `ProjectBundle` (YAML/JSON) Profile interoperability with Gongmai Studio.
- **[Gongmai Protocol Kernel](https://docs.jmuer.cn/en/gongmai/)**: 138 protocol families / 275 canonical industrial schemes ([Protocol Matrix](https://docs.jmuer.cn/en/gongmai/protocols)).
- **[Gongmai SECS/GEM Driver SDK](https://github.com/jmuerlab/gongmai-secs-driver)**: Commercial semiconductor SECS/GEM driver SDK.

---

## Support & Feedback

- Bug reports & feature requests: [GitHub Issues](https://github.com/jmuerlab/gongmai-studio/issues)
- Full documentation: [https://docs.jmuer.cn/en/gongmai/studio/user-manual](https://docs.jmuer.cn/en/gongmai/studio/user-manual)
- Enterprise inquiries: `ivan.zhang@jmuer.com` ｜ [https://www.jmuer.cn](https://www.jmuer.cn/)
