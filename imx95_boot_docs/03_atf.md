# 03 — ARM Trusted Firmware (ATF / TF-A) — NXP i.MX95

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Vai trò ATF trong hệ thống

```
EL3 (ATF BL31) — Chạy suốt vòng đời hệ thống, không chỉ lúc boot
                 Đây là "Secure Monitor" — luôn resident trong DDR

┌──────────────────────────────────────────────┐
│  EL0  │ App (Android Java/native)            │
├───────┤                                       │
│  EL1  │ Linux Kernel / Android               │ Non-Secure World
├───────┤                                       │
│  EL2  │ Hypervisor (nếu có)                  │
├───────┴──────────────────────────────────────┤
│  EL3  │ ATF BL31 (Secure Monitor)            │ Secure World gate
├───────┴──────────────────────────────────────┤
│  EL1S │ OP-TEE (Trusted OS)                  │ Secure World
└──────────────────────────────────────────────┘
```

ATF xử lý:
- **PSCI** (Power State Coordination Interface) — CPU on/off/suspend
- **SMC calls** từ Linux (EL1 → EL3)
- **Secure services** — RNG, TRNG, key management qua ELE
- **Platform-specific** — NXP SoC power management

---

## 2. Source Code

```
arm-trusted-firmware/ (TF-A)
├── plat/imx/
│   ├── common/
│   │   ├── imx_sip_handler.c     ← SiP SMC handlers (NXP-specific SMCs)
│   │   ├── imx_sip_svc.c
│   │   └── lpuart_console.c      ← Early UART cho ATF debug
│   └── imx95/
│       ├── platform.mk           ← Build config
│       ├── imx95_bl31_setup.c    ← bl31_platform_setup(), bl31_plat_arch_setup()
│       ├── imx95_psci.c          ← PSCI callbacks
│       ├── imx95_topology.c      ← Core topology (Cortex-A55 cluster)
│       └── include/
│           └── platform_def.h    ← Memory map, GIC base addr, etc.
│
├── lib/psci/
│   ├── psci_main.c               ← psci_cpu_on(), psci_system_suspend()
│   ├── psci_common.c             ├─ State machine
│   └── psci_on.c                 └─ CPU_ON flow
│
├── drivers/
│   ├── arm/gic/                  ← GICv4 init
│   └── nxp/
│       └── ele/                  ← EdgeLock Enclave driver

NXP downstream:
https://github.com/nxp-imx/imx-atf
Branch: lf-6.6.3_1.0.0
```

---

## 3. BL31 Boot Flow

### 3.1 Entry Point

File: `bl31/aarch64/bl31_entrypoint.S`

```asm
func bl31_entrypoint
    /* Đến đây từ SPL jump */
    /* CPU vẫn ở EL3 */

    /* 1. Save arguments từ BL2 (SPL):
       x0 = address of bl31_params
       x1 = address of platform params
       x2, x3 = reserved
    */

    /* 2. Reset system registers */
    bl  reset_regs

    /* 3. Init C runtime (BSS clear, stack setup) */
    bl  bl31_setup

    /* 4. Jump to bl31_main() */
    bl  bl31_main

    /* Không return — bl31_main() không return */
```

### 3.2 bl31_main()

File: `bl31/bl31_main.c`

```c
void bl31_main(void)
{
    /* 1. Platform-specific setup */
    bl31_platform_setup();       /* plat/imx/imx95/imx95_bl31_setup.c */

    /* 2. Architecture setup (MMU, caches, exception vectors) */
    bl31_plat_arch_setup();

    /* 3. Init runtime services (PSCI, SDEI, SPM, ...) */
    runtime_svc_init();
    /*   → psci_setup()
         → register SMC handlers
    */

    /* 4. Init next EL image info */
    /* Nếu có OP-TEE: setup BL32 (EL1S) entry */
    /* Sau đó: setup BL33 (U-Boot proper, EL2/EL1 NS) entry */

    /* 5. Hand off sang BL32 (OP-TEE) hoặc BL33 (U-Boot) */
    el3_exit();
    /* → jump vào U-Boot proper ở EL2 (non-secure) */
}
```

### 3.3 bl31_platform_setup() — i.MX95

File: `plat/imx/imx95/imx95_bl31_setup.c`

