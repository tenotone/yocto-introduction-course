# Homework 02 --- U-Boot Build from Source (Raspberry Pi)

---

# Part 1 --- Build the binaries

## Task 1.1 --- Clone the U-Boot source

**What I did**

- Repository URL: `https://source.denx.de/u-boot/u-boot.git`
- Clone type: `shallow single-branch`
- Selected release/tag: `v2026.07`
- Source directory: `https://git.u-boot-project.org/u-boot/u-boot.git`

**Commands run**

```bash
git clone --depth=1 --branch v2026.07 https://git.u-boot-project.org/u-boot/u-boot.git
cd u-boot
git log -1 --oneline
ece349ad (grafted, HEAD, tag: v2026.07) Prepare v2026.07
git rev-parse --is-shallow-repository
true
```

**Observed result / verification**

```text
The --depth==1 limited clone to the latest commit associated with the specified branch tag. The
--branch tag selects a branch or tag to check out.This reduces the amount of history that gets downloaded. 
The git commands showed that the tag was correct and that it was a shallow clone.
```

**Question --- Full clone vs. shallow single-branch clone**

- Trade-off:
  `Can be much smaller download size, targeted to what you actually need.  With shallow you do not get all the history, which could be useful in certain situations, but that is bascially the trade off.`
- When a full clone is useful:
  `When you need the history and could possibly need something from a differen branch, you are not sure and are still investigating, or you need to see the changes and devlopment decisions made over time.`
- When a shallow clone is useful:
  `When what you require is the in the branch, or the full history is not needed. It saves both time and download size.`

---

## Task 1.2 --- Identify the target board

Documentation reviewed: `u-boot/doc/board/broadcom/raspberrypi.rst`

| Item | Finding |
| :--- | :--- |
| Raspberry Pi model | `4b` |
| Architecture | `ARM64` |
| U-Boot `defconfig` | `rpi_arm64_defconfig` |

**How I identified these values**

```text
Looking at the documentation on https://github.com/u-boot/u-boot/, navigation to doc->board->broadcom->raspberrypi.rst
This build config covers multiple 64 bit RPI boards. It uses the device-tree provided by the firmware instead of the embedded one.
```

---

## Task 1.3 --- Install the cross-compiler toolchain

Documentation reviewed: `u-boot/doc/build/gcc.rst`

| Item | Value |
| :--- | :--- |
| Host distribution | `Debian Based` |
| Target architecture | `ARM64` |
| Toolchain package / download | `gcc-aarch64-linux-gnu` |
| Compiler executable | `aarch64-linux-gnu-gcc` |
| Toolchain prefix | `aarch64-linux-gnu-` |
| Toolchain installation path | `/usr/bin/aarch64-linux-gnu-gcc` |

**Commands run**

```bash
sudo apt-get install gcc gcc-aarch64-linux-gnu
which aarch64-linux-gnu-gcc 
aarch64-linux-gnu-gcc --version
```

**Verification**

```text
/usr/bin/aarch64-linux-gnu-gcc
aarch64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0
```

**Decision --- Which toolchain does this board require, and why?**

> `The raspberrypi 4b is a Broadcom BCM2711 (ARMv8). It requires an arm64 arch cross-compiler. According to gcc.rst Documentation for a Debian base host gcc-aarch64-linux-gnu is required. The package provides the aarch64-linux-gnu-gcc compiler executable, which uses the aarch64-linux-gnu- toolchain prefix.`

---

## Task 1.4 --- Configure the build

| Item | Value |
| :--- | :--- |
| `defconfig` applied | `rpi_arm64_defconfig` |
| Separate output directory (`O=`) | `build` |

**Commands run**

```bash
make O=build rpi_arm64_defconfig
```

**Observed result / verification**

```text
  HOSTCC  scripts/basic/fixdep
  GEN     Makefile
  HOSTCC  scripts/kconfig/conf.o
  YACC    scripts/kconfig/zconf.tab.[ch]
  LEX     scripts/kconfig/zconf.lex.c
  HOSTCC  scripts/kconfig/zconf.tab.o
  HOSTLD  scripts/kconfig/conf
#
# configuration written to .config
#
The u-boot configuration process completed without error. The O=build option is used to generate the configuration file
in a separate directory, keeping it separate from the source tree. 
The final output shows that the configuration was successfully written to .config.
```

