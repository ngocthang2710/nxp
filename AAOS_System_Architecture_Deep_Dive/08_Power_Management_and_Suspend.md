# 08 — Power Management & Suspend/Resume

> **Scope:** CPMS → Wakelocks → kernel PM → PSCI → TF-A sleep → Wakeup sources.  
> Đặc biệt: Early Audio handling trong resume path.  
> Đối chiếu: **R-Car H3** vs **NXP i.MX95**.

---

## 1. User-Space PM: CarPowerManagementService (CPMS)

### CPMS Architecture

```
VHAL VEHICLE_AP_POWER_STATE_REQ property change (từ Power MCU / ECU)
        │
        ▼
VehicleHal.onPropertyEvent()
        │
        ▼
CarPowerManagementService.handleApPowerStateChange()
        │  [packages/services/Car/service/src/com/android/car/
        │   CarPowerManagementService.java]
        │
        ├─► Notify CarPowerStateListener (registered apps)
        │       → apps prepare for shutdown (save state)
        │
        ├─► PowerHandler.handlePowerStateChange()
        │       → state machine transitions
        │
        └─► Depending on state:
                SHUTDOWN_PREPARE → requestShutdownOnNextSuspend()
                SLEEP_ENTRY      → suspendWithTimeout()
                HIBERNATION_ENTRY → hibernateWithTimeout()
```

### CPMS State Machine

```java
// packages/services/Car/service/src/com/android/car/CarPowerManagementService.java

// Power states (mapped từ VHAL VehicleApPowerStateReq):
// WAIT_FOR_VHAL → ON → SHUTDOWN_PREPARE → SUSPEND_ENTER → SUSPEND_EXIT
// → ON (resume)

private void doHandleApPowerStateChange(
        int apPowerState, int param) {
    switch (apPowerState) {
    case VehicleApPowerStateReq.SHUTDOWN_PREPARE:
        // Notify listeners với timeout:
        sendPowerManagerEvent(CarPowerManager.STATE_SHUTDOWN_PREPARE);
        mHandler.sendMessageDelayed(H_SHUTDOWN_TIMEOUT, mShutdownPrepareTimeMs);
        break;
        
    case VehicleApPowerStateReq.SLEEP_ENTRY:
        // Trigger system suspend:
        mSystemInterface.enterDeepSleep();
        // → CarPowerManagementService$SystemInterfaceImpl.enterDeepSleep()
        //   → writeStringToFile("mem", "/sys/power/state")
        //     → kernel PM: pm_suspend(PM_SUSPEND_MEM)
        break;
    }
}
```

---

## 2. Wakelocks — Userspace & Kernel

### Android Wakelock (PowerManager)

```java
// frameworks/base/services/core/java/com/android/server/power/
// PowerManagerService.java

// CPMS acquires wakelock during shutdown sequence:
PowerManager.WakeLock wakeLock = mPowerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "CarPowerManagementService");
wakeLock.acquire(SHUTDOWN_TIMEOUT_MS);

// WakeLock → kernel via:
// frameworks/base/core/jni/android_os_PowerManager.cpp
//   nativeAcquireSuspendBlocker(env, clazz, name)
//     → SuspendBlockerImpl::acquire()
//       → write "CarPowerManagementService\n" to /sys/power/wake_lock
//         → kernel: pm_wake_lock() [kernel/power/wakelock.c]
//           → pm_stay_awake(&ws->active_sources)
```

**Kernel wakelock implementation:**
```c
// kernel/power/wakelock.c
ssize_t pm_wake_lock(const char *buf, size_t count)
{
    struct wakelock *wl;
    
    // Find or create wakelock by name
    wl = wakelock_lookup_add(buf, len, true);
    
    // Activate wakeup source
    __pm_stay_awake(wl->ws);
    // → kernel/power/wakeup_reason.c
    //   → ws->active = true → prevents system suspend
    
    return count;
}
```

---

## 3. Kernel PM: `pm_suspend()` Flow

### `pm_suspend(PM_SUSPEND_MEM)` State Machine

