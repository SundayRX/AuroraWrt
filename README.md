<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/brand-light.svg" />
  <img src="docs/assets/brand-light.svg" width="384" alt="AuroraWrt — Illuminating The Network" />
</picture>

<p><code>Redmi AX6000 (RB06 · 110m)</code> · 面向联发科 MT7986 的定制路由器固件</p>

<p>
  <a href="https://github.com/chasey-dev/immortalwrt-mt798x-rebase"><img src="https://img.shields.io/badge/OpenWrt-25.12-4f6ef7?style=flat-square" alt="OpenWrt 25.12" /></a>
  <a href="https://github.com/torvalds/linux"><img src="https://img.shields.io/badge/Linux-6.12%20LTS-0284c7?style=flat-square" alt="Linux 6.12 LTS" /></a>
  <a href="https://github.com/hanwckf/immortalwrt-mt798x"><img src="https://img.shields.io/badge/Wi--Fi-MTK%207.6.7.3-7c3aed?style=flat-square" alt="Wi-Fi MTK 7.6.7.3" /></a>
  <a href="https://github.com/SundayRX/luci-theme-aurora"><img src="https://img.shields.io/badge/UI-Aurora%20v1.7.1-10b981?style=flat-square" alt="UI Aurora v1.7.1" /></a>
  <a href="https://github.com/hanwckf/bl-mt798x"><img src="https://img.shields.io/badge/Layout-110m-334155?style=flat-square" alt="Layout 110m" /></a>
</p>

<p>
  <a href="#下载">下载固件</a> &nbsp;·&nbsp;
  <a href="docs/flashing/README.md">安装与升级</a> &nbsp;·&nbsp;
  <a href="#选择版本">系统概览</a> &nbsp;·&nbsp;
  <a href="docs/features/README.md">功能指南</a> &nbsp;·&nbsp;
  <a href="docs/security.md">安全修复</a> &nbsp;·&nbsp;
  <a href="docs/sources-and-licenses.md">来源与许可</a>
</p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/overview-light.png" />
  <img src="docs/assets/overview-light.png" width="960" alt="AuroraWrt 25.12 Aurora 管理主界面概览" />
</picture>

</div>

---

<a id="选择版本"></a>

**AuroraWrt** 是面向 **Redmi AX6000（`RB06` · 标准 `110m` 布局）** 维护的定制路由器固件。当前主动维护 **AuroraWrt 25.12（Linux 6.12 LTS）** 主线，整合联发科原厂无线驱动、硬件转发加速与 **Aurora** 管理界面，兼顾无线吞吐、系统稳定性与日常网页操作效率。

