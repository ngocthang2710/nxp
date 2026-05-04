# 04 — Performance Bottleneck Debug

> Internal production guide — CPU spike, ANR, Binder delay, IO bottleneck  
> Target: Android Automotive AOSP, Audio HAL latency

---

## 1. CPU Spike Analysis

### Phát hiện nhanh

```bash
# top real-time, sắp xếp theo CPU
adb shell top -d 1 -s cpu | head -20

# Xem từng thread của audio service
adb shell top -d 1 -H -p $(pidof android.hardware.audio.core-service)

# Mẫu output — thread bị spike:
# PID    TID  USER     PR  NI VIRT  RES  SHR S[%CPU] %MEM  TIME+ ARGS
# 1234   1237 audioser -16  0 512M  48M  12M R  98.5   1.2  0:03.21 audio_write_thd
```

### perf record — profiling hot path

```bash
# Record CPU profile trong 15 giây
adb shell perf record -g -F 999 \
  -p $(pidof android.hardware.audio.core-service) \
  -o /data/local/tmp/audio_perf.data \
  -- sleep 15

adb pull /data/local/tmp/audio_perf.data ./

# Generate flame graph
perf script -i audio_perf.data \
  --symfs=out/target/product/evk95/symbols > audio_perf.script

# Dùng FlameGraph scripts:
./stackcollapse-perf.pl audio_perf.script | ./flamegraph.pl > audio_flame.svg
```

### Mẫu perf report output

```
# Overhead  Command           Shared Object      Symbol
    38.45%  audio_write_thd   fsl_sai.ko         fsl_sai_trigger
    22.12%  audio_write_thd   libasound.so       snd_pcm_writei
    18.34%  audio_write_thd   core-impl.so       StreamOut::write
     8.91%  audio_write_thd   libc.so            memcpy
     5.23%  audio_write_thd   [kernel]           _raw_spin_lock_irqsave
```

→ `_raw_spin_lock_irqsave` chiếm 5.23% → spinlock contention trong kernel

### CPU affinity — pin audio thread

```cpp
// Pin audio write thread lên CPU 2-3 (dedicated cores)
#include <pthread.h>
#include <sched.h>

void StreamOut::pinToAudioCores() {
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
    CPU_SET(2, &cpuset);
    CPU_SET(3, &cpuset);

    if (pthread_setaffinity_np(mWriteThread.native_handle(),
                               sizeof(cpu_set_t), &cpuset) != 0) {
        ALOGE("Failed to set CPU affinity: %s", strerror(errno));
    }

    // Đặt realtime priority
    struct sched_param param = { .sched_priority = 3 };
    pthread_setschedparam(mWriteThread.native_handle(), SCHED_FIFO, &param);
}
```

---

## 2. ANR (Application Not Responding) Debug

### ANR xảy ra khi nào?

- Input event không xử lý trong 5 giây (foreground)
- Broadcast không xử lý trong 10 giây
- Service không start/bind trong 20 giây

### Lấy ANR trace

```bash
# ANR traces tự động lưu tại:
adb pull /data/anr/anr_2024-12-01-14-23-47.txt ./

# Hoặc trigger dump thủ công:
adb shell kill -3 $(pidof com.example.audioplayer)
adb logcat | grep "Sending SIGQUIT\|Wrote stack" -A 100
```

### Mẫu ANR trace — media app bị block bởi AudioFlinger

```
DALVIK THREADS (pid 5678):
"main" prio=5 tid=1 Blocked
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x73c04aa8 self=0x7b8a400a30
  | sysTid=5678 nice=-10 cgrp=default sched=0/0 handle=0x7b8e0ad4f8
  | state=S schedstat=( 23456789 1234567 234 ) utm=12 stm=3 core=1 HZ=100
  | stack=0x7fc5900000-0x7fc5902000 stackSize=8MB
  | held mutexes=
  at android.media.AudioTrack.write(Native Method)
  - waiting to lock <0x07a3b456> (a android.media.AudioTrack)
  - held by thread 12 ("AudioTrack")
  at com.example.audioplayer.Player.writeAudio(Player.java:234)

"AudioTrack" prio=5 tid=12 TimedWaiting
  | waiting on <0x07a3b456> 
  at java.lang.Thread.sleep(Native Method)
  at com.example.audioplayer.AudioBuffer.waitForSpace(AudioBuffer.java:89)
```

