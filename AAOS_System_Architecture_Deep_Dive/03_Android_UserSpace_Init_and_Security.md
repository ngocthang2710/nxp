# 03 — Android UserSpace Init & Security

> **Scope:** First stage init → dm-verity → SEPolicy → `init.rc` parsing → core daemons.  
> Source base: AOSP `system/core/init/`, `external/avb/`, `system/extras/verity/`.

---

## 1. First Stage Init

### Entry Point

```cpp
// system/core/init/main.cpp
int main(int argc, char** argv) {
    // argv[0] détermine mode:
    // "ueventd"    → ueventd_main()
    // "subcontext"  → SubcontextMain()
    // default       → first stage or second stage

    if (REBOOT_BOOTLOADER_ON_PANIC) InstallRebootSignalHandlers();
    
    // Detect first stage vs second stage:
    // First stage: /proc/1/cmdline không chứa "--second-stage"
    //              hoặc getenv("INIT_SECOND_STAGE") == nullptr
    
    if (!IsFirstStageMount()) {
        // Second stage
        SecondStageMain(argc, argv);
    } else {
        // First stage
        FirstStageMain(argc, argv);
    }
}
```

### `FirstStageMain()` — Chi Tiết

```cpp
// system/core/init/first_stage_init.cpp
int FirstStageMain(int argc, char** argv) {
    // 1. Mount /proc, /sys, /dev (tmpfs)
    CHECKCALL(mount("proc", "/proc", "proc", ...));
    CHECKCALL(mount("sysfs", "/sys", "sysfs", ...));
    CHECKCALL(mount("tmpfs", "/dev", "tmpfs", "mode=0755", ...));
    
    // 2. /dev/kmsg for early logging
    CHECKCALL(mknod("/dev/kmsg", S_IFCHR | 0600, makedev(1, 11)));
    
    // 3. Mount vendor_boot ramdisk (GKI model):
    //    → MountOrDie("/dev/block/by-name/vendor_boot", "/vendor_ramdisk")
    //    Actually done via SetupFuseFs or first_stage_mount:
    auto fsm = FirstStageMount::Create();
    fsm->DoFirstStageMount();
    // ↑ system/core/init/first_stage_mount.cpp
    //   → MountPartitions() → mounts /system, /vendor, /odm from fstab
    
    // 4. Load vendor kernel modules
    LoadKernelModules();
    // system/core/init/first_stage_init.cpp → LoadKernelModules()
    //   → ModprobeAll("/lib/modules")
    
    // 5. Re-exec /init as second stage
    execv("/system/bin/init", argv_for_second_stage);
}
```

---

## 2. dm-verity Setup

### Luồng Kích Hoạt

```
AVB 2.0 (U-Boot) verify → set androidboot.verifiedbootstate=green
                         → pass hashtree descriptor info in cmdline
    ↓
First Stage Init:
    DoFirstStageMount()
        └─► SetUpDmVerity()    [system/core/fs_mgr/fs_mgr_dm_verity.cpp]
                └─► DeviceMapper::CreateDevice("system-verity", ...)
                        └─► ioctl DM_TABLE_LOAD
                                target: verity
                                params: "<version> <dev> <hash_dev> <data_block_size>
                                         <hash_block_size> <num_data_blocks> <hash_start_block>
                                         <hash_algorithm> <root_hash> <salt>"
    ↓
Mount /system via dm-verity device: /dev/dm-0
```

**`SetUpDmVerity()` source:**
```cpp
// system/core/fs_mgr/fs_mgr_dm_verity.cpp
bool SetUpVerity(const FstabEntry& entry, bool* verity_enabled) {
    // 1. open AVB footer từ partition
    AvbSlotVerifyData* avb_data = ...;
    
    // 2. Extract hashtree descriptor
    // external/avb/libavb/avb_hashtree_descriptor.c
    AvbHashtreeDescriptor hashtree_desc;
    avb_hashtree_descriptor_validate_and_byteswap(...);
    
    // 3. Build dm-verity table string
    // format: "1 <data_dev> <hash_dev> <block_size> <block_size>
    //          <data_blocks> <hash_start> sha256 <root_hash> <salt>
    //          2 restart_on_corruption ignore_zero_blocks"
    
    // 4. Create DM device via libdm
    DeviceMapper& dm = DeviceMapper::Instance();
    dm.CreateDevice(dm_name, DmTable);
    
    // 5. Return path: /dev/block/dm-X
}
```

