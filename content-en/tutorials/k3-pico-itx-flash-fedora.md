---
title: Flashing Fedora 45 onto the K3 Pico-ITX
slug: flash-fedora-on-k3-pico-itx
date: 2026-11-19
tags:
  - RISC-V
  - Fedora
  - K3
sourceHash: "3017c13b48a0bc8b4a21be654e26f05e"
---

The SpacemiT K3 Pico-ITX is a rather interesting little RISC-V board: an 8-core K3, RVA23, onboard UFS, two Type-C ports, and even a 10G SFP+ cage. Fedora-V Force now ships a Fedora 45 board image for it, and this post walks through flashing it onto a real board: downloading the flashing package, entering flashing mode, writing everything with `fastboot`, then the cold boot and first-boot setup.

The image used below is the official Fedora 45 GNOME build from 2026-11-18, and the flashing package is the matching converted 17-file package (about 2.0 GiB). The commands were run on real hardware.

> Flashing rewrites both the SPI-NOR firmware and the entire UFS on the board; everything on the UFS will be lost. Make sure there is nothing on it you still need, or back it up first.

## The board and the image used here

The main specs of the K3 Pico-ITX:

- SoC: SpacemiT K3, 8 cores, 2.4 GHz, RVA23
- Memory: 16 GB / 32 GB LPDDR5
- Storage: 128 GB / 256 GB UFS 2.2
- Ports: full-featured Type-C (PD, DP, USB 3), DRD Type-C (flashing port), 1G RJ45, 10G SFP+, eDP, M.2 M-Key/B-Key, UART debug header

This post uses the Fedora 45 GNOME image that Fedora-V Force built and published on 2026-11-18:

- The `20261118215023` in the filename is the build timestamp
- GNOME desktop, grub2 bootloader, SpaceMiT BSP kernel `6.18.3+`
- This build does **not** include LibreOffice: the LibreOffice/poppler soname break in the f45 repository is still being fixed, and a build that includes it will follow once that is resolved
- The image has only the `root` user, with password `riscv`, printed in the image's issue file
- The image ships with `GSK_RENDERER=gl` (see "Known limitations" at the end), so the initial setup wizard and GTK4 apps render correctly

The release directory contains both the raw `.raw.gz` image and a converted flashing package. The raw image cannot be `dd`-ed onto the board (see the next section), so this post uses the official converted package.

## Why you can't just dd the image

The intuitive move is to `dd` the raw image onto the UFS, but on the K3 Pico-ITX that does not work, for three reasons:

1. **The sector size is different.** The image is a 512-byte-sector GPT disk, while the onboard UFS has a logical sector size of 4096 bytes. The image packs its three partitions starting at sector 34; interpreted with 4K sectors, the whole table is shifted.
2. **The partition names don't match the board firmware.** The image's partitions are named `efi` / `boot` / `rootfs`, while the K3 boot firmware looks for `ESP` / `bootfs` / `rootfs` by its own rules, and keeps the first 12 MiB of the disk as a hidden firmware area.
3. **There are six more firmware blobs on the NOR.** The board's SPI-NOR holds `bootinfo`, `fsbl`, `env`, `esos`, `opensbi`, and `uboot`; none of them live in the GPT image, but every stage of the boot chain needs them.

That is why the official release includes a flashing package: its two partition tables tell the flashing tool which file goes to which offset on the NOR and which partition on the UFS. The K3 boot chain looks like this:

```text
BootROM → FSBL (U-Boot SPL) → ESOS (power-management core)
                            └→ OpenSBI → EDK2 UEFI → GRUB → Linux
```

One detail is easy to get wrong: the `u-boot.itb` in the package is **not** the runtime firmware. During flashing it is downloaded into memory and runs as a temporary fastboot server, receiving all the subsequent write commands; it is gone after the reboot. What stays on the NOR and actually boots the system is `edk2.itb`.

## What you need

Hardware:

- A K3 Pico-ITX board (with the heatsink installed)
- Power: ATX 2-pin 12 V @ 5 A or better, or a Type-C PD supply rated at 20 V / 3.25 A or more
- A Type-C cable that **carries data** (many charging cables only have power wires, and the board will not be detected)
- A USB-TTL serial adapter (3.3 V), wired to the board's TX / RX / GND header — not strictly required, but strongly recommended; the serial output is what tells you what is happening
- A monitor (DP or eDP) plus keyboard and mouse, optional

Host:

- Linux is the easiest option; on Fedora, `android-tools` provides `fastboot`. On Windows, use the official Titantools GUI.
- Leave at least 10 GB free on the host; the flashing tool unpacks the ~16 GB of partition images first.

