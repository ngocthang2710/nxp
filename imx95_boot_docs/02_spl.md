# 02 — U-Boot SPL (NXP i.MX95)

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. SPL là gì và tại sao cần nó

SPL (Secondary Program Loader) = "U-Boot nhỏ", chạy trong **OCRAM (512KB)** vì DDR chưa sẵn sàng. Nhiệm vụ chính:

1. Init DDR (LPDDR5 trên EVK95)
2. Load ATF BL31 vào DDR
3. Load U-Boot Proper vào DDR
4. Handoff sang ATF (EL3)

```
OCRAM layout khi SPL chạy:
0x2000_0000 ┌─────────────┐
            │  SPL code   │  (~300KB compiled)
            │  + data     │
            ├─────────────┤
            │  SPL stack  │  (grow down)
            ├─────────────┤
            │  SPL heap   │
0x2007_FFFF └─────────────┘
```

---

## 2. Source Code Location

```
u-boot/
├── arch/arm/mach-imx/
│   ├── imx9/
│   │   ├── clock_imx9.c          ← Clock init cho i.MX9x
│   │   ├── soc.c                 ← SoC-level init
│   │   └── Makefile
│   ├── spl.c                     ← SPL entry point chung
│   └── imx-common/
│       └── ddr/
│           ├── ddr4_imx8mp.c     ← DDR4 (tham khảo)
│           └── lpddr4_imx8m.c    ← LPDDR4 (tham khảo)
│
├── board/freescale/imx95_evk/
│   ├── imx95_evk.c               ← Board-specific init
│   ├── lpddr5_timing.c           ← DDR timing parameters (generated)
│   └── Kconfig
│
├── common/spl/
│   ├── spl.c                     ← spl_init(), board_init_f_alloc_reserve()
│   └── spl_mmc.c                 ← Boot từ eMMC/SD
│
└── drivers/ddr/imx/
    ├── phy/                      ← DDR PHY training code
    └── ddr5/                     ← DDR5/LPDDR5 controller
```

**NXP downstream repo:**
```
https://github.com/nxp-imx/uboot-imx
Branch: lf-6.6.3_1.0.0 (Android 15 / Linux 6.6)
```

---

## 3. SPL Entry Point — Assembly Level

File: `arch/arm/cpu/armv8/start.S`

```asm
_start:
    /* CPU0: tiếp tục, CPU1-N: WFE */
    mrs x0, mpidr_el1
    and x0, x0, #0xFF       /* lấy core ID */
    cbnz x0, secondary_hold  /* core != 0 → wait */

    /* Setup exception vectors */
    ldr x0, =vectors
    msr vbar_el3, x0

    /* Disable MMU, caches */
    mrs x0, sctlr_el3
    bic x0, x0, #(1 << 0)   /* M bit: MMU off */
    msr sctlr_el3, x0

    /* Nhảy vào C: board_init_f() */
    bl board_init_f
```

---

## 4. board_init_f() — SPL Phase

File: `common/board_f.c` + `arch/arm/mach-imx/spl.c`

```c
/* Thứ tự init functions trong init_sequence_f[] */
static const init_fnc_t init_sequence_f[] = {
    setup_mon_len,        /* tính kích thước U-Boot */
    arch_cpu_init,        /* arch/arm/mach-imx/imx9/soc.c */
    /* i.MX95: init SCU (System Control Unit), sentinel */
    initf_malloc,
    log_init,
    initf_bootstage,
    setup_spl_handoff,
    arch_fsp_init,        /* FSP (Firmware Support Package) — NXP specific */
    timer_init,           /* ARM generic timer */
    spl_early_init,       /* parse device tree — SPL có FDT riêng */
    env_init,
    init_baud_rate,
    serial_init,          /* UART output từ đây */
    console_init_f,
    display_options,      /* in "U-Boot SPL xxxx" */
    checkcpu,
    /* ... */
    NULL,
};
```

### 4.1 arch_cpu_init() — i.MX95 specific

File: `arch/arm/mach-imx/imx9/soc.c`

```c
int arch_cpu_init(void)
{
    /* 1. Đọc ANATOP để verify SoC version */
    /* 2. Init Power Management (BBNSM) */
    /* 3. Config watchdog (WDOG) */
    /* 4. Enable OCRAM ECC nếu cần */

    /* i.MX95: giao tiếp với ELE (EdgeLock Enclave) để lấy SoC info */
    ele_get_info(&info);  /* drivers/misc/imx_ele/ */

    return 0;
}
```

