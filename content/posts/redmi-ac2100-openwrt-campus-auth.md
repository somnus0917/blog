---
title: "红米 AC2100 刷 OpenWrt + 校园网自动认证完全部署指南"
date: 2026-11-28T11:30:00+08:00
draft: false
slug: "redmi-ac2100-openwrt-campus-auth"
description: "记录在国科大南京学院给红米 AC2100（RM2100）刷入 OpenWrt 25.12.2、配置双频 Wi-Fi 与 Dr.COM 校园网断网自动重连服务的完整实战步骤、脚本与排障清单。"
categories:
  - "博客"
tags:
  - "OpenWrt"
  - "tutorial"
  - "linux"
  - "Self-host"
  - "校园网"
  - "路由器"
---

> 记录日期：2026-10-09。在国科大南京学院折腾了一套红米 AC2100（RM2100）刷 OpenWrt + 校园网断网自动重连方案。原本是边做边整理的实操底稿——既方便自己以后复现，也适合作为帮同学部署/交付时的参考 SOP。下面把当时跑通的全流程、命令、脚本、边界限制以及踩坑点一个不漏地整理成这篇博客。

## 先说清楚适用边界

动手之前先把前提划死，**整份文档不能当成“无脑一键脚本”直接复制粘贴运行**：

- **刷机部分**：仅针对 **红米 AC2100（RM2100）原厂 2.0.23**，且已经核对过原厂 `kernel1` / `rootfs0` 分区布局的机器。
- **认证部分**：针对本次在**国科大南京学院**实测抓包拿到的 Dr.COM 网页接口（`192.168.255.4` + `/drcom/login`）。
- 换了其他学校、其他硬件版本、或者二手买来别人改过分区布局的机器，**必须重新核对**，不能硬套。

---

## 本次实测交付结果与证据

先把这次实际做到哪一步、哪些已经跑通、哪些还没做定量验收摊开列清楚：

| 项目 | 本次状态 |
|---|---|
| 原厂系统解锁 SSH | 已成功进入 `root@XiaoQiang` |
| 型号与分区检查 | `RM2100`，原厂 `kernel1`/`rootfs0` 布局 |
| 原厂关键分区备份 | 7 个文件已下载到 Windows，大小已核对 |
| 固件完整性 | 电脑与路由器 SHA256 均与官方值一致 |
| OpenWrt 启动 | `25.12.2`，网页和 SSH 均可访问 |
| 2.4GHz / 5GHz | 已启用；手机连接成功 |
| WAN DHCP | 已取得校园网 IPv4；实际地址不作为固定配置 |
| 网页认证与共享 | 电脑登录后手机通过路由器上网成功 |
| 路由器自身 HTTP 认证 | `curl` 登录实测成功 |
| 断网检测与自动恢复 | 注销测试成功，日志中认证到确认恢复约 6 秒 |
| 开机自动启动 | 已执行 `enable`；尚未展示重启后的实际验收 |
| 账号设备超限后恢复 | 尚未实测；不能等同于注销测试 |
| 厕所穿墙与峰值网速 | 尚未做定量验收 |

这里特别说明一下：日志里的“6 秒”指的是**脚本发起认证到确认网络恢复**的耗时，**不是从掉线那一刻开始算的总停机时间**——因为守护脚本需要先探测、再复核一次确认掉线，才会触发登录。

---

## 网络原理与接线逻辑

物理接线很简单：**墙上的校园网口接路由器 WAN，电脑接 LAN，手机和平板连路由器 Wi-Fi**。LAN 和 Wi-Fi 同属路由器内网，WAN 口通过 DHCP 向学校获取地址；OpenWrt 靠默认路由、防火墙规则和 IPv4 NAT 把内网设备流量统一转到 WAN 出去。

在本次实测里，路由器背后连着的手机不需要单独再弹一次校园网认证就能直接上网。通常 IPv4 NAT 会让上游网关只看到路由器这一条认证会话，但必须把话说在前面：**这不代表所有校园网都会把全部终端计作一台，也不代表 IPv6 会走同一套认证逻辑**。学校有没有做 UA / TTL / 多终端识别或限制共享，必须在实际环境实测。

几个容易混的地址和名称先对齐：

| 地址 / 名称 | 用途 |
|---|---|
| `192.168.31.1` | 红米原厂管理页和原厂 SSH |
| `192.168.1.1` | 本次 OpenWrt LAN 管理地址 |
| `192.168.255.4` | 本次校园网认证服务器 |
| `/drcom/login` | 本次实际登录接口路径 |
| `root` | 路由器管理员用户名，不是校园网账号 |

还有**四套独立的凭据**千万别搞混：
1. 原厂解锁 SSH 时临时设置的 `root` 密码；
2. 刷完 OpenWrt 后重新设置的后台 / SSH `root` 密码；
3. 手机连接路由器无线用的 Wi-Fi 密码；
4. 校园网账号密码（跟上面三套毫无关系）。

---

## 动手（或帮人部署）前先收集的信息

如果是给别人部署或者换了新环境，动手前先把下面这几件事问清楚、查清楚：

- **设备底子**：路由器底标的完整型号、硬件版本、当前原厂固件版本；是否已经被刷过 Breed 或其他第三方引导程序。
- **墙口认证方式**：网线直接插墙口能不能让电脑联网；认证方式是 DHCP + 网页认证、PPPoE 拨号，还是其他协议。
- **使用权与合规性**：学校是否允许个人路由器接入；账号是否归使用者本人所有（绝不把不同人的账号混用）。
- **认证页细节**：登录页地址是什么，有没有图形验证码、短信或动态令牌；账号同时在线上限是多少，以及新设备顶号/登录时的具体行为。
- **覆盖与带宽预期**：终端数量（手机/电脑）、常用位置、墙体情况（比如隔几堵承重墙、厕所位置）、校园网本身带宽，先对齐预期。
- **边界与售后**：如果帮人跑部署，刷机、无线配置、认证适配、掉线恢复、后续维护各自负责到哪一步，万一遇到硬件故障或返修怎么处理，事先讲清。

