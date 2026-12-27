# 机械革命翼龙 15 Pro 2024 黑苹果适配记录

MECHREVO Yilong 15 Pro · GM5HG7A · Ryzen 7 8845H · RTX 4070 Laptop · MT7922

**首个实机基线：2026-12-26。**

**实测环境**为 macOS Tahoe 26.7.5（25G450），Darwin 25.6.0 x86_64，OpenCore 1.0.9 DEBUG，SMBIOS 使用 MacBookPro16,2，与 Windows 双硬盘独立引导。内屏图形加速、亮度调节、无线联网和蓝牙开启已在本机验证。2026-12-27 补测确认，主账户可通过[隔空投送](#mt7922-隔空投送双向实测)与 iPad 双向传文件。ChatGPT 已通过系统弹窗获得麦克风权限，其他应用仍需分别验证。

这是针对一台机器的配置与诊断记录。仓库仅提供原创文档。蓝牙测试依赖两个本地构建，公开发行版能否达到相同结果尚未验证。已有可启动 EFI 的读者可按下文逐项对照，无法从本仓库直接生成同等 EFI。

**English summary.** On this GM5HG7A running Tahoe 25G450, the RTX 4070 Laptop drove the internal panel with Metal 4. Wi-Fi worked. With AirportMtkWlan 2.4.8, the original macOS account received two photos from an iPad and sent a file back after an AirDrop code exchange in a separate local user session. Persistence across reboots remains untested. A local XHC0 routing change brought Bluetooth firmware replies from 1/2 to 2150/2150 in one boot comparison. Bluetooth powered on. Pairing, USB audio and camera streaming remain unverified. ChatGPT obtained microphone consent after a separate two-stage change. This repository contains documentation only.

## 硬件与兼容性

| 部件 | 本机配置 | 验证范围 |
|---|---|---|
| 处理器与内存 | Ryzen 7 8845H，8 核 16 线程，32 GiB | 可进入桌面，未测长时间满载与待机功耗 |
| 独显与内屏 | RTX 4070 Laptop 8 GB，2560 × 1600，240 Hz | Metal 4，桌面流畅，亮度可调，系统显示设置已切换至 240 Hz。外接显示器、核显及混合切换待测 |
| 核显 | AMD Radeon 780M | 存在，当前采用独显模式；核显加速未经验证 |
| 存储与引导 | 1 TB Kingston NVMe（macOS）与独立 2 TB Windows 硬盘 | 两套系统分别采用自己的 EFI；macOS 已脱离启动 U 盘启动 |
| Wi-Fi | MediaTek MT7922 | 已联网，已与 iPad 双向实测隔空投送。重启后能否保持、接力功能待测 |
| 蓝牙 | MT7922，USB 13D3:3585，XHC0 HS05 | 固件加载完成，系统显示 SRS_7922、On，实机可开启。配对、音频、重连待测 |
| 有线网络 | RealtekRTL8111 | 驱动已加载，未做插线和吞吐测试 |
| 内置音频 | Senary SN6140（14F1:1F87），NMXAudio 1.0.0 | 输出正常，Internal Analog 有输入信号。应用授权见下文 |
| 触控板 | UNIW0001，093A:0255，I²C HID | 三指手势实测正常；切至 GPIO 中断后，用户初步确认抬手再点的光标漂移消失。长期手势、拖动与唤醒待复测 |
| 内置摄像头 | 04F2:B7DD，XHC0 HS03 | 已枚举。改动前后均有 EP0 管道停滞记录，未验证画面 |
| 电池 | VirtualSMC 与 SMCBatteryManager | 能识别外接电源和充电。曾出现电量读数异常下降，精度及实际续航待核实 |
| 电源管理与外设 | 睡眠唤醒、USB 音频、扩展坞 | 待测，尤其关注唤醒后的蓝牙和等时传输 |

## EFI 组成

以下按最终配置的启用顺序分组。磁盘上留存的禁用驱动不计入运行组合。版本号来自本机清单和加载记录，不表示上游最新版本。

| Kernel → Add 顺序 | 组件与版本 |
|---|---|
| 1–3 | Lilu 1.7.3 → XHCILagFix 0.1.1（本地）→ NMTrust 1.0.0 |
| 4–9 | AppleMCEReporterDisabler 1.2 → BrightnessKeys 1.0.4 → ECEnabler 1.0.6 → NVMeFix 1.1.4 → RealtekRTL8111 2.4.2 → RestrictEvents 1.1.7 |
| 10–12 | VirtualSMC、SMCBatteryManager、SMCLightSensor，均为 1.3.9 |
| 13–14 | USBToolBox 1.2.0 → UTBMap 1.1，禁用 UTBDefault |
| 15–19 | VoodooI2CServices → VoodooGPIO 1.1 → VoodooI2C 2.9.1 → VoodooInput 1.1.7 → VoodooI2CHID |
| 20–23 | VoodooPS2Controller 2.3.8 → PS2Keyboard → PS2Mouse → WhateverGreen 1.7.2 |
| 24–26 | AirportMtkWlan 2.4.8（首测 2.4.7）→ AirportMtkBtFw 2.4.4d4（本地诊断版）→ AirportMtkBtPatcher 2.4.4 |

- ACPI 启用 SSDT-EC、PLUG-ALT、USB-Reset、USBX、XOSI、ALIBFix。核对固件中的 _OSI → XOSI、ALIB → XLIB 重命名与对应 SSDT。无线设备的 _DSM 依赖本机路径，需按目标机器的 ACPI 表重新检查。
- UEFI 加载 apfs_aligned、HfsPlus、OpenCanopy、OpenRuntime、ResetNvramEntry。存在重置入口并不要求安装时清空 NVRAM。
- 显卡使用 [NullMoth 3.4.1](https://github.com/nullmoth/nvidia-macos-driver/releases/tag/v3.4.1)。实测 NVRM、NVAccel、NVRMFB、NVRMAGDC 均已加载。该组组件与上表的 OpenCore 注入项分开核对。
- 基础配置参考 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases)、[AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) 与 [Lilu](https://github.com/acidanthera/Lilu)。按目标系统和物理核心数核对 AMD 补丁适用范围。

## 按模块复现

### 1. 先建立可回退的启动环境

1. 确认主板代号、处理器、USB 控制器和无线设备 ID。相同商品名可能有不同批次。保留可以单独启动的备用介质，并先试启动一次。
2. 离线备份原 EFI 和 Windows 引导目录，保存文件清单与校验值。按磁盘型号、分区类型、容量、起始偏移与 FAT32 卷标识交叉确认目标 ESP。本机曾遇到 GPT 标识重复，单看一个标识可能选错分区。
3. 在备用介质上准备同版本 OpenCore、匹配的 AMD 补丁、自行生成的机型身份和本机 ACPI。每轮只更换一组有关联的项目，记录差异。用配套的 ocvalidate 检查 config.plist，核对每个启用项的文件、依赖与顺序。
4. 先确认基础启动、键盘、存储及备用入口可用，再依次验证 USB、图形、网络和应用权限。配置校验通过仍需实机启动。保留 Windows 引导文件和原有可用入口。

### 2. USB 映射与触控板

用 [USBToolBox](https://github.com/USBToolBox/tool) 在自己的机器上逐口测试 USB 2、USB 3 和内建设备，生成独立的 UTBMap。下表括号内依次为十进制端口号和 UsbConnector 值。控制器之间的同名端口互相独立。

| 控制器 | 本机启用端口 |
|---|---|
| XHC0 | HS01 (1, 3)、HS02 (2, 3)、HS03 (3, 255)、HS04 (4, 255)、HS05 (5, 255)、SS01 (6, 3)、SS02 (7, 3) |
| XHC1 | HS01 (1, 255)、SS01 (2, 255) |
| XHC3 | HS01 (1, 9)、SS01 (2, 9) |
| XHC4 | HS01 (1, 3)、SS01 (2, 3) |

确认 HS03 摄像头和 HS05 蓝牙都位于 XHC0，且内建类型为 255。端口表只记录映射，不能据此推断每个实体插座都已通过测试。Windows 中背部 Type-C（XHC3 第二个端口）的正反插均实测 SuperSpeed，macOS 仍需完整复验。

触控板使用 [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) 与 VoodooI2CHID。先在 IORegistry 确认 AMDI0030 GPIO 控制器匹配，再沿 I²C 设备树检查 UNIW0001 和 HID 服务。避免多套 VoodooInput 同时启用。早期用轮询验证了手势，最终启动参数已移除 `-vi2c-force-polling`，macOS 日志确认 GPIO 中断模式，用户初步反馈光标不再突然跳走。建议继续检查活动时中断计数和唤醒后手势。

### 3. 独显、亮度与局部启动参数

下表记录本机 NVRAM → Add → boot-args 中的相关片段，供逐项比对。请依据自己的驱动版本决定取舍，避免整行覆盖。

| 用途 | 本机片段 |
|---|---|
| 显示与加速 | `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth gfxrst=4` |
| 背光 | `nvrmacpibl=1` |
| 平台与 PCI | `revpatch=sbvmm npci=0x3000` |
| 蓝牙 | `bt_pcie_srs=1 bt-transport-override=0` |
| 调试 | `debug=0x100 keepsyms=1 -v` |

按官方版本说明安装显卡组件。重启后同时检查显存、Metal、内屏分辨率、实际窗口动画和亮度变化。本机背光组合包含 BrightnessKeys 与本地背光服务，未单独验证某个参数的作用。仅出现亮度浮层不足以证明面板亮度实际改变。

蓝牙另在 NVRAM → Delete 列出 `bluetoothInternalControllerInfo` 和 `bluetoothExternalDongleFailed`，Add 中分别使用 14 字节和 1 字节全零 Data。保留自己的原值备份，避免把这组设置当成解决 USB 延迟的充分条件。

## MT7922 蓝牙为何卡在 2.048 秒

### 从固件分包追到控制器

[AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan/releases) 的 Wi-Fi 能联网时，蓝牙仍可能在 USB 上等待 WMT 固件应答。本机 USB ID 为 13D3:3585，驱动内部对应 3568 映射。最初将分包载荷从 250 调到 240 字节，短暂改善后仍能复现失败。

本地 Fw 2.4.4d4 基于 2.4.4，保留 240 字节载荷，不重试 BTSYS 复位。WMT 应答使用 10 秒总超时，成功返回但内容为空时才重新提交读取。仅使用 d4 时，连正常完成和空读都经常耗时约 2048 ms。同一控制器上的摄像头枚举也慢。

14 位 MFINDEX 每隔 2¹⁴ × 125 µs = 2.048 秒回绕一次。这个周期与观测相符，提示次级事件环的完成事件可能没有得到及时处理。空闲中断计数本身不能证明中断失效。本次没有直接捕获硬件事件环，具体 MSI 故障机制仍属推断。

### 本地改动的边界

本机使用基于上游 0.1.0 预发布版的 **XHCILagFix 0.1.1 本地版**。仅在匹配 25G450 和 XHC0（1022:15B9）时启用，将控制、批量和中断等非等时传输的完成目标指向 Interrupter 0（事件环 0），并处理设备级 Slot 默认目标。作用范围包括摄像头的控制传输，超出 HS05 单个端口。未接管等时传输，未增加常驻轮询。

参见[本机报告 XHCILagFix #5](https://github.com/hbyonly1/XHCILagFix/issues/5)、[上游 #3 的摄像头与 USB 音频讨论](https://github.com/hbyonly1/XHCILagFix/issues/3)及 [GA403 #9](https://github.com/thanhnndev/ga403wm-hackintosh/issues/9)。不同系统构建和机型的等时传输表现可能不同。升级前先停用未经新版本验证的本地插件，重新核对控制器与系统兼容性。

### 同一台机器的两次启动

两轮都使用 d4。第二轮仅增加 XHCILagFix 文件及对应 Kernel → Add 项。对照发生在下文 NMTrust 改动之前。

| 测量项 | d4 基线 | d4 + 本地 XHCILagFix |
|---|---:|---:|
| HS05 上电记录至枚举 | 20.479 s | 0.189 s |
| HS03 上电记录至枚举 | 16.383 s | 0.341 s |
| 内核启动至桌面就绪 | 71.43 s | 28.18 s |
| WMT 应答数 / 命令数 | 1 / 2 | 2150 / 2150 |
| FirmwareLoaded | No | Yes |
| 固件阶段 | wmt-event 失败 | ok，错误数 0 |

桌面就绪以 kern.boottime 到 ContinueAfterDesktopReady 计，提前约 43.25 秒，不含 BIOS 和 OpenCore。每组只有一次启动，不能将差值全部归因于插件。第 2145–2148 次命令的 OUT 为 499 µs，IN 为 372–375 µs。最后一条命令经过 84 次空读后才收到有效应答，整个接收循环耗时 73.587 ms。验收时应核对完整应答数、固件状态和系统开关，不能只看插件已激活。

## MT7922 隔空投送双向实测

**2026-12-27，主账户双向传输成功。** Mac 保持「仅限联系人」，先后收到 iPad 发来的两张照片。随后从 Mac 回传文件，iPad 也成功接收。

### 从单向可用到双向传输

Wi-Fi 驱动从 2.4.7 升级到 [AirportMtkWlan 2.4.8](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.8) 的 Tahoe AWDL 版本，蓝牙组件保持上表版本。单独升级后问题仍在。两端恢复可见后，Mac 可以发给 iPad，反向却一直显示「等待中」直到超时。iPad 能在「我的设备」中列出 Mac，但发送端日志提示没有可用的发送端点，Mac 同期也没有收到文件请求。

在同一次开机中做了以下对照，期间没有更改 EFI、SMBIOS、ROM、驱动或网络设置。

1. 新建本地普通用户，跳过 Apple 账户登录。在访达按 `⇧⌘R` 打开隔空投送，接收范围选「所有人」。
2. 从 iPad 发起投送，在 iPad 输入 Mac 显示的隔空投送代码。临时用户两次接收并完成导入。
3. 切回原登录账户，保持「仅限联系人」，用同一台 iPad 验证收发两个方向。

### 怎样判断是否恢复

| 阶段 | 本机观察 |
|---|---|
| 失败时 | 蓝牙发现和 Bonjour 就绪，iPad 能选中 Mac，传输请求未到达 |
| 主账户接收 | 两次都通过发送方身份验证，经 `awdl0` 收到 `ASK` 和 `UPLOAD`，收齐数据并完成导入 |
| 主账户回传 | 经 `awdl0` 上的 QUIC/UDP 发送，收到 `UPLOAD` 回执，iPad 实际收到文件 |

切回主账户后，系统仍记录了 `IDSPseudonymErrorDomain Code=400`（`Invalid URI`），随后双向传输成功。仅凭这条警告无法判定隔空投送不可用，也没有证据表明本机需要更换三码。

这轮测试同时发生了代码配对、用户会话重建和接收服务重新发布，尚无法确定哪一步起了决定性作用。复现时建议使用无隐私的小文件，测试后恢复原接收范围。重启后能否保持、睡眠唤醒后的稳定性及大文件传输仍待验证。

## 麦克风授权与 NMTrust 两阶段迁移

先检查声音设置中的输入电平。本机有效输入为 **Internal Analog**，选到 Right Analog 时结果不对。输入有信号、系统弹出授权框、应用实际收到声音是三项独立检查。

此前多个应用无法申请麦克风权限。TCC 记录显示平台二进制标记与 Apple 签名条件不匹配，系统拒绝弹窗。为保留显卡加速，先核对 [NullMoth 官方安装逻辑](https://github.com/nullmoth/1401/blob/v3.4.1/mac/Resources/nullmoth-setup.sh)和本机 16 项显卡文件，全部匹配后再分两次启动。

1. **先验证 NMTrust。** 在 Lilu 之后启用 NMTrust 1.0.0，第一轮保留原签名相关设置。重启后检查 `sysctl debug.nmtrust_routed debug.nmtrust_hashes debug.nmtrust_allowed debug.nvaccelfb`。本机依次为 2、16、298、1，Metal 4 与蓝牙正常。allowed 是显卡文件放行计数，会随运行变化。若路由、哈希、放行或加速异常，先停在这一阶段。
2. **再恢复授权路径。** 确认其他组件（如 OCLP 补丁）不依赖原设置后，禁用 AMFIPass 1.4.1，从 boot-args **移除** `amfi_get_out_of_my_way=0x1`、`amfi=0x80` 和 `ipc_control_port_options=0`。本机已有 NVRAM → Delete 中的 boot-args 项。重启后核对生效参数和加载列表。遗留的 `-amfipassbeta` 不代表 AMFIPass 已加载，无需为复现添加。SIP 仍为定制状态，未验证完全恢复默认安全设置。

第二轮确认 AMFIPass 未加载，显卡加速保持正常，蓝牙仍为 2150/2150。ChatGPT 从权限未知进入正常弹窗，用户允许后系统记录了用户同意，实机确认麦克风可用。未直接修改 TCC 数据库。多项设置同时改变，无法归因于单个参数。

**其他应用仍待验证。** 完全退出再打开应用，主动发起语音输入，检查系统设置 → 隐私与安全性 → 麦克风，再验证实际录音或转写。分别记录无弹窗、明确被拒、已授权但无声三种情况。不要把一个应用的授权结果推广到其他应用。

## 回退与后续验收

- 启动异常时使用已试启动的备用介质进入系统，再确认目标分区并备份失败版本。成套恢复上一个可用的 OC 配置、驱动和 ACPI，核对清单后再启动。避免覆盖 Windows 引导目录。
- USB 回退时同步撤销插件文件与对应 Add 项，保留已验证的端口映射。恢复后蓝牙等待问题可能重现。
- 权限迁移异常时按阶段恢复对应快照。第一阶段快照可能重新触发授权故障。显卡系统组件若已改变，还需按官方说明恢复对应版本，单独恢复 EFI 无法还原系统卷。
- 后续优先做多次冷启动和热重启、蓝牙配对与耳机重连、摄像头连续预览、USB 音频播放与录音、睡眠唤醒、触控板拖动、外屏和电池续航测试。系统更新后重新记录系统构建号与各模块版本。

## 发布范围

仅提供适配思路、局部配置字段和测量摘要。未附完整 EFI、ACPI 文件、驱动、固件、私有源码、补丁、内核结构偏移或原始日志。XHCILagFix 本地版和 d4 诊断版的版本号仅用于识别测试条件。NullMoth 组件请从官方来源获取。各第三方项目遵循各自的许可与分发条件。
