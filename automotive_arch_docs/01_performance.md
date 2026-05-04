# 01 — System Performance & Optimization
> Internal Tier-1 Reference | Android Automotive + Embedded Linux
> Target: Senior/Architect level — NXP i.MX95 / Renesas R-Car H3

---

## 1. Boot Time Optimization

### 1.1 Boot Phase Breakdown

```
Power ON
  │
  ├─► BootROM (~5ms)         ← fixed, not optimizable
  ├─► SPL/U-Boot (~200ms)    ← optimize: remove unused drivers, parallel init
  ├─► Linux kernel (~800ms)  ← optimize: initcall parallelism, driver deferral
  ├─► init/Android (~2000ms) ← optimize: zygote preload, service ordering
  └─► App ready              ← target: <5s for IVI cluster display
```

### 1.2 Kernel Boot Optimization

**Step 1: Profile với initcall_debug**
```bash
# Add to bootargs in DTS or U-Boot env
bootargs += "initcall_debug printk.time=1 quiet"

# Extract and sort
dmesg | grep "initcall" | awk '{print $3, $5}' | sort -n > initcall_profile.txt
```

**Step 2: Identify bottlenecks**
```
# Typical culprits on i.MX95:
[  0.823] imx_thermal: probe took 120ms  → PMIC I2C slow
[  1.102] fsl_sai: probe deferred        → clock not ready
[  1.450] xhci_hcd: init took 250ms      → USB PHY init
```

**Step 3: Async probe + driver ordering**
```c
// In driver probe, use devm_request_irq with IRQF_SHARED
// Mark driver as async-probe capable:
static struct platform_driver my_driver = {
    .probe = my_probe,
    .driver = {
        .name = "my-device",
        .probe_type = PROBE_PREFER_ASYNCHRONOUS,  // ← key
    },
};
```

**Step 4: Kernel config trimming**
```bash
# Disable in defconfig for production:
CONFIG_DEBUG_FS=n
CONFIG_FTRACE=n          # only enable in eng build
CONFIG_KPROBES=n
CONFIG_KCSAN=n
CONFIG_SLUB_DEBUG=n

# Enable for boot speed:
CONFIG_INITRAMFS_COMPRESSION_LZ4=y   # faster than gzip
CONFIG_ZRAM=y                        # reduce swap latency
CONFIG_MULTICORE_CPUIDLE=y
```

### 1.3 Android Boot Optimization

**Zygote preload tuning**
```java
// frameworks/base/core/java/com/android/internal/os/ZygoteInit.java
// preloadClasses() — controls which classes are loaded at boot

// Reduce preload list for automotive (strip consumer classes):
// /system/etc/preloaded-classes — remove unused entries
// Target: reduce from ~4000 to ~2500 classes for IVI
```

**Service start ordering — init.rc**
```rc
# Critical path services only in early-init
on early-init
    start ueventd
    start hwservicemanager   # must be first
    start vndservicemanager

on init
    start servicemanager
    # DEFER non-critical:
    # start statsd          → move to post-boot trigger
    # start incident        → not needed in automotive

# Custom trigger for IVI display readiness
on property:vendor.display.ready=1
    start CarService
    start cluster_service
```

**Systrace boot analysis**
```bash
# Capture boot trace
adb shell atrace --async_start -b 32768 -c am wm binder_driver sched
# After boot complete:
adb shell atrace --async_stop -o /sdcard/boot_trace.html
adb pull /sdcard/boot_trace.html
# Open in chrome://tracing or ui.perfetto.dev
```

---

## 2. CPU Scheduling

### 2.1 CFS (Completely Fair Scheduler)

```
CFS key parameters:
  /proc/sys/kernel/sched_latency_ns        default: 6000000 (6ms)
  /proc/sys/kernel/sched_min_granularity_ns default: 750000
  /proc/sys/kernel/sched_wakeup_granularity_ns

Automotive tuning (IVI — latency sensitive):
  sched_latency_ns = 4000000        ← reduce for responsiveness
  sched_min_granularity_ns = 500000
```

