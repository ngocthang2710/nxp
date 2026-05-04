# 06 — App Launch & Binder IPC

> **Scope:** AMS → Zygote fork → `ActivityThread.main()` → Car Launcher attach.  
> Source: `frameworks/base/`, kernel `drivers/android/binder.c`.

---

## 1. Binder Architecture Overview

```
Userspace Process A                    Userspace Process B
  ┌─────────────┐                        ┌─────────────┐
  │ Binder Proxy│──┐                  ┌──│ Binder Stub │
  │ (client)    │  │                  │  │ (server)    │
  └─────────────┘  │                  │  └─────────────┘
                   │    /dev/binder   │
                   └──► ────────────► ┘
                            ▲
                   ┌────────┴────────┐
                   │  Binder Driver  │  drivers/android/binder.c
                   │  (kernel space) │
                   └─────────────────┘

Truyền data: copy_from_user → binder_buffer (mmaped) → copy_to_user
ONE copy (thay vì 2 như pipe/socket) — đây là lý do Binder nhanh hơn
```

### Binder Driver Data Structures

```c
// drivers/android/binder.c

struct binder_proc {
    struct hlist_node proc_node;
    struct rb_root threads;         // rb-tree of binder_thread
    struct rb_root nodes;           // rb-tree of binder_node (local objects)
    struct rb_root refs_by_desc;    // rb-tree of binder_ref (remote objects)
    struct list_head todo;          // pending transactions
    int pid;
    struct task_struct *tsk;
    // ...
};

struct binder_transaction {
    int debug_id;
    struct binder_work work;
    struct binder_thread *from;     // sending thread
    struct binder_transaction *from_parent;
    struct binder_proc *to_proc;    // destination process
    struct binder_thread *to_thread;
    binder_uintptr_t code;          // transaction code
    unsigned int flags;             // TF_ONE_WAY, TF_ACCEPT_FDS etc.
    struct binder_buffer *buffer;   // payload in shared memory
    // ...
};
```

### Binder mmap — Zero-Copy Mechanism

```c
// drivers/android/binder.c
static int binder_mmap(struct file *filp, struct vm_area_struct *vma)
{
    struct binder_proc *proc = filp->private_data;
    
    // 1. Allocate physical pages (up to 1MB per process by default)
    // 2. Map SAME pages to both kernel VA and userspace VA
    //    → kernel writes directly to pages userspace can read
    //    → NO copy needed from kernel → userspace
    
    proc->buffer = (void __user *)vma->vm_start;
    // Later: binder_alloc_buf() allocates from this pool
}
```

---

## 2. AMS → Zygote: `startActivity()` Flow

### Client Side (App calls startActivity)

```java
// frameworks/base/core/java/android/app/Activity.java
startActivity(intent)
    └─► Instrumentation.execStartActivity()
            └─► ActivityTaskManager.getService().startActivity()
                // IActivityTaskManager AIDL proxy
                // Binder transaction → system_server process
```

### AMS/ATMS Processing

```java
// frameworks/base/services/core/java/com/android/server/wm/
// ActivityTaskManagerService.java
startActivity(...)
    └─► startActivityAsUser()
            └─► ActivityStartController.obtainStarter()
                    .execute()
                        └─► ActivityStarter.executeRequest()
                                └─► RootWindowContainer.startActivityLocked()
                                        └─► ActivityRecord.startFreezingScreenLocked()
                                        └─► ProcessRecord pr = mService.getProcessRecordLocked(processName, uid)
                                        
// Nếu process chưa tồn tại:
// frameworks/base/services/core/java/com/android/server/am/
// ActivityManagerService.java
mProcessList.startProcessLocked(processName, info, ...)
    └─► ProcessList.startProcess()
            └─► ZygoteProcess.start()
```

### Zygote Fork Request

```java
// frameworks/base/core/java/android/os/ZygoteProcess.java
public final Process.ProcessStartResult start(String processClass, ...) {
    return startViaZygote(processClass, niceName, uid, gid, gids, ...);
}

private Process.ProcessStartResult startViaZygote(String processClass, ...) {
    // Build argument list
    ArrayList<String> argsForZygote = new ArrayList<>();
    argsForZygote.add("--runtime-args");
    argsForZygote.add("--setuid=" + uid);
    argsForZygote.add("--setgid=" + gid);
    argsForZygote.add("--target-sdk-version=" + targetSdkVersion);
    argsForZygote.add(processClass);  // "android.app.ActivityThread"
    
    // Send to Zygote via LocalSocket:
    return zygoteSendArgsAndGetResult(openZygoteSocketIfNeeded(abi), zygoteArgs);
    // → write to /dev/socket/zygote
}
```

