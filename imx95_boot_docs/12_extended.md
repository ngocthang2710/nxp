# 12 — Extended Topics

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## A. Memory Map (Full System)

```
Physical Address Space — i.MX95 + 8GB LPDDR5
═══════════════════════════════════════════════

0x0000_0000 ┌──────────────────────┐
            │ Boot ROM (~96KB)     │ aliased here at reset
0x0001_7FFF ├──────────────────────┤
            │ (reserved/periph)    │
0x2000_0000 ├──────────────────────┐
            │ OCRAM (512KB)        │ SPL runtime
0x2007_FFFF ├──────────────────────┤
            │ (more SRAM blocks)   │
0x4000_0000 ├──────────────────────┤
            │ Peripheral space     │
            │  LPUART3: 4269_0000  │
            │  SAI3:    4265_0000  │
            │  GIC:     4800_0000  │
            │  MU1:     4423_0000  │
            │  SRC:     4446_0000  │
            │  GPC:     4457_0000  │
            │  OCOTP:   4735_0000  │
            │  USDHC3:  4268_0000  │
            │  FlexSPI: 425e_0000  │
0x7FFF_FFFF ├──────────────────────┤
0x8000_0000 ├══════════════════════╡ ← DDR START
            │ ATF BL31 (256KB)     │ 0x8000_0000 (reserved-memory, no-map)
0x8004_0000 ├──────────────────────┤
            │ (ATF heap/stack)     │
0x8040_0000 ├──────────────────────┤
            │ Kernel Image         │ load addr in boot.img
0x8840_0000 ├──────────────────────┤ (~30MB kernel)
            │ DTB                  │ 0x8800_0000
0x8820_0000 ├──────────────────────┤
            │ Ramdisk              │ 0x8A00_0000
0x8C00_0000 ├──────────────────────┤
            │ OP-TEE (32MB)        │ 0x8E00_0000 (reserved-memory, no-map)
0x9000_0000 ├──────────────────────┤
            │ M7 firmware (16MB)   │ reserved-memory, no-map
0x9100_0000 ├──────────────────────┤
            │ Vring / RPMsg        │ shared with M7
0x9200_0000 ├──────────────────────┤
            │                      │
            │ Linux Kernel memory  │ kmalloced, vmalloc
            │ Android userspace    │
            │ (free DDR)           │
            │                      │
0x1_7FFF_FFFF└──────────────────────┘ 8GB limit (0x1_8000_0000 - 1)
```

---

## B. TrustZone Architecture

### B.1 World separation

```
                Non-Secure World          │  Secure World
                                          │
EL0  │ Android Apps (APK, .so)           │  Trusted Apps (TAs)
     │ /vendor/bin, /system/bin           │  Keymaster TA
     │                                    │  Widevine DRM TA
─────┼────────────────────────────────────┼───────────────────────
EL1  │ Linux Kernel                       │  OP-TEE OS
     │ Android Framework                  │  (optee_os)
─────┼────────────────────────────────────┼───────────────────────
EL2  │ Hypervisor (KVM, optional)         │
─────┼────────────────────────────────────┴───────────────────────
EL3  │         ATF BL31 — Secure Monitor (both worlds)
     │         SMC dispatcher
     │         PSCI, SiP services
```

### B.2 SCR (Secure Configuration Register)

```c
/* ATF sets SCR_EL3 before dropping to lower EL */
/* When dropping to Linux (non-secure): */
SCR_EL3.NS  = 1    /* Non-secure */
SCR_EL3.IRQ = 1    /* Route IRQ to EL3 */
SCR_EL3.FIQ = 1    /* Route FIQ to EL3 */
SCR_EL3.EA  = 1    /* Route SError to EL3 */
SCR_EL3.RW  = 1    /* EL1 is AArch64 */
SCR_EL3.HCE = 1    /* Hypervisor Call Enable */
```

### B.3 TZASC (TrustZone Address Space Controller)

```c
/* plat/imx/imx95/imx95_bl31_setup.c */
static void imx9_tzc380_setup(void)
{
    /* Region 0: Default — no access (safe default) */
    tzc380_configure_region(0,
        TZC_ATTR_REGION_NS_NONE | TZC_ATTR_REGION_SIZE_4G,
        0x00000000);

    /* Region 1: Secure (ATF + OP-TEE) */
    tzc380_configure_region(1,
        TZC_ATTR_REGION_S_RDWR,
        0x8E000000 | TZC_ATTR_REGION_SIZE_64M);

    /* Region 2: Non-secure (Linux) */
    tzc380_configure_region(2,
        TZC_ATTR_REGION_NS_RDWR,
        0x80000000 | TZC_ATTR_REGION_SIZE_128M);
    /* ... additional regions ... */

    tzc380_set_action(TZC_ACTION_INT);  /* Interrupt on violation */
}
```

