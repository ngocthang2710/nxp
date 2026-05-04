# 07 — Android Boot (init → Zygote → System Server → App)

> Internal BSP Doc | NXP i.MX95 EVK Platform — Android 15 AOSP

---

## 1. Tổng quan Flow

```
Kernel exec /init (PID 1)
        │
        ▼
First Stage Init   (system/core/init/first_stage_init.cpp)
        │ mount /dev, /proc, /sys
        │ mount early filesystems
        ▼
Second Stage Init  (system/core/init/init.cpp)
        │ parse init.rc
        │ start services
        ▼
┌───────────────────────┐
│  servicemanager (PID) │ ← Binder registry
│  hwservicemanager     │ ← HIDL services (Android 11/12)
│  vndservicemanager    │ ← Vendor services
└───────────────────────┘
        │
        ▼
Zygote process
        │ preload Java classes, resources
        ▼
system_server
        │ start Android services
        ▼
Launcher (Home app)
```

---

## 2. First Stage Init

File: `system/core/init/first_stage_init.cpp`

```cpp
int FirstStageMain(int argc, char** argv)
{
    /* 1. Mount /dev (devtmpfs) */
    mount("devtmpfs", "/dev", "devtmpfs", ...);
    mkdir("/dev/pts", 0755);

    /* 2. Mount /proc, /sys */
    mount("proc", "/proc", "proc", ...);
    mount("sysfs", "/sys", "sysfs", ...);

    /* 3. Setup kernel logging (/dev/kmsg) */
    OpenConsole();

    /* 4. Đọc kernel cmdline */
    /* android.recovery, androidboot.force_normal_boot, etc. */

    /* 5. Mount /system, /vendor từ block devices */
    /* Dùng fstab từ ramdisk: /first_stage_ramdisk/fstab.imx95_evk */
    DoFirstStageMount(!!ForceNormalBoot(cmdline, bootconfig));

    /* 6. Switch root: pivot_root sang /system */

    /* 7. Exec second stage init */
    execv("/system/bin/init", argv);
}
```

### 2.1 fstab — Mount table

File: `device/nxp/imx95_evk/fstab.imx95_evk`

```
# Android fstab format:
# <src>           <mnt_point> <type>  <mnt_flags>         <fs_mgr_flags>
/dev/block/by-name/system  /system  ext4  ro,barrier=1  wait,avb=vbmeta,logical
/dev/block/by-name/vendor  /vendor  ext4  ro,barrier=1  wait,avb=vbmeta_vendor
/dev/block/by-name/userdata /data   f2fs  noatime       wait,fileencryption=aes-256-xts
/dev/block/by-name/cache   /cache   ext4  noatime       wait
```

---

## 3. Second Stage Init — init.cpp

File: `system/core/init/init.cpp`

```cpp
int SecondStageMain(int argc, char** argv)
{
    /* 1. Init property system */
    PropertyInit();           /* /dev/__properties__ */
    StartPropertyService();   /* Unix socket: /dev/socket/property_service */

    /* 2. SELinux setup */
    SelinuxSetupKernelLogging();
    SelinuxInitialize();

    /* 3. Parse init.rc files */
    ActionManager& am = ActionManager::GetInstance();
    ServiceList& sm = ServiceList::GetInstance();

    LoadBootScripts(am, sm);
    /* Loads:
       /init.rc
       /vendor/etc/init/
       /system/etc/init/
       /odm/etc/init/
    */

    /* 4. Run action triggers */
    am.QueueEventTrigger("early-init");
    am.QueueEventTrigger("init");
    am.QueueEventTrigger("late-init");
    /* late-init trigger → boot */

    /* 5. Main event loop */
    while (true) {
        auto epoll_timeout = std::optional<std::chrono::milliseconds>{};
        am.ExecuteOneCommand();
        Reap children...
        epoll.Wait(epoll_timeout);
    }
}
```

---

