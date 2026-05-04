# 09 — Boot Profiling & Early Debugging

> **Scope:** earlycon → pstore/ramoops → initcall_debug → ftrace → bootchart → tối ưu boot time.  
> Đối chiếu: **R-Car H3** vs **NXP i.MX95**.

---

## 1. Early Stage Debug: earlycon (UART trước khi console init)

### Cơ chế hoạt động

`earlycon` là console driver được kích hoạt **trước** khi serial subsystem khởi tạo. Nó ánh xạ trực tiếp UART registers vào virtual memory (fixmap) và ghi ra mà không cần IRQ, DMA, hay clock framework.

```
Kernel boot: head.S → start_kernel()
    │
    ├─► setup_arch()
    │       └─► early_init_dt_scan_chosen()
    │               └─► parse "earlycon=..." từ bootargs
    │                       → register early console
    │                         [drivers/tty/serial/earlycon.c]
    │                         → setup_earlycon(buf)
    │                           → match earlycon name → call .setup()
    │
    └─► console_init() [bình thường, ~sau này]
            → switch sang proper serial driver
```

### R-Car H3 — earlycon config

```
# SCIF (Serial Communication Interface with FIFO) — R-Car UART
# Base address SCIF2: 0xE6E88000

# Kernel cmdline (trong U-Boot env hoặc bootargs DT):
earlycon=scif,mmio32,0xe6e88000,115200n8

# Hoặc via DT:
# arch/arm64/boot/dts/renesas/r8a77951-salvator-xs.dts
chosen {
    stdout-path = "serial2:115200n8";
    bootargs = "earlycon=scif,mmio32,0xe6e88000";
};

# Driver: drivers/tty/serial/sh-sci.c
# earlycon entry:
OF_EARLYCON_DECLARE(scif, "renesas,scif", scif_early_console_setup);
# → scif_early_console_setup() maps SCIF regs và setup .write callback
```

**SCIF earlycon write path:**
```c
// drivers/tty/serial/sh-sci.c
static void scif_early_write(struct console *con, const char *s, unsigned n)
{
    struct earlycon_device *dev = con->data;
    
    uart_console_write(&dev->port, s, n, scif_early_serial_out);
}

static void scif_early_serial_out(struct uart_port *port, int ch)
{
    // Poll FIFO empty bit:
    while (!(readw(port->membase + SCFSR) & SCFSR_TEND))
        cpu_relax();
    // Write character:
    writew(ch, port->membase + SCFTDR);
    // Clear transmit end flag:
    writew(readw(port->membase + SCFSR) & ~SCFSR_TEND,
           port->membase + SCFSR);
}
```

### i.MX95 — earlycon config

```
# i.MX95 UART (lpuart — Low Power UART)
# Base address LPUART1: 0x44380000

# Kernel cmdline:
earlycon=lpuart32,mmio32,0x44380000,115200n8

# hoặc via DT:
# arch/arm64/boot/dts/freescale/imx95-19x19-evk.dts
chosen {
    stdout-path = &lpuart1;
    bootargs = "earlycon=lpuart32,0x44380000";
};

# Driver: drivers/tty/serial/fsl_lpuart.c
OF_EARLYCON_DECLARE(lpuart32, "fsl,imx8ulp-lpuart", lpuart32_early_console_setup);
# → lpuart32_early_console_setup() → setup write callback

# lpuart32 dùng 32-bit register access (vs 8-bit trên older chips)
# VERID, PARAM, GLOBAL, PINCFG, BAUD, STAT, CTRL, DATA registers
```

**Verify earlycon working:**
```bash
# Trong U-Boot, trước khi boot kernel:
setenv bootargs "${bootargs} earlycon=lpuart32,0x44380000 ignore_loglevel"
# "ignore_loglevel" — print tất cả log levels kể cả KERN_DEBUG
# "keep_bootcon" — giữ earlycon active sau khi proper console init
```

---

## 2. pstore / ramoops — Bắt Kernel Panic

### Cơ chế: RAM được preserve qua reboot

```
Kernel panic / oops
    │
    ▼
pstore_zone_write_op()   [fs/pstore/zone.c]
    │
    ▼
ramoops_pstore_write()   [drivers/acpi/apei/... NO]
                         [fs/pstore/ram.c → persistent_ram_write()]
    │
    ▼  Write to persistent RAM zone (DRAM region không bị clear)
    │
[REBOOT]
    │
    ▼
U-Boot / Boot ROM — DOES NOT clear this RAM region
    │
    ▼
Linux boots → ramoops_probe() → mounts /sys/fs/pstore/
    │
    ▼
Files available: /sys/fs/pstore/console-ramoops-0
                 /sys/fs/pstore/dmesg-ramoops-0
                 /sys/fs/pstore/dmesg-ramoops-1 (nếu nhiều crash)
```

