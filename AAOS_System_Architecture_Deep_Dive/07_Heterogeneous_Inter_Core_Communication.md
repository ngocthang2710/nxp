# 07 — Heterogeneous Inter-Core Communication

> **Scope:** remoteproc → firmware load → rpmsg/mailbox IPC giữa Cortex-A và Cortex-M/R.  
> Đối chiếu: **NXP i.MX95 (MU — Messaging Unit)** vs **Renesas R-Car (ICCOM/Hypervisor)**.

---

## 1. remoteproc Framework — Firmware Boot cho Auxiliary Core

### Framework Overview

```
Linux Kernel (Cortex-A — main core)
    │
    ▼
drivers/remoteproc/remoteproc_core.c
    │
    ├─► [platform driver] imx_rproc.c (i.MX95)
    │                   rcar_rproc.c  (R-Car, custom/BSP)
    │
    ├─► Load firmware ELF từ /lib/firmware/ vào Cortex-M/R memory
    ├─► Parse resource table (vdev, vring, memory carve-outs)
    ├─► Boot auxiliary core
    └─► Setup rpmsg channels
```

### `rproc_boot()` — Core Boot Sequence

```c
// drivers/remoteproc/remoteproc_core.c
int rproc_boot(struct rproc *rproc) {
    // 1. Request firmware file
    ret = rproc_fw_boot(rproc);
    // → request_firmware(&firmware, rproc->firmware, dev)
    //   → loads ELF from /lib/firmware/$(rproc->firmware)
    //   → e.g. "imx95-m7.elf" hoặc "rcar-cr7.elf"
    
    // 2. Load ELF segments vào carve-out memory
    ret = rproc_load(rproc, fw);
    // → rproc_elf_load_segments()
    //   → copy .text, .data, .bss vào physical address từ program headers
    
    // 3. Parse resource table
    ret = rproc_handle_resources(rproc, rsc_table, rsc_size);
    // → rproc_handle_vdev()     ← setup virtio device (rpmsg backend)
    // → rproc_handle_carveout() ← reserve memory regions
    
    // 4. Platform-specific: release CPU reset
    ret = rproc->ops->start(rproc);
    // → imx_rproc_start() / rcar_rproc_start()
    
    return ret;
}
```

### i.MX95 — Cortex-M7 Remote Proc

```c
// drivers/remoteproc/imx_rproc.c
static int imx_rproc_start(struct rproc *rproc) {
    struct imx_rproc *priv = rproc->priv;
    
    // i.MX95: Release M7 via SRC (System Reset Controller)
    // SRC_M7_CTRL register: clear M7 reset
    regmap_update_bits(priv->regmap,
                        SRC_M7_CTRL_OFFSET,
                        SRC_M7_CTRL_M7_RST_MASK,
                        0);    // deassert reset → M7 starts executing
    
    // Enable M7 clock via CCM (Clock Controller Module):
    clk_prepare_enable(priv->clk);
    
    return 0;
}

static int imx_rproc_mem_alloc(struct rproc *rproc, ...) {
    // M7 memory layout (i.MX95):
    // ITCM: 0x1FFE0000 - 0x1FFFFFFF (128 KB)
    // DTCM: 0x20000000 - 0x2001FFFF (128 KB)
    // DDR carve-out: reserved-memory node in DTS
}
```

**DTS cho i.MX95 M7 rproc:**
```dts
// arch/arm64/boot/dts/freescale/imx95-19x19-evk.dts
reserved-memory {
    m7_reserved: m7@80000000 {
        no-map;
        reg = <0x0 0x80000000 0x0 0x1000000>;  // 16 MB cho M7 firmware
    };
};

cm7: cm7 {
    compatible = "fsl,imx95-cm7";
    mboxes = <&mu7 0 0>, <&mu7 0 1>;  // Messaging Unit 7, ch0 TX/RX
    mbox-names = "tx", "rx";
    memory-region = <&m7_reserved>;
    fsl,startup-delay-ms = <500>;
    firmware-name = "imx95-m7.elf";
};
```

### R-Car H3 — CR7 (Cortex-R7) Remote Proc

