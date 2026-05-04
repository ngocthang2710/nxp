# 04 — Kiến trúc Multi-core (NXP i.MX95)

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Tổng quan CPU Cores trên i.MX95

```
┌─────────────────────────────────────────────────────────────┐
│                        NXP i.MX95                           │
│                                                             │
│  ┌─────────────────────────────────────┐                   │
│  │  Cortex-A55 Cluster (Application)   │                   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐        │                   │
│  │  │ CPU0 │ │ CPU1 │ │ CPU2 │  ...   │ 6 cores total     │
│  │  │(boot)│ │(wfe) │ │(wfe) │        │ AArch64, EL0-EL3  │
│  │  └──────┘ └──────┘ └──────┘        │ Shared L3 cache   │
│  └─────────────────────────────────────┘                   │
│                                                             │
│  ┌──────────────────────┐                                   │
│  │  Cortex-M7 (MCU)     │  Real-time domain                 │
│  │  (or Cortex-M33)     │  Chạy RTOS / bare-metal          │
│  └──────────────────────┘                                   │
│                                                             │
│  ┌──────────────────────┐                                   │
│  │  EdgeLock Enclave    │  Security subsystem               │
│  │  (Cortex-M33 based)  │  Chạy NXP ELE firmware           │
│  └──────────────────────┘                                   │
└─────────────────────────────────────────────────────────────┘
```

**i.MX95 cụ thể:**
- 6x Cortex-A55 (r2p0) — Application Processor → Android
- 1x Cortex-M7 — Real-time core → FreeRTOS / AUTOSAR
- 1x Cortex-M33 (ELE) — Security firmware → NXP controlled

---

## 2. Boot Sequence Multi-core

### 2.1 Core nào boot trước?

**Cortex-A55 CPU0** luôn là primary boot core. Lý do:

1. Boot ROM chỉ chạy trên CPU0 (check MPIDR_EL1.Aff0)
2. CPU1-5 đặt vào **WFE** (Wait For Event) bởi Boot ROM
3. Cortex-M7 có thể boot **đồng thời** với A55 cluster nếu được cấu hình trong eFuse/SCFW

```
Power-on Reset
     │
     ├── [ELE] Boot ROM giải phóng ELE firmware → chạy độc lập từ đây
     │
     ├── [A55 CPU0] Boot ROM → SPL → ATF → U-Boot → Kernel
     │
     └── [Cortex-M7] Có 2 trường hợp:
         A) Auto-boot từ TCM: nếu M7_BOOT_EN eFuse = 1
            → Boot ROM copy M7 image vào TCM → Release M7
         B) Delayed boot: U-Boot hoặc Linux release sau
            → remoteproc framework
```

### 2.2 Cortex-M7 Boot Modes

```bash
# Case A: Auto-boot (eFuse)
# OCOTP_CFG5 bit[3] = M7_BOOT_EN
# M7 image trong flash, Boot ROM copy vào M7 TCM (Tightly Coupled Memory)

# Case B: Linux control qua remoteproc
# Xem mục 5 bên dưới
```

---

## 3. CPU Topology — ATF và Linux

### 3.1 MPIDR Layout (i.MX95 Cortex-A55)

```
MPIDR_EL1 format:
  Aff2 = Cluster ID (luôn 0 vì 1 cluster)
  Aff1 = CPU trong cluster (0..5)
  Aff0 = 0

CPU0: MPIDR = 0x0000_0000
CPU1: MPIDR = 0x0000_0100
CPU2: MPIDR = 0x0000_0200
CPU3: MPIDR = 0x0000_0300
CPU4: MPIDR = 0x0000_0400
CPU5: MPIDR = 0x0000_0500
```

### 3.2 ATF topology

File: `plat/imx/imx95/imx95_topology.c`

```c
/* Power domain tree: */
/*
   System
     └── Cluster 0
           ├── CPU 0
           ├── CPU 1
           ├── CPU 2
           ├── CPU 3
           ├── CPU 4
           └── CPU 5
*/

const mpidr_node_t imx_power_domain_tree_desc[] = {
    [0] = {     /* System level */
        .num_cpu_of_node    = 0,
        .num_children_node  = 1,
    },
    [1] = {     /* Cluster 0 */
        .num_cpu_of_node    = 0,
        .num_children_node  = 6,
    },
    [2 ... 7] = {  /* CPU 0-5 */
        .num_cpu_of_node    = 1,
        .num_children_node  = 0,
    },
};
```

### 3.3 Device Tree CPU topology

File: `arch/arm64/boot/dts/freescale/imx95.dtsi`

