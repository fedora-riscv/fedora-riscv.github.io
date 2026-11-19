---
title: 在 K3 Pico-ITX 上刷写 Fedora 45
date: 2026-11-19
tags:
  - RISC-V
  - Fedora
  - K3
---

SpacemiT K3 Pico-ITX 是一块挺有意思的 RISC-V 小板：8 核 K3、RVA23、板载 UFS、双 Type-C，还带一个 10G SFP+。Fedora-V Force 已经给它出了 Fedora 45 的板级镜像，这篇记录我在真板子上把它刷进去的完整过程：下载刷机包、进刷机模式、用 fastboot 刷写、冷启动和第一次开机设置。

文中用到的镜像是 2026-11-18 的 Fedora 45 GNOME 正式版本，刷机包是配套转换好的 17 文件包（约 2.0 GiB），命令在真板子上跑过。

> 刷机会同时重写板上的 SPI-NOR 固件和整块 UFS，UFS 上原有数据会全部丢失。动手前先确认盘上的东西不要了，或者已经备份。

## 这块板子和这次用的镜像

K3 Pico-ITX 的主要规格：

- SoC：SpacemiT K3，8 核，2.4 GHz，RVA23
- 内存：16 GB / 32 GB LPDDR5
- 存储：128 GB / 256 GB UFS 2.2
- 接口：全功能 Type-C（PD、DP、USB 3）、DRD Type-C（烧录口）、千兆 RJ45、10G SFP+、eDP、M.2 M-Key/B-Key、UART 调试排针

本文使用的是 Fedora-V Force 在 2026-11-18 构建并发布的 Fedora 45 GNOME 镜像：

- 镜像文件名里的 `20261118215023` 是构建时间戳
- 桌面是 GNOME，启动器是 grub2，内核是 SpacemiT BSP 的 `6.18.3+`
- 这一版**没有带 LibreOffice**：f45 仓库的 LibreOffice/poppler soname 断链还在修复，等修好后会再出带 LibreOffice 的版本
- 镜像默认只有 `root` 用户，密码是 `riscv`，印在镜像的 issue 里
- 镜像内置了 `GSK_RENDERER=gl`（原因见文末「已知限制」），开机向导和 GTK4 应用可以正常显示

发布目录里同时有原始 `.raw.gz` 和转换好的刷机包。刷机不能用 raw 镜像直接 dd（原因见下一节），所以本文直接使用官方提供的转换包。

## 为什么不能直接 dd

最直觉的做法是把 raw 镜像 `dd` 到 UFS，但在 K3 Pico-ITX 上这条路走不通，原因有三个：

1. **扇区大小不一样**。镜像是 512 字节扇区的 GPT 磁盘，板载 UFS 的逻辑扇区是 4096 字节。镜像是 3 个分区从 34 号扇区开始排的，按 4K 扇区解释整张表就错位了。
2. **分区名和板级固件对不上**。镜像的分区名是 `efi` / `boot` / `rootfs`，而 K3 的启动固件按自己的规则找 `ESP` / `bootfs` / `rootfs`，还会在磁盘最前面保留 12 MiB 作为隐藏固件区。
3. **NOR 上还有六块固件**。板的 SPI-NOR 上存着 `bootinfo`、`fsbl`、`env`、`esos`、`opensbi`、`uboot` 六块内容，这些不在 GPT 镜像里，但启动链的每一环都要用它们。

所以官方提供一个刷机包：包里的两份分区表告诉刷机工具把哪些文件写到 NOR 的哪个偏移、把哪些文件写到 UFS 的哪个分区。K3 的启动链是这样的：

```text
BootROM → FSBL (U-Boot SPL) → ESOS (power-management core)
                            └→ OpenSBI → EDK2 UEFI → GRUB → Linux
```

这里有个容易误解的地方：包里的 `u-boot.itb` **不是**运行时的固件。刷机时它被下载到内存里跑起来，充当一个临时的 fastboot 服务端，负责接收后续所有写入命令；刷完重启后就没了。真正留在 NOR 里、负责启动系统的是 `edk2.itb`。

## 准备的东西

硬件：