```c
// kernel/power/suspend.c
int pm_suspend(suspend_state_t state) {
    // PM_SUSPEND_MEM = "mem" (deep sleep / S3-like)
    
    // 1. Enter suspend state machine:
    error = enter_state(state);
    
    return error;
}

static int enter_state(suspend_state_t state) {
    // Phase 1: Prepare userspace
    suspend_prepare(state);
    //   → pm_notifier_call_chain(PM_SUSPEND_PREPARE)
    //   → freeze_processes()                    ← freeze all userspace tasks
    //       → try_to_freeze_tasks(true)
    //         → send_sig(SIGSTOP, ...) or freezer
    
    // Phase 2: Suspend devices (driver suspend callbacks)
    error = suspend_devices_and_enter(state);
    
    // Phase 3: Resume (after wakeup)
    resume_from_suspend:
    // → thaw_processes()
    // → pm_notifier_call_chain(PM_POST_SUSPEND)
    
    return error;
}
```

### `suspend_devices_and_enter()` — Driver Callbacks

```c
// drivers/base/power/main.c
int dpm_suspend_start(pm_message_t state) {
    // Iterate devices in REVERSE probe order:
    // (last probed = first suspended)
    
    // 1. dpm_prepare() → calls dev->pm_domain->ops.prepare()
    // 2. dpm_suspend() → calls driver's .suspend() callback
    
    list_for_each_entry_reverse(dev, &dpm_list, power.entry) {
        error = device_suspend(dev);
        // → dev->driver->pm->suspend(dev)
        //   e.g.:
        //   fsl_sai_suspend() [sound/soc/fsl/fsl_sai.c]
        //   rsnd_soc_suspend() [sound/soc/sh/rcar/core.c]
        //   rcar_dmac_suspend() [drivers/dma/sh/rcar-dmac.c]
    }
}

// Audio driver suspend (i.MX95 SAI):
// sound/soc/fsl/fsl_sai.c
static int fsl_sai_suspend(struct device *dev) {
    struct fsl_sai *sai = dev_get_drvdata(dev);
    
    // Save SAI register state
    regcache_cache_only(sai->regmap, true);
    regcache_mark_dirty(sai->regmap);
    
    // Disable clocks
    clk_disable_unprepare(sai->mclk_clk[sai->mclk_id[0]]);
    
    return 0;
}
```

---

## 4. PSCI Call → TF-A Sleep

### Kernel PSCI Interface

```c
// arch/arm64/kernel/psci.c
// drivers/firmware/psci/psci.c

// System suspend entry:
// kernel/power/suspend.c → suspend_enter() → platform_suspend_ops->enter()
// ARM platform: arch/arm/mach-*/pm.c → calls PSCI

// PSCI_FN_SYSTEM_SUSPEND:
static int psci_system_suspend(unsigned long unused) {
    return invoke_psci_fn(PSCI_FN_NATIVE(1_1, SYSTEM_SUSPEND),
                          virt_to_phys(cpu_resume),  // resume entry point
                          0, 0);
    // invoke_psci_fn → arm_smccc_smc() hoặc arm_smccc_hvc()
    // x0 = 0x8400_0008 (PSCI SYSTEM_SUSPEND)
    // x1 = resume_entry_point (physical address of cpu_resume)
}
```

**SMC to TF-A:**
```c
// lib/smccc/smccc.S (kernel)
// arm_smccc_smc(func_id, arg1, arg2, arg3, arg4, arg5, arg6, arg7, res)
SYM_FUNC_START(__arm_smccc_smc)
    smc #0          // EL1 → EL3 (TF-A handles)
    ldr x4, [sp]
    stp x0, x1, [x4, #ARM_SMCCC_RES_X0_OFFS]
    // ...
SYM_FUNC_END(__arm_smccc_smc)
```

### TF-A — PSCI System Suspend Handler

```c
// lib/psci/psci_system_off.c (TF-A)
int psci_system_suspend(uintptr_t entrypoint, u_register_t context_id) {
    // 1. Save CPU context (EL3 + NS-EL1 registers)
    cm_el1_sysregs_context_save(NON_SECURE);
    
    // 2. Call platform-specific suspend:
    psci_plat_pm_ops->system_suspend(&state_info);
    
    // For R-Car:
    // plat/renesas/rcar/rcar_pm.c → rcar_system_suspend()
    //   → Put DRAM into self-refresh mode
    //   → Gate all peripheral clocks via CPG
    //   → Configure PMIC for lowest power state
    //   → Configure wakeup sources in INTC_EX
    
    // For i.MX95:
    // plat/nxp/imx/imx95/imx95_psci.c → imx95_system_suspend()
    //   → GPC (General Power Controller) configuration
    //   → Put DDR into retention mode via DDR PHY
    //   → Configure wakeup via IOMUXC_GPR
    //   → ELE (EdgeLock Enclave) notified for security state
    
    // 3. Enter low power mode:
    wfi();    // Wait For Interrupt — actual sleep
    
    // 4. Resume path (after wakeup interrupt):
    // CPU wakes up here, restores context
    psci_cpu_on_start(target_cpu, &ep_info);
}
```

