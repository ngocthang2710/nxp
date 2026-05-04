# 05 — Watchdog & Self-Recovery

> Internal production guide — HW watchdog, SW watchdog, fail-safe, restart strategy  
> Target: Android Automotive AOSP, NXP i.MX95, Renesas R-Car H3

---

## 1. Hardware Watchdog — Kernel Driver

### Kiểm tra WDT trên target

```bash
# Xem watchdog devices
adb shell ls /dev/watchdog*
# /dev/watchdog0   ← typically NXP WDOG3 hoặc R-Car WDT

# Xem driver binding
adb shell dmesg | grep -i "watchdog\|wdog"
# [    2.345678] imx2-wdt 30280000.watchdog: timeout 60s (nowayout=1)
# [    2.345689] imx2-wdt 30280000.watchdog: watchdog enabled, waiting for kicked

# Thông tin WDT
adb shell cat /sys/class/watchdog/watchdog0/timeout         # 60 (giây)
adb shell cat /sys/class/watchdog/watchdog0/timeleft        # thời gian còn lại
adb shell cat /sys/class/watchdog/watchdog0/pretimeout      # pre-interrupt trước reset
```

### DTS config (NXP i.MX95 WDOG)

```dts
/* arch/arm64/boot/dts/freescale/imx95.dtsi */
wdog3: watchdog@302a0000 {
    compatible = "fsl,imx21-wdt";
    reg = <0x302a0000 0x10000>;
    interrupts = <GIC_SPI 10 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&clk IMX95_CLK_WDOG3>;
    timeout-sec = <40>;    /* reset sau 40 giây nếu không kick */
    /* KHÔNG set nowayout=1 trong dev, SET trong production */
};
```

### Kernel watchdog service (kicking từ kernel)

```bash
# Android dùng watchdogd (user-space daemon kick WDT)
adb shell ps | grep watchdog
# root       189     1 /system/bin/watchdogd

# watchdogd kick mỗi 10s, WDT timeout 40s → 3x safety margin

# Xem watchdogd log
adb logcat -s watchdogd
# I watchdogd: Kicking watchdog
# E watchdogd: Failed to kick watchdog: No such file or directory  ← vấn đề!
```

---

## 2. Software Watchdog — Android Automotive

### AudioFlinger Watchdog

```bash
# AudioFlinger có built-in watchdog cho audio threads
# Nếu audio thread không respond trong 2s → dump + restart

# Log khi AF watchdog triggered:
adb logcat | grep -i "audioflinger.*watchdog\|Watchdog"
# E/AudioFlinger: AUDIO TIMER EXPIRED — thread hung, dumps follow
# E/Watchdog  : *** WATCHDOG KILLING SYSTEM PROCESS: audioserver
```

### Implement SW watchdog cho HAL

```cpp
// watchdog.h — software watchdog cho audio HAL
class AudioWatchdog {
public:
    explicit AudioWatchdog(std::chrono::milliseconds timeout)
        : mTimeout(timeout), mRunning(false) {}

    void start() {
        mRunning = true;
        mLastKick = std::chrono::steady_clock::now();
        mThread = std::thread(&AudioWatchdog::watchThread, this);
    }

    void kick() {  // gọi từ audio write thread mỗi vài ms
        mLastKick = std::chrono::steady_clock::now();
    }

    void stop() {
        mRunning = false;
        mCv.notify_all();
        if (mThread.joinable()) mThread.join();
    }

private:
    void watchThread() {
        while (mRunning) {
            std::unique_lock<std::mutex> lock(mMutex);
            mCv.wait_for(lock, mTimeout / 2);

            auto elapsed = std::chrono::steady_clock::now() - mLastKick.load();
            if (elapsed > mTimeout) {
                ALOGE("[AudioWatchdog] Audio thread hung for %lldms! Triggering recovery.",
                      std::chrono::duration_cast<std::chrono::milliseconds>(elapsed).count());
                triggerRecovery();
            }
        }
    }

    void triggerRecovery() {
        // Option 1: restart ALSA stream
        mRecoveryCallback();

        // Option 2: nếu không recover được, abort để watchdogd restart service
        // android::base::WriteStringToFile("AudioHAL watchdog expired",
        //     "/dev/watchdog");  // intentional starvation → HW reset
    }

    std::chrono::milliseconds mTimeout;
    std::atomic<bool> mRunning;
    std::atomic<std::chrono::steady_clock::time_point> mLastKick;
    std::thread mThread;
    std::mutex mMutex;
    std::condition_variable mCv;
    std::function<void()> mRecoveryCallback;
};
```