只要遇到原厂固件版本或分区布局不同、校园网认证系统不同，“调查与适配”就应该当成单独的工作来做，别直接硬上。反过来，如果机器本来就已经装好 OpenWrt，就可以直接跳过原厂刷机，核对完型号、网络与系统版本后直接进配置阶段。

---

## 硬件与工具准备

准备好目标型号的路由器及原装电源、一台 Windows 电脑、网线、浏览器（下面脚本示例用的是 **Firefox**）、Windows OpenSSH 客户端，以及下载固件时能连外网的临时网络环境。**整个刷机过程中电脑用网线直连路由器 LAN，并且全程保持稳定供电。**

本篇首次刷机使用的是官方固定版本 **`25.12.2`**。需要说明的是：**这不是建议大家永远停在这个版本，也不是说它就是最新版**；以后自己折腾或者对外交付，去 OpenWrt 官方查看当时的支持状态与安全更新即可。换了版本之后，必须重新下载对应版本的镜像和 SHA256 校验值，**绝对不能沿用本文的哈希**。

- 官方设备参考页：<https://openwrt.org/toh/xiaomi/xiaomi_redmi_router_ac2100>

顺便提一嘴，本次整个流程**没有刷 Breed，没有替换 Bootloader，也没有跨机器复制其他设备的 `Factory` 无线校准数据**，完全走官方标准布局。

---

## 一、先在能联网的电脑上把固件下好并校验

先把电脑网线拔了（或者先连手机热点 / 现有可用 Wi-Fi），只要红米保持通电就行，切换网络不会清除任何状态。

右键开始菜单打开 Windows PowerShell，执行下面整段脚本。它会把固件下载到当前用户目录下的 `redmi-ac2100-openwrt` 文件夹并核对官方 SHA256；**只要任意一行报错，立刻停手，不要继续往后刷。**

**【Windows PowerShell：联网时执行】**

```powershell
$taskDir = Join-Path $env:USERPROFILE "redmi-ac2100-openwrt"
New-Item -ItemType Directory -Force -Path $taskDir | Out-Null
Set-Location $taskDir
$baseUrl = "https://downloads.openwrt.org/releases/25.12.2/targets/ramips/mt7621"
curl.exe --fail --location "$baseUrl/openwrt-25.12.2-ramips-mt7621-xiaomi_redmi-router-ac2100-squashfs-kernel1.bin" --output kernel1.bin
if ($LASTEXITCODE -ne 0) { throw "内核下载失败" }
curl.exe --fail --location "$baseUrl/openwrt-25.12.2-ramips-mt7621-xiaomi_redmi-router-ac2100-squashfs-rootfs0.bin" --output rootfs0.bin
if ($LASTEXITCODE -ne 0) { throw "文件系统下载失败" }
if ((Get-FileHash kernel1.bin -Algorithm SHA256).Hash -ne "6703f033e4e8339bcea4d098d72c323065368055eca9dc3e52b155b5e8c4dcd5") { throw "内核校验失败" }
if ((Get-FileHash rootfs0.bin -Algorithm SHA256).Hash -ne "ac05c6144141c6bc0492f18ef794314eb04dc6a14825fb06277367d76f5f7b9b") { throw "文件系统校验失败" }
Write-Host "两个文件校验通过"
```

---

## 二、切回红米原厂后台，解锁 SSH

断开电脑自己的 Wi-Fi，用网线把电脑接到红米的 **LAN 口**，**WAN 口暂时先不要接校园网**。

1. 浏览器打开 `http://192.168.31.1`，重新登录红米原厂管理页。
2. 在 Firefox 里按 **`Ctrl+Shift+K`** 打开当前标签页的**网页控制台（Web Console）**——注意不是 `Ctrl+Shift+J` 的全局浏览器控制台。
3. 在控制台底部的输入区粘贴下面整段 JavaScript 后回车执行。
4. 弹窗会要求输入一个 **8～32 位英文字母和数字**组成的临时 SSH 密码，填好记住即可，不用发给任何人。

> 注意：这一步**只是开启原厂系统的 SSH**，还没有往闪存里写入 OpenWrt。如果浏览器弹出粘贴保护提示，先看清提示并确认你理解脚本作用，再按浏览器给出的方式解除粘贴限制；**千万别把提示里的警告文本直接当 JS 回车执行**。

**【Firefox 路由器网页控制台】**

```javascript
(async () => {
  if (location.hostname !== "192.168.31.1") throw new Error("请在路由器管理页面运行");
  const stok = location.href.match(/;stok=([^/]+)/)?.[1];
  if (!stok) throw new Error("请重新登录管理页面");
  const password = prompt("SSH 密码：8～32 位英文字母和数字");
  if (password === null) return;
  if (!/^[A-Za-z0-9]{8,32}$/.test(password)) throw new Error("密码格式不符合要求");
  const commands = [
    `printf '%s\n' '${password}' '${password}' | passwd root`,
    "nvram set ssh_en=1",
    "nvram commit",
    `sed -i 's/channel=.*/channel="debug"/g' /etc/init.d/dropbear`,
    "/etc/init.d/dropbear start"
  ].join("\n");
  const params = new URLSearchParams({
    bssid: "Xiaomi", user_id: "router", ssid: "-h\n" + commands + "\n"
  });
  const response = await fetch(`/cgi-bin/luci/;stok=${stok}/api/misystem/set_config_iotdev?${params}`);
  const result = await response.json();
  alert("请求已提交，返回码：" + result.code + "。请用 SSH 实际验证是否开启成功。");
})().catch(error => alert(error.message));
```

---

## 三、连上 SSH，只读核对型号与分区布局

回到 Windows PowerShell 连接原厂 SSH（因为红米原厂 Dropbear 比较老，需要临时加上 `ssh-rsa` 算法兼容参数）：

**【Windows PowerShell】**

```powershell
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa root@192.168.31.1
```