**cgroup-based scheduling (Android)**
```bash
# Android uses cgroups v2 for app scheduling
# /dev/cpuctl/  — cpu controller
# /dev/cpuset/  — cpu affinity

# Check cgroup assignments:
adb shell cat /proc/$(pidof audioserver)/cgroup

# AudioFlinger gets RT scheduling — verify:
adb shell ps -A -o PID,NAME,SCHED | grep audio
# Expect: FF (SCHED_FIFO) with priority 99
```

### 2.2 RT Scheduling for Audio/CAN

```c
// Setting RT priority for audio HAL thread — automotive critical
#include <sched.h>
#include <pthread.h>

void set_rt_priority(pthread_t thread, int priority) {
    struct sched_param param;
    param.sched_priority = priority;  // 1-99, AudioFlinger uses 99
    int ret = pthread_setschedparam(thread, SCHED_FIFO, &param);
    if (ret != 0) {
        ALOGE("Failed to set RT priority: %s", strerror(ret));
        // On production: this is fatal for audio thread
    }
}

// In HAL thread init:
// Priority hierarchy (automotive):
//   99 — AudioFlinger FastMixer
//   98 — CAN bus receiver (safety-critical signals)
//   90 — SOME/IP receiver
//   80 — Audio HAL write thread
//   20 — Regular app threads
```

### 2.3 CPU Affinity — i.MX95 (4 big + 4 LITTLE)

```bash
# i.MX95: CPU0-3 = Cortex-A55 (LITTLE), CPU4-7 = Cortex-A55 (big variant)
# Pin audio-critical threads to big cores:

# Via taskset:
taskset -p 0xF0 $(pidof audioserver)   # run on CPU4-7

# Via cpuset in init.rc:
mkdir /dev/cpuset/audio
write /dev/cpuset/audio/cpus 4-7
write /dev/cpuset/audio/mems 0
chown system system /dev/cpuset/audio/tasks

# Assign thread to cpuset:
echo <tid> > /dev/cpuset/audio/tasks
```

---

## 3. Memory Management

### 3.1 DMA-BUF

```
DMA-BUF is the standard zero-copy buffer sharing mechanism in Linux 5.x+
Used in: Camera→GPU, Audio DMA, Display, Video codec

Architecture:
  Exporter (allocates buffer)  ←→  Importer (uses buffer)
         │                               │
         └──── dma_buf fd (shared) ──────┘
                      │
              dma_buf_attach()
              dma_buf_map_attachment()
              sg_table → physical pages
```

**DMA-BUF in Audio context (i.MX95)**
```c
// Audio DMA buffer allocation — SDMA/EDMA
// fsl_sai driver: sound/soc/fsl/fsl_sai.c

struct dma_buf *audio_dmabuf_alloc(struct device *dev, size_t size) {
    // Use dma_alloc_coherent for SAI DMA
    void *vaddr = dma_alloc_coherent(dev, size, &daddr, GFP_KERNEL);
    
    // Export as dma_buf for sharing with userspace HAL
    DEFINE_DMA_BUF_EXPORT_INFO(exp_info);
    exp_info.ops   = &audio_dmabuf_ops;
    exp_info.size  = size;
    exp_info.priv  = buf_priv;
    return dma_buf_export(&exp_info);
}

// Key ops to implement:
static const struct dma_buf_ops audio_dmabuf_ops = {
    .attach        = audio_dmabuf_attach,
    .map_dma_buf   = audio_dmabuf_map,
    .unmap_dma_buf = audio_dmabuf_unmap,
    .release       = audio_dmabuf_release,
    .mmap          = audio_dmabuf_mmap,    // for HAL userspace access
};
```

### 3.2 ION (Legacy — Android < 12)