### DTS Configuration

```dts
// arch/arm64/boot/dts/renesas/r8a77951-salvator-xs.dts
// hoặc arch/arm64/boot/dts/freescale/imx95-19x19-evk.dts

reserved-memory {
    /* ramoops region — must NOT be cleared by bootloader */
    ramoops@b3000000 {
        compatible = "ramoops";
        reg = <0x0 0xb3000000 0x0 0x200000>;  // 2 MB
        
        record-size    = <0x40000>;   // 256 KB per crash record
        console-size   = <0x80000>;   // 512 KB console log
        ftrace-size    = <0x80000>;   // 512 KB ftrace buffer (nếu dùng)
        pmsg-size      = <0x40000>;   // 256 KB userspace messages
        
        ecc-size       = <0>;         // no ECC (performance)
        unbuffered;                    // direct writes (no buffering)
    };
};
```

**Kernel config:**
```makefile
CONFIG_PSTORE=y
CONFIG_PSTORE_CONSOLE=y
CONFIG_PSTORE_PMSG=y
CONFIG_PSTORE_RAM=y         # ramoops backend
CONFIG_PSTORE_FTRACE=y      # nếu muốn save ftrace buffer on panic
```

### Đọc crash dump sau reboot

```bash
# Mount pstore (thường auto-mounted bởi init):
mount -t pstore pstore /sys/fs/pstore

# Xem kernel oops từ crash trước:
cat /sys/fs/pstore/dmesg-ramoops-0

# Xem console log:
cat /sys/fs/pstore/console-ramoops-0

# Xem Android logcat từ crash (nếu pmsg enabled):
cat /sys/fs/pstore/pmsg-ramoops-0

# Automount trong init.rc:
# system/core/rootdir/init.rc
on post-fs
    # Mount pstorefs
    mount pstore pstore /sys/fs/pstore nodev noexec nosuid

# Android tombstone reader có thể đọc pstore:
# /system/bin/crash_dump → reads /sys/fs/pstore/dmesg-ramoops-*
```

**Kernel panic trong audio driver — example pstore output:**
```
[    5.234567] BUG: unable to handle kernel NULL pointer dereference at 0000000000000000
[    5.234890] IP: rsnd_dai_call+0x3c/0x80 [snd_soc_rcar]
[    5.235100] ...
[    5.235200] Call trace:
[    5.235300]  rsnd_dai_call+0x3c/0x80 [snd_soc_rcar]
[    5.235400]  rsnd_soc_dai_startup+0x68/0xd0 [snd_soc_rcar]
[    5.235500]  soc_dai_hw_params+0x28/0x90 [snd_soc_core]
```

---

## 3. `initcall_debug` — Đo Thời Gian Từng initcall

### Kích hoạt

```bash
# Kernel cmdline:
initcall_debug

# Kết hợp với printk.time=1 để có timestamp:
initcall_debug printk.time=1
```

**Output format:**
```
[    0.123456] calling  rcar_sound_init+0x0/0x40 @ 1
[    0.234567] initcall rcar_sound_init+0x0/0x40 returned 0 after 111234 usecs
[    0.234890] calling  fsl_sai_driver_init+0x0/0x30 @ 1
[    0.235100] initcall fsl_sai_driver_init+0x0/0x30 returned 0 after 210 usecs
```

**Kernel source:**
```c
// init/main.c
static int __init_or_module do_one_initcall(initcall_t fn)
{
    int count = preempt_count();
    ktime_t t0, delta;
    char msgbuf[64];
    
    t0 = ktime_get();
    
    // Nếu initcall_debug=1:
    if (initcall_debug) {
        printk(KERN_DEBUG "calling  %pS @ %i\n", fn, task_pid_nr(current));
    }
    
    ret = fn();    // <── actual initcall execution
    
    if (initcall_debug) {
        delta = ktime_sub(ktime_get(), t0);
        printk(KERN_DEBUG "initcall %pS returned %d after %lld usecs\n",
               fn, ret, (long long)ktime_to_us(delta));
    }
    
    return ret;
}
```

### Phân tích kết quả

