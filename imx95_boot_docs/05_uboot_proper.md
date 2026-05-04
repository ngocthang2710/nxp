# 05 — U-Boot Proper (NXP i.MX95)

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Entry Point — Từ ATF về U-Boot

ATF BL31 handoff sang U-Boot proper ở **EL2** (hoặc EL1 nếu không có virtualization). CPU trạng thái Non-Secure.

```
ATF bl31_main()
    │
    └── el3_exit()
           │ ERET vào EL2
           ▼
    U-Boot _start (arch/arm/cpu/armv8/start.S)
           │
           ▼
    lowlevel_init() — minimal CPU setup EL2
           │
           ▼
    _main() (arch/arm/lib/crt0_64.S)
           │
           ▼
    board_init_f()  ← Phase 1: không dùng RAM (stack trong OCRAM/on-chip)
           │
           ▼
    relocate_code() ← Copy U-Boot lên đỉnh DDR
           │
           ▼
    board_init_r()  ← Phase 2: RAM sẵn sàng, full features
           │
           ▼
    run_main_loop() ← CLI hoặc autoboot
```

---

## 2. board_init_r() — Phase 2 Init Sequence

File: `common/board_r.c`

```c
static const init_fnc_t init_sequence_r[] = {
    initr_trace,
    initr_reloc,
    initr_caches,          /* Enable D-cache */
    initr_malloc,          /* Heap setup */
    initr_of_live,         /* Live DT (flattened FDT → live tree) */
    initr_dm,              /* Driver Model init */
    initr_board_early_init_r,
    initr_env,             /* Load environment từ eMMC/NOR */
    initr_clocks,          /* Finalize clock setup */
    initr_mmc,             /* MMC/eMMC init */
    initr_net,             /* Ethernet (Fastboot) */
    initr_fastboot,
    run_main_loop,         /* bootcmd execution */
    NULL,
};
```

### 2.1 Board-specific init

File: `board/freescale/imx95_evk/imx95_evk.c`

```c
int board_late_init(void)
{
    /* 1. Setup default boot environment */
    setup_boot_device();

    /* 2. Bootargs construction */
    /* Thêm serialno, androidboot.* args */
    board_set_androidboot_env();

    /* 3. PMIC voltage config cho production */
    setup_pmic_mode();

    /* 4. Check NAND/eMMC health */
    return 0;
}

/* Called từ board_init_r trước run_main_loop */
int board_init(void)
{
    /* Enable peripheral power rails */
    /* GPIO config */
    /* I2C early init cho PMIC */
    return 0;
}
```

---

## 3. Environment Loading

### 3.1 Vị trí environment

```
# Thường lưu trong eMMC raw partition:
# MMC3 (eMMC), boot partition hoặc user area

# Kconfig:
CONFIG_ENV_IS_IN_MMC=y
CONFIG_ENV_OFFSET=0x400000   # Offset trong eMMC (4MB)
CONFIG_ENV_SIZE=0x2000       # 8KB
CONFIG_SYS_MMC_ENV_DEV=2     # MMC device = USDHC3 (eMMC)
CONFIG_SYS_MMC_ENV_PART=1    # Partition 1 (boot partition)
```

### 3.2 Default environment

File: `include/configs/imx95_evk.h`

```c
#define CFG_EXTRA_ENV_SETTINGS \
    "image=Image\0" \
    "fdt_file=" CONFIG_DEFAULT_FDT_FILE "\0" \
    "fdt_addr_r=0x88000000\0" \
    "kernel_addr_r=0x80400000\0" \
    "ramdisk_addr_r=0x8a000000\0" \
    "bootcmd=run distro_bootcmd\0" \
    "androidboot=run boot_android\0"
```

### 3.3 Android-specific boot env

```bash
# Android U-Boot env (thực tế trên EVK):
=> printenv
bootcmd=run boot_android
boot_android=\
    ext4load mmc 2:3 ${kernel_addr_r} boot.img; \
    imxtract ${kernel_addr_r} kernel 0x80400000; \
    imxtract ${kernel_addr_r} fdt 0x88000000; \
    imxtract ${kernel_addr_r} ramdisk 0x8a000000; \
    bootm 0x80400000 0x8a000000 0x88000000
```

---

## 4. bootcmd — Android Boot Flow

### 4.1 Bootloader Stages và Partitions

```
eMMC layout (typical Android i.MX95):
GPT:
  bootloader  → SPL + ATF + U-Boot proper (flash.bin)
  boot        → boot.img (kernel + ramdisk + dtb)
  dtbo        → Device Tree Overlay
  vbmeta      → AVB metadata
  system      → Android system
  vendor      → Vendor partition
  userdata    → User data
  misc        → BCB (Bootloader Control Block)
```

### 4.2 BCB (Bootloader Control Block)

File: `drivers/fastboot/fb_fsl/fb_fsl_getvar.c`

```c
/* BCB trong 'misc' partition — quyết định boot slot và mode */
struct bootloader_message {
    char command[32];    /* "boot-recovery", "bootonce-bootloader" */
    char status[32];
    char recovery[1024];
    /* Android Things: */
    char stage[32];
    char slot_suffix[32]; /* "_a" hoặc "_b" */
    char reserved[192];
};

/* Read BCB trong U-Boot: */
int bcb_load(int dev, int part)
{
    return blk_dread(blk_desc, lba_start, lba_count, bcb_ptr);
}
```

### 4.3 A/B Slot Selection