```c
// R-Car H3 dùng CR7 cho real-time tasks (AUTOSAR, safety monitor)
// Trong BSP của Renesas, CR7 boot được xử lý ở TF-A stage (BL31):
// plat/renesas/rcar/rcar_pm.c → rcar_cr7_boot()

// Hoặc nếu dùng remoteproc từ Linux:
// drivers/remoteproc/renesas_rcar_remoteproc.c (vendor BSP)

static int rcar_rproc_start(struct rproc *rproc) {
    // R-Car H3: Release CR7 reset via SYSC (System Controller)
    // Register: PWRSR9 / PWRONCR9 (CR7 power domain)
    rcar_sysc_power_up(R8A77951_PD_CR7);
    
    // Set entry point: RBAR (Reset Vector Base Address Register)
    // writel(entry_point, priv->base + RCAR_CR7_RBAR);
    
    return 0;
}
```

---

## 2. rpmsg — Message Passing qua Shared Memory

### Virtio Ring Architecture

```
Cortex-A (Linux)              Shared Memory           Cortex-M/R (Firmware)
────────────────              ─────────────           ─────────────────────
rpmsg_virtio_driver                                   rpmsg/RPMsg lib
        │                                                      │
   virtqueue_kick()         ← vring0 (A→M TX) →         receive msg
   virtqueue_get_buf()      ← vring1 (M→A RX) ←         send msg
        │                                                      │
   [Interrupt via Mailbox/MU]                    [Interrupt via Mailbox/MU]
```

**rpmsg send path:**
```c
// drivers/rpmsg/virtio_rpmsg_bus.c
int rpmsg_send(struct rpmsg_endpoint *ept, void *data, int len) {
    // 1. Get free buffer từ TX virtqueue
    struct rpmsg_hdr *msg = get_a_tx_buf(vrp);
    
    // 2. Fill rpmsg header
    msg->src  = ept->addr;
    msg->dst  = ept->chinfo.dst;
    msg->len  = len;
    msg->flags = 0;
    memcpy(msg->data, data, len);
    
    // 3. Add to virtqueue và kick remote core
    virtqueue_add_outbuf(vrp->svq, sg, 1, msg, GFP_KERNEL);
    virtqueue_kick(vrp->svq);
    // → virtqueue_kick() → mailbox_send_message() (via mbox_chan)
    //   → platform mailbox driver (MU or MBOX)
    
    return 0;
}
```

### rpmsg Character Device — Userspace Interface

```c
// drivers/rpmsg/rpmsg_char.c
// Creates /dev/rpmsg_ctrl0 và /dev/rpmsgX

// Userspace usage:
int fd = open("/dev/rpmsg0", O_RDWR);
write(fd, "Hello M7", 8);   // → rpmsg_send()
read(fd, buf, sizeof(buf));  // → blocks until message received from M7

// Automotive use case: SOME/IP proxy trên M7/R7
// A-core service → /dev/rpmsg0 → M7 SOME/IP handler → CAN/LIN bus
```

---

## 3. NXP i.MX95 — Messaging Unit (MU)

### MU Hardware Architecture

```
i.MX95 có nhiều MU instances:
    MU1: A55 (Linux) ↔ ELE (EdgeLock Enclave, M33)
    MU2: A55 ↔ M33 (Cortex-M33 System Manager)
    MU7: A55 ↔ M7  (remoteproc/rpmsg channel)

MU Register layout:
    MU_VER    ← Version
    MU_SR     ← Status Register (RX flags, TX empty flags)
    MU_CR     ← Control Register (interrupt enables)
    MU_TR0..3 ← Transmit Registers (4 x 32-bit TX FIFO)
    MU_RR0..3 ← Receive Registers  (4 x 32-bit RX FIFO)
    MU_GCR    ← General Control (reset, boot mode)
    MU_GSR    ← General Status
```

### MU Kernel Driver

```c
// drivers/mailbox/imx-mailbox.c
struct imx_chan {
    struct mbox_chan *mbox;
    // ...
};

static int imx_mu_send_data(struct mbox_chan *chan, void *data) {
    struct imx_mu_priv *priv = to_imx_mu_priv(chan->mbox);
    struct imx_mu_work *work = data;
    
    // Write to MU TX registers:
    for (i = 0; i < work->size; i++) {
        imx_mu_write(priv, work->data[i], priv->cfg->xTR + i * 4);
        // imx_mu_write = writel() to MU_TR0..3
    }
    
    // MU hardware automatically:
    // 1. Raises interrupt on remote side (MU_SR.RFn bit set)
    // 2. Remote reads MU_RR0..3
    // 3. Clears interrupt
    
    return 0;
}

static irqreturn_t imx_mu_isr(int irq, void *p) {
    // Read MU_SR to find which RX slot has data
    // Read MU_RR[n] → copy to rpmsg buffer
    // Notify rpmsg layer: mbox_chan_received_data(chan, &msg)
    // → virtqueue_notification() → virtqueue processing
    return IRQ_HANDLED;
}
```