```bash
# Sau khi boot, collect từ dmesg:
adb shell dmesg | grep "initcall" | grep -v "returned 0 after [0-9][0-9][0-9] " \
    | sort -t'r' -k3 -n -r | head -20
# → Sort theo thời gian, tìm initcalls chậm nhất

# Script parse nhanh:
adb shell dmesg | grep "initcall.*returned" | \
    awk '{match($0, /after ([0-9]+) usec/, a); print a[1], $0}' | \
    sort -n -r | head -20
```

---

## 4. ftrace — Kernel Function Tracing

### Setup ftrace cho Boot Profiling

```bash
# Mount tracefs (thường đã mount):
mount -t tracefs tracefs /sys/kernel/tracing

# Hoặc /sys/kernel/debug/tracing (debugfs mount)

# === Trace driver probe timing ===

# 1. Set tracer:
echo function_graph > /sys/kernel/tracing/current_tracer

# 2. Filter chỉ audio-related functions:
echo 'rsnd_*' > /sys/kernel/tracing/set_ftrace_filter
echo 'fsl_sai_*' >> /sys/kernel/tracing/set_ftrace_filter
echo 'snd_soc_*' >> /sys/kernel/tracing/set_ftrace_filter

# 3. Enable tracing:
echo 1 > /sys/kernel/tracing/tracing_on

# 4. Collect:
cat /sys/kernel/tracing/trace > /data/local/tmp/ftrace_audio.txt

# 5. Disable:
echo 0 > /sys/kernel/tracing/tracing_on
```

### Boot-time ftrace (tracing từ very early)

```bash
# Kernel cmdline để enable ftrace từ early boot:
trace_options=sym-userobj
ftrace=function_graph
ftrace_filter=rsnd_probe,fsl_sai_probe,snd_soc_register_component

# Hoặc dùng trace_event:
trace_event=sched:sched_switch,sched:sched_wakeup,initcall:initcall_level
```

**Đọc function_graph trace:**
```
 0)               |  rsnd_probe() {
 0)               |    rsnd_of_parse_sound() {
 0)   1.234 us    |      of_property_read_u32();
 0)               |      rsnd_ssi_probe() {
 0) + 45.678 us   |        devm_clk_get();
 0) # 234.567 us  |      }
 0) @ 1234.56 us  |    }
 0) * 12345.6 us  |  }
# Legend:
# + = 10-99 µs   # = 100-999 µs   @ = 1-9 ms   * = >10 ms
```

### `trace_printk` trong Driver Code

```c
// Thêm vào driver để trace specific paths:
// sound/soc/sh/rcar/core.c
static int rsnd_probe(struct platform_device *pdev)
{
    trace_printk("rsnd_probe: start, pdev=%s\n", dev_name(&pdev->dev));
    
    // ... probe code ...
    
    trace_printk("rsnd_probe: SSI count=%d, SRC count=%d\n",
                 rsnd_ssi_nr(priv), rsnd_src_nr(priv));
    
    return 0;
}
// trace_printk output xuất hiện trong /sys/kernel/tracing/trace
// KHÔNG dùng trong production — chỉ debug
```

### Tracing AudioFlinger → HAL Latency

```bash
# Trace binder transactions cho audio:
echo 1 > /sys/kernel/tracing/events/binder/binder_transaction/enable
echo 1 > /sys/kernel/tracing/events/binder/binder_transaction_received/enable

# Trace PCM writes:
echo 1 > /sys/kernel/tracing/events/snd_soc/snd_soc_hw_params/enable

# Capture và analyze:
cat /sys/kernel/tracing/trace | grep -E "AudioFlinger|binder|snd_soc"
```

---

## 5. Bootchart — End-to-End Boot Timeline

### Setup Android Bootchart

```bash
# Enable bootchart:
# Cách 1 — kernel cmdline:
androidboot.bootchart=10    # record 10 seconds

# Cách 2 — file trigger:
adb shell touch /data/bootchart/enabled
# (system/core/init/bootchart.cpp checks for this file)

# Cách 3 — ro property:
# /vendor/build.prop:
ro.boot.bootchart=enabled
```