---

## 5. Wakeup Sources

### R-Car H3 Wakeup Sources

```c
// Wakeup sources trên R-Car H3:
// 1. CAN bus activity → CANFD IRQ → INTC_EX
// 2. GPIO (ignition signal) → GPIO IRQ
// 3. RTC alarm
// 4. SCIF (UART) break character
// 5. Timer (periodic wakeup)

// Configure wakeup trong TF-A suspend:
// plat/renesas/rcar/rcar_pm.c
static void rcar_system_suspend(const psci_power_state_t *target_state) {
    // Enable INTC_EX wakeup sources:
    // INTC_EX registers: 0xE61C0000
    // ICR1: Interrupt Control Register 1 (edge/level config)
    // INTMSKCLR00: clear mask to enable interrupt
    mmio_write_32(RCAR_INTC_EX_BASE + RCAR_ICR1, wakeup_source_config);
    mmio_write_32(RCAR_INTC_EX_BASE + RCAR_INTMSKCLR00, wakeup_irq_mask);
    
    // Configure CPG for minimal power:
    mmio_write_32(RCAR_CPG_BASE + RCAR_SMSTPCR0, ~allowed_clocks);
}
```

### i.MX95 Wakeup Sources

```c
// i.MX95 wakeup via GIC + GPC (General Power Controller)
// plat/nxp/imx/imx95/imx95_psci.c

static void imx95_pwr_domain_suspend(const psci_power_state_t *target_state) {
    // GPC Wake-up configuration:
    // GPC_CPU_CTRL: mask/unmask interrupt sources
    // GPC_IMR1..5: Interrupt Mask Registers
    
    // Enable CAN wakeup (FlexCAN interrupt):
    uint32_t irq = IMX95_IRQ_FLEXCAN1;  // e.g. GIC SPI 78
    imx_gpc_set_wake(irq, true);
    // → clear bit in GPC_IMR to unmask this IRQ as wakeup source
    
    // GIC system suspend (GICv3 must be put to retention):
    // GIC driver: drivers/irqchip/irq-gic-v3.c
    // gic_cpu_pm_notifier() → gic_cpu_save() → save redistribuor state
}

// Wakeup resume path (R-Car và i.MX95 tương tự):
// CPU wakes from WFI → TF-A resumes → restore GIC distributor
// → CPU back to EL1 (Linux) → cpu_resume() (arch/arm64/kernel/sleep.S)
//   → restore CPU registers, MMU re-enabled
//   → return to psci_cpu_suspend_finish()
//   → kernel PM resume path begins
```

---

## 6. Early Audio trong Resume Path

### Problem Statement

Khi system resume từ deep sleep, có window time từ khi Linux resume đến khi AudioFlinger/CarAudioService up trở lại. Trong Automotive, cần audio (chime, TTS) ngay khi resume.

### Solution: Early Audio via M7/CR7

```
[System Resume]
    │
    ├─► TF-A resume → Linux resumes (takes ~2-5 seconds to full AAOS)
    │
    ├─► M7 wakeup TRƯỚC Linux (hoặc đồng thời):
    │       M7 có thể re-init I2S/SAI trực tiếp
    │       M7 plays resume chime via direct PCM output
    │
    └─► Linux Audio fully up:
            1. SAI driver resume: fsl_sai_resume() re-init registers
            2. AudioFlinger resumes (PM unfreeze)
            3. M7 → rpmsg notify: "audio handoff"
            4. Linux takes over ALSA card
            5. M7 stops playing

// fsl_sai_resume() (i.MX95):
// sound/soc/fsl/fsl_sai.c
static int fsl_sai_resume(struct device *dev) {
    struct fsl_sai *sai = dev_get_drvdata(dev);
    
    // Re-enable clocks
    clk_prepare_enable(sai->mclk_clk[sai->mclk_id[0]]);
    
    // Restore SAI registers from cache
    regcache_cache_only(sai->regmap, false);
    regcache_sync(sai->regmap);
    // → writes all cached register values back to hardware
    
    return 0;
}
```

