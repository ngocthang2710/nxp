# 01 — SoC Init & Chain of Trust

> **Scope:** Boot ROM → SBL/SPL → TF-A (EL3) → OP-TEE (S-EL1) → U-Boot (EL2/NS-EL1) → AVB 2.0 → DTB load.  
> Đối chiếu: **Renesas R-Car H3 (R8A779x)** vs **NXP i.MX95 (EVK95)**.

---

## 1. Boot ROM Execution (PBL)

### State Machine Cốt Lõi

Boot ROM thực thi từ internal ROM (execute-in-place), không phụ thuộc external memory. Nhiệm vụ duy nhất: xác định boot source, load stage tiếp theo vào SRAM/OCRAM, và nhảy vào đó.

```
[Power-on Reset]
      │
      ▼
[Boot ROM — EL3, AArch64 or AArch32 legacy]
      │
      ├─► Đọc boot strap pins / eFuse boot config
      │       R-Car:  MD[14:0] pins → BOOT_DEV (eMMC/HyperFlash/SCIF)
      │       i.MX95: BOOT_CFG fuses → BT_DEV_SEL (eMMC/SD/SPI NOR)
      │
      ├─► (Nếu Secure Boot enabled) Verify signature của SBL/SPL
      │       R-Car:  RSA-2048/4096, cert chain trong header của IPL image
      │       i.MX95: HABv4 / AHAB (Advanced High Assurance Boot)
      │                   → authenticate IVT + DCD + image via CAAM
      │
      └─► Copy SBL/SPL vào SRAM → branch
```

### R-Car H3 — Boot ROM Specifics

- **Boot ROM base:** `0xEB100000` (internal ROM, 128 KB)
- **IPL (Initial Program Loader):** Renesas proprietary binary (`bootparam_sa0.srec`, `bl2.srec`); chứa mini BL2 do Renesas ký.
- **Secure boot check:** Thực hiện qua `MFISSOFTMD` register + RSA signature check trong Boot ROM firmware (closed source). Renesas gọi là **Renesas Secure Factory**.
- **SRAM load target:** `CR7 SRAM` (`0xE6300000`, 512 KB) hoặc `CA57/CA53 SRAM` tùy stage.
- **Source:** Closed source Boot ROM, nhưng reference flow tại:  
  `plat/renesas/rcar/bl2_plat_setup.c` (TF-A) — đây là điểm TF-A tiếp nhận.

### NXP i.MX95 — Boot ROM Specifics

- **Boot ROM base:** `0x00000000` (aliased), thực tế `ROM_BASE = 0x1900_0000`.
- **HABv4 / AHAB:** i.MX95 dùng **AHAB (Advanced High Assurance Boot)**, thay thế HABv4 của các chip cũ.
  - AHAB chạy trên **EdgeLock Enclave (ELE)** — dedicated security MCU (Cortex-M33 based).
  - Boot ROM call ELE để authenticate container image (`.imx` format với IVT2).
  - **IVT2 structure:** `boot_data`, `dcd` (Device Configuration Data), `csf` (Command Sequence File cho HAB signatures).
- **OCRAM load target:** `0x20480000` (OCRAM, 1 MB trên i.MX95).
- **Key source:** ELE OTP / Super Root Key (SRK) fuses.

---

## 2. Chain of Trust (CoT) — Xác Thực Chữ Ký

### Khái niệm CoT trong context này

```
OTP/eFuse (Root of Trust) 
    → Root Public Key Hash baked vào chip
    → Sign BL2 với Root Private Key (offline, HSM)
    → BL2 verify BL31 (TF-A) → BL31 verify BL32 (OP-TEE) → ...
    → Mỗi stage chỉ chạy nếu signature valid
```

### R-Car CoT Implementation

TF-A cho R-Car implement CoT tại:

```
trusted-firmware-a/
├── plat/renesas/rcar/
│   ├── rcar_trusted_boot.c          ← CoT descriptor entries
│   ├── rcar_rotpk.S                 ← embed Root of Trust Public Key
│   └── include/platform_def.h      ← key IDs, cert IDs
└── drivers/auth/
    ├── auth_mod.c                   ← auth_verify_img() — entry point
    ├── mbedtls/mbedtls_crypto.c    ← RSA/SHA operations
    └── tbbr/tbbr_cot_common.c      ← TBBR CoT descriptors
```

