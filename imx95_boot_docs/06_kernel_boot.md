# 06 — Linux Kernel Boot (NXP i.MX95 / Android 15)

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Entry Point — Từ U-Boot sang Kernel

U-Boot gọi `booti` (hoặc `bootm`) với kernel Image, ramdisk, DTB:

```
U-Boot: booti 0x80400000 0x8a000000 0x88000000
                │              │          │
           kernel Image    ramdisk    DTB (FDT)
                │
                ▼
kernel: arch/arm64/kernel/head.S
        → efi_pe_entry / _primary_entry
```

### 1.1 arm64 kernel entry (head.S)

File: `arch/arm64/kernel/head.S`

```asm
_primary_entry:
    /* 1. Setup exception level — phải là EL2 hoặc EL1 */
    /* U-Boot để kernel ở EL2 (AArch64 với virtualization) */

    /* 2. Preserve DTB address từ x0 */
    mov x21, x0          /* x21 = DTB phys addr */

    /* 3. Verify magic */
    /* Image header: 0xd503201f (ARM64 NOP instruction) */

    /* 4. Create early page tables */
    bl  __pi_create_idmap
    bl  __pi_map_range

    /* 5. Enable MMU */
    bl  __enable_mmu

    /* 6. Jump to C entry */
    bl  start_kernel
```

---

## 2. start_kernel() — Tổng quan

File: `init/main.c`

```c
asmlinkage __visible void __init __no_sanitize_address start_kernel(void)
{
    char *command_line;

    /* 1. Architecture init — MMU, caches, GIC */
    setup_arch(&command_line);
    /*   → arch/arm64/kernel/setup.c
         → setup_machine_fdt(dt_phys) — parse DTB
         → paging_init()
         → arm64_memblock_init()
    */

    /* 2. IRQ infrastructure */
    early_irq_init();
    init_IRQ();      /* GIC init từ DT "arm,gic-v3" node */

    /* 3. Timer */
    time_init();     /* ARM generic timer */

    /* 4. Memory allocator */
    mm_init();       /* kmalloc, vmalloc ready */

    /* 5. Scheduler */
    sched_init();

    /* 6. Boot CPU online */
    boot_cpu_init();

    /* 7. Driver init framework */
    driver_init();   /* bus/class/device model */

    /* 8. Filesystem */
    vfs_caches_init();

    /* 9. Start init process */
    rest_init();
}
```

---

## 3. setup_arch() — i.MX95 Specific

File: `arch/arm64/kernel/setup.c`

```c
void __init setup_arch(char **cmdline_p)
{
    /* 1. Parse DTB (Device Tree) */
    setup_machine_fdt(__fdt_pointer);
    /*   → unflatten_device_tree()
         → của_populate_sysfs()
    */

    /* 2. Memory map từ /memory node trong DTB */
    /* DTB: memory@80000000 { reg = <0x0 0x80000000 0x1 0x80000000>; } */
    /* = 8GB DDR tại 0x80000000 */

    /* 3. Reservations */
    /* ATF carveout, OP-TEE, M7 remoteproc, etc. */
    early_init_fdt_scan_reserved_mem();

    /* 4. SMP (multi-core) topology */
    smp_init_cpus();
}
```

### 3.1 DTB Memory Node (i.MX95 EVK)

```dts
/* arch/arm64/boot/dts/freescale/imx95-evk.dts */
memory@80000000 {
    device_type = "memory";
    reg = <0x0 0x80000000 0x1 0x80000000>;  /* 8GB */
};

reserved-memory {
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;

    /* ATF carveout — không được dùng bởi kernel */
    optee@8e000000 {
        reg = <0x0 0x8e000000 0x0 0x2000000>;
        no-map;
    };

    /* M7 remoteproc */
    m7_reserved: m7@90000000 {
        reg = <0x0 0x90000000 0x0 0x1000000>;
        no-map;
    };
};
```

---

## 4. rest_init() — Khởi động user-space

File: `init/main.c`