### Zygote Fork — Kernel Side

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteConnection.java
Runnable processOneCommand(ZygoteServer zygoteServer) {
    // 1. Read args từ socket
    ZygoteArguments parsedArgs = ZygoteArguments.getInstance(mReader);
    
    // 2. Apply UID/GID/capabilities TRƯỚC fork
    applyUidSecurityPolicy(parsedArgs);
    applyRLimitSecurityPolicy(parsedArgs);
    
    // 3. Fork:
    pid = Zygote.forkAndSpecialize(
        parsedArgs.mUid, parsedArgs.mGid, parsedArgs.mGids,
        parsedArgs.mRuntimeFlags, rlimits,
        parsedArgs.mMountExternal, parsedArgs.mSeInfo,
        parsedArgs.mNiceName, fdsToClose, fdsToIgnore,
        parsedArgs.mStartChildZygote,
        parsedArgs.mInstructionSet, parsedArgs.mAppDataDir, ...);
    
    // 4. In child process:
    if (pid == 0) {
        // specializeAppProcess() → drop capabilities, set selinux context
        handleChildProc(parsedArgs, descriptors, childPipeFd, ...);
        // → RuntimeInit.applicationInit()
        //   → invokeStaticMain("android.app.ActivityThread")
    }
}
```

**Native fork implementation:**
```cpp
// art/runtime/native/com_android_internal_os_Zygote.cpp
static pid_t ForkCommon(JNIEnv* env, bool is_system_server, ...) {
    // Pre-fork setup:
    MountEmulatedStorage(uid, mount_external, fail_fn);
    
    pid_t pid = fork();   // ← actual system call
    
    if (pid == 0) {
        // Child:
        // 1. Detach from Zygote's signal handlers
        // 2. Re-initialize random number seed
        // 3. Reset file descriptor table (close Zygote-only fds)
        // 4. Apply seccomp filter if needed
        // 5. SetCapabilities() — restrict to app capabilities
    }
    
    return pid;
}
```

---

## 3. `ActivityThread.main()` — App Process Init

```java
// frameworks/base/core/java/android/app/ActivityThread.java
public static void main(String[] args) {
    // 1. Initialize Looper for main thread
    Looper.prepareMainLooper();
    
    // 2. Create ActivityThread instance
    ActivityThread thread = new ActivityThread();
    
    // 3. Attach to AMS via Binder:
    thread.attach(false, startSeq);
    // attach() → IActivityManager.attachApplication(mAppThread, startSeq)
    //   mAppThread = ApplicationThread (inner class — IApplicationThread.Stub)
    //   → Binder call to AMS
    //   → AMS records this process is alive
    //   → AMS calls back: mAppThread.bindApplication(...)
    
    // 4. Main Looper
    Looper.loop();
    // → infinitely process Messages từ main thread MessageQueue
}
```

### `attach()` → AMS Callback

```java
// ActivityThread.attach() triggers AMS to callback:
// AMS.attachApplicationLocked() → thread.bindApplication(...)
// → ActivityThread.ApplicationThread.bindApplication() (Binder callback)
//   → sendMessage(H.BIND_APPLICATION, data)
//     → handleBindApplication(data)
//         ├─► Application.onCreate()      ← app's onCreate
//         ├─► Instrumentation.callApplicationOnCreate()
//         └─► AMS.finishAttachApplication()

// Then AMS tells ActivityThread to launch the Activity:
// → mAppThread.scheduleTransaction(transaction)
//   transaction contains: LaunchActivityItem
//     → ActivityThread.handleLaunchActivity()
//       → performLaunchActivity()
//         → Activity.onCreate()
```

---

## 4. Car Launcher — AAOS App Init

### Car Launcher Components

```java
// packages/apps/Car/Launcher/ hoặc
// vendor-specific Car Launcher

// CarLauncher extends CarActivity (not standard Activity):
// packages/services/Car/car-lib/src/android/car/app/CarActivityManager.java

public class CarLauncher extends CarActivity {
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // 1. Connect tới CarService:
        mCar = Car.createCar(this, null, Car.CAR_WAIT_TIMEOUT_DO_NOT_WAIT,
            (car, ready) -> {
                if (ready) {
                    onCarReady(car);
                }
            });
        
        // 2. Get CarAudioManager:
        mCarAudioManager = (CarAudioManager) mCar.getCarManager(Car.AUDIO_SERVICE);
    }
    
    private void onCarReady(Car car) {
        // CarMediaService kết nối để load MediaBrowserService:
        mCarMediaManager = (CarMediaManager) car.getCarManager(Car.CAR_MEDIA_SERVICE);
        
        // Observe audio zone changes:
        mCarAudioManager.registerCarVolumeCallback(mVolumeCallback);
    }
}
```

### Car.createCar() → CarService Binding

```java
// packages/services/Car/car-lib/src/android/car/Car.java
public static Car createCar(Context context, Handler handler,
                              long waitTimeoutMs, CarServiceLifecycleListener listener) {
    // Tạo Car instance và kết nối asynchronously:
    Car car = new Car(context, null /*service*/, null /*serviceManager*/,
                       null /*statusChangeEventHandler*/, handler);
    car.startCarService();
    return car;
}