**Kernel DM-verity driver:**
```c
// drivers/md/dm-verity-target.c
static struct target_type verity_target = {
    .name    = "verity",
    .version = {1, 9, 0},
    .module  = THIS_MODULE,
    .ctr     = verity_ctr,     // parse table params
    .dtr     = verity_dtr,
    .map     = verity_map,     // per-bio verify on read
};

// verity_map() → verity_verify_io() → verity_hash_for_block()
//   → crypto API: shash_ahash_digest() với SHA-256
//   → compare với stored hash trong hash tree
```

---

## 3. Mounting System Partitions

### `fstab` và `DoFirstStageMount()`

```cpp
// system/core/init/first_stage_mount.cpp

bool FirstStageMount::DoFirstStageMount() {
    // 1. Parse fstab (từ /first_stage_ramdisk/system/etc/fstab.$(ro.hardware))
    //    hoặc từ DT: /firmware/android/fstab
    fstab_ = ReadFstabFromDt();
    
    // 2. Với mỗi entry cần early mount:
    for (auto& entry : fstab_) {
        if (entry.fs_mgr_flags.first_stage_mount) {
            MountPartition(entry);
        }
    }
    
    // 3. Mount order: /system → /vendor → /odm → /product
    // Trước khi mount, nếu entry có "avb" flag:
    //   → SetUpAvb() → verify AVB footer → setup dm-verity
    //   → sau đó mount dm device thay vì raw partition
}
```

**fstab entry example cho AAOS:**
```
# /vendor/etc/fstab.imx95   (hoặc fstab.r8a77951)
/dev/block/by-name/system    /system    ext4    ro,barrier=1    wait,avb=vbmeta,first_stage_mount,logical
/dev/block/by-name/vendor    /vendor    ext4    ro,barrier=1    wait,avb=vbmeta_system,first_stage_mount,logical
/dev/block/by-name/odm       /odm       ext4    ro,barrier=1    wait,avb=vbmeta_system,first_stage_mount,logical
/dev/block/by-name/userdata  /data      f2fs    noatime         wait,check,formattable,quota,reservedsize=128m
```

---

## 4. SELinux Policy Setup

### Transition: permissive → enforcing

```cpp
// system/core/init/selinux.cpp

void SelinuxSetupKernelLogging();

EnforcingStatus StatusFromCmdline() {
    // Kiểm tra kernel cmdline:
    // androidboot.selinux=enforcing → SELINUX_ENFORCING
    // androidboot.selinux=permissive → SELINUX_PERMISSIVE
    // default (không có) → SELINUX_ENFORCING
}

void LoadSelinuxPolicy(std::string& policy) {
    // GKI model: policy nằm trong /system/etc/selinux/ (platform)
    //            và /vendor/etc/selinux/ (vendor)
    // Combine: ReadFileToString + WriteStringToFd → /sys/fs/selinux/load
    
    // 1. Load platform policy: /system/etc/selinux/plat_sepolicy.cil
    // 2. Load vendor policy: /vendor/etc/selinux/vendor_sepolicy.cil
    // 3. Compile & load combined policy vào kernel via:
    security_load_policy(policy_data, policy_size);
    // syscall: write "/sys/fs/selinux/load"
}

void SelinuxInitialize() {
    LoadSelinuxPolicy(policy);
    
    // Set enforcing mode:
    if (IsSELinuxEnabled()) {
        security_setenforce(StatusFromCmdline() == SELINUX_ENFORCING ? 1 : 0);
        // write "1" to /sys/fs/selinux/enforce
    }
}
```

