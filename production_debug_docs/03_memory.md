# 03 — Memory Debugging

> Internal production guide — Memory leak, heap corruption, DMA, Binder  
> Target: Android Automotive AOSP, Embedded Linux Kernel

---

## 1. Kernel Memory Leak — kmemleak

### Bật kmemleak

```bash
# Kernel config (build time):
CONFIG_DEBUG_KMEMLEAK=y
CONFIG_DEBUG_KMEMLEAK_DEFAULT_OFF=y  # tắt mặc định, bật bằng kernel param

# Bật qua bootargs (thêm vào kernel cmdline):
# kmemleak=on

# Hoặc runtime:
adb shell "echo scan > /sys/kernel/debug/kmemleak"
adb shell "echo clear > /sys/kernel/debug/kmemleak"

# Trigger scan sau 5 phút test
sleep 300
adb shell "echo scan > /sys/kernel/debug/kmemleak"
adb shell "cat /sys/kernel/debug/kmemleak" > kmemleak_report.txt
```

### Mẫu kmemleak output — DMA buffer leak

```
unreferenced object 0xffff000009a40000 (size 4096):
  comm "kworker/2:2", pid 187, jiffies 4294897132 (age 3421.123s)
  hex dump (first 32 bytes):
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
  backtrace:
    [<0000000012345abc>] kmalloc include/linux/slab.h:581 [inline]
    [<0000000012345abc>] fsl_sai_dma_alloc+0x44/0xc0 [snd_soc_fsl_sai]
    [<0000000012345def>] fsl_sai_hw_params+0x180/0x280 [snd_soc_fsl_sai]
    [<0000000023456789>] snd_pcm_hw_params_user+0x120/0x1a0
```

→ `fsl_sai_dma_alloc` allocate buffer nhưng không free khi stream đóng

**Fix:**
```c
// Trong fsl_sai driver
static int fsl_sai_hw_params(...) {
    sai->dma_buf = kmalloc(size, GFP_KERNEL);  // allocate
    // ...
}

static int fsl_sai_hw_free(...) {
    kfree(sai->dma_buf);    // ← THÊM: phải free ở đây
    sai->dma_buf = NULL;
}

// HOẶC dùng devm_ (tự động free khi device unbind):
sai->dma_buf = devm_kmalloc(&pdev->dev, size, GFP_KERNEL);
```

---

## 2. User-Space Memory Leak — AddressSanitizer + Valgrind

### AddressSanitizer (ASan) — recommended cho HAL

```bash
# Android.bp cho HAL library
cc_library_shared {
    name: "android.hardware.audio.core-impl",
    sanitize: {
        address: true,       // ASan
        integer_overflow: true,
    },
}

# Chạy và xem logcat:
# ERROR: AddressSanitizer: heap-use-after-free on address 0x7c95a12040
# READ of size 8 at 0x7c95a12040 thread T23 (audio_write_thd)
#     #0 0x7c91234abc in StreamOut::write StreamOut.cpp:214
# 0x7c95a12040 was freed by thread T17:
#     #0 0x7c98765432 in StreamOut::~StreamOut StreamOut.cpp:98
```

### Leak Sanitizer (LSan) — phát hiện memory leak

```bash
# Build với LSan
cc_library_shared {
    name: "android.hardware.audio.core-impl",
    sanitize: {
        leak: true,
    },
}

# Đặt env var trước khi start service
adb shell "setprop vendor.asan.options detect_leaks=1"

# Output khi process exit hoặc kill:
# LeakSanitizer: detected memory leaks
# Direct leak of 4096 byte(s) in 1 object(s) allocated from:
#     #0 operator new[](unsigned long)
#     #1 AlsaDevice::openPcm AlsaDevice.cpp:87
#     #2 StreamOut::open StreamOut.cpp:145
```

### Valgrind — cho non-Android user-space (testing môi trường Linux)

