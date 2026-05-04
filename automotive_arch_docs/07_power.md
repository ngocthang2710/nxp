# 07 — Power Management
> Internal Tier-1 Reference | Android Automotive
> Suspend/Resume, DVFS, Wakeup Sources, Thermal

---

## 1. Android Automotive Power Model

```
Automotive differs from mobile: car has ignition states (ACC/ON/OFF)
NOT use Android's screen-off power model

┌────────────────────────────────────────────────────────────┐
│  CarPowerManagementService (CPMS)                          │
│  packages/services/Car/service/src/com/android/car/       │
│                                                            │
│  States:                                                   │
│    WAIT_FOR_VHAL                                           │
│    ON                                                      │
│    SHUTDOWN_PREPARE  ← CPMS broadcasts to all services     │
│    DEEP_SLEEP_ENTRY                                        │
│    DEEP_SLEEP_EXIT                                         │
│    HIBERNATION_ENTRY (Android 14+)                         │
└──────────────────────┬─────────────────────────────────────┘
                       │ VehicleHAL prop: AP_POWER_STATE_REQ
                       ▼
                   VHAL (SOME/IP/CAN → Power MCU)
```

---

## 2. Suspend/Resume Flow

### 2.1 Android → Linux Suspend

```
CarPowerManagementService receives SHUTDOWN_PREPARE
  │
  ├─ Broadcast ACTION_SHUTDOWN to all apps (5s timeout)
  ├─ CarAudioService.release() → stop all streams
  ├─ CarPropertyService → flush pending events
  │
  └─ Call VHAL: AP_POWER_STATE_REPORT = DEEP_SLEEP_ENTRY
                │
                ▼
           Power MCU acknowledges
                │
                ▼
        CPMS calls PowerManagerService.goToSleep()
                │
                ▼
        kernel: echo mem > /sys/power/state
                │
                ├─ Device driver .suspend() callbacks
                │    ├─ fsl_sai_suspend(): drain DMA, stop clocks
                │    ├─ tas5828_suspend(): power down amplifier
                │    └─ imx95_suspend(): configure wakeup sources
                │
                └─ CPU enters WFI (Wait For Interrupt)
```

### 2.2 Wakeup Sources

```
Automotive wakeup triggers:
  1. Ignition ON (GPIO wakeup from Power MCU)
  2. Remote start (CAN message → Power MCU → GPIO)
  3. OTA update scheduled (RTC alarm)
  4. Phone call (BT wakeup)

Configure wakeup sources in kernel:
```

```c
// In platform driver suspend():
static int imx95_audio_suspend(struct device *dev) {
    struct imx95_audio_priv *priv = dev_get_drvdata(dev);
    
    // Stop DMA
    regmap_update_bits(priv->regmap, REG_SAI_TCSR, SAI_TCSR_TE, 0);
    
    // Disable clocks
    clk_disable_unprepare(priv->bus_clk);
    clk_disable_unprepare(priv->mclk);
    
    return 0;
}

static int imx95_audio_resume(struct device *dev) {
    struct imx95_audio_priv *priv = dev_get_drvdata(dev);
    
    // Re-enable clocks
    clk_prepare_enable(priv->bus_clk);
    clk_prepare_enable(priv->mclk);
    
    // Restore register state (regcache_sync)
    regcache_cache_only(priv->regmap, false);
    regcache_sync(priv->regmap);
    
    return 0;
}

static SIMPLE_DEV_PM_OPS(imx95_audio_pm_ops,
                          imx95_audio_suspend,
                          imx95_audio_resume);
```

**GPIO wakeup configuration (DTS)**
```dts
// i.MX95 — ignition wakeup from Power MCU GPIO
&gpio1 {
    wakeup-source;
};

/* In power domain DTS: */
ign_wakeup: gpio@2 {
    compatible = "gpio-key";
    gpios = <&gpio1 2 GPIO_ACTIVE_HIGH>;
    linux,code = <KEY_WAKEUP>;
    wakeup-source;
    debounce-interval = <20>;
};
```

---

## 3. DVFS (Dynamic Voltage and Frequency Scaling)

### 3.1 CPUFreq Governors

```bash
# Available governors:
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
# performance schedutil ondemand powersave conservative

# Automotive recommendation:
# Interactive/OnDemand for normal driving
# Performance for cluster/safety-critical rendering
# PowerSave for parked/idle mode

# Set governor:
echo schedutil > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# schedutil is preferred (uses scheduler load signal directly)
# Configure schedutil:
echo 500 > /sys/devices/system/cpu/cpufreq/schedutil/up_rate_limit_us
echo 10000 > /sys/devices/system/cpu/cpufreq/schedutil/down_rate_limit_us
```

