# 11 — Production Best Practices, Anti-Patterns & Release Checklist

> Internal production guide — Lessons learned, common mistakes, release gate  
> Target: Android Automotive Audio PIC, Embedded Linux

---

## 1. Best Practices — Production System

### Code Quality

```cpp
// ✅ DO: Luôn check return code
int ret = pcm_open(card, device, PCM_OUT, &config);
if (ret < 0 || !pcm_is_ready(mPcm)) {
    ALOGE("[AlsaDevice] pcm_open failed (card=%d dev=%d): %s",
          card, device, pcm_get_error(mPcm));
    return -errno;
}

// ✅ DO: RAII cho resources
class PcmHandle {
    pcm* mPcm;
public:
    PcmHandle(int card, int dev, const pcm_config& cfg)
        : mPcm(pcm_open(card, dev, PCM_OUT, &cfg)) {}
    ~PcmHandle() { if (mPcm) pcm_close(mPcm); }
    bool isReady() const { return mPcm && pcm_is_ready(mPcm); }
    pcm* get() const { return mPcm; }
};

// ✅ DO: Explicit error codes, không dùng magic numbers
enum class AudioError {
    OK = 0,
    ALSA_OPEN_FAILED = -1,
    ALSA_WRITE_FAILED = -2,
    CONFIG_INVALID = -3,
    HAL_NOT_INITIALIZED = -4,
};

// ✅ DO: Thread-safe state machine
enum class StreamState { IDLE, OPEN, RUNNING, PAUSED, ERROR };
std::atomic<StreamState> mState{StreamState::IDLE};

bool canWrite() const {
    auto state = mState.load(std::memory_order_acquire);
    return state == StreamState::RUNNING;
}
```

### HAL Init Pattern

```cpp
// ✅ DO: Two-phase init — constructor không throw
class StreamOut {
    bool mInitialized = false;
    std::string mLastError;

public:
    StreamOut() = default;  // constructor nhẹ

    ndk::ScopedAStatus open(const AudioConfig& config) {
        if (mInitialized) {
            return ndk::ScopedAStatus::fromExceptionCode(EX_ILLEGAL_STATE);
        }
        // heavy init
        if (!doOpen(config)) {
            return ndk::ScopedAStatus::fromServiceSpecificError(-EINVAL);
        }
        mInitialized = true;
        return ndk::ScopedAStatus::ok();
    }
};
```

### Defensive Programming cho Audio Write Path

```cpp
ndk::ScopedAStatus StreamOut::write(const std::vector<uint8_t>& data,
                                     int32_t* bytesWritten) {
    // Gate checks — nhanh, không lock
    if (!mInitialized) {
        ALOGE("[StreamOut::write] Not initialized");
        return ndk::ScopedAStatus::fromServiceSpecificError(IModule::STATUS_NO_INIT);
    }
    if (data.empty()) {
        *bytesWritten = 0;
        return ndk::ScopedAStatus::ok();
    }
    if (data.size() > kMaxWriteBytes) {
        ALOGE("[StreamOut::write] Oversized write: %zu > %zu", data.size(), kMaxWriteBytes);
        return ndk::ScopedAStatus::fromExceptionCode(EX_ILLEGAL_ARGUMENT);
    }

    // Watchdog kick
    mWatchdog.kick();

    // Actual write (với xrun recovery)
    int written = pcm_writei(mPcm, data.data(), data.size() / mFrameSize);
    if (written < 0) {
        ALOGW("[StreamOut::write] xrun (err=%d), recovering", written);
        if (recoverFromXrun() < 0) {
            mState.store(StreamState::ERROR);
            return ndk::ScopedAStatus::fromServiceSpecificError(-EIO);
        }
        written = pcm_writei(mPcm, data.data(), data.size() / mFrameSize);
    }

    *bytesWritten = written * mFrameSize;
    return ndk::ScopedAStatus::ok();
}
```

---

## 2. Anti-Patterns — Những Điều KHÔNG Làm

### Anti-pattern 1: Blocking trong Binder thread

```cpp
// ❌ WRONG: sleep/blocking trong Binder callback
ndk::ScopedAStatus StreamOut::setVolume(float left, float right) {
    // Giao tiếp với hardware qua I2C trong Binder thread
    std::this_thread::sleep_for(std::chrono::milliseconds(100));  // ← ANR risk!
    i2cWriteRegister(TAS5828_VOLUME, convertVolume(left));
    return ndk::ScopedAStatus::ok();
}

// ✅ CORRECT: offload sang worker thread
ndk::ScopedAStatus StreamOut::setVolume(float left, float right) {
    mCommandQueue.push({Command::SET_VOLUME, left, right});  // non-blocking
    return ndk::ScopedAStatus::ok();
    // Worker thread xử lý I2C async
}
```

