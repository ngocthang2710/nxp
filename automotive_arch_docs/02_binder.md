# 02 — Binder IPC Deep Dive
> Internal Tier-1 Reference | Android Automotive
> Source: drivers/android/binder.c, frameworks/native/libs/binder/

---

## 1. Architecture Overview

```
Process A (Client)                    Process B (Server)
┌─────────────────┐                  ┌─────────────────┐
│  libbinder      │                  │  libbinder      │
│  BpBinder       │                  │  BBinder        │
│  IPCThreadState │                  │  IPCThreadState │
└────────┬────────┘                  └────────┬────────┘
         │ ioctl(BINDER_WRITE_READ)            │
         ▼                                    ▼
┌──────────────────────────────────────────────────────┐
│              /dev/binder  (kernel driver)            │
│   binder.c: binder_transaction() → copy_from_user   │
│             mmap'd buffer: ONE copy across procs     │
└──────────────────────────────────────────────────────┘
```

**Key insight**: Binder uses a single `mmap()` region per process. Data is copied ONCE from sender's user space into the receiver's mmap'd region — no kernel buffer intermediary.

---

## 2. Transaction Flow — Source Level

### 2.1 Client Side (user space → kernel)

```cpp
// frameworks/native/libs/binder/IPCThreadState.cpp

status_t IPCThreadState::transact(int32_t handle,
                                   uint32_t code,
                                   const Parcel& data, ...)
{
    // 1. Write BC_TRANSACTION command to mOut parcel
    writeTransactionData(BC_TRANSACTION, binderFlags, handle, code, data);
    
    // 2. ioctl into kernel
    return waitForResponse(reply);
}

status_t IPCThreadState::waitForResponse(Parcel* reply, ...) {
    while(1) {
        talkWithDriver();         // ioctl(mProcess->mDriverFD, BINDER_WRITE_READ, &bwr)
        // process BR_REPLY, BR_TRANSACTION, etc.
    }
}
```

### 2.2 Kernel Side — binder_transaction()

```c
// drivers/android/binder.c — key function
static void binder_transaction(struct binder_proc *proc,
                                struct binder_thread *thread,
                                struct binder_transaction_data *tr,
                                int reply, binder_size_t extra_buffers_size)
{
    // 1. Find target process
    target_proc = binder_get_proc_node(tr->target.handle);
    
    // 2. Allocate buffer in TARGET process's mmap region
    //    This is the "one copy" — kernel copies from sender's user space
    //    directly into receiver's mmap'd memory
    t->buffer = binder_alloc_new_buf(&target_proc->alloc,
                                      tr->data_size,
                                      tr->offsets_size, ...);
    
    // 3. Copy data: sender user space → target mmap buffer
    copy_from_user(t->buffer->data,
                   (const void __user *)(uintptr_t)tr->data.ptr.buffer,
                   tr->data_size);
    
    // 4. Translate binder objects (handles → pointers in target)
    binder_translate_binder(fp, t, thread);
    
    // 5. Wake up target thread
    binder_wakeup_thread_ilocked(target_proc, target_thread, ...);
}
```

### 2.3 Server Side — receiving transaction

```cpp
// Server loop (in each Binder thread):
status_t IPCThreadState::getAndExecuteCommand() {
    result = talkWithDriver();      // blocks on ioctl BINDER_WRITE_READ
    // Returns with BR_TRANSACTION
    
    result = executeCommand(cmd);
    // → calls BBinder::transact()
    // → calls your service's onTransact()
}
```

---

## 3. Thread Pool Management

```
Default thread pool: 1 main thread + (nThreads-1) spawned on demand
Maximum: 15 threads per process (BINDER_MAX_THREADS default)

AudioServer thread pool:
  main binder thread (always blocked waiting)
  + spawned threads on demand (up to 8 for audio)
  + real-time FastMixer thread (separate, not binder pool)
```

**Configuration**
```cpp
// In main() of a service:
ProcessState::self()->setThreadPoolMaxThreadCount(8);
ProcessState::self()->startThreadPool();
IPCThreadState::self()->joinThreadPool();  // main thread joins pool

// Per-thread priority (critical for audio service):
void AudioFlinger::binderDied(const wp<IBinder>& who) {
    // ...
}

// RT binder threads (Android 12+):
// /proc/<pid>/status: check "Threads:" count
// /sys/fs/binder/procs/<pid>/threads
```

**Debugging thread pool exhaustion**
```bash
# Symptom: "binder: <pid>:<tid> transaction failed, no thread"
adb shell cat /sys/fs/binder/procs/$(pidof audioserver)/threads

# Count active + idle threads:
adb shell cat /proc/$(pidof audioserver)/status | grep Threads

# Trace binder calls:
adb shell atrace --list_categories | grep binder
adb shell atrace -b 8192 binder_driver binder_lock -t 5 > /sdcard/binder_trace.html
```

---

## 4. ServiceManager

### 4.1 Role & Implementation

```
ServiceManager is the DNS of Binder:
  - Runs as PID 1 service (servicemanager)
  - Uses handle 0 (special — hard-coded in binder driver)
  - All services register via addService()
  - Clients look up via getService() / checkService()

AIDL definition:
  frameworks/native/cmds/servicemanager/ServiceManager.cpp
  frameworks/native/libs/binder/include/binder/IServiceManager.h
```