```dts
cpus {
    #address-cells = <1>;
    #size-cells = <0>;

    cpu-map {
        cluster0 {
            core0 { cpu = <&cpu0>; };
            core1 { cpu = <&cpu1>; };
            core2 { cpu = <&cpu2>; };
            core3 { cpu = <&cpu3>; };
            core4 { cpu = <&cpu4>; };
            core5 { cpu = <&cpu5>; };
        };
    };

    cpu0: cpu@0 {
        compatible = "arm,cortex-a55";
        device_type = "cpu";
        reg = <0x000>;
        enable-method = "psci";
        /* i-cache-size, d-cache-size từ Cortex-A55 TRM */
        i-cache-size = <0x8000>;   /* 32KB L1 I */
        d-cache-size = <0x8000>;   /* 32KB L1 D */
        next-level-cache = <&l2_cache_l0>;
    };

    /* Tương tự cpu1..cpu5 */
};
```

---

## 4. MU (Messaging Unit) — A55 ↔ M7 IPC

### 4.1 MU Hardware

MU là hardware block cho phép hai cores giao tiếp bất đồng bộ:
- 4 Transmit registers (TX0-TX3)
- 4 Receive registers (RX0-RX3)
- Interrupt lines cho cả hai phía

```
Cortex-A55 (Linux)          Cortex-M7 (FreeRTOS)
       │                           │
   MU_A side                   MU_B side
   ┌─────────┐                 ┌─────────┐
   │ TX[0-3] │──────────────→  │ RX[0-3] │
   │ RX[0-3] │←──────────────  │ TX[0-3] │
   └─────────┘  (interrupt)    └─────────┘
```

### 4.2 Kernel MU Driver

File: `drivers/mailbox/imx-mailbox.c`

```c
/* Struct đại diện 1 MU channel */
struct imx_mu_chan {
    struct imx_mu_priv *priv;
    spinlock_t          lock;
    struct mbox_chan    *mbox;
    enum imx_mu_chan_type type;  /* TX hoặc RX */
    u32                 idx;
};

/* Write message vào MU TX */
static int imx_mu_send_data(struct mbox_chan *mbox,
                            void *data)
{
    struct imx_mu_chan *chan = mbox->con_priv;
    struct imx_mu_priv *priv = chan->priv;
    u32 *arg = data;

    /* Wait until TX register empty */
    while (!(imx_mu_read(priv, IMX_MU_xSR) & IMX_MU_xSR_TEn(chan->idx)))
        cpu_relax();

    /* Write data */
    imx_mu_write(priv, *arg, IMX_MU_xTR(chan->idx));
    return 0;
}
```

### 4.3 MU DTS Node

```dts
/* arch/arm64/boot/dts/freescale/imx95.dtsi */
mu1: mailbox@44230000 {
    compatible = "fsl,imx95-mu", "fsl,imx8ulp-mu";
    reg = <0x0 0x44230000 0x0 0x10000>;
    interrupts = <GIC_SPI 234 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&scmi_clk IMX95_CLK_MU1_A>;
    #mbox-cells = <2>;  /* channel, flags */
};
```

---

## 5. RPMsg — Remote Processor Messaging

### 5.1 Stack Overview

```
Android/Linux App
        │ (write/read /dev/rpmsg0)
        ▼
[rpmsg_char driver]
        │
        ▼
[RPMsg Bus layer]    (drivers/rpmsg/rpmsg_core.c)
        │
        ▼
[VirtIO transport]   (drivers/rpmsg/virtio_rpmsg_bus.c)
        │ Shared memory (vring)
        ▼
[Remoteproc framework]  (drivers/remoteproc/)
        │ MU interrupt notification
        ▼
[MU Mailbox driver]
        │
        ▼
[Cortex-M7 FreeRTOS / RPMsg-Lite]
```

### 5.2 Shared Memory Layout

```
DDR (carveout):
0x9000_0000 ┌──────────────────┐
            │ M7 firmware code │
            │ + data           │
            ├──────────────────┤
            │ Vring 0          │ A55 → M7 (TX descriptors + buffer)
            ├──────────────────┤
            │ Vring 1          │ M7 → A55 (RX descriptors + buffer)
            ├──────────────────┤
            │ RPMsg buffers    │ 512 bytes × N messages
            └──────────────────┘
```

### 5.3 Remoteproc DTS