```c
void bl31_platform_setup(void)
{
    /* 1. Init GIC (GICv3/v4 trên i.MX95) */
    plat_imx_gic_driver_init();
    plat_imx_gic_init();

    /* 2. Init UART cho ATF debug messages */
    console_lpuart_register(IMX_BOOT_UART_BASE, IMX_BOOT_UART_CLK_IN_HZ,
                            IMX_CONSOLE_BAUDRATE, &console);

    /* 3. ELE (EdgeLock Enclave) driver init */
    /* ATF dùng ELE cho secure services: RNG, key storage */
    imx_ele_init();

    /* 4. Topology setup — đăng ký cores với PSCI */
    /* i.MX95: 6x Cortex-A55 = 1 cluster, 6 CPUs */
}
```

---

## 4. PSCI Implementation

### 4.1 PSCI Overview trên i.MX95

```
Linux gọi: echo 1 > /sys/bus/cpu/devices/cpu1/online
    │
    ▼
kernel/cpu.c → cpu_up() → __cpu_up()
    │
    ▼
arch/arm64/kernel/smp.c → boot_secondary()
    │ SMC call: PSCI_CPU_ON
    ▼
ATF EL3: psci_cpu_on()
    │
    ▼
imx95_psci.c: imx_pwr_domain_on()
    │ → Release core từ WFE
    ▼
Secondary core boots
```

### 4.2 psci_cpu_on()

File: `lib/psci/psci_on.c`

```c
int psci_cpu_on(u_register_t target_cpu,
                uintptr_t entrypoint,
                u_register_t context_id)
{
    /* 1. Validate target_cpu MPIDR */
    target_idx = plat_core_pos_by_mpidr(target_cpu);
    if (target_idx == -1) return PSCI_E_INVALID_PARAMS;

    /* 2. Check current state */
    /* Nếu core đã ON → return PSCI_E_ALREADY_ON */

    /* 3. Setup entry point info */
    cm_set_next_eret_context(NON_SECURE);
    ep_info->pc = entrypoint;    /* nơi secondary core sẽ nhảy vào */

    /* 4. Platform wake core */
    psci_plat_pm_ops->pwr_domain_on(target_cpu);
    /* → imx95_pwr_domain_on() */

    /* 5. Transition state machine */
    psci_set_pwr_domains_to_run(PLAT_MAX_PWR_LVL);

    return PSCI_E_SUCCESS;
}
```

### 4.3 imx95_pwr_domain_on() — Platform specific

File: `plat/imx/imx95/imx95_psci.c`

```c
int imx_pwr_domain_on(u_register_t mpidr)
{
    unsigned int core_id = MPIDR_AFFLVL0_VAL(mpidr);

    /* i.MX95: dùng SRC (System Reset Controller) để release core */
    /* Mỗi core có 1 bit trong SRC_GPR để set entry point */

    /* Set secondary entry point */
    mmio_write_32(SRC_BASE_ADDR + SRC_GPR(core_id * 2),
                  (uint32_t)imx_mailbox_base);

    /* Release core từ reset */
    /* SRC_SCR: clear SRC_SCR_COREn_RST bit */
    mmio_clrbits_32(SRC_BASE_ADDR + SRC_SCR,
                    (1 << (BP_SRC_SCR_CORE_RST + core_id)));

    /* Send event để wake WFE */
    dmbsy();
    sev();   /* Send Event instruction */

    return PSCI_E_SUCCESS;
}
```

---

## 5. SMC Interface — Linux → ATF

### 5.1 SMC Call Categories

```
SMC Function ID format: [31] = FastCall/Yield, [30:24] = Type, [15:0] = ID

Type 0x04 = ARM Architecture (PSCI)
Type 0x06 = SiP (Silicon Provider = NXP-specific)
Type 0x05 = Platform (generic platform)
```

### 5.2 NXP SiP SMCs (i.MX specific)

File: `plat/imx/common/imx_sip_svc.c`

```c
/* SMC IDs NXP định nghĩa */
#define IMX_SIP_DDR_DVFS         0xC2000004  /* DDR frequency scaling */
#define IMX_SIP_GPC              0xC2000003  /* GPC (power gating) */
#define IMX_SIP_CPUFREQ          0xC2000001  /* CPU frequency */
#define IMX_SIP_NOC_LPCG_CTRL    0xC200000B  /* Clock gating */
#define IMX_SIP_OTP_WRITE        0xC200000F  /* eFuse write */
```

### 5.3 Gọi SMC từ kernel

File: `arch/arm64/kernel/smccc-call.S` (kernel)