- K3 Pico-ITX 板子（记得装散热器）
- 电源：ATX 2-pin 12 V @ 5 A 以上，或者支持 20 V / 3.25 A 以上的 Type-C PD 电源
- 一根**能传数据**的 Type-C 线（很多充电线只有供电线芯，刷机会认不到设备）
- USB-TTL 串口线（3.3 V），接板子的 TX / RX / GND 排针——不是必须，但强烈建议接上，刷机过程有没有输出全靠它
- 显示器（DP 或 eDP）和键盘鼠标，可选

主机：

- Linux 最省事，Fedora 上装 `android-tools` 就带 `fastboot`；Windows 用官方的 Titantools 图形工具
- 主机要留出 10 GB 以上的空闲空间，刷机工具需要先解压 16 GB 左右的分区镜像

## 下载刷机包并校验

刷机包放在 Fedora-V Force 的正式发布目录里，文件名和镜像同名：

```bash
curl -LO https://openkoji.iscas.ac.cn/pub/dist-repos/releases/45/Spins-nonfree/riscv64/images/SpacemiT-K3/SpacemiT-Pico-ITX/Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz
curl -LO https://openkoji.iscas.ac.cn/pub/dist-repos/releases/45/Spins-nonfree/riscv64/images/SpacemiT-K3/SpacemiT-Pico-ITX/Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz.sha256
sha256sum -c Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz.sha256
```

包的大小是 2,146,747,011 字节，SHA-256 是 `f47de970de14f6d91a09d20bdc28706565ed57293aa2861e4b9e87b0e11efa3c`。校验通过后解压：

```bash
tar xzf Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz
cd Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX
ls
```

解压出来是这样：

```text
bootfs.ext4   ec.bin     env.bin     fastboot.yaml   fw_dynamic.itb   partition_flash.json   rootfs.ext4
edk2.itb      esos.itb   esp.vfat    factory/        partition_4M.json   partition_universal.json   u-boot.itb

$ ls factory
FSBL.bin  bootinfo_block.bin  bootinfo_spinand.bin  bootinfo_spinor.bin
```

## 包里每个文件是做什么的

| 文件 | 作用 |
|------|------|
| `fastboot.yaml` | 刷机流程定义，Titantools 和命令行都按它执行 |
| `partition_4M.json` | SPI-NOR（4 MiB）分区表：bootinfo / fsbl / env / esos / opensbi / uboot |
| `partition_universal.json` | UFS 的 GPT 分区表：前面 6 个隐藏固件分区，后面 ESP / bootfs / rootfs |
| `esp.vfat` | EFI 系统分区镜像，里面有 EFI 引导程序和 GRUB |
| `bootfs.ext4` | `/boot` 分区，放内核、initramfs、设备树和 GRUB 配置 |
| `rootfs.ext4` | 根文件系统，15 GiB |
| `edk2.itb` | EDK2 UEFI 固件，写到 NOR 的 uboot 分区，负责运行时的 UEFI 启动 |
| `u-boot.itb` | 只在刷机时载入内存的 fastboot 服务端，不会被持久化 |
| `factory/FSBL.bin` | SPL 引导阶段，初始化 DRAM 和时钟 |
| `factory/bootinfo_spinor.bin` | NOR 的 bootinfo，告诉 BootROM 去哪里加载 FSBL |
| `factory/bootinfo_block.bin` | UFS 启动时用的 bootinfo |
| `factory/bootinfo_spinand.bin` | SPI-NAND 变体的 bootinfo |
| `env.bin` | U-Boot 环境变量，和 FSBL 必须配套 |
| `esos.itb` | ESOS 固件，跑在电源管理核和实时核上 |
| `fw_dynamic.itb` | OpenSBI 固件 |
| `ec.bin` | 板载 EC（电源管理）固件，刷机包默认不刷它 |
| `partition_flash.json` | 官方 Bianbu 包里的全量模板，这套流程用不到 |

一个经验：**NOR 和 UFS 一定整套刷**。`env.bin`、`esos.itb`、`fw_dynamic.itb`、`FSBL.bin` 之间是有配套关系的，只刷其中一块很容易开机报 `### ERROR ### Please RESET the board ###`，或者卡在 FSBL。

## 进入刷机模式