**Bootchart implementation trong init:**
```cpp
// system/core/init/bootchart.cpp

void BootchartInit() {
    // Open log files:
    // /data/bootchart/proc_stat.log   ← /proc/stat samples
    // /data/bootchart/proc_ps.log     ← /proc/*/stat (per-process)
    // /data/bootchart/proc_diskstats.log ← disk I/O
    // /data/bootchart/header          ← metadata
    
    // Start sampling thread (every 200ms):
    std::thread([]{
        while (!g_bootchart_finished) {
            BootchartSample();
            std::this_thread::sleep_for(200ms);
        }
    }).detach();
}

void BootchartSample() {
    // Sample /proc/stat:
    CopyFile("/proc/stat", g_proc_stat_log);
    
    // Sample per-process stats:
    for each PID in /proc/ {
        CopyFile("/proc/<pid>/stat", g_proc_ps_log);
        CopyFile("/proc/<pid>/cmdline", g_proc_ps_log);
    }
}
```

### Collect và Visualize

```bash
# Pull bootchart data:
adb pull /data/bootchart /tmp/bootchart_data/

# Generate SVG (cần python-bootchart):
pybootchartgui /tmp/bootchart_data/ -o bootchart.png

# Hoặc dùng bootchart2:
bootchart2-chart /tmp/bootchart_data/ > bootchart.svg
```

### Bootchart Output Interpretation cho AAOS

```
Typical AAOS boot timeline (optimized target):
│
├── 0.0s  : Kernel start (head.S)
├── 0.5s  : start_kernel() → driver probing
├── 1.0s  : initcalls done, PID 1 start
├── 1.5s  : First stage init, vendor modules loaded
├── 2.0s  : Second stage init, properties loaded
├── 3.0s  : Zygote starts, ART preload begins
├── 5.0s  : SystemServer starts
├── 6.0s  : CarService binds VHAL
├── 7.0s  : CarAudioService up, audio available  ← KEY METRIC
├── 8.0s  : Car Launcher draws first frame       ← KEY METRIC
└── 10.0s : Full boot complete

# Common bottlenecks visible in bootchart:
# 1. Long Zygote preload (>3s) → reduce preloaded-classes
# 2. AMS slow package scan → enable dexpreopt
# 3. vold decryption → use FBE instead of FDE
# 4. Audio HAL slow init → audio ALSA card probing late
```

---

## 6. Perfetto — System Tracing cho AAOS

### Setup Perfetto Boot Trace

```bash
# Perfetto cho boot tracing (Android 10+):
# /etc/perfetto/traced.cfg (hoặc pass via adb)

cat > /data/misc/perfetto-traces/boot.cfg << 'EOF'
duration_ms: 15000

buffers: {
    size_kb: 32768
    fill_policy: RING_BUFFER
}

data_sources: {
    config {
        name: "linux.process_stats"
        process_stats_config { proc_stats_poll_ms: 100 }
    }
}

data_sources: {
    config {
        name: "linux.ftrace"
        ftrace_config {
            ftrace_events: "sched/sched_switch"
            ftrace_events: "sched/sched_wakeup"
            ftrace_events: "power/suspend_resume"
            ftrace_events: "power/cpu_frequency"
            # Audio specific:
            ftrace_events: "snd_soc/snd_soc_hw_params"
            ftrace_events: "snd_soc/snd_soc_bias_level_start"
            atrace_categories: "audio"
            atrace_categories: "hal"
            atrace_categories: "dalvik"
        }
    }
}
EOF

# Start trace:
perfetto --config /data/misc/perfetto-traces/boot.cfg \
         --out /data/misc/perfetto-traces/boot.perfetto-trace \
         --background

# Hoặc enable từ boot via init:
# perfetto --background --config ... (trong init.rc post-fs-data action)
```

**ATRACE trong HAL code:**
```cpp
// Thêm ATRACE vào Audio HAL để visible trong Perfetto:
#include <utils/Trace.h>

ndk::ScopedAStatus ModuleImpl::openOutputStream(...) {
    ATRACE_CALL();    // → traces entire function duration
    
    ATRACE_BEGIN("openOutputStream:pcm_open");
    struct pcm* pcm = pcm_open(card, device, PCM_OUT, &config);
    ATRACE_END();
    
    // ...
}
```

---

## 7. Boot Time Optimization Techniques

### Kernel Level

```bash
# 1. Defer non-critical initcalls:
# Chuyển device_initcall() → late_initcall() cho non-essential drivers
# e.g., TAS5828 amplifier không cần sẵn trước khi CarAudioService up

# 2. Async driver probe:
# Thêm PROBE_PREFER_ASYNCHRONOUS vào driver:
static struct platform_driver my_driver = {
    .driver = {
        .name = "my-driver",
        .probe_type = PROBE_PREFER_ASYNCHRONOUS,  // ← async probe
    },
    .probe = my_probe,
};

# 3. Built-in vs module:
# Critical audio drivers built-in (=y) thay vì =m:
# CONFIG_SND_SOC_FSL_SAI=y    (không phải =m)
# Eliminates module loading latency (~100-300ms per .ko)

# 4. Reduce kernel log verbosity:
# CONFIG_PRINTK_SAFE_LOG_BUF_SHIFT=12  (reduce buffer = less serial output)
# Kernel cmdline: quiet loglevel=4
```