**Android side — CarPowerManagementService resume:**
```java
// packages/services/Car/service/src/com/android/car/CarPowerManagementService.java
// Sau khi system resume:

private void handleWakeUpFromSleep(int wakeUpReason) {
    // 1. Notify VHAL về wakeup:
    sendVhalPowerState(VehicleApPowerStateReport.WAIT_FOR_VHAL);
    
    // 2. Notify CarPowerStateListeners:
    sendPowerManagerEvent(CarPowerManager.STATE_SUSPEND_EXIT);
    
    // 3. Audio service resume:
    // CarAudioService.release() was called on suspend
    // Now re-init:
    mCarAudioService.release();
    mCarAudioService.init();
    // → re-setup audio patches, re-register focus listeners
}
```

---

## 7. PM Notifiers — Driver Hook Points

```c
// kernel/power/notifier.c
// Drivers register PM notifiers để get callbacks:

static int audio_pm_notifier(struct notifier_block *nb,
                              unsigned long event, void *data)
{
    switch (event) {
    case PM_SUSPEND_PREPARE:
        // Before freeze: save state, drain buffers
        audio_drain_all_streams();
        break;
        
    case PM_POST_SUSPEND:
        // After resume: restore
        audio_restore_state();
        break;
    }
    return NOTIFY_OK;
}

// Register:
register_pm_notifier(&audio_pm_nb);
// source: drivers/base/power/main.c → pm_notifier_call_chain()
```

---

## 8. Power Domain (GENPD) — HAL Level

```c
// drivers/base/power/domain.c — Generic Power Domain

// R-Car SoC domains:
// plat/renesas/rcar/rcar_pm.c (TF-A) defines HW domains
// Kernel side: drivers/soc/renesas/r8a77951-sysc.c
const struct rcar_sysc_info r8a77951_sysc_info = {
    .areas = r8a77951_sysc_areas,
    .num_areas = ARRAY_SIZE(r8a77951_sysc_areas),
};
// Areas include: CA57 cluster, CA53 cluster, A3VP (Video Processing), A3VC (Video Capture)
// Audio DMA uses A3SY (System) domain — always on

// i.MX95 power domains:
// drivers/soc/imx/imx93-pd.c (closest upstream, i.MX95 similar)
// GPC (General Power Controller) manages domains:
// MEDIAMIX, GPUMIX, VPUMIX domains can be power-gated
// Audio (AUDIOLESS domain) = always-on in automotive config
```

---

## 9. Source Code Quick Reference

```
# User-space (Android)
packages/services/Car/service/src/com/android/car/
├── CarPowerManagementService.java        ← CPMS state machine
└── hal/PowerHalService.java              ← VHAL power property handling

frameworks/base/services/core/java/com/android/server/power/
├── PowerManagerService.java              ← WakeLock management
└── Notifier.java

# Kernel PM
kernel/power/
├── suspend.c                             ← pm_suspend(), enter_state()
├── wakelock.c                            ← pm_wake_lock() userspace wakelock
└── main.c                                ← freeze_processes()

drivers/base/power/
├── main.c                                ← dpm_suspend_start(), device_suspend()
└── domain.c                              ← GENPD (power domains)

# PSCI / TF-A interface
drivers/firmware/psci/psci.c              ← psci_system_suspend()
arch/arm64/kernel/psci.c
lib/smccc/smccc.S                         ← arm_smccc_smc()

# TF-A (platform-specific)
plat/renesas/rcar/rcar_pm.c               ← R-Car system suspend/resume
plat/nxp/imx/imx95/imx95_psci.c          ← i.MX95 system suspend/resume

# Audio PM callbacks
sound/soc/fsl/fsl_sai.c                   ← fsl_sai_suspend/resume (i.MX95)
sound/soc/sh/rcar/core.c                  ← rsnd_soc_suspend/resume (R-Car)

# GIC PM (save/restore on suspend)
drivers/irqchip/irq-gic-v3.c             ← gic_cpu_pm_notifier()
```