**SEPolicy source locations:**
```
system/sepolicy/
├── public/          ← stable, exported API (platform ↔ vendor boundary)
│   ├── domain.te    ← base domain rules
│   ├── file.te      ← file type enforcement
│   └── service.te   ← service contexts
├── private/         ← internal platform policies
├── vendor/          ← template for vendor policy
└── prebuilts/       ← precompiled CIL

# Vendor-specific:
device/$(OEM)/$(DEVICE)/sepolicy/
├── vendor/
│   ├── file_contexts    ← label assignments
│   ├── property_contexts
│   └── *.te             ← vendor domain rules

# R-Car example:
device/renesas/rcar/sepolicy/vendor/
# i.MX95 example:
device/nxp/imx95_evk/sepolicy/vendor/
```

### SELinux Context Restoration Post-Mount

```cpp
// system/core/init/selinux.cpp
void RestoreconRecursive(const std::string& path) {
    // Sau khi mount /system, /vendor:
    // Re-label files theo file_contexts
    selinux_android_restorecon(path.c_str(), SELINUX_ANDROID_RESTORECON_RECURSE);
    // External library: libselinux → selabel_lookup() → apply xattr security.selinux
}
```

---

## 5. Second Stage Init: `init.rc` Parsing

### Second Stage Init Entry

```cpp
// system/core/init/init.cpp
int SecondStageMain(int argc, char** argv) {
    // 1. PropertyInit() — setup property service (Unix socket)
    PropertyInit();
    // system/core/init/property_service.cpp
    
    // 2. Load default props:
    //    /system/build.prop, /vendor/build.prop, /odm/build.prop
    //    /product/build.prop, /system_ext/build.prop
    
    // 3. Parse all .rc files:
    ActionManager& am = ActionManager::GetInstance();
    ServiceList& sm = ServiceList::GetInstance();
    
    Parser parser;
    parser.AddSectionParser("service", std::make_unique<ServiceParser>(&sm, ...));
    parser.AddSectionParser("on",      std::make_unique<ActionParser>(&am, ...));
    parser.AddSectionParser("import",  std::make_unique<ImportParser>(&parser));
    
    // RC files parsed in order:
    // /system/etc/init/hw/init.rc         ← main init.rc
    // /system/etc/init/*.rc               ← system services
    // /vendor/etc/init/*.rc               ← vendor services
    // /odm/etc/init/*.rc
    // /product/etc/init/*.rc
    
    // 4. Run "on early-init", "on init", "on late-init" actions
    am.QueueBuiltinAction(SetupCgroupsAction, "SetupCgroups");
    am.QueueEventTrigger("early-init");
    // ...
    
    // 5. Main loop
    while (true) {
        auto pending_functions = epoll.Wait(epoll_timeout);
        for (auto& f : *pending_functions) (*f)();
        am.ExecuteNextCommand();  // execute queued actions
    }
}
```

### `init.rc` Execution Model

```
# system/core/rootdir/init.rc (điểm entry chính)

on early-init
    # Basic setup: rlimits, loglevel, mount points
    setrlimit RLIMIT_NOFILE 1024 4096
    
on init
    # Create symlinks, setup /dev/socket/, /mnt
    symlink /proc/self/fd/0 /dev/stdin
    
on late-init
    # Trigger subsystem init
    trigger early-fs
    trigger fs              ← mount all fstab entries (second stage)
    trigger post-fs
    trigger late-fs
    trigger post-fs-data    ← /data mounted
    trigger load_persist_props_action
    trigger early-boot
    trigger boot

on boot
    # Start core services
    start logd
    start servicemanager
    start hwservicemanager
    start vndservicemanager
```

---

## 6. Core Native Daemons

### `ueventd`

```cpp
// system/core/init/ueventd.cpp
int ueventd_main(int argc, char** argv) {
    // 1. Parse ueventd.rc (device permissions/ownership)
    ParseConfig({"/system/etc/ueventd.rc",
                 "/vendor/etc/ueventd.rc"});
    
    // 2. Cold boot: replay existing uevent từ /sys
    UeventListener uevent_listener;
    uevent_listener.RegenerateUevents([](const Uevent& uevent) {
        HandleDeviceEvent(uevent);
        return ListenerAction::kContinue;
    });
    
    // 3. Hot-plug loop: epoll trên netlink socket
    // kernel → ueventd qua: socket(AF_NETLINK, SOCK_DGRAM, NETLINK_KOBJECT_UEVENT)
    uevent_listener.Poll([](const Uevent& uevent) {
        HandleDeviceEvent(uevent);
        return ListenerAction::kContinue;
    });
}
```