```bash
# Test HAL standalone trên Linux target
valgrind --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --verbose \
         --log-file=valgrind_audio.txt \
         ./audio_hal_test

# Đọc report
grep "definitely lost\|indirectly lost\|Invalid" valgrind_audio.txt
```

---

## 3. Heap vs Stack — Phân Biệt và Debug

### Stack overflow trong HAL thread

```
# Dấu hiệu: SIGSEGV với fault addr gần với sp (stack pointer)
signal 11 (SIGSEGV), fault addr 0x0000007ff3c40000
sp : 0x0000007ff3c42000
# fault addr ≈ sp - 2000 → stack overflow
```

**Fix — tăng stack size:**
```cpp
// Khi tạo thread trong HAL
pthread_attr_t attr;
pthread_attr_init(&attr);
pthread_attr_setstacksize(&attr, 2 * 1024 * 1024);  // 2MB thay vì default 1MB
pthread_create(&mWriteThread, &attr, writeThreadFunc, this);
pthread_attr_destroy(&attr);
```

### Kiểm tra stack usage kernel thread

```bash
# Xem stack usage của kernel threads
adb shell cat /proc/*/status | grep -A5 "Name.*audio\|Name.*kworker" | grep -E "Name|VmStk"

# Với debugfs:
adb shell "echo 1 > /proc/sys/kernel/stack_tracer_enabled"
adb shell cat /proc/stack_depot_stats
```

### Heap fragmentation detection

```bash
# User-space: xem /proc/<pid>/smaps
adb shell cat /proc/$(pidof android.hardware.audio.core-service)/smaps \
  | grep -A10 "heap\|anon"

# Kernel slab allocator stats:
adb shell cat /proc/slabinfo | grep -i "kmalloc\|snd\|dma"
```

---

## 4. DMA Buffer Leak — Automotive IOMMU

### Kiểm tra DMA mappings

```bash
# Xem tất cả active DMA mappings
adb shell cat /sys/kernel/debug/dma_buf/bufinfo 2>/dev/null | head -50

# NXP IOMMU debug
adb shell cat /sys/kernel/debug/iommu/iova_domain 2>/dev/null

# Kiểm tra IOMMU faults trong dmesg
adb shell dmesg | grep -i "iommu\|ipmmu\|dma.*fault\|smmu"
```

### Mẫu IOMMU DMA fault (Renesas IPMMU)

```
[  145.234567] ipmmu-vmsa ffd00000.ipmmu-mm: Unhandled fault: status=0x00000001
[  145.234580]   device: rcar-sound (index 0)
[  145.234588]   fault address: 0x00000000deadbeef
[  145.234595]   fault type: read fault
```

→ Driver giải phóng DMA buffer nhưng DMA engine vẫn đang dùng

**Fix pattern:**
```c
// WRONG:
kfree(sai->dma_area);           // ← free trước khi DMA kết thúc
sai->dma_area = NULL;

// CORRECT:
dmaengine_terminate_sync(sai->dma_chan);  // chờ DMA hoàn toàn dừng
dma_free_coherent(dev, sai->dma_bytes, sai->dma_area, sai->dma_addr);
sai->dma_area = NULL;
```

### Track DMA buffer lifecycle

```c
// Debug macro để track alloc/free
#ifdef CONFIG_AUDIO_DMA_DEBUG
#define AUDIO_DMA_ALLOC(dev, size, cpu, dma) \
    do { \
        dev_dbg(dev, "DMA_ALLOC: size=%zu cpu=%p dma=%pad\n", size, cpu, &dma); \
        /* optionally record in debugfs */ \
    } while(0)

#define AUDIO_DMA_FREE(dev, size, cpu, dma) \
    dev_dbg(dev, "DMA_FREE: size=%zu cpu=%p dma=%pad\n", size, cpu, &dma)
#else
#define AUDIO_DMA_ALLOC(...)
#define AUDIO_DMA_FREE(...)
#endif
```