K3 Pico-ITX 的按键和接口布局：板子左上角是 `PWR` 电源键、`FDL` 烧录键、`RST` 复位键；左下角是 `TX RX GND` 串口排针、ATX 供电口和两个 Type-C。其中标着 **烧录口** 的那个 Type-C（DRD，不供电）接主机，另一个全功能 Type-C 负责供电和显示。

刷机模式有两种进法，效果一样。

**情况一：板子没上电**

1. 按住 `FDL` 烧录键
2. 插上电源（Type-C PD 或 ATX）
3. 松开 `FDL` 键
4. 用 Type-C 数据线把烧录口接到主机

**情况二：板子已经在上电运行**

1. 按住 `FDL` 烧录键
2. 短按一下 `RST` 复位键
3. 松开 `FDL` 键
4. 用 Type-C 数据线把烧录口接到主机

接好之后，主机应该能发现一个新 USB 设备。用 `lsusb` 能看到 SpacemiT 的下载设备，`fastboot devices` 也会列出它。如果没反应，优先换一根数据线、换主机的 USB 口，再检查是不是插错了 Type-C 口——烧录口是那个**不能给板子供电**的口。

串口接法：USB-TTL 的 GND 接板子 GND，TX 接板子的 RX，RX 接板子的 TX，串口参数 115200 8N1。刷机阶段串口会打印 BootROM 和 FSBL 的日志，后面排查问题主要靠它。

## 方法一：Titantools 图形化刷机

Windows 用户或者不想敲命令的话，用 SpacemiT 官方的 Titantools 最省事：

1. 从 SpacemiT 官网的工具页面下载对应版本：Windows 版是一个安装包，Linux 版是一个 AppImage。Linux 上如果提示缺 `libfuse.so.2`，装一下 `libfuse2`。
2. 板子按上面的步骤进刷机模式，用烧录口连到主机。
3. 打开 Titantools，进入 **Development Tools** 页面，选择 **USB Download**。
4. 点 **Scan Device**，列表里会出现在线的板子，选中它。
5. 选刷机包：**Local File** 选刚下载的 `.tar.gz`，或者 **Local Dir** 选解压出来的目录。工具会先解压文件，这一步要等一会儿。
6. 点 **Start Flashing**，等进度条走完。
7. 刷完后工具会提示完成，重新给板子上电。

Titantools 读的就是包里的 `fastboot.yaml`：它会先问板子的 `version-brom`，再按 `mtd-size` 和 `blk-size` 选 `partition_4M.json` 和 `partition_universal.json`，然后逐个分区写入。所以流程和下面的命令行方式是一回事，只是工具替你完成了。

## 方法二：fastboot 命令行（Linux）

Linux 主机上可以直接用 `fastboot`。Fedora 装：

```bash
sudo dnf install android-tools
```

Debian / Ubuntu 装：

```bash
sudo apt install fastboot
```

macOS 可以用 `brew install android-platform-tools`，不过 USB 设备直通不一定顺利，建议直接用 Linux 或 Linux 虚拟机。

板子进刷机模式、接好烧录口之后，解压刷机包并进入目录，然后按顺序执行下面的命令：

```bash
# 0) Make sure the board is detected
fastboot devices

# 1) BootROM -> FSBL (U-Boot SPL): download to RAM and run
fastboot stage factory/FSBL.bin
fastboot continue
sleep 10

# 2) FSBL -> U-Boot (the RAM fastboot server)
fastboot stage u-boot.itb
fastboot continue
sleep 2

# 3) Optional: update the EC firmware. Skip this if unsure
# fastboot stage ec.bin
# fastboot oem ec:flash

# 4) Write SPI-NOR: partition table + six firmware blobs
fastboot flash mtd partition_4M.json
fastboot flash bootinfo factory/bootinfo_spinor.bin
fastboot flash fsbl factory/FSBL.bin
fastboot flash env env.bin
fastboot flash esos esos.itb
fastboot flash opensbi fw_dynamic.itb
fastboot flash uboot edk2.itb

# 5) Rebuild the UFS GPT, then write the three system partitions
fastboot flash gpt partition_universal.json
fastboot flash ESP esp.vfat
fastboot flash bootfs bootfs.ext4
fastboot flash rootfs rootfs.ext4

# 6) Reboot
fastboot reboot
```