**Key function call chain:**
```c
// plat/renesas/rcar/bl2_plat_setup.c
bl2_plat_get_bl3x_meminfo()
    └─► bl2_main()  [lib/bl2/bl2_main.c]
            └─► load_auth_image()  [lib/fip/fip.c + drivers/auth/auth_mod.c]
                    └─► auth_mod_verify_img()
                            └─► crypto_lib->verify_signature()
                                    → mbedtls_pk_verify()
```

**CoT chain cho R-Car (TBBR compliant):**
```
ROTPK (in eFuse/OTP)
  └─ Trusted Boot Firmware BL2 Certificate
        └─ Trusted Key Certificate
              ├─ BL31 (TF-A) Key Cert → BL31 Content Cert → bl31.bin
              ├─ BL32 (OP-TEE) Key Cert → BL32 Content Cert → bl32.bin
              └─ BL33 (U-Boot) Key Cert → BL33 Content Cert → u-boot.bin
```

### NXP i.MX95 CoT Implementation

i.MX95 sử dụng **AHAB container format** thay vì FIP + X.509 cert chain:

```
imx-mkimage/
└── iMX95/
    ├── soc.mak                  ← flash.bin build rules
    └── mkimage_imx8.c           ← parse/create AHAB container

NXP CST (Code Signing Tool):
    cst --o csf_output.bin --i csf_input.txt
        → generate CSF (Command Sequence File)
        → csf contains: install_key, authenticate_data commands
```

**AHAB Container structure:**
```c
// Defined in NXP imx-mkimage / ELE firmware spec
struct ahab_container_hdr {
    uint8_t  version;
    uint16_t length;
    uint8_t  tag;           // 0x87 for container
    uint32_t flags;
    uint16_t sw_version;
    uint8_t  fuse_version;
    uint8_t  num_images;
    uint16_t sig_blk_offset;
    // ...
};
// Source: NXP AN12079 + ELE API Reference Manual
```

---

## 3. Trusted Firmware-A (TF-A) — EL3 Initialization

### Entry Point & EL3 Setup

```asm
// lib/el3_runtime/aarch64/context.S  (upstream TF-A)
// plat/renesas/rcar/aarch64/plat_helpers.S  (R-Car specific)

plat_get_my_entrypoint:
    // Đọc boot reason: cold boot vs warm boot (CPU_ON)
    // R-Car: đọc RCAR_BOOT_KIND_BASE
    // i.MX95: đọc SRC_A55C0_STAT register

// core TF-A cold boot path:
// bl1/bl1_main.c → bl1_main()
// bl2/bl2_main.c → bl2_main()
// bl31/bl31_main.c → bl31_main()
```

**bl31_main() — EL3 runtime setup:**
```c
// bl31/bl31_main.c
void bl31_main(void)
{
    /* 1. Platform-specific EL3 init */
    bl31_platform_setup();          // GIC init, power domain init
    
    /* 2. Register Runtime Exception Handlers */
    bl31_register_bl32_init(&bl32_init);    // OP-TEE init hook
    
    /* 3. Initialize SPDs (Secure Payload Dispatchers) */
    // opteed/opteed_main.c → opteed_setup()
    
    /* 4. Prepare Non-secure entry (U-Boot/hypervisor) */
    bl31_prepare_next_image_entry();
    
    /* 5. el3_exit() → drop to NS-EL2/EL2 */
}
```

### R-Car vs i.MX95 — GIC Initialization

| Điểm so sánh | R-Car H3 | i.MX95 |
|---|---|---|
| GIC version | GIC-500 (GICv3) | GIC-700 (GICv3.1) |
| GIC base addr | `0xF1000000` | `0x48000000` |
| TF-A driver | `drivers/arm/gic/v3/gicv3_main.c` | same driver, diff platform_def.h |
| R-Car plat setup | `plat/renesas/rcar/rcar_gicv3.c` | `plat/nxp/s32/s32_gicv3.c` (tham khảo i.MX) |

```c
// plat/renesas/rcar/rcar_gicv3.c
void plat_arm_gic_driver_init(void) {
    gicv3_driver_init(&rcar_gic_data);
    // rcar_gic_data.gicd_base = RCAR_GICD_BASE (0xF1000000)
    // rcar_gic_data.gicr_base = RCAR_GICR_BASE (0xF1060000)
}
```

---

## 4. OP-TEE Initialization (TrustZone, S-EL1)

### Luồng khởi động OP-TEE

```
TF-A bl31_main()
    └─► opteed_init()  [bl31/opteed/opteed_main.c — trong TF-A SPD]
            └─► bl31_prepare_next_image_entry() với image = BL32
                    └─► OP-TEE entry: optee/core/arch/arm/kernel/entry_a64.S
                            └─► generic_entry_a64 → __text_start
                                    └─► main_init()  [core/kernel/init.c]
                                            ├─► thread_init_primary()
                                            ├─► malloc_add_pool()
                                            ├─► tee_ta_init()          ← TA manager
                                            └─► tee_svc_crypt_init()   ← crypto init
```

