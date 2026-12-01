# 小米原厂 Redmi AX6000 首次安装指南

[返回首页](../../README.md) · [刷机总览](README.md) · [网页升级](upgrade.md) · [恢复与回退](recovery.md)

<a id="原厂首次安装"></a>

本指南面向仍运行**小米官方原厂固件**的 Redmi AX6000（型号 RB06，MT7986），完整覆盖从原厂初始化后开启官方调试模式与 SSH、备份本机底层分区、写入普通 110m FIP 引导，到通过 U-Boot 安装 AuroraWrt 25.12 系统的全部操作步骤。

> **整体流程一览**：核对官方基线版本 → 浏览器开启调试模式与 SSH → 备份原机底层分区（两处留存）→ 上传并写入 110m FIP 引导 → 进入 U-Boot 上传 `factory.bin` → 首次启动设置密码与上网。  
> **无需先降级或绕道刷 21.02**：直接从本仓库下载 **AuroraWrt 25.12** 发行 ZIP，取出其中的 `bootloader/mt7986_redmi_ax6000-fip-fixed-parts.bin` 与 `firmware/*squashfs-factory.bin` 即可一次完成安装。

---

<a id="prepare"></a>

## 第一步：环境、文件与原厂版本准备

动手前先准备好硬件环境与所需文件：