```
ION was the Android-specific buffer allocator, replaced by DMA-BUF heaps in Android 12+

Legacy flow (Android 11 on R-Car):
  HAL calls: ion_alloc() → fd
             ion_import_fd() → handle
             ion_map() → virtual addr
  
ION heaps on R-Car H3:
  ION_HEAP_TYPE_SYSTEM      — vmalloc-backed
  ION_HEAP_TYPE_DMA         — DMA coherent (for audio)
  ION_HEAP_TYPE_CARVEOUT    — reserved contiguous (for video)
```

**DMA-BUF Heaps (Android 12+)**
```c
// New API: /dev/dma_heap/system, /dev/dma_heap/system-uncached
#include <linux/dma-heap.h>

int fd = open("/dev/dma_heap/system", O_RDONLY);
struct dma_heap_allocation_data data = {
    .len        = 4096 * 1024,  // 4MB
    .fd_flags   = O_RDWR | O_CLOEXEC,
    .heap_flags = 0,
};
ioctl(fd, DMA_HEAP_IOCTL_ALLOC, &data);
// data.fd is now a dma_buf fd
```

### 3.3 Page Cache Optimization for IVI

```bash
# Android automotive — tune vm parameters for IVI workload
# Add to init.rc or sysctl.conf:

# Reduce swappiness (IVI has enough RAM, avoid swap thrash)
write /proc/sys/vm/swappiness 10

# Increase dirty ratio for large media writes
write /proc/sys/vm/dirty_ratio 20
write /proc/sys/vm/dirty_background_ratio 5

# Tune vfs_cache_pressure
write /proc/sys/vm/vfs_cache_pressure 50

# Monitor page cache:
adb shell cat /proc/meminfo | grep -E "Cached|Buffers|Active|Inactive"

# Find memory hogs:
adb shell dumpsys meminfo --checkin | sort -t, -k13 -rn | head -20
```

---

## 4. Tracing

### 4.1 ftrace — Kernel-level

```bash
# Setup ftrace for function tracing
mount -t debugfs none /sys/kernel/debug

# Trace specific function
echo function > /sys/kernel/debug/tracing/current_tracer
echo fsl_sai_hw_params > /sys/kernel/debug/tracing/set_ftrace_filter
echo 1 > /sys/kernel/debug/tracing/tracing_on

# Trigger action (e.g., play audio)
tinyplay /sdcard/test.wav -D 0 -d 0

echo 0 > /sys/kernel/debug/tracing/tracing_on
cat /sys/kernel/debug/tracing/trace > /sdcard/trace_sai.txt
```

**Function graph trace — for latency measurement**
```bash
echo function_graph > /sys/kernel/debug/tracing/current_tracer
echo fsl_sai_trigger > /sys/kernel/debug/tracing/set_graph_function
echo 3 > /sys/kernel/debug/tracing/max_graph_depth  # limit depth
```

**Dynamic events — no recompile**
```bash
# Probe on fsl_sai_hw_params entry, capture first arg
echo 'p:sai_hw_params fsl_sai_hw_params substream=%x0 params=%x1' \
  > /sys/kernel/debug/tracing/kprobe_events

echo 1 > /sys/kernel/debug/tracing/events/kprobes/sai_hw_params/enable
```

### 4.2 perf — CPU Performance Counters

```bash
# CPU cycles breakdown for audioserver
perf record -g -p $(pidof audioserver) -e cycles,cache-misses,branch-misses sleep 5
perf report --stdio

# Find hot functions in HAL:
perf top -p $(pidof vendor.audio-hal) --call-graph dwarf

# Cache miss analysis — critical for audio DSP code
perf stat -e L1-dcache-misses,LLC-load-misses \
  -p $(pidof audioserver) sleep 2

# Typical output to look for:
#   L1-dcache-misses: >5% → memory layout issue in AudioFlinger buffer
#   LLC-load-misses: high → circular buffer crossing cache line
```