首次连接会弹出主机指纹确认，核对目标是你直连的红米后输入 `yes`，然后输入第 2 步设的密码（输入过程屏幕不回显是正常现象）。如果提示找不到 `ssh`，先到 Windows“可选功能”里把 OpenSSH 客户端装上。

连进去之后，**只做只读检查**，先别手快往下刷：

**【路由器 SSH 终端：只读检查】**

```sh
cat /proc/mtd
cat /etc/openwrt_release
nvram get model
df -h /tmp
```

一定要亲眼核对两件事：型号确实是 `RM2100`，而且 `/proc/mtd` 是原厂 `kernel1` / `rootfs0` 布局。**千万不要因为能登录 SSH 了就直接跳去写分区**——尤其是二手设备，很可能已经被前任刷过 Breed 或者改过分区表，那就完全不适用本文的写入命令。另外提醒一句：**别把 `nvram show` 的完整输出公开贴到网上**，里面可能带着各种密码和凭据。

---

## 四、备份原厂关键分区到电脑（确认布局后再做）

下面这些 `mtd` 分区编号**只适用于已经核对过、和本次完全一致的原厂分区表**。只要你的 `/proc/mtd` 名字对不上编号，就必须按名字自己重映射，不能硬抄编号。

这里把关键分区的逻辑数据、分区表和 NVRAM 配置全部导出，留着后续诊断或参考。不过要说明：**`cat /dev/mtdX` 拿到的是逻辑分区内容，不是带 NAND OOB 的完整物理镜像，也不保证任何情况下都能直接刷回恢复原厂**；另外千万别动或覆盖 `Bootloader`、`Factory` 等核心分区，备份里含设备信息和潜在凭据，自己妥善保存好就行。

**【路由器 SSH 终端】**

```sh
mkdir -p /tmp/stock-backup
cat /proc/mtd > /tmp/stock-backup/partitions.txt
nvram show > /tmp/stock-backup/nvram.txt
cat /dev/mtd1 > /tmp/stock-backup/Bootloader.bin
cat /dev/mtd2 > /tmp/stock-backup/Config.bin
cat /dev/mtd3 > /tmp/stock-backup/Bdata.bin
cat /dev/mtd4 > /tmp/stock-backup/Factory.bin
cat /dev/mtd7 > /tmp/stock-backup/cfg_bak.bin
ls -lh /tmp/stock-backup
sha256sum /tmp/stock-backup/*.bin
```

如果上面任何一步出现读错误，立刻停下把报错保存下来，不要硬着头皮刷机。确认 7 个备份文件都在之后，输入 `exit` 退回 Windows PowerShell，把备份拖回本地电脑：

**【Windows PowerShell】**

```powershell
$taskDir = Join-Path $env:USERPROFILE "redmi-ac2100-openwrt"
Set-Location $taskDir
scp -O -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa -r root@192.168.31.1:/tmp/stock-backup .
if ($LASTEXITCODE -ne 0) { throw "备份下载失败" }
Get-ChildItem .\stock-backup\*.bin | Get-FileHash -Algorithm SHA256
```

这里我当时现场核对了文件下载和大小一致，但没有特意在记录里展示双端哈希比对的输出；**如果大家自己复现或对外帮人刷机，建议把两边 `.bin` 的 SHA256 逐个核对一遍再继续**。

### 附：本次核对的原厂 `/proc/mtd` 布局明细

光看型号 `RM2100` 还不够，必须把名称、大小都对齐。本次实测的关键分区如下（保留十六进制原值与十进制字节数）：

| 本次设备 | 名称 | 大小（十六进制） | 大小（字节） |
|---|---|---|---|
| `mtd1` | `Bootloader` | `00080000` | `524288` |
| `mtd2` | `Config` | `00040000` | `262144` |
| `mtd3` | `Bdata` | `00040000` | `262144` |
| `mtd4` | `Factory` | `00040000` | `262144` |
| `mtd7` | `cfg_bak` | `00040000` | `262144` |
| `mtd9` | `kernel1` | `00400000` | `4194304` |
| `mtd10` | `rootfs0` | `01a00000` | `27262976` |

备份目录里还有 `partitions.txt` 和 `nvram.txt`，文本大小每台机器不一样。**特别注意 `Factory` 分区里存的是这台机器独一无二的无线校准数据**，绝对不能拿别的路由器备份去覆盖；而且 `/tmp` 在路由器上是内存临时目录，重启即丢，文件只留在 `/tmp` 里不算完成备份。

---

## 五、把固件传进路由器并再次核对 SHA256

在电脑的 `redmi-ac2100-openwrt` 目录下把两个 `.bin` 传到路由器的 `/tmp/`，然后再次 SSH 进去算一遍哈希：

**【Windows PowerShell：位于 `redmi-ac2100-openwrt` 文件夹】**

```powershell
scp -O -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa kernel1.bin rootfs0.bin root@192.168.31.1:/tmp/
if ($LASTEXITCODE -ne 0) { throw "固件传输失败" }
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa root@192.168.31.1
```

**【路由器 SSH 终端】**

```sh
sha256sum /tmp/kernel1.bin /tmp/rootfs0.bin
cat /proc/mtd
```

路由器端算出来的哈希**必须**一字不差地等于：
- `kernel1.bin`：`6703f033e4e8339bcea4d098d72c323065368055eca9dc3e52b155b5e8c4dcd5`
- `rootfs0.bin`：`ac05c6144141c6bc0492f18ef794314eb04dc6a14825fb06277367d76f5f7b9b`

再三确认：哈希一致、布局是原厂、`kernel1` / `rootfs0` 存在且容量足够、原厂备份已经落地到电脑，满足这几条才进第 6 步。同样再提醒一次：这两个哈希只对应官方 `25.12.2`。

---

## 六、正式写入固件（分三段执行，保持供电和网线）

> 这一步开始会直接覆盖原厂内核与文件系统，**不可撤销**，想回原厂需要走官方/救砖恢复流程。仅用于已确认的原厂 RM2100 分区，**不要合并成一段脚本一股脑复制运行**。