---

## Task 1.5 --- Set the cross-compiler environment

Record the values used by the build system.

| Variable | Value | Purpose |
| :--- | :--- | :--- |
| `CROSS_COMPILE` | `aarch64-linux-gnu-` | `Specifies teh cross-compiler executable prefix.` |
| `ARCH` | `arm64` | `Specifies target architecture.` |

**Commands run**

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
echo $CROSS_COMPILE
echo $ARCH
which ${CROSS_COMPILE}gcc
```

**Verification**

```text
aarch64-linux-gnu-
arm64
/usr/bin/aarch64-linux-gnu-gcc

I configured the u-boot build environment to use AArch64 cross-compilation toolchain installed in 1.3.
CROSS_COMPILE variable specifies the prefix used to locate the executable and ARCH specifies the target architecture.
These were verifed with the echo and which commands.
```

---

## Task 1.6 --- Build U-Boot and collect outputs

**Build command(s)**

```bash
cd build
make -j$(nproc)
```

**Build result**

- Build completed successfully: `yes`
- Warnings or errors: `none`
- Exit Status: `0`

### Required output files

| Artifact | Expected / actual filename | Source path | Copied to working folder? |
| :--- | :--- | :--- | :--- |
| U-Boot binary | `u-boot.bin` | `u-boot/build/u-boot.bin` | `yes` |
| Board DTB | `bcm2711-rpi-4-b.dtb` | `u-boot/build/arch/arm/dts/bcm2711-rpi-4-b.dtb` | `yes` |

Working folder containing the collected files: `/u-boot/boot`

**DTB naming question**

- Filename pattern: `<broadcom-soc>-<raspberri pi model>.dtb`
- Raspberry Pi 2 Model B DTB filename: `bcm2836-rpi-2-b.dtb`
- How I found / verified it:
  `Found with find -name '*.dtb' 2>/dev/null`

**Collected-file verification**

```bash
file u-boot.bin
file arch/arm/dts/bcm2711-rpi-4-b.dtb 
find -name '*rpi*2*b*.dtb' 2>/dev/null
```

```text
u-boot.bin: data
arch/arm/dts/bcm2711-rpi-4-b.dtb: Device Tree Blob version 17, size=40888, boot CPU=0, 
string block size=3104, DT structure block size=33616
./arch/arm/dts/bcm2836-rpi-2-b.dtb

Both u-boot.bin and bcm2711-rpi-4-b.dtb were successfully generate and copied to the /boot directory
for the next steps.
```

---

# Part 2 --- Prepare binaries and flash the SD card

## Task 2.1 --- Fetch the Raspberry Pi firmware files

Repository URL: `https://github.com/raspberrypi/firmware.git`

| Item | Value |
| :--- | :--- |
| Clone type | `--depth=1 --single-branch` |
| Branch / selected revision | `master` |
| Firmware source directory | `firmware` |

**Commands run**