```c
noinline void __ref rest_init(void)
{
    /* 1. Tạo kernel thread "init" (PID 1) */
    pid = kernel_thread(kernel_init, NULL, CLONE_FS);
    /*   → sẽ trở thành /sbin/init (Android: /init) */

    /* 2. Tạo kthreadd (PID 2) — kernel thread daemon */
    pid = kernel_thread(kthreadd, NULL, ...);

    /* 3. CPU0 trở thành idle task */
    cpu_startup_entry(CPUHP_ONLINE);
    /* → schedule() → idle loop */
}

static int __init kernel_init(void *unused)
{
    /* 4. Mount rootfs (từ ramdisk) */
    kernel_init_freeable();

    /* 5. Exec /init */
    if (!try_to_run_init_process("/init"))
        return 0;
    /* Android: /init là Android init binary */
}
```

---

## 5. Device Tree Parsing — Chi tiết

### 5.1 Flow từ FDT → Linux device model

```
__fdt_pointer (phys addr từ U-Boot x0)
        │
        ▼
early_init_dt_scan() — scan memory, chosen, bootargs
        │
        ▼
unflatten_device_tree()
        │ → tạo struct device_node tree
        ▼
of_platform_populate()
        │ → tạo struct platform_device cho mỗi node
        ▼
platform_driver.probe()
        │ → driver bind với device
        ▼
Hardware configured
```

### 5.2 "chosen" node — bootargs

```dts
/* U-Boot thêm vào FDT trước khi boot kernel */
chosen {
    bootargs = "console=ttymxc2,115200 androidboot.hardware=imx95_evk ...";
    linux,initrd-start = <0x8a000000>;
    linux,initrd-end   = <0x8b234567>;
    stdout-path = "serial2:115200n8";
};
```

```c
/* Kernel đọc bootargs: */
/* init/main.c */
static void __init setup_command_line(char *command_line)
{
    /* Lấy từ DT chosen/bootargs */
    of_chosen = of_find_node_by_path("/chosen");
    of_property_read_string(of_chosen, "bootargs", &cmdline);
}
```

---

## 6. Driver Initialization — initcall Mechanism

### 6.1 initcall levels

```c
/* include/linux/init.h */
/* Thứ tự thực hiện khi kernel init: */
pure_initcall(fn)       /* Level 0 — earliest */
core_initcall(fn)       /* Level 1 */
postcore_initcall(fn)   /* Level 2 */
arch_initcall(fn)       /* Level 3 */
subsys_initcall(fn)     /* Level 4 — bus, subsystem */
fs_initcall(fn)         /* Level 5 — filesystems */
device_initcall(fn)     /* Level 6 — drivers (module_init default) */
late_initcall(fn)       /* Level 7 — after all drivers */
```

### 6.2 i.MX95 Audio Driver init (ví dụ thực tế)

```c
/* sound/soc/fsl/fsl_sai.c */
static struct platform_driver fsl_sai_driver = {
    .probe  = fsl_sai_probe,
    .remove = fsl_sai_remove,
    .driver = {
        .name = "fsl-sai",
        .of_match_table = fsl_sai_ids,
        .pm = &fsl_sai_pm_ops,
    },
};
module_platform_driver(fsl_sai_driver);
/* → device_initcall(fsl_sai_driver_init) */

static int fsl_sai_probe(struct platform_device *pdev)
{
    /* 1. Lấy register base từ DT: <&sai3> */
    sai->base = devm_platform_ioremap_resource(pdev, 0);

    /* 2. Lấy clock từ DT */
    sai->bus_clk = devm_clk_get(&pdev->dev, "bus");
    sai->mclk_clk[0] = devm_clk_get(&pdev->dev, "mclk1");

    /* 3. Request IRQ */
    sai->irq = platform_get_irq(pdev, 0);
    devm_request_irq(&pdev->dev, sai->irq, fsl_sai_isr, ...);

    /* 4. Register ASoC component */
    return devm_snd_soc_register_component(&pdev->dev,
                                           &fsl_component,
                                           &fsl_sai_dai, 1);
}
```

---

## 7. SMP — Secondary Core Bring-up

File: `arch/arm64/kernel/smp.c`

```c
static int boot_secondary(unsigned int cpu,
                          struct task_struct *idle)
{
    /* Gọi PSCI CPU_ON */
    return cpu_ops[cpu]->cpu_boot(cpu);
}

/* cpu_ops = psci_cpu_ops (vì DT: enable-method = "psci") */
static int cpu_psci_cpu_boot(unsigned int cpu)
{
    int err = psci_ops.cpu_on(cpu_logical_map(cpu),
                              __pa_function(secondary_entry));
    /*
       cpu_logical_map(1) = 0x0000_0100 (MPIDR của CPU1)
       secondary_entry = entry point cho secondary core
    */
    return err;
}
```