### Sử dụng trong StreamOut

```cpp
class StreamOut {
    AudioWatchdog mWatchdog{std::chrono::milliseconds(2000)};

    bool open() {
        mWatchdog.start([this]() { this->handleHang(); });
        return true;
    }

    ndk::ScopedAStatus write(...) {
        mWatchdog.kick();  // ← gọi mỗi write iteration
        doAlsaWrite();
        return ndk::ScopedAStatus::ok();
    }

    void handleHang() {
        ALOGE("[StreamOut] Hang detected, reinitializing ALSA");
        pcm_close(mPcm);
        mPcm = nullptr;
        // reopen sau delay
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
        mPcm = pcm_open(mCard, mDevice, PCM_OUT, &mConfig);
    }
};
```

---

## 3. Service Restart Strategy (init.rc)

### Audio HAL service rc file

```rc
# /vendor/etc/init/android.hardware.audio.core-service.rc

service audio_hal_service /vendor/bin/hw/android.hardware.audio.core-service
    class hal
    user audioserver
    group audio system media
    capabilities BLOCK_SUSPEND SYS_NICE
    rlimit rtprio 10 10        # realtime priority limit
    oneshot                     # KHÔNG restart tự động (kiểm soát thủ công)

# Restart policy: exponential backoff
on property:vendor.audio.hal.restart=1
    restart audio_hal_service

# Khi HAL crash — service_manager sẽ notify Binder died
# AudioFlinger tự reconnect sau 500ms delay
```

### Tinh chỉnh restart policy

```rc
# Restart policy với backoff
service audio_hal_service /vendor/bin/hw/android.hardware.audio.core-service
    class hal
    user audioserver
    group audio
    restart_on_failure {
        delay  = 500ms
        max_retry = 5
        # Sau 5 lần fail → escalate: restart audioserver
    }

# Khi HAL die > 3 lần trong 60s → restart audioserver
on property:init.svc.audio_hal_service=restarting
    exec_background - system system -- /vendor/bin/check_hal_restart_count.sh
```

### Script kiểm soát restart count

```bash
#!/system/bin/sh
# /vendor/bin/check_hal_restart_count.sh

COUNTER_FILE=/data/vendor/audio_hal_restart_count
TIMESTAMP_FILE=/data/vendor/audio_hal_restart_time

COUNT=$(cat $COUNTER_FILE 2>/dev/null || echo 0)
LAST_TIME=$(cat $TIMESTAMP_FILE 2>/dev/null || echo 0)
NOW=$(date +%s)

# Reset counter sau 60s
if [ $((NOW - LAST_TIME)) -gt 60 ]; then
    COUNT=0
fi

COUNT=$((COUNT + 1))
echo $COUNT > $COUNTER_FILE
echo $NOW > $TIMESTAMP_FILE

log -t AudioWatchdog "HAL restart count: $COUNT"

if [ $COUNT -gt 3 ]; then
    log -t AudioWatchdog -p e "HAL crashed $COUNT times in 60s — restarting audioserver"
    setprop ctl.restart audioserver
    COUNT=0
    echo $COUNT > $COUNTER_FILE
fi
```

---

## 4. System-Level Recovery

### Fail-safe cho audio output