**DTS mapping cho MU:**
```dts
// arch/arm64/boot/dts/freescale/imx95.dtsi
mu7: mailbox@42430000 {
    compatible = "fsl,imx95-mu";
    reg = <0x0 0x42430000 0x0 0x10000>;
    interrupts = <GIC_SPI 234 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&scmi_clk IMX95_CLK_BUSAON>;
    #mbox-cells = <2>;    // <instance channel>
};

// Sử dụng trong cm7 node:
mboxes = <&mu7 0 0>,   // TX channel 0
         <&mu7 0 1>;   // RX channel 1
```

---

## 4. Renesas R-Car — ICCOM / Hypervisor IPC

### R-Car Virtualization Architecture

R-Car H3 trong automotive context thường dùng Hypervisor (Xen hoặc Renesas proprietary):

```
┌─────────────────────────────────────────────┐
│  Domain 0 (Linux/Android — Cortex-A57)      │
│  Domain U (AUTOSAR/FreeRTOS — Cortex-A53)   │
│  CR7 (real-time, bare metal hoặc RTOS)       │
└─────────────────────────────────────────────┘
           Hypervisor (EL2)
           
IPC Mechanism: ICCOM (Inter CPU COMmunication) — Renesas proprietary
```

### ICCOM Driver

```c
// drivers/soc/renesas/iccom.c (Renesas BSP, không có trong mainline)
// Tương đương với rpmsg nhưng dùng Renesas-specific shared memory + interrupt

struct iccom_device {
    void __iomem    *base;        // SCIF/MFIS register base
    struct           mbox_chan *tx_chan;
    struct           mbox_chan *rx_chan;
    struct           rpmsg_device *rpdev;
};

// Message format (ICCOM):
struct iccom_msg {
    uint32_t channel_id;
    uint32_t data_size;
    uint8_t  data[ICCOM_MAX_DATA_SIZE];  // thường 248 bytes
};

// Gửi message từ A57 → CR7:
int iccom_send(struct iccom_device *dev, uint32_t ch, void *data, size_t len) {
    struct iccom_msg msg = {
        .channel_id = ch,
        .data_size = len,
    };
    memcpy(msg.data, data, len);
    
    // Ghi vào shared SRAM (MFIS — Message FIFO Interface)
    memcpy_toio(dev->base + ICCOM_TX_OFFSET, &msg, sizeof(msg));
    
    // Raise interrupt tới remote core:
    mbox_send_message(dev->tx_chan, &msg);
    // → drivers/mailbox/renesas-mfis-mbox.c
    //   → writel(MFIS_INT_BIT, mfis_base + MFISERSTR)
    //     → triggers IRQ on CR7
}
```

### Mainline Alternative: Shared Memory + IPI

```c
// R-Car có thể dùng mainline approach:
// drivers/remoteproc/rcar_rproc.c (nếu upstreamed)
// + drivers/mailbox/renesas-rzg2l-mbox.c (cho RZ/G2, tương tự)

// MBOX interrupt-based: sử dụng Software Generated Interrupt (SGI)
// qua GIC: IPI (Inter-Processor Interrupt)
// GIC SGI 0-15 reserved cho IPI

// ARM GIC IPI send:
arch_send_call_function_single_ipi(cpu);
// → gic_ipi_send_mask() [drivers/irqchip/irq-gic-v3.c]
//   → gicc_write_sgi1r() ← write SGI1R_EL1 system register
//     triggers IRQ 1 on target CPUs
```

---

## 5. RPMsg Bus — Service Discovery & Channel Setup