**SMC interface (Normal World ↔ Secure World):**
```c
// OP-TEE OS: core/arch/arm/kernel/thread_spmc.S
// TF-A SPD: bl31/opteed/opteed_main.c

// NS World gọi SMC #0 để invoke OP-TEE:
smc #0  // với x0 = TEESMC32_CALL_RETURN_FROM_RPC hoặc OPTEE_SMC_CALL_WITH_ARG

// TF-A bắt tại EL3, dispatch sang opteed_smc_handler():
opteed_smc_handler()  [opteed/opteed_main.c]
    └─► cm_el1_sysregs_context_restore(SECURE)  ← restore OP-TEE context
    └─► el3_exit() → enter S-EL1 (OP-TEE)
```

### Shared Memory (NShmem) Setup

```c
// OP-TEE: core/arch/arm/mm/core_mmu.c
// Vùng shared memory giữa NS và Secure world:
// R-Car:  OPTEE_SHMEM_START = 0x47E00000 (config trong conf.mk)
// i.MX95: OPTEE_SHMEM_START = 0xFE000000 (trong imx95 platform config)

// TF-A phân bổ vùng này trong secure_partition_setup():
// plat/renesas/rcar/rcar_security.c → rcar_configure_mmu_el3()
```

---

## 5. U-Boot và Android Verified Boot (AVB 2.0)

### U-Boot Entry & Board Init

```c
// arch/arm/lib/crt0_64.S (U-Boot)
_start:
    bl  save_boot_params
    bl  lowlevel_init        // platform UART, watchdog minimal init
    bl  _main
        └─► board_init_f()  [common/board_f.c]
                ├─► arch_cpu_init()     // R-Car: rcar_gen3_init_cpu() trong arch/arm/mach-renesas/
                │                       // i.MX95: arch/arm/mach-imx/imx95/soc.c → spl_init()
                ├─► dram_init()         // DDR init (nếu chưa làm ở SPL)
                └─► board_init_r() [common/board_r.c]
                        ├─► initr_dm()          // Driver Model init
                        ├─► initr_mmc()         // eMMC/SD init
                        └─► run_main_loop()
                                └─► bootcmd execution
```

**R-Car U-Boot specifics:**
```
# u-boot-renesas (BSP fork):
arch/arm/mach-renesas/
├── rcar-gen3-common.c    ← rcar_gen3_init() — PLL, clock, MSTP
├── salvator-x.c          ← board_init() cho H3 Salvator
└── dram_init.c           ← QoS settings + DRAM training init

# DDR init thực sự thực hiện ở BL2 (TF-A), U-Boot chỉ detect size:
drivers/ddr/renesas/ (không tồn tại — DDR done in TF-A BL2)
# → plat/renesas/rcar/ddr/ trong TF-A repo
```

**i.MX95 U-Boot specifics:**
```
# u-boot-imx (NXP fork):
board/freescale/imx95_evk/
├── imx95_evk.c           ← board_init(), power_init_board()
└── lpddr5_timing.c       ← LPDDR5 timing tables

# SPL DDR init:
drivers/ddr/imx/imx9/ddrphy_utils.c  ← ddrphy_trained_csr_load()
```

### AVB 2.0 — libavb Integration

```
U-Boot AVB flow:
    run bootcmd
        └─► "avb init 0; avb verify; bootm ..."

# AVB support trong U-Boot:
lib/avb/
├── libavb/
│   ├── avb_slot_verify.c    ← avb_slot_verify() — entry point chính
│   ├── avb_vbmeta_image.c   ← avb_vbmeta_image_verify()
│   └── avb_hashtree_descriptor.c  ← verify dm-verity descriptor
└── avb_sysdeps_posix.c
```

**avb_slot_verify() internal flow:**
```c
// lib/avb/libavb/avb_slot_verify.c
AvbSlotVerifyResult avb_slot_verify(
        AvbOps* ops,
        const char* const* requested_partitions,
        const char* ab_suffix,        // "_a" hoặc "_b"
        AvbSlotVerifyFlags flags,
        AvbHashtreeErrorMode hashtree_error_mode,
        AvbSlotVerifyData** out_data)
{
    // 1. Load vbmeta partition → avb_vbmeta_image_verify()
    //    → verify RSA signature vs embedded AVB key
    // 2. Walk chain partitions (vbmeta_system, vbmeta_vendor)
    // 3. For each partition in requested_partitions:
    //    → load_and_verify_hash_partition() hoặc
    //    → load_and_verify_hashtree_partition() (dm-verity)
    // 4. Populate out_data->cmdline với androidboot.vbmeta.* props
}
```