**1. 设置 NVRAM 启动参数：**

```sh
nvram set uart_en=1
nvram set boot_wait=on
nvram set bootdelay=5
nvram set flag_try_sys1_failed=1
nvram commit
```

**2. 先只写入内核：**

```sh
mtd write /tmp/kernel1.bin kernel1
```

**务必盯紧上面的返回输出**：只要有一点报错，立刻停止，不要执行下一条、也不要手动拔电重启，先把报错文本完整保存下来排查原因。

**3. 确认内核写入成功后，再写入文件系统并自动重启：**

```sh
mtd -r write /tmp/rootfs0.bin rootfs0
```

最后这条执行完路由器会自动重启、SSH 断开。**期间千万别断电、别按 Reset 按钮**，安静等几分钟让系统完成首次初始化。如果写入过程中报错，同样停手保存错误输出，不要自己反复盲目重刷。

---

## 七、OpenWrt 初始配置：密码、Wi-Fi 与 WAN/LAN

刷完之后，电脑网卡保持自动获取 IP（DHCP）；如果半天打不开后台，把网线拔了重插一下刷新电脑 DHCP 租约。

### 7.1 后台与密码设置

打开 `http://192.168.1.1`。OpenWrt 官方初装镜像一般 `root` 默认空密码就能直接进 LuCI，登录后马上到 `System → Administration` 设置新的管理员密码（以实际页面提示为准）。这个密码**同时管着 LuCI 网页后台和 SSH**，但不会自动变成 Wi-Fi 密码。

如果后台弹出在线升级检查提示，可以选择关闭检查并 `Save & Apply`，那只是关掉版本检查偏好，不会影响联网功能。如果配置网络时页面暂时失联，先等一分钟让应用生效，再刷新或重插网线，别动不动就按 Reset 恢复出厂。如果网页实在进不去，可以先尝试从 PowerShell 连 SSH 看路由器起没起来：

```powershell
ssh root@192.168.1.1
```

### 7.2 无线网络（2.4GHz + 5GHz）

进入 `Network → Wireless`，分别编辑 `radio0` 和 `radio1`。下面这套是我这次的起点配置（实际穿墙和速率会受钢筋混凝土、金属隔板、厕所瓷砖和摆放位置影响，不能当作所有宿舍都能跑满的保证）：

| 项目 | `radio0`：2.4GHz | `radio1`：5GHz |
|---|---|---|
| 本次芯片 | `MT7603E` | `MT7615E` |
| 设备 Mode | `N` | `AC` |
| Channel | `1`（周围拥挤时再结合扫描调） | `36`（必须在 `CN` 国家码允许范围内） |
| Width | `20MHz` | `80MHz` |
| Country Code | `CN - China` | `CN - China` |
| 最大功率 | `driver default` | `driver default` |
| 接口 Mode | `Access Point` | `Access Point` |
| ESSID 示例 | `Dorm_2.4G` | `Dorm_5G` |
| Network | `lan` | `lan` |
| Hide ESSID | 不勾选 | 不勾选 |
| WMM | 勾选 | 勾选 |
| 加密 | `WPA2-PSK`，`CCMP/AES` | `WPA2-PSK`，`CCMP/AES` |

各自设好 Wi-Fi 密码、`Save`，再把两组无线都 `Enable`，最后点 `Save & Apply`。如果是给不同人部署，Wi-Fi 密码要各自独立。测试覆盖时，靠近桌面优先看 5GHz，隔墙或进厕所时也测一下 2.4GHz。

### 7.3 有线接口与校园网首次手动认证

在 `Network → Interfaces` 中确认：
- **WAN**：保持 `DHCP client`。把墙上的网线插到路由器 WAN 口，电脑继续接 LAN 口。等 WAN 口状态显示 `Carrier Present` 且拿到学校分配的 IPv4 地址后，再进行下一步认证。
- **LAN**：保持 `192.168.1.1/24`。如果极少数情况下学校上游刚好也用了 `192.168.1.x` 网段导致冲突，再把 LAN 改到其他私有网段（比如 `192.168.10.1/24`）并改用新地址进后台。

**不要为了图省事把路由器改成“有线中继”、上游桥接或者关闭 LAN DHCP**——那些模式会导致内网设备直接暴露给学校网关，认证主体和地址分配完全不一样，后面的路由器自动认证脚本也就没法替全屋设备统一认证了。

现在用接在路由器后面的电脑打开 `http://192.168.255.4`，手动输校园网账号密码登录一次。然后拿手机**关掉蜂窝移动数据**，连上刚才配好的 Wi-Fi 试着刷几个网页，确认能正常上网。有其他电脑接 LAN 口的话也保持 IP 和 DNS 自动获取，顺便一起验证。

---

## 八、抓包拿到真正的认证请求（每个新环境必做）

哪怕页面上都写着 Dr.COM，也**绝对不能仅凭页面长得像或页脚字样直接抄接口**。换了新环境必须自己抓一次包：

1. 在校园网认证成功页点击**注销**。
2. Firefox 按 **`Ctrl+Shift+E`** 打开网络（Network）面板，点开右上角设置图标勾选 **“持久日志（Persist Logs）”**。
3. 点垃圾桶清空当前请求列表，保持面板开着。
4. 重新输入账号密码登录，在筛选框输入 `login`，找出真正发出去的登录请求。
5. 记清楚 HTTP 方法、完整路径、端口号、所有参数名、必要常量以及响应体格式；如果发现有动态校验字段，还得顺藤摸瓜找它的生成逻辑。

我在国科大南京学院这次抓到的是：

- **请求方法与地址**：`GET http://192.168.255.4/drcom/login`（没显式带端口，走默认 HTTP 80 端口）。
- 注意面板里可能还会看到一个 `online_list` 请求跑在另一个端口上，**千万别把 `online_list` 的端口误套到登录 URL 上**。

本次捕获到的全部 Query 参数如下：

