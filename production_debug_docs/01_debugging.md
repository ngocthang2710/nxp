# 01 — Advanced Debugging: Kernel + Android

> Internal production debug guide — Embedded Linux / Android Automotive  
> Target: NXP i.MX95 (EVK95), Renesas R-Car H3 (R8A779x), AOSP 11–15

---

## 1. Kernel Panic — Phân Tích Stack Trace

### Khi nào gặp kernel panic?

- NULL pointer dereference trong driver (audio DMA, SAI, I2C)
- Use-after-free trong interrupt handler
- Stack overflow trong kernel thread
- Watchdog timeout (IOMMU fault, DMA stall)

### Log mẫu — kernel panic thực tế (NXP SAI DMA fault)

```
[   12.847321] Unable to handle kernel NULL pointer dereference at virtual address 0000000000000018
[   12.847350] Mem abort info:
[   12.847358]   ESR = 0x96000006
[   12.847365]   EC = 0x25: DABT (current EL), IL = 32 bits
[   12.847372] Data abort info:
[   12.847379]   ISV = 0, ISS = 0x00000006
[   12.847386]   CM = 0, WnR = 0
[   12.847393] user pgtable: 4k pages, 48-bit VAs, pgdp=000000004800c000
[   12.847401] [0000000000000018] pgd=0000000000000000, p4d=0000000000000000
[   12.847412] Internal error: Oops: 96000006 [#1] PREEMPT SMP
[   12.847420] CPU: 2 PID: 187 Comm: kworker/2:2 Not tainted 5.15.71 #1
[   12.847428] Hardware name: NXP i.MX95 EVK (DT)
[   12.847435] Workqueue: events fsl_sai_trigger_work
[   12.847443] pstate: 60400005 (nZCv daif +PAN -UAO -TCO -DIT -SSBS BSUM)
[   12.847451] pc : fsl_sai_trigger+0x94/0x1c0 [snd_soc_fsl_sai]
[   12.847460] lr : fsl_sai_trigger+0x5c/0x1c0 [snd_soc_fsl_sai]
[   12.847467] sp : ffff800009a3bc90
[   12.847474] x29: ffff800009a3bc90 x28: 0000000000000000 x27: ffff00000a2e4800
[   12.847484] x26: ffff00000a2e4000 x25: 0000000000000001 x24: ffff00000c180000
[   12.847493] Call trace:
[   12.847499]  fsl_sai_trigger+0x94/0x1c0 [snd_soc_fsl_sai]
[   12.847507]  snd_pcm_do_start+0x44/0x70
[   12.847514]  snd_pcm_action_single+0x50/0xa0
[   12.847521]  snd_pcm_action+0x118/0x148
[   12.847528]  snd_pcm_start+0x54/0x80
[   12.847534]  snd_pcm_ioctl_first_hw_params+0x150/0x200
[   12.847541]  snd_pcm_ioctl+0x34c/0x680
[   12.847548]  __arm64_sys_ioctl+0xa8/0x100
[   12.847555]  el0_svc_common+0xb8/0x190
[   12.847561]  el0_svc+0x28/0x38
```

### Step-by-step phân tích

**Bước 1 — Xác định fault address và register**
```
pc : fsl_sai_trigger+0x94/0x1c0
```
→ crash tại offset `0x94` trong function `fsl_sai_trigger`

**Bước 2 — addr2line để tìm dòng code**
```bash
# Build symbols phải có
addr2line -C -f -e \
  out/target/product/evk95/symbols/vendor/lib/modules/snd_soc_fsl_sai.ko \
  0x94

# Output:
# fsl_sai_trigger
# sound/soc/fsl/fsl_sai.c:387
```

**Bước 3 — Xem source tại dòng đó**
```c
// sound/soc/fsl/fsl_sai.c:387
static int fsl_sai_trigger(struct snd_pcm_substream *substream, int cmd,
                            struct snd_soc_dai *cpu_dai)
{
    struct fsl_sai *sai = snd_soc_dai_get_drvdata(cpu_dai);
    // ...
    regmap_write(sai->regmap, FSL_SAI_TCR2, ...);  // ← dereference NULL regmap
```

→ `sai->regmap` là NULL vì `regmap_init_mmio()` thất bại nhưng không check return code

**Bước 4 — Root cause**
```
x28: 0000000000000000  ← register x28 = NULL (là sai->regmap)
```

**Fix:**
```c
if (!sai->regmap) {
    dev_err(&sai->pdev->dev, "regmap not initialized\n");
    return -EINVAL;
}
```

---

## 2. User-Space Crash — Tombstone Analysis

### Tombstone là gì?

Android ghi `/data/tombstones/tombstone_NN` khi process crash (SIGSEGV, SIGABRT, SIGBUS).

### Lấy tombstone

```bash
adb shell ls -la /data/tombstones/
adb pull /data/tombstones/tombstone_07 ./tombstone_07.txt
cat tombstone_07.txt
```

