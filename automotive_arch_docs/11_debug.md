# 11 — Debug & Production Issues
> Internal Tier-1 Reference | Android Automotive
> Memory leaks, ANR, Binder bottleneck, Boot delay, IPC latency

---

## 1. Memory Leak Detection

### 1.1 Native Memory Leak (C/C++ HAL)

**AddressSanitizer (ASan) — for eng builds**
```bash
# In Android.bp:
cc_binary {
    name: "vendor.audio-hal",
    sanitize: {
        address: true,         // ASan
        integer_overflow: true,
    },
}

# Run and capture:
adb shell setprop wrap.vendor.audio-hal "ASAN_OPTIONS=detect_leaks=1:log_path=/data/asan"
adb shell stop vendor.audio-hal && adb shell start vendor.audio-hal
# After trigger: adb pull /data/asan/
```

**Valgrind (for standalone native tests)**
```bash
adb push valgrind/arm64/valgrind /data/local/tmp/
adb shell /data/local/tmp/valgrind --tool=memcheck \
  --leak-check=full --show-leak-kinds=all \
  /data/local/tmp/audio_hal_test 2>&1 | tee valgrind_out.txt
```

**heaptrack — production-friendly**
```bash
adb shell heaptrack /vendor/bin/hw/android.hardware.audio.core-service
# After some time:
adb pull /data/heaptrack.audio-hal.<pid>.gz
heaptrack_gui heaptrack.audio-hal.<pid>.gz  # on PC
```

### 1.2 Java/Framework Memory Leak

```bash
# Heap dump analysis:
adb shell am dumpheap com.android.car /sdcard/car.hprof
adb pull /sdcard/car.hprof

# Analyze with MAT (Eclipse Memory Analyzer):
# Look for: Retained Heap, GC roots, Dominator tree

# Live heap stats:
adb shell dumpsys meminfo com.android.car
adb shell dumpsys meminfo --package com.android.car | grep -E "TOTAL|Native|Java"

# Detect leak pattern: growing heap over time
watch -n 5 'adb shell dumpsys meminfo com.android.car | grep TOTAL'

# Binder object leak:
adb shell dumpsys activity | grep -i "binder\|death"
adb shell cat /sys/fs/binder/procs/$(pidof system_server)/refs | wc -l
# If growing over time: binder object not released
```

### 1.3 Memory Leak Root Cause Patterns

```
Pattern 1: Context leak in Android Service
  CarAudioService stores Activity context (should be Application context)
  → Activity can't be GC'd → growing Retained Heap

Pattern 2: Static reference in HAL
  AudioHAL keeps static pointer to completed stream
  → StreamOutImpl never destroyed between calls
  Fix: use wp<StreamOutImpl> or explicit reset() on stream stop

Pattern 3: AIDL death recipient not unlinked
  client registers DeathRecipient, server dies, client reconnects
  but old DeathRecipient not unlinked → accumulates
  Fix: always call unlinkToDeath() before linkToDeath()

Pattern 4: Thread local storage in HAL thread pool
  Each binder thread allocates TLS buffer
  If thread pool grows (load spike), TLS never freed
  Fix: limit thread pool size, use explicit buffer pools
```

---

## 2. ANR Diagnosis

### 2.1 ANR Trace Analysis

```bash
# ANR traces location:
adb pull /data/anr/
ls /data/anr/  # anr_<timestamp>.txt

# Key sections in ANR trace:
# 1. Process info (PID, uptime)
# 2. Thread dump — find main thread state
# 3. "waiting to lock" — deadlock pattern
# 4. Binder transaction queue
```

**Reading ANR trace**
```
# Example ANR in CarService:
----- pid 2345 at 2024-01-15 10:23:45 -----
DALVIK THREADS (17):
"main" prio=5 tid=1 Blocked                 ← BLOCKED = deadlock likely
  | group="main" ...
  | waiting on <0x0b2a3c4d> (a java.lang.Object)
  | held by thread 8
  at com.android.car.CarAudioService.requestAudioFocus(CarAudioService.java:234)
  at ...

"Binder:2345_3" prio=5 tid=8 Blocked
  | waiting on <0x0c3b4d5e>
  | held by thread 1                         ← DEADLOCK: thread 1 ↔ thread 8
  at com.android.car.VehicleHalClient.getProperty(VehicleHalClient.java:89)
```

### 2.2 ANR Prevention Patterns

```java
// Anti-pattern: blocking binder call on main thread
// BAD:
@Override
public void onAudioFocusChange(int focusChange) {
    // This runs on main thread!
    mCarPropertyManager.setProperty(...);  // binder call — can block!
}

// GOOD: always offload
private final Handler mBgHandler = new Handler(BackgroundThread.getLooper());

@Override
public void onAudioFocusChange(int focusChange) {
    mBgHandler.post(() -> mCarPropertyManager.setProperty(...));
}

// Pattern: VHAL timeout protection
CompletableFuture<CarPropertyValue> future = 
    mCarPropertyManager.getPropertyAsync(PROP_ID, AREA_ID);
try {
    CarPropertyValue value = future.get(200, TimeUnit.MILLISECONDS);
} catch (TimeoutException e) {
    Log.w(TAG, "VHAL timeout — using cached value");
    return mCachedValue;
}
```

---

## 3. Binder Bottleneck

### 3.1 Identify