| 参数 | 本次含义 / 取值 |
|---|---|
| `callback` | `dr1023`，JSONP 回调名 |
| `DDDDD` | 用户校园网账号，按实际值输入 |
| `upass` | 用户校园网密码，按实际值输入 |
| `0MKKey` | `123456`（注意开头是数字 `0`） |
| `R1` | `0` |
| `R2` | 空字符串 |
| `R3` | `0` |
| `R6` | `0` |
| `para` | `00` |
| `v6ip` | 空字符串 |
| `terminal_type` | `1` |
| `lang` | 原请求出现两次：`zh-cn`、`zh` |
| `jsVersion` | `4.2` |
| `v` | `5404`，本次捕获值 |

需要提醒一句：这些常量是我这次实测服务器接受的值，不保证以后学校服务端永远不改；而且其他学校可能是 `user_account` / `user_password`、不同路径、密码加密甚至动态 token。另外**抓包面板和 `GET` 完整 URL 里会直接明文出现账号密码和 Cookie**，如果是帮别人部署，让对方自己填凭据，截图别留账号密码，也别把带真实密码的命令到处乱发。

---

## 九、安装 curl，先在路由器上跑通单次认证

### 9.1 安装依赖

电脑 PowerShell 登录 OpenWrt SSH：

```powershell
ssh root@192.168.1.1
```

如果重刷后提示主机密钥变化，确认是因为自己刚重刷过系统再清理本地旧 `known_hosts` 记录，别盲目直接忽略告警。

进到路由器 SSH 后先检查包管理器和 `curl`：

```sh
command -v curl
command -v apk
```

OpenWrt `25.12.2` 默认用的是 **`apk`**（老版本 OpenWrt 用的是 `opkg`），初始镜像里是不带 `curl` 的。先确保路由器此刻已经手动认证在线能连外网，然后逐条安装并验证（千万别混用不同版本的软件源，也不要顺手执行全量包升级）：

```sh
apk update
apk add curl
curl --version
```

### 9.2 编写单次登录测试脚本

下面这段在路由器 SSH 里执行（**仅适用于上面第 8 节抓包验证过的接口**）。先创建受限目录存放凭据，再生成测试脚本（生成时不会立刻要密码，下一步运行才提示输入）：

```sh
mkdir -p /etc/campus-auth
chmod 700 /etc/campus-auth

cat > /root/campus-login-test.sh <<'EOF'
#!/bin/sh
umask 077

printf '校园网账号：'
IFS= read -r account
printf '校园网密码（输入时不显示）：'
IFS= read -r -s password
printf '\n'

printf '%s' "$account" > /etc/campus-auth/account
printf '%s' "$password" > /etc/campus-auth/password
unset account password

curl --noproxy '*' --connect-timeout 5 --max-time 15 \
  --silent --show-error \
  --get 'http://192.168.255.4/drcom/login' \
  --referer 'http://192.168.255.4/' \
  --data-urlencode 'callback=dr1023' \
  --data-urlencode 'DDDDD@/etc/campus-auth/account' \
  --data-urlencode 'upass@/etc/campus-auth/password' \
  --data-urlencode '0MKKey=123456' \
  --data-urlencode 'R1=0' \
  --data-urlencode 'R2=' \
  --data-urlencode 'R3=0' \
  --data-urlencode 'R6=0' \
  --data-urlencode 'para=00' \
  --data-urlencode 'v6ip=' \
  --data-urlencode 'terminal_type=1' \
  --data-urlencode 'lang=zh-cn' \
  --data-urlencode 'lang=zh' \
  --data-urlencode 'jsVersion=4.2' \
  --data-urlencode 'v=5404'
printf '\n'
EOF
```

接着在电脑浏览器里把校园网**注销**，回到 SSH 单独执行一次测试：

```sh
sh /root/campus-login-test.sh
```

按提示输入账号和密码（在本次 OpenWrt BusyBox `ash` 里实测 `read -s` 可用，输入不回显）。脚本里有几个关键细节顺手解释一下：
- 用 `--data-urlencode` 是为了正确转义密码里的空格、`&`、`@` 等特殊字符，直接拼字符串很容易把特殊字符当成参数分隔符导致认证失败。
- `DDDDD@/etc/campus-auth/account` 是 `curl`“从指定文件读取该参数值”的语法，**不是让你往账号里加 `@` 路径**；并且上面用 `printf '%s'` 写入文件，刻意不带末尾换行符，避免把换行一起发给认证服务器。
- **单次执行完一定要用手机实际打开网页确认能上网**——`curl` 返回 HTTP 200 只说明学校认证网关回了包，不代表里面业务字段一定认证成功（诊断时在本地终端看一眼 JSONP 返回字段即可，记录交付时记得抹掉敏感信息）。
- 另外要明白：`/etc/campus-auth/` 只是用 `700` 目录权限和 `umask 077` 限制访问，文件内容本身并未加密，任何拥有路由器 `root` 权限的人都能读到。

---

## 十、部署断网检测与开机自动恢复服务（procd）

单次 `curl` 登录跑通后，就可以直接上常驻守护服务了。本次的策略非常克制且稳定：
- 复用刚才验证通过的 `curl` 登录命令，抽出 `/usr/bin/campus-login`；
- 探活同时检查百度和腾讯两个 HTTPS 主页，只要任一个返回 `200` 就判为在线；
- **连续两轮**检测失败（间隔 10 秒复核一次，避免单次网络抖动误触发）才发起重登；如果尝试登录后还没恢复，等 **60 秒**再试。

### 10.1 创建登录命令、守护脚本与 init 服务

确认 `/root/campus-login-test.sh` 是上面完整测试通过的版本后，在路由器 SSH 执行：