```dts
/* arch/arm64/boot/dts/freescale/imx95-evk.dts */
reserved-memory {
    #address-cells = <2>;
    #size-cells = <2>;

    m7_reserved: m7@90000000 {
        reg = <0x0 0x90000000 0x0 0x01000000>;  /* 16MB cho M7 */
        no-map;
    };
    vdev0vring0: vring@91000000 {
        reg = <0x0 0x91000000 0x0 0x8000>;
        no-map;
    };
    vdev0vring1: vring@91008000 {
        reg = <0x0 0x91008000 0x0 0x8000>;
        no-map;
    };
    vdev0buffer: buffer@91400000 {
        compatible = "shared-dma-pool";
        reg = <0x0 0x91400000 0x0 0x100000>;
        no-map;
    };
};

imx95-cm7 {
    compatible = "fsl,imx95-cm7";
    mboxes = <&mu1 0 0>, <&mu1 1 0>;      /* TX MU, RX MU */
    mbox-names = "tx", "rx";
    memory-region = <&m7_reserved>,
                    <&vdev0vring0>,
                    <&vdev0vring1>,
                    <&vdev0buffer>;
};
```

### 5.4 Remoteproc Flow — Linux start M7

File: `drivers/remoteproc/imx_rproc.c`

```c
static int imx_rproc_start(struct rproc *rproc)
{
    struct imx_rproc *priv = rproc->priv;

    /* 1. Assert M7 reset qua SRC */
    reset_control_assert(priv->rst);

    /* 2. Setup M7 boot address */
    /* SRC_GPR đặt entry point cho M7 */
    regmap_write(priv->regmap, priv->dcfg->src_reg,
                 priv->rproc->bootaddr | priv->dcfg->src_mask);

    /* 3. Deassert M7 reset → M7 bắt đầu chạy */
    reset_control_deassert(priv->rst);

    return 0;
}
```

**User-space control:**

```bash
# Load M7 firmware và start:
echo "rpmsg_m7_demo.elf" > /sys/class/remoteproc/remoteproc0/firmware
echo "start" > /sys/class/remoteproc/remoteproc0/state

# Stop M7:
echo "stop" > /sys/class/remoteproc/remoteproc0/state

# Check state:
cat /sys/class/remoteproc/remoteproc0/state
# output: "running" hoặc "offline"
```

---

## 6. RPMsg sử dụng trong Android

### 6.1 Từ kernel driver đến Android HAL

```
M7 gửi sensor data
        │ (RPMsg packet)
        ▼
[rpmsg_char: /dev/rpmsg0]
        │
        ▼
[Android Sensor HAL]
  hardware/imx/sensor/
  → đọc /dev/rpmsg0
  → parse data
  → trả về SensorEvent
        │
        ▼
[SensorService (Android Framework)]
```

### 6.2 RPMsg packet format (NXP example)

```c
/* Thường là NXP-defined struct */
struct rpmsg_sensor_data {
    uint32_t magic;      /* 0xDEADBEEF */
    uint32_t sensor_id;
    int32_t  value[3];   /* x, y, z cho IMU */
    uint32_t timestamp;
};

/* Gửi từ M7 (FreeRTOS side): */
RPMsgLite_Send(my_rpmsg, remote_ept, LOCAL_EPT_ADDR,
               &data, sizeof(data), 100 /*timeout ms*/);

/* Nhận ở A55 (Linux side): */
int fd = open("/dev/rpmsg0", O_RDWR);
read(fd, &data, sizeof(data));
```

---

## 7. Inter-core Debugging

### 7.1 Debug M7 từ Linux

```bash
# Check M7 state:
cat /sys/class/remoteproc/remoteproc0/state

# M7 crash dump (nếu configured):
cat /sys/class/remoteproc/remoteproc0/coredump

# M7 log qua rpmsg_tty:
cat /dev/ttyRPMSG0   # nếu M7 firmware forward log qua RPMsg TTY
```

### 7.2 Debug MU communication

```bash
# Xem MU interrupt stats:
cat /proc/interrupts | grep mu

# Trace RPMsg messages:
echo 1 > /sys/kernel/debug/tracing/events/rpmsg/enable
cat /sys/kernel/debug/tracing/trace
```

### 7.3 Shared memory debug

```bash
# Đọc vring shared memory trực tiếp:
devmem 0x91000000 32   # vring0 descriptor table
devmem 0x91008000 32   # vring1 descriptor table

# Check available RPMsg endpoints:
ls /sys/bus/rpmsg/devices/
```

---

## 8. Common Issues

| Issue | Root Cause | Fix |
|---|---|---|
| M7 không start | SRC reset bit sai | Kiểm tra `imx_rproc_start()`, đúng SRC offset? |
| RPMsg timeout | Vring đầy | Tăng buffer count trong DTS `vdev0buffer` |
| M7 crash sau start | M7 firmware elf corrupt | Verify ELF với `readelf -h firmware.elf` |
| MU interrupt không đến | Clock M7 không enable | Kiểm tra `clocks = <&scmi_clk ...>` trong MU DTS |
| A55 crash khi M7 write DMA | Shared memory overlap | Kiểm tra `reserved-memory` regions không overlap |
