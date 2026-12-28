<p align="center">
  <img alt="Gongmai Studio — 免费工业协议仿真与现场调试工作台" src="./assets/gongmai-studio.svg" width="88" />
</p>

<h1 align="center">Gongmai Studio（工脉仿真工作站）</h1>

<p align="center">
  <strong>永久免费 · 纯单机零上报 · 跨平台原生桌面工业协议仿真、真机安全调试与设备发现工作台</strong>
</p>

<p align="center">
  <a href="https://github.com/jmuerlab/gongmai-studio/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/jmuerlab/gongmai-studio?label=Download&color=2563EB" /></a>
  <a href="https://docs.jmuer.cn/gongmai/studio/"><img alt="官方文档中心" src="https://img.shields.io/badge/官方文档-docs.jmuer.cn-2563EB" /></a>
  <a href="https://docs.jmuer.cn/gongmai/studio/user-manual"><img alt="完整操作手册" src="https://img.shields.io/badge/操作手册-User%20Manual-0EA5E9" /></a>
  <a href="./LICENSE"><img alt="Free Desktop License" src="https://img.shields.io/badge/License-Free%20Desktop%20Client-10B981" /></a>
  <a href="https://www.jmuer.cn/"><img alt="家睦科技官网" src="https://img.shields.io/badge/官网-www.jmuer.cn-0F172A" /></a>
</p>

<p align="center">
  <strong>简体中文</strong> ｜ <a href="./README.en.md">English</a>
</p>

---