## Download the flashing package and verify it

The package lives in Fedora-V Force's official release directory, with the same name as the image:

```bash
curl -LO https://openkoji.iscas.ac.cn/pub/dist-repos/releases/45/Spins-nonfree/riscv64/images/SpacemiT-K3/SpacemiT-Pico-ITX/Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz
curl -LO https://openkoji.iscas.ac.cn/pub/dist-repos/releases/45/Spins-nonfree/riscv64/images/SpacemiT-K3/SpacemiT-Pico-ITX/Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz.sha256
sha256sum -c Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz.sha256
```

The package is 2,146,747,011 bytes with SHA-256 `f47de970de14f6d91a09d20bdc28706565ed57293aa2861e4b9e87b0e11efa3c`. Unpack it once the check passes:

```bash
tar xzf Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX.tar.gz
cd Fedora-GNOME-45-20261118215023.riscv64.SpacemiT-K3.SpacemiT-Pico-ITX
ls
```

It unpacks to this:

```text
bootfs.ext4   ec.bin     env.bin     fastboot.yaml   fw_dynamic.itb   partition_flash.json   rootfs.ext4
edk2.itb      esos.itb   esp.vfat    factory/        partition_4M.json   partition_universal.json   u-boot.itb

$ ls factory
FSBL.bin  bootinfo_block.bin  bootinfo_spinand.bin  bootinfo_spinor.bin
```

## What each file in the package is for

| File | Purpose |
|------|---------|
| `fastboot.yaml` | The flashing flow definition; both Titantools and the command line follow it |
| `partition_4M.json` | SPI-NOR (4 MiB) partition table: bootinfo / fsbl / env / esos / opensbi / uboot |
| `partition_universal.json` | The UFS GPT table: six hidden firmware partitions, followed by ESP / bootfs / rootfs |
| `esp.vfat` | EFI system partition image, holding the EFI bootloader and GRUB |
| `bootfs.ext4` | The `/boot` partition with kernel, initramfs, device trees and GRUB configuration |
| `rootfs.ext4` | The root filesystem, 15 GiB |
| `edk2.itb` | EDK2 UEFI firmware, written to the NOR `uboot` partition; this is what runs the UEFI boot at runtime |
| `u-boot.itb` | The fastboot server loaded into RAM during flashing only; never persisted |
| `factory/FSBL.bin` | The SPL stage that brings up DRAM and clocks |
| `factory/bootinfo_spinor.bin` | Bootinfo for the NOR, telling the BootROM where to load the FSBL from |
| `factory/bootinfo_block.bin` | Bootinfo used when booting from the UFS |
| `factory/bootinfo_spinand.bin` | Bootinfo for the SPI-NAND variant |
| `env.bin` | U-Boot environment; must match the FSBL |
| `esos.itb` | ESOS firmware, running on the power-management and realtime cores |
| `fw_dynamic.itb` | OpenSBI firmware |
| `ec.bin` | Onboard EC (power management) firmware; not flashed by default |
| `partition_flash.json` | Full-image template from the official Bianbu package; unused by this flow |

One rule of thumb: **always flash the NOR and the UFS as a set**. `env.bin`, `esos.itb`, `fw_dynamic.itb` and `FSBL.bin` are matched to each other; flashing only one of them easily produces a `### ERROR ### Please RESET the board ###` at boot, or a hang in the FSBL.

## Entering flashing mode

Layout of the buttons and connectors: the top-left corner has the `PWR` power button, the `FDL` flashing button and the `RST` reset button; the bottom-left corner has the `TX RX GND` serial header, the ATX power connector and the two Type-C ports. The Type-C port marked as the **flashing port** (DRD, no power input) goes to the host; the other, full-featured Type-C provides power and display.

There are two ways to enter flashing mode, and they are equivalent.

**Case one: the board is powered off**

1. Press and hold the `FDL` flashing button
2. Plug in power (Type-C PD or ATX)
3. Release the `FDL` button
4. Connect the flashing port to the host with a Type-C data cable

**Case two: the board is already powered on and running**

1. Press and hold the `FDL` flashing button
2. Briefly press the `RST` reset button
3. Release the `FDL` button
4. Connect the flashing port to the host with a Type-C data cable

The host should then see a new USB device: `lsusb` shows the SpacemiT download device, and `fastboot devices` lists it too. If nothing shows up, try another data cable and another host USB port first, then double-check which Type-C port you used — the flashing port is the one that **does not power the board**.

For serial: connect the USB-TTL adapter's GND to the board's GND, TX to the board's RX, and RX to the board's TX, at 115200 8N1. The BootROM and FSBL print on the serial console during flashing, and that is the main tool for diagnosing problems later.