```bash
# U-Boot check active slot từ BCB:
=> ab_select slot_name mmc 2#misc
# → "a" hoặc "b"
# → set bootargs "androidboot.slot_suffix=_a"

# Nếu slot_a fail quá nhiều lần → fallback sang slot_b
# Retry count lưu trong BCB
```

### 4.4 Load boot.img

```c
/* common/image-android.c */
int android_image_get_kernel(const struct andr_img_hdr *hdr, ...)
{
    /* boot.img header v3/v4 (Android 11+): */
    struct boot_img_hdr_v4 {
        uint8_t  magic[ANDR_BOOT_MAGIC_SIZE]; /* "ANDROID!" */
        uint32_t kernel_size;
        uint32_t ramdisk_size;
        uint32_t os_version;
        uint32_t header_size;
        uint32_t reserved[4];
        uint32_t header_version;  /* = 4 */
        uint8_t  cmdline[ANDR_BOOT_ARGS_SIZE];
        /* v4: signature_size ở cuối */
    };

    /* Load kernel tại kernel_addr_r */
    /* Load ramdisk tại ramdisk_addr_r */
    /* DTB từ vendor_boot.img hoặc dtbo partition */
}
```

---

## 5. Kernel Command Line Construction

U-Boot xây dựng `bootargs` cho kernel từ nhiều nguồn:

```bash
# 1. Base args từ env:
bootargs=console=ttymxc2,115200 earlycon=ec_imx6q,0x42690000,115200

# 2. Android-specific:
androidboot.hardware=imx95_evk
androidboot.dtbo_idx=0
androidboot.verifiedbootstate=green
androidboot.slot_suffix=_a
androidboot.serialno=01234567890ABCDEF

# 3. Memory map:
mem=6144M@0x80000000   # Nếu 8GB DDR, 2GB reserved

# 4. AVB args (nếu verified boot):
androidboot.vbmeta.hash_alg=sha256
androidboot.vbmeta.size=4096
androidboot.vbmeta.digest=<hash>
```

---

## 6. DTB/DTBO Loading và Overlay Apply

```c
/* drivers/of/fdtdec.c + common/image-fdt.c */
int image_setup_libfdt(bootm_headers_t *images, ...)
{
    /* 1. Load base DTB */
    /* 2. Load DTBO (Device Tree Blob Overlay) */
    fdt_overlay_apply(base_fdt, overlay_fdt);
    /* 3. Apply U-Boot fixups */
    fdt_fixup_memory(fdt, base_addr, size);
    fdt_fixup_ethernet(fdt);
    /* 4. Add chosen node (bootargs, etc.) */
}
```

### 6.1 DTBO cho variants

```bash
# Chọn đúng DTBO cho hardware variant:
# EVK có thể có nhiều expansion board → DTBO khác nhau

# U-Boot env:
dtbo_idx=0   # Index trong dtbo partition

# Board detect logic:
# board/freescale/imx95_evk/imx95_evk.c
int board_fit_config_name_match(const char *name)
{
    /* So sánh với board revision để chọn đúng DTB */
}
```

---

## 7. Fastboot Mode

### 7.1 Trigger fastboot

```bash
# Từ U-Boot CLI:
=> fastboot usb 0

# Hoặc qua BCB command:
# adb reboot bootloader
# → BCB command = "bootonce-bootloader"
# → U-Boot đọc BCB → vào fastboot
```

### 7.2 Fastboot commands quan trọng

```bash
# Flash partition:
fastboot flash boot boot.img
fastboot flash system system.img
fastboot flash vendor vendor.img
fastboot flash vbmeta vbmeta.img

# Unlock bootloader (disable AVB):
fastboot oem unlock

# Get variables:
fastboot getvar all
# → version-bootloader, product, slot-count, current-slot, etc.
```

---

## 8. U-Boot Debug

### 8.1 UART output stages

```
ATF → U-Boot entry:
"U-Boot 2024.04-lf-6.6.3+g... (May 2025)"
"CPU:   i.MX95 rev1.0 at 1800MHz"
"Model: NXP i.MX95 EVK board"
"DRAM:  8 GiB"           ← từ SPL, U-Boot proper verify
"Core:  260 devices, 26 uclasses"
"MMC:   FSL_SDHC: 0, FSL_SDHC: 1, FSL_SDHC: 2"
"Loading Environment from MMC..."
"Hit any key to stop autoboot: 2"
```

### 8.2 Debug commands

```bash
# Trong U-Boot CLI (hit any key):

# Kiểm tra memory:
=> md 0x80000000 100      # dump DDR
=> mtest 0x80000000 0x81000000  # memory test

# Kiểm tra eMMC:
=> mmc info                # MMC device info
=> mmc part                # GPT partitions
=> part list mmc 2         # List partitions MMC device 2

# Load và inspect boot.img:
=> ext4load mmc 2:3 0x90000000 boot.img
=> imi 0x90000000          # image info

# Kiểm tra environment:
=> printenv
=> setenv bootargs "console=ttymxc2,115200 ..."
=> saveenv

# Fastboot từ CLI:
=> fastboot usb 0
```

### 8.3 Common issues

| Issue | Debug | Fix |
|---|---|---|
| "Loading Environment from MMC... *** Warning" | Env chưa init hoặc sai offset | `saveenv` để write default |
| "MMC init failed" | USDHC clock/pinmux sai | Check DTS + Clock config |
| Kernel không boot | Sai fdt_addr_r | `imi` để xem DTB embedded trong boot.img |
| "Bad Linux AArch64 Image" | boot.img corrupt hoặc wrong format | Rebuild boot.img |
