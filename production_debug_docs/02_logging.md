# 02 — Log System & Observability

> Internal production guide — Logging, Tracing, Observability  
> Target: Android Automotive AOSP 11–15, Embedded Linux

---

## 1. Kiến Trúc Log Trong Production

```
┌─────────────────────────────────────────────┐
│  App / Framework                             │
│    android.util.Log → logcat (ring buffer)   │
├─────────────────────────────────────────────┤
│  Native / HAL                                │
│    ALOG* macros → logd → logcat              │
├─────────────────────────────────────────────┤
│  Kernel                                      │
│    printk → dmesg ring buffer (512KB)        │
│    ftrace → tracefs (/sys/kernel/debug/)     │
├─────────────────────────────────────────────┤
│  Production Collection                       │
│    logcat -b all → file rotation             │
│    dmesg → /data/vendor/log/                 │
└─────────────────────────────────────────────┘
```

---

## 2. Kernel Log — dmesg

### Cấu hình kernel log level

```bash
# Xem current log level
adb shell cat /proc/sys/kernel/printk
# Output: 7  4  1  7
# [current] [default] [minimum] [boot-time]
# 7 = KERN_DEBUG (tất cả), 4 = KERN_WARNING

# Chỉ show WARNING trở lên (production)
adb shell "echo 4 > /proc/sys/kernel/printk"

# Bật tất cả (debug mode)
adb shell "echo 8 > /proc/sys/kernel/printk"
```

### Tăng kernel log buffer (quan trọng cho production)

```bash
# Trong kernel config hoặc bootargs:
# CONFIG_LOG_BUF_SHIFT=21  # 2MB buffer (default 512KB)

# Runtime (nếu CONFIG_DYNAMIC_DEBUG=y):
adb shell "echo 21 > /sys/kernel/debug/dynamic_debug/control" 2>/dev/null || true

# Tăng buffer size runtime (Android specific):
adb shell dmesg -s 2097152  # đọc với buffer 2MB
```

### Persistent kernel log — ghi vào disk

```bash
# /etc/init/pstore.rc hoặc vendor init:
# mount -t pstore pstore /sys/fs/pstore
# → Kernel panic log được lưu sau reboot

# Đọc log từ previous crash:
adb shell ls /sys/fs/pstore/
adb shell cat /sys/fs/pstore/dmesg-ramoops-0
```

### dmesg với timestamp tuyệt đối

```bash
# Timestamp ISO với boottime offset
adb shell dmesg -T  # convert sang human-readable time

# Format: [Dec 1 14:23:47] NXP SAI: hw_params: rate=48000, fmt=S16_LE
```

---

## 3. Android Logcat — Cấu Hình Production

### Log level hierarchy

```
V (Verbose)  → DEBUG ONLY, tắt hoàn toàn trong production
D (Debug)    → disabled trong release build
I (Info)     → default level production
W (Warning)  → luôn bật
E (Error)    → luôn bật, cần alert
F (Fatal)    → process sẽ crash sau khi log
```

### Cấu hình log level trong code

```cpp
// HAL C++ — dùng ALOG macros
#define LOG_TAG "AudioHAL"
#include <utils/Log.h>

// Chỉ compile vào debug build
ALOGV("verbose: buffer=%p size=%zu", buf, size);  // NDEBUG strips this
ALOGD("debug: opened stream on card %d", cardNum);
ALOGI("stream opened: rate=%u ch=%u", rate, channels);
ALOGW("underrun detected: count=%d", mUnderrunCount);
ALOGE("ALSA open failed: %s (errno=%d)", strerror(errno), errno);
```

```java
// Java — CarAudioService
private static final String TAG = "CarAudioService";
if (DBG) Log.d(TAG, "setGroupVolume: group=" + groupId + " vol=" + vol);
Log.e(TAG, "AudioControl HAL died, reinitializing");
```

### Lọc log hiệu quả

```bash
# Chỉ lấy ERROR và WARNING từ audio subsystem
adb logcat "*:S AudioFlinger:W AudioPolicyService:W CarAudioService:W AudioHAL:E"

# Lọc theo PID
adb logcat --pid=$(adb shell pidof android.hardware.audio.core-service)

# Lọc khoảng thời gian (từ 30 phút trước)
adb logcat -T "$(date -d '30 minutes ago' '+%m-%d %H:%M:%S.000')"

# Lọc nhiều tag cùng lúc
adb logcat | grep -E "AudioFlinger|AudioPolicy|CarAudio|AudioHAL" | grep -v " V "
```

