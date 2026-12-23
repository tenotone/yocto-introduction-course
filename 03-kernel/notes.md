
# Linux Kernel Homework — Notes

## Assignment Information

- **Assigned kernel branch/tag:rpi-6.18.y**
- **Kernel tree/repository:https://github.com/raspberrypi/linux**
- **Commit hash:0ee8ea6879f3fb11df93ec906ccc37a7ef93fc1f**
- **Target:** Raspberry Pi 4 

## 1. Get the Right Source

- **Which kernel tree did I use (mainline or vendor/downstream), and why?**
`I used raspberry pi linux kernel (vendor/downstream). It provides the best hardware support for the RPI and contains specific patches, drivers for the RPI.`
- **How did I check out my assigned branch/tag?**
`No branch or tag was assigned. I used branch rpi-6.18.y, cloned with git clone --depth=1 --branch rpi-6.18.y https://github.com/raspberrypi/linux.`
- **Raspberry Pi kernel build documentation:**
`https://www.raspberrypi.com/documentation/linux/kernel/building.html`
## 2. Configure the Kernel

- **There is a ready-made baseline config for the Pi 4 in arch/arm64/configs/. Which file is it, and what does make <that> actually produce?**
  `The bcm2711_defconfig file provides the baseline configuration for the RPI 4. Running it generates a full .config file containing the kernel configuration settings. The savedefconfig target can subsequently generate a minimized configuration containing settings that differ from the kernel defaults.`
- **How did I verify the configuration was applied?**
  `I verified that the configuration was applied by inspecting the generated .config file and checking that my CONFIG_LOCALVERSION setting was present. I also generated a minimized configuration using savedefconfig and verified that my custom version string was preserved`

```bash
make bcm2711_defconfig
make menuconfig # explored what is available
make savedefconfig
wc -l .config
9947 .config
wc -l defconfig
1810 defconfig
grep '^CONFIG_LOCALVERSION=' .config
CONFIG_LOCALVERSION="-v8-johnwhitaker"
```
## 3. Make it identifiably yours
```bash
export LOCALVERSION=
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-johnwhitaker"
make prepare
make -s kernelrelease
```
- **Configuration symbol for the kernel version suffix: **
  `CONFIG_LOCALVERSION`
- **Original configuration value:**
  `-v8`
- **Final configuration value:**
  `-v8-johnwhitaker`
- **Resulting kernel release:**
  `6.18.68-v8-johnwhitaker`
- **Why must the original value be preserved?**
  `It identifies the kernel's ARMv8 configuration. CONFIG_LOCALVERSION replaces the existing value rather appending to it. Removing the original "-v8" suffix would lose that identifier. I kept the "-v8" and appended my personal marker "-johnwhitaker" to identify my kernel.`

## 4. Cross-Compile

```bash
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
make -j$(nproc)
file linux/arch/arm64/boot/Image
```
| Variable | Value |
|---|---|
| `ARCH` | `arm64` |
| `CROSS_COMPILE` | `aarch64-linux-gnu-`|

- **Three build artifacts and their locations:**

| Build Artifact | Location |
|---|---|
| `Kernel Image` | `arch/arm64/boot/Image` |
| `Device Tree` | `arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb` |
| `Kernel Modules` | `The land in their respective subsystem directories in the tree (drivers/, fs/, net/, etc).` |

- **Command used to verify the kernel is arm64:**
`file linux/arch/arm64/boot/Image
linux/arch/arm64/boot/Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages
`
- **Build result / notable errors:**
`The kernel build was successful using the configured arm64 cross-compliation toolchain.`

## 5. Deploy to the SD Card

```bash
sudo mount /dev/sda2 /mnt/root
sudo make INSTALL_MOD_PATH=/mnt/root modules_install

```
- **What goes on the boot partition?**
`The kernel Image, device tree - bcm2711-rpi-4-b.dtb, the RPI 4 proprietary firmware files start4.elf and fixup4.elf, config.txt, u-boot.bin, and the bluetooth overlay overlays/disable-bt.dtbo.`
- **What goes on the root filesystem partition?**
`Right now the kernel modules are on the root file system - /lib/modules/6.18.68-v8-johnwhitaker. In order to boot an init program would be required, and a userspace would need to be installed.`
- **Why must the boot partition use FAT?**
`This is what the RPI firmware reads, it cannot read ext4. This is a requirement for RPI in the early boot stages.`
- **Module installation target:**
`modules_install`
- **Installation destination variable:**
`INSTALL_MOD_PATH`
- **Why must the kernel and modules come from the same build?**
`The kernel will check each module's magic number, which includes the release string and configuration options.  They depend on the kernel's internal interfaces. These are not stable across different versions and configurations.
A mismatched module can be rejected with "invalid module format". The kernel also might not find it when it uses /lib/modules/$(uname -r)/.`

