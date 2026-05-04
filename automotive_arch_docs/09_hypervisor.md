# 09 — Hypervisor / Virtualization
> Internal Tier-1 Reference | Android Automotive
> Jailhouse / Xen / KVM — IVI + Cluster on same SoC

---

## 1. Why Virtualization in Automotive

```
Consolidation driver:
  Traditional: 3 ECUs = 3 SoCs (IVI + Cluster + ADAS coprocessor)
  Consolidated: 1 SoC (i.MX95 / R-Car H3) running multiple OSes
  
┌───────────────────────────────────────────────────────────┐
│                     i.MX95 SoC                            │
│                                                           │
│  ┌─────────────┐   ┌─────────────┐   ┌────────────────┐  │
│  │  VM0        │   │  VM1        │   │  VM2           │  │
│  │  Android 15 │   │  Linux RT   │   │  QNX / AUTOSAR │  │
│  │  (IVI)      │   │  (Cluster)  │   │  (Safety MCU)  │  │
│  │  CPU 0-5    │   │  CPU 6      │   │  Cortex-M7     │  │
│  └─────────────┘   └─────────────┘   └────────────────┘  │
│         │                │                    │           │
│  ┌──────▼────────────────▼────────────────────▼──────┐   │
│  │           Hypervisor (Jailhouse / Xen)            │   │
│  └───────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────┘
```

---

## 2. Hypervisor Comparison

```
┌──────────────┬────────────┬────────────┬────────────────────┐
│              │ Jailhouse  │   Xen      │    KVM             │
├──────────────┼────────────┼────────────┼────────────────────┤
│ Type         │ Type-1     │ Type-1     │ Type-2 (in Linux)  │
│ Footprint    │ ~50KB      │ ~1MB       │ Kernel module      │
│ Safety cert  │ In progress│ No         │ No                 │
│ RTOS support │ Bare metal │ Limited    │ Via virtio         │
│ ARM support  │ Good       │ Good       │ Good               │
│ Automotive   │ BMW, NXP   │ Some OEMs  │ Android AAOS       │
│ Inter-VM comm│ ivshmem    │ XenBus/ring│ virtio, vsock      │
│ IVI use case │ Partition  │ Dom0+DomU  │ Android + Linux VM │
└──────────────┴────────────┴────────────┴────────────────────┘
```

---

## 3. Jailhouse — Static Partitioning

### 3.1 Architecture

```
Jailhouse philosophy: static partitioning — no dynamic scheduling
Each cell gets dedicated CPUs, memory, devices. No sharing.

Cell types:
  Root cell: Linux (runs first, manages hypervisor)
  Non-root cell: guest OS (RTOS, baremetal, another Linux)

Resource assignment in cell config (.c file → compiled to .cell):
  - CPU mask
  - Memory regions
  - PCI devices
  - IRQ numbers
```

### 3.2 Cell Configuration (i.MX95)

```c
// configs/arm64/imx95-evk-android.c
#include <jailhouse/types.h>
#include <jailhouse/cell-config.h>

struct {
    struct jailhouse_system header;
    __u64 cpus[1];
    struct jailhouse_memory mem_regions[8];
    struct jailhouse_irqchip irqchips[2];
    struct jailhouse_pci_device pci_devices[2];
} __attribute__((packed)) config = {
    .header = {
        .signature = JAILHOUSE_SYSTEM_SIGNATURE,
        .hypervisor_memory = {
            .phys_start = 0xfdc00000,
            .size       = 0x00400000,  // 4MB for hypervisor
        },
        .root_cell = {
            .name = "i.MX95-Android",
            .cpu_set_size = sizeof(config.cpus),
            .num_memory_regions = ARRAY_SIZE(config.mem_regions),
        },
    },
    .cpus = { 0x3f },  // CPU 0-5 for Android (root cell)
    // CPU 6 reserved for cluster (non-root cell)
    
    .mem_regions = {
        // Android RAM: 0x80000000 - 0x280000000 (8GB)
        { .phys_start = 0x80000000, .virt_start = 0x80000000,
          .size = 0x200000000, .flags = JAILHOUSE_MEM_READ | 
                                        JAILHOUSE_MEM_WRITE |
                                        JAILHOUSE_MEM_EXECUTE },
        // SAI3 (audio) — assigned to Android
        { .phys_start = 0x42650000, .virt_start = 0x42650000,
          .size = 0x10000,
          .flags = JAILHOUSE_MEM_READ | JAILHOUSE_MEM_WRITE |
                   JAILHOUSE_MEM_IO | JAILHOUSE_MEM_ROOTSHARED },
    },
};
```