### Log buffer types

```bash
# Android có nhiều buffer độc lập
adb logcat -b main    # app/system logs (default)
adb logcat -b system  # system service logs
adb logcat -b crash   # crash logs
adb logcat -b kernel  # kernel logs bridge
adb logcat -b radio   # radio/modem
adb logcat -b events  # binary event logs

# Xem tất cả
adb logcat -b all
```

---

## 4. Log Collection trong Production

### Thiết kế log rotation service

```bash
# /vendor/etc/init/audio_log_collector.rc
service audio_log_collector /vendor/bin/audio_log_collector.sh
    class late_start
    user system
    group system
    oneshot
    disabled

on property:persist.debug.audio.log_collect=1
    start audio_log_collector
```

```bash
#!/system/bin/sh
# /vendor/bin/audio_log_collector.sh

LOG_DIR=/data/vendor/audio_logs
MAX_SIZE_MB=50
MAX_FILES=10
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

mkdir -p $LOG_DIR

# Rotate old logs
ls -t $LOG_DIR/audio_*.log 2>/dev/null | tail -n +$MAX_FILES | xargs rm -f

# Collect simultaneously
logcat -b all -s AudioFlinger AudioPolicyService CarAudioService AudioHAL \
  >> $LOG_DIR/audio_${TIMESTAMP}.log &
LOGCAT_PID=$!

dmesg -w | grep -i "sai\|ssi\|asrc\|audio\|i2c\|codec" \
  >> $LOG_DIR/kernel_audio_${TIMESTAMP}.log &
DMESG_PID=$!

# Auto-rotate khi quá size
while true; do
    sleep 300  # check every 5 minutes
    SIZE=$(du -sm $LOG_DIR | cut -f1)
    if [ $SIZE -gt $MAX_SIZE_MB ]; then
        ls -t $LOG_DIR/*.log | tail -n +3 | xargs rm -f
    fi
done
```

### dumpsys snapshot định kỳ

```bash
# Cron-like snapshot mỗi 60s (qua init property trigger)
#!/system/bin/sh
while true; do
    TS=$(date +%H%M%S)
    dumpsys audio > /data/vendor/audio_logs/dumpsys_audio_${TS}.txt
    dumpsys car_service | grep -A50 "CarAudioService" \
      > /data/vendor/audio_logs/dumpsys_car_${TS}.txt
    sleep 60
done
```

---

## 5. ftrace — Kernel-Level Tracing

### Setup ftrace

```bash
TRACEFS=/sys/kernel/debug/tracing

# Reset
echo 0 > $TRACEFS/tracing_on
echo > $TRACEFS/trace

# Chọn tracer
echo function_graph > $TRACEFS/current_tracer

# Filter chỉ audio functions
echo "fsl_sai_*" > $TRACEFS/set_ftrace_filter
echo "snd_pcm_*" >> $TRACEFS/set_ftrace_filter
echo "rsnd_*" >> $TRACEFS/set_ftrace_filter

# Bật
echo 1 > $TRACEFS/tracing_on
```

### Trace audio path (NXP SAI)

```bash
# Trace toàn bộ call khi tinyplay chạy
adb shell "echo function_graph > /sys/kernel/debug/tracing/current_tracer"
adb shell "echo 'fsl_sai_*:snd_pcm_*' > /sys/kernel/debug/tracing/set_ftrace_filter"
adb shell "echo 1 > /sys/kernel/debug/tracing/tracing_on"
adb shell "tinyplay /sdcard/test.wav -D 2 -d 0 -p 1024 &"
sleep 3
adb shell "echo 0 > /sys/kernel/debug/tracing/tracing_on"
adb shell "cat /sys/kernel/debug/tracing/trace" > ftrace_audio.txt
```

### Mẫu ftrace output

