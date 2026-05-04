# 11 — Debug Thực Tế — Từng Stage

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Debug Boot ROM

```
Boot ROM KHÔNG có UART output trong normal mode.
Indicators chỉ có qua external means.
```

### 1.1 Kiểm tra Boot ROM hoạt động

```bash
# Scope đo eMMC clock (USDHC3 CLK pin):
# Nếu Boot ROM đang access eMMC → clock signal có
# Nếu không có clock → Boot ROM chưa tới boot device detection
# → Check BOOT_MODE pins, PMIC rails

# JTAG halt tại reset vector:
openocd -f interface/jlink.cfg -f target/imx95.cfg
(gdb) monitor reset halt
(gdb) info registers pc
# PC phải = 0x0000_0000 (Boot ROM entry)
```

### 1.2 Recovery qua USB SDP

```bash
# Board brick (DDR fail, SPL corrupt):
# Set BOOT_MODE = 01 (SW2 trên EVK)
# Cắm USB OTG vào PC

# Check enumeration:
lsusb | grep "1FC9:013D"  # NXP SDP VID:PID

# Flash lại:
uuu -b emmc_all flash.bin

# Interactive:
uuu SDP: boot -f flash.bin
```

### 1.3 AHAB error decode

```bash
# Vào U-Boot CLI sau khi boot:
=> ahab_status
# Output ví dụ:
# AHAB Events[0]: 0x0087 0021 00000000
#                         ^^^^
#                         0x0020 = NO_AUTHENTICATION
#                         0x0021 = HASH_MISMATCH
#                         0x0022 = ENGINE_FAILURE
#                         0x0023 = KEY_REVOKED
```

---

## 2. Debug SPL

### 2.1 SPL không có output

```bash
# Checklist:
# 1. UART pinmux đúng chưa?
#    DTS: pinctrl_uart3 { fsl,pins = <MX95_PAD_UART3_TXD ...> }
# 2. UART clock?
#    SPL Kconfig: CONFIG_CLK_IMX9=y, CONFIG_IMX9_LPUART=y
# 3. SPL binary ở đúng sector?
#    CONFIG_SYS_MMCSD_RAW_MODE_U_BOOT_SECTOR=0x40  (sector 64 = offset 32KB)

# Đo UART TX pin với scope:
# Nếu thấy pulses → SPL chạy nhưng có thể baudrate sai
# Baudrate config: CONFIG_BAUDRATE=115200
```

### 2.2 SPL hang tại DDR

```bash
# Symptom: "U-Boot SPL..." → dừng, không thấy "DRAM: "
# hoặc thấy "DRAM: " rồi reset

# Debug với JTAG:
(gdb) break ddr_init
(gdb) continue
# Step qua từng function để tìm điểm fail

# Enable DDR training debug output:
# Kconfig: CONFIG_IMX9_DDRPHY_PMU_TRAIN_DEBUG=y
# → Print training step messages qua UART

# Kiểm tra nguồn DDR:
# VDDQ = 1.1V cho LPDDR5 → đo bằng multimeter
# Nếu điện áp không đúng → PMIC setting sai trong SPL
```

### 2.3 "spl: no image found"

```bash
# Container không đọc được từ eMMC
# Debug:
=> mmc dev 2           # select eMMC device
=> mmc read 0x90000000 0x40 0x100  # đọc sector 0x40 (offset flash.bin)
=> md 0x90000000 20    # dump 32 bytes
# Byte đầu phải là 0x87 (Container tag)
# Nếu 0xFF → eMMC trống hoặc sai partition/sector

# Re-flash:
fastboot flash bootloader flash.bin
```

---

## 3. Debug ATF

### 3.1 Enable ATF log

```bash
# Build ATF với debug:
make PLAT=imx95 DEBUG=1 LOG_LEVEL=40 bl31
# LOG_LEVEL: 10=error, 20=notice, 30=warn, 40=info, 50=verbose

# Output qua cùng UART (LPUART3), trước U-Boot:
NOTICE:  BL31: v2.10.0(debug):2025-05
NOTICE:  BL31: Built : May 05, 2025
INFO:    BL31: Initializing runtime services
INFO:    BL31: cortex_a55: CPU workaround for erratum 1530924 was applied
INFO:    GIC: Using GICv3
INFO:    PSCI: Suspend is available
INFO:    PSCI: System suspend is available
```

### 3.2 PSCI debug

```bash
# Kernel side PSCI log:
dmesg | grep -i psci
# "[    0.054321] psci: probing for conduit method from DT."
# "[    0.054400] psci: PSCIv1.1 detected in firmware."
# "[    0.054500] psci: Using standard PSCI v0.2 function IDs"

# Secondary CPU fail:
dmesg | grep "CPU.*failed\|cpu.*online"
# "CPU1: failed to come online within 5000ms" → PSCI CPU_ON fail

# SMC trace (kernel ftrace):
echo 1 > /sys/kernel/debug/tracing/events/arm_smccc/enable
cat /sys/kernel/debug/tracing/trace | grep smccc
```

---

## 4. Debug U-Boot

### 4.1 U-Boot console commands