**Cluster cell (non-root)**
```c
// configs/arm64/imx95-cluster-cell.c
// CPU 6 only, gets SAI5 (separate audio) + display controller
.cpus = { 0x40 },  // CPU 6 only
.mem_regions = {
    { .phys_start = 0x280000000,  // separate RAM
      .size = 0x40000000,         // 1GB
      ...
    },
    // SAI5 — cluster audio
    { .phys_start = 0x42690000, ... },
    // LCDIF2 — cluster display
    { .phys_start = 0x4ae40000, ... },
},
```

### 3.3 Inter-VM Communication (ivshmem)

```
ivshmem: shared memory + interrupt mechanism
  ┌──────────────┐    ivshmem    ┌──────────────────┐
  │  Android VM  │◄────────────►│  Cluster VM       │
  │  writes data │  shared mem  │  reads data       │
  │  triggers irq│  + doorbell  │  processes        │
  └──────────────┘              └──────────────────┘
```

```c
// Android side: open /dev/uio0 (ivshmem device)
int fd = open("/dev/uio0", O_RDWR);
void *shm = mmap(NULL, SHM_SIZE, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);

// Write vehicle speed to cluster:
struct cluster_data *data = (struct cluster_data*)shm;
data->speed_kmh = 80;
data->rpm = 2500;
__sync_synchronize();  // memory barrier

// Trigger interrupt to cluster VM (doorbell):
uint32_t doorbell = 1;
write(fd, &doorbell, sizeof(doorbell));
```

---

## 4. KVM — Android Virtualization Framework (AVF)

```
Android 13+ supports AVF (Android Virtualization Framework)
Used for: Isolated computation, Protected VMs (pVM)

KVM on ARM64:
  - Android runs in EL1 (non-secure)
  - KVM runs at EL2
  - Guest VMs run in EL1 (protected by stage-2 MMU)

Automotive use case:
  Android (main OS) + Linux pVM (for AUTOSAR Adaptive workloads)
```

```kotlin
// AVF API (Android 13+):
val vmConfig = VirtualMachineConfig.Builder(context, "cluster_vm.apk")
    .setMemoryMib(512)
    .setCpuTopology(VirtualMachineConfig.CPU_TOPOLOGY_ONE_CPU)
    .setProtectedVm(true)
    .build()

val vm = VirtualMachineManager.getInstance(context).create("cluster", vmConfig)
vm.run()
```

---

## 5. Shared Resources — Audio Between VMs

```
Problem: Android (IVI) and Cluster both need audio output
         But SAI3 (I2S) is physically one controller

Solutions:

Option A: Static partition — different SAI instances
  Android → SAI3 → TAS5828 (front speakers)
  Cluster  → SAI5 → TAS5828 (cluster speaker)
  Pro: zero interference, Con: more hardware

Option B: VDEV audio via virtio-sound
  Android VM exposes virtual sound card to cluster VM
  Cluster sends audio frames → Android mixes → output via HAL
  Pro: hardware sharing, Con: latency added

Option C: Shared SAI with HW mixer (R-Car SCU/MIX)
  Both VMs write to R-Car SCU mixer registers
  SCU mixes in hardware → single SAI output
  Requires: coordinated VM access via ivshmem mutex
```

---

## 6. Debug Virtualization

```bash
# Jailhouse status:
adb shell jailhouse status
adb shell jailhouse cell list

# Check cell is running:
adb shell jailhouse cell stats <cell_id>

# ivshmem shared memory:
adb shell hexdump -C /dev/uio0 | head -20

# KVM debug:
adb shell cat /proc/kvm  # or
ls /dev/kvm              # KVM available

# Check VM memory isolation:
adb shell cat /proc/iomem | grep -i "reserved\|jailhouse"

# Inter-VM latency test:
# Write timestamp in Android, read in cluster VM
# Measure delta via ivshmem
```