## 4. init.rc — Service Definitions

### 4.1 Zygote

File: `system/core/rootdir/init.zygote64.rc`

```
service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote \
               --start-system-server
    class main
    priority -20
    user root
    group root readproc reserved_disk
    socket zygote stream 660 root system
    socket usap_pool_primary stream 660 root system
    onrestart write /sys/power/state on  # resume từ suspend khi restart
    onrestart restart audioserver
    onrestart restart cameraserver
```

### 4.2 Audio Server (liên quan đến Audio PIC)

File: `frameworks/av/media/audioserver/audioserver.rc`

```
service audioserver /system/bin/audioserver
    class core
    user audioserver
    group audio camera input
    ioprio rt 4
    task_profiles ProcessCapacityHigh HighPerformance
    onrestart restart zygote
    onrestart restart mediadrm
```

**Thứ tự start:**
```
init → early-init → init trigger → late-init → boot trigger
  core class services start (audioserver, mediaserver, ...)
  main class services start (zygote, ...)
```

### 4.3 HAL Services (AIDL)

File: `vendor/nxp/imx/hal/audio/audiocontrol.rc` (example)

```
service android.hardware.audio.control-service /vendor/bin/hw/...
    class hal
    user audioserver
    group audio
    interface android.hardware.audio.core.IModule/default
    interface android.hardware.automotive.audiocontrol.IAudioControl/default
```

---

## 5. Zygote Process

File: `frameworks/base/core/java/com/android/internal/os/ZygoteInit.java`

```java
public static void main(String[] argv) {
    // 1. Kết nối với Zygote server socket
    ZygoteServer zygoteServer = new ZygoteServer(...);

    // 2. Preload — tốn nhiều thời gian
    preload(bootTimingsTraceLog);
    /*
       preloadClasses()      ← /system/etc/preloaded-classes (~6000 classes)
       preloadResources()    ← framework-res.apk
       preloadOpenGL()
       preloadSharedLibraries()
       preloadTextResources()
    */

    // 3. GC sau preload
    gcAndFinalize();

    // 4. Fork system_server
    Runnable r = forkSystemServer(...);
    if (r != null) {
        r.run();  // Chạy trong child process (system_server)
        return;
    }

    // 5. Zygote main loop — chờ fork requests
    caller = zygoteServer.runSelectLoop(abiList);
    caller.run();
}
```

---

## 6. system_server

File: `frameworks/base/services/java/com/android/server/SystemServer.java`

```java
private void run() {
    // 1. Init Looper
    Looper.prepareMainLooper();

    // 2. Load native libraries
    System.loadLibrary("android_servers");

    // 3. Start Bootstrap Services
    startBootstrapServices(t);
    /*
        ActivityManagerService (AMS)
        PowerManagerService
        PackageManagerService (PMS)
        UserManagerService
        DisplayManagerService
    */

    // 4. Start Core Services
    startCoreServices(t);
    /*
        BatteryService
        UsageStatsService
        BlobStoreManagerService
    */

    // 5. Start Other Services
    startOtherServices(t);
    /*
        WindowManagerService
        InputManagerService
        NetworkManagementService
        AudioService          ← quan trọng cho Audio PIC
        CarService            ← Android Automotive
        NotificationManagerService
        (và hàng trăm services khác)
    */

    // 6. Main Looper
    Looper.loop();
}
```

### 6.1 AudioService init

```java
/* frameworks/base/services/core/java/com/android/server/audio/ */
class AudioService extends IAudioService.Stub {
    AudioService(Context context) {
        // 1. Connect với AudioFlinger (native)
        AudioSystem.setErrorCallback(mAudioSystemCallback);

        // 2. Init AudioPolicyService
        AudioSystem.setAudioPolicyServiceCallback(cb);

        // 3. Load audio devices, volumes
        onAudioServerDied(); // trigger đầu tiên để load state

        // 4. Register CarAudioService callback nếu Automotive
    }
}
```