```
# tracer: function_graph
# CPU  DURATION         FUNCTION CALLS
# |    |   |             |   |   |   |
 2)               |  fsl_sai_trigger() {
 2)               |    fsl_sai_config() {
 2)   2.135 us    |      regmap_write();
 2)   1.823 us    |      regmap_write();
 2)   5.021 us    |    } /* fsl_sai_config */
 2)               |    fsl_sai_dma_prepare() {
 2)  12.450 us    |      dmaengine_prep_dma_cyclic();
 2)  15.123 us    |    } /* fsl_sai_dma_prepare */
 2)  23.891 us    |  } /* fsl_sai_trigger */
```

### trace_printk trong driver (không ảnh hưởng timing như printk)

```c
// Trong kernel driver
#include <linux/tracepoint.h>

static int fsl_sai_hw_params(struct snd_pcm_substream *substream,
                              struct snd_pcm_hw_params *params,
                              struct snd_soc_dai *cpu_dai)
{
    trace_printk("fsl_sai: rate=%u fmt=%u ch=%u\n",
                 params_rate(params),
                 params_format(params),
                 params_channels(params));
    // ...
}
```

---

## 6. systrace / Perfetto — Android Tracing

### Perfetto — cách mới (Android 10+)

```bash
# Config trace với audio events
cat > /tmp/perfetto_config.pbtxt << 'EOF'
buffers {
  size_kb: 65536
  fill_policy: RING_BUFFER
}

data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_wakeup"
      ftrace_events: "power/cpu_frequency"
      ftrace_events: "sound/snd_soc_dapm_widget_event"
      atrace_categories: "audio"
      atrace_categories: "hal"
    }
  }
}

data_sources {
  config {
    name: "android.log"
    android_log_config {
      log_ids: LID_MAIN
      log_ids: LID_SYSTEM
    }
  }
}

duration_ms: 15000
EOF

adb push /tmp/perfetto_config.pbtxt /data/local/tmp/
adb shell perfetto \
  --config /data/local/tmp/perfetto_config.pbtxt \
  --out /data/misc/perfetto-traces/audio_trace.pb

adb pull /data/misc/perfetto-traces/audio_trace.pb ./
# Open: https://ui.perfetto.dev
```

### ATRACE trong HAL code

```cpp
// Thêm trace markers vào HAL (hiện ra trong Perfetto)
#include <utils/Trace.h>

ndk::ScopedAStatus StreamOut::write(const std::vector<uint8_t>& data,
                                     int32_t* bytesWritten) {
    ATRACE_BEGIN("AudioHAL::write");
    // ...
    ATRACE_END();
    return ndk::ScopedAStatus::ok();
}

// Với giá trị
ATRACE_INT("audio_underrun_count", mUnderrunCount);
ATRACE_INT64("audio_buffer_level_bytes", mBufferLevel);
```

---

## 7. Best Practices Production Logging

### DO

```cpp
// Log context đầy đủ — ai, cái gì, tại sao
ALOGE("[AudioHAL][StreamOut::write] ALSA write failed: card=%d dev=%d "
      "bytes_requested=%zu errno=%d (%s)",
      mCardIndex, mDeviceIndex, data.size(), errno, strerror(errno));

// Rate-limiting cho repeated errors (tránh spam log)
static android::base::RateLogger gUnderrunLogger(1000 /*ms*/);
if (gUnderrunLogger.ShouldLog()) {
    ALOGW("[AudioHAL] underrun: count=%d in last 1s", mUnderrunCount.exchange(0));
}
```

### DON'T

```cpp
// Tuyệt đối không log trong tight loop (write path)
// WRONG:
while (writing) {
    ALOGD("write iteration");  // ← giết latency, flood logcat
    write(buf, size);
}

// WRONG: log sensitive data
ALOGI("user volume = %d password = %s", vol, password);  // ← security risk

// WRONG: thiếu context
ALOGE("error");  // ← useless
```

### Log format chuẩn cho production

```
[Component][Function] Event: key1=val1 key2=val2 err=<errno_str>

Ví dụ:
[CarAudio][setGroupVolume] OK: zone=0 group=1 vol=80 (prev=75)
[AudioHAL][openOutputStream] FAIL: portId=3 err=EINVAL profile mismatch
[SAI][hw_params] OK: card=2 rate=48000 fmt=S16_LE ch=2 period=1024
```