### Anti-pattern 2: Global mutable state không có lock

```cpp
// ❌ WRONG: shared state không lock
static int gActiveCardIndex = -1;  // global!

void StreamOut::open() {
    gActiveCardIndex = mCardIndex;  // race condition với close()
}

// ✅ CORRECT: encapsulate + lock
class AudioDeviceManager {
    std::mutex mMutex;
    int mActiveCardIndex = -1;
public:
    void setActive(int idx) {
        std::lock_guard<std::mutex> lock(mMutex);
        mActiveCardIndex = idx;
    }
    int getActive() {
        std::lock_guard<std::mutex> lock(mMutex);
        return mActiveCardIndex;
    }
};
```

### Anti-pattern 3: printk trong interrupt handler

```c
// ❌ WRONG: printk trong interrupt (tắt ngắt, gây jitter)
static irqreturn_t sai_isr(int irq, void *devid)
{
    struct fsl_sai *sai = (struct fsl_sai *)devid;
    printk(KERN_DEBUG "SAI interrupt: status=0x%x\n", sai->status);  // ← KHÔNG BAO GIỜ
    // ...
}

// ✅ CORRECT: dùng trace_printk (không sleep, không lock console)
static irqreturn_t sai_isr(int irq, void *devid)
{
    struct fsl_sai *sai = (struct fsl_sai *)devid;
    trace_printk("sai_isr: status=0x%x\n", sai->status);  // ← OK trong ISR
    // ...
}
```

### Anti-pattern 4: Không có timeout cho HAL operations

```cpp
// ❌ WRONG: chờ vô thời hạn
void waitForAlsaReady() {
    while (!pcm_is_ready(mPcm)) {
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
    // nếu ALSA không bao giờ ready → hang forever
}

// ✅ CORRECT: timeout + error return
bool waitForAlsaReady(std::chrono::milliseconds timeout) {
    auto deadline = std::chrono::steady_clock::now() + timeout;
    while (std::chrono::steady_clock::now() < deadline) {
        if (pcm_is_ready(mPcm)) return true;
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
    ALOGE("[AlsaDevice] Timeout waiting for PCM ready after %lldms", timeout.count());
    return false;
}
```

### Anti-pattern 5: Ignore SELinux denials

```bash
# ❌ WRONG: set domain = permissive để "fix" SELinux
# /vendor/sepolicy/hal_audio.te
# KHÔNG LÀM:
permissive hal_audio_server;

# ✅ CORRECT: analyze và add đúng rule
# Xem denial:
adb shell dmesg | grep "avc: denied" | grep audio
# avc: denied { read } for pid=1234 name="tas5828_config.json"
# scontext=u:r:hal_audio_server:s0 tcontext=u:object_r:vendor_configs_file:s0

# Add đúng rule:
# /vendor/sepolicy/hal_audio.te
allow hal_audio_server vendor_configs_file:file r_file_perms;
```

---

## 3. Release Checklist

### Pre-release (T-5 ngày)

```
CODE FREEZE:
[ ] No WIP commits trong main branch
[ ] Tất cả known critical bugs fixed hoặc documented
[ ] JIRA/issue tracker clear hoặc deferred với justification

BUILD:
[ ] Full clean build thành công (không có -j flag warnings)
[ ] Không có compiler errors khi build với -Werror
[ ] Clang-tidy clean (0 errors, < 5 new warnings)
[ ] Build reproducible: build 2 lần từ clean → identical binaries

SECURITY:
[ ] Không có hardcoded passwords/keys
[ ] SELinux ở enforcing mode
[ ] Tất cả SELinux denials analyzed và fixed (không phải suppressed)
[ ] Không có world-writable files trong /vendor
```

### Integration Test (T-3 ngày)

```
HARDWARE TEST (real EVK95):
[ ] 4 ALSA cards enumerate sau boot: /proc/asound/cards
[ ] tinyplay test pass: card 0 (BT), card 1 (mic/loopback), card 2 (TAS5828), card 3 (FM)
[ ] tinycap test pass: card 1 (PCM1808)
[ ] Audio HAL alive: service check android.hardware.audio.core.IConfig/default
[ ] AudioFlinger running: dumpsys media.audio_flinger | grep "Thread"

FRAMEWORK TEST:
[ ] MUSIC playback via AudioTrack: 60s không interrupt
[ ] NAVIGATION audio ducks MUSIC: tỉ lệ giảm volume đúng theo car_audio_configuration.xml
[ ] NAVIGATION kết thúc → MUSIC restore: < 500ms
[ ] Voice assistant (ASSISTANT usage) exclusive focus hoạt động
[ ] BT call (VOICE_COMMUNICATION) interrupt media: < 200ms

AUTOMOTIVE SPECIFIC:
[ ] Audio zones: zone 0 (driver) và zone 1 (passenger) independent
[ ] Volume group mapping đúng: MEDIA, NAVIGATION, VOICE, RING, ALARM
[ ] ro.android.car.audio.enableaudiopatch=true verified
[ ] setPortGain() được gọi: logcat | grep setPortGain
```

