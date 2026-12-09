# 25.12 局域网 IPTV 组播转发与单播路由

[功能指南](README.md) · [25.12 系统说明](../systems/25.12-6.12.md) · [MAC 地址设置](mac-address.md)

把光猫 IPTV 专线接入 Redmi AX6000 后，路由器可通过预装的 **rtp2httpd** 将局域网侧授权接收的组播/单播视频流转为 HTTP 流，供家庭局域网内的电视、手机和电脑播放器统一访问。

> 说明：本功能用于在家庭局域网内转发用户本人已合法开通的运营商 IPTV 业务；固件本身不内置或提供任何节目源，请勿将转发端口开放到公网。

本教程面向预装 `rtp2httpd` 的 **AuroraWrt 25.12** 固件（可先打开 **服务 → rtp2httpd → Web 设置** 确认界面包含“播放列表来源”和“启用原生 TXT 自动转换为 M3U”；预装清单见发行包内的 `packages.txt`）。

```text
光猫上网口 ── AX6000 WAN  ── 日常上网
光猫 IPTV 口 ── AX6000 LAN4 ── IPTV 专网（DHCP / 独立路由表 100）
                                  │
                             rtp2httpd
                                  │ HTTP 播放流 & 统一 M3U 列表
                        LAN / 家庭 Wi-Fi
                           ├─ 电视播放器
                           ├─ 手机播放器
                           └─ 电脑 / 网页播放器
```

