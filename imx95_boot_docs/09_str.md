# 09 — Suspend-To-RAM (STR / S2R)

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Tổng quan STR Flow

```
Android: echo mem > /sys/power/state
    │ (hoặc PowerManager.goToSleep())
    ▼
[Android PowerManagerService]
    │ → WakeLock release
    │ → Screen off
    ▼
[Linux PM Core: kernel/power/suspend.c]
    │ suspend_prepare()
    │ suspend_devices_and_enter(PM_SUSPEND_MEM)
    ▼
[Driver PM callbacks: .suspend()]
    (thứ tự ngược: leaf first, root last)
    │
    ▼
[CPU suspend: arch/arm64/kernel/suspend.c]
    │ CPU1-5 offline trước (PSCI CPU_OFF)
    │ CPU0: cpu_suspend() → SMC → PSCI CPU_SUSPEND
    ▼
[ATF EL3: psci_cpu_suspend()]
    │ Save secure state (GIC, ELE)
    │ Config wakeup sources (GPC_IMR)
    ▼
[Platform: imx95_pwr_domain_suspend()]
    │ → SoC enters STOP/DSM mode
    │ → PMIC đưa rails về low-power
    │
    │ ... system sleeping ...
    │
    │ Wakeup event (RTC, CAN, USB, GPIO)
    ▼
[ATF: resume path]
    │ Restore GIC redistributor
    ▼
[CPU0 resume: cpu_resume()]
    │ Restore MMU, caches, registers
    ▼
[Driver PM: .resume()]
    (thứ tự thuận: root first, leaf last)
    ▼
[CPU1-5 brought back online via PSCI CPU_ON]
    ▼
[Android: screen on]
```

---

## 2. Core Sleep/Wake Order

### 2.1 Suspend order

```
CPU5 offline → CPU4 offline → CPU3 offline → CPU2 offline → CPU1 offline
                                                              (PSCI CPU_OFF)
        ↓
CPU0: suspend last
  kernel/power/suspend.c: suspend_enter()
  → cpu_suspend() → ATF
  → platform enters STOP mode
```

```c
/* arch/arm64/kernel/smp.c */
void __cpu_die(unsigned int cpu)
{
    cpu_ops[cpu]->cpu_die(cpu);
    /* calls psci_cpu_die() → SMC PSCI_CPU_OFF */
}

/* lib/psci/psci_off.c */
int psci_cpu_off(void)
{
    /* Chạy trên core đang tắt */
    /* Lưu core state */
    /* ATF: đánh dấu core OFF, disable redistributor */
    psci_do_cpu_off(PSCI_POWER_STATE_TYPE_POWER_DOWN);
    /* Core này WFI mãi, ATF có thể power gate */
}
```

### 2.2 Resume order

```
Wakeup interrupt → GIC nhận ở ATF (EL3)
        ↓
ATF resume CPU0 → restore platform state
        ↓
CPU0 runs → Driver resume
        ↓
PSCI CPU_ON cho CPU1..5 (theo SMP hotplug)
        ↓
Tất cả core online
```

---

## 3. ATF PSCI Suspend Implementation

File: `plat/imx/imx95/imx95_psci.c`

```c
static void imx_pwr_domain_suspend(
    const psci_power_state_t *target_state)
{
    /* 1. Lưu GIC CPU interface */
    if (is_cpu_off(target_state))
        plat_imx_gic_cpuif_disable();

    /* 2. Nếu system suspend (tất cả CPUs off): */
    if (is_system_suspend(target_state)) {
        /* Lưu GIC distributor state */
        plat_imx_gic_save();

        /* ELE: save secure key state */
        imx_ele_suspend();

        /* Config wakeup sources qua GPC */
        imx_gpc_set_wakeup_sources();

        /* Request PMIC low-power mode qua I2C (nếu có) */
        pmic_enter_standby();
    }
}

static void imx_pwr_domain_on_finish(
    const psci_power_state_t *target_state)
{
    /* Resume: restore GIC */
    if (is_system_suspend(target_state)) {
        plat_imx_gic_restore();
        plat_imx_gic_init();
    }
    plat_imx_gic_cpuif_enable();
}
```

---

## 4. Wakeup Sources Configuration