---

## 5. DDR Init — LPDDR5

### 5.1 Flow tổng quan

```
spl_dram_init()
    │
    ├─ ddr_init()   [board/freescale/imx95_evk/lpddr5_timing.c]
    │       │
    │       ├─ dwc_ddrphy_phyinit_main()   ← PHY training (NXP blob)
    │       │       DDR PHY là IP từ Synopsys, training code là binary blob
    │       │       File: drivers/ddr/imx/phy/
    │       │
    │       ├─ ddrmc_init()                ← Setup DRAM controller registers
    │       │       File: drivers/ddr/imx/ddr5/ddr5_init.c
    │       │
    │       └─ dram_config_retention()     ← Setup cho suspend/resume
    │
    └─ DDR accessible tại 0x8000_0000
```

### 5.2 lpddr5_timing.c — cấu trúc quan trọng

```c
/* board/freescale/imx95_evk/lpddr5_timing.c */
/* File này được GENERATE bởi NXP DDR Tool (GUI), KHÔNG viết tay */

struct dram_timing_info dram_timing = {
    .ddrc_cfg = {
        /* DRAM controller registers */
        { .reg = DDRC_MSTR,   .val = 0x83080020 },
        { .reg = DDRC_RFSHTMG, .val = 0x0081008B },
        /* ... hàng trăm entries ... */
    },
    .ddrphy_cfg = {
        /* PHY init messages */
        /* 1D training, 2D training sequences */
    },
    .fsp_msg = {
        /* Frequency Set Point messages */
        [0] = { .drate = 800,  /* MHz */ ... },
        [1] = { .drate = 3200, /* MHz */ ... },
    },
};
```

### 5.3 Debug DDR lỗi

```bash
# Nếu SPL treo tại DDR training (không có UART output sau "DRAM: "):
# 1. Kiểm tra UART output:
#    "DRAM: " → bắt đầu training
#    Nếu không thấy gì sau đó → training fail, board reset

# 2. Debug qua JTAG — halt sau DDR init:
(gdb) break ddr_init
(gdb) continue
(gdb) next   # step through

# 3. Đọc DDR training log (nếu enable):
# Kconfig: CONFIG_IMX9_DDRPHY_PMU_TRAIN_DEBUG=y
# → in training messages qua UART

# 4. Thường gặp: lpddr5_timing.c sai (NXP tool generate với wrong freq)
#    Fix: re-generate với correct LPDDR5 die info từ vendor datasheet
```

---

## 6. spl_boot_device() — Quyết định boot từ đâu

File: `arch/arm/mach-imx/spl.c`

```c
u32 spl_boot_device(void)
{
    u32 boot_mode = imx9_get_boot_mode(); /* đọc SRC_SRESR register */

    switch (boot_mode & 0xF) {
    case BOOT_TYPE_SD:
        return BOOT_DEVICE_MMC1;  /* USDHC2 → SD slot */
    case BOOT_TYPE_MMC:
        return BOOT_DEVICE_MMC2;  /* USDHC3 → eMMC */
    case BOOT_TYPE_QSPI:
        return BOOT_DEVICE_SPI;   /* FlexSPI → NOR flash */
    default:
        return BOOT_DEVICE_NONE;
    }
}
```

**SRC_SRESR** = System Reset Controller, lưu boot reason + boot mode.

```c
/* Đọc boot mode từ SRC */
#define SRC_BASE_ADDR    0x44460000  /* i.MX95 */
#define SRC_SRESR_OFFSET 0x10

u32 imx9_get_boot_mode(void)
{
    return readl(SRC_BASE_ADDR + SRC_SRESR_OFFSET) >> 24;
}
```

---

## 7. Load ATF và U-Boot Proper

File: `common/spl/spl.c` → `spl_load_simple_fit()` hoặc `spl_load_imx_container()`

### 7.1 Container parsing

