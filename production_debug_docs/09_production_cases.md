# 09 — Production Issues: Real Cases

> Internal case studies — actual bugs encountered, root causes, fixes  
> Target: NXP i.MX95 (EVK95), Android Automotive AOSP 15

---

## Case 1: Silent Audio (NXP i.MX95 TAS5828)

### Triệu chứng

- `tinyplay` chạy không lỗi nhưng không có âm thanh
- `/proc/asound/cards` có đủ 4 cards
- AudioFlinger đang chạy

### Debug flow

```bash
# Bước 1: Verify tinyalsa playback
adb shell tinyplay /sdcard/test.wav -D 2 -d 0 -p 1024 -n 4
# → Chạy xong, không error, nhưng im lặng

# Bước 2: Check mixer controls
adb shell tinymix | grep -i "spk\|amp\|vol\|mute\|tas"
# Output:
# 23: CTL Speaker Volume (integer) = 0 0   ← VOLUME = 0!
# 24: CTL Speaker Mute (bool)      = On    ← MUTED!

# Bước 3: Unmute và set volume
adb shell tinymix "Speaker Mute" Off
adb shell tinymix "Speaker Volume" 80
adb shell tinyplay /sdcard/test.wav -D 2 -d 0

# → Có âm thanh! Root cause: amp không được init đúng
```

### Root cause

```bash
# Kiểm tra tas5828 init sequence trong HAL
grep -r "setPortGain\|gainDb\|MUTE" vendor/nxp/evk95/audio/

# Phát hiện: ro.android.car.audio.enableaudiopatch=false
# → CarAudioService KHÔNG gọi setPortGain() → amplifier không được unmute
adb shell getprop ro.android.car.audio.enableaudiopatch
# false ← vấn đề!
```

### Fix

```makefile
# device/nxp/evk95/device.mk
PRODUCT_PROPERTY_OVERRIDES += \
    ro.android.car.audio.enableaudiopatch=true
```

```bash
# Verify sau fix:
adb shell getprop ro.android.car.audio.enableaudiopatch
# true

# Audio patch flow hoạt động:
adb logcat | grep "setPortGain\|AudioPatch"
# I/AudioPolicyManager: setPortGain: portId=3 gainDb=0.0
# I/AudioHAL: setAudioPortConfig: portId=3, gain.values[0]=0
```

---

## Case 2: Random Boot Crash (HAL Tombstone)

### Triệu chứng

- Audio HAL crash ngẫu nhiên trong vòng 30-60s sau boot
- Frequency: 1/5 boot
- Tombstone signal: SIGSEGV

### Debug flow

```bash
# Bước 1: Lấy tombstone
adb pull /data/tombstones/tombstone_00 ./

# Bước 2: Xem backtrace
grep -A30 "backtrace:" tombstone_00
# #00 pc 0001a4bc /vendor/lib64/hw/android.hardware.audio.core-impl.so
# #01 pc 00023f10 /vendor/lib64/hw/android.hardware.audio.core-impl.so
# #02 pc 0003c120 /system/lib64/libbinder_ndk.so

# Bước 3: addr2line
addr2line -C -f \
  -e out/target/product/evk95/symbols/vendor/lib64/hw/android.hardware.audio.core-impl.so \
  0x0001a4bc
# AlsaDevice::open(int, int, pcm_config const&)
# vendor/nxp/evk95/audio/hal/AlsaDevice.cpp:89

# Bước 4: Xem source line 89
cat vendor/nxp/evk95/audio/hal/AlsaDevice.cpp | sed -n '85,95p'
# 85: pcm* AlsaDevice::open(int card, int device, const pcm_config& cfg) {
# 86:     pcm* handle = pcm_open(card, device, PCM_OUT, &cfg);
# 87:     if (!pcm_is_ready(handle)) {
# 88:         ALOGE("pcm_open failed: %s", pcm_get_error(handle));
# 89:         mCallback->onError(pcm_get_error(handle));  // ← crash: mCallback = null
# 90:         return nullptr;
# 91:     }
```

### Root cause — Race condition khi boot

```
Timeline:
T+0.0s: HAL service start
T+0.5s: AlsaDevice::open() bắt đầu
T+0.8s: pcm_open() fail (ALSA chưa ready)
T+0.8s: mCallback->onError() được gọi ← mCallback chưa được set!
T+0.8s: CRASH
```

### Fix