```c
/* drivers/soc/imx/soc-imx.c */
static void imx_sip_call(u64 fid, u64 a1, u64 a2, u64 a3)
{
    struct arm_smccc_res res;
    arm_smccc_smc(fid, a1, a2, a3, 0, 0, 0, 0, &res);
    /* res.a0 = return value từ ATF */
}
```

---

## 6. OP-TEE Integration (nếu có)

```
ATF boot flow với OP-TEE:
SPL → ATF BL31 → BL32 (OP-TEE, EL1S) → BL33 (U-Boot, EL1NS)

Khi Linux cần Trusted Application:
Linux TEE driver → SMC → ATF → OP-TEE
```

Trong NXP Android 15 EVK, OP-TEE thường được dùng cho:
- Widevine DRM key storage
- Android Keystore (KeyMint HAL → TA)
- RPMB access

---

## 7. ATF Memory Map

```
/* plat/imx/imx95/include/platform_def.h */

#define BL31_BASE     0x80000000   /* ATF thường ở đầu DDR */
#define BL31_SIZE     0x00040000   /* 256KB */
#define BL31_LIMIT    (BL31_BASE + BL31_SIZE)

/* BL32 (OP-TEE) nếu có */
#define BL32_BASE     0x8e000000
#define BL32_SIZE     0x02000000   /* 32MB cho OP-TEE */

/* Shared memory giữa ATF và OP-TEE */
#define IMX_OPTEE_SHARE_MEM_BASE  0x8fc00000
#define IMX_OPTEE_SHARE_MEM_SIZE  0x00400000
```

---

## 8. Suspend/Resume trong ATF

### 8.1 System Suspend Flow

```
Linux: echo mem > /sys/power/state
    │
    ▼ (sẽ detail hơn trong file 09_str.md)
psci_system_suspend()
    │
    ▼
imx95_system_off() / imx95_system_suspend()
    │
    ├─ Save GIC state
    ├─ Notify ELE để save secure state
    ├─ Config wakeup sources (IOMUXC_GPR, GPC_IMR)
    └─ WFI (CPU0 cuối cùng)
```

### 8.2 Resume

```
Wakeup interrupt
    │
    ▼
ATF resume entry (đăng ký qua PSCI)
    │
    ├─ Restore platform state
    ├─ Re-init GIC
    └─ Return to Linux kernel (non-secure EL1)
```

---

## 9. Debug ATF

### 9.1 Enable ATF debug log

```bash
# Build ATF với debug:
make PLAT=imx95 DEBUG=1 LOG_LEVEL=50 bl31
# LOG_LEVEL: 0=none, 10=error, 20=notice, 30=warn, 40=info, 50=verbose

# UART output từ ATF (cùng UART với U-Boot, trước kernel):
NOTICE:  BL31: v2.10.0(debug):
NOTICE:  BL31: Built: May 2025
INFO:    BL31: Initializing runtime services
INFO:    BL31: cortex_a55: CPU workaround for erratum 1530924 was applied
INFO:    PSCI: Suspend is available
```

### 9.2 Debug PSCI CPU_ON failure

```bash
# Trong kernel:
dmesg | grep -i "psci\|cpu.*online\|smp"

# Nếu secondary core không lên:
# "CPU1: failed to come online" → PSCI_CPU_ON return error

# Kiểm tra ATF PSCI error codes:
# PSCI_E_SUCCESS     = 0
# PSCI_E_NOT_SUPPORTED = -1
# PSCI_E_INVALID_PARAMS = -2
# PSCI_E_DENIED = -3
# PSCI_E_ALREADY_ON = -4
# PSCI_E_ON_PENDING = -5
# PSCI_E_INTERN_FAIL = -6
```

### 9.3 Trace SMC calls

```bash
# Kernel ftrace SMC:
echo 1 > /sys/kernel/debug/tracing/events/arm_smccc/enable
cat /sys/kernel/debug/tracing/trace | grep smccc
```

---

## 10. Cortex-A55 Errata trong ATF

i.MX95 dùng Cortex-A55 r2p0. ATF tự động apply workarounds:

```c
/* lib/cpus/aarch64/cortex_a55.S */
/* Errata 1530924: Speculative prefetch */
/* Errata 1221012: Data cache clean/invalidate */
/* Errata 1827429: L1 cache data corruption */

/* Check apply status: */
/* ATF log: "cortex_a55: CPU workaround for erratum XXXXXXX was applied" */
```