**perf for boot profiling**
```bash
# Record boot from kernel start
perf record -g -a --delay -1 sleep 30
# -a: all CPUs, --delay -1: start immediately
# Produces perf.data, analyze after boot
```

### 4.3 Systrace / Perfetto — Android Framework

```bash
# Perfetto (Android 10+) — preferred for automotive
# Config file: perfetto.cfg
cat > /sdcard/perfetto.cfg << 'EOF'
buffers: { size_kb: 65536 fill_policy: RING_BUFFER }
data_sources: { config { name: "linux.ftrace"
  ftrace_config {
    ftrace_events: "sched/sched_switch"
    ftrace_events: "sched/sched_wakeup"
    ftrace_events: "power/cpu_frequency"
    ftrace_events: "audio_hw_if"   # custom audio trace events
    atrace_categories: "audio"
    atrace_categories: "am"
    atrace_categories: "binder_driver"
  }
}}
data_sources: { config { name: "android.process_stats" }}
duration_ms: 5000
EOF

adb shell perfetto -c /sdcard/perfetto.cfg --txt -o /sdcard/trace.pb
adb pull /sdcard/trace.pb
# Open at ui.perfetto.dev
```

**Custom ATRACE in HAL/Service**
```cpp
#include <utils/Trace.h>

// In AudioHAL write():
ATRACE_BEGIN("AudioHAL::write");
// ... actual write to ALSA
ATRACE_END();

// With value (e.g., buffer fill level):
ATRACE_INT("audio_buffer_fill", bytes_available);

// In Java service:
Trace.beginSection("CarAudioService.requestFocus");
// ...
Trace.endSection();
```

---

## 5. Real-World Case: Audio Boot Latency on i.MX95

### Problem
First audio output delayed 3.2s after Android boot — unacceptable for IVI startup chime.

### Root Cause Analysis
```
Boot trace analysis (Perfetto):
  T+0ms    kernel boot
  T+820ms  AudioFlinger starts
  T+1200ms AudioPolicyService starts
  T+2100ms HAL connects (AIDL binder ready)
  T+2800ms tinyalsa pcm_open() called
  T+3200ms first audio sample out ← 400ms in pcm_open!

ftrace on fsl_sai_hw_params showed:
  fsl_sai_hw_params: 380ms → waiting for ASRC clock lock
```

### Fix
```c
// fsl_asrc.c — reduce ASRC lock timeout
// Original: wait 500ms for lock
// Fix: poll faster + reduce idle time

static int fsl_asrc_config_pair(struct fsl_asrc_pair *pair, ...)
{
    // Reduce polling interval from 10ms to 1ms
    for (i = 0; i < 100; i++) {  // was: 50 iterations × 10ms
        if (regmap_read(asrc->regmap, REG_ASRSTR, &val) == 0)
            if (val & ASRSTR_AOLE)
                break;
        usleep_range(800, 1000);  // was: 10000
    }
}
```

**Result**: First audio latency reduced from 3200ms → 920ms.

---

## 6. Debug Commands Cheatsheet

```bash
# CPU freq/governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq

# Thermal throttling check
cat /sys/class/thermal/thermal_zone*/temp
cat /sys/class/thermal/thermal_zone*/type

# Memory pressure
adb shell cat /proc/pressure/memory

# IRQ distribution (check audio DMA IRQ pinned to correct CPU)
cat /proc/interrupts | grep -i "sai\|sdma\|edma"

# Binder thread usage
adb shell cat /proc/$(pidof audioserver)/status | grep Threads

# OOM killer events
dmesg | grep -i "oom_kill\|out of memory"

# ftrace quick one-liner for function latency
trace-cmd record -p function_graph -g fsl_sai_trigger \
  -- tinyplay /sdcard/test.wav -D 0 -d 0 -d 1
trace-cmd report | head -100
```