```sh
{
  printf '#!/bin/sh\n'
  sed -n '/^curl /,$p' /root/campus-login-test.sh
} > /usr/bin/campus-login
chmod 700 /usr/bin/campus-login

cat > /usr/bin/campus-watch <<'EOF'
#!/bin/sh

online() {
  for url in https://www.baidu.com/ https://www.qq.com/; do
    code=$(curl --noproxy '*' -s \
      --connect-timeout 3 --max-time 6 \
      -o /dev/null -w '%{http_code}' "$url")
    [ "$code" = "200" ] && return 0
  done
  return 1
}

if [ "$1" = "check" ]; then
  if online; then
    echo "联网检测正常"
    exit 0
  else
    echo "联网检测失败，先不要启动服务"
    exit 1
  fi
fi

logger -t campus-auth "自动认证服务已启动"
failures=0
while :; do
  if online; then
    failures=0
    sleep 30
  else
    failures=$((failures + 1))
    if [ "$failures" -lt 2 ]; then
      sleep 10
      continue
    fi
    logger -t campus-auth "检测到断网，尝试认证"
    /usr/bin/campus-login >/dev/null 2>&1
    sleep 5
    if online; then
      logger -t campus-auth "网络已恢复"
      failures=0
      sleep 30
    else
      logger -t campus-auth "尚未恢复，60秒后重试"
      sleep 60
    fi
  fi
done
EOF
chmod 700 /usr/bin/campus-watch

cat > /etc/init.d/campus-auth <<'EOF'
#!/bin/sh /etc/rc.common
START=99
USE_PROCD=1

start_service() {
  procd_open_instance
  procd_set_param command /usr/bin/campus-watch
  procd_set_param respawn 3600 5 0
  procd_close_instance
}
EOF
chmod 755 /etc/init.d/campus-auth
```

这里由 OpenWrt 的 `procd` 接管守护进程：`respawn 3600 5 0` 会在进程意外退出后自动拉起；`START=99` 表示开机较晚阶段启动，即便当时 WAN 口 DHCP 还没完全就绪也没关系，`campus-watch` 的主循环会自己继续等待并触发认证。

### 10.2 语法与联网检查，再启用服务

先做语法检查和单次探活检查，**只要有一项报错就不要往下启动**：

```sh
sh -n /usr/bin/campus-login
sh -n /usr/bin/campus-watch
sh -n /etc/init.d/campus-auth
/usr/bin/campus-watch check
```

看到输出 `联网检测正常` 后，启用开机自启并启动服务，顺便看一眼日志：

```sh
/etc/init.d/campus-auth enable
/etc/init.d/campus-auth start
logread -e campus-auth
```

服务跑在路由器本地，**不依赖 Windows 电脑或 SSH 窗口一直开着**——关掉终端、合上电脑，路由器照样自己保活。

### 10.3 注销实测验收

在网页端主动点击**注销**，保持路由器通电和 WAN 网线连接，**不要去手动点登录**，观察大约一分钟（实际耗时受探测超时和调度周期影响）。正常情况下 `logread -e campus-auth` 里会依次打出这三句：

```text
自动认证服务已启动
检测到断网，尝试认证
网络已恢复
```

这次实测里我已经完整看到上述日志，并且从“尝试认证”到“网络已恢复”大约 6 秒就完成了自动恢复。如果没恢复则会打印 `尚未恢复，60秒后重试`；需要注意，外部探测网站抽风或 DNS 异常也可能触发探测失败，别单凭这一句日志就武断认定是学校把路由器踢下线了。

### 10.4 还差哪两项验收？（建议后续补做）

这次记录里还有两项当时没来得及在现场演示全流程，如果你要彻底验透或者帮别人交付，记得补上：

1. **断电/重启验收**：在允许短时断网时正常重启路由器，等 DHCP 和 Wi-Fi 起来后，直接看手机能不能上网、`/etc/init.d/campus-auth running` 和日志是否正常拉起。
2. **账号多设备超限恢复验收**：在授权且不影响他人的前提下，用同一账号把其他设备登到学校上限，确认路由器确实掉认证，再观察路由器能不能重新拿回在线、哪台设备被顶下线、会不会出现两边脚本/设备来回互踢。

**必须要讲透的机制边界**：路由器脚本只能重新发起一次合法的登录请求，**无权在学校认证服务器上抢设备优先级**。如果学校策略是上限满了直接拒绝新会话（而不是顶掉旧设备），那脚本重登也无能为力，只能去自服务平台注销其他设备；本脚本没有做“自动踢指定设备”的功能，而如果另一台设备也在自动重登，两边确实可能互相顶号争抢。

---

## 十一、当前方案的边界与后续可改进项

目前这套实现是“**双站点 HTTPS 探活 + 连续两轮失败触发 + 固定 60 秒重试间隔**”，**既不是指数退避，也没有直接去查学校认证服务器的在线状态接口**。把它的已知边界和对应建议整理在下面，方便后续迭代：

| 问题场景 | 当前行为 | 维护建议 |
|---|---|---|
| 两个检测网站都故障、跳转或限流 | 可能误判掉线 | 可改成受控探测服务，并校验准确响应内容 |
| 路由器系统时钟不准 / CA 证书异常 | HTTPS 检测可能失败 | 先查时间同步（NTP）和证书，不要随意关掉 TLS 校验 |
| 校园网 IPv6 独立放行 | 可能 IPv6 探测通了但 IPv4 认证已掉 | 若确认校园网存在此特性，实测后改为 `curl -4` 仅探测 IPv4 |
| 校园网在线上限满且拒绝新会话 | 间隔 60 秒反复尝试 | 核对账号同时在线上限及自服务平台注销流程 |
| 密码错误或账号被停用 | 无法恢复，仍持续按间隔重试 | 手动跑一次看本地响应；做产品化脚本应区分永久错误和临时错误 |
| 学校认证接口升级变更 | `/usr/bin/campus-login` 失效 | 重新抓真实登录请求，不要靠猜改参数 |
| WAN 网线松脱或上游停电 | 脚本怎么重登也修不好物理断网 | 先检查 `Carrier`、DHCP 租约和网线接头 |
| 正常在线运行期 | 每 30 秒请求 1～2 次 HTTPS 主页 | 存在极少量流量与 DNS/TLS 开销，不能宣称“完全零流量” |

