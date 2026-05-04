# 08 — AVB (Android Verified Boot 2.0)

> Internal BSP Doc | NXP i.MX95 EVK Platform

---

## 1. AVB Flow Tổng quan

```
U-Boot
  │
  ├── Read vbmeta partition (GPT: "vbmeta")
  │       │
  │       ├── Verify signature (RSA-4096)
  │       │     Key: embedded trong U-Boot binary hoặc eFuse-derived
  │       │
  │       ├── Parse VBMeta descriptors:
  │       │     - Hash descriptor (hash của boot.img)
  │       │     - Chain partition descriptor (vbmeta_vendor, vbmeta_system)
  │       │
  │       └── Verify each partition hash (SHA-256)
  │
  ├── Result: VERIFIED, SELF_SIGNED, UNVERIFIED, ERROR
  │
  └── Set kernel cmdline:
        androidboot.verifiedbootstate=green   (VERIFIED)
        androidboot.verifiedbootstate=yellow  (SELF_SIGNED)
        androidboot.verifiedbootstate=orange  (UNLOCKED)
```

---

## 2. VBMeta Structure

```
vbmeta partition (4KB):
┌──────────────────────────────────────┐
│ Header                               │
│   magic: "AVB0"                      │
│   version: 1.2                       │
│   algorithm: SHA256_RSA4096          │
│   hash_offset / hash_size            │
│   signature_offset / signature_size  │
├──────────────────────────────────────┤
│ Authentication Data                  │
│   hash (SHA256 of auxiliary data)    │
│   signature (RSA of hash)            │
├──────────────────────────────────────┤
│ Auxiliary Data                       │
│   public key (RSA-4096, 4096 bytes)  │
│   descriptors:                       │
│     HashDescriptor: boot partition   │
│     HashDescriptor: vendor_boot      │
│     ChainPartitionDescriptor: system │
│     PropertyDescriptor: key=value    │
└──────────────────────────────────────┘
```

---

## 3. U-Boot AVB Integration

File: `drivers/fastboot/fb_fsl/fb_fsl_avb.c` + `lib/avb/`

```c
/* lib/avb/libavb/ — NXP port của AVB library */
AvbSlotVerifyResult avb_slot_verify(
    AvbOps *ops,
    const char * const *requested_partitions,
    const char *ab_suffix,             /* "_a" hoặc "_b" */
    AvbSlotVerifyFlags flags,
    AvbHashtreeErrorMode error_mode,
    AvbSlotVerifyData **out_data)
{
    /* 1. Read vbmeta */
    /* ops->read_from_partition("vbmeta_a", ...) */

    /* 2. Verify vbmeta signature với embedded AVB key */

    /* 3. Verify boot partition hash (SHA-256) */

    /* 4. Rollback protection check */
    /* ops->read_rollback_index() → RPMB */
}
```

### 3.1 AVB Ops — Platform implementation

```c
/* board/freescale/imx95_evk/avb_verify.c */
static AvbIOResult my_read_from_partition(
    AvbOps *ops,
    const char *partition,
    int64_t offset,
    size_t num_bytes,
    void *buffer,
    size_t *out_num_read)
{
    struct blk_desc *dev = blk_get_dev("mmc", 2);
    disk_partition_t info;

    if (part_get_info_by_name(dev, partition, &info) < 0)
        return AVB_IO_RESULT_ERROR_NO_SUCH_PARTITION;

    blk_dread(dev, info.start + offset/512, num_bytes/512, buffer);
    return AVB_IO_RESULT_OK;
}
```

---

## 4. Rollback Protection — RPMB

```
RPMB = Replay Protected Memory Block trong eMMC
  → Hardware-backed counter, không thể rollback về giá trị nhỏ hơn

Rollback indices:
  Index 0: OS (boot partition) version
  Index 1: vbmeta_system
  Index 2: vbmeta_vendor

Flow:
1. Verify vbmeta → lấy rollback_index từ descriptor
2. Đọc stored index từ RPMB
3. Nếu vbmeta_rollback < RPMB value → REJECT (downgrade attack)
4. Nếu verify OK → Update RPMB với giá trị mới (one-way)
```

```c
/* drivers/mmc/rpmb.c */
int mmc_rpmb_route_frames(struct mmc *mmc,
                          u8 *req, unsigned long req_cnt,
                          u8 *rsp, unsigned long rsp_cnt)
{
    /* RPMB frame MAC = HMAC-SHA256 với RPMB key */
    /* RPMB key = derived từ HUK (Hardware Unique Key) trong ELE */
    /* HUK = fused per-device key, không thể read securely */
}
```

---

## 5. AVB Key Management

```bash
# Generate AVB key pair (development/testing):
openssl genrsa -out avb_rsa4096.pem 4096
openssl rsa -in avb_rsa4096.pem -pubout -out avb_rsa4096_pub.pem

# Convert để embed vào U-Boot:
avbtool extract_public_key --key avb_rsa4096.pem --output avb_pub_key.bin

# Sign vbmeta:
avbtool make_vbmeta_image \
    --key avb_rsa4096.pem \
    --algorithm SHA256_RSA4096 \
    --include_descriptors_from_image boot.img \
    --include_descriptors_from_image vendor_boot.img \
    --output vbmeta.img

# Sign boot.img (cần nếu sử dụng hash descriptor):
avbtool add_hash_footer \
    --image boot.img \
    --partition_name boot \
    --key avb_rsa4096.pem \
    --algorithm SHA256_RSA4096
```

---

## 6. A/B OTA Update Flow

```
Current: slot_a (active, verified)
OTA update → writes to slot_b
    │
    ▼
update_engine marks slot_b as "bootable but unverified"
    │ BCB: slot_suffix = _b, retry_count = 3
    ▼
U-Boot: boot từ slot_b
    │ AVB verify slot_b
    │ Nếu verified → mark slot_b active
    │ Nếu fail → retry_count--
    │ Nếu retry = 0 → fallback slot_a
    ▼
Android boots from slot_b
    │ update_engine: mark slot_b "successful"
    ▼
slot_b = active, slot_a = fallback
```

---

## 7. Debug AVB

```bash
# Kiểm tra verified boot state:
adb shell getprop ro.boot.verifiedbootstate
# green = fully verified với OEM key
# yellow = verified với user key (custom ROM)
# orange = bootloader unlocked
# red = verification failed (forced boot với dm-verity error)

# Unlock bootloader (xóa AVB enforcement):
fastboot oem unlock
# → sets androidboot.verifiedbootstate=orange
# → wipes userdata

# Dump vbmeta:
fastboot getvar all 2>&1 | grep -i "vbmeta\|slot\|rollback"

# AVB rollback index:
fastboot getvar version-rollback-index-0
```

---

## 8. dm-verity (Android 10+)

```
AVB verify boot.img hash (offline check tại boottime)
dm-verity verify /system reads online (every block read)

dm-verity tree:
  /system partition → hash tree → root hash → vbmeta

Nếu dm-verity detect corruption:
  → kernel panic: "dm-verity: integrity check failed"

Debug:
  dmesg | grep "dm-verity"
  # Disable trong eng build:
  # verifyatboot = false trong vbmeta build args
```
