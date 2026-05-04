# 05 — Android System Service & HAL Design
> Internal Tier-1 Reference | Android Automotive
> SystemService lifecycle, AIDL/HIDL, HAL architecture

---

## 1. System Service Lifecycle

```
Boot sequence:
  init → zygote → system_server
                      │
                      ├─ SystemServiceManager.startBootPhase()
                      │
                      ├─ PHASE_WAIT_FOR_DEFAULT_DISPLAY (100)
                      │     └─ DisplayManagerService
                      │
                      ├─ PHASE_LOCK_SETTINGS_READY (480)
                      │     └─ LockSettingsService
                      │
                      ├─ PHASE_SYSTEM_SERVICES_READY (500)
                      │     ├─ AudioService
                      │     └─ CarServiceHelperService
                      │
                      ├─ PHASE_DEVICE_SPECIFIC_SERVICES_READY (520)
                      │     └─ IVI-specific services
                      │
                      └─ PHASE_BOOT_COMPLETED (1000)
                            └─ All services operational
```

**Custom System Service skeleton**
```java
// frameworks/base/services/core/java/com/android/server/
// Example: VehicleMotionService

public class VehicleMotionService extends SystemService {
    private static final String TAG = "VehicleMotionService";
    
    public VehicleMotionService(Context context) {
        super(context);
    }
    
    @Override
    public void onStart() {
        // Register the Binder service
        publishBinderService(Context.VEHICLE_MOTION_SERVICE,
                             new VehicleMotionServiceImpl());
        // Don't do heavy work here — just register
    }
    
    @Override
    public void onBootPhase(int phase) {
        if (phase == PHASE_SYSTEM_SERVICES_READY) {
            // Safe to call other system services now
            mCarPropertyManager = (CarPropertyManager)
                getContext().getSystemService(Car.CAR_PROPERTY_SERVICE);
        }
        if (phase == PHASE_BOOT_COMPLETED) {
            // Start background monitoring
            startVehicleDataPolling();
        }
    }
    
    private class VehicleMotionServiceImpl extends IVehicleMotion.Stub {
        @Override
        public void setDriveMode(int mode) throws RemoteException {
            enforceCallingPermission("android.car.permission.CONTROL_DRIVE_MODE",
                                     "setDriveMode");
            // Dispatch to HAL
            mVehicleHal.set(VehicleProperty.DRIVE_MODE, mode);
        }
    }
}
```

---

## 2. AIDL vs HIDL — Migration Guide

```
Timeline:
  Android 11: HIDL (hardware/interfaces/ — .hal files)
  Android 12: Both supported (transition period)
  Android 13: AIDL preferred (hardware/interfaces/ — .aidl files)
  Android 14+: HIDL deprecated, AIDL mandatory for new HALs
```

### 2.1 HIDL Interface (Android 11 — legacy)

```
// hardware/interfaces/audio/6.0/IDevice.hal
interface IDevice {
    openOutputStream(DeviceAddress address, AudioConfig config,
                     AudioOutputFlags flags)
        generates (Result retval, IStreamOut outStream, AudioConfig suggestedConfig);
    
    openInputStream(DeviceAddress address, AudioConfig config,
                    AudioInputFlags flags, AudioSource source)
        generates (Result retval, IStreamIn inStream, AudioConfig suggestedConfig);
};
```

**HIDL service registration**
```cpp
// In audio HAL main():
android::hardware::audio::V6_0::implementation::DevicesFactory* factory =
    new DevicesFactory();
factory->registerAsService();  // registers as "default"

// manifest.xml (HIDL):
// <hal format="hidl">
//   <name>android.hardware.audio</name>
//   <version>6.0</version>
//   <interface><name>IDevicesFactory</name><instance>default</instance></interface>
// </hal>
```

### 2.2 AIDL Interface (Android 13+)

```
// hardware/interfaces/audio/aidl/android/hardware/audio/core/IModule.aidl
interface IModule {
    OpenOutputStreamReturn openOutputStream(in OpenOutputStreamArguments args);
    OpenInputStreamReturn openInputStream(in OpenInputStreamArguments args);
    void setAudioPatch(in AudioPatch requested, out AudioPatch suggested);
    AudioPort[] getAudioPorts();
}
```

**AIDL HAL service registration**
```cpp
// In HAL main() — modern pattern:
int main() {
    ABinderProcess_setThreadPoolMaxThreadCount(16);
    ABinderProcess_startThreadPool();
    
    auto module = ndk::SharedRefBase::make<ModuleImpl>();
    const std::string name = std::string(IModule::descriptor) + "/default";
    
    binder_status_t status = AServiceManager_addService(
        module->asBinder().get(), name.c_str());
    
    if (status != STATUS_OK) {
        ALOGE("Failed to register AudioHAL: %d", status);
        return EXIT_FAILURE;
    }
    
    ABinderProcess_joinThreadPool();
    return EXIT_FAILURE;  // should never reach
}
```

### 2.3 HIDL → AIDL Migration Checklist

