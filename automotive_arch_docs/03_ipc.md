# 03 — IPC & Distributed Communication
> Internal Tier-1 Reference | Android Automotive + Embedded Linux
> Decision matrix for Binder / Socket / SHM / RPMsg / SOME/IP

---

## 1. Comparison Matrix

```
┌─────────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│             │  Binder  │  Socket  │  SHM     │  RPMsg   │ SOME/IP  │
├─────────────┼──────────┼──────────┼──────────┼──────────┼──────────┤
│ Latency     │ ~100µs   │ ~200µs   │ ~1µs     │ ~50µs    │ ~1-5ms   │
│ Throughput  │ Medium   │ High     │ Very High│ Low      │ Medium   │
│ Cross-proc  │ Yes      │ Yes      │ Yes      │ Yes      │ Yes      │
│ Cross-VM    │ No       │ Yes      │ Limited  │ No       │ Yes      │
│ Cross-ECU   │ No       │ Yes      │ No       │ No       │ Yes      │
│ Security    │ UID/SEL  │ Manual   │ Manual   │ Core-id  │ Manual   │
│ Sync        │ Sync/Async│ Both    │ Manual   │ Async    │ Both     │
│ Android IPC │ Primary  │ HAL opt. │ Media    │ Cortex-M │ Vehicle  │
└─────────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

---

## 2. Binder — When to Use

**Use Binder when:**
- Android service-to-service calls (CarService, AudioFlinger, etc.)
- Need Android permission/UID-based security
- Structured API with versioning (AIDL)
- HAL ↔ Framework (the standard path)

**Anti-pattern:**
```cpp
// DON'T: Use binder for high-frequency small writes
// AudioFlinger does NOT use binder for PCM data transfer —
// it uses shared memory (FIFO pipe via anonymous mmap)
// Binder is only used for control plane (open, close, set params)
```

---

## 3. Unix Domain Socket — When to Use

**Use UDS when:**
- Non-Android native daemons (e.g., vsomeip daemon)
- Large data with fd passing (sendmsg SCM_RIGHTS)
- HAL daemon ↔ kernel bypass

```c
// UDS with fd passing — key pattern for zero-copy audio
// Server sends DMA-BUF fd to client via socket
struct msghdr msg = {};
struct cmsghdr *cmsg;
char buf[CMSG_SPACE(sizeof(int))];

msg.msg_control = buf;
msg.msg_controllen = sizeof(buf);
cmsg = CMSG_FIRSTHDR(&msg);
cmsg->cmsg_level = SOL_SOCKET;
cmsg->cmsg_type  = SCM_RIGHTS;
cmsg->cmsg_len   = CMSG_LEN(sizeof(int));
*(int*)CMSG_DATA(cmsg) = dmabuf_fd;  // DMA-BUF fd

sendmsg(sock_fd, &msg, 0);
// Receiver: recvmsg → gets fd that points to same physical memory
// → zero extra copy!
```

**Automotive use case: vsomeip routing daemon**
```
vsomeipd (UDS server at /var/run/vsomeip-0)
   │
   ├── CarService (UDS client, app_id=1)
   ├── VehicleHAL (UDS client, app_id=2)
   └── ClusterService (UDS client, app_id=3)

Each connects to vsomeipd via UDS,
vsomeipd routes to remote ECU via Ethernet (UDP/TCP)
```

---

## 4. Shared Memory — When to Use

**Use shared memory when:**
- PCM audio data transfer (AudioFlinger ↔ client)
- Camera frame buffers
- Video codec input/output
- High-frequency sensor data

### 4.1 Android Shared Memory (ashmem / memfd)

```cpp
// Android 10+: use ASharedMemory (memfd-backed)
#include <android/sharedmem.h>

// Create 1MB shared region:
int fd = ASharedMemory_create("audio_pipe", 1 * 1024 * 1024);

// Map it:
void* ptr = mmap(nullptr, size, PROT_READ | PROT_WRITE,
                 MAP_SHARED, fd, 0);

// Share fd via Binder (Parcel::writeDupFileDescriptor):
// In AIDL: ParcelFileDescriptor as return type
// Server sends fd, client maps same physical pages
```

**AudioFlinger PCM pipe — actual implementation**
```cpp
// frameworks/av/services/audioflinger/Tracks.cpp
// AudioFlinger uses FIFO in shared memory for PCM:

// In AudioTrack (client):
mCblkMemory = client->heap()->allocate(size);  // ashmem
mCblk = (audio_track_cblk_t*)mCblkMemory->pointer();

// AudioFlinger FastMixer reads directly from client's mmap
// No binder for the data path — only for control (start/stop/pause)
```

### 4.2 Cross-Process FIFO Pattern

```c
// Lock-free SPSC (Single Producer Single Consumer) ring buffer
// Used in AudioFlinger's fast path:
typedef struct {
    volatile uint32_t head;   // writer advances
    volatile uint32_t tail;   // reader advances  
    uint32_t size;            // power of 2
    uint8_t  data[0];         // flexible array
} audio_fifo_t;

