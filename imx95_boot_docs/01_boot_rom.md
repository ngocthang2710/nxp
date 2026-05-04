# 01 — Boot ROM (NXP i.MX95)

> Internal BSP Doc | Confidential | NXP i.MX95 EVK Platform

---

## 1. Tổng quan Boot ROM

Boot ROM là firmware được NXP nhúng cứng vào SoC, chạy ở **EL3 (AArch64)** ngay khi reset. Không có source công khai — chỉ có NXP AN (Application Notes) và reverse engineering từ cộng đồng. Với i.MX95 (Cortex-A55 cluster), Boot ROM chạy trên **primary core (CPU0)**, các core còn lại ở trạng thái WFE (Wait For Event).

```
Power-on / Hard Reset
        │
        ▼
  ┌─────────────┐
  │  Boot ROM   │  ← EL3, địa chỉ cố định 0x0000_0000 (remapped từ internal ROM)
  │  (read-only)│
  └──────┬──────┘
         │
         ▼
  [Boot Mode Detection]
         │
    ┌────┴────┐
    │         │
  Fused    Boot Pins
  mode     (BOOT_MODE[1:0])
```

---

## 2. Boot Mode Selection

### 2.1 Hardware Boot Pins

| BOOT_MODE[1:0] | Mode |
|---|---|
| `00` | Boot from fuses (production) |
| `01` | Serial Download (SDP via USB) |
| `10` | Internal Boot (eFuse override) |
| `11` | Reserved |

Trên EVK board: SW2 (4-bit DIP) quyết định `BOOT_CFG[1:8]`. Xem schematic `IMX95EVK-SCH.pdf`, sheet "Boot Configuration".

### 2.2 eFuse Boot Configuration

eFuse bank liên quan: **OCOTP (On-Chip One-Time Programmable)**

```
Register: OCOTP_BOOT_CFG0 (0x30350000 + offset)
Bits [7:4]  = BOOT_DEVICE
  0x2 = eMMC (USDHC3 thường)
  0x3 = SD Card (USDHC2)
  0x6 = QSPI (FlexSPI)
  0x8 = NAND

Bits [3:0]  = Boot bus width, speed, etc.
```

**Đọc eFuse trong U-Boot:**
```bash
=> fuse read 2 0   # Bank 2, Word 0 = BOOT_CFG
```

**Đọc trong Linux:**
```bash
cat /sys/bus/nvmem/devices/imx-ocotp0/nvmem | xxd | head -20
```

---

## 3. Flow chi tiết Boot ROM

```
Boot ROM Entry
    │
    ├─ [1] Clock init tối thiểu
    │       └─ PLL0 (ARM PLL) chưa được init ở đây
    │          Boot ROM chạy từ internal oscillator (24 MHz XTAL)
    │
    ├─ [2] Boot Mode Detection (đọc BOOT_MODE pins + eFuse)
    │
    ├─ [3] Peripheral Init tối thiểu
    │       ├─ GPIO cho boot config
    │       ├─ USDHC / FlexSPI / USB tùy boot device
    │       └─ Watchdog (WDOG) — Boot ROM có thể reset nếu timeout
    │
    ├─ [4] Load Container Image (Boot Container = "ROM Container")
    │       ├─ Đọc 4KB đầu từ boot device
    │       ├─ Parse IVT (Image Vector Table) — xem mục 4
    │       └─ Xác thực header
    │
    ├─ [5] HAB (High Assurance Boot) — nếu secure boot enabled
    │       ├─ Verify SRK hash (eFuse)
    │       ├─ Verify image signature (RSA-2048 hoặc ECDSA)
    │       └─ Nếu fail → LOCKDOWN hoặc reset (tùy fuse config)
    │
    └─ [6] Jump to SPL entry point
            └─ thường là 0x2049_0000 (OCRAM) hoặc DDR (nếu DDR đã init)
```

---

## 4. IVT (Image Vector Table) — i.MX8/i.MX9 Container Format

i.MX95 **KHÔNG dùng IVT cũ** của i.MX6. Thay vào đó dùng **Boot Container v3** (còn gọi là "ROM Container" hay "imx-boot container").

### Container Header Layout

```
Offset  Size   Field
0x00    4      Tag = 0x87 (Container Header)
0x04    2      Length (total container size)
0x06    1      Version = 0x00
0x07    1      Flags
0x08    2      SW Version
0x0A    1      Fuse Version
0x0B    1      Number of Images
0x0C    2      Signature Block Offset
...
[Image Array] — mỗi image entry:
  0x00  8   Offset trong container
  0x08  4   Size
  0x0C  4   Load Address (low)
  0x10  4   Load Address (high)
  0x14  4   Entry Point (low)
  0x18  4   Entry Point (high)
  0x1C  4   Flags (type: SPL, ATF, etc.)
  0x20  4   Image Hash (SHA256 tiếp theo)
```

### Cách build container (NXP mkimage):
```bash
# Tool: imx-mkimage (NXP fork của u-boot mkimage)
# Source: https://github.com/nxp-imx/imx-mkimage
# Target: iMX9

make SOC=iMX9 flash_singleboot
# Kết quả: flash.bin = container chứa SPL + ATF + U-Boot proper
```

---