## Method 1: Flashing with Titantools (GUI)

If you are on Windows, or just prefer not to type commands, SpacemiT's official Titantools is the easiest route:

1. Download the right build from SpacemiT's tool page: the Windows build is an installer, the Linux build is an AppImage. On Linux, install `libfuse2` if it complains about missing `libfuse.so.2`.
2. Put the board into flashing mode as described above, and connect the flashing port to the host.
3. Open Titantools, go to **Development Tools** and choose **USB Download**.
4. Click **Scan Device**; the board shows up in the list, select it.
5. Choose the package: **Local File** with the `.tar.gz` you downloaded, or **Local Dir** with the unpacked directory. The tool extracts the files first, so give it a moment.
6. Click **Start Flashing** and wait for the progress bar to finish.
7. When the tool reports completion, power-cycle the board.

Titantools reads the package's `fastboot.yaml`: it queries the board for `version-brom`, then uses `mtd-size` and `blk-size` to pick `partition_4M.json` and `partition_universal.json`, and writes each partition. So it is the same flow as the command-line method below, just automated.

## Method 2: fastboot from the command line (Linux)

On a Linux host you can use `fastboot` directly. On Fedora:

```bash
sudo dnf install android-tools
```

On Debian / Ubuntu:

```bash
sudo apt install fastboot
```

On macOS, `brew install android-platform-tools` works, but USB passthrough is not always reliable; Linux or a Linux VM is the safer choice.

With the board in flashing mode and the flashing port connected, unpack the package, enter the directory, and run the commands below in order:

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

A few notes:

- The first `fastboot stage` talks to the BootROM's built-in fastboot implementation; it downloads the FSBL into memory, and `continue` starts it. The device re-enumerates after `continue`, so wait 10 seconds before the next step.
- The second stage does the same with `u-boot.itb`: it runs in memory, and all the following `flash` commands are executed by it.
- `fastboot flash mtd partition_4M.json` writes the NOR partition table, and the next six commands write the six firmware blobs; the `uboot` slot receives `edk2.itb`.
- `fastboot flash gpt partition_universal.json` rebuilds the UFS GPT. The old partition table and data on the disk are gone at this point.
- The whole flow takes a few minutes to a dozen or so, depending on host USB speed and UFS write speed. Do not unplug the cable in the middle.

If you do not want to type it all, save the commands as `flash.sh` and add a confirmation prompt before executing. The package's `fastboot.yaml` is the original definition of this flow; when something goes wrong, compare against it.

## After flashing: power off, power on, first boot

The last command is `fastboot reboot`, but **do not let it warm-boot just like that**. Power the board off completely first: unplug the Type-C PD and the ATX supply, wait a few seconds, and power it on again. The K3 DDR initialization has a quick-boot cache, and a warm reset can reuse state left by the old firmware, which makes the new SPL or EDK2 hang very early. This has been hit repeatedly, so a cold boot after flashing is mandatory.

With the serial console attached, the cold boot should show this sequence:

1. Early BootROM / FSBL output
2. OpenSBI
3. EDK2 UEFI (TianoCore)
4. The GRUB menu
5. The Linux kernel, and finally GDM

The first boot does some initialization and takes a bit longer than usual; give it a few minutes. To enter UEFI setup, press `F2` within 3 seconds of powering on; the GRUB menu shows the Fedora boot entries.

Logging in:

- Serial console or text console: user `root`, password `riscv`. The password is printed in the image's issue file and is the public default, so change it right away.
- Graphical session: this image ships only the root account. Create a normal user from the serial console or a local text console first (with a monitor attached, `Ctrl+Alt+F3` switches to a text terminal):

```bash
useradd -m -G wheel -s /bin/bash yourname
passwd yourname
```

Then you can log in to GDM with that account. Note that Fedora disables root SSH login by password by default; once the user is in the `wheel` group, `sudo` works as expected.

After the first boot, grow the root filesystem to fill the whole UFS. The firmware already rebuilt the GPT with the rootfs partition taking the whole disk, but the filesystem is still the 15 GiB from the image, so grow it:

```bash
sudo resize2fs /dev/sda3
df -h /
```

The UFS shows up as `/dev/sda`, with the root partition as `/dev/sda3`. After the resize, the root partition should be over 100 GB. While you are there, check the system version and kernel:

```bash
uname -r
cat /etc/os-release | head -3
nproc
```

If the fan is too loud, you can slow it down (a smaller value means a lower speed):

```bash
echo 100 | sudo tee /sys/devices/platform/pwm-fan/hwmon/hwmon*/pwm1
```

