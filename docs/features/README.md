# 功能使用指南

[返回首页](../../README.md) · [安装、升级与恢复](../flashing/README.md) · [AuroraWrt 25.12](../systems/25.12-6.12.md)

下面按“接入局域网 → 解析域名 → 管理接口地址 → 配置流量平衡 → 接入局域网 IPTV”的顺序，介绍日常常用的网络配置与排错思路。每篇教程都附带原理图、操作步骤和排查表。

| 想做什么或查什么 | 对应章节 |
|---|---|
| 搞清 IP、网关、DHCP 的分工，看懂设备如何拿到网络参数 | [LAN 与地址分配](lan.md#lan-basics) |
| 给 NAS、打印机固定 IP，分清静态租约和 ARP 绑定 | [固定地址的选择与设置](lan.md#fixed-address) |
| 修改路由器局域网网段，平滑迁移并重新进入后台 | [修改 LAN 网段](lan.md#change-subnet) |
| 看懂一次域名查询如何经过本地缓存、规则与上游服务器 | [DNS 工作原理](dns.md#query-flow) |
| 修改 PPPoE / DHCP 上网时的普通上游 DNS，兼顾 IPv6 | [普通 DNS 设置](dns.md#ordinary-dns) |
| 为路由器开启 DoH 加密查询，并决定故障时是否回退 | [25.12 加密 DNS（DoH）](dns.md#doh) |
| 理清第三方接管服务、终端手动 DNS 与浏览器安全 DNS 的优先级 | [与其他解析服务配合](dns.md#other-services) |
| 修改 WAN、LAN、VLAN 或 Wi-Fi 的 MAC，按厂商生成或恢复原厂 | [25.12 MAC 地址管理](mac-address.md) |
| 设置夜间时段按比例调节宽带上下行流量、忙时避让与多站点测速 | [25.12 WAN 流量平衡（FlowBalance）](flowbalance.md) |
| 接入运营商 IPTV 专网、配置单播回看路由与管理本地节目列表 | [25.12 IPTV 组播转发](iptv.md) |

初次上手建议按 **LAN → DNS** 顺序阅读；已经能正常上网时，直接按需求跳到对应主题即可。系统特性与软件包说明见 [AuroraWrt 25.12](../systems/25.12-6.12.md)。