**vbmeta structure (binary layout):**
```c
// lib/avb/libavb/avb_vbmeta_image.h
typedef struct AvbVBMetaImageHeader {
    uint8_t  magic[AVB_MAGIC_LEN];       // "AVB0"
    uint32_t required_libavb_version_major;
    uint32_t required_libavb_version_minor;
    uint64_t authentication_data_block_size;
    uint64_t auxiliary_data_block_size;
    uint32_t algorithm_type;             // AVB_ALGORITHM_TYPE_SHA256_RSA4096
    uint64_t hash_offset;                // offset trong auth block
    uint64_t hash_size;
    uint64_t signature_offset;
    uint64_t signature_size;
    // ... descriptors follow in auxiliary block
} AVB_ATTR_PACKED AvbVBMetaImageHeader;
```

### DTB và DTO (Device Tree Overlay) Loading

```c
// U-Boot: load DTB sau khi AVB verify xong

// R-Car flow:
// board/renesas/salvator-x/salvator-x.c
int board_late_init(void) {
    // 1. Load base DTB: r8a77951-salvator-xs.dtb
    // 2. Load DTO: r8a77951-salvator-xs-panel.dtbo (optional overlays)
    // 3. Apply overlays: fdt_overlay_apply()  [lib/fdtdec.c]
}

// i.MX95 flow:
// board/freescale/imx95_evk/imx95_evk.c
int board_late_init(void) {
    // Tương tự — load imx95-19x19-evk.dtb
    // NXP dùng "fdtfile" env variable:
    // setenv fdtfile imx95-19x19-evk.dtb
}

// AVB truyền dt_overlay info qua androidboot.dtbo_idx:
// → U-Boot parse và apply DTBO từ dtbo partition
// Source: common/android_bootloader.c → android_bootloader_boot_kernel()
//         → android_dt_overlay_load() (nếu CONFIG_ANDROID_BOOT_IMAGE_CMDLINE)
```

---

## 6. So Sánh Tổng Thể: R-Car H3 vs i.MX95

| Giai đoạn | R-Car H3 | NXP i.MX95 |
|---|---|---|
| Boot ROM | Internal ROM @ 0xEB100000 | Internal ROM @ 0x19000000 |
| Secure Boot HW | Renesas Secure Factory (custom) | EdgeLock Enclave (ELE, Cortex-M33) |
| Boot Image Format | Renesas IPL (proprietary header) | AHAB Container |
| Signature Algorithm | RSA-2048 (ROM), RSA-4096 (TF-A CoT) | RSA-4096 / ECDSA P-521 |
| SPL Role | Không dùng SPL; BL2 trong TF-A làm DDR init | SPL (u-boot-spl) hoặc BL2 (TF-A) làm DDR init |
| TF-A Path | `plat/renesas/rcar/` | `plat/nxp/imx/imx95/` (NXP TF-A fork) |
| OP-TEE Platform | `core/arch/arm/plat-rcar/` | `core/arch/arm/plat-imx/` |
| AVB OPS backend | U-Boot `lib/avb/` + `drivers/mmc/` | Identical |
| DTB Location | `arch/arm64/boot/dts/renesas/` | `arch/arm64/boot/dts/freescale/` |

---

## 7. Source Code Quick Reference

```
# TF-A (upstream) — https://git.trustedfirmware.org/TF-A/trusted-firmware-a.git
plat/renesas/rcar/
├── bl2_plat_setup.c         ← BL2 platform init (R-Car)
├── rcar_trusted_boot.c      ← CoT descriptors
├── rcar_gicv3.c             ← GIC init
└── aarch64/plat_helpers.S   ← low-level CPU init

plat/nxp/imx/imx95/          ← NXP downstream TF-A fork
├── bl31_setup.c
└── imx95_psci.c             ← PSCI implementation

# OP-TEE OS — https://github.com/OP-TEE/optee_os
core/arch/arm/plat-rcar/     ← R-Car platform
core/arch/arm/plat-imx/      ← i.MX platform
core/arch/arm/kernel/
├── entry_a64.S              ← OP-TEE AArch64 entry
└── init.c                   ← main_init()

# U-Boot AVB
lib/avb/libavb/avb_slot_verify.c
common/android_bootloader.c
```
