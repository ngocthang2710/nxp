# 10 — System Timeline: Boot → Runtime → Suspend → Resume

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. Full Sequence Diagram

```
Time →
──────────────────────────────────────────────────────────────────────────────
         BOOT PHASE                   RUNTIME       SUSPEND    RESUME
──────────────────────────────────────────────────────────────────────────────
         0s    0.1s  0.3s  1.5s  2s   3.5s  6s  12s  │         │
         │      │     │     │    │     │     │    │    │         │
ELE      ████████████████████████████████████████████─[ACTIVE]──[RUN]─────
         │
A55-CPU0 ─[ROM]─[SPL]────[ATF][UBOOT]─────[KERNEL]─[ANDROID]──[SLEEP]──[WAKE]
                              │      │      │                   ↑ last  ↑ first
A55-CPU1                      │      │      └──[SMP on~2s]──── │       │
A55-CPU2                      │      │      └──[SMP on~2s]──── │       │
A55-CPU3                      │      │      └──[SMP on~2s]──── │       │
A55-CPU4                      │      │      └──[SMP on~2s]──── │       │
A55-CPU5                      │      │      └──[SMP on~2s]──── │       │
                               │      │                      CPU1-5    CPU1-5
                               │      │                      first off  last on
M7       ──────────────────────┼──────┼──[START via rproc]───[WFI]────[RESUME]
         (auto if eFuse set)   │      │
         ─[ROM→TCM]────────────┘      │
──────────────────────────────────────────────────────────────────────────────
```

---

## 2. Boot Phase Timeline Chi tiết

```
T+0.000s  Power-on Reset
           ├─ PMIC rails stable (VDDARM, VDD_SOC)
           └─ SoC de-asserted from reset

T+0.001s  ELE firmware starts
           └─ ELE runs from internal ROM, independent of A55

T+0.050s  Boot ROM (CPU0) starts
           ├─ Read BOOT_MODE pins
           ├─ Init eMMC (minimal USDHC3 init)
           └─ Read Container header

T+0.100s  AHAB verify (ELE)
           ├─ ELE verifies SPL signature
           └─ Return PASS/FAIL to Boot ROM

T+0.150s  Boot ROM jumps to SPL
           └─ CPU0 jumps to OCRAM (0x2000_0000)

T+0.300s  SPL UART output: "U-Boot SPL..."
           ├─ arch_cpu_init()
           └─ DDR training START

T+0.300s─T+1.500s  DDR LPDDR5 training
           ├─ 1D training (~600ms)
           ├─ 2D training (~400ms)
           └─ DDR stable at 0x8000_0000

T+1.500s  DDR ready, SPL loads ATF+U-Boot from eMMC

T+1.700s  ATF BL31 entry
           ├─ GICv3 init
           ├─ PSCI setup
           └─ Handoff to U-Boot

T+2.000s  U-Boot Proper
           ├─ "U-Boot 2024.04-lf..."
           ├─ Load env from eMMC
           └─ bootcmd execution

T+2.500s  AVB verify
           ├─ Read vbmeta partition
           ├─ Verify signature
           └─ Verify boot.img hash

T+3.000s  U-Boot: booti (jump to kernel)
           └─ "Starting kernel..."

T+3.500s  Kernel start_kernel()
           ├─ MMU init
           ├─ Memory allocator
           └─ Driver init starts

T+4.000s  CPU1-5 SMP brought online
           └─ 5x PSCI CPU_ON

T+5.000s  Key drivers loaded
           ├─ eMMC, USB
           ├─ SAI (audio), MU (mailbox)
           └─ Networking

T+5.500s  Rootfs mounted, /init starts

T+6.000s  Android init first stage
           └─ /system, /vendor mounted

T+7.000s  Android init second stage
           ├─ servicemanager started
           └─ HAL services started

T+8.000s  audioserver + CarAudioService
           └─ Audio HAL connected

T+9.000s  Zygote preload
           ├─ ~6000 Java classes loaded
           └─ framework resources

T+10.000s system_server
           ├─ ActivityManagerService
           ├─ PackageManagerService
           └─ WindowManagerService

T+12.000s Launcher visible
           └─ BOOT_COMPLETE broadcast

T+12.500s System fully operational
```