**Service registration flow**
```
                                         ┌──────────────────┐
AudioFlinger::onFirstRef()               │  ServiceManager  │
  → sp<IServiceManager> sm =             │  (handle 0)      │
      defaultServiceManager()            └────────┬─────────┘
  → sm->addService("media.audio_flinger",         │ stores name→handle mapping
                    this)  ─────────────────────► │
                                                   │
Later: AudioPolicyService::connectAudioServer()    │
  → sm->getService("media.audio_flinger") ────────►│ returns handle N
  → BpAudioFlinger(handle_N)                        │
```

### 4.2 VINTF-based Service Discovery (Android 11+)

```bash
# hwservicemanager for HIDL (Android 11-12):
adb shell hwservicemanager list | grep audio
# → android.hardware.audio@6.0::IDevicesFactory/default

# servicemanager for AIDL (Android 13+):
adb shell service list | grep audio
# → audio.hardware.module.primary: [android.hardware.audio.core.IModule]

# Check if HAL is registered:
adb shell dumpsys servicediscovery | grep audio
```

---

## 5. Binder Object Lifecycle

```cpp
// BpBinder (proxy) — client side
// BBinder (base) — server side
// sp<T> / wp<T> — strong/weak refs managed by binder

// When server dies:
// 1. kernel sends BR_DEAD_BINDER to all clients with references
// 2. Client's BpBinder::sendObituary() is called
// 3. DeathRecipient::binderDied() called on client thread

// Audio use case — reconnect on HAL death:
class AudioFlinger : public BnAudioFlinger {
    // monitor AIDL HAL death:
    class HalDeathRecipient : public IBinder::DeathRecipient {
        void binderDied(const wp<IBinder>& who) override {
            ALOGE("AudioHAL died — reinitializing");
            gAudioFlinger->mediaServerDied();  // triggers HAL reload
        }
    };
};
```

---

## 6. Binder Security

```cpp
// Caller identity — inside server's onTransact():
uid_t callingUid = IPCThreadState::self()->getCallingUid();
pid_t callingPid = IPCThreadState::self()->getCallingPid();

// Check permission:
if (callingUid != AID_AUDIOSERVER && callingUid != AID_SYSTEM) {
    return PERMISSION_DENIED;
}

// SELinux binder checks happen BEFORE onTransact():
// policy: allow audioserver hal_audio_server binder:call
// See: /system/sepolicy/private/audioserver.te
```

---

## 7. Binder Performance

### 7.1 Latency Characteristics

```
Binder round-trip latency (measured on i.MX95, Android 15):
  Idle system:        ~100µs
  Under load:         ~500µs - 2ms
  HAL async call:     ~50µs  (oneway transaction)

AudioFlinger → AIDL HAL write():
  Measured via ATRACE: ~80-120µs per 5.3ms period (48kHz, 256 frames)
  Budget: must complete in <50% of period = 2.65ms
```

### 7.2 Optimizations

```cpp
// 1. Use oneway (async) where reply not needed
// AIDL: oneway void onVehicleEvent(VehicleEvent event);
// No blocking — fire and forget

// 2. Parcel pre-allocation — avoid repeated malloc
Parcel data;
data.setDataCapacity(1024);  // pre-allocate, reuse across calls

// 3. Flat structures — avoid deep nested Parcelable
// Bad: AudioConfig → nested AudioFormat → nested ChannelMask
// Good: flat struct with primitives only

// 4. Batch small calls
// Bad: 100 × setVolume(ch, vol)
// Good: setVolumeMultiChannel(volumes[100])
```

### 7.3 Bottleneck Detection

```bash
# binder transaction stats:
adb shell cat /sys/fs/binder/stats
# Look for: "transaction_complete", "failed_at"

# Per-process binder stats:
adb shell cat /sys/fs/binder/procs/$(pidof audioserver)/stats

# Trace slow binder calls (>1ms):
adb shell dumpsys binder_calls_stats | grep -A3 "audio"

# Find blocked threads:
adb shell cat /proc/$(pidof audioserver)/task/*/wchan | sort | uniq -c | sort -rn
# "binder_thread_read" = waiting for reply (normal)
# "futex_wait_queue_me" = waiting for lock (investigate)
```

---

## 8. Real-World Case: Binder Bottleneck in Audio Focus

### Problem
Audio focus request from navigation app taking 80ms — causing 80ms mute on media.

### Analysis
```bash
adb shell atrace -b 16384 binder_driver binder_lock am audio -t 3 > trace.html

# Found in trace:
# CarAudioService.requestAudioFocus() → blocked 78ms on binder lock
# Root cause: VehicleHAL callback (SOME/IP) was calling CarService
#             on same binder thread as audio focus handler
```

### Fix
```java
// CarAudioService.java — use handler thread to decouple
// Before: vehicleCallback called requestFocus directly on binder thread
// After:
private final Handler mAudioFocusHandler = new Handler(
    AudioFocusHandlerThread.getLooper());

@Override
public void onVehicleEvent(VehicleEvent event) {
    // Post to dedicated thread — don't block binder pool
    mAudioFocusHandler.post(() -> handleVehicleFocusChange(event));
}
```

---

## 9. Debug Reference

```bash
# Full binder debug dump:
adb shell dumpsys --pid $(pidof audioserver)

# Find binder ref counts (detect leaks):
adb shell cat /sys/fs/binder/procs/$(pidof audioserver)/refs

# List all services and their binder handles:
adb shell service list

# Check AIDL HAL is registered:
adb shell service check android.hardware.audio.core.IModule/default

# Simulate binder death (for testing reconnect logic):
adb shell kill -9 $(pidof vendor.audio-hal)
# Watch logcat: "HalDeathRecipient: AudioHAL died"

# Binder call graph (who calls whom):
adb shell dumpsys binder_calls_stats
```