```bash
# High binder call rate:
adb shell dumpsys binder_calls_stats --histogram | head -50

# Blocked binder threads:
adb shell cat /proc/$(pidof audioserver)/task/*/wchan \
  | grep "binder_thread_read" | wc -l
# If > (maxThreads - 2): thread pool exhausted

# Binder transaction timeout:
adb logcat | grep "binder: .* transaction failed"

# Slow binder call trace:
adb shell atrace -b 32768 binder_driver binder_lock -t 5 \
  | python systrace.py > trace.html
```

### 3.2 Solutions

```cpp
// 1. Batch multiple calls into one
// Before: 10 × setVolume() = 10 binder round-trips
// After: setVolumeMultiband(bands[], gains[]) = 1 round-trip

// 2. Cache on client side
class AudioFocusCache {
    mutable std::mutex mutex_;
    std::map<int, FocusState> cache_;
    
    FocusState getFocus(int zoneId) {
        std::lock_guard<std::mutex> lock(mutex_);
        auto it = cache_.find(zoneId);
        if (it != cache_.end()) return it->second;  // no binder!
        return fetchFromServer(zoneId);  // only if not cached
    }
};

// 3. Event-driven instead of polling
// Bad: while(true) { val = getProperty(SPEED); sleep(100); }
// Good: registerCallback(SPEED, 10Hz) — server pushes updates

// 4. Use oneway for fire-and-forget
// AIDL: oneway void notifyEvent(VehicleEvent event);
// Client doesn't wait → ~50µs vs ~100µs for sync call
```

---

## 4. Boot Delay Investigation

### 4.1 Systematic Analysis

```bash
# Step 1: Identify which boot phase is slow
adb shell logcat -b events | grep "boot_progress"
# boot_progress_start, boot_progress_preload_start,
# boot_progress_preload_end, boot_progress_system_run, etc.

# Step 2: Perfetto boot trace
# (see 01_performance.md for setup)

# Step 3: init timing
adb shell cat /proc/bootconfig
adb shell dmesg | grep -E "^\[.*\] (init|Starting)" | head -50

# Step 4: Find slow service starts
adb logcat -b events | grep "am_proc_start\|am_activity_launch_time"

# Step 5: zygote preload timing
adb logcat | grep "Zygote.*preload" | head -10
```

### 4.2 Common Boot Delay Causes & Fixes

```
Cause 1: SELinux policy loading (2-3s on large policy)
  Symptom: "init: Loading SELinux policy" in dmesg, long gap
  Fix: precompile policy (BOARD_USES_ODMIMAGE := true)
  Fix: reduce policy size (remove unused types/rules)

Cause 2: fsck on /data partition
  Symptom: "e2fsck: ...." messages, random delay
  Fix: use F2FS filesystem (faster fsck), or f2fs_fsck_threads=4

Cause 3: Vendor HAL initialization order
  Symptom: AudioFlinger waiting for IModule/default (visible in logcat)
  Fix: ensure vendor.audio-hal.rc has class=hal, not core
  Fix: audio HAL should start before AudioFlinger

Cause 4: I2C device enumeration timeout
  Symptom: dmesg shows "i2c: probe of <addr> failed" with 200ms gap
  Fix: use deferred probe properly, don't retry-loop in probe()

Cause 5: CMA (Contiguous Memory Allocator) fragmentation
  Symptom: "CMA: alloc failed" in dmesg, driver retrying
  Fix: increase CMA region in DTS or kernel config
       CONFIG_CMA_SIZE_MBYTES=256
```

---

## 5. IPC Latency Profiling

```bash
# End-to-end SOME/IP → CarService → App latency
# Use custom ATRACE markers:

# In VehicleHAL (C++):
# ATRACE_BEGIN("VHAL::onVehicleEvent");
# ... process event
# ATRACE_END();

# In CarPropertyService (Java):
# Trace.beginSection("CarPropertyService::onPropertyEvent");

# In App (Java):
# Trace.beginSection("App::onCarPropertyChange");

# Run Perfetto, find latency chain in ui.perfetto.dev

# Quick IPC latency measurement:
adb shell systrace.py -b 32768 -t 5 \
  -a com.android.car binder_driver \
  -o /sdcard/ipc_trace.html
adb pull /sdcard/ipc_trace.html
```

---

## 6. Production Debugging Toolkit

```bash
# === QUICK HEALTH CHECK ===
# Memory:
adb shell dumpsys meminfo | grep -E "Total RAM|Free RAM|Used RAM"

# CPU load:
adb shell top -n 1 -b | head -20

# Binder health:
adb shell cat /sys/fs/binder/stats | grep -E "proc:|transactions:"

# Audio stack:
adb shell dumpsys media.audio_flinger | grep -E "Output|Input|Error"

# Vehicle signals flowing:
adb shell dumpsys android.hardware.automotive.vehicle | grep -c "prop:"

# === CRASH ANALYSIS ===
# Tombstone (native crash):
adb shell ls /data/tombstones/
adb pull /data/tombstones/tombstone_00
# addr2line for symbolization:
addr2line -C -f -e out/target/product/evk95/symbols/vendor/bin/hw/audio-hal \
  0xdeadbeef

# ANR:
adb pull /data/anr/

# Kernel oops:
adb shell dmesg | grep -A20 "Oops\|BUG:\|kernel NULL pointer"

# === LONG-RUNNING ISSUES ===
# Memory growth:
watch -n 60 'adb shell dumpsys meminfo com.android.car | grep TOTAL >> /tmp/mem_log.txt'

# Binder handle leak:
watch -n 60 'adb shell cat /sys/fs/binder/procs/$(adb shell pidof system_server)/refs | wc -l'
```