```cpp
// vendor/nxp/evk95/audio/hal/AlsaDevice.cpp
int AlsaDevice::open(int card, int device, const pcm_config& cfg) {
    pcm* handle = pcm_open(card, device, PCM_OUT, &cfg);
    if (!pcm_is_ready(handle)) {
        ALOGE("pcm_open failed: %s", pcm_get_error(handle));
        if (mCallback != nullptr) {  // ← null check
            mCallback->onError(pcm_get_error(handle));
        }
        return -1;
    }
    return 0;
}
```

```cpp
// THÊM: retry logic cho boot-time race condition
int AlsaDevice::openWithRetry(int card, int device, const pcm_config& cfg, int maxRetry) {
    for (int i = 0; i < maxRetry; i++) {
        if (open(card, device, cfg) == 0) return 0;
        ALOGW("Retry %d/%d for card %d dev %d", i+1, maxRetry, card, device);
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
    }
    ALOGE("Failed after %d retries", maxRetry);
    return -1;
}
```

---

## Case 3: Memory Leak — HAL Memory tăng theo giờ

### Triệu chứng

- HAL memory tăng 2-3MB mỗi giờ
- Sau 12h: OOM, system reboot

### Debug flow

```bash
# Bước 1: Monitor RSS theo thời gian
watch -n 60 'awk "/VmRSS/{print $2}" /proc/$(pidof android.hardware.audio.core-service)/status'
# T+0h:  48320 kB
# T+1h:  50644 kB  (+2.3MB)
# T+2h:  52987 kB  (+2.3MB)
# T+12h: 74000 kB  → tăng đều, classic leak

# Bước 2: Build với LeakSanitizer
# Thêm vào Android.bp:
# sanitize: { leak: true }

# Bước 3: Restart service và monitor LSan output
adb shell setprop vendor.asan.options "detect_leaks=1:leak_check_at_exit=1"
adb shell setprop ctl.restart android.hardware.audio.core-service
sleep 3600  # chờ 1h
adb shell kill -9 $(pidof android.hardware.audio.core-service)
adb logcat | grep "LeakSanitizer"
```

### LSan output

```
Direct leak of 2097152 byte(s) in 30 object(s) allocated from:
    #0 operator new(unsigned long)
    #1 AudioConfig::fromJson(std::string const&)
    vendor/nxp/evk95/audio/hal/AudioConfig.cpp:45
    #2 StreamOut::applyConfig()
    vendor/nxp/evk95/audio/hal/StreamOut.cpp:178
```

### Root cause

```cpp
// vendor/nxp/evk95/audio/hal/StreamOut.cpp
void StreamOut::applyConfig() {
    // BUG: mỗi lần gọi applyConfig() → parse JSON → tạo AudioConfig mới
    // AudioConfig cũ KHÔNG bị delete
    AudioConfig* config = AudioConfig::fromJson(readFile("/vendor/etc/tas5828.json"));
    mCurrentConfig = config;  // ← old config leaked!
}

// FIX:
void StreamOut::applyConfig() {
    delete mCurrentConfig;  // ← xóa cái cũ trước
    mCurrentConfig = AudioConfig::fromJson(readFile("/vendor/etc/tas5828.json"));

    // HOẶC tốt hơn: dùng smart pointer
    // std::unique_ptr<AudioConfig> mCurrentConfig;
    // mCurrentConfig = std::make_unique<AudioConfig>(
    //     AudioConfig::fromJson(readFile("/vendor/etc/tas5828.json")));
}
```

---

## Case 4: IPC Timeout — SOME/IP

### Triệu chứng

- Radio (TEF6657A, card 3) đôi khi không có âm thanh
- Frequency: ~1% lần, ngẫu nhiên
- Logs: `SOMEIP timeout` nhưng không thường xuyên

### Debug flow

```bash
# Bước 1: SOME/IP log
adb logcat | grep -i "vsomeip\|someip\|radio" | grep -i "timeout\|error\|retry"
# E/vsomeip: Service 0x1234/0x01 response timeout after 500ms
# W/RadioService: SOMEIP call failed, retry 1/3

# Bước 2: Check SOME/IP socket
adb shell cat /proc/net/udp | grep -E "0.*4D2\|1234"
# sl  local_address rem_address   st tx_queue rx_queue
# 15: 00000000:EA61 00000000:0000 0A 00000000:00000000
# ← port 0xEA61 = 59999 (SOMEIP default)

# Bước 3: Monitor packet loss
adb shell "netstat -s | grep -i retransmit"
# RetransSegs: 234  ← tăng → network issue

# Bước 4: Tăng timeout và thêm retry
```