> **硬件与分区边界**：本仓库仅适配 **Redmi AX6000（型号 `RB06`）** 的标准 **`110m`（`immortalwrt-110m`）** 大分区布局。小米 AX6000（`RA72`）、原厂官方分区、`stock` 与 `ubootmod` 布局无法在网页端直接刷入；首次刷机请先确认 [设备与分区布局](docs/flashing/README.md#layout-comparison)。

## 系统概览

| 维度 | 架构与功能说明 |
|---|---|
| **系统内核与架构** | 基于 OpenWrt / ImmortalWrt `25.12` 与 **Linux 6.12 LTS**，采用 OpenSSL 3.5 LTS、`fw4`（`nftables`）、**APK** 软件包管理与 MT7531 **DSA** 独立端口模型。 |
| **无线驱动与硬件加速** | 搭载适配 6.12 内核的 MediaTek **`mt_wifi` 7.6.7.3** 厂商无线驱动（支持 `4×4 160 MHz` 频宽与双频信道分析），配合 **HNAT + WED** 硬件转发引擎降低 CPU 转发负载。 |
| **Aurora 管理界面** | 内置 `luci-theme-aurora`（v1.7.1 · `Apache-2.0`），提供卡片式概览与深浅双色外观；纯本地静态资源、无外部 CDN 依赖，路由器端无常驻后台守护进程，不增加额外 RPC 轮询。 |
| **家庭网络内置工具** | 集成系统级 **加密 DNS（DoH）**、**局域网 IPTV 组播转发**、**路由器配置向导**、**WAN 流量平衡与测速（FlowBalance）**、**多接口 MAC 地址管理**及基础流控与运维工具；默认配置保守，非必需服务均按需启用。 |

> **软件包与历史归档**：25.12 采用 `.apk` 软件包格式（不兼容旧版 `.ipk`），安装第三方软件前请确认其适配 `fw4` 与当前内核。早期 `24.10`（Linux 6.6）与 `21.02`（Linux 5.4）版本保留于 [GitHub Releases](https://github.com/SundayRX/AuroraWrt/releases) 供只读查阅。

---

<a id="aurora"></a>

## Aurora 管理界面

AuroraWrt 25.12 默认搭载 **`luci-theme-aurora`（v1.7.1 · `Apache-2.0` 开源许可）**，配套的 **Aurora 矢量徽标**（[`docs/assets/aurora.svg`](docs/assets/aurora.svg)）以天青、靛蓝与星云紫渐变光带为视觉基础，为日常路由管理提供清晰一致的网页操作界面：

- **三态外观与强调色** — 支持跟随系统、浅色与深色模式无缝切换，首屏加载无闪烁；内置极光靛蓝、冰川青、翠玉绿、星云紫、极简石墨 5 套强调色及自定义 HEX 拾色器，可在 **系统 → Aurora 外观设置** 中实时预览并生效。
- **卡片式概览与网口状态** — 四宫格关键指标、桌面端并排「内存 + 存储」卡片、四档温控自适应变色徽章，以及带 `TX / RX` 速率提示的横向网口胶囊，核心状态集中呈现。
- **双维语义网络标识** — 按网络类型区分色彩（WAN 珊瑚红、LAN 翠玉绿、2.4G 琥珀金、5G 靛蓝、IPTV 青碧色、专用隧道青色、停用状态灰色），并按边框形态区分实体网口、虚拟动态接口与 `lan4` + `VLAN 99` 等复合设备标签。
- **快捷导航、说明收纳与多端适配** — 支持可折叠图标侧栏、`Ctrl+K` / `Cmd+K` 全局命令跳转面板，可将纯文本参数说明收纳为 `?` 弹出气泡，并针对桌面端、平板（含侧栏展开态）与手机屏幕优化表格及卡片响应式布局。
- **本地静态资源、离线可用** — 不请求外部 CDN，断网环境也可正常加载管理页面；主题面向 LuCI 原生页面与系统内嵌组件设计，第三方独立界面插件保持原有样式，随固件版本同步更新。

更多界面特性与温控档位说明，请参阅 [Aurora 极光界面详览](docs/systems/25.12-6.12.md#aurora-theme)。

---

## 主要功能与使用场景

内置功能围绕常用家庭网络场景整合，保持与硬件加速和系统默认配置的兼容性：

| 应用场景 | 内置能力与使用方式 | 深入了解 |
|---|---|---|
| **域名加密查询（DoH）** | 内置系统级 **加密 DNS（DoH）**，支持域名/IP 上游、引导 IP（Bootstrap）及与第三方 DNS 转发服务的协同避让；支持查看实时上游状态并自主选择是否允许故障回退普通 DNS。 | [DNS 与加密查询指南](docs/features/dns.md#doh) |
| **局域网 IPTV 组播转发** | 预装 **`rtp2httpd`**（默认 `:9688`）与 **`路由器配置向导`**，支持 `#genre#` TXT 转标准 M3U、局域网多终端播放、**独立路由表 `100`** 单播回看隔离以及桥接光猫后台/本地 NTP 互通。 | [IPTV 组播转发与单播路由](docs/features/iptv.md) |
| **多接口 MAC 地址管理** | 在 **设备** 与 **无线** 设置中查看、编辑、一键恢复出厂 MAC，或按厂商 OUI 前缀生成地址；所有更改经汇总核对后通过 **保存并重启** 同步生效。 | [MAC 地址管理指南](docs/features/mac-address.md) |
| **WAN 流量平衡与测速** | 预装 **`FlowBalance`**（**服务 → 流量平衡**，默认关闭且站点池留空），支持按 `10:1` 等目标比例与低峰时段自动调节下行、忙时避让、单线复用隔离与多站点测速。 | [WAN 流量平衡与测速指南](docs/features/flowbalance.md) |
| **无线诊断与日常运维** | 提供双频 `80 / 160 / 80+80 MHz` **信道分析**（<a id="查看周边-wi-fi"></a>按需扫描、不自动跳频）、MTK 硬件 QoS 与上网时段控制、系统原生 NTP 校时与本地 NTP 授时、网页文件传输与 SFTP（端口 `22`）、APK 上传增强及升级备份去重。 | [25.12 系统特性与修复清单](docs/systems/25.12-6.12.md) |

---

<a id="下载"></a>
<a id="2512--linux-612"></a>

## 获取 AuroraWrt 25.12

<!-- AX6000:25.12-6.12:START -->
- [下载最新版本与查看说明](https://github.com/SundayRX/AuroraWrt/releases/tag/AuroraWrt-25.12-Kernel-6.12-db375dd-20261222T140143Z) · 编译时间：2026-12-22 14:01:43 UTC
- [全部版本与历史固件](https://github.com/SundayRX/AuroraWrt/releases?q=%2225.12-6.12%22)

| 项目 | 此固件版本 |
| --- | --- |
| 系统 | AuroraWrt 25.12-SNAPSHOT `r0-db375dd` |
| 内核 | Linux `6.12.112` |
| 布局 | 普通 110m（`immortalwrt-110m`） |
| Wi-Fi 驱动 | MediaTek `mt_wifi` `7.6.7.3` |
| LuCI | `26.322.27569~476b525` |
| Aurora | `1.7.1` |
<!-- AX6000:25.12-6.12:END -->

打开发行页后，请下载 **Assets 中以 `AuroraWrt-25.12-` 开头的固件 ZIP 压缩包**（`ImmortalWrt-25.12-` 开头为更名前的 Argon 界面早期版，底部的 `Source code` 归档不能用于刷机；ZIP 文件名末尾 `Z` 代表 UTC 编译时刻）。解压并使用 `SHA256SUMS` 完成 [下载完整性校验](docs/flashing/README.md#verify-download) 后，按你的刷机入口选用对应文件：

| 包内文件 | 何时使用 |
|---|---|
| `firmware/*squashfs-sysupgrade.bin` | **已有普通 `110m` 系统**：通过 LuCI「系统 → 备份/升级」在线更新或回退 |
| `firmware/*squashfs-factory.bin` | **U-Boot 恢复页**：首次转换 `110m` 安装或系统恢复重刷 |
| `bootloader/*-fip-fixed-parts.bin` | **RB06 普通 `110m` 引导（FIP）**：仅小米原厂首次刷机或更新引导使用，日常升级**无需重刷**，切勿传到 LuCI 网页 |

> `sysupgrade.bin` 与 `factory.bin` 根据刷机入口二选一即可，无需先后连续刷入。历史只读归档可按需检索：[早期 ImmortalWrt 25.12](https://github.com/SundayRX/AuroraWrt/releases?q=%22ImmortalWrt-25.12%22) · [24.10（Linux 6.6）](https://github.com/SundayRX/AuroraWrt/releases?q=%2224.10-6.6%22) · [21.02（Linux 5.4）](https://github.com/SundayRX/AuroraWrt/releases?q=%2221.02-5.4%22)。

---

<a id="安装与使用"></a>
<a id="dns-settings"></a>
<a id="pppoe-宽带拨号"></a>
<a id="dhcp-自动获取地址上网"></a>

## 快速上手与文档中心

### 出厂默认约定与首次联网

全新安装或清空配置重启后，系统出厂默认值如下（保留配置升级会沿用原有的管理地址、密码与网络配置）：

- **管理后台**：[`http://192.168.31.1`](http://192.168.31.1) &nbsp;|&nbsp; **账号**：`root`（未预设密码，首次登录页面设定） &nbsp;|&nbsp; **时区**：`Asia/Singapore`（UTC+8） &nbsp;|&nbsp; **LAN IPv6**：默认关闭

1. **接入管理端** — 网线连接电脑与路由器任意 LAN 口，浏览器打开 `192.168.31.1` 设置管理员密码。
2. **配置宽带上网** — 进入 **网络 → 接口 → WAN**：光猫桥接拨号选 **PPPoE** 填写账号密码；光猫已拨号或接入上级路由保持 **DHCP 客户端**。
3. **开启无线与扩展功能** — 配置 2.4 GHz / 5 GHz Wi-Fi 并验证联网后，再按需启用 DoH、IPTV 或其他扩展插件。

- **同系列平滑升级**：从本仓库早期 `ImmortalWrt 25.12` 或兼容 `25.12` 版本升级，支持保留配置平滑过渡；**从 `21.02` / `24.10` 跨代升级或回退务必取消勾选“保留配置”**。
- **U-Boot 多布局提醒**：若使用多布局版 `hanwckf` U-Boot 刷机，下拉菜单务必选择 **`immortalwrt-110m`**（切勿选 `default`）。

### 使用文档导航

| 文档主题 | 核心涵盖内容 | 阅读入口 |
|---|---|---|
| **25.12 系统详情与改进清单** | Aurora 界面特性、系统组件、工程修复清单、使用须知与常见问题 | [docs/systems/25.12-6.12.md](docs/systems/25.12-6.12.md) |
| **安全漏洞修复清单** | 已修复漏洞官方编号（CVE / GHSA）、漏洞公开日期、严重度评分、危害影响与修复基线版本 | [docs/security.md](docs/security.md) |
| **安装、升级与恢复指南** | 小米原厂首次刷机全流程、Web 升级、跨代迁移、APK 手动安装选项、升级备份去重与 U-Boot 恢复 | [docs/flashing/README.md](docs/flashing/README.md) |
| **局域网、DHCP 与固定地址** | 网关/DHCP 原理、静态租约与 ARP 绑定、拖动排序与主机名说明、更改 `192.168.31.1` 网段 | [docs/features/lan.md](docs/features/lan.md) |
| **DNS、加密查询与转发协同** | 普通 DNS（含 WAN/WAN6）、系统级 DoH 与引导 IP、故障回退策略与排障 | [docs/features/dns.md](docs/features/dns.md) |
| **多接口 MAC 地址管理** | 有线/VLAN/无线独立 MAC 编辑、OUI 厂商前缀生成器与出厂 MAC 恢复 | [docs/features/mac-address.md](docs/features/mac-address.md) |
| **WAN 流量平衡与测速** | FlowBalance 默认参数、站点分组导入与测速、定时调度、忙时避让与单线隔离 | [docs/features/flowbalance.md](docs/features/flowbalance.md) |
| **局域网 IPTV 组播转发** | LAN4 独立接口与 VLAN、防火墙、`rtp2httpd` 播放列表管理与策略路由表 `100` | [docs/features/iptv.md](docs/features/iptv.md) |

---

<a id="反馈"></a>

## 致谢、许可与问题反馈

**AuroraWrt** 依托于开源社区的长期积累：感谢 **OpenWrt / ImmortalWrt** 提供的系统底座，感谢 **MediaTek** 无线与硬件加速生态，以及 **`hanwckf`**、**`padavanonly`**、**`chasey-dev`**（`25.12` 系列初始主源码取自 `chasey-dev/immortalwrt-mt798x-rebase`，由本项目继续定制与维护）和各开源主题、组件作者的贡献。完整的上游项目列表与开源许可条款请参阅 [来源与许可](docs/sources-and-licenses.md)。

在使用中遇到问题，欢迎提交 [GitHub Issue](https://github.com/SundayRX/AuroraWrt/issues)。反馈时请附上**完整 Release Tag 或编译时间、刷机方式、是否保留配置及复现步骤**，上传截图或日志前请先移除宽带账号、密码、个人配置链接及 MAC 等隐私信息。

---

<p align="center">
  <img src="docs/assets/aurora.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp;&nbsp;<strong>AuroraWrt · Illuminating The Network</strong><br />
  <sub>Copyright &copy; 2026 <a href="https://github.com/SundayRX">SundayRX</a></sub>
</p>

<!-- AX6000:DOCUMENTS:{"build":{"commit":"db375ddd7c17e6df7a5c85c7baf21b484b4e63bb","run_attempt":"1","run_id":"51073875260"},"schema":1,"templates_sha256":"5ac7c1d912298825c338052e2f146917d310fa2f0dd5cc15724827f5816b6bb0"} -->