// Write (no lock needed for SPSC):
uint32_t write_audio(audio_fifo_t *f, const void *buf, uint32_t len) {
    uint32_t head = __atomic_load_n(&f->head, __ATOMIC_ACQUIRE);
    uint32_t tail = __atomic_load_n(&f->tail, __ATOMIC_RELAXED);
    uint32_t avail = f->size - (head - tail);
    if (avail < len) return 0;  // underrun
    memcpy(f->data + (head & (f->size - 1)), buf, len);
    __atomic_store_n(&f->head, head + len, __ATOMIC_RELEASE);
    return len;
}
```

---

## 5. RPMsg — Cortex-A ↔ Cortex-M

**Use RPMsg when:**
- i.MX95: Cortex-A (Android) ↔ Cortex-M7 (safety MCU)
- R-Car H3: Cortex-A57 ↔ Cortex-R7
- Low-latency control signals (e.g., amplifier mute from safety MCU)

```
Architecture (i.MX95):
┌─────────────────────┐         ┌──────────────────────┐
│  Cortex-A (Linux)   │         │  Cortex-M7 (FreeRTOS)│
│  rpmsg_char driver  │◄──IPC──►│  RPMsg endpoint       │
│  /dev/rpmsg0        │         │  TAS5828 mute control │
│  (virtio transport) │         │                       │
└─────────────────────┘         └──────────────────────┘
        │
        │  /dev/rpmsg0 or rpmsg_ctrl0
        ▼
  Android HAL ← open("/dev/rpmsg0")
               send(mute_cmd) → immediate (<50µs)
```

**Linux side RPMsg usage**
```c
// /dev/rpmsg_ctrl0 → create endpoint
// /dev/rpmsg0 → read/write messages

int fd = open("/dev/rpmsg0", O_RDWR);

struct rpmsg_amp_cmd {
    uint8_t  cmd;      // 0x01=mute, 0x02=unmute, 0x03=set_volume
    uint8_t  channel;
    uint16_t value;
} __packed;

struct rpmsg_amp_cmd cmd = {.cmd=0x01, .channel=0, .value=0};
write(fd, &cmd, sizeof(cmd));

// Response from M7:
struct rpmsg_ack { uint8_t status; } ack;
read(fd, &ack, sizeof(ack));
```

**DTS for remoteproc (i.MX95)**
```dts
imx95_cm7: remoteproc@0 {
    compatible = "fsl,imx95-cm7";
    memory-region = <&vdev0vring0>, <&vdev0vring1>, <&vdevbuffer>;
    mbox-names = "tx", "rx", "rxdb";
    mboxes = <&mu7 0 1>, <&mu7 1 1>, <&mu7 3 1>;
    status = "okay";
};
```

---

## 6. SOME/IP — When to Use

**Use SOME/IP when:**
- Inter-ECU communication (Automotive Ethernet)
- Service-oriented vehicle data (AUTOSAR Adaptive)
- CAN signal abstraction to service

See [04_someip.md] for full coverage.

---

## 7. Decision Tree

```
Need to communicate between...
         │
         ├─ Android process ←→ Android process?
         │       └─► BINDER (AIDL)
         │
         ├─ Android ←→ Native daemon (same device)?
         │       ├─ Control + small data → BINDER or UDS
         │       └─ Large PCM/Video data → SHARED MEMORY + fd passing
         │
         ├─ Android ←→ MCU (Cortex-M on same SoC)?
         │       └─► RPMSG via virtio
         │
         ├─ Android ←→ Remote ECU (Ethernet)?
         │       └─► SOME/IP via vsomeip
         │
         └─ Android ←→ Remote ECU (CAN)?
                 └─► CAN socket (SocketCAN) → translate to AIDL in VehicleHAL
```

---

## 8. Latency Measurement — Practical

```bash
# Measure binder round-trip:
adb shell /system/bin/systrace_example  # not always available

# Better: use custom microbenchmark
# frameworks/native/libs/binder/tests/binderThroughputTest.cpp
adb shell /data/local/tmp/binderThroughputTest --bench_iters=1000

# Measure UDS latency:
# netperf -t STREAM -H /var/run/vsomeip-0 (if netperf available)

# Measure RPMsg latency (ping-pong test):
# echo "ping" > /dev/rpmsg0 && time read < /dev/rpmsg0

# Measure SOME/IP latency (vsomeip tools):
# adb shell vsomeip_benchmark --service-id=0x1234 --method-id=0x0001
```

---

## 9. Anti-Patterns

```
❌ Using Binder for high-frequency sensor data (>100Hz)
   → Use shared memory ring buffer

❌ Blocking main binder thread in service
   → Always offload to worker thread/handler

❌ Large Parcel data in synchronous binder call
   → For >64KB: use fd + shared memory

❌ Creating new UDS socket per transaction
   → Maintain persistent connection, use message framing

❌ RPMsg for large data (>512 bytes typical MTU)
   → RPMsg is for control; use carveout RAM + mailbox for bulk

❌ SOME/IP for intra-device IPC
   → Network overhead unnecessary; use Binder/UDS instead
```