→ Main thread chờ AudioTrack lock; AudioTrack thread đang sleep chờ buffer

**Fix: AudioTrack.write() trong main thread là anti-pattern:**
```java
// WRONG: AudioTrack.write() blocking trên main thread
audioTrack.write(buffer, 0, buffer.length);  // blocks until consumed

// CORRECT: dedicated thread cho audio write
mAudioThread = new HandlerThread("audio_write", Process.THREAD_PRIORITY_AUDIO);
mAudioThread.start();
mAudioHandler = new Handler(mAudioThread.getLooper());
mAudioHandler.post(() -> audioTrack.write(buffer, 0, buffer.length));
```

---

## 3. Binder Delay Debug

### Kiểm tra Binder latency

```bash
# Binder transaction stats
adb shell cat /sys/kernel/debug/binder/stats | grep -E "transaction|pending"

# Xem Binder thread pool của audio service
adb shell dumpsys media.audio_flinger | grep "Binder thread"

# Log Binder slow transaction (> 1ms)
adb shell "echo binder_update_priority > /sys/kernel/debug/tracing/set_ftrace_filter"
adb shell "echo 1 > /sys/kernel/debug/tracing/tracing_on"
```

### Mẫu Binder timeout trong logcat

```
W/Binder  : Binder call to android.hardware.audio.core.IStreamOut took too long (1823ms)
            server pid=1234, calling pid=875
W/AudioFlinger: write() timed out: 1823ms, expected <50ms
E/AudioFlinger: AIDL HAL IStreamOut::write latency exceeded threshold
```

### Root cause — HAL write() bị block

```cpp
// WRONG: mutex quá rộng trong write path
ndk::ScopedAStatus StreamOut::write(...) {
    std::lock_guard<std::mutex> lock(mFullStateMutex);  // ← lock quá rộng
    doAlsaWrite();     // vài ms
    updateStats();     // vài ms
    notifyListeners(); // có thể block lâu
}

// CORRECT: minimize lock scope
ndk::ScopedAStatus StreamOut::write(...) {
    // Chuẩn bị data NGOÀI lock
    prepareBuffer(data);

    {
        std::lock_guard<std::mutex> lock(mWriteMutex);  // lock nhỏ, chỉ cho ALSA
        doAlsaWrite();
    }  // unlock ngay sau ALSA write

    // Các việc khác không cần lock
    updateStatsLockFree();
}
```

### Thread pool Binder — tăng worker threads

```cpp
// Trong HAL service main
int main() {
    android::ProcessState::self()->setThreadPoolMaxThreadCount(4);
    android::ProcessState::self()->startThreadPool();

    // Với AIDL HAL (NDK Binder):
    ABinderProcess_setThreadPoolMaxThreadCount(4);
    ABinderProcess_startThreadPool();
    ABinderProcess_joinThreadPool();
}
```

---

## 4. IO Bottleneck

### Phát hiện IO bottleneck

```bash
# I/O stats real-time
adb shell cat /proc/diskstats | grep mmcblk  # eMMC
adb shell iostat -x 1 5                       # nếu có

# Xem I/O của từng process
adb shell cat /proc/$(pidof android.hardware.audio.core-service)/io
# Output:
# rchar: 1234567   ← bytes read (from cache included)
# wchar: 9876543   ← bytes written
# syscr: 1234      ← read() syscall count
# syscw: 5678      ← write() syscall count
# read_bytes: 45678     ← actual disk reads
# write_bytes: 234567   ← actual disk writes
```

### Audio config file I/O (slow load bug)