```
[ ] 1. Create new .aidl files mirroring .hal semantics
[ ] 2. Update hardware/interfaces/<name>/aidl/
[ ] 3. Create AIDL impl in hardware/<vendor>/<name>/aidl/
[ ] 4. Update manifest.xml: format="hidl" → format="aidl"
[ ] 5. Update compatibility_matrix.xml
[ ] 6. Update Android.bp: add aidl_interface target
[ ] 7. Update rc file: start vendor.<name>-default.aidl
[ ] 8. Remove HIDL impl + manifest entry
[ ] 9. Run VTS tests: atest VtsHalAudioTargetTest
```

---

## 3. HAL Architecture Patterns

### 3.1 Passthrough vs Binderized

```
Passthrough HAL (same-process, legacy HIDL only):
  Framework process → dlopen(HAL .so) → direct call
  Pro: zero IPC overhead
  Con: crash in HAL crashes framework process
  Use: not recommended for new code

Binderized HAL (separate process, standard):
  Framework process ──Binder──► HAL process ──syscall──► kernel driver
  Pro: isolation (HAL crash doesn't kill system_server)
  Con: ~100µs IPC overhead per call
  Use: all AIDL HALs, recommended
```

### 3.2 Full HAL Architecture — Audio on i.MX95

```
┌─────────────────────────────────────────────────────────────┐
│                   system_server                             │
│  AudioPolicyService ──► AudioPolicyManager                  │
│         │                      │                           │
│  AudioFlinger ──────────────────────────────────           │
│         │ (Binder AIDL)                                    │
└─────────┼───────────────────────────────────────────────────┘
          │
          │ IModule/default (AIDL Binder)
          ▼
┌─────────────────────────────────────────────────────────────┐
│         vendor.audio-hal (HAL process)                     │
│  ModuleImpl ──► StreamOutImpl ──► TinyAlsaWriter            │
│                                         │                  │
│                                    tinyalsa pcm_open()     │
└─────────────────────────────────────────────────────────────┘
          │ (ioctl)
          ▼
┌─────────────────────────────────────────────────────────────┐
│         Linux Kernel                                        │
│  sound/soc/fsl/fsl_sai.c  ──► DMA ──► I2S bus             │
│  sound/soc/codecs/tas5828.c                                │
└─────────────────────────────────────────────────────────────┘
          │ (I2S + I2C)
          ▼
     TAS5828M Amplifier → Speakers
```

### 3.3 HAL → Driver Data Path

```cpp
// Trace: AudioFlinger → tinyalsa → kernel

// 1. AudioFlinger::PlaybackThread::threadLoop_write()
ssize_t framesWritten = mOutput->stream->write(
    (char *)mMixBuffer + offset, mFrameCount * mFrameSize);

// 2. AIDL HAL StreamOut::write()
ndk::ScopedAStatus StreamOutImpl::write(
    const std::vector<uint8_t>& data, int64_t* framesWritten) {
    
    int ret = pcm_write(mPcm, data.data(), data.size());
    *framesWritten = (ret == 0) ? (data.size() / mFrameSize) : 0;
    return ndk::ScopedAStatus::ok();
}

// 3. tinyalsa pcm_write() → ioctl(SNDRV_PCM_IOCTL_WRITEI_FRAMES)
// 4. ALSA kernel: fsl_sai_trigger(SNDRV_PCM_TRIGGER_START)
// 5. DMA transfer: SAI FIFO → I2S output
```

---

## 4. Service/HAL Debug

```bash
# List all HAL services:
adb shell dumpsys servicediscovery

# Check AIDL HAL registered:
adb shell service check android.hardware.audio.core.IModule/default

# HAL process status:
adb shell ps -A | grep "vendor.audio"

# Dump HAL state:
adb shell dumpsys media.audio_flinger

# AudioPolicyService routing state:
adb shell dumpsys media.audio_policy

# Check VINTF compatibility:
adb shell vintf --check

# Verify HAL version in manifest:
adb shell cat /vendor/etc/vintf/manifest.xml | grep -A5 "audio"

# Force HAL restart (for testing):
adb shell stop vendor.audio-hal
adb shell start vendor.audio-hal
adb shell logcat | grep -i "AudioHAL\|IModule"
```

---

## 5. AIDL Versioning — Automotive Critical

```
// hardware/interfaces/audio/aidl/Android.bp
aidl_interface {
    name: "android.hardware.audio.core",
    vendor_available: true,
    srcs: ["android/hardware/audio/core/*.aidl"],
    stability: "vintf",
    versions_with_info: [
        { version: "1", imports: [...] },
        { version: "2", imports: [...] },
    ],
    frozen: true,  // version 1 is frozen — can't change
}

// Version compatibility rule:
// Framework can call HAL version N or newer
// HAL must implement at minimum the version declared in manifest
// OTA update: framework upgrades → HAL must still be compatible

// Check version at runtime:
adb shell dumpsys servicediscovery | grep "android.hardware.audio.core"
# Output: version: 3  ← actual HAL version
```