---

## 7. CarService (Android Automotive)

File: `packages/services/Car/service/src/com/android/car/CarService.java`

```java
public class CarService extends Service {
    @Override
    public void onCreate() {
        // 1. Tạo ICarImpl
        mICarImpl = new ICarImpl(this, mVehicle, ...);
        /*   mVehicle = VHAL connection (Vehicle HAL)
             Android Automotive: VHAL cung cấp vehicle data
        */

        // 2. Init Car subsystems
        mICarImpl.init();
        /*
           CarAudioService
           CarPropertyService
           CarPowerManagementService
           CarSensorService
           ...
        */
    }
}
```

### 7.1 CarAudioService init sequence

```java
/* packages/services/Car/service/src/com/android/car/audio/CarAudioService.java */
@Override
public void init() {
    // 1. Đọc car_audio_configuration.xml
    CarAudioZonesHelper helper = new CarAudioZonesHelper(context, ...);
    mCarAudioZones = helper.loadAudioZones();

    // 2. Connect với AudioService
    mAudioManager = context.getSystemService(AudioManager.class);

    // 3. Setup AudioControl HAL connection
    mAudioControlWrapper = AudioControlWrapperAidl.newInstance(
        IAudioControl.getService()  // → vendor HAL
    );

    // 4. Enable audio patch nếu cấu hình:
    // ro.android.car.audio.enableaudiopatch=true
    if (SystemProperties.getBoolean(
            "ro.android.car.audio.enableaudiopatch", false)) {
        setupAudioPatches();
    }
}
```

---

## 8. App Launch — Từ Zygote Fork

```
Launcher click app icon
        │
        ▼
ActivityManagerService.startActivity()
        │
        ▼ (nếu process chưa tồn tại)
Zygote.forkAndSpecialize()
        │ fork() system call
        ├── [child process]: RuntimeInit.applicationInit()
        │       → loadClass(activityClass)
        │       → Activity.onCreate()
        └── [zygote]: tiếp tục lắng nghe
```

### 8.1 Thời gian thực tế (i.MX95 EVK)

```
[    0.000] Kernel start
[    2.500] init first stage complete
[    3.000] init second stage, services starting
[    4.000] Zygote start
[    6.000] system_server start
[    8.000] AudioService ready
[   10.000] CarService ready
[   12.000] Launcher visible (BOOT_COMPLETE)
[   12.500] First app launch available
```

---

## 9. init.rc Trigger Sequence (quan trọng để debug boot)

```
Trigger: early-init
  → Mount /proc, /dev
  → uevntd start (kernel hotplug)

Trigger: init
  → SELinux load policy
  → Mount /system, /vendor (nếu chưa)

Trigger: late-init
  → post-fs-data
  → Load system properties

Trigger: boot
  → class_start core
  → class_start main
  → class_start late_start (sau boot complete)
```

---

## 10. Debug Android Boot

### 10.1 Xem boot progress

```bash
# Logcat từ sớm:
adb logcat -b all | grep -E "Zygote|SystemServer|AudioService|CarService"

# init logs:
adb logcat -b all -s "init"

# Boot timing:
adb shell cat /proc/bootconfig
adb shell getprop ro.boot.*
```

### 10.2 Service không start

```bash
# Check service status:
adb shell getprop init.svc.zygote     # running/stopped/crashed
adb shell getprop init.svc.audioserver

# Nếu audioserver crashed:
adb logcat -s "audioserver" -b crash
adb shell ls /data/tombstones/    # crash dump
```

### 10.3 Boot loop debug

```bash
# Xem last_kmsg nếu có:
adb shell cat /sys/fs/pstore/console-ramoops-0 | tail -100

# Hoặc:
adb shell dmesg | tail -200

# Android boot reason:
adb shell getprop ro.boot.bootreason
# "recovery", "watchdog", "kernel_panic", etc.
```