---

## 十二、日常维护常用命令速查

### 查看日志与服务状态

```sh
logread -e campus-auth
/etc/init.d/campus-auth enabled
/etc/init.d/campus-auth running
/usr/bin/campus-watch check
```

小提示：`enabled` / `running` 这两个子命令会不会打印提示文字取决于具体的 `rc.common` 实现，紧跟一句 `echo $?` 看退出码最稳妥（`0` 代表已启用 / 正在运行）。另外 OpenWrt 系统日志默认可能是 **UTC 时间**（`UTC+8` 才是北京时间），别把 8 小时的时区差当成服务挂了没刷新。

### 启停与管理服务

```sh
/etc/init.d/campus-auth stop
/etc/init.d/campus-auth start
/etc/init.d/campus-auth restart
/etc/init.d/campus-auth disable
```

按实际需要挑单条执行，**不要把这四行整段复制进去当“状态检查”**；而且 `disable` 只取消下次开机自启，要立刻停掉进程必须运行 `stop`，千万别用直接 `rm` 文件代替 `stop`。

### 修改校园网账号或密码

为了防止 `campus-watch` 刚好在两个凭据文件写到一半时读到半截密码，**严格按下面顺序操作**：

```sh
/etc/init.d/campus-auth stop
sh /root/campus-login-test.sh
```

输完新账号新密码、确认手动认证成功且手机恢复上网后，再重新启动守护服务：

```sh
/etc/init.d/campus-auth start
```

这样 `/etc/campus-auth/` 下的凭据文件会被覆盖更新。只要登录接口本身没变，不需要重新生成 `/usr/bin/campus-login`；只有当学校接口参数变了，才需要改测试脚本、跑通验证、再用 `sed` 重新提取 `/usr/bin/campus-login`。

### 手动单次诊断登录

```sh
/usr/bin/campus-login
```

在本地终端直接看返回响应（执行前注意别跟其他设备名额打架，输出可能含个人账号信息，不要外泄）。

---

## 十三、OpenWrt 配置备份与后续系统升级

**原厂分区备份和 OpenWrt 配置备份是两码事。** 刷好并配置完后，务必把自建脚本也纳入 OpenWrt 的 `sysupgrade` 保留清单——如果只直接执行 `sysupgrade -b`，默认配置是不会帮你把 `/usr/bin/` 里的自建脚本全部自动打包进去的。

下面这一步属于补充加固步骤（我当时前面主流程结束后还没补这一步，强烈建议做完认证后顺手加上）：逐条去重把 5 个关键路径写进 `/etc/sysupgrade.conf` 并导出备份包：

```sh
touch /etc/sysupgrade.conf
for item in /etc/campus-auth/ /root/campus-login-test.sh /usr/bin/campus-login /usr/bin/campus-watch /etc/init.d/campus-auth; do
  grep -qxF "$item" /etc/sysupgrade.conf || printf '%s\n' "$item" >> /etc/sysupgrade.conf
done

sysupgrade -l
sysupgrade -b /tmp/campus-openwrt-backup.tar.gz
```

在 `sysupgrade -l` 的清单里亲眼看到上面几个脚本和 `/etc/campus-auth/` 都列出来了，再回到 Windows PowerShell 下载到本地（新版 OpenWrt 没带 `sftp-server` 时记得加 `-O`）：

**【Windows PowerShell】**

```powershell
$taskDir = Join-Path $env:USERPROFILE "redmi-ac2100-openwrt"
New-Item -ItemType Directory -Force -Path $taskDir | Out-Null
Set-Location $taskDir
scp -O root@192.168.1.1:/tmp/campus-openwrt-backup.tar.gz .
if ($LASTEXITCODE -ne 0) { throw "配置备份下载失败" }
```

这个 `.tar.gz` 备份包里**包含 Wi-Fi 密码和校园网账号密码**，只能自己（或对应设备主人）妥善保管，千万别当公开模板分享，更不要直接把甲的备份还原到乙的路由器上。

还有一个升级大坑必须提醒：**`sysupgrade` 配置备份只保留配置和脚本文本，不会保留你自己后来用 `apk add` 装的二进制包（比如 `curl`）！** 所以以后升级 OpenWrt 时：
1. 先走官方针对该型号的 `sysupgrade` 镜像升级（**切勿再套用首次安装时的 `mtd` 命令**）；
2. 升级完重启进来，检查 `curl` 还在不在、无线和认证正不正常；如果 `curl` 没了，先手动在网页端认证连上外网，再重新 `apk update && apk add curl`，最后恢复并验收 `campus-auth` 服务。

---

## 十四、常见故障速查表

