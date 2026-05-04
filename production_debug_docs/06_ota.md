# 06 — OTA & Update System

> Internal production guide — A/B partition, update flow, rollback, failure handling  
> Target: Android Automotive AOSP, NXP i.MX95

---

## 1. A/B Partition Architecture

```
┌─────────────────────────────────────────────────┐
│  eMMC Layout (typical automotive)               │
│                                                  │
│  boot_a    boot_b    → kernel + ramdisk         │
│  vendor_a  vendor_b  → HAL, drivers, firmware   │
│  system_a  system_b  → Android framework        │
│  userdata            → shared, không partition   │
│                                                  │
│  Active slot: A (boot_a + vendor_a + system_a)  │
│  Inactive: B (OTA target)                       │
└─────────────────────────────────────────────────┘
```

### Kiểm tra slot hiện tại

```bash
# Active slot
adb shell getprop ro.boot.slot_suffix
# Output: _a

# Boot control HAL
adb shell bootctl get-current-slot        # 0=a, 1=b
adb shell bootctl get-active-boot-slot    # slot đang boot
adb shell bootctl is-slot-bootable 0      # slot a có thể boot?
adb shell bootctl is-slot-marked-successful 0  # đã mark successful?

# Thông tin partition
adb shell ls -la /dev/block/by-name/ | grep -E "boot|vendor|system"
```

---

## 2. OTA Update Flow

### Full update flow

```
1. OTA server push update package
       ↓
2. Download Manager → /data/ota_package/
       ↓
3. update_engine apply update
   - Writes to INACTIVE slot (e.g., slot B)
   - Stream decompresses on the fly
       ↓
4. Mark slot B as unverified + bootable
       ↓
5. Reboot vào slot B (thử nghiệm)
       ↓
6. Android boot + post-install verifier
       ↓
7. Mark slot B as SUCCESSFUL ← critical step
   (nếu không mark → WDT reset → rollback về A)
```

### update_engine log monitoring

```bash
# Real-time update_engine logs
adb logcat -s update_engine

# Mẫu log update thành công:
# I/update_engine: Applying delta update on slot B
# I/update_engine: Partition vendor: 134217728 → 145678901 bytes
# I/update_engine: Fetching payload: 45% complete
# I/update_engine: Postinstall successful
# I/update_engine: Marked boot slot B as bootable

# Check update status
adb shell update_engine_client --status
# CURRENT_OP=UPDATED_NEED_REBOOT  ← update OK, cần reboot
# CURRENT_OP=IDLE                  ← không có update active
# CURRENT_OP=DOWNLOADING           ← đang download
# CURRENT_OP=REPORTING_ERROR_EVENT ← update failed
```

### Trigger OTA manually (testing)

```bash
# Apply OTA package thủ công
adb push ota_package.zip /data/ota_package/update.zip
adb shell update_engine_client \
  --payload=file:///data/ota_package/update.zip \
  --update \
  --headers="FILE_HASH=<base64_sha256>" \
  --headers="FILE_SIZE=<bytes>"
```

---

## 3. Rollback Mechanism

### Automatic rollback

```bash
# Nếu slot B không mark successful trong X seconds → auto rollback
# Controlled bởi bootloader (e.g., U-Boot AB update)

# U-Boot env:
bootcount=3        # số lần đã thử boot slot này
bootlimit=3        # nếu bootcount >= bootlimit → rollback
upgrade_available=1 # update đang pending verification
```

### Manual rollback

```bash
# Quay về slot A
adb shell bootctl set-active-boot-slot 0
adb reboot

# Hoặc qua update_engine
adb shell update_engine_client --rollback
```

### Mark slot successful (QUAN TRỌNG!)

