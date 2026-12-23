# 来源与许可

[返回首页](../README.md) · [AuroraWrt 25.12 / 6.12](systems/25.12-6.12.md) · [安装指南](flashing/README.md) · [安全修复](security.md)

本固件基于 OpenWrt / ImmortalWrt，采用 MediaTek 无线与硬件加速组件，并整合 hanwckf、padavanonly、chasey-dev 等项目的适配成果。25.12 系列的初始主源码取自 [chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)，由本项目继续定制与维护。

固件内所有上游组件原有的版权声明与开源/专有许可条款继续适用。

---

## 如何核对版本、组件与时间

- **查看运行版本**：登录路由器后，在 **状态 → 概览** 可查看当前固件版本号与编译时间；每次发行页均列出了对应版本的产品名、系统版本、Linux 内核、分区布局、Wi-Fi 驱动、LuCI 与默认主题版本，安装包内的 `packages.txt` 则完整记录了预装软件包清单。
- **关于版本命名**：当前正式发行统一使用 `AuroraWrt` 产品名称（早期测试版曾沿用 `ImmortalWrt` 命名）。选用镜像时请始终选择最新的 `AuroraWrt-25.12-` 正式发行包，并核对设备型号（RB06）与普通 `110m` 布局。
- **关于编译时间时差**：GitHub 下载页与 ZIP 文件名中的时间戳采用 **UTC**，而路由器管理页面会按设定的本地时区（例如 `Asia/Singapore`，UTC+8）换算显示；两者钟点不同，对应同一编译时刻。
- **提交问题反馈**：请一并提供完整的固件版本、Release Tag 或 ZIP 文件名。

---

## 主要上游与组件来源

| 模块 / 系列 | 上游项目与归属说明 |
|---|---|
| 系统底座 | [OpenWrt](https://openwrt.org/) / [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 及其上游基础组件 |
| 25.12 / Linux 6.12 主源码 | 初始主源码取自 [chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase) 的 25.12 系列，由本项目继续定制、修复与维护 |
| MediaTek 无线与平台适配参考 | 整合 [hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x)、[padavanonly/immortalwrt-mt798x-6.6](https://github.com/padavanonly/immortalwrt-mt798x-6.6) 与 [chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase) 的 MT7986 无线驱动配套与平台适配成果 |
| LuCI 与官方软件源 | [ImmortalWrt LuCI](https://github.com/immortalwrt/luci)、[ImmortalWrt packages](https://github.com/immortalwrt/packages)、[OpenWrt routing](https://github.com/openwrt/routing)、[OpenWrt telephony](https://github.com/openwrt/telephony) 等 |
| Aurora 极光主题 | `luci-theme-aurora`（v1.7.1，25.12 默认管理界面），采用 **Apache-2.0** 开源许可，随固件配套更新并保留原版权与许可声明 |
| Argon 主题参考 | [jerrykuku/luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon) 及 ImmortalWrt 配套版本（原开源版权与许可保留） |
| rtp2httpd | [stackia/rtp2httpd](https://github.com/stackia/rtp2httpd)（局域网组播/单播流媒体 HTTP 转发服务） |
| 配套 U-Boot 引导（FIP） | [hanwckf/bl-mt798x](https://github.com/hanwckf/bl-mt798x)（基于 MediaTek ATF / U-Boot）。发行包 `bootloader/` 内置的 RB06 普通 110m FIP 来自 [20241115 发行版](https://github.com/hanwckf/bl-mt798x/releases/tag/20241115)，用法见 [安装指南](flashing/README.md) |

本固件完整保留了 `hanwckf` 无线组件的版权声明，以及 `padavanonly`、`chasey-dev` 与其他上游贡献者的来源归属与许可文件。

- 当前 25.12 系列的工程改进与详细功能说明见 [AuroraWrt 25.12 系统说明](systems/25.12-6.12.md#fixes)，已修复安全漏洞见 [安全漏洞修复清单](security.md)。

> [!CAUTION]
> **安全警告：所有已停更的旧系统及历史旧版固件均存在较大已知安全漏洞，强烈不建议继续下载或使用。** 请始终安装并保持更新至最新的 **AuroraWrt 25.12** 正式发行版。

---

## 开源许可与分发要求

- **系统主源码**：ImmortalWrt 主源码根目录 `COPYING` 采用 [GPL-2.0-only](https://spdx.org/licenses/GPL-2.0-only.html) 开源协议。
- **Aurora 主题**：`luci-theme-aurora` 采用 [Apache License 2.0](https://spdx.org/licenses/Apache-2.0.html)（`Apache-2.0`）协议。
- **其余组件与厂商固件**：第三方软件包、MediaTek 无线驱动、预编译程序与芯片固件均各自适用其原始许可条款。使用或再次分发本固件及其组件时，请完整保留原有版权声明并遵守对应的许可证要求。