### 7.1 Secondary core entry

```asm
/* arch/arm64/kernel/head.S */
secondary_entry:
    bl  init_cpu_ftr_reg
    bl  __cpu_setup          /* MMU, cache setup */
    b   secondary_startup_64

secondary_startup_64:
    bl  __enable_mmu
    bl  secondary_switched
    b   secondary_start_kernel  /* → C code */
```

```c
/* arch/arm64/kernel/smp.c */
asmlinkage notrace void secondary_start_kernel(void)
{
    /* 1. Notify primary core: "tôi đã lên" */
    complete(&cpu_running);

    /* 2. Vào scheduler */
    cpu_startup_entry(CPUHP_AP_ONLINE_IDLE);
}
```

---

## 8. initramfs / Ramdisk Mount

### 8.1 Android ramdisk (từ boot.img)

```
boot.img (v4):
├── kernel (Image.gz hoặc Image)
├── ramdisk (cpio.gz)
│   ├── init          ← Android init binary
│   ├── init.rc
│   ├── etc/
│   └── first_stage_init
└── dtb (appended hoặc vendor_boot.img)
```

```c
/* init/initramfs.c */
static int __init populate_rootfs(void)
{
    /* Uncompress ramdisk (cpio format) */
    /* Mount vào rootfs (tmpfs) */
    /* Sau đó kernel exec /init */
}
```

---

## 9. dmesg Timeline — Kernel Boot (Thực tế i.MX95)

```
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd050]
[    0.000000] Linux version 6.6.3 (build@server) (Android clang 18) ...
[    0.000000] Machine model: NXP i.MX95 EVK board
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking a node at [mem 0x80000000-0x1ffffffff]
[    0.000000] efi: UEFI not found.
[    0.000000] Memory: 7856M/8192M available (20224K kernel code ...)
[    0.000020] rcu: Hierarchical RCU implementation.
[    0.053000] GICv3: 256 SPIs implemented
[    0.054000] GICv3: CPU0: found redistributor 0 region:...
[    0.100000] clocksource: arch_sys_counter: mask: 0xffffffffffffff ...
[    0.200000] Console: colour dummy device 80x25
[    0.201000] printk: console [ttymxc2] enabled
[    0.300000] imx-mu 44230000.mailbox: registered
[    0.400000] fsl-sai 42650000.sai: driver initialized
[    0.500000] EXT4-fs (mmcblk2p3): mounted filesystem
[    1.200000] Run /init as init process
```

---

## 10. Debug Kernel Boot Issues

### 10.1 Kernel không boot (hang trước UART)

```bash
# 1. Thêm earlycon vào bootargs:
console=ttymxc2,115200 earlycon=ec_imx6q,0x42690000,115200

# 2. Địa chỉ UART3 trên i.MX95:
# 0x42690000 = LPUART3 base address
# Kiểm tra trong Reference Manual: Chapter "Low Power UART"

# 3. Thêm initcall_debug:
initcall_debug   # Print mọi initcall + thời gian

# 4. panic=5 — reboot sau 5s nếu kernel panic:
panic=5
```

### 10.2 Kernel crash tại early boot

```bash
# Symptom: "Kernel panic - not syncing: VFS: Unable to mount root"
# → Ramdisk không load được

# Debug:
# 1. Kiểm tra linux,initrd-start/end trong DTB (U-Boot set đúng chưa?)
# U-Boot: => imi 0x80400000  (check ramdisk addr trong boot.img header)

# Symptom: "Kernel panic - not syncing: No working init found"
# → /init trong ramdisk không tìm thấy hoặc không chạy được
# Debug: adb shell ls /  (nếu vào được recovery)
```

### 10.3 Driver probe fail

```bash
# Tìm driver nào probe fail:
dmesg | grep "probe\|failed\|error" | head -50

# Specific cho i.MX95:
dmesg | grep -E "imx|fsl|sai|mu|rpmsg"

# Check device-driver binding:
ls /sys/bus/platform/drivers/
ls /sys/bus/platform/devices/ | grep "42650000"  # SAI3 address
cat /sys/bus/platform/devices/42650000.sai/driver  # → symlink to driver
```