几个细节：

- 第一步 `fastboot stage` 用的是 BootROM 自带的 fastboot 实现，把 FSBL 下载到内存后 `continue` 启动它。执行完 `continue` 后设备会重新枚举一次，等 10 秒再执行下一步。
- 第二步同样是把 `u-boot.itb` 下载到内存运行，之后所有 `flash` 命令都由它执行。
- `fastboot flash mtd partition_4M.json` 写的是 NOR 的分区表，后面六条分别写六块固件，其中 `uboot` 槽写的是 `edk2.itb`。
- `fastboot flash gpt partition_universal.json` 会重建 UFS 的 GPT，原来盘上的分区表和数据在这一步就没了。
- 整个流程大约几分钟到十几分钟，取决于主机 USB 速度和 UFS 写入速度。中途不要拔线。

如果不想一条条敲，可以把上面的命令保存成 `flash.sh`，加个确认提示再执行。刷机包里的 `fastboot.yaml` 就是这套流程的原始定义，出问题时可以对照着看每一步。

## 刷完之后：断电、上电、第一次开机

刷机脚本最后一条是 `fastboot reboot`，但**不要就这样让它热启动**。刷完先彻底断电：拔掉 Type-C PD 和 ATX 供电，等几秒，再重新上电。K3 的 DDR 初始化有一段快速启动缓存，热复位可能沿用旧固件留下的状态，新的 SPL 或 EDK2 会挂在很早期。这一点在多次刷写里都踩过，务必冷启动一次。

冷启动后接上串口，应该能看到这样的启动顺序：

1. BootROM / FSBL 的早期打印
2. OpenSBI
3. EDK2 UEFI（TianoCore）
4. GRUB 菜单
5. Linux 内核启动，最后到 GDM

第一次启动会做初始化，比平时慢一些，耐心等几分钟。如果想要进 UEFI 设置，在开机 3 秒内按 `F2`；GRUB 菜单会显示 Fedora 的启动项。

登录：

- 串口控制台或者文本控制台：用户名 `root`，密码 `riscv`。密码印在镜像的 issue 里，是公开的默认值，进去之后马上改掉。
- 图形界面：这一版镜像里默认只有 root 账号。建议先在串口或者本地文本控制台（接显示器时按 `Ctrl+Alt+F3` 可以切到文本终端）建一个普通用户：

```bash
useradd -m -G wheel -s /bin/bash yourname
passwd yourname
```

然后就可以用这个账号登录 GDM 了。另外注意 Fedora 默认禁止 root 通过密码 SSH 登录，普通用户加进 `wheel` 组之后 `sudo` 是正常的。

第一次进系统后，把根分区扩到整块 UFS。刷机时固件重建的 GPT 里，rootfs 分区已经占了整块盘，但文件系统还是镜像里的 15 GiB，扩一下就好：

```bash
sudo resize2fs /dev/sda3
df -h /
```

UFS 在系统里是 `/dev/sda`，根分区是 `/dev/sda3`。扩完能看到根分区变成 100 GB 以上。顺便确认下系统版本和内核：

```bash
uname -r
cat /etc/os-release | head -3
nproc
```

风扇如果太吵，可以把它调低一点（数值越小转速越低）：

```bash
echo 100 | sudo tee /sys/devices/platform/pwm-fan/hwmon/hwmon*/pwm1
```

要持久化的话，写成 systemd oneshot 服务即可。

## 常见问题

**`fastboot devices` 是空的，Titantools 也 Scan 不到设备**

先检查刷机模式有没有真的进：断电法要按住 FDL 再上电，已经通电的板子要按住 FDL 再短按 RST。然后确认数据线插在**烧录口**（DRD Type-C，不供电的那个），而不是全功能 Type-C；换一根确定能传数据的线；确认板子有独立供电（PD 或 ATX），烧录口本身不供电。Linux 下还可能是权限问题，用 `sudo fastboot devices` 或配置 udev 规则。

**卡在 `fastboot stage` / `continue`，或者设备中途消失**