```bash
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

**Observed result / verification**

```text
Cloning into 'firmware'...
remote: Enumerating objects: 11909, done.
remote: Counting objects: 100% (11909/11909), done.
remote: Compressing objects: 100% (10602/10602), done.
remote: Total 11909 (delta 436), reused 11722 (delta 399), pack-reused 0 (from 0)
Receiving objects: 100% (11909/11909), 158.80 MiB | 11.18 MiB/s, done.
Resolving deltas: 100% (436/436), done.
```

---

## Task 2.2 --- Select and copy the firmware blobs

Record which files apply to your board and where each file came from.

| Firmware item | Required for my board? | Filename selected | Source path | Copied to working folder? |
| :--- | :--- | :--- | :--- | :--- |
| GPU bootloader stage | `no` | `N/A` | `N/A` | `no` |
| GPU firmware | `yes` | `start4.elf` | `/firmware/boot/start4.elf ` | `yes` |
| Firmware fixup file | `yes` | `fixup4.dat` | `/firmware/boot/fixup4.dat` | `yes` |
| Bluetooth-disable overlay | `yes` | `disable-bt.dtbo` | `/firmware/boot/overlays/disable-bt.dtbo` | `yes` |

**Question --- Raspberry Pi 4 firmware requirements**

- Which listed files does the Raspberry Pi 4 need? `start4.elf, fixup4.dat, disable-bt.dtbo`
- Which files does it skip, if any? `bootcode.bin`
- Why?
  ```text
  bootcode.bin is not needed on RPI 4 as it has been replaced by boot code in onboard EEPROM.
   start4.elf is needed to load onto the VideoCore GPU in the SOC.
   fixup4.dat - Linker files found in matched pairs with start*.elf.
   disable-bt.dtbo - used to disable bluetooth, which allows for UART to be configured. This is not 
   required for boot.
  Reference: https://www.raspberrypi.com/documentation/computers/configuration.html#boot-folder-contents
  ```

**Question --- Firmware filename differences**

> `The start*.elf filename differs across Raspberry Pi models because they are board-specific VideoCore firmware.  There are different generations of SoCs and videocore firmware, so the firmware needs to be selected specifically for each model.`

**Commands run**

```bash
cd boot
cp ../firmware/boot/start4.elf .
cp ../firmware/boot/fixup4.dat .
cp ../u-boot/build/u-boot.bin .
cp ../u-boot/build/arch/arm/dts/bcm2711-rpi-4-b.dtb .
cp ../firmware/boot/overlays/disable-bt.dtbo overlays/
```

**Working-folder inventory after this task**

```text
.
├── bcm2711-rpi-4-b.dtb
├── config.txt
├── fixup4.dat
├── overlays
│   └── disable-bt.dtbo
├── start4.elf
└── u-boot.bin
```

---

## Task 2.3 --- Create the minimal `config.txt`

Configuration file path: `boot/config.txt`

**My `config.txt`**

```ini
cat > config.txt << 'EOF'
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
EOF
```

---

## Task 2.4 --- Identify and format the SD card

| Item | Value |
| :--- | :--- |
| SD card capacity / make | `29.8 GB / Generic` |
| Device node | `/dev/sda` |
| Partition node | `/dev/sda1` |
| Existing mount point(s), if any | `/run/media/john/241F-360B` |
| Partition table type | `MS-DOS` |
| Partition filesystem | `FAT32` |

**How I identified the device**

```bash
sudo dmesg | tail -10
lsblk -o NAME,SIZE,MODEL,VENDOR,TRAN,SERIAL
sudo blkid -o value -s PTTYPE /dev/sda
lsblk -f
```

**Evidence / output used to verify the device**

```text
[ 1894.310839] usb 5-2.4: new full-speed USB device number 7 using xhci_hcd
[ 1894.355414] sd 2:0:0:0: [sda] 62521344 512-byte logical blocks: (32.0 GB/29.8 GiB)
[ 1894.356604] sd 2:0:0:0: [sda] Write Protect is off
[ 1894.356608] sd 2:0:0:0: [sda] Mode Sense: 21 00 00 00
[ 1894.357731] sd 2:0:0:0: [sda] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
[ 1894.391696]  sda: sda1
[ 1894.391798] sd 2:0:0:0: [sda] Attached SCSI removable disk
------------------------------------------------------------------------------
NAME          SIZE MODEL                   VENDOR   TRAN   SERIAL
sda          29.8G STORAGE DEVICE          Generic  usb    Generic_STORAGE_DEVICE-0:0
└─sda1       29.8G    
------------------------------------------------------------------------------
dos
------------------------------------------------------------------------------
NAME        FSTYPE FSVER LABEL        UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda                                                                                       
└─sda1      vfat   FAT32              241F-360B                              29.8G     0% /run/media/john/241F-360B
```

**Unmount, partition, and format commands**

```bash
sudo umount /dev/sda1
sudo parted /dev/sda --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sda1
```

**Verification after formatting**

```bash
lsblk -f
```

```text
mkfs.fat 4.2 (2021-01-31)
----------------------------------------------------------------
NAME        FSTYPE FSVER LABEL        UUID
sda                                                                                       
└─sda1      vfat   FAT32              A6C0-A4C7  
```

---

## Task 2.5 --- Copy the boot files to the SD card

| Item | Destination on SD card | Copied? |
| :--- | :--- | :--- |
| Raspberry Pi GPU firmware file(s) | Boot partition root | `yes` |
| `u-boot.bin` | Boot partition root | `yes` |
| Board DTB | Boot partition root | `yes` |
| `config.txt` | Boot partition root | `yes` |
| `disable-bt.dtbo` | `overlays/` | `yes` |
| `bootcode.bin` | Boot partition root | `no` |

Mount point used: `/mnt/boot`

**Commands run**

```bash
sudo mkdir -p /mnt/boot
sudo mount /dev/sda1 /mnt/boot
sudo cp start4.elf fixup4.dat bcm2711-rpi-4-b.dtb u-boot.bin config.txt /mnt/boot/
sudo mkdir /mnt/boot/overlays
sudo cp disable-bt.dtbo /mnt/boot/overlays
sync
sudo umount /mnt/boot
```

**Final SD-card file listing**

```text
/mnt/boot
├── bcm2711-rpi-4-b.dtb
├── config.txt
├── fixup4.dat
├── overlays
│   └── disable-bt.dtbo
├── start4.elf
└── u-boot.bin
```

**Clean unmount confirmed:** `yes`

---

## Task 2.6 --- Boot the Raspberry Pi and verify U-Boot

### Serial-console setup

| Item | Value |
| :--- | :--- |
| Serial device on host | `/dev/ttyUSB0` |
| Baud rate | `115200` |
| Data bits | `8` |
| Parity | `none` |
| Stop bits | `1` |
| Flow control | `none` |
| Terminal program / command | `tio` |

**Connection / wiring notes**

> `Using FTDI TTL232R-3V3 USB to serial cable. Connected Cable->Tx to RPI4->Rx (GPIO15) and Cable->Rx to RPI4->Tx (GPIO14). Using tio program for UART communication to print to terminal. I left tio at the default baud rate, data bits, parity, stop bits, and flow control settings.`

**Command used to open the serial console**

```bash
man tio
sudo dmesg | tail -100
tio -L --log-file rpi4_serial_output.log /dev/ttyUSB0
```

Output:

```text
[ 4317.000381] ftdi_sio ttyUSB0: FTDI USB Serial Device converter now disconnected from ttyUSB0
```

### Boot result

- Board powered on with the prepared SD card: `yes`
- U-Boot output appeared: `yes`
- Reached the `U-Boot>` prompt: `yes`
- U-Boot version shown: `2026.07`

**Serial boot log**

```text
[07:58:46.880] tio 3.9
[07:58:46.880] Press ctrl-t q to quit
[07:58:46.887] Connected to /dev/ttyUSB0