### B.4 KeyMint HAL → TEE path

```
Android Keystore (Java)
        │
        ▼
KeyMintService (AIDL HAL)
/vendor/bin/hw/android.hardware.security.keymint-service
        │
        ▼
libteec.so (TEE client library)
        │ ioctl(/dev/tee0)
        ▼
optee driver (drivers/tee/optee/)
        │ SMC
        ▼
ATF → OP-TEE
        │
        ▼
Keymaster TA (Trusted Application)
        └─ RSA/AES/HMAC operations in secure world
```

---

## C. Boot Time Optimization

### C.1 Đo và baseline

```bash
# Android bootchart (chi tiết nhất):
adb shell mkdir -p /data/bootchart
adb shell 'echo "5" > /data/bootchart/stop'  # stop after 5 seconds
adb reboot
# Wait for boot
adb pull /data/bootchart /tmp/bootchart_data
# Xem bằng: bootchart --png /tmp/bootchart_data

# Kernel initcall timing:
# bootargs: initcall_debug
dmesg | grep "initcall" | sort -t' ' -k4 -n | tail -20
# → Tìm driver nào init chậm nhất

# Android boot milestones:
adb logcat -b events -d | grep boot_progress | \
    awk '{print $1, $2, $NF}' | sort
```

### C.2 DDR training speedup

```c
/* Lưu training result vào dedicated partition/area: */

/* Sau training lần đầu: */
#define DDR_TRAINING_CACHE_OFFSET  0x7F000  /* Near end of bootloader partition */
#define DDR_TRAINING_MAGIC         0xDDCA11ED

struct ddr_cache_header {
    uint32_t magic;
    uint32_t crc32;    /* CRC của cached params */
    uint32_t version;  /* increment khi timing thay đổi */
};

/* SPL: kiểm tra cache trước khi training */
int spl_dram_init_with_cache(void)
{
    if (load_ddr_cache(&cache) == 0 &&
        cache.magic == DDR_TRAINING_MAGIC &&
        verify_crc(&cache) == 0) {
        /* Áp dụng cached training result */
        apply_ddr_cache(&cache);
        return 0;  /* Skip 1D+2D training → save ~1s */
    }
    /* Full training */
    ddr_init();
    save_ddr_cache(&cache);
    return 0;
}
```

### C.3 U-Boot optimization

```
# Giảm autoboot countdown:
CONFIG_BOOTDELAY=0   # Không chờ (production build)
# Hoặc:
CONFIG_BOOTDELAY=1   # 1 giây

# Disable không cần thiết:
# CONFIG_CMD_NET=n    (nếu không dùng network boot)
# CONFIG_CMD_NFS=n
# CONFIG_DISPLAY_BOARDINFO_LATE=n
```

### C.4 Kernel boot optimization

```
# bootargs thêm:
quiet           # Giảm console output
loglevel=0      # Suppress kernel messages (production)

# Kconfig:
CONFIG_INITRAMFS_COMPRESSION_NONE=y  # Không nén ramdisk → nhanh hơn ~200ms
# (đánh đổi: ramdisk size lớn hơn)

# Parallel driver init:
CONFIG_ASYNC_RAID6_TEST=n  # Tắt test không cần thiết

# Multithread probe (Linux 5.x+):
CONFIG_PROBE_THREADS=y
```

### C.5 Android optimization

```makefile
# device/nxp/imx95_evk/device.mk

# Preopt dex (thực hiện dex2oat lúc build, không lúc runtime):
WITH_DEXPREOPT := true
DONT_DEXPREOPT_PREBUILTS := false

# Bỏ preloaded-classes không dùng:
# frameworks/base/config/preloaded-classes → trim list

# Disable không cần:
PRODUCT_PROPERTY_OVERRIDES += \
    persist.sys.disable_rescue=true \
    ro.config.low_ram=false
```

---

## D. BSP Customization Structure

### D.1 File hierarchy