### Stress & Reliability (T-2 ngày)

```
STRESS TEST (chạy overnight):
[ ] 8h continuous playback: không xrun, không crash
[ ] 1000x audio focus request/abandon: không stuck state
[ ] 500x HAL open/close cycle: không memory leak
[ ] Memory stable: RSS tăng < 5MB sau 8h

OTA TEST:
[ ] OTA package apply thành công vào slot B
[ ] Boot vào slot B: audio stack khởi động trong 5s
[ ] post_boot_verify.sh pass: mark_boot_successful được gọi
[ ] Rollback test: slot B không mark → auto rollback về A sau 3 lần

RECOVERY TEST:
[ ] Kill HAL: systemctl restart audio-hal-service → audio khôi phục trong 2s
[ ] ALSA xrun injection: stream tự recover không cần restart
[ ] Watchdog test: stall write thread → watchdog trigger recovery
```

### Final Sign-off (T-1 ngày)

```
LOGS:
[ ] Không có ERROR-level log lúc boot (trừ expected ones)
[ ] Không có FATAL crash trong 8h stress test
[ ] Không có kernel oops/panic

PERFORMANCE:
[ ] Audio start latency < 300ms (từ lúc stream open đến first audio out)
[ ] Audio focus switch latency < 200ms (NAVIGATION duck/unduck)
[ ] HAL write latency p99 < 5ms (đo bằng Perfetto)

DOCUMENTATION:
[ ] Release notes viết xong: new features, bug fixes, known issues
[ ] Audio HAL version bump: vendor/nxp/evk95/audio/version.txt
[ ] VINTF manifest update nếu có interface change

SIGN-OFF:
[ ] Audio PIC (Thang): ________________ Date: ______
[ ] BSP Lead: ________________ Date: ______
[ ] QA Lead: ________________ Date: ______
```

---

## 4. Production Monitoring Checklist (Post-Release)

```
DAILY:
[ ] Kiểm tra crash report từ field units
[ ] Monitor memory trend (nếu có telemetry)
[ ] Check audio-related DTC codes

WEEKLY:
[ ] Review production logs từ sample units
[ ] Check SOME/IP timeout statistics
[ ] Verify OTA success rate

ON INCIDENT:
[ ] < 15 phút: triage severity
[ ] < 1 giờ: root cause hypothesis
[ ] < 4 giờ: hotfix hoặc workaround
[ ] < 24 giờ: root cause confirmed + fix merged
[ ] < 1 tuần: fix deployed via OTA

SEVERITY LEVELS:
P0 - No audio at all: immediate on-call escalation
P1 - Audio crash frequency > 1/day: fix in 24h
P2 - Audio quality issue (distortion): fix in sprint
P3 - Edge case behavior: backlog
```

---

## 5. Emergency Debug Kit

```bash
# Kit lệnh debug trong 5 phút khi nhận bug report từ field

# 1. Snapshot toàn bộ trạng thái audio
adb shell dumpsys audio > /tmp/audio_state.txt
adb shell dumpsys car_service | grep -A100 "CarAudioService" >> /tmp/audio_state.txt
adb shell dumpsys media.audio_flinger >> /tmp/audio_state.txt

# 2. Kernel state
adb shell dmesg > /tmp/dmesg.txt
adb shell cat /proc/asound/cards >> /tmp/dmesg.txt

# 3. HAL state
adb logcat -d -b all | grep -E "Audio|audio|HAL|hal" > /tmp/logcat_audio.txt

# 4. Tombstones (nếu crash)
adb pull /data/tombstones/ /tmp/tombstones/

# 5. Package thành 1 file
tar czf field_debug_$(date +%Y%m%d_%H%M%S).tar.gz \
  /tmp/audio_state.txt /tmp/dmesg.txt /tmp/logcat_audio.txt /tmp/tombstones/

echo "Debug package ready. File size: $(du -sh field_debug_*.tar.gz | cut -f1)"
```