1. **连接电脑与路由器**：使用网线将电脑**直连路由器 LAN 口**（不要插在 WAN 口），关闭电脑 Wi-Fi 以及同一 `192.168.31.x` 网段的虚拟网卡或 VPN 连接；全程保持路由器稳定供电。记录当前宽带账号密码与无线配置。
2. **下载并校验 AuroraWrt 25.12 交付 ZIP**：从本仓库 Releases 下载名称以 `AuroraWrt-25.12-` 开头的最新普通 110m 发行包（请勿错选更名前的 `ImmortalWrt-25.12-` 历史归档），按照 [刷前检验说明](README.md#verify-download) 校验压缩包 SHA-256，解压后核对包内 `SHA256SUMS`，确认以下两个文件齐全：
   - `bootloader/mt7986_redmi_ax6000-fip-fixed-parts.bin`（`828313` 字节，固定 `immortalwrt-110m` 布局 FIP 引导）
   - `firmware/*squashfs-factory.bin`（配套 U-Boot 安装镜像）
3. **准备终端与传输工具**：
   - Windows 10/11 可直接使用 PowerShell 中的系统自带 `ssh` 与 `scp -O`（`-O` 强制走传统 SCP 协议；若未启用 Windows Telnet 客户端，可按需从官方主页获取 [PuTTY 与 PSCP](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) 用于 Telnet/SSH 登录与 SCP 文件传输）。
   - Linux / macOS 可使用系统自带 `telnet`、`ssh`、`scp -O` 与 `sha256sum` / `shasum`。
4. **初始化并核对小米原厂固件版本**：
   - 浏览器打开 `http://192.168.31.1`，如果是全新拆封机器，先按小米向导完成基础初始化（设置管理密码和 Wi-Fi 即可，WAN 口可暂不联网），进入管理后台首页后查看当前版本号。
   - 经验证适用于下方调试步骤的原厂基线版本为 **RB06 `1.0.60`**（官方文件 `miwifi_rb06_firmware_7ddeb_1.0.60.bin`，[小米官方 CDN 下载](https://cdn.cnbj1.fds.api.mi-img.com/xiaoqiang/rom/rb06/miwifi_rb06_firmware_7ddeb_1.0.60.bin)，大小 `20972472` 字节，SHA-256：`19015d660b148fcf5dfb93a04ab64ff3c36135638e247b7a327bafb95ada2528`）。
   - 如果你的机器当前版本高于 `1.0.60`，可先下载校验官方 `1.0.60` 固件并在小米后台“手动升级”中切换至 `1.0.60`；不同官方版本开启调试模式的细节与差异，以 [OpenWrt 官方 Redmi AX6000 设备资料](https://openwrt.org/toh/xiaomi/redmi_ax6000) 为准。

---

<a id="enable-ssh"></a>

## 第二步：开启原厂调试模式与 SSH 访问

1. 浏览器登录小米管理页面 `http://192.168.31.1`，进入任意管理页后查看浏览器地址栏，找到形如 `;stok=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/web/home` 的片段，复制 `=` 之后、`/` 之前的 32 位字符串，记作本次会话的 `{STOK}`。
   > **每次路由器重启或重新登录后 `{STOK}` 都会重新生成**，旧值立即失效，切勿复用他人教程或上一次重启前的旧值。
2. 在**同一个已登录的浏览器窗口地址栏**中，将下方两条地址中的 `{STOK}` 替换为刚才复制的值，先打开第一条开启开发调试标记，等待页面返回 `{"code":0}` 后，再打开第二条地址使路由器重启：

```text
http://192.168.31.1/cgi-bin/luci/;stok={STOK}/api/misystem/set_sys_time?timezone=%20%27%20%3B%20zz%3D%24%28dd%20if%3D%2Fdev%2Fzero%20bs%3D1%20count%3D2%202%3E%2Fdev%2Fnull%29%20%3B%20printf%20%27%A5%5A%25c%25c%27%20%24zz%20%24zz%20%7C%20mtd%20write%20-%20crash%20%3B%20
http://192.168.31.1/cgi-bin/luci/;stok={STOK}/api/misystem/set_sys_time?timezone=%20%27%20%3b%20reboot%20%3b%20
```

   - 若页面没有返回 `{"code":0}`，请停下来先核对当前原厂固件版本与地址栏里的 `{STOK}`，不要继续执行后续写入步骤。
3. 等待 1～2 分钟路由器重启完成，重新打开 `http://192.168.31.1` 登录后台，从地址栏取得**新的 `{STOK}`**，再用新值依次访问下面两条地址，开启 `bdata` 中的 Telnet/SSH/UART 标志并再次重启：

```text
http://192.168.31.1/cgi-bin/luci/;stok={STOK}/api/misystem/set_sys_time?timezone=%20%27%20%3B%20bdata%20set%20telnet_en%3D1%20%3B%20bdata%20set%20ssh_en%3D1%20%3B%20bdata%20set%20uart_en%3D1%20%3B%20bdata%20commit%20%3B%20
http://192.168.31.1/cgi-bin/luci/;stok={STOK}/api/misystem/set_sys_time?timezone=%20%27%20%3b%20reboot%20%3b%20
```

4. 等待路由器再次重启就绪，打开 PuTTY 选择 **Telnet** 连接模式（Host Name 填 `192.168.31.1`，Port 填 `23`；或使用系统 Telnet 客户端），登录用户名输入 `root`；密码为空（直接回车）或你设定的管理密码，请按实际设备状态核对。
5. 成功进入 Telnet 终端后，逐行执行以下命令，设置自定义 `root` 密码并启动原厂 `dropbear` SSH 服务：

```sh
passwd root
nvram set ssh_en=1
nvram set telnet_en=1
nvram set uart_en=1
nvram set boot_wait=on
nvram commit
sed -i 's/channel=.*/channel="debug"/g' /etc/init.d/dropbear
/etc/init.d/dropbear restart
```

6. 关闭 Telnet 窗口，在电脑 PowerShell 中改用 **SSH**（端口 `22`）登录测试：

```powershell
ssh root@192.168.31.1
```

   首次连接确认主机指纹提示时输入 `yes`，再输入刚设定的 `root` 密码，能顺利进入路由器终端提示符即完成 SSH 开启。

> 若在原厂系统暂时停留、不立即刷入 AuroraWrt 并希望退出调试状态时仍能保持 SSH，须先在原厂部署自启脚本再执行 `mtd erase crash && reboot`；如果按本指南**立即继续安装 AuroraWrt**，保持当前 SSH 会话直接进入下一步备份分区即可，不必额外固化原厂 SSH。

---

<a id="backup"></a>

## 第三步：核对分区表并完整备份原机分区

写入新引导前，必须先把这台设备自身的底层分区原样读取并导出到电脑保存：

1. 在路由器 SSH 终端查看实际分区信息，并将终端输出复制保存为文本备份：

```sh
cat /proc/mtd
cat /proc/partitions
cat /proc/cmdline
```

2. **务必按分区名称核对编号，不要照抄其他教程的数字**：不同原厂版本存在整片闪存映射（如 `mtd0` 为 `spi0.1` 导致 `FIP` 在 `mtd5`）或直接分区（`FIP` 在 `mtd4`）的差异，请严格以你屏幕上 `cat /proc/mtd` 输出末尾的引号分区名称为准：
   - **必须备份**：`BL2`、`Nvram`、`Bdata`、`Factory`（本机独有的无线射频校准分区）、`FIP`（原厂引导）；
   - **计划保留日后回退小米官方原厂的能力时，一并备份**：官方系统分区（名称通常为 `ubi`、`rootfs` 等，以实际分区表为准）。
3. 将 `N` 与 `名称` 替换为你在 `cat /proc/mtd` 中看到的实际编号与名称，执行只读备份命令到 `/tmp/`（若 `/tmp` 内存空间有限，可分批备份并传出电脑，用 `rm /tmp/*.bin` 清理后再读下一批）：

```sh
dd if=/dev/mtdN of=/tmp/名称.bin
```

4. **双端校验并传输到电脑**：小米原厂系统通常精简了 `sha256sum`，因此采用路由器端 `md5sum` + `wc -c` 与电脑端 `Get-FileHash -Algorithm MD5` + 字节大小一致核对，确认无传输损坏后再生成电脑端 SHA-256 归档值：

```sh
# 在路由器 SSH 终端记录刚生成的备份（以 FIP.bin 为例，其余分区同理逐个核对）
md5sum /tmp/FIP.bin
wc -c < /tmp/FIP.bin
```

```powershell
# 在电脑 PowerShell 中拉取文件并校验
New-Item -ItemType Directory -Force .\ax6000-stock-backup
scp -O root@192.168.31.1:/tmp/FIP.bin .\ax6000-stock-backup\FIP.bin
# 如使用 PSCP，可替换为：.\pscp.exe -scp root@192.168.31.1:/tmp/FIP.bin .\ax6000-stock-backup\FIP.bin
Get-FileHash .\ax6000-stock-backup\FIP.bin -Algorithm MD5
(Get-Item .\ax6000-stock-backup\FIP.bin).Length
Get-FileHash .\ax6000-stock-backup\FIP.bin -Algorithm SHA256
```

5. **逐一核对并做两处独立保存**：
   - 电脑端 `MD5`（不区分大小写）和精确字节数必须与路由器端完全一致，整分区备份的字节数也应与 `/proc/mtd` 中该分区大小一致；
   - 本机备份出来的原厂 `FIP` 与 `Factory` 哈希因设备与版本而异，**不能套用下一步第三方引导的固定哈希值**；
   - 全部备份文件校验无误后，清理路由器 `/tmp/` 中的已传出文件释放内存，并把备份文件夹连同 `cat /proc/mtd` 文本与哈希记录**复制到另一块硬盘或个人网盘**，至少保留两份独立副本。若任何一步出现命令报错或哈希不一致，先排查传输问题，不要继续写入操作。

---

<a id="install-fip"></a>

## 第四步：上传并写入普通 110m 引导（FIP）

确认上一步备份已安全存放在电脑两处、且 `/tmp` 空间充足后，开始写入 `immortalwrt-110m` 配套引导：

1. 在电脑 PowerShell 中定位发行 ZIP 解压出来的 `bootloader\mt7986_redmi_ax6000-fip-fixed-parts.bin`，计算 MD5、字节数并上传到路由器 `/tmp/`：

```powershell
Get-FileHash .\bootloader\mt7986_redmi_ax6000-fip-fixed-parts.bin -Algorithm MD5
(Get-Item .\bootloader\mt7986_redmi_ax6000-fip-fixed-parts.bin).Length
scp -O .\bootloader\mt7986_redmi_ax6000-fip-fixed-parts.bin root@192.168.31.1:/tmp/
```

2. 在路由器 SSH 中核对 `/tmp/` 内的引导文件完整性：

```sh
md5sum /tmp/mt7986_redmi_ax6000-fip-fixed-parts.bin
wc -c < /tmp/mt7986_redmi_ax6000-fip-fixed-parts.bin
```

   随 25.12 发行 ZIP 附带的 **20241115 固定 110m 引导** 期望值如下，电脑端和路由器端必须全部一致（若日后使用了新版或多布局 FIP，以你所选文件当次计算值与 `SHA256SUMS` 为准）：

| 校验项目 | 期望值（20241115 固定 110m 版） |
|---|---|
| 文件名 | `mt7986_redmi_ax6000-fip-fixed-parts.bin` |
| SHA-256 | `f2301d6dee83f1b8b3ea0f46bfa2d309d53cb5f4298c5ac7b15cc2f7e8623ce1` |
| MD5 | `5ff07254c5660c5effe616a4c083fa2c` |
| 字节数 | `828313` |

3. 两端校验完全一致、且再次运行 `cat /proc/mtd` 确认目标分区名确为 `FIP` 后，执行写入、回读验证与同步（写入期间严禁断电或断开网线）：

```sh
mtd write /tmp/mt7986_redmi_ax6000-fip-fixed-parts.bin FIP
mtd verify /tmp/mt7986_redmi_ax6000-fip-fixed-parts.bin FIP
sync
```

4. **等待 `mtd write` 与 `mtd verify` 两条命令都明确返回成功后**再继续下一步。
   > 若写入或 `verify` 阶段报错，**切勿拔电重启**！保持路由器当前供电状态并保存完整终端报错，当前仍在内存运行的小米原厂系统与 SSH 是直接修复 `FIP` 分区的最佳窗口；重新确认 `/tmp/` 文件完整后可重试写入并验证。如在 `FIP` 未完整校验前断电导致无法启动，就必须拆机通过 TTL 串口及本机原厂备份恢复。

---

<a id="flash-factory"></a>

## 第五步：进入 U-Boot 恢复页面安装 AuroraWrt 系统

引导验证成功后，通过新写入的 U-Boot Web 恢复页面安装 `*squashfs-factory.bin` 系统镜像：

1. **断开路由器电源**：确认 `mtd verify` 成功且 `sync` 执行完毕后，拔掉路由器电源线。
2. **设置电脑有线网卡静态 IP**：在电脑网络适配器中，将有线网卡的 IPv4 地址设为手动静态 IP：`192.168.31.100`，子网掩码 `255.255.255.0`（网关与 DNS 留空）。
3. **进入 U-Boot 恢复模式**：用卡针顶住路由器背面的 `RESET` 按键保持不松手，同时插上电源线通电，**持续按住至少 15 秒**后再松手。
4. **打开 U-Boot 网页**：打开浏览器**无痕/隐身窗口**，访问 `http://192.168.31.1`（该恢复界面由引导芯片单独提供，地址固定，与后续系统里的 LAN 口地址无关）。
5. **上传系统镜像并完成刷写**：
   - 固定 110m 引导无需选择布局；如你使用的是多布局 U-Boot，请先在下拉框明确选择 **`immortalwrt-110m`**（切勿选 `default`）。
   - 点击文件选择框，上传发行包 `firmware/` 目录中通过 `SHA256SUMS` 校验的 `*squashfs-factory.bin`（**不要上传整个 ZIP、也不要再上传 FIP 文件**）。
   - 点击更新并确认提示，静候 1～2 分钟页面提示完成且路由器自动重启（期间指示灯会闪烁，切勿断电）。
6. **还原电脑网卡设置**：待路由器指示灯稳定后，将电脑有线网卡改回 **自动获取 IP（DHCP）**，等待电脑获取新地址。

> 以后路由器只要保持普通 110m 布局，日常更新 AuroraWrt 版本时**直接登录系统网页上传 `*squashfs-sysupgrade.bin`** 即可，详见 [网页升级与配置迁移](upgrade.md)，无需再走这一节步骤或重刷 FIP。

---

<a id="first-boot"></a>

## 第六步：首次启动检查与功能开启

1. **登录路由器后台**：访问默认管理地址（25.12 发行默认 `http://192.168.31.1`；实际地址与发行变更以当次 `release-notes.md` 为准），默认用户名 `root`、初始无密码。登录后立即前往 **系统 → 管理权** 设定你的管理密码（同样适用于 SSH 登录）。
2. **基础网络与 Wi-Fi 配置**：
   - 在 **网络 → 接口** 为 `WAN` 配置接入方式（常见为 PPPoE 宽带拨号或 DHCP 动态获取，操作见 [首页快速开始](../../README.md#安装与使用)）；
   - 在 **网络 → 无线** 为 `2.4 GHz` 与 `5 GHz` 射频分别设置易区分的 Wi-Fi 名称、加密方式与密码并启用接口。
3. **验证基础运行状态**：检查有线与无线终端均能正常获取 IP 并访问网页，随后可按需要参考各项专题教程启用功能：
   - [局域网、DHCP 与固定租约](../features/lan.md)
   - [DNS 解析与加密 DNS（DoH）](../features/dns.md)
   - [硬件 MAC 地址克隆与调整](../features/mac-address.md)
   - [流量平衡插件使用教程](../features/flowbalance.md)
   - [局域网 IPTV 组播转发与单播路由](../features/iptv.md)
4. **导出第一份系统配置备份**：全部基础功能验证正常后，在 **系统 → 备份/升级** 生成一份当前配置备份下载到电脑，与第三步的原机底层分区备份一并妥善存放（系统备份内含个人密码与拨号凭据，请勿对外分享）。