```
device/nxp/imx95_evk/               ← Board config
├── AndroidProducts.mk              ← PRODUCT definition
├── BoardConfig.mk                  ← Low-level build config
│   ├── TARGET_BOOTLOADER_BOARD_NAME
│   ├── BOARD_AVB_ENABLE := true
│   ├── BOARD_KERNEL_CMDLINE
│   └── TARGET_KERNEL_SOURCE
├── device.mk                       ← Package list, properties
├── fstab.imx95_evk                 ← Partition mount
├── init.imx95_evk.rc               ← Board init script
├── manifest.xml                    ← HAL declarations (VINTF)
├── compatibility_matrix.xml        ← Required HALs
└── sepolicy/                       ← SELinux

vendor/nxp/imx/                     ← Vendor-specific
├── hal/
│   ├── audio/                      ← Audio HAL (IModule impl)
│   ├── vehicle/                    ← VHAL
│   └── power/                      ← Power HAL
├── drivers/                        ← Out-of-tree kernel modules
└── configs/
    ├── audio_policy_configuration.xml
    └── car_audio_configuration.xml

kernel_imx/                         ← NXP kernel fork
├── arch/arm64/boot/dts/freescale/
│   ├── imx95.dtsi                  ← SoC-level DTS
│   ├── imx95-evk.dts               ← Board DTS
│   └── imx95-evk-*.dts             ← Variants
└── drivers/                        ← NXP downstream drivers
```

### D.2 Thêm custom hardware (ví dụ: TAS5828 amplifier)

```bash
# 1. DTS:
# arch/arm64/boot/dts/freescale/imx95-evk.dts
# Thêm I2C device + sound card binding

# 2. Kernel driver:
# drivers/sound/soc/codecs/tas5828.c (nếu chưa có)

# 3. Audio HAL (AIDL):
# vendor/nxp/imx/hal/audio/ → thêm device port

# 4. audio_policy_configuration.xml:
# Thêm devicePort TAS5828, route từ mixer port

# 5. car_audio_configuration.xml:
# Map zone → device

# 6. Build:
make -j$(nproc) bootimage vendorimage
```

---

## E. HAL Tham Gia Boot

```
Kernel: device_initcall(fsl_sai_driver_init)
        → /dev/snd/controlC2, pcmC2D0p created
        [~T+4s]
             │
             ▼
VINTF manifest check (servicemanager)
/vendor/etc/vintf/manifest.xml
        [~T+7s]
             │
             ▼
HAL service binary start (init.rc)
/vendor/bin/hw/android.hardware.audio.core-service
        → opens /dev/snd/* via tinyalsa
        → registers IModule/default với binder
        [~T+7.5s]
             │
             ▼
AudioFlinger connects
frameworks/av/services/audioflinger/AudioFlinger.cpp
AudioFlinger::loadHalInterfaces()
        → IModule::getAudioPorts()
        → IModule::getAudioRoutes()
        [~T+8s]
             │
             ▼
AudioPolicyService
        → load audio_policy_configuration.xml
        → AudioPolicyManager::initialize()
        [~T+8.2s]
             │
             ▼
CarAudioService
        → connect IAudioControl AIDL HAL
        → load car_audio_configuration.xml
        → setup audio zones, volume groups
        [~T+9s]
             │
             ▼
System ready: AudioManager API available to apps
        [~T+10s]
```

---

## F. Binder Sẵn sàng — Timeline

```
T+3.5s   Kernel: binder_init() → /dev/binder, /dev/hwbinder, /dev/vndbinder
          misc_register(&binder_miscdev)

T+6.0s   init: start servicemanager
          → mở /dev/binder
          → register "manager" service

T+6.1s   init: start hwservicemanager
          → mở /dev/hwbinder
          → register HIDL service registry (Android 11/12)

T+6.2s   init: start vndservicemanager (nếu có)

T+7.0s   HAL services register:
          android.hardware.audio.core.IModule/default
          android.hardware.automotive.audiocontrol.IAudioControl/default

T+8.0s   system_server starts
          → ProcessState::self()->startThreadPool()
          → Binder thread pool ready (16 threads mặc định)

T+8.5s   AudioService ready
          → AudioSystem::setErrorCallback
          → Connected tới AudioFlinger via binder

T+9.0s   CarAudioService ready
          → Connected tới IAudioControl HAL
          → Audio focus stack ready

T+10.0s  App binder calls fully functional
```

### F.1 Debug Binder

```bash
# Xem registered services:
adb shell service list | grep -i audio
# Audio Engine: [android.media.IAudioService]
# audio: [android.media.IAudioService]

# Binder stats:
adb shell cat /sys/kernel/debug/binder/stats | head -30

# Binder transactions trace:
adb shell cat /sys/kernel/debug/binder/transactions

# AIDL services:
adb shell dumpsys -l | grep -i audio

# Check HAL binder:
adb shell dumpsys media.audio_flinger | grep "HAL\|module\|device"
```