```cpp
// AudioHAL fail-safe: nếu primary output fail → fallback to secondary
class ModuleImpl : public BnModule {
    ndk::ScopedAStatus openOutputStream(const OpenOutputStreamArguments& args,
                                         OpenOutputStreamReturn* ret) override {
        // Thử primary (TAS5828 amplifier)
        auto stream = tryOpenPrimaryOutput(args);
        if (stream == nullptr) {
            ALOGW("[ModuleImpl] Primary output failed, trying fallback (BT SCO)");
            stream = tryOpenFallbackOutput(args);
        }
        if (stream == nullptr) {
            ALOGE("[ModuleImpl] All outputs failed!");
            return ndk::ScopedAStatus::fromServiceSpecificError(
                IModule::STATUS_NO_INIT);
        }
        ret->stream = stream;
        return ndk::ScopedAStatus::ok();
    }
};
```

### ALSA stream recovery

```cpp
// Tự động recover sau xRun (underrun/overrun)
int AlsaDevice::recoverFromXrun() {
    int err = pcm_get_error(mPcm);  // tinyalsa
    ALOGW("[AlsaDevice] xRun detected: %s, attempting recovery", pcm_get_error(mPcm));

    // Thử recover (ALSA prepare lại stream)
    if (pcm_prepare(mPcm) < 0) {
        ALOGE("[AlsaDevice] pcm_prepare failed, reopening");
        pcm_close(mPcm);
        mPcm = pcm_open(mCard, mDevice, PCM_OUT | PCM_NORESTART, &mConfig);
        if (!pcm_is_ready(mPcm)) {
            ALOGE("[AlsaDevice] Reopen failed: %s", pcm_get_error(mPcm));
            return -1;
        }
    }

    mXrunCount++;
    ALOGI("[AlsaDevice] Recovery OK (total xruns: %d)", mXrunCount.load());
    return 0;
}
```

---

## 5. Production Watchdog Dashboard

### Health check service

```bash
#!/system/bin/sh
# /vendor/bin/audio_health_check.sh — chạy mỗi 30s

log_tag="AudioHealth"

# 1. HAL alive?
hal_alive=$(service check android.hardware.audio.core.IConfig/default 2>&1)
if echo "$hal_alive" | grep -q "found"; then
    log -t $log_tag "HAL: OK"
else
    log -t $log_tag -p e "HAL: DEAD — restarting"
    setprop ctl.restart android.hardware.audio.core-service
fi

# 2. ALSA cards present?
cards=$(cat /proc/asound/cards 2>/dev/null | wc -l)
if [ "$cards" -lt 4 ]; then
    log -t $log_tag -p e "ALSA: only $cards cards (expected 4)"
fi

# 3. AudioFlinger alive?
af_pid=$(pidof audioserver)
if [ -z "$af_pid" ]; then
    log -t $log_tag -p e "AudioServer: DEAD"
    setprop ctl.restart audioserver
fi

# 4. Check underrun rate
underruns=$(dumpsys media.audio_flinger 2>/dev/null | grep -c "underrun" || echo 0)
if [ "$underruns" -gt 10 ]; then
    log -t $log_tag -p w "High underrun count: $underruns"
fi
```

---

## 6. Fail-Safe Design Checklist

```
[ ] 1. Hardware WDT:
        [ ] WDT driver enable trong DTS
        [ ] nowayout=1 trong production (không thể disable WDT từ user-space)
        [ ] Timeout >= 3x kick interval

[ ] 2. Software WDT cho audio thread:
        [ ] kick() trong mỗi write/read iteration
        [ ] timeout = 2x expected period
        [ ] Recovery: pcm_prepare → reopen → abort service

[ ] 3. Service restart (init.rc):
        [ ] oneshot + explicit restart (kiểm soát tốt hơn auto-restart)
        [ ] Backoff: 500ms → 1s → 2s → restart parent service
        [ ] Counter để escalate sau N failures

[ ] 4. Graceful degradation:
        [ ] Primary fail → fallback output
        [ ] Fallback fail → mute + notify UI
        [ ] Persistent fail → log + DTC (Diagnostic Trouble Code)

[ ] 5. Post-recovery:
        [ ] Log thời điểm crash + recovery time
        [ ] Report sang diagnostics service (SOME/IP)
        [ ] Giữ DTC record để engineer phân tích offline
```