### Mẫu tombstone thực tế — Audio HAL crash

```
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
Build fingerprint: 'NXP/evk95/evk95:15/AP3A.240905.015/eng.root.20241201.120000:eng/dev-keys'
Revision: '0'
ABI: 'arm64'
Timestamp: 2024-12-01 14:23:47.123456789+0700
Process uptime: 127s
Cmdline: android.hardware.audio.core-service
pid: 1234, tid: 1237, name: binder:1234_3  >>> android.hardware.audio.core-service <<<
uid: 1041
signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000028

x0  0000000000000000  x1  b400007c95a12040  x2  0000000000000001  x3  0000000000000000
x4  0000000000000002  x5  0000000000000000  x6  0000000000000000  x7  0000000000000000
x8  0000007c95a12000  x9  0000000000000000  x10 0000000000000000  x11 0000000000000000
x29 0000007ff3c4b8d0  x30 0000007c91234abc

backtrace:
  #00 pc 00000000000234bc  /vendor/lib64/hw/android.hardware.audio.core-impl.so (StreamOut::write(void const*, unsigned long)+0x12c) (BuildId: 4abc...)
  #01 pc 00000000000198a0  /vendor/lib64/hw/android.hardware.audio.core-impl.so (StreamOutAidl::write+0x88)
  #02 pc 0000000000034120  /system/lib64/libbinder_ndk.so (AParcel_readInt32+0x34)
  #03 pc 0000000000012340  /system/lib64/android.hardware.audio.core-V1-ndk.so
```

### Decode tombstone step-by-step

**Bước 1 — Xác định binary bị crash**
```
/vendor/lib64/hw/android.hardware.audio.core-impl.so
```

**Bước 2 — addr2line từng frame**
```bash
SYMBOLS=out/target/product/evk95/symbols

addr2line -C -f -e \
  ${SYMBOLS}/vendor/lib64/hw/android.hardware.audio.core-impl.so \
  0x000234bc

# Output:
# StreamOut::write(void const*, unsigned long)
# hardware/interfaces/audio/aidl/default/StreamOut.cpp:214
```

**Bước 3 — Xem source**
```cpp
// StreamOut.cpp:214
ndk::ScopedAStatus StreamOut::write(const std::vector<uint8_t>& data, int32_t* bytesWritten) {
    if (mAlsaDevice == nullptr) {  // ← NULL check bị bỏ qua
        *bytesWritten = 0;
        return ndk::ScopedAStatus::ok();
    }
    mAlsaDevice->write(data.data(), data.size());  // ← crash tại đây nếu mAlsaDevice = null
```

**Bước 4 — Dùng ndk-stack (tự động symbolize)**
```bash
adb logcat | ndk-stack -sym out/target/product/evk95/symbols
```

---

## 3. Deadlock Detection

### Triệu chứng

- ANR với stack trace hiển thị thread blocked `futex_wait`
- System bị đơ, không response
- `adb shell` vẫn được nhưng process bị hang

### Lấy thread dump

```bash
# Lấy full thread dump của tất cả process
adb shell kill -3 $(adb shell pidof android.hardware.audio.core-service)
# Output vào logcat: "Cmd line: android.hardware.audio.core-service"

# Hoặc dùng bugreport
adb bugreport /tmp/bugreport.zip
```

### Phát hiện deadlock bằng ftrace

```bash
# Enable lockdep tracing
adb shell "echo 1 > /proc/sys/kernel/lockdep"
adb shell "echo 1 > /sys/kernel/debug/tracing/events/lock/enable"
adb shell "echo 1 > /sys/kernel/debug/tracing/tracing_on"

# Trigger và đọc kết quả
adb shell "cat /sys/kernel/debug/tracing/trace" | grep -i "lock\|deadlock"
```

### Log mẫu — deadlock giữa AudioFlinger và HAL

```
"AudioOut_D" prio=5 tid=23 Blocked
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x13c00c40 self=0x7c95a12000
  | sysTid=1456 nice=-16 cgrp=audio cpuset=0 mems_allowed=0
  | state=S schedstat=( 234567890 12345678 890 ) utm=23 stm=4 core=2 HZ=100
  | stack=0x7ff3c40000-0x7ff3c42000 stackSize=1044KB
  | held mutexes=
  at __futex_wait_ex(long volatile*, bool, long, bool, timespec const*)
  - waiting to lock <0x0abc1234> (a android.hardware.audio.core.IStreamOut$Stub)
  - held by thread 17

"binder:1234_3" prio=5 tid=17 Blocked
  | waiting to lock <0x0def5678> (a java.lang.Object)  ← AudioFlinger lock
  - held by thread 23  ← AudioOut_D
```

→ Thread 23 giữ lock A, chờ lock B. Thread 17 giữ lock B, chờ lock A → **deadlock**

### Fix pattern