```bash
# Phải làm sau khi boot thành công và verify audio stack OK
# Thường trong post-boot verification script:

#!/system/bin/sh
# /vendor/bin/post_boot_verify.sh

verify_audio_stack() {
    # 1. ALSA cards?
    local cards=$(cat /proc/asound/cards | wc -l)
    [ $cards -ge 4 ] || return 1

    # 2. Audio HAL alive?
    service check android.hardware.audio.core.IConfig/default | grep -q "found" || return 1

    # 3. AudioFlinger running?
    [ -n "$(pidof audioserver)" ] || return 1

    return 0
}

if verify_audio_stack; then
    log -t PostBootVerify "Audio stack OK — marking slot successful"
    bootctl mark-boot-successful
    setprop vendor.boot.verified audio_ok
else
    log -t PostBootVerify -p e "Audio stack FAILED — NOT marking slot successful"
    log -t PostBootVerify -p e "System will rollback on next reboot"
    # Trigger reboot để rollback
    # reboot  ← uncomment nếu muốn rollback ngay
fi
```

---

## 4. Vendor Partition Update — Audio Driver/HAL

### Incremental vendor update (chỉ update HAL)

```bash
# Thay HAL binary trực tiếp (dev/testing only):
adb remount
adb push out/target/product/evk95/vendor/lib64/hw/android.hardware.audio.core-impl.so \
  /vendor/lib64/hw/

adb shell setprop ctl.restart android.hardware.audio.core-service

# Verify version
adb shell getprop vendor.audio.hal.version
```

### Kernel module update (audio driver)

```bash
# Update SAI driver module
adb push out/target/product/evk95/vendor/lib/modules/snd_soc_fsl_sai.ko \
  /vendor/lib/modules/

# Reload module (nếu không built-in)
adb shell modprobe -r snd_soc_fsl_sai
adb shell modprobe snd_soc_fsl_sai

# Verify
adb shell dmesg | tail -20 | grep fsl_sai
```

---

## 5. Failure Handling — OTA Edge Cases

### Case 1: Update fails mid-way

```bash
# Kiểm tra
adb logcat -s update_engine | grep -i "error\|fail"
# E/update_engine: Error applying delta: PAYLOAD_TIMESTAMP_ERROR
# E/update_engine: Hash mismatch for partition vendor

# Cleanup
adb shell update_engine_client --cancel
adb shell rm -f /data/ota_package/update.zip

# Slot B vẫn ở trạng thái cũ → safe, không ảnh hưởng running system
```

### Case 2: Boot loop sau OTA

```bash
# Triệu chứng: reboot liên tục, slot B không vào được Android
# → Bootloader đếm boot count → tự rollback về A sau 3 lần

# Verify bằng:
adb shell getprop ro.boot.slot_suffix  # phải là _a sau rollback

# Đọc bootloader log (nếu có UART):
# U-Boot: bootcount=3 >= bootlimit=3, switching to slot A
```

### Case 3: Post-OTA audio fail

```bash
# Scenario: OTA update audio driver → new driver crash
# Mark unsuccessful → tự rollback

# Debug trước khi rollback:
adb shell dmesg | grep -i "sai\|snd\|error" > /data/vendor/ota_audio_fail.log
adb pull /data/vendor/ota_audio_fail.log ./

# Xác định version driver mới:
adb shell modinfo /vendor/lib/modules/snd_soc_fsl_sai.ko | grep version

# Force rollback ngay:
adb shell update_engine_client --rollback
```

---

## 6. OTA Testing Checklist

```
Pre-OTA:
[ ] Backup /data/vendor/audio_logs/ trước khi OTA
[ ] Verify checksum của OTA package
[ ] Test trên bench board trước production

During OTA:
[ ] Monitor update_engine logs
[ ] Verify slot B được write đúng

Post-OTA (trước khi mark successful):
[ ] /proc/asound/cards có đủ 4 cards
[ ] HAL service running
[ ] tinyplay test qua từng card
[ ] Audio focus test (request/abandon)
[ ] Mark successful CHỈ KHI tất cả pass

Rollback testing:
[ ] Test rollback bằng cách không mark successful
[ ] Verify rollback về đúng slot A
[ ] Verify audio vẫn OK sau rollback
```