---

## 3. Multi-core Interaction Detail

```
                ──────────────────────────────────────────
                BOOT               RUNTIME           STR
                ──────────────────────────────────────────
ELE             ╔══════════════════════════════════╗
                ║ ALWAYS RUNNING (security domain) ║
                ╚══════════════════════════════════╝

A55-CPU0        ╔══════════════════════════════╗ sleep ╔═══╗
                ║ Primary: Boot→Kernel→Android ║──────→║ W ║→resume
                ╚══════════════════════════════╝       ╚═══╝

A55-CPU1..5     WFE ──→ ╔═════════════════╗ sleep     ╔═══╗
(secondary)     (kernel)║ SMP workloads   ║──(first)→ ║ W ║→(last)
                        ╚═════════════════╝           ╚═══╝

M7              ╔══╗ (if eFuse auto-boot)
                ║  ║ ──→ ╔════════════╗ WFI ╔══╗→resume
                ╚══╝     ║ RTOS tasks ║────→║W ║
                (or started via rproc)╚════════════╝ ╚══╝
```

---

## 4. Suspend/Resume Timeline

```
T+0.000s  Android: PowerManager.goToSleep()
T+0.010s  Display off
T+0.050s  WakeLock release check
T+0.100s  Linux PM: suspend_prepare()
T+0.200s  Drivers suspend (bottom-up)
           ├─ CPU1-5 offline (PSCI CPU_OFF)
           └─ Audio codec suspend, SAI disable
T+0.500s  CPU0: cpu_suspend() → ATF
T+0.510s  ATF: save GIC state, ELE suspend
T+0.520s  ATF: configure wakeup sources (GPC)
T+0.530s  SoC enters STOP/DSM mode
           └─ PMIC lowers voltages

... Sleeping (ms to hours) ...

T+wake    Wakeup event (e.g., RTC)
T+wake+0.001s  GIC interrupt to ATF (EL3)
T+wake+0.010s  ATF: restore GIC
T+wake+0.020s  CPU0: MMU/cache restore
T+wake+0.030s  Linux PM: resume start
T+wake+0.100s  CPU1-5 brought back online
T+wake+0.200s  Drivers resume
               ├─ SAI clocks restore
               └─ Audio codec resume
T+wake+0.300s  Screen on
T+wake+0.500s  Android fully interactive
```

---

## 5. Key Timing Bottlenecks

| Stage | Time | Optimization Target |
|---|---|---|
| DDR training | 1.2s | Cache trained params → ~0.1s |
| Zygote preload | 1.5s | Reduce preloaded-classes |
| PackageManager scan | 1.0s | Skip in subsequent boots |
| Audio HAL init | 0.3s | Lazy init non-primary devices |
| AVB verify | 0.5s | Cache vbmeta hash |
| STR entry | ~0.5s | Parallel driver suspend |
| STR exit | ~0.5s | Parallel driver resume |

---

## 6. Debug Timeline Issues

```bash
# Đo toàn bộ boot timeline:
adb logcat -b events | grep boot_progress
# Các milestones:
# boot_progress_start
# boot_progress_preload_start
# boot_progress_preload_end
# boot_progress_system_run
# boot_progress_pms_start
# boot_progress_pms_ready
# boot_progress_ams_ready
# boot_progress_enable_screen
# sf_stop_bootanim (SurfaceFlinger)
# wm_boot_animation_done

# Kernel boot time:
dmesg | grep "Freeing unused kernel"
# → thời điểm kernel handoff sang userspace

# initcall timing:
# Thêm vào bootargs: initcall_debug
# → mỗi driver in thời gian init
```
