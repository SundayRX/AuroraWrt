# 安全漏洞修复清单

[返回首页](../README.md) · [AuroraWrt 25.12 / 6.12](systems/25.12-6.12.md) · [功能使用指南](features/README.md) · [安装与升级](flashing/README.md) · [来源与许可](sources-and-licenses.md)

本页汇总 **AuroraWrt 25.12 / Linux 6.12**（面向 **Redmi AX6000 · `RB06` · 标准 `110m` 布局**）已纳入修复的上游与系统安全漏洞，列出每项漏洞的**官方编号（CVE / GHSA）、公开日期、严重度评分、受影响组件、危害影响与修复基线版本**，便于核对当前运行固件的安全水位。

> [!CAUTION]
> **安全警告：所有已停更的旧系统及早期未修复的历史旧版固件均存在较大已知安全漏洞，强烈不建议再下载、回退或继续使用。** 若路由器仍在运行旧系统，请尽快备份关键信息并升级至当前维护的 **AuroraWrt 25.12** 最新正式发行版。

---

<a id="overview"></a>

## 核对方法与编号说明

- **核对固件与软件包版本**：登录路由器进入 **状态 → 概览** 可查看固件修订号（如 `r0-<提交前7位>`）、内核版本与编译时间；进入 **系统 → 软件包** 或查阅发行 ZIP 压缩包内的 `packages.txt`，可逐项核对下表「修复基线」一列对应的软件包实际安装版本。公开发行版 [`AuroraWrt-25.12-Kernel-6.12-db375dd-20261222T140143Z`](https://github.com/SundayRX/AuroraWrt/releases/tag/AuroraWrt-25.12-Kernel-6.12-db375dd-20261222T140143Z)（`2026-12-22`，基于 `Linux 6.12.112` 与 `libc 1.2.5-r5`）已包含除 `musl`（`CVE-2026-107891`）外的第一节至第四节全部修复；自升级至 **`Linux 6.12.122`** 与 **`libc 1.2.5-r6`** 的新版固件起，已进一步完整包含 `musl`（`CVE-2026-107891`）及 `Linux 6.12.113 ~ 6.12.122` 稳定分支累计修复。
- **编号与公开日期口径**：
  - 已分配国际通用漏洞编号的条目同时标注 **`CVE-*`** 与对应的 GitHub 安全公告编号（**`GHSA-*`**）；
  - OpenWrt 官方已发布安全公告、尚在等待 GitHub / NVD 分配 CVE 编号的条目，以官方 **`GHSA-*`** 唯一标识并附直达链接（后续分配 CVE 后将在同一公告页自动关联）；
  - **公开日期**均采用对应官方安全公告（GitHub Security Advisories、OpenWrt、Linux Kernel、OpenSSL、Dropbear、dnsmasq、curl 等上游）的首次公开披露日期（UTC `YYYY-MM-DD`）。
- **默认网络暴露面**：固件出厂防火墙默认阻断来自 WAN 侧的网页管理（`80`）、SSH（`22`）、DNS（`53`）与 UPnP 入站请求；除非用户主动开放公网端口映射或关闭防火墙限制，下述管理面与局域网服务漏洞通常需要攻击者已处于 LAN、访客网或受信任内网网段方可触达。

---

<a id="web-and-rpc"></a>

## 一、网页管理、RPC 与会话安全

涵盖默认启用的 `uhttpd` 网页服务器、`uhttpd-mod-ubus` JSON-RPC 接口、`rpcd` 后台权限服务、`cgi-io` 文件处理组件及 `libubox` 基础通信库。

| 漏洞编号 | 公开日期 | 严重度 | 受影响组件 | 漏洞危害与触发条件 | 修复基线 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`GHSA-788h-w5m4-j5xv`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv) | `2026-12-13` | **严重**<br>(`9.8`) | `uhttpd`<br>`uhttpd-mod-ubus` | LuCI 使用的 `/ubus` JSON-RPC 端点 `list` 方法在响应体积撑满缓冲区时发生未认证堆内存越界写入；可访问网页管理端口的攻击者无需登录即可导致服务崩溃或以 `root` 权限执行任意命令 | `uhttpd`<br>`2026.11.05~93b05e0b-r3` |
| [`GHSA-p2hf-3hpj-hfpc`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-p2hf-3hpj-hfpc) | `2026-12-13` | **高危**<br>(`7.5`) | `uhttpd` | 未认证客户端发送声明携带请求体的请求后立即断开连接，会导致脚本并发槽位无法释放而被永久占用，少量请求即可使 LuCI 及所有 CGI / Lua / ucode 接口拒绝服务；修复断连释放并新增按源地址限制脚本槽位（`max_requests_per_source`） | `uhttpd`<br>`2026.11.05~93b05e0b-r3` |
| [`GHSA-3xm4-mpqv-q3wr`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-3xm4-mpqv-q3wr) | `2026-12-13` | **高危**<br>(`7.5`) | `uhttpd` | 分块传输（`Transfer-Encoding: chunked`）请求体解析未将扫描范围严格限制在当前已缓冲字节内，未认证畸形请求可触发越界访问并导致 `uhttpd` 崩溃 | `uhttpd`<br>`2026.11.05~93b05e0b-r3` |
| [`GHSA-8m22-f4hp-hpp4`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-8m22-f4hp-hpp4) | `2026-12-13` | 低危<br>(`3.7`) | `uhttpd-mod-ubus` | `/ubus` `list` 方法在收到非字符串类型的参数时发生堆缓冲区越界读取 | `uhttpd`<br>`2026.11.05~93b05e0b-r3` |
| [`GHSA-5cgm-8h9x-v28c`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-5cgm-8h9x-v28c) | `2026-12-13` | 低危 | `uhttpd` | 用户额外配置 HTTP Basic Auth 认证保护域时，保护规则此前未作用于 Lua、ucode 与 ubus URL 前缀处理器 | `uhttpd`<br>`2026.11.05~93b05e0b-r3` |
| [`GHSA-q5gr-86pq-vvwr`](https://github.com/openwrt/openwrt/security/advisories/GHSA-q5gr-86pq-vvwr) | `2026-12-13` | **高危**<br>(`7.5`) | `rpcd` | `rpcd` 文件操作检查 ACL 授权路径时可被符号链接绕过，具备受限文件访问权限的登录会话可借软链越权读写受保护系统文件 | `rpcd`<br>`2026.10.04~d99f703e-r1` |
| [`GHSA-r2w2-q7cw-cfp2`](https://github.com/openwrt/openwrt/security/advisories/GHSA-r2w2-q7cw-cfp2) | `2026-12-13` | **高危**<br>(`7.0`) | `rpcd` | 运行时临时状态文件名曾直接使用会话令牌命名，受限登录账号在并发配置修改场景下可借文件名获取并接管更高权限的活跃会话 | `rpcd`<br>`2026.10.04~d99f703e-r1` |
| [`GHSA-wvhq-qmwj-grj2`](https://github.com/openwrt/openwrt/security/advisories/GHSA-wvhq-qmwj-grj2) | `2026-12-13` | 低危<br>(`2.7`) | `cgi-io` | 解码畸形百分号编码的 POST 表单数据时触发释放后重用（Use-After-Free） | `cgi-io`<br>`2026.07.21~31cb3c89-r1` |
| [`GHSA-r59q-rcp6-w5j2`](https://github.com/openwrt/openwrt/security/advisories/GHSA-r59q-rcp6-w5j2) | `2026-12-13` | 低危<br>(`2.3`) | `libubox` | 本机进程传入缺少名称头部的畸形 `blobmsg` 属性时，`blobmsg_format_json()` 发生越界读取（外部 `/ubus` HTTP JSON 请求无法构造此类属性） | `libubox20260213`<br>`2026.11.02~ff13b89e-r1` |
| [`GHSA-2mpg-6wp5-435p`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-2mpg-6wp5-435p) | `2026-08-03` | **高危**<br>(`7.5`) | `uhttpd-mod-ubus` | 未认证 `POST /ubus/call/` 请求利用 `params` 字段类型混淆触发堆越界写入，可致服务崩溃或潜在内存破坏 | `uhttpd`<br>`>= 2026.08.24` |
| [`GHSA-83vv-qrc6-h3hx`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-83vv-qrc6-h3hx) | `2026-08-03` | **高危**<br>(`7.5`) | `uhttpd-mod-ubus` | 对 `/ubus` 发起非 `POST` 请求时每次均泄漏 `url_path` 内存，未认证攻击者可持续耗尽路由器可用内存 | `uhttpd`<br>`>= 2026.08.24` |
| [`GHSA-wvgh-cm54-q6f6`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-wvgh-cm54-q6f6) | `2026-08-03` | 中危<br>(`6.5`) | `uhttpd-mod-ubus` | `/ubus/subscribe/` 路径泄漏客户端引用计数，累积后永久阻塞监听并导致网页管理无响应 | `uhttpd`<br>`>= 2026.08.24` |
| [`GHSA-c2wg-hcff-hqrm`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-c2wg-hcff-hqrm) | `2026-08-03` | 中危<br>(`5.3`) | `uhttpd` | 未消费请求体的 Keep-Alive 连接被直接复用处理下一请求，造成认证前 HTTP 请求走私（`CL.0`） | `uhttpd`<br>`>= 2026.08.24` |
| `CVE-2026-102338`<br>[`GHSA-vhx4-3p5q-m59q`](https://github.com/openwrt/uhttpd/security/advisories/GHSA-vhx4-3p5q-m59q) | `2026-07-21` | **高危**<br>(`7.5`) | `uhttpd` | 未认证请求持续累积超大 HTTP 请求头导致内存耗尽拒绝服务 | `uhttpd`<br>`>= 2026.08.24` |
| `CVE-2026-62947`<br>[`GHSA-jw5r-xhf5-2xcq`](https://github.com/openwrt/openwrt/security/advisories/GHSA-jw5r-xhf5-2xcq) | `2026-06-29` | 中危<br>(`4.9`) | `cgi-io` | `cgi-download` 存在 ACL 权限校验绕过，低权限已登录账号可越权下载任意系统文件 | `cgi-io`<br>`2026.07.21~31cb3c89-r1` |

---

<a id="kernel-and-network"></a>

## 二、Linux 内核、DNS、DHCP 与网络协议栈

涵盖 Linux 6.12 内核网络栈、`dnsmasq-full`（DNS / DHCP 核心服务）、`odhcpd-ipv6only`（DHCPv6 / RA 服务）、`ddns-scripts`（动态域名解析）与 `miniupnpd-nftables`（UPnP 端口映射）。

| 漏洞编号 | 公开日期 | 严重度 | 受影响组件 | 漏洞危害与触发条件 | 修复基线 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| `CVE-2026-98432`<br>[`GHSA-qp6h-4hvh-qqqc`](https://github.com/advisories/GHSA-qp6h-4hvh-qqqc) | `2026-10-15` | **严重**<br>(`9.8`) | Linux Kernel<br>(`net/ipv4`) | IPv4 TCP 协议栈在并发处理带 IP 选项的重传 SYN 报文或请求套接字迁移时，`inet_sock_destruct()` 与 `tcp_v4_reqsk_destructor()` 未等待 RCU 宽限期便立即释放 `inet_opt` / `ireq_opt`，触发并发无锁读取下的释放后重用（Use-After-Free），可导致内核崩溃或内存破坏 | 当前基线 `Linux 6.12.122`<br>首个修复固件 `r0-856aeef`<br>（[`20261215T025452Z`](https://github.com/SundayRX/AuroraWrt/releases/tag/AuroraWrt-25.12-Kernel-6.12-856aeef-20261215T025452Z) 起已在 `6.12.112` 回移 `v6.12.113` 提交 `11a03ce3c4a6`） |
| [`GHSA-69pg-g68q-w734`](https://github.com/openwrt/packages/security/advisories/GHSA-69pg-g68q-w734) | `2026-12-20` | **高危**<br>(`8.1` / `9.0`) | `ddns-scripts` | 当用户额外安装了 `bind-host`、`knot-host` 或 `drill` 时，针对受控域名返回的恶意 DNS TXT 记录未经严格过滤便传入 `eval` 执行，可导致以 `root` 权限执行任意命令；同时补齐 `dynamic_dns_lucihelper.sh` 对 `lookup_host` 与 `dns_server` 的字符集校验 | `ddns-scripts`<br>`2.8.4-r10` |
| [`GHSA-qpq7-cgh5-85q3`](https://github.com/openwrt/odhcpd/security/advisories/GHSA-qpq7-cgh5-85q3) | `2026-12-19` | **高危**<br>(`7.1`) | `odhcpd-ipv6only` | 显式配置了 `dnr`（加密 DNS 发现，RFC 9463）条目时，局域网设备发送包含重复 DNR 选项请求的 DHCPv6 报文可暴露未初始化栈内存或使 `odhcpd` 崩溃（出厂默认未配置 `dnr`） | `odhcpd-ipv6only`<br>`2026.12.14~f2d9ebda-r2` |
| [`GHSA-87q4-p8hw-cwp8`](https://github.com/openwrt/odhcpd/security/advisories/GHSA-87q4-p8hw-cwp8) | `2026-12-19` | 低危<br>(`3.1`) | `odhcpd-ipv6only` | DHCPv6 报文的 `IA_PD` 选项内包含 `IA_ADDR` 子选项时发生 1 字节越界读取 | `odhcpd-ipv6only`<br>`2026.12.14~f2d9ebda-r2` |
| `CVE-2026-86014`<br>[`GHSA-hppr-qh32-9fpr`](https://github.com/openwrt/odhcpd/security/advisories/GHSA-hppr-qh32-9fpr) | `2026-12-13` | 中危<br>(`4.3`) | `odhcpd-ipv6only` | DHCPv4-over-DHCPv6 报文解析存在越界读取，可能将进程内残留内存数据回传给请求端 | `odhcpd-ipv6only`<br>`2026.12.14~f2d9ebda-r2` |
| `CVE-2026-86013`<br>[`GHSA-qvg7-9jf5-wgjc`](https://github.com/openwrt/odhcpd/security/advisories/GHSA-qvg7-9jf5-wgjc) | `2026-12-13` | 低危<br>(`3.7`) | `odhcpd-ipv6only` | 启用 NDP 中继时未按 RFC 4861 拒绝跳数限制（Hop Limit）非 `255` 的邻居请求报文，可能接受非在链伪造请求 | `odhcpd-ipv6only`<br>`2026.12.14~f2d9ebda-r2` |
| `CVE-2026-149676`<br>[`GHSA-qq3w-46x5-pq7j`](https://github.com/advisories/GHSA-qq3w-46x5-pq7j) | `2026-12-10` | **严重**<br>(`8.1` / `9.2`) | `dnsmasq-full` | TCP 查询子进程通过管道向主进程回传缓存或 DNSSEC 状态时，若被超时 `SIGALRM` 信号异步打断，会造成两条管道消息字节交错，导致主进程崩溃、缓存污染或内存越界覆写 | `dnsmasq-full`<br>`2.93-r6` |
| `CVE-2026-133730`<br>[`GHSA-3mpp-mm4m-mjv7`](https://github.com/advisories/GHSA-3mpp-mm4m-mjv7) | `2026-11-20` | 中危<br>(`5.9`) | `dnsmasq-full` | DHCPv6/DHCPv4 中继转发与大路由通告发送路径存在释放后重用（Use-After-Free）与堆越界写隐患，同时拦截嵌套封装异常的 DHCPv6 中继报文 | `dnsmasq-full`<br>`2.93-r6` |
| `CVE-2026-93008`<br>[`GHSA-wpph-r7r5-526c`](https://github.com/advisories/GHSA-wpph-r7r5-526c) | `2026-10-29` | 中危<br>(`6.8`) | `dnsmasq-full` | 按域名分流转发 DNS 的场景下，跟随应答中的 `CNAME` 目标记录时未核验该上游服务器是否对目标域拥有转发权限即直接写入缓存，可被不可信分流上游用于跨区 DNS 缓存投毒 | `dnsmasq-full`<br>`2.93-r6` |
| `CVE-2026-93007`<br>[`GHSA-2frf-fr59-fcjq`](https://github.com/advisories/GHSA-2frf-fr59-fcjq) | `2026-10-29` | 中危<br>(`5.3`) | `dnsmasq-full` | 建立大量空闲 TCP 连接即可占满 DNS over TCP 子进程上限，阻塞正常客户端 TCP 解析；同批合入上游随机 UDP 查询套接字 `connect()` 加固以抵御 SAD DNS 侧信道缓存投毒攻击 | `dnsmasq-full`<br>`2.93-r6` |
| `CVE-2026-93006`<br>[`GHSA-fp59-6rfj-9jgw`](https://github.com/advisories/GHSA-fp59-6rfj-9jgw) | `2026-10-29` | 中危<br>(`6.8`) | `dnsmasq-full` | TFTP 服务缓存命中逻辑错误与文件名路径检查不足，可能返回错误文件内容或发生目录越界（TFTP 出厂默认关闭） | `dnsmasq-full`<br>`2.93-r6` |
| `CVE-2026-93011`<br>[`GHSA-2jq5-wc7q-j2fc`](https://github.com/advisories/GHSA-2jq5-wc7q-j2fc)<br>`CVE-2026-4891`<br>[`GHSA-2qp9-xr4x-2cr9`](https://github.com/advisories/GHSA-2qp9-xr4x-2cr9) | `2026-10-29`<br>`2026-05-11` | 中危<br>(`5.3`) | `dnsmasq-full` | DNSSEC 验证路径（`prove_non_existence`、NSEC3、SOA 数值长度及 `blockdata` 缓冲边界）存在堆越界读写与否定应答验证绕过问题（仅在用户手动开启 DNSSEC 时涉及） | `dnsmasq-full`<br>`2.93-r6` |
| `CVE-2026-93009`<br>[`GHSA-6qrc-rpqw-59wp`](https://github.com/advisories/GHSA-6qrc-rpqw-59wp) | `2026-10-29` | 中危<br>(`4.3`) | `dnsmasq-full` | DHCPv6 客户端 FQDN 与主机名选项解析存在 1 字节堆越界读取，同时过滤传给 DHCP 热插拔脚本的非法字符 | `dnsmasq-full`<br>`2.93-r6` |
| [`GHSA-hfpc-hw28-69pj`](https://github.com/openwrt/packages/security/advisories/GHSA-hfpc-hw28-69pj) | `2026-10-03` | **高危**<br>(`8.8`) | `luci-app-ddns` | 动态 DNS 读取 ACL 曾不当暴露辅助脚本执行能力，受限登录账号可借此以 `root` 权限执行命令 | `luci-app-ddns`<br>`26.322.27569~476b525` |
| `CVE-2026-5720`<br>[`GHSA-q4xv-xmjx-4h94`](https://github.com/advisories/GHSA-q4xv-xmjx-4h94) | `2026-04-18` | **高危**<br>(`9.1`) | `miniupnpd-nftables` | 解析超短或畸形 UPnP `SOAPAction` 请求头时发生长度整数下溢与越界内存读取，导致 UPnP 守护进程崩溃（UPnP 出厂默认关闭） | `miniupnpd-nftables`<br>`2.3.9-r2` |

---

<a id="system-and-wireless"></a>

## 三、系统守护进程、SSH、无线扫描与基础工具

涵盖 `procd` 进程与热插拔守护进程、`dropbear` SSH/SCP 服务、`iwinfo` 无线扫描信息库与 `busybox` 核心命令行及 WAN DHCPv4 客户端。

| 漏洞编号 | 公开日期 | 严重度 | 受影响组件 | 漏洞危害与触发条件 | 修复基线 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`GHSA-prm4-4v9v-r56r`](https://github.com/openwrt/openwrt/security/advisories/GHSA-prm4-4v9v-r56r) | `2026-12-19` | **高危**<br>(`7.0`) | `procd` | `hotplug_call()` 此前允许 ubus 调用方将任意环境变量直接注入以 `root` 身份运行的热插拔脚本；已被攻破的低权限进程（如以 `ntp` 账号运行的校时服务或 `dnsmasq`）可借此沙箱逃逸并提权为 `root` | `procd`<br>`2026.03.13~58eb263d-r2` |
| [`GHSA-mj72-jhc6-x82j`](https://github.com/openwrt/openwrt/security/advisories/GHSA-mj72-jhc6-x82j) | `2026-12-19` | 中危<br>(`6.7`) | `procd` | 未严格校验内核 netlink uevent 报文发送者身份与 `DEVNAME` 路径边界，持有 `CAP_NET_ADMIN` 的受限非 `root` 进程可伪造热插拔事件以 `root` 权限执行代码（补完 `CVE-2026-30874`） | `procd`<br>`2026.03.13~58eb263d-r2` |
| [`GHSA-43f3-wqwg-9588`](https://github.com/openwrt/openwrt/security/advisories/GHSA-43f3-wqwg-9588) | `2026-12-19` | 中危<br>(`5.7`) | `iwinfo`<br>(`libiwinfo`) | 周边 Wi-Fi 扫描返回 324 个及以上无线网络（如打开信道分析或无线扫描页）时导致 `rpcd` 栈缓冲区溢出，同时修复无线信息元素（IE / HE / EHT）解析的越界读取 | `libiwinfo20230701`<br>`2026.05.26~66bdd1a0-r5` |
| `CVE-2026-146431`<br>[`GHSA-9q88-gf34-vpp5`](https://github.com/advisories/GHSA-9q88-gf34-vpp5) | `2026-12-09` | **高危**<br>(`8.7`) | `dropbear` | ECDSA 签名实现存在时序侧信道差异，网络攻击者可通过统计多次签名耗时推导出主机或用户的 ECDSA 私钥；同步恢复 `/etc/dropbear/authorized_keys` 组/全局可写权限拒绝校验，并在指定监听接口暂未取得地址时禁止退回全接口监听 | `dropbear`<br>`2026.95-r3` |
| `CVE-2026-88833`<br>[`GHSA-hg7w-cw6w-99w3`](https://github.com/advisories/GHSA-hg7w-cw6w-99w3) | `2026-10-13` | 中危<br>(`6.5`) | `busybox`<br>(`udhcpc`) | WAN 口默认 DHCPv4 客户端 `udhcpc` 解析畸形原始 DHCP 数据包（及选项 119 域名搜索列表）时越界访问内存，同一二层网络攻击者可使其崩溃中断 WAN 地址续租 | `busybox`<br>`1.37.0-r8` |
| `CVE-2026-108119`<br>[`GHSA-v87q-pcjw-34hc`](https://github.com/advisories/GHSA-v87q-pcjw-34hc)<br>`CVE-2026-26157`<br>`CVE-2026-26158`<br>`CVE-2023-39810` | `2026-10-09`<br>`2026-02-11`<br>`2023-08-28` | **高危**<br>(`7.8` ~ `6.3`) | `busybox`<br>(`tar` / `cpio` / `nslookup` / `awk`) | 解压含特制延迟软链接或硬链接的恶意归档包时可穿越目标目录改写外部文件；同批修复 `nslookup`（过短 TXT/SOA 记录）与 `awk` 1 字节堆越界读取 | `busybox`<br>`1.37.0-r8` |
| `CVE-2025-46394`<br>[`GHSA-wp4q-9jq4-gv74`](https://github.com/advisories/GHSA-wp4q-9jq4-gv74) | `2025-04-23` | 低危<br>(`3.2`) | `busybox`<br>(`tar`) | `tar -t` 查看归档列表时原样输出控制字符，恶意归档可借终端转义序列隐藏真实文件名 | `busybox`<br>`1.37.0-r8` |
| `CVE-2026-35385` | `2026-04-02` | 中危 | `dropbear`<br>(`scp`) | 传统 `scp` 客户端下载文件时未充分剥离远端发送的特殊权限位（如 `setuid` / `setgid`） | `dropbear`<br>`2026.95-r3` |

---

<a id="crypto-and-libs"></a>

## 四、TLS 密码学、证书信任库与运行库

涵盖系统默认 TLS 密码库 `OpenSSL 3.5`、C 标准运行库 `musl`（`libc`）、HTTPS 下载传输库 `ustream-ssl`、`curl`、根证书信任库 `ca-bundle`、Go 服务运行时及 `libpcap`。

| 漏洞编号 | 公开日期 | 严重度 | 受影响组件 | 漏洞危害与触发条件 | 修复基线 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| [`GHSA-w2jm-pvcf-5gwp`](https://github.com/openwrt/openwrt/security/advisories/GHSA-w2jm-pvcf-5gwp) | `2026-12-19` | 中危<br>(`5.9`) | `ustream-ssl`<br>(`libustream-openssl`) | `uclient-fetch`（系统内置 `wget`）发起 HTTPS 请求遇到服务端证书与目标域名不匹配时，此前仍在断开连接前向对端发出了 HTTP 请求路径、查询参数、认证凭据及 POST 内容，可被持有其他合法证书的网络中间人读取 | `libustream-openssl20201210`<br>`2026.03.01~99f1c0db-r2` |
| [`CVE-2026-124709`](https://github.com/advisories/GHSA-v2xh-2vwr-xq7g)<br>`CVE-2026-120666` · `CVE-2026-121482`<br>`CVE-2026-107493` · `CVE-2026-107494`<br>`CVE-2026-107496` · `CVE-2026-95691`<br>`CVE-2026-95692` · [`CVE-2026-84785`](https://github.com/advisories/GHSA-p7pj-vwgw-498c)<br>`CVE-2026-84786` · [`CVE-2026-88822`](https://github.com/advisories/GHSA-m2vh-6qf5-47p9)<br>`CVE-2026-88823` · [`CVE-2026-35190`](https://github.com/advisories/GHSA-r3mj-hq6x-h82q) | `2026-11-10`<br>~<br>`2026-12-01` | **高危**<br>(`7.5` ~ 低危) | `openssl`<br>(`libopenssl3`) | 修复 QUIC 拒绝流与重叠 `CRYPTO` 帧释放后重用及乱序分片内存耗尽、AES-SIV 延迟附加认证数据（AAD）静默跳过完整性校验、`PEM_X509_INFO_read_bio_ex()` 解析失败悬挂指针、DANE 客户端空指针崩溃及 Suite B 证书标志校验等 13 项安全问题 | `libopenssl3`<br>`3.5.10-r1` |
| `ca-certificates 20261130`<br>（`emSign ECC Root CA - G3`） | `2026-11-30` | 中危 | `ca-bundle` | 停止信任曾签发弱私钥中级 CA 证书的 `emSign ECC Root CA - G3` 根证书，并同步更新系统 HTTPS 根证书信任库 | `ca-bundle`<br>`20261130-r1` |
| `CVE-2026-107891`<br>[`GHSA-mr8f-pr8h-27pc`](https://github.com/advisories/GHSA-mr8f-pr8h-27pc) | `2026-11-05` | **高危** | `musl`<br>(`libc`) | `regcomp()` 编译超长或深层重复计数的不受信任正则表达式时发生有符号整数溢出，可能导致缓冲区分配长度计算错误与堆内存越界写；同步官方溢出检查与模式长度上限补丁 | `libc`<br>`1.2.5-r6`<br>（随 `Linux 6.12.122` 批次起集成；`db375dd` 及更早版本为 `1.2.5-r5`） |
| `CVE-2026-111943`<br>(`GO-2026-6809`) | `2026-10-20` | 中危 | `golang`<br>（内置 Go 服务运行时） | Go 标准库 `crypto/x509` 证书链校验新增弱私钥中级 CA 证书拦截列表，防止基于受影响中级证书伪造 TLS 信任链 | 编译期内置 `Go 1.26.10`<br>（`AuroraWrt 25.12` 首发正式版起） |
| `CVE-2026-92392`<br>[`GHSA-7jvw-75gf-2h34`](https://github.com/advisories/GHSA-7jvw-75gf-2h34) | `2026-10-14` | **高危**<br>(`8.1`) | `curl`<br>`libcurl4` | 执行 HTTP/2 上传时收到服务端返回的 `RST_STREAM` 重置帧后连接状态处置不当，可触发异常内存访问并导致客户端崩溃 | `curl`<br>`8.23.0-r1` |
| [`CVE-2026-0799`](https://github.com/advisories/GHSA-w3r6-8g24-54m5)<br>`CVE-2026-6244` · `CVE-2026-6554`<br>`CVE-2026-18238` · `CVE-2026-18313`<br>`CVE-2026-31911` · `CVE-2026-31912` | `2026-09-05` | **高危**<br>(`8.7` ~ `5.5`) | `libpcap1`<br>（分组过滤与解析库） | BPF 过滤器解释器缺少暂存内存寄存器下标边界检查（可致进程地址空间越界读写）、立即数除零崩溃、非法指令码触发 `abort()` 及循环死锁缺陷 | `libpcap1`<br>`1.10.7-r1` |

---

<a id="not-applicable"></a>

## 五、上游公告涉及但本固件未预装或不涉及的项目

对照 OpenWrt 25.12 系列同期安全公告，以下项目经核对最终镜像软件包清单（`packages.txt`）与硬件架构后确认不在本固件默认影响范围内：

| 上游组件 | 关联公告 / 编号 | 不受影响依据与边界说明 |
| :--- | :--- | :--- |
| `hostapd` / `wpa_supplicant` / `wpad` | `w1.fi 2026-2` ~ `2026-5`、跨射频关联断开等 | Redmi AX6000 在本系列采用联发科独立 `mt_wifi 7.6.7.3` 无线驱动栈，固件未编译安装 `hostapd` 或 `wpad` |
| `Mbed TLS` (`libmbedtls`) | `CVE-2026-50582` 等 20 项 CVE | 本系列全系统统一使用 `OpenSSL 3.5`（`libopenssl3`）提供 TLS 能力，未安装 `libmbedtls` |
| `zlib`（32 位 ARM NEON 旧汇编） | `CVE-2022-37434` | 该问题仅影响启用了旧版 32 位 ARM NEON 优化解压路径的 32 位目标；Redmi AX6000 为 64 位 `aarch64` 架构，未使用该代码路径 |
| `kmod-nat46` 与异构芯片驱动 | `GHSA-hrc2-34cc-g8m5`、`CVE-2025-68187`、`CVE-2026-68330`、`CVE-2026-68356` | 固件未预装 `map` / `464xlat` / `kmod-nat46`；后三项 CVE 属于 Airoha 平台以太网/MDIO 驱动，MT7986 平台不编译相关驱动 |
| 可选软件包与第三方 LuCI 应用 | `GHSA-3367-p84m-h68p`（`usteer`）、`GHSA-m288-p5wf-f8fq`（`pbr`）、`GHSA-fr65-rh45-fmwp`（`udpspeeder`）、`CVE-2026-46433`（`lldpd`）、`CVE-2026-63379+`（`libevent2`）、`GHSA-66wf-c49f-5whc`（`luci-app-travelmate`）、`GHSA-p5pg-wcpc-qg27`（`luci-app-unbound`）、`GHSA-4h7q-j9hv-2536`（`luci-app-uhttpd`） | 出厂镜像均未预装上述可选包；若用户自行通过软件源额外安装第三方可选包，请及时同步对应软件源的新版本 |

---

<a id="planned-updates"></a>

## 六、已知待同步与评估中的项目

截至当前维护基线（`Linux 6.12.122` / `libc 1.2.5-r6`），本页登记核对的 OpenWrt 25.12 系列公开安全公告条目均已完成同步修复，当前暂无已确认受影响且挂起待同步的公开漏洞条目。后续上游新披露或需跨工具链、内核及第三方预编译组件进一步核实的项目将在此分节公示。

---

<a id="reporting"></a>

## 七、私密安全漏洞报告

如在 **AuroraWrt** 固件或内置组件中发现潜在安全隐患，请通过本仓库已启用的 GitHub 官方私密通道提交，**切勿在公开 Issue 中直接贴出未修复的利用细节或含个人敏感配置的数据**：

- **提交入口**：[Report a vulnerability（GitHub 私密安全报告）](https://github.com/SundayRX/AuroraWrt/security/advisories/new)
- **建议附带信息**：固件完整 Release Tag 或编译时间戳、受影响组件及版本号、触发前置条件（如是否需要局域网接入或特定登录权限）以及最小可复现步骤。

---

<p align="center">
  <img src="assets/aurora.svg" width="20" height="20" align="absmiddle" alt="" />&nbsp;&nbsp;<strong>AuroraWrt · Illuminating The Network</strong><br />
  <sub>Copyright &copy; 2026 <a href="https://github.com/SundayRX">SundayRX</a> &nbsp;·&nbsp; <a href="../README.md">返回首页</a></sub>
</p>