```bash
# Memory test:
=> mtest 0x80000000 0x90000000 0xAA55AA55
# Nếu fail → DDR không ổn định

# eMMC kiểm tra:
=> mmc dev 2 0   # switch to user area
=> mmc info
# MMC: capacity = 32 GiB, ...

# GPT partition listing:
=> part list mmc 2
# Partition Map for MMC device 2  --   Partition Type: EFI
#   Part    Start LBA       End LBA         Name
#     1     0x00000022      0x00000821      "bootloader"
#     2     0x00000822      0x00001021      "bootloader-backup"
#     3     0x00001022      0x00005021      "boot_a"
# ...

# Inspect boot.img:
=> ext4load mmc 2:3 0x90000000 boot.img
=> imi 0x90000000
# Image 0: Android boot image version 4
# Kernel:  0x90001000 ... size: 0x01234567
# Ramdisk: 0x91234567 ... size: 0x00ABCDEF

# Manual boot:
=> setenv bootargs "console=ttymxc2,115200 androidboot.hardware=imx95_evk"
=> booti 0x90001000 0x91234567 0x90000C00
```

### 4.2 Fastboot debug

```bash
# PC side:
fastboot devices     # list connected devices
fastboot getvar all  # all variables

# Nếu fastboot không enumerate:
# 1. Kiểm tra USB cable (data + power)
# 2. Check USB OTG port (thường là USB1 trên EVK)
# 3. Kiểm tra CONFIG_USB_GADGET=y trong U-Boot Kconfig
```

---

## 5. Debug Linux Kernel

### 5.1 Kernel không boot sau U-Boot

```bash
# Dấu hiệu: "Starting kernel..." → không có output gì

# Fix 1: earlycon (in kernel message trước khi UART driver load)
# Thêm vào bootargs:
earlycon=ec_imx6q,0x42690000,115200
# 0x42690000 = LPUART3 base addr trên i.MX95

# Fix 2: Kiểm tra DTB đúng board chưa:
# U-Boot: => fdt addr 0x88000000; fdt print /model
# phải là "NXP i.MX95 EVK board"

# Fix 3: Kernel Image corrupt?
# U-Boot: => imi 0x80400000
# phải show "Linux AArch64 Image"
```

### 5.2 Driver probe failures

```bash
# Toàn bộ probe errors:
dmesg | grep -E "probe|failed|error|unable" | head -50

# Audio drivers:
dmesg | grep -E "fsl-sai|fsl-spdif|fsl-esai|wm8.*|tlv320|tas5"

# Check device-driver binding:
ls -la /sys/bus/platform/devices/42650000.sai/driver
# Nếu không có symlink → driver chưa bind

# Manual bind:
echo "42650000.sai" > /sys/bus/platform/drivers/fsl-sai/bind

# Kiểm tra clock:
cat /sys/kernel/debug/clk/clk_summary | grep sai
```

### 5.3 Kernel panic decode

```bash
# Lưu panic output (ramoops):
dmesg -c   # hoặc
cat /sys/fs/pstore/console-ramoops-0

# Decode stack trace:
# Copy địa chỉ từ Call trace: section
# ví dụ: [<ffffffc012345678>] some_function+0x1c/0x80

addr2line -e vmlinux -a ffffffc012345678
# hoặc:
./scripts/faddr2line vmlinux some_function+0x1c/0x80

# Nếu không có vmlinux (production):
# Dùng /proc/kallsyms:
cat /proc/kallsyms | grep some_function
```

---

## 6. Debug Android Layer

### 6.1 Service crash

```bash
# Xem crash tombstone:
adb shell ls /data/tombstones/
adb pull /data/tombstones/tombstone_00

# Decode crash với ndk-stack:
ndk-stack -sym out/target/product/imx95_evk/symbols -dump tombstone_00

# HAL crash:
adb logcat -s "android.hardware.audio" -b crash
adb logcat -s "audioserver:F"

# Service status:
adb shell getprop init.svc.audioserver
# running / stopped / crashed / restarting
```

### 6.2 Audio-specific debug

```bash
# ALSA layer:
adb shell cat /proc/asound/cards
adb shell cat /proc/asound/pcm
adb shell tinymix                         # list all controls

# AudioFlinger:
adb shell dumpsys media.audio_flinger
# → Active tracks, output threads, routing

# CarAudioService:
adb shell dumpsys car_service | grep -A 20 "CarAudioService"
adb shell dumpsys car_service | grep -i "focus\|patch\|volume"

# HAL level:
adb shell dumpsys media.audio_policy
# → Registered outputs, active streams, routing
```

### 6.3 Boot loop debug

```bash
# Nếu Android boot loop:
# 1. Vào fastboot: adb reboot bootloader (hoặc hold VOL_DOWN + POWER)
# 2. Vào recovery: fastboot reboot recovery

# Từ recovery:
# mount /data, /system
# kiểm tra log: /data/system/dropbox/

# Last resort — wipe data:
fastboot -w

# Xem boot reason:
adb shell getprop ro.boot.bootreason
# "watchdog" → kernel watchdog timeout
# "kernel_panic" → kernel crash
# "oem_ps_hold" → power button long press
```

---

## 7. JTAG Setup — OpenOCD cho i.MX95

```
# Hardware: J-Link hoặc CMSIS-DAP probe
# Connector: JTAG 20-pin trên EVK (J28 thường)

# openocd config (community, có thể cần điều chỉnh):
source [find interface/jlink.cfg]
transport select jtag

set _CHIPNAME imx95
set _TARGETNAME $_CHIPNAME.cpu

jtag newtap $_CHIPNAME cpu -irlen 4 -expected-id 0x6BA00477

target create $_TARGETNAME aarch64 -chain-position $_CHIPNAME.cpu

init
halt
```

```bash
# GDB connection:
aarch64-linux-android-gdb vmlinux
(gdb) target remote :3333   # OpenOCD GDB server
(gdb) set architecture aarch64
(gdb) monitor reset halt
(gdb) break start_kernel
(gdb) continue
```