```bash
# Trường hợp thực tế: HAL đọc config file mỗi lần write() → bottleneck nghiêm trọng

# Detect bằng strace
adb shell strace -p $(pidof android.hardware.audio.core-service) \
  -e trace=openat,read,write 2>&1 | grep -v "^---" | head -50

# Mẫu output nếu có vấn đề:
# openat(AT_FDCWD, "/vendor/etc/tas5828_config.json", O_RDONLY) = 7
# read(7, "{\n  \"registers\": [\n...", 4096) = 4096
# close(7)
# [repeated every write() call ← vấn đề!]
```

**Fix: cache config lúc init, không đọc lại:**
```cpp
class AlsaDevice {
    TasConfig mCachedConfig;  // ← load 1 lần

    bool open(const std::string& configPath) {
        if (!mCachedConfig.loaded) {
            mCachedConfig = TasConfig::loadFromFile(configPath);  // 1 lần
        }
        return applyConfig(mCachedConfig);
    }
};
```

---

## 5. Audio Latency — Measurement và Debug

### Đo round-trip latency

```bash
# Dùng OboeTester (Google tool)
adb install OboeTester.apk
adb shell am start -n com.google.sample.oboe.manualtest/.MainActivity

# Hoặc đo bằng loopback:
adb shell tinycap /sdcard/loopback.pcm -D 1 -d 0 -c 2 -r 48000 -b 16 &
adb shell tinyplay /sdcard/test_pulse.wav -D 2 -d 0 -p 256 -n 3
# Measure delay giữa pulse phát và pulse thu được
```

### Latency breakdown per layer

```
┌──────────────────────────────────────────────────────────┐
│ App → AudioTrack::write()                ~0.5ms           │
│ AudioFlinger MixerThread                 ~1-2ms           │
│ HAL IStreamOut::write()                  ~1ms             │
│ ALSA pcm_writei() (kernel)               ~0.5ms           │
│ DMA transfer                             ~21ms (1024/48k) │
│ DAC output                               ~0.1ms           │
├──────────────────────────────────────────────────────────┤
│ TOTAL typical                            ~24ms            │
│ Target automotive (navigation/TTS)       <50ms ✓          │
│ Target AEC echo cancellation             <10ms ← HARD     │
└──────────────────────────────────────────────────────────┘
```

### Tuning buffer size vs latency

```bash
# Xem current buffer config
adb shell dumpsys audio | grep -E "buffer_size|period|burst"

# audioflinger.xml — tune cho low latency
# /vendor/etc/audio/audioflinger.xml hoặc /system/etc/audio/audioflinger.xml
```

```xml
<audioflingerConfig>
    <globalConfig
        frameCount="512"       <!-- giảm xuống để giảm latency -->
        mmap_policy="2"
        mmap_exclusive_policy="2"/>
</audioflingerConfig>
```

---

## 6. systrace — End-to-End Latency Trace

```bash
# Trace audio pipeline từ app đến kernel
python $ANDROID_SDK/platform-tools/systrace/systrace.py \
  --time=10 \
  -o audio_systrace.html \
  audio hal binder sched freq idle

# Open audio_systrace.html trong Chrome
# Tìm: "AudioMixer" → "AudioOut" → "fsl_sai_trigger"
```

---

## 7. Performance Checklist

```
Khi gặp performance issue:

[ ] 1. Xác định layer bị chậm:
        top -H -p <pid>          → CPU hog ở thread nào?
        strace -p <pid>          → syscall nào chậm?
        binder stats             → Binder delay?

[ ] 2. CPU spike:
        [ ] perf record + flame graph
        [ ] Check spinlock contention (perf stat -e lock:*)
        [ ] Verify CPU affinity và scheduling policy

[ ] 3. ANR:
        [ ] Không blocking operation trên main thread
        [ ] AudioTrack.write() trong dedicated thread
        [ ] Timeout cho tất cả HAL calls

[ ] 4. Binder:
        [ ] write path không giữ Binder lock lâu
        [ ] Thread pool đủ lớn (4+)
        [ ] Không truyền large parcel

[ ] 5. IO:
        [ ] Config file load 1 lần lúc init
        [ ] strace kiểm tra unexpected file ops trong hot path
        [ ] tmpfs cho temp audio files
```