## 5. HAB (High Assurance Boot)

### 5.1 HAB trên i.MX9x (thay thế bằng AHAB)

i.MX95 dùng **AHAB (Advanced High Assurance Boot)**, không phải HAB cũ của i.MX6/i.MX8M.

```
AHAB Flow:
  Boot ROM → đọc container header
           → lấy Signature Block offset
           → gửi signature + hash tới EdgeLock Enclave (ELE)
           → ELE verify bằng SRK fused key
           → ELE trả về PASS/FAIL
           → Boot ROM tiếp tục hoặc halt
```

**EdgeLock Enclave (ELE)** = Cortex-M33 security core riêng biệt, firmware được NXP sign và load bởi Boot ROM trước khi verify SPL.

### 5.2 SRK Fusing

```bash
# Tạo SRK hash:
# Tool: cst (Code Signing Tool) của NXP
./srktool --hab_ver 4 --certs SRK1.pem,SRK2.pem,SRK3.pem,SRK4.pem \
          --out SRK_fuse.bin --outf SRK_table.bin

# Fuse SRK hash vào eFuse (OCOTP):
# WARNING: Irreversible!
fuse prog -y 6 0 <SRK_HASH_0>
fuse prog -y 6 1 <SRK_HASH_1>
fuse prog -y 6 2 <SRK_HASH_2>
fuse prog -y 6 3 <SRK_HASH_3>
```

### 5.3 Debug AHAB errors

```bash
# Trong U-Boot:
=> ahab_status
# Output:
# AHAB Events[0]: 0x0087 0020 00000000
# Byte [2:1] = Event ID
# 0x0020 = NO_AUTHENTICATION (image not signed)
# 0x0021 = HASH_MISMATCH
# 0x0022 = ENGINE_FAILURE

# Log từ ELE trong dmesg:
dmesg | grep -i "ele\|ahab\|ele-mu"
```

---

## 6. Hardware Init tối thiểu bởi Boot ROM

| Peripheral | Trạng thái sau Boot ROM |
|---|---|
| ARM PLL | KHÔNG init — chạy 24MHz XTAL |
| DDR | KHÔNG init — do SPL đảm nhiệm |
| DRAM controller | KHÔNG init |
| UART | Chỉ init nếu boot qua Serial Download |
| USDHC/FlexSPI | Init tối thiểu để đọc container |
| GIC | KHÔNG init |
| MMU | OFF |
| Cache | L1 I-cache có thể ON |

> **Implication:** SPL phải init DDR trước khi copy ATF/U-Boot vào RAM.

---

## 7. Serial Download Protocol (SDP) — Debug mode

Khi BOOT_MODE = `01`, Boot ROM chạy SDP over USB OTG.

```bash
# Tool: uuu (Universal Update Utility) — NXP
# https://github.com/nxp-imx/mfgtools

# Flash SPL để test:
uuu -b emmc_all flash.bin

# Interactive SDP:
uuu SDP: boot -f flash.bin

# Nếu board bị brick (DDR lỗi, SPL lỗi), đây là recovery duy nhất
```

---

## 8. Debug Boot ROM Issues

### 8.1 Board không boot gì cả

```
Checklist:
1. Đo VDDARM, VDD_SOC (PMIC rails) — phải đúng trước khi Boot ROM chạy
2. Kiểm tra BOOT_MODE pins trên schematic
3. UART không có output ở giai đoạn Boot ROM là BÌNH THƯỜNG
   (Boot ROM chỉ output qua UART nếu có lỗi nghiêm trọng + debug ROM)
4. Dùng JTAG để halt tại reset vector:
   target halt; monitor reset halt
   # PC phải = 0x0000_0000 (hoặc Boot ROM base addr)
```

### 8.2 JTAG với OpenOCD

```
# OpenOCD config cho i.MX95:
# File: openocd/tcl/target/imx95.cfg (chưa upstream — dùng NXP SDK version)

openocd -f interface/jlink.cfg \
        -f target/imx95.cfg \
        -c "init; halt; reg pc"
```

### 8.3 LED / GPIO toggle debug

Boot ROM không có debug output. Nếu board treo tại Boot ROM stage:
- Dùng oscilloscope đo Boot ROM activity trên eMMC/SD CLK line
- Nếu không có clock signal → Boot ROM không tới được boot device detect

---

## 9. Memory Map tại Boot ROM Stage

```
0x0000_0000 — Boot ROM (aliased, size ~96KB)
0x0000_0000 ─┐
             │ (aliased to internal ROM)
0x0001_7FFF ─┘

0x2000_0000 — OCRAM (512KB) — Boot ROM stack + SPL load target
0x2007_FFFF

0x8000_0000 — DDR Start (LPDDR5 trên EVK)
              (KHÔNG khả dụng tại Boot ROM stage)
```

---

## 10. Tài liệu tham khảo

| Tài liệu | Nguồn |
|---|---|
| i.MX95 Reference Manual | NXP IMX95RM (NDA required) |
| AHAB User Guide | AN12304 (NXP) |
| imx-mkimage | https://github.com/nxp-imx/imx-mkimage |
| uuu tool | https://github.com/nxp-imx/mfgtools |
| HAB/AHAB CST | NXP Code Signing Tool (download từ nxp.com) |