### Android Init Level

```bash
# 1. Parallel service startup:
# init.rc: dùng "class hal" thay vì "class main" cho HALs
# HAL processes start earlier và in parallel

# 2. Reduce Zygote preload:
# /system/etc/preloaded-classes — remove unused classes
# Measure với: adb shell am start-activity --track-allocation ...

# 3. dexpreopt (ahead-of-time compilation):
# device.mk:
WITH_DEXPREOPT := true
WITH_DEXPREOPT_BOOT_IMG_AND_SYSTEM_SERVER_ONLY := false
# Reduces first-boot JIT overhead

# 4. Disable unnecessary services:
# init.rc: disable services not needed for automotive
# e.g., NFC, Bluetooth early scan, etc.
```

### Đo lường cụ thể với `adb`

```bash
# Boot time breakdown:
adb logcat -b events | grep -E "boot_progress|car_service"

# Key events:
# boot_progress_start                ← kernel done
# boot_progress_preload_start        ← Zygote preload start
# boot_progress_preload_end          ← Zygote preload done
# boot_progress_system_run           ← SystemServer running
# boot_progress_pms_start            ← PackageManager start
# boot_progress_pms_ready            ← PackageManager ready
# boot_progress_ams_ready            ← AMS ready
# boot_progress_enable_screen        ← first frame ready
# car_service_connected              ← CarService bound
# car_audio_service_init             ← audio available

# Parse boot timing:
adb logcat -b events -d | grep boot_progress | \
    awk '{print $1, $2, $NF}' | \
    awk 'NR==1{t0=$NF; print 0, $1, $2} NR>1{print ($NF-t0)/1000 "s", $1, $2}'
```

---

## 8. Kernel Oops Symbol Resolution

```bash
# Khi có oops từ pstore hoặc serial, addr cần resolve:
# [    5.234567] PC is at rsnd_dai_call+0x3c/0x80 [snd_soc_rcar]

# Method 1: addr2line với vmlinux:
aarch64-linux-gnu-addr2line -e out/target/product/imx95_evk/obj/KERNEL/vmlinux \
    -fip $(cat /proc/kallsyms | grep rsnd_dai_call | awk '{print $1}')

# Method 2: scripts/decode_stacktrace.sh:
adb shell dmesg | scripts/decode_stacktrace.sh vmlinux \
    modules_dir/ < oops.txt

# Method 3: từ module address:
# PC: rsnd_dai_call+0x3c trong module snd_soc_rcar.ko
aarch64-linux-gnu-objdump -d snd_soc_rcar.ko | \
    grep -A 20 "<rsnd_dai_call>"
# Tìm offset 0x3c để xem instruction gây crash

# Method 4: LLVM symbolizer (nếu build với Clang):
llvm-symbolizer --obj=vmlinux <address>
```

---

## 9. Source Code Quick Reference

```
# earlycon
drivers/tty/serial/earlycon.c         ← framework
drivers/tty/serial/sh-sci.c           ← R-Car SCIF earlycon
drivers/tty/serial/fsl_lpuart.c       ← i.MX95 LPUART earlycon

# pstore / ramoops
fs/pstore/
├── ram.c                              ← ramoops backend
├── zone.c                             ← pstore zone framework
└── inode.c                            ← /sys/fs/pstore filesystem

# initcall debug
init/main.c                            ← do_one_initcall(), initcall_debug

# ftrace
kernel/trace/
├── trace.c                            ← main tracer
├── trace_functions_graph.c            ← function_graph tracer
└── trace_printk.c                     ← trace_printk()

# bootchart (Android)
system/core/init/bootchart.cpp         ← BootchartInit(), BootchartSample()

# Perfetto
external/perfetto/                     ← Perfetto daemon & libraries
frameworks/native/cmds/atrace/         ← atrace tool

# Boot event logging
frameworks/base/core/java/com/android/internal/logging/
└── EventLogTags.logtags               ← boot_progress_* tags

# Decode stacktrace
scripts/decode_stacktrace.sh           ← kernel script
scripts/faddr2line                     ← function+offset → file:line
```