## 6. Boot it and capture the evidence

`In order to capture runtime execution evidence I built a minimal rootfs using BusyBox to provide the userspace utils.
Without the rootfs the kernel would panic when it attempted to mount it or execute the userspace init.`

- **Kernel and device tree loaded:**
```bash
setenv bootargs 'console=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw'
fatload mmc 0:1 ${fdt_addr_r} bcm2711-rpi-4-b.dtb # read device tree file from sdcard partition 1
fdt addr ${fdt_addr_r} # Registers this addrress as active working DTB 
fdt resize 8192 # Expand to give room for overlay
setenv ovaddr 0x04000000 # Create temp env variable at this RAM address
fatload mmc 0:1 ${ovaddr} overlays/disable-bt.dtbo # read disable bluetooth overylay
fdt apply ${ovaddr} # Parse overlay at overaddr and merge into DTB 
fatload mmc 0:1 ${kernel_addr_r} Image # Load Linux kernel binary file from sdcard partition 1
booti ${kernel_addr_r} - ${fdt_addr_r} # Boot Linux kernel with no intial RAM disk and overlay-patched DTB
```
- **Kernel command-line arguments (console and root filesystem):**
`console=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw`
- **Did the board reach a shell?**
`The device did reach a shell after building and installing BusyBox.`
- **Boot issues encountered:**
`The kernel would not start with the disable-bt.dtbo from hw02. Using the disable-bt.dtbo from the raspberry pi kernel files allowed the kernel to start.`

### Runtime Evidence

**`uname -a`**

```text
Linux (none) 6.18.68-v8-johnwhitaker #2 SMP PREEMPT Tue Dec 22 10:02:37 MST 2026 aarch64 GNU/Linux
```

**`cat /proc/version`**

```text
Linux version 6.18.68-v8-johnwhitaker (john@ubuntu) (aarch64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0, GNU ld (GNU Binutils for Ubuntu) 2.46) #2 SMP PREEMPT Tue Dec 22 10:02:37 MST 2026
```

**`cat /proc/cmdline`**

```text
console=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw
```

**Personal version marker (`uname -r`):**

```text
6.18.68-v8-johnwhitaker
```

### Build Evidence

**SHA-256 checksum of `Image`:**
```text
c2574b47f5b2345ff1fdbebb6594b67f33d1e3289cf9e3de9f6cd2b7b72059a6
```

## 6. Troubleshooting
```text
Problems encountered during kernel build and boot and how they were resolved
```
| Problem | Cause | Resolution |
|---|---|---|
| Kernel not starting | disable-bt.dtbo from hw02 not working. | Used disable-bt.dtbo from rpi linux repo. |
| bootargs | Kernel would not start using console=serial0. | First tried ttyS0 - didn't work. Tried ttyAMA0, this worked.  I inspected the addresses with `fdt print /aliases` and verified that address was changing after applying `disable-bt.dtbo`.  |
| | | |

## Optional: Stretch Goal
`Kernel boot time was measured in two ways: I added an echo statement in /etc/init.d/rcS (BusyBox) to show when the boot completed printing kernel uptime; I also measured boot times using grabserial in the terminal by measuring the time from "Starting Kernel ..." to "Run /sbin/init".`
```bash
grabserial -d /dev/ttyUSB0 -b 115200 -t -m "Booting Linux" -e 120 -o boot-time_115200.log
grabserial -d /dev/ttyUSB0 -b 9600 -t -m "Booting Linux" -e 120 -o boot-time_9600.log
```

| Baud | Kernel Boot Time (s) | Time to /sbin/init  (s) |
|---|---|---|
| `9600` | `1.44` | `30.7471` |
| `115200` | `1.46` | `13.6146` |
| | | |

- **Why does console baud rate affect boot time?**
```text
A slower baud means the kernel has to wait for characters to be sent. Because the kernel console writes can block while characters are transmitted it can delay kernel in initialization.  
In my logs the userspace ran while the boot log was still printing. The kernel boot times were not as affected as much as when userspace programs became availabe.
```
- **What would you do on a production device that must retain its logs?**
```text
I would adjust the kernel conlsole log level to reduce the amount of data sent to the console. You could also use the quiet parameter. The kernel
messages would still be kept in the log buffer and could be collected in userspace.
```

##  References

- https://kernel.org/doc/html/latest/arm64
- https://elixir.bootlin.com
- https://www.raspberrypi.com/documentation/computers/linux_kernel.html#building
- https://busybox.net/FAQ.html#build