### Root cause + Fix

```cpp
// vendor/nxp/evk95/radio/SomeipRadioClient.cpp

// BEFORE — timeout quá ngắn (500ms), chỉ 1 lần retry
bool SomeipRadioClient::requestAudioEnable() {
    auto response = mProxy->requestAudio().get(std::chrono::milliseconds(500));
    return response.has_value();
}

// AFTER — timeout tăng + exponential backoff retry
bool SomeipRadioClient::requestAudioEnable() {
    const int maxRetry = 3;
    const int baseTimeoutMs = 1000;

    for (int attempt = 1; attempt <= maxRetry; attempt++) {
        int timeoutMs = baseTimeoutMs * attempt;  // 1s, 2s, 3s

        ALOGI("[RadioSOMEIP] Attempt %d/%d, timeout=%dms", attempt, maxRetry, timeoutMs);

        auto future = mProxy->requestAudio();
        if (future.wait_for(std::chrono::milliseconds(timeoutMs)) ==
            std::future_status::ready) {
            auto result = future.get();
            if (result.returnCode == CommonAPI::CallStatus::SUCCESS) {
                return true;
            }
        }

        ALOGW("[RadioSOMEIP] Attempt %d failed, retrying...", attempt);
        std::this_thread::sleep_for(std::chrono::milliseconds(100 * attempt));
    }

    ALOGE("[RadioSOMEIP] All %d attempts failed!", maxRetry);
    return false;
}
```

---

## Case 5: Boot Fail — DTS Misconfiguration

### Triệu chứng

- Board mới boot OK nhưng không có ALSA card 2 (TAS5828)
- `/proc/asound/cards` chỉ có 3 card (0,1,3)

### Debug flow

```bash
# Bước 1: dmesg cho I2C/SAI
adb shell dmesg | grep -i "tas\|sai\|i2c\|probe"
# [   3.456789] i2c 3-004c: Failed to read device ID: -EIO
# [   3.456800] tas5828: probe failed with error -EIO
# [   3.456810] snd_soc_fsl_sai: probe deferred (waiting for codec)

# Bước 2: I2C scan
adb shell i2cdetect -y -r 3
#      0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
# 40:          -- -- -- -- -- -- -- -- -- -- -- UU --
# 50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
# → 0x4C = UU (kernel đang control) nhưng read fail

# Bước 3: Check power supply
adb shell cat /sys/kernel/debug/regulator/reg_audio_pwr/consumers
# (trống → regulator không được enable)

# Root cause: DTS thiếu PVDD-supply cho TAS5828
```

### Fix

```dts
/* BEFORE — thiếu PVDD supply */
tas5828: amplifier@4c {
    compatible = "ti,tas5828";
    reg = <0x4c>;
    reset-gpios = <&gpio3 14 GPIO_ACTIVE_LOW>;
    #sound-dai-cells = <0>;
};

/* AFTER — thêm power supply */
tas5828: amplifier@4c {
    compatible = "ti,tas5828";
    reg = <0x4c>;
    reset-gpios = <&gpio3 14 GPIO_ACTIVE_LOW>;
    PVDD-supply = <&reg_audio_pwr>;    /* ← THÊM */
    DVDD-supply = <&reg_audio_1v8>;   /* ← THÊM */
    #sound-dai-cells = <0>;
};

/* Đảm bảo regulator được define */
reg_audio_pwr: regulator-audio-pwr {
    compatible = "regulator-fixed";
    regulator-name = "audio-pwr";
    regulator-min-microvolt = <5000000>;
    regulator-max-microvolt = <5000000>;
    gpio = <&gpio4 10 GPIO_ACTIVE_HIGH>;
    enable-active-high;
    regulator-boot-on;  /* bật sớm lúc boot */
};
```

---

## Lessons Learned

```
1. Silent audio → LUÔN check tinymix trước khi debug framework
2. Random crash → addr2line NGAY frame #00, không đọc hết backtrace mới decode
3. Memory leak → leak thường liên quan parse/reload config; dùng unique_ptr
4. IPC timeout → SOMEIP trên mạng CAN/Ethernet có jitter; luôn có retry + backoff
5. Boot fail → thiếu power supply trong DTS là nguyên nhân phổ biến nhất
```