> 📦 **立即下载客户端**：前往 [GitHub Releases](https://github.com/jmuerlab/gongmai-studio/releases/latest) 获取 **macOS / Windows / Linux** 免费安装包
> 📚 **在线文档与图文手册**：[产品总览与安装指引](https://docs.jmuer.cn/gongmai/studio/) ｜ [完整操作手册](https://docs.jmuer.cn/gongmai/studio/user-manual) ｜ [版本更新日志](./CHANGELOG.md)
> ℹ️ **仓库说明**：本仓库为 **Gongmai Studio 官方免费客户端公开分发仓库**，用于提供全平台安装包下载、使用说明与问题反馈（Issues），不包含底层私有源码。

---

## 核心特性

- **永久免费 · 纯单机运行 · 零数据上报**：无需购买授权、无需注册登录、无需联网激活；全部仿真、抓包、真机通信与设备发现均在本地完成，绝不上传任何用户数据、点表或现场网络拓扑。
- **开箱即用原生桌面窗口**：免装额外运行环境，双击即打开独立桌面工作台窗口；本地配置持久化于 `~/.gongmai-studio/config.db`，运行期实时内存、报文与发现观测纯驻留内存，关闭即释放。
- **AI-Native 本地 MCP Server 与自动化回归剧本**：启动即默认开放本机回环 `127.0.0.1:18731/mcp`（默认只读安全模式，19 项工业工具，Cursor / Claude Code / Codex 一键接入），支持多步骤自动化联调验收剧本、强制 `teardown` 清理与一键导出 Markdown 验收报告。
- **多协议虚拟设备仿真工作站**：覆盖 Modbus、Siemens S7、Mitsubishi MC、Omron FINS、OPC UA、BACnet、IEC 104、MQTT、EtherNet/IP、串口等全系工业协议；内置分层分组树、四端序块内存编辑、**手动内存快照导入导出**、16-bit 位域灯阵、工程点表碰撞检测、**7 套行业预设模板**、本地虚拟串口池（PTY）与微秒级 **FaultProxy** 传输故障注入。
- **表达式脚本、动态条码与 60fps 真实时间轴示波器**：提供 10 种工艺拟合波形、安全表达式脚本与动态条码/字符串生成（5 步语法预览）、已解锁真机周期灌数及跨设备 `IF → THEN` 联锁规则；后端时间戳环形缓冲确保最小化切回前台波形无损一致。
- **真机安全调试器（默认只读安全锁 + 并发压测 + 工程量换算）**：新建真机会话默认强制只读保护，解锁写入需输入会话 ID 二次确认；新增 **1..64 并发通信压测（QPS / P50 / P95 / P99）** 与 **四端序点表工程量换算（缩放/偏移/公式/单位）**，配套全局一键急停锁死、200 条写入审计与一键克隆真机。
- **设备与点位发现工作台**：支持离线导入 PCAP/PCAPNG、一键分析 WireTap 实时帧及受控主动只读探测，自动推断点位数据类型与字节序并回溯原始请求/响应报文证据，一键转为仿真设备、只读真机调试或标准 **LINKVERO Profile**。
- **报文分析仪、裸报文调试助手 & M10 工具箱**：250,000 帧环形缓冲录制、CSV/NDJSON 导出与多倍速回放；新增 **Raw TCP/UDP/Serial 裸报文收发调试助手**（一键自动追加 5 种工业校验和、实时 TX/RX 帧流直连解码与端序诊断）。

---

## 界面预览

| 工作台概览与实时拓扑 | 多协议仿真工作站与块内存编辑 |
| :---: | :---: |
| ![工作台概览](./assets/screenshots/01-dashboard.png) | ![多协议仿真工作站](./assets/screenshots/02-workstation-oscilloscope.png) |

| 60fps 实时示波器与数据拟合规则 | 真机安全调试器与只读安全锁 |
| :---: | :---: |
| ![信号拟合与实时示波器](./assets/screenshots/04-signals-rules.png) | ![真机安全调试器](./assets/screenshots/05-live-debugger.png) |

| 设备与点位发现工作台（证据追溯 & 一键转化） | 报文分析仪（表格化协议解码 & 录制回放） |
| :---: | :---: |
| ![点位发现与证据追溯](./assets/screenshots/07-discovery-points.png) | ![报文分析仪](./assets/screenshots/08-wiretap-decode.png) |

---

## 下载与安装

前往 [GitHub Releases](https://github.com/jmuerlab/gongmai-studio/releases/latest) 下载对应操作系统的最新安装包，并可使用同版本 `checksums.txt` 校验文件完整性：

| 操作系统 | 架构 | 安装包格式 | 安装与启动方式 |
| :--- | :---: | :---: | :--- |
| **macOS** | Apple Silicon (`arm64`) / Intel (`amd64`) | `.dmg` / `.app.zip` | 打开 `.dmg` 将 **Gongmai Studio.app** 拖入 `Applications`；首次若遇 Gatekeeper 提示请执行 `xattr -dr com.apple.quarantine "/Applications/Gongmai Studio.app"` 后双击启动 |
| **Windows** | x64 (`amd64`) / ARM64 (`arm64`) | `.zip`（含免管理员安装脚本） | 解压后运行 `powershell -ExecutionPolicy Bypass -File .\Install-Gongmai-Studio.ps1 -Launch` 自动创建桌面快捷方式；或直接双击 `gongmai-studio.exe` 绿色运行 |
| **Linux** | x64 (`amd64`) / ARM64 (`arm64`) | `.deb` / `.tar.gz` | Ubuntu / Debian / 统信 UOS / 麒麟执行 `sudo dpkg -i gongmai-studio_*_linux_amd64.deb`；其他发行版解压 `.tar.gz` 后执行 `./install.sh`（免 sudo）或 `sudo ./install.sh` |

### SHA256 完整性校验

```bash
# macOS
shasum -a 256 -c checksums.txt --ignore-missing

# Linux
sha256sum -c checksums.txt --ignore-missing
```

```powershell
# Windows PowerShell
Get-FileHash .\gongmai-studio_*_windows_amd64.zip -Algorithm SHA256
```

---

## 关联产品生态

Gongmai Studio 与家睦科技全系工业产品共享统一协议标准与设备模型：

- **[LINKVERO 多设备群体管控底座](https://docs.jmuer.cn/linkvero/)**：支持与 Gongmai Studio 双向无缝导入导出标准 `ProjectBundle`（YAML / JSON）设备 Profile，现场发现与仿真验证成果一键投产。
- **[工脉 Gongmai 协议内核](https://docs.jmuer.cn/gongmai/)**：覆盖 138 协议族 / 275 工业通信方案（[查看协议矩阵](https://docs.jmuer.cn/gongmai/protocols)）。
- **[Gongmai SECS/GEM Driver SDK](https://github.com/jmuerlab/gongmai-secs-driver)**：面向半导体机台上位机的商业级 SECS/GEM 驱动 SDK。

---

## 问题反馈与联系我们

- 使用问题或功能建议：欢迎直接提交 [GitHub Issue](https://github.com/jmuerlab/gongmai-studio/issues)
- 完整操作文档：[https://docs.jmuer.cn/gongmai/studio/user-manual](https://docs.jmuer.cn/gongmai/studio/user-manual)
- 商务与企业定制咨询：`ivan.zhang@jmuer.com` ｜ [https://www.jmuer.cn](https://www.jmuer.cn/)