U-Boot 2026.07 (Dec 12 2026 - 15:50:53 -0700)

DRAM:  3.9 GiB
RPI 4 Model B (0xc03115)
Core:  214 devices, 17 uclasses, devicetree: board
MMC:   mmcnr@7e300000: 1, mmc@7e340000: 0
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
USB XHCI 1.00
Bus xhci_pci: 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
U-Boot>
```

**Verification notes**

> `U-boot loaded with no apparent issues.`

## Additional research notes

### Concepts I understand now

-   `Prior to this assignment I thought I understood, at least at an elementary level, what a secondary program loader was. Having gone through the documention, researching, and workingthrough example I have a better understanding of what it accomplishes and why it is neeeded.`
### Concepts I still need clarified
-  `Looking through the commands or functions available to u-boot proper, there are quite a bit available that can be used for various things. When and where to use these, when they are needed, etc would be good to know.`

### References consulted

  | Reference | Relevant section / URL |
  | :--- | :--- |
  |U-Boot Raspberry Pi board documentation| `doc/board/broadcom/raspberrypi.rst` |
  |U-Boot GCC build documentation| `doc/build/gcc.rst` |
  |U-Boot source repository| `https://source.denx.de/u-boot/u-boot.git` |
  |Raspberry Pi firmware repository| `https://github.com/raspberrypi/firmware.git` | 
  |  Other | `https://www.raspberrypi.com/documentation/computers/configuration.html#boot-folder-contents` |

------------------------------------------------------------------------