### 3.2 OPP (Operating Performance Points) — DTS

```dts
// i.MX95 CPU OPP table
cpu_opp_table: opp-table-0 {
    compatible = "operating-points-v2";
    opp-shared;
    
    opp-500000000 {
        opp-hz = /bits/ 64 <500000000>;
        opp-microvolt = <850000>;
        opp-supported-hw = <0x1 0x1>;
    };
    opp-1000000000 {
        opp-hz = /bits/ 64 <1000000000>;
        opp-microvolt = <900000>;
    };
    opp-1700000000 {
        opp-hz = /bits/ 64 <1700000000>;
        opp-microvolt = <1000000>;
        // Turbo — only for performance governor
    };
};
```

### 3.3 GPU/DSP DVFS

```bash
# GPU frequency (i.MX95 Vivante GC7000):
cat /sys/bus/platform/drivers/galcore/gpu_freq_hz

# DSP/NPU frequency (Ethos-U or Cadence):
cat /sys/class/devfreq/*/cur_freq
cat /sys/class/devfreq/*/available_frequencies

# Force GPU to max (for cluster display performance):
echo performance > /sys/class/devfreq/<gpu_dev>/governor
```

---

## 4. Thermal Control

### 4.1 Thermal Framework

```
thermal_zone → reads temperature sensors
      │
      ▼
trip_points → thresholds for action
      │
      ├─ PASSIVE trip → reduce freq (cpufreq cooling device)
      ├─ HOT trip    → warn services, reduce GPU
      └─ CRITICAL    → emergency shutdown
```

**DTS thermal zones (i.MX95)**
```dts
thermal-zones {
    cpu-thermal {
        polling-delay-passive = <250>;
        polling-delay = <2000>;
        thermal-sensors = <&tempmon 0>;
        
        trips {
            cpu_alert0: trip0 {
                temperature = <85000>;  // 85°C
                hysteresis  = <2000>;
                type = "passive";
            };
            cpu_crit: trip1 {
                temperature = <95000>;  // 95°C
                hysteresis  = <2000>;
                type = "critical";
            };
        };
        
        cooling-maps {
            map0 {
                trip = <&cpu_alert0>;
                cooling-device = <&cpu0 THERMAL_NO_LIMIT THERMAL_NO_LIMIT>;
            };
        };
    };
};
```

### 4.2 Android Thermal HAL

```java
// ThermalService monitors and notifies apps
// Automotive: thermal events from underhood sensors via VHAL

// CarThermalManager (public API):
CarThermalManager thermalManager =
    (CarThermalManager) car.getCarManager(Car.CAR_THERMAL_SERVICE);

thermalManager.addCarThermalCallback(executor, (status, type, temp) -> {
    if (status == ThermalStatus.CRITICAL) {
        // Reduce audio processing, disable DSP effects
        // Notify cluster display to reduce brightness
    }
});
```

---

## 5. Wakelock Management

```java
// Audio service wakelock — prevent suspend during playback
PowerManager pm = context.getSystemService(PowerManager.class);
PowerManager.WakeLock wakeLock = pm.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "AudioService:playback");

// Acquire when stream starts:
wakeLock.acquire(10 * 60 * 1000L);  // 10 min timeout (safety)

// Release when stream ends:
wakeLock.release();

// Automotive gotcha: CarPowerManagementService overrides
// regular wakelock behavior during SHUTDOWN_PREPARE
// Always listen for ACTION_SHUTDOWN and release locks promptly
```

---

## 6. Debug Power Issues

```bash
# Check wakeup sources (what woke the system):
adb shell cat /sys/kernel/debug/wakeup_sources | sort -k10 -rn | head -20

# Pending wakelocks (preventing suspend):
adb shell cat /sys/kernel/debug/wakeup_sources | grep -v "^0" | awk '$5 > 0'

# Battery stats (includes wakelock timing):
adb shell dumpsys batterystats | grep -i "wake_lock"

# Check suspend blockers:
adb shell cat /sys/power/wake_lock
adb shell cat /sys/power/wake_unlock

# Frequency during issue:
adb shell cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq

# Thermal readings:
adb shell cat /sys/class/thermal/thermal_zone*/temp

# CPU idle stats:
adb shell cat /sys/devices/system/cpu/cpu0/cpuidle/state*/usage
```