```c
/* common/spl/spl_imx_container.c */
int spl_load_imx_container(struct spl_image_info *spl_image,
                           struct spl_boot_device *bootdev,
                           unsigned long offset)
{
    /* 1. Đọc container header từ flash */
    read_data(offset, sizeof(struct container_hdr), buf);

    /* 2. Verify container tag (0x87) */
    hdr = (struct container_hdr *)buf;
    assert(hdr->tag == 0x87);

    /* 3. Parse image entries */
    for (i = 0; i < hdr->num_images; i++) {
        img = &hdr->img[i];

        /* Load từng image vào load_addr */
        read_data(offset + img->offset, img->size, img->dst);

        /* Entry types: */
        /* 0x03 = SPL (đã chạy rồi) */
        /* 0x04 = U-Boot proper */
        /* 0xA1 = ATF BL31 */
        /* 0xB0 = OPTEE */
    }

    /* 4. Set entry point = ATF BL31 entry */
    spl_image->entry_point = bl31_entry;
}
```

### 7.2 Memory layout sau khi SPL load xong

```
DDR (0x8000_0000):
┌────────────────────────┐ 0x8000_0000
│  ATF BL31              │ ~256KB
├────────────────────────┤ 0x8004_0000
│  (reserved / OPTEE)    │
├────────────────────────┤ 0x8400_0000
│  U-Boot proper         │ ~2MB
├────────────────────────┤ 0x8420_0000
│  U-Boot FDT            │
├────────────────────────┤
│  ...                   │
│  (free for kernel etc) │
└────────────────────────┘ 0x8000_0000 + DRAM_SIZE
```

---

## 8. Handoff sang ATF

File: `arch/arm/mach-imx/spl.c`

```c
void board_init_r(gd_t *dummy1, ulong dummy2)
{
    /* ... */
    spl_board_init();

    /* Cuối cùng: jump to ATF BL31 */
    /* SPL truyền thông tin qua struct spl_image_info */
    jump_to_image_no_args(&spl_image);
    /* Không return từ đây */
}
```

```c
/* arch/arm/lib/spl.c */
__noreturn void jump_to_image_no_args(struct spl_image_info *spl_image)
{
    typedef void __noreturn (*image_entry_noargs_t)(void);
    image_entry_noargs_t image_entry =
        (image_entry_noargs_t)spl_image->entry_point;

    debug("image entry point: 0x%lx\n", spl_image->entry_point);
    image_entry();  /* → BL31 entry */
}
```

**Quan trọng:** Khi jump sang ATF, CPU vẫn ở **EL3** (SPL chạy EL3). ATF tiếp quản EL3.

---

## 9. SPL Console Output — Timeline

```
U-Boot SPL 2024.04-lf-6.6.3+g... (May 2025 - 10:00:00)
Normal Boot
Trying to boot from MMC2
DDR: LPDDR5 3200MHz
DRAM: 8 GiB
Load Image from MMC2, offset 0x8000
Image: ATF @ 0x80000000, size 0x40000
Image: U-Boot @ 0x84000000, size 0x200000
Jumping to ATF...
```

---

## 10. Config quan trọng (Kconfig)

```
# arch/arm/mach-imx/Kconfig
CONFIG_SPL=y
CONFIG_SPL_FRAMEWORK=y
CONFIG_SPL_SERIAL=y
CONFIG_SPL_MMC=y
CONFIG_SPL_IMX_CONTAINER=y      # Load NXP container format

# DDR
CONFIG_IMX9_LPDDR5=y
CONFIG_SYS_SDRAM_BASE=0x80000000
CONFIG_SYS_SDRAM_SIZE=0x200000000   # 8GB

# OCRAM size cho SPL stack
CONFIG_SPL_STACK=0x20070000
CONFIG_SPL_MAX_SIZE=0x50000    # Max SPL binary size = 320KB
```

---

## 11. Common Issues

| Vấn đề | Triệu chứng | Debug |
|---|---|---|
| DDR timing sai | Treo sau "DRAM: ", random crash | Re-gen `lpddr5_timing.c` |
| Container offset sai | "spl: no image found" | Kiểm tra `CONFIG_SYS_MMCSD_RAW_MODE_U_BOOT_SECTOR` |
| OCRAM không đủ | SPL binary > `SPL_MAX_SIZE` | Giảm features trong SPL |
| ELE communication fail | "ele: get_info failed" | Kiểm tra ELE firmware trong container |
| UART không output | Không thấy "U-Boot SPL" | Kiểm tra pinmux UART3 (thường là debug UART) |