---

## 5. Binder Memory Issue

### Binder transaction buffer limits

```bash
# Xem Binder memory stats
adb shell cat /sys/kernel/debug/binder/stats | grep -A5 "BC_TRANSACTION\|buffer"

# Xem buffer của từng process
adb shell cat /sys/kernel/debug/binder/proc/$(pidof android.hardware.audio.core-service)
```

### Mẫu Binder OOM — thực tế

```
E/IPCThreadState: binder: driver returned error: -12
# errno 12 = ENOMEM → Binder transaction buffer (1MB per process) full

# Trong logcat:
E/Binder: !!! FAILED BINDER TRANSACTION !!! (parcel size = 2097152)
# 2MB parcel qua Binder → vượt quá giới hạn 1MB
```

**Root cause thường gặp:**

```cpp
// WRONG: gửi audio data qua Binder (anti-pattern)
// Audio data lớn → tràn Binder buffer
Status AudioControl::onAudioDataReceived(const std::vector<uint8_t>& rawAudio) {
    // rawAudio có thể vài MB → KHÔNG BAO GIỜ truyền qua Binder
}

// CORRECT: dùng shared memory (ashmem/gralloc) cho data lớn
// Chỉ truyền fd qua Binder, data thông qua shared memory
Status AudioControl::onAudioDataReceived(const ParcelFileDescriptor& shmemFd,
                                          int64_t byteCount) {
    // map shmem, đọc data trực tiếp
}
```

### Binder leaked proxy detection

```bash
# Kiểm tra số lượng Binder objects
adb shell dumpsys meminfo android.hardware.audio.core-service | \
  grep -E "Binder|Objects"

# Nếu "Binder Proxy Objects" tăng không ngừng → leak
# Dấu hiệu: mỗi lần reconnect HAL +1 proxy không được release
```

---

## 6. Memory Monitoring Script — Production

```bash
#!/system/bin/sh
# /vendor/bin/audio_mem_monitor.sh
# Chạy nền, log memory stats mỗi 60s

LOGFILE=/data/vendor/audio_logs/mem_stats.log
PID=$(pidof android.hardware.audio.core-service)

while true; do
    TS=$(date '+%Y-%m-%d %H:%M:%S')

    if [ -z "$PID" ]; then
        PID=$(pidof android.hardware.audio.core-service)
    fi

    if [ -n "$PID" ]; then
        VSZ=$(awk '/VmRSS/{print $2}' /proc/$PID/status 2>/dev/null)
        echo "$TS PID=$PID RSS=${VSZ}kB" >> $LOGFILE
    fi

    # Kernel slab stats for audio
    SLABS=$(grep -E "^snd|^kmalloc" /proc/slabinfo | awk '{sum += $3*$4} END {print sum}')
    echo "$TS SLAB_audio=${SLABS}B" >> $LOGFILE

    sleep 60
done
```

---

## 7. Memory Debug Checklist

```
Khi phát hiện memory issue:

[ ] 1. Xác định: kernel hay user-space?
        dmesg | grep -i "oom\|kmemleak" → kernel
        logcat | grep -i "OutOfMemory\|ENOMEM" → user-space

[ ] 2. Nếu kernel:
        [ ] Bật kmemleak, chạy scan sau 5 phút
        [ ] Check DMA alloc/free pairs
        [ ] Check devm_ vs manual alloc

[ ] 3. Nếu user-space:
        [ ] Build với ASan/LSan
        [ ] Xem /proc/<pid>/smaps trend
        [ ] Check Binder proxy count

[ ] 4. DMA específicamente:
        [ ] dmaengine_terminate_sync() trước khi free
        [ ] Verify IOMMU mapping lifetime

[ ] 5. Binder:
        [ ] Không truyền data > 100KB qua Binder
        [ ] Dùng ashmem/MmappedFile cho large data
        [ ] Release IBinder proxy khi không dùng
```