private void startCarService() {
    // Bind tới CarService:
    Intent intent = new Intent(SERVICE_BOUND_INTENT);
    intent.setPackage(CAR_SERVICE_PACKAGE);
    mContext.bindService(intent, mServiceConnectionListener, Context.BIND_AUTO_CREATE);
}

private final ServiceConnection mServiceConnectionListener = new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        // service = ICarImpl Binder từ CarService process
        synchronized (Car.this) {
            mService = ICar.Stub.asInterface(service);
            mConnectionState = STATE_CONNECTED;
        }
        // Notify listener (Car Launcher's callback)
        if (mStatusChangeEventHandler != null) {
            mStatusChangeEventHandler.onLifecycleChanged(Car.this, true);
        }
    }
};
```

---

## 5. Binder IPC Deep Dive: Transaction Lifecycle

### Full IPC Transaction Flow

```
Client (App Process)                    Server (CarService Process)
────────────────────                    ──────────────────────────
IBinder.transact(code, data, reply)
  └─► IPCThreadState::transact()
        └─► writeTransactionData()
              └─► ioctl(binder_fd,
                    BINDER_WRITE_READ,
                    &bwr)               
              
                [KERNEL: binder_ioctl]
                  binder_thread_write()
                    binder_transaction()    ─────────────►  binder_thread_read()
                      // find target proc                      // unblock server thread
                      // copy data to                         // server's looper woke up
                      // target's buffer                      IPCThreadState::talkWithDriver()
                      // wake up server                         executeCommand(BC_TRANSACTION)
                                                                  BBinder::transact()
                                                                    onTransact(code, data, reply)
                                                                      // CarService handles request
                                                                  
                [KERNEL: reply path]
              ◄───────────────────────────────────────────
  resume from ioctl
  IPCThreadState::waitForResponse()
  → read reply from binder_buffer
```

**Kernel binder_transaction():**
```c
// drivers/android/binder.c
static void binder_transaction(struct binder_proc *proc,
                                struct binder_thread *thread,
                                struct binder_transaction_data *tr,
                                int reply, binder_size_t extra_buffers_size)
{
    // 1. Find target process/thread
    struct binder_proc *target_proc = ...;
    
    // 2. Allocate buffer in target's mmaped region
    t->buffer = binder_alloc_new_buf(&target_proc->alloc,
                                      tr->data_size, tr->offsets_size, ...);
    
    // 3. Copy data from sender to target's mapped pages
    if (copy_from_user(t->buffer->data,
                        (const void __user *)(uintptr_t)tr->data.ptr.buffer,
                        tr->data_size)) { ... }
    
    // 4. Wake target thread
    binder_enqueue_thread_work_ilocked(target_thread, &t->work);
    wake_up_interruptible_sync(&target_thread->wait);
}
```

---

## 6. Binder Contexts: /dev/binder vs /dev/vndbinder

```
/dev/binder      ← system ↔ system, app ↔ system
/dev/vndbinder   ← vendor ↔ vendor (HIDL/AIDL vendor services)
/dev/hwbinder    ← (deprecated) hardware services (HIDL)

# Routing:
servicemanager   (system_server) listens on /dev/binder
vndservicemanager (vendor)       listens on /dev/vndbinder
hwservicemanager  (vendor)       listens on /dev/hwbinder

# Treble enforcement: vendor cannot use /dev/binder directly
# (SELinux neverallow rule prevents it)
# Xem: system/sepolicy/public/domain.te
#   neverallow { vendor_executes_system_violators ... } 
#              binder_in_vendor_violators:binder *;
```

---

## 7. Source Code Quick Reference

```
# Binder userspace
frameworks/native/libs/binder/
├── IPCThreadState.cpp          ← transact(), talkWithDriver()
├── ProcessState.cpp            ← mmap, open binder
└── Binder.cpp                  ← BBinder::transact()

# Binder kernel
drivers/android/binder.c        ← binder_transaction(), binder_ioctl()
drivers/android/binder_alloc.c  ← binder_alloc_new_buf()

# AMS / Activity Launch
frameworks/base/services/core/java/com/android/server/wm/
├── ActivityTaskManagerService.java    ← startActivity()
├── ActivityStarter.java
└── ProcessList.java                   ← startProcessLocked()

frameworks/base/core/java/com/android/internal/os/
├── ZygoteProcess.java                 ← start(), startViaZygote()
└── ZygoteConnection.java              ← processOneCommand(), fork

frameworks/base/core/java/android/app/
└── ActivityThread.java                ← main(), attach(), handleLaunchActivity()

# Car Launcher
packages/apps/Car/Launcher/src/        ← CarLauncher.java
packages/services/Car/car-lib/src/android/car/Car.java
```