`continue` 之后设备会重新枚举，等 10 秒左右再做下一步就好。如果一直超时，拔线重新进一次刷机模式。串口日志能看出 FSBL 有没有跑起来。另外尽量把板子直连主机 USB 口，不要经过 hub。

**串口出现 `### ERROR ### Please RESET the board ###`**

这是 U-Boot/SPL 和 `env.bin`、`esos.itb` 等固件不配套的典型表现——通常是只单独刷了 `uboot` 分区，或者混用了不同版本的固件。解决方法是按刷机包把 NOR 的六块固件整套重刷一遍。如果手上没有配套的包，可以用官方 Bianbu 的 K3 刷机包恢复。

**刷完开机黑屏，但串口有输出**

说明固件在跑，问题在显示或系统。先确认显示器接的是 DP 还是 eDP，K3 Pico-ITX 上 eDP 会优先作为主显示器；然后在 EDK2 阶段按 `F2` 进 UEFI 设置，看 Boot Manager 里有没有 UFS 设备，确认能不能从它启动。如果内核已经起来但没有图形界面，多半是首次启动还没走完，再等等。

**第一次启动向导（gnome-initial-setup）反复闪退**

这是 K3 的 PowerVR Vulkan 驱动（`img-gpu-powervr` 里的 `libVK_IMG.so`）在 GTK4 的 Vulkan 渲染路径上崩溃导致的。正式镜像里已经内置了 `GSK_RENDERER=gl`，正常不会再出现；如果手动刷了旧镜像遇到这个问题，可以写 `/etc/environment` 加一行 `GSK_RENDERER=gl` 再 `systemctl restart gdm`。

**想刷回 Bianbu**

官方 Bianbu 的 K3 刷机包（`archive.spacemit.com` 上的 `image/k3/version/bianbu/` 目录）里同样带 `fastboot.yaml` 和分区表，用 Titantools 或者同样的 `fastboot` 流程刷回去即可。注意 Bianbu 的包通常用 U-Boot 而不是 EDK2，刷完同样要彻底断电一次。

**热复位不启动，冷启动正常**

就是前面说的 DDR 快速启动缓存问题，刷完固件后第一次一定冷启动。后面正常重启不受影响。

## 已知限制

- 这一版**没有带 LibreOffice**（f45 的 LibreOffice/poppler 依赖还在修复），其余 GNOME 桌面应用正常。
- 镜像内置 `GSK_RENDERER=gl`：K3 的 PowerVR Vulkan 驱动在 GTK4 的 Vulkan 渲染路径上会段错误，导致 `gnome-initial-setup` 等应用闪退；镜像默认改走 GL 渲染器（PVR 的 GL 路径是厂商支持路径），不影响 GNOME Shell、浏览器和视频。等 PVR Vulkan 修复后可以去掉这个设置。
- 内核是 SpaceMiT BSP 的 `6.18.3+`，不是 mainline。上游 K3 的内核还在推进中，想用 mainline 需要自己换内核和 DTB。
- 图形用的是 PowerVR 闭源驱动，配套的 mesa 是钉在 24.0.1 的。不要随便 `dnf upgrade mesa*`，升上去 GPU 加速就没了。
- EDK2 目前还是官方标注的 UEFI preview，个别外设和行为可能和 U-Boot 版有差异。
- 刷机会重写 NOR 和整块 UFS，做之前想清楚，重要数据先备份。

## 参考链接

- [SpacemiT K3 Pico-ITX 用户指南](https://www.spacemit.com/community/document/info?lang=en&nodepath=hardware/eco/k3_pico/pico_user_guide.md)（按键、接口、刷机模式、串口都有图示）
- [SpacemiT Flashing Tool 用户手册](https://www.spacemit.com/community/document/info?lang=en&nodepath=tools/user_guide/flasher_user_guide.md)（Titantools 的下载和界面说明）
- [spacemit-com/K3-Ubuntu-Images](https://github.com/spacemit-com/K3-Ubuntu-Images)（K3 的 UEFI 启动链和 fastboot 刷写流程讲得很清楚，本文的启动链图就是参照它）
- [Fedora-V Force 镜像站](https://images.fedoravforce.org)（浏览和下载各版本镜像）