```c
// drivers/rpmsg/virtio_rpmsg_bus.c

// Khi remoteproc boot xong, remote side announce its services:
// Remote sends NS (Name Service) message: "rpmsg_chrdev\0" với src=0x400

static void rpmsg_recv_done(struct virtqueue *rvq) {
    // Receive incoming rpmsg
    msg = virtqueue_get_buf(vrp->rvq, &len);
    
    if (msg->dst == RPMSG_NS_ADDR) {
        // Name service: new channel announcement
        rpmsg_ns_announce(vrp, msg, ...);
        // → rpmsg_create_channel()
        //   → device_register(&rpdev->dev)
        //     → rpmsg driver probe() called
    } else {
        // Data for existing endpoint
        endpoint->cb(rpdev, msg->data, msg->len, ...);
    }
}

// rpmsg channel announcement structure:
struct rpmsg_ns_msg {
    char name[RPMSG_NAME_SIZE];   // "rpmsg_chrdev", "can_proxy" etc.
    uint32_t addr;                 // remote endpoint address
    uint32_t flags;                // RPMSG_NS_CREATE or RPMSG_NS_DESTROY
};
```

---

## 6. So Sánh: MU (i.MX95) vs ICCOM (R-Car)

| Feature | NXP i.MX95 MU | Renesas R-Car ICCOM |
|---|---|---|
| Hardware | Dedicated MU IP block | MFIS (Message FIFO) hoặc SCIF |
| FIFO depth | 4 x 32-bit registers | Variable (shared SRAM buffer) |
| Interrupt | Dedicated MU IRQ | MFIS interrupt hoặc SGI |
| Kernel driver | `drivers/mailbox/imx-mailbox.c` | `drivers/soc/renesas/iccom.c` (BSP) |
| Upstream | Yes (mainline) | No (vendor BSP only) |
| rpmsg support | Yes (via mbox backend) | Partial (BSP-specific) |
| Max bandwidth | ~16 bytes/interrupt | ~256 bytes/message |
| Latency | ~1-5 µs | ~5-20 µs (shared mem copy) |
| Use case | M7 real-time tasks | CR7/A53 domain separation |

---

## 7. Automotive Use Cases — IPC Patterns

### Pattern 1: Audio Early Sound (M7 → A55)

```
Boot sequence:
    M7 firmware boot (done in BL2/early stage)
        → M7 plays startup sound via I2S direct access
        → A55 boots, Android starts
        → M7 notifies A55 via rpmsg: "audio handoff"
        → A55 AudioHAL takes over ALSA card
        → M7 stops playing

// rpmsg message:
struct audio_handoff_msg {
    uint32_t cmd;      // AUDIO_CMD_HANDOFF_REQUEST
    uint32_t card_id;  // ALSA card to hand off
    uint32_t sample_rate;
    uint32_t channels;
};
```

### Pattern 2: SOME/IP via M7 (CAN/LIN Proxy)

```
Android VHAL (Cortex-A)
    → rpmsg_send("/dev/rpmsg0", some_ip_request)
    → M7 receives, converts to CAN frame
    → M7 writes to FlexCAN FIFO
    → CAN bus → ECU

ECU response:
    → CAN frame → M7 FlexCAN RX interrupt
    → M7 rpmsg_send(some_ip_response)
    → A55 kernel wakes: rpmsg_recv_done()
    → /dev/rpmsg0 read() returns to VHAL process
```

---

## 8. Source Code Quick Reference

```
# remoteproc framework
drivers/remoteproc/
├── remoteproc_core.c          ← rproc_boot(), rproc_fw_boot()
├── remoteproc_elf_loader.c    ← ELF segment loading
├── imx_rproc.c                ← NXP i.MX platform driver
└── rproc_virtio.c             ← virtio/vring setup

# rpmsg
drivers/rpmsg/
├── virtio_rpmsg_bus.c         ← rpmsg_send(), NS discovery
├── rpmsg_char.c               ← /dev/rpmsg userspace interface
└── rpmsg_core.c               ← rpmsg_register_device()

# Mailbox
drivers/mailbox/
├── mailbox.c                  ← mbox_send_message() framework
├── imx-mailbox.c              ← NXP MU driver
└── renesas-rzg2l-mbox.c       ← Renesas mbox (closest mainline)

# GIC IPI (for ARM IPC fallback)
drivers/irqchip/irq-gic-v3.c   ← gic_ipi_send_mask()
arch/arm64/kernel/smp.c         ← smp_cross_call()

# DTS references
arch/arm64/boot/dts/freescale/imx95.dtsi       ← MU nodes
arch/arm64/boot/dts/renesas/r8a77951.dtsi      ← MFIS/SCIF nodes
```