To make that persistent, wrap it in a systemd oneshot service.

## Troubleshooting

**`fastboot devices` is empty and Titantools does not find the device either**

First make sure flashing mode was actually entered: with the board off, hold FDL and then apply power; with the board already on, hold FDL and briefly press RST. Then confirm the cable is in the **flashing port** (the DRD Type-C, the one that does not supply power), not the full-featured Type-C; try a cable you know carries data; and make sure the board has its own power (PD or ATX), since the flashing port does not power it. On Linux it can also be a permission issue: use `sudo fastboot devices` or install udev rules.

**It hangs at `fastboot stage` / `continue`, or the device disappears mid-way**

The device re-enumerates after `continue`; just wait about 10 seconds before the next step. If it keeps timing out, unplug and enter flashing mode again. The serial log tells you whether the FSBL got anywhere. Also connect the board directly to a host USB port rather than through a hub.

**The serial console shows `### ERROR ### Please RESET the board ###`**

This is the classic sign that U-Boot/SPL and the `env.bin`, `esos.itb` and friends do not match — usually because only the `uboot` partition was flashed, or firmware from different versions got mixed. Reflash all six NOR firmware blobs from the package as a set. If you do not have a matching package at hand, restore with the official Bianbu K3 package.

**The screen stays black after flashing, but the serial console prints output**

The firmware is running, so the problem is display or system. Check whether the monitor is connected via DP or eDP — on the K3 Pico-ITX, eDP is the primary display when both are present. Then press `F2` during EDK2, open the UEFI setup, and check whether the Boot Manager lists the UFS device and can boot from it. If the kernel is up but there is no graphical session, the first boot may simply not be finished yet; wait a bit longer.

**The first-boot wizard (gnome-initial-setup) keeps crashing**

This is caused by K3's PowerVR Vulkan driver (`libVK_IMG.so` from `img-gpu-powervr`) crashing on GTK4's Vulkan rendering path. The official image already sets `GSK_RENDERER=gl` internally, so it should no longer happen; if you flashed an older image and hit it, add `GSK_RENDERER=gl` to `/etc/environment` and run `systemctl restart gdm`.

**I want to go back to Bianbu**

The official Bianbu K3 packages (under the `image/k3/version/bianbu/` directory on `archive.spacemit.com`) also contain a `fastboot.yaml` and partition tables, so you can flash back with Titantools or the same `fastboot` flow. Note that Bianbu packages usually use U-Boot rather than EDK2; cold-boot once after flashing, as always.

**Warm reset does not boot, but a cold boot does**

That is the DDR quick-boot cache issue mentioned above; always cold-boot once after flashing firmware. Normal reboots afterwards are fine.

## Known limitations

- This build does **not** include LibreOffice (the LibreOffice/poppler dependency fix for f45 is still in progress); the rest of the GNOME desktop apps work normally.
- The image sets `GSK_RENDERER=gl`: K3's PowerVR Vulkan driver crashes GTK4 apps on the Vulkan rendering path (incl. `gnome-initial-setup`), so the image uses the GL renderer instead (the vendor-supported PVR GL path). This does not affect GNOME Shell, browsers or video playback, and the setting can be removed once the PVR Vulkan driver is fixed.
- The kernel is SpaceMiT's BSP `6.18.3+`, not mainline. Upstream K3 support is still progressing; using mainline means swapping the kernel and DTB yourself.
- Graphics use the proprietary PowerVR driver, with mesa pinned at 24.0.1. Do not casually `dnf upgrade mesa*`; the GPU acceleration goes away once mesa moves on.
- EDK2 is still what SpaceMiT labels a UEFI preview; some peripherals and behaviors may differ from the U-Boot build.
- Flashing rewrites the NOR and the whole UFS. Think before you start, and back up anything important.

## References

- [SpacemiT K3 Pico-ITX User Guide](https://www.spacemit.com/community/document/info?lang=en&nodepath=hardware/eco/k3_pico/pico_user_guide.md) (illustrated buttons, connectors, flashing mode and serial console)
- [SpacemiT Flashing Tool User Manual](https://www.spacemit.com/community/document/info?lang=en&nodepath=tools/user_guide/flasher_user_guide.md) (Titantools download and UI walkthrough)
- [spacemit-com/K3-Ubuntu-Images](https://github.com/spacemit-com/K3-Ubuntu-Images) (the clearest explanation of the K3 UEFI boot chain and the fastboot flash flow; the boot-chain diagram in this post follows it)
- [Fedora-V Force image mirror](https://images.fedoravforce.org) (browse and download the released images)