```c
/* GPC (General Power Controller) — i.MX95 */
/* GPC_IMR: Interrupt Mask Register */
/* Set bit = mask (không wake), clear bit = allow wake */

/* arch/arm64/boot/dts/freescale/imx95-evk.dts */
/* Wakeup sources thường gặp trên Automotive: */

rtc@... {
    wakeup-source;   /* RTC alarm */
};

flexcan1@... {
    wakeup-source;   /* CAN bus activity */
};

usbotg1@... {
    wakeup-source;   /* USB VBUS insertion */
};

gpio-keys {
    power-button {
        gpios = <&gpio5 0 GPIO_ACTIVE_LOW>;
        wakeup-source;
        linux,code = <KEY_POWER>;
    };
};
```

---

## 5. Audio HAL Suspend/Resume

```c
/* sound/soc/fsl/fsl_sai.c */
static int fsl_sai_runtime_suspend(struct device *dev)
{
    struct fsl_sai *sai = dev_get_drvdata(dev);

    /* 1. Disable SAI TX/RX */
    regmap_update_bits(sai->regmap, FSL_SAI_TCSR,
                       FSL_SAI_CSR_TERE, 0);

    /* 2. Disable clocks */
    clk_disable_unprepare(sai->bus_clk);
    clk_disable_unprepare(sai->mclk_clk[sai->mclk_id[0]]);

    /* 3. Audio codec power down (nếu có codec driver) */
    /* → codec .suspend() callback */

    return 0;
}

static int fsl_sai_runtime_resume(struct device *dev)
{
    struct fsl_sai *sai = dev_get_drvdata(dev);

    /* 1. Re-enable clocks */
    clk_prepare_enable(sai->bus_clk);
    clk_prepare_enable(sai->mclk_clk[sai->mclk_id[0]]);

    /* 2. Restore SAI registers */
    regcache_cache_only(sai->regmap, false);
    regcache_sync(sai->regmap);

    return 0;
}
```

---

## 6. Cortex-M7 trong STR

```
Khi A55 suspend, M7 có thể:
1. Tiếp tục chạy (vì clock domain khác)
2. Vào WFI (nếu firmware tự quản lý)
3. Bị gated bởi GPC (nếu system goes to DSM)

Automotive use case:
  M7 chạy CAN monitoring khi A55 sleep
  Khi có CAN message quan trọng → M7 gửi wakeup tới A55
  qua MU interrupt → GPC wakeup source

Config:
  GPC: enable M7→A55 wakeup path
  MU1 TX interrupt unmask trong GPC_IMR
```

---

## 7. Debug STR Issues

```bash
# Enable PM verbose debug:
echo 1 > /sys/power/pm_debug_messages
echo 1 > /sys/power/pm_print_times

# Trigger suspend:
echo mem > /sys/power/state

# Xem device suspend time (tìm device chậm):
cat /sys/kernel/debug/suspend_stats
# output: last_failed_dev, last_failed_step, success count

# Nếu suspend bị block bởi wakelock:
cat /sys/kernel/debug/wakeup_sources
# Cột "active_count" và "prevent_suspend_time"

# Trace suspend flow:
echo 1 > /sys/kernel/debug/tracing/events/power/enable
echo mem > /sys/power/state
cat /sys/kernel/debug/tracing/trace | grep -E "suspend|resume|freeze"

# Xem wakeup interrupt:
cat /sys/power/pm_wakeup_irq
# → IRQ number gây wake

# Map IRQ tới device:
cat /proc/interrupts | grep <irq_number>
```

---

## 8. Common STR Failures

| Failure | Triệu chứng | Root Cause | Fix |
|---|---|---|---|
| Không suspend | "suspend: abort" | WakeLock active | `cat /sys/kernel/debug/wakeup_sources` tìm holder |
| Suspend OK, không wake | Board chết | Wakeup source không config | Add `wakeup-source` vào DTS node |
| Wake nhưng không resume | Kernel panic sau resume | Driver không handle resume | Check driver `.resume()` callback |
| Audio noise sau resume | Codec mất cấu hình | regcache không sync | Kiểm tra `regcache_sync()` trong resume |
| M7 không wake A55 | Timeout | MU interrupt masked | Check GPC_IMR config cho MU irq |