按需阅读：[接线前准备](#prepare) · [配置独立 LAN4 与 IPTV 接口](#network) · [VLAN 接入](#vlan) · [IPTV 防火墙区域](#firewall) · [启用 rtp2httpd](#service) · [管理节目列表](#playlist) · [客户端接入](#clients) · [高阶参数与回看/时移](#advanced) · [单播回看独立路由表 100](#unicast-routing) · [故障排查](#troubleshooting)

<a id="prepare"></a>

## 接线前准备

调整路由器配置前，先将运营商提供的原终端直接接回光猫 IPTV 口，确认直播通道本身正常。如果原终端也无法播放，请先排查光猫业务与端口绑定。

**特别提醒：部分光猫将上网业务改为桥接模式后，可能同时清除了原有 IPTV 口的 VLAN 绑定。** 如果双线直连仍无法获取地址，登录光猫管理界面确认 IPTV 业务对应的 VLAN 已同时绑定到 **光猫 IPTV 网口与光口（PON 上行口）**，保存并用原终端验证通过后再接入路由器。

AX6000 这边应该把接口绑在 `lan4` 还是 `lan4.<VLAN ID>`，取决于**网线上实际到达路由器的帧是否带有 VLAN 标签**：

| 光猫 IPTV 口实际输出 | AX6000 绑定设备 |
|---|---|
| 不带标签（专网直连即可播放的独立网口多为该方式） | `lan4` |
| 明确以 Tagged 方式输出某个 VLAN | `lan4.<实际 VLAN ID>` |
| 上网与 IPTV 单线复用、各自带不同标签 | 在同一个物理口建两个 VLAN 子设备，分给 WAN 和 IPTV |

光猫后台里该业务名称有时为 `IPTV`，也可能显示为 `OTHER` 或其他自定义名称，请以实际承载 IPTV 业务的绑定项为准。

<a id="network"></a>

## 配置独立 LAN4 与 IPTV 接口

> [!TIP]
> 后台已内置 **网络 → 路由器配置向导**（亦可从页面右上角快捷入口直达），支持按单线复用、双线分口或路由模式一键完成局部网络配置、MAC 设置及独立路由表 `100` 隔离，桥接模式下还可一键打通光猫后台与本地 NTP 校时，并提供一键恢复原配置；如需手工逐步配置，请参照下文步骤。

向导托管的 **本机代理** 模式还提供 **每日定时刷新 DHCP**，默认关闭，默认时间为路由器当地时间 `03:50`。启用后每天额外请求一次 IPTV 专网续租，可选择空闲时刻或节目单同步前的时间；无需启用节目单同步功能。单独修改该时间不会重新应用网络拓扑。首次开启会启用系统计划任务服务，已有任务也将按计划运行；关闭只移除此任务。接口手动停止或配置待恢复时会跳过，续租期间不重启接口和播放服务；是否获得新租约取决于运营商 DHCP 响应。

配置期间请使用 **Wi-Fi** 或连接 **`lan2` / `lan3`** 口登录后台，避免接入即将拆分的 `lan4`。

1. **把 `lan4` 移出家庭网桥**：打开 **网络 → 接口 → 设备**，找到 `br-lan` 点 **配置…**，在 **网桥端口** 里取消勾选 `lan4`（保留 `lan2`、`lan3`），点击 **暂存更改**。
2. **按需配置接口 MAC**：若运营商线路要求使用原终端设备 MAC，可在 **设备** 页找到 `lan4` 点 **配置…**，填入对应 MAC 地址并点 **暂存更改**（详细操作见 [MAC 地址设置](mac-address.md)）。注意：同一二层链路上不要让两台使用相同 MAC 的设备同时接入光猫 IPTV 口，以免产生地址冲突。
3. **新建 `iptv` 接口**：切回 **接口** 标签页，点 **添加新接口**，名称填 `iptv`，协议选 **DHCP 客户端**，设备选 `lan4`（带标签接入见[下一节](#vlan)）。
4. **填写附加 DHCP 参数（按需）**：若运营商接入需要附带主机名或标准 DHCP 客户端标识，可在 `iptv` 接口常规设置与 **高级设置** 中按运营商提供的接入参数填写；无需附加项时保持默认留空即可。
5. **隔离默认路由与 DNS（纯组播场景）**：在 `iptv` 接口的 **高级设置** 中，取消勾选 **使用该接口的网关作为默认网关** 和 **自动获取 DNS 服务器**，避免抢走家里宽带的默认出口。（如果后面还要跑 FCC 快速切台或 RTSP 回看/时移，请接着看[独立路由表 `100` 配置](#unicast-routing)。）
6. 按下一节配置完 `iptv` 防火墙后统一 **保存并应用**（改过 MAC 需点 **保存并重启**），再把光猫 IPTV 口网线插进 AX6000 的 `lan4`。

供核对的 `/etc/config/network` 核心片段（修改手写文件时保留好原有 WAN、LAN 和无线配置）：

```uci
config device
    option name 'br-lan'
    option type 'bridge'
    list ports 'lan2'
    list ports 'lan3'

config interface 'iptv'
    option proto 'dhcp'
    option device 'lan4'
    option defaultroute '0'
    option peerdns '0'
```

> 仅调大 `metric` 并不能替代关闭 `defaultroute` 或做策略路由表隔离，纯组播场景请保持 `defaultroute '0'`，需要单播回看则按[路由表 `100` 方案](#unicast-routing)配置。

<a id="vlan"></a>

### 需要 VLAN 标签时

确认光猫从网线发出的 IPTV 带有 VLAN 标签（比如 VLAN 99）时：

1. 打开 **网络 → 接口 → 设备 → 添加设备配置**，设备类型选 **VLAN（802.1q）**。
2. 基础设备选 `lan4`，VLAN ID 填 `99`，点 **暂存更改** 生成 `lan4.99`。
3. 把 `iptv` 接口绑定的设备改为 `lan4.99`；若该端口需配置特定 MAC，改在 `lan4.99` 这个实际收发 DHCP 的设备上，同时 `rtp2httpd` 的上游组播接口也选 `lan4.99`。

`99` 仅作示例，实际填光猫输出的 VLAN ID。如果是光猫单口复用上网和 IPTV：两者都带标签时，在物理口（如 `wan`）上建两个 802.1Q VLAN 设备分别给 WAN 和 IPTV；如果上网不带标签、只有 IPTV 带标签，WAN 留用原物理口，只为 IPTV 新增对应的 VLAN 设备即可。

<a id="firewall"></a>

## 建立 IPTV 防火墙区域

`rtp2httpd` 在路由器本机接收运营商组播再转成 HTTP 给内网看，因此建议给 `iptv` 建一个只放行必要协议、默认拒绝其他入站的独立防火墙区域。**使用本教程的独立接口方案时，需要建立该区域并放行以下三条 IPv4 规则**，缺一条都会导致 DHCP 续租失败或收不到组播流。

打开 **网络 → 防火墙**，在底部 **区域** 新增 `iptv`：

- 涵盖网络：勾选 `iptv`。
- 入站数据：**拒绝**；出站数据：**接受**；转发：**拒绝**。
- IP 动态伪装（MASQUERADE）保持关闭；不要添加 `iptv ↔ lan` 的区域转发。

接着切到 **通信规则**，添加 3 条 **IPv4** 入站放行规则（源区域都是 `iptv`，目标区域都是 **设备（输入）**）：

| 规则名称 | 协议 | 目的地址 / 端口 |
|---|---|---|
| `Allow-DHCP-IPTV` | UDP | 目的端口 `68` |
| `Allow-IGMP-IPTV` | IGMP | 不限 |
| `Allow-Multicast-UDP-IPTV` | UDP | 目的地址 `224.0.0.0/4` |

对应的 `/etc/config/firewall` 示例：

```uci
config zone
    option name 'iptv'
    list network 'iptv'
    option input 'REJECT'
    option output 'ACCEPT'
    option forward 'REJECT'

config rule
    option name 'Allow-DHCP-IPTV'
    option src 'iptv'
    option proto 'udp'
    option dest_port '68'
    option family 'ipv4'
    option target 'ACCEPT'

config rule
    option name 'Allow-IGMP-IPTV'
    option src 'iptv'
    option proto 'igmp'
    option family 'ipv4'
    option target 'ACCEPT'

config rule
    option name 'Allow-Multicast-UDP-IPTV'
    option src 'iptv'
    option proto 'udp'
    option dest_ip '224.0.0.0/4'
    option family 'ipv4'
    option target 'ACCEPT'
```

> 以上三条覆盖组播直播与 DHCP 获取。若需启用单播 FCC 快速换台或 RTSP UDP 回看，**网络 → 路由器配置向导**在「策略路由表 `100`」模式下已自动补齐第 4 条 `Allow-Unicast-UDP-IPTV`（放行源 `iptv` 的 IPv4 UDP 目的端口 `10000:65535` 入站，覆盖 `rtp2httpd` 默认全部协议本地接收端口）；手工配置见[独立路由表 `100` 章节](#unicast-routing)。

保存并应用后，先去 **网络 → 接口** 确认 `iptv` 已经拿到 IPv4 地址、家里日常上网也正常，再继续配置 `rtp2httpd`。

<a id="service"></a>

## 启用 rtp2httpd

固件已内置 `rtp2httpd` 及完整中文界面，出厂默认关闭。

1. 打开 **服务 → rtp2httpd → 高级设置**，把 **上游组播接口** 设为 IPTV 实际绑定的设备（例如 `lan4` 或 `lan4.99`）。
2. 打开 **常规设置**，通用的 **上游接口** 留空即可（只靠上游组播接口指定组播网卡；若后续走独立路由表 `100` 跑单播 FCC/RTSP，再按需指定对应接口）。
3. 核对 **绑定地址**：默认是 `0.0.0.0:9688` 和 `[::]:9688`（监听本机所有地址）。如果只给内网 IPv4 设备用，也可以只填路由器 LAN 地址 `192.168.31.1:9688`。
4. 勾选 **启用**，**保存并应用**。

默认防火墙禁止从 WAN 和 IPTV 侧访问路由器本机的 `9688` 端口，**请勿为 `9688` 端口配置公网端口转发或 WAN 入站放行**。

保留配置升级会继承旧端口。如果以前在老固件用惯了 `udpxy` 的 `4022` 端口，可以把绑定端口改成 `4022` 或把播放器列表里的端口批量换成 `9688`；如果自己额外装过 `udpxy`，记得先停掉以免端口冲突。

<a id="playlist"></a>

## 管理节目列表

打开 **服务 → rtp2httpd → Web 设置**。家庭内网直连使用时，主机名、HTTP 认证令牌和 CORS 保持默认即可，“接受 X-Forwarded-For 头”保持关闭。

### 来源一：网页在线编辑（手动粘贴 TXT 或 M3U）

如果你已有整理好的本地 TXT 或标准 M3U 节目单：

1. **准备列表内容**：将来自本地整理的合规频道表正文准备好。
2. **播放列表来源** 选 **网页在线编辑**，把正文贴进 **在线播放列表内容**。
3. 如果是 `#genre#` 格式的纯 TXT，勾选 **启用原生 TXT 自动转换为 M3U**；如果贴的本身就是标准 `#EXTM3U` 列表，**不要勾选**转换开关。
4. 开启 TXT 转换后，按下面两项调整：
   - **组播协议重写模式**：默认 **强制使用 udp://（UDP 流推荐）**，也可按需选 `rtp://` 或保持原协议。播放时若遇画面抽搐或花屏，优先切换成 **强制使用 udp://（UDP 流推荐）** 保存对照测试。
   - **EPG 节目单地址** 和 **台标地址模板**：可填入自定义 EPG XML 或台标模板地址；加载慢或不需要时可直接留空。
5. **保存并应用**。

原生 TXT 示例：

```text
综合频道,#genre#
频道一,rtp://239.1.1.1:1234
频道一,rtp://239.1.1.2:1234
```

转换后服务读取的标准 M3U 效果（清空了 EPG/台标、重写为 `udp://`）：

```m3u
#EXTM3U
#EXTINF:-1 tvg-name="频道一" group-title="综合频道",频道一
udp://239.1.1.1:1234
#EXTINF:-1 tvg-name="频道一" group-title="综合频道",频道一(备2)
udp://239.1.1.2:1234
```

TXT 里的分组会自动变成 `group-title`；同名多路源自动加 `(备2)`、`(备3)`，但 `tvg-name` 仍保留原名以便匹配节目单和台标。文件会自动处理 Windows 换行与 UTF-8 BOM。网页编辑提交的原文保存在 `/etc/luci-uploads/`，同系保留配置升级会自动带走。

### 来源二：外部 URL 或本地文件

将 **播放列表来源** 切为 **外部 URL 或文件**，在 **外部 M3U 播放列表 URL** 中填入路径或网址：

| 常见场景 | 填写示例 |
|---|---|
| 本地手工上传的列表文件 | `file:///etc/luci-uploads/iptv.m3u` 或 `file:///etc/luci-uploads/iptv.txt` |
| 局域网或自建合规列表地址 | `http://…` 或 `https://…` |

本地文件建议放进 `/etc/luci-uploads/`（若目录不存在先 `mkdir -p /etc/luci-uploads`，注意 `file:///` 是三个斜杠）；不要放 `/tmp`（重启清空）或 `/www`（默认升级不保留）。如果读的是纯 TXT 链接，再把 TXT 转换开关打开；若填入本身已是标准 `#EXTM3U` 列表，则保持关闭以免重复转换。列表默认每 `7200` 秒定时更新（填 `0` 关闭定时拉取）。修改本地上传文件后，重启一次 `rtp2httpd` 即可重新加载；转换结果驻留内存，读取失败时会保留本次运行上一次成功的列表并在系统日志报错。

<a id="clients"></a>

## 电视、手机与电脑使用同一播放列表

以下网址均以默认 LAN IP `192.168.31.1`、端口 `9688` 为例（改过地址请自行替换）：

| 用途 | 统一地址 |
|---|---|
| 电视 / 手机播放器导入 M3U 播放列表 | `http://192.168.31.1:9688/playlist.m3u` |
| 电脑浏览器直接打开网页播放器 | `http://192.168.31.1:9688/player` |
| 查看实时状态与连接数 | `http://192.168.31.1:9688/status` |
| 单频道快速直连测试 | `http://192.168.31.1:9688/udp/239.1.1.1:1234` |

排错习惯：先用浏览器或 curl 确认 `:9688/playlist.m3u` 能顺利下载，再单测一个已知组播地址，最后在 `:9688/status` 观察客户端与码率。不同浏览器的硬解/音轨支持有限，网页打不开时换电视或电脑播放器交叉验证更便于定位。

Android TV 可选用 [mytv-android](https://github.com/mytv-android/mytv-android) 等常见开源播放器；Apple 生态（iOS / tvOS / macOS）可用 APTV 等支持 M3U 播放的客户端。

### mytv-android 配置要点

- 到 [Releases](https://github.com/mytv-android/mytv-android/releases) 下载适配电视系统 ABI 的安装包（拿不准选 `all`；32 位老电视系统即使芯片是 64 位也需选 `armeabi-v7a`）。下载常规标准安装包即可。
- 添加列表：可在电视端直接填 `http://192.168.31.1:9688/playlist.m3u`，或打开电视的 **推送** 页面，用同局域网手机/电脑访问屏幕上显示的推送页（常见端口 `10591`，仅作电视端管理用，列表地址仍填路由器的 `9688`）直接推入链接。
- 播放设置：先试默认的 Media3 内核，个别频道花屏或无声再切 IJK / VLC（需按提示下载组件）。如果只想看本地 IPTV 节目，可在设置里把 **网页源线路** 设为 **不添加**（旧版叫 **自动添加网页源 → 禁用**），清一次源缓存并完全重启 App。操作参考[官方上手文档](https://mytv-android.github.io/mytv-doc/getting-started)。

### APTV 配置要点

打开 **配置 → ＋ → 添加配置**，填入路由器播放列表链接 `http://192.168.31.1:9688/playlist.m3u` 与名称并保存，选中后即可在 **频道** 页观看（详见[官方入门说明](https://docs.aptvapp.com/ru-he-kai-shi)）。

<a id="advanced"></a>

## 按需调整、FCC 与 RTSP 回看/时移参数

先把基础播放跑通，再去调高阶参数；每次只改一个值并记下原值，变差立刻还原。

| 位置与选项 | 默认值 | 什么时候才改 |
|---|---|---|
| 常规设置 → 组播重新加入间隔 | `0` 秒 | 遇到看几分钟准时断流且网络要求周期刷新 IGMP 成员时，试改 `60` 秒 |
| 常规设置 → 零拷贝发送 | 关闭 | 仅高并发有明显 CPU 瓶颈时对照测试，有兼容问题即关 |
| 高级设置 → 禁用 udpxy 兼容性 | 不勾选 | 保持不勾选，保留 `/udp/`、`/rtp/` 兼容路径 |
| 高级设置 → 缓冲池最大容量 | `16384` 个缓冲 | 日志报缓冲池耗尽且内存充足时适当加大 |
| 高级设置 → UDP 接收缓冲区大小 | `524288` 字节 | 确认接收丢包时试调到 `1048576`（同时受系统内核上限约束） |

### FCC 快速换台参数

运营商支持 FCC 时，在 M3U 频道的组播 URL 后面拼上 FCC 服务器地址和协议类型（如已自带 `?` 参数则用 `&` 连接）：

```text
udp://239.1.1.1:1234?fcc=192.0.2.10:8027&fcc-type=huawei
```

`fcc-type` 支持 `telecom` 或 `huawei`，请按实际业务局端选择；同时别忘了在 **高级设置 → 上游 FCC 接口** 选对承载 IPTV 的接口，并按[下一节](#unicast-routing)打通专网单播路由（详见 [FCC 官方说明](https://rtp2httpd.com/guide/fcc-setup)）。

### RTSP 回看（`/TVOD/`）与时移（`/PLTV/`）参数要点

配置运营商 RTSP 回看和时移地址时，两类路径的参数写法不同：

- **历史回看（`/TVOD/`）**：在回看模板 `catchup-source` 中按运营商格式附带时间区间与时区偏移，常见模板参数为：
  `playseek=${(b)yyyyMMddHHmmss}-${(e)yyyyMMddHHmmss}&zoneoffset=480`
- **直播时移（`/PLTV/`）**：通常依靠 `Range: clock=` 标头实现无缝拖动回退。针对不同局端的时间基准，可按需配合 `rtp2httpd` 扩展参数：
  - `&r2h-seek-mode=range(UTC%2B8/86400)`：显式指定 `Range: clock=` 模式、UTC+8 时区及最大 `86400` 秒（24 小时）时移窗口上限；
  - `&r2h-seek-offset=28800` 或 `-28800`：当播放器回退进度与实际播出画面相差整整 8 小时（28800 秒）时，用于正/负时区校正。

<a id="unicast-routing"></a>

## 进阶：用独立路由表 `100` + IPv4 规则打通 FCC / RTSP 单播路由

普通直播只收组播流，哪怕关掉 `iptv` 默认网关也能播；但一旦用到 **FCC 快速切台、RTSP 回看（`/TVOD/`）与时移（`/PLTV/`）或 302 跳转到专网媒体节点**，路由器就必须走运营商 IPTV 专网的动态网关去建单播连接。同时，这个网关会随 IPTV 接口每次 DHCP 续租而变动，不能仅靠固定静态路由适配，也不应覆盖主宽带的默认路由。

用 **独立路由表 `100` + 基于传出接口的 IPv4 策略规则**，配置后即可随接口租约变化持续生效：主表 `main` 继续干净地走家用宽带，只有明确绑定从 `iptv` 接口发出的单播流量才会查表 `100` 找最新的 IPTV 网关。

### LuCI 两步配置

1. **让 `iptv` 接口把默认路由写进独立表 `100`**：
   - 打开 **网络 → 接口 → `iptv` → 编辑 → 高级设置**。
   - **勾选** **使用默认网关**（`defaultroute '1'`）。
   - **保持取消勾选** **自动获取 DNS 服务器**（`peerdns '0'`）。
   - 在 **覆盖 IPv4 路由表** 填入自定义路由表号 **`100`**（`ip4table '100'`），点击 **暂存更改**。
2. **添加基于传出接口的 IPv4 策略规则**：
   - 打开 **网络 → 路由 → IPv4 规则**，点击 **添加**。
   - **常规设置 → 传出接口** 选择 `iptv`（`out 'iptv'`）。
   - **高级设置 → 表** 填入 **`100`**（`lookup '100'`），点 **暂存更改** 后点击页面底部 **保存并应用**。

对应 `/etc/config/network` 配置核对：

```uci
config interface 'iptv'
    option proto 'dhcp'
    option device 'lan4'
    option defaultroute '1'
    option peerdns '0'
    option ip4table '100'

config rule
    option out 'iptv'
    option lookup '100'
```

### 配套服务与防火墙设置

- **指定 `rtp2httpd` 上游单播接口**：在 **服务 → rtp2httpd → 高级设置** 中，把 **上游 FCC 接口** 和 **上游 RTSP 接口** 按需要设为 `iptv`（或对应设备），这样 `rtp2httpd` 发起的单播连接才会绑定从 `iptv` 口出，进而命中上面的 `lookup 100` 规则。
- **放行 FCC / RTSP 单播 UDP 回包**：使用 **网络 → 路由器配置向导**（`策略路由表 100` 模式）时，向导已自动生成 `Allow-Unicast-UDP-IPTV` 规则，放行源区域 `iptv`、目的端口 `10000:65535` 的 IPv4 UDP 入站（覆盖 `rtp2httpd` 默认全部协议本地接收端口，同时保持 `1–9999` 与所有 TCP 端口关闭）；手工建区时请在 **网络 → 防火墙 → 通信规则** 为源区域 `iptv` 补充对应目的端口 `10000:65535`（或所填 `FCC 监听端口范围`）的 IPv4 UDP 入站放行规则，勿放行全网段到内网转发。

配置完成后，可执行 `ip route show table 100` 验证表 `100` 里已经自动生成了跟着 `iptv` 租约更新的 `default via ... dev ...`，而 `ip route show`（主表 `main`）的默认路由依然是宽带 WAN。

<a id="troubleshooting"></a>

## 检查与故障处理

| 现象 | 排查重点 |
|---|---|
| `iptv` 接口拿不到 IPv4 地址 | 查 `lan4` 链路与网桥是否拆出、光猫该口是否仍绑着 IPTV VLAN、标签有没有配反、接口附加 DHCP 参数或 MAC 是否与线路要求一致；先用原终端验证光猫业务通道是否正常 |
| 配完 IPTV 后家里宽带上不了网 | 查 `iptv` 接口有没有误留 `defaultroute '1'` 且没配独立路由表 `100`；用 `ip route show default` 看主表默认网关是不是宽带 WAN |
| 打不开 `http://192.168.31.1:9688/status` | 查 `rtp2httpd` 是否已启用、绑定地址和端口有没有改、访问设备是否在 LAN、防火墙或端口是不是被别的进程占用了 |
| 状态页能进，但没有频道列表 | 查来源地址或本地文件能不能读、纯 TXT 有没有开转换、里面是不是至少有一条有效频道；如果填的本身就是标准 M3U，确认关闭了 TXT 自动转换 |
| 有频道列表，但播放没画面、状态页没流量 | 查 `rtp2httpd` 高级设置里的上游组播设备对不对、`iptv` 是否已获址、IGMP 与 `224.0.0.0/4` UDP 入站规则是否加上、组播地址在当前接入地是否有效 |
| 频道末尾混入无关网页源或切台黑屏 | 到电视端播放器（如 mytv-android）关掉追加网页源选项，清理缓存并完全重启应用再重新加载列表 |
| 手机流畅、电视一播就卡 | 同频道同时段对比测试：优先给电视接网线或连近距离 5 GHz，再到播放器切换解码内核与帧率匹配选项 |
| 播放画面抽搐、回跳、花屏或音画不同步 | 到 **Web 设置 → 组播协议重写模式**，如果开启了转换，**优先切换为「强制使用 udp://（UDP 流推荐）」**，保存应用后重开同一频道对照测试。仍异常再逐项查源流丢包、播放器解码内核和刷新率设置 |
| 看几分钟固定断流 | 对照日志和 `:9688/status` 查组播退组、DHCP 租约或网口闪断；确认是局端定时清组再试把“组播重新加入间隔”调为 `60` 秒 |
| 直播正常，但切台卡顿或回看/时移打不开 | 按[独立路由表 `100` 章节](#unicast-routing)检查 `ip4table '100'`、IPv4 策略规则 `out 'iptv' lookup '100'`、`rtp2httpd` 上游 FCC/RTSP 接口及对应单播回包放行规则 |

常用 SSH 只读状态排查命令：

```sh
ifstatus iptv
ip route show default
ip route show table 100
logread -e udhcpc
logread -e rtp2httpd
```

## 参考

- [rtp2httpd 项目](https://github.com/stackia/rtp2httpd)与[使用文档](https://rtp2httpd.com/)
- [mytv-android 项目及版本说明](https://github.com/mytv-android/mytv-android)