| 现象 | 优先检查与处理动作 |
|---|---|
| 原厂 SSH 报 `Unknown error` 且目标不可达 | 查电脑是否真直连 LAN、网卡 IP、网线、是否开了 Wi-Fi 或 VPN 抢了路由；我这次重插一次网线就直接好了 |
| 网页能打开但 SSH 22 端口不通 | 页面可能是浏览器缓存；刷新确认能正常进后台，测试 TCP 22 连通性，再核对 JS 解锁请求是否真返回成功 |
| 提示 `ssh-rsa` 算法不支持 | 连原厂系统时加上文那两个 `-o ...=+ssh-rsa` 参数；刷完 OpenWrt 后直接用普通 `ssh` |
| Firefox 控制台找不到底部输入区 | 确认按的是网页控制台 **`Ctrl+Shift+K`**，不是全局浏览器控制台 `Ctrl+Shift+J` |
| 手输 `allow pasting` 后报 `SyntaxError` | 按 Firefox 当下实际弹窗/提示解除粘贴限制，不要把提示语当 JS 代码回车运行 |
| 报错 `console.error is not a function` | 路由器管理页或浏览器扩展可能改写了 `console`；本文脚本已改用 `alert` 弹窗提示结果与错误 |
| 运行解锁脚本后没出现设置密码弹窗 | 检查当前 URL 域名是不是 `192.168.31.1`、有没有拿到 `;stok=...`；本次踩过 `miwifi.com` 与硬编码 IP 不一致的坑 |
| 刷完 OpenWrt 后 `192.168.31.1` 打不开 | 正常现象，管理地址已经变成 `192.168.1.1`，重插网线刷新一下电脑 DHCP 租约 |
| 改完无线配置后连接突然断开 | 无线接口重启或者修改了 SSID/密码导致的正常断连；部署阶段优先插 LAN 网线管理 |
| WAN 口迟迟拿不到 IPv4 | 检查墙口是不是插在 WAN 口、有没有 `Carrier`、协议是不是 DHCP；先拿电脑直接插墙口验证能不能拿地址 |
| 能打开认证页但上不了互联网 | 未认证状态本身就能打开认证页，这不代表认证成功 |
| 抓包只有 `online_list` 没有 `login` | 先清日志再登录、确保开了“持久日志”，别等登录跳转完了才按快捷键打开网络面板 |
| `curl` 登录返回 HTTP 200 但还是上不了网 | 打印出返回的 JSONP 文本看具体错误码/字段，排查账号密码、在线设备上限或参数变动 |
| 日志反复提示“尚未恢复” | 逐层查 WAN 状态、检测网址、DNS 解析、路由器系统时间、CA 证书、手动 `campus-login` 返回值，**别反复重刷固件** |
| 改完校园网密码后自动认证失灵 | 按 `stop` → 重跑 `campus-login-test.sh` 填新密码 → 验证恢复 → `start` 的顺序处理 |
| 系统升级后脚本没了或报错找不到 `curl` | 查 `/etc/sysupgrade.conf` 清单和备份包还原状态，并联网重新 `apk add curl` |

附几个 Windows PowerShell 只读排障命令（根据当下是原厂还是 OpenWrt 选对应 IP，如果本地开了代理/VPN 影响内网段路由，先关掉再测）：

```powershell
ipconfig
Test-NetConnection 192.168.31.1 -Port 22
Test-NetConnection 192.168.1.1 -Port 22
```

万一刷写阶段真的报错或者重启起不来，**第一时间把错误输出和原厂备份保存好**，去查设备官方救砖流程，**千万别拿着本文直接往 `Bootloader` / `Factory` 回写，更别在不清楚分区布局的情况下乱敲网上找的救砖命令**。

---

## 十五、如果是帮人部署：交付验收与服务边界参考

写给需要帮朋友或接单做部署参考的完整收尾标准：

### 每台交付前建议全部过一遍的检查项

- 核对过型号、分区和官方固件来源与 SHA256；原厂备份已交给对方或妥善留档。
- OpenWrt 后台和 SSH 密码已交接；2.4GHz 和 5GHz Wi-Fi 均已加密且实测可连。
- WAN DHCP 正常，手机**关掉蜂窝数据**连 Wi-Fi 能正常浏览网页，另一台电脑插 LAN 口也能上网。
- 在对方实际常用的桌面、床位、厕所位置实测过信号和网页/视频体验（有明确带宽要求时再跑测速）。
- 实测过：手动注销自动恢复、正常断电/重启后开机自动认证、本人授权范围内的设备超限恢复测试。
- 完成 `sysupgrade.conf` 配置并导出备份包；把怎么改校园网密码、怎么停用服务、以后升级怎么恢复讲清楚。
- 留一份**不含任何密码**的交付记录单。

### 服务边界怎么定（别乱许愿）

可以拆开明确交付的内容包括：已刷好 OpenWrt 的路由器网络配置、原厂首次兼容性核对与刷机、特定校园网认证抓包适配与本机守护脚本、以及后续改密/接口变化/系统升级后的重新验收。

但**千万别承诺“万能破解校园网”“永远不掉线”“强制挤占他人名额”“无限设备突破校方限制”**——这套方案做的是在用户授权范围内让路由器稳定完成合法认证与自愈，最终效果依然取决于学校认证策略、接口变更和硬件本身。定价也建议自己先按同型号实测工时来估算，同一所学校的认证脚本结构可以复用，但每个人的账号、Wi-Fi 密码、原厂 `Factory` 无线校准和设备配置必须严格隔离管理，也不要留任何未告知对方的远程后门。

### 可直接复制的无凭据交付记录模板

```text
部署日期：
路由器型号 / 硬件版本：
原厂固件与分区确认：
OpenWrt 版本 / 镜像 SHA256：
管理地址：
WAN 接入方式：
无线名称与覆盖测试位置：
认证系统 / 登录路径（不含账号密码）：
自动恢复脚本版本：
手动登录 / 注销恢复 / 重启恢复 / 超限恢复结果：
原厂备份与配置备份交付位置：
客户已掌握密码修改与停用方法：
本单范围、未通过项目与维护约定：
```

---

## 官方参考与文档入口

- Redmi RM2100 支持、原厂解锁和首次安装：<https://openwrt.org/toh/xiaomi/xiaomi_redmi_router_ac2100>
- 固定版本 `25.12.2` 文件列表：<https://downloads.openwrt.org/releases/25.12.2/targets/ramips/mt7621/>
- 固定版本官方校验值：<https://downloads.openwrt.org/releases/25.12.2/targets/ramips/mt7621/sha256sums>
- `procd` 服务示例：<https://openwrt.org/docs/guide-developer/procd-init-script-example>
- `curl` 参数与 `@file` 读取说明：<https://curl.se/docs/manpage.html>
- OpenWrt 配置备份与恢复：<https://openwrt.org/docs/guide-user/troubleshooting/backup_restore>
- 升级保留清单源码：`sysupgrade.conf`：<https://git.openwrt.org/openwrt/openwrt/tree/package/base-files/files/etc/sysupgrade.conf>

（以上官方链接用于说明设备支持、工具链与 OpenWrt 服务机制；国科大南京学院的具体 Dr.COM 接口与参数来自本次现场抓包与登录实测，不代表官方通用协议保证。）