```cpp
// WRONG: nested lock với thứ tự không nhất quán
{
    std::lock_guard<std::mutex> lock1(mStreamMutex);
    std::lock_guard<std::mutex> lock2(mDeviceMutex);  // ← có thể deadlock
}

// CORRECT: dùng std::scoped_lock (C++17) — lock đồng thời
{
    std::scoped_lock lock(mStreamMutex, mDeviceMutex);  // deadlock-free
}

// HOẶC: luôn giữ thứ tự lock nhất quán toàn codebase
// Rule: mDeviceMutex luôn được lock TRƯỚC mStreamMutex
```

---

## 4. Race Condition Debug

### Kernel: CONFIG_KCSAN (Kernel Concurrency Sanitizer)

```bash
# Bật KCSAN trong kernel config
CONFIG_KCSAN=y
CONFIG_KCSAN_REPORT_ONCE_IN_MS=0

# Khi race xảy ra, dmesg sẽ in:
# [  123.456789] KCSAN: data-race in fsl_sai_trigger / fsl_sai_shutdown
```

### User-space: ThreadSanitizer (TSan)

```bash
# Build HAL với TSan
LOCAL_SANITIZE := thread
LOCAL_SANITIZE_DIAG := thread

# Run và kiểm tra output trong logcat:
# WARNING: ThreadSanitizer: data race (pid=1234)
#   Write of size 4 at 0x7c95a12040 by thread T23:
#     #0 StreamOut::setState
#   Previous read of size 4 at 0x7c95a12040 by thread T17:
#     #0 StreamOut::getState
```

---

## 5. Tools Reference

### gdb — Debug HAL process

```bash
# Attach to running process
adb shell gdbserver :5039 --attach $(pidof android.hardware.audio.core-service) &
adb forward tcp:5039 tcp:5039

# Trên host
aarch64-linux-android-gdb \
  out/target/product/evk95/symbols/vendor/lib64/hw/android.hardware.audio.core-impl.so

(gdb) target remote :5039
(gdb) set solib-search-path out/target/product/evk95/symbols/vendor/lib64/
(gdb) bt                    # backtrace
(gdb) info threads          # xem tất cả thread
(gdb) thread 3              # switch sang thread 3
(gdb) p mAlsaDevice         # in giá trị biến
(gdb) watch mState          # watchpoint khi mState thay đổi
```

### crash — Phân tích kernel coredump

```bash
# Cần: vmlinux + kernel core dump (qua kdump)
crash vmlinux vmcore

crash> bt          # backtrace của CPU tại thời điểm panic
crash> log         # kernel log buffer
crash> ps          # process list tại thời điểm crash
crash> files 187   # files đang mở của PID 187
crash> kmem -i     # memory info
```

### addr2line — Quick decode

```bash
# Script tự động decode toàn bộ tombstone
#!/bin/bash
SYMBOLS=out/target/product/evk95/symbols
TOMBSTONE=$1

grep -oP '(?<=#\d{2} pc )[0-9a-f]+\s+(/[^\s(]+)' "$TOMBSTONE" | \
while read OFFSET LIB; do
    SYMLIB="${SYMBOLS}${LIB}"
    if [ -f "$SYMLIB" ]; then
        echo "=== $LIB+$OFFSET ==="
        addr2line -C -f -e "$SYMLIB" "0x$OFFSET"
    fi
done
```

---

## 6. Debug Multi-Thread trong HAL

### Bật verbose logging cho thread

```cpp
// Trong HAL code
#include <sys/prctl.h>

void StreamOut::startWriteThread() {
    mWriteThread = std::thread([this]() {
        prctl(PR_SET_NAME, "audio_write_thd", 0, 0, 0);  // đặt tên thread
        while (!mStopRequested) {
            // ...
        }
    });
}
```

```bash
# Xem thread names
adb shell ps -T | grep audio
# Output:
# USER      PID   TID  CMD
# audioser  1234  1234 android.hardware.audio.core-service
# audioser  1234  1237 audio_write_thd
# audioser  1234  1238 audio_read_thd
```

### perf record — profiling multi-thread

```bash
# Record 10 giây trên process audio HAL
adb shell perf record -g -p $(pidof android.hardware.audio.core-service) \
  -o /data/local/tmp/audio_perf.data -- sleep 10

adb pull /data/local/tmp/audio_perf.data ./

# Report trên host (với symbols)
perf report --symfs=out/target/product/evk95/symbols \
  -i audio_perf.data
```

---

## 7. Checklist Khi Debug Crash

```
[ ] 1. Lấy tombstone: adb pull /data/tombstones/
[ ] 2. Xem signal: SIGSEGV (null ptr), SIGABRT (assert), SIGBUS (alignment)
[ ] 3. addr2line frame #00 trước tiên
[ ] 4. Xem register x0/x28/x29 — thường là NULL pointer
[ ] 5. Check fault addr: nếu = 0x0-0x1000 → null deref; nếu = 0xdeadbeef → use-after-free
[ ] 6. Cross-check với logcat thời điểm crash
[ ] 7. Reproduce với AddressSanitizer nếu không rõ cause
```