### `servicemanager`

```cpp
// frameworks/native/cmds/servicemanager/main.cpp
// servicemanager là "phonebook" của Binder:
// Mọi service đăng ký tên → handle mapping

int main(int argc, char** argv) {
    // Context sử dụng /dev/binder (hoặc /dev/vndbinder cho vendor)
    auto sm = ServiceManager::New(std::make_unique<Access>());
    
    // Open binder driver:
    sp<ProcessState> ps = ProcessState::initWithDriver("/dev/binder");
    ps->setThreadPoolMaxThreadCount(0);
    ps->startThreadPool();
    
    // Register self as context manager:
    // ioctl(binder_fd, BINDER_SET_CONTEXT_MGR_EXT, ...)
    // → binder_become_context_manager() trong kernel
    
    IPCThreadState::self()->joinThreadPool();
}
```

### `vold` (Volume Daemon)

```cpp
// system/vold/main.cpp
int main(int argc, char** argv) {
    // 1. VolumeManager: manages disk partitions, mount/unmount
    VolumeManager *vm = VolumeManager::Instance();
    vm->start();
    
    // 2. NetlinkManager: listen for block device uevent
    NetlinkManager *nm = NetlinkManager::Instance();
    nm->start();
    
    // 3. CommandListener: Unix socket /dev/socket/vold
    //    receives commands from MountService (Java framework)
    
    // 4. Crypto init (FBE/FDE):
    // cryptfs_check_passwd() hoặc
    // e4crypt_init_user0()  ← File-Based Encryption
    // system/vold/FBEKeyUtils.cpp → InitRecoveryKey()
}
```

---

## 7. Property Service Deep Dive

```cpp
// system/core/init/property_service.cpp

void StartPropertyService(int* epoll_socket) {
    // Create Unix socket: /dev/socket/property_service
    // Permissions: 0666 (world writable for set)
    
    // SELinux controls actual access:
    // property_contexts: maps property name → SELinux label
    // domain.te: allows/denies writes to specific property labels
}

// Client calls: __system_property_set() → libc → socket to property_service
// property_service validates SELinux context của caller trước khi set

// prop files (memory-mapped):
// /dev/__properties__/  ← runtime props (tmpfs)
// /system/etc/prop.default
// Build props loaded từ:
//   /system/build.prop          ← ro.* readonly props
//   /vendor/build.prop
//   /odm/build.prop

// Relevant prop cho audio (từ context migration của bạn):
// ro.android.car.audio.enableaudiopatch=true  ← vendor/build.prop
// → set trong device/nxp/imx95_evk/device.mk:
//   PRODUCT_PROPERTY_OVERRIDES += ro.android.car.audio.enableaudiopatch=true
```

---

## 8. Source Code Quick Reference

```
system/core/init/
├── main.cpp                ← entry point, stage detection
├── first_stage_init.cpp    ← FirstStageMain()
├── first_stage_mount.cpp   ← DoFirstStageMount()
├── init.cpp                ← SecondStageMain(), main loop
├── selinux.cpp             ← LoadSelinuxPolicy(), RestoreconRecursive()
├── property_service.cpp    ← StartPropertyService()
└── ueventd.cpp             ← ueventd_main()

system/core/fs_mgr/
├── fs_mgr_dm_verity.cpp    ← SetUpVerity()
└── libdm/dm.cpp            ← DeviceMapper::CreateDevice()

external/avb/libavb/
├── avb_slot_verify.c
└── avb_hashtree_descriptor.c

system/sepolicy/
├── public/                 ← stable policy API
└── private/                ← internal rules

frameworks/native/cmds/servicemanager/main.cpp
system/vold/main.cpp
```
